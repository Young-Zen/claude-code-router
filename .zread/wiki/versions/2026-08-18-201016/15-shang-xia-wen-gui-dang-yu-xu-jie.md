本页深入解析 CCR（Claude Code Router）的**上下文归档与续接**子系统：当 AI 编码代理在长对话中触发上下文压缩（compaction）时，CCR 如何将压缩前的完整请求体持久化到 SQLite 归档库，如何生成携带访问凭据的交接任务（handoff），以及后继代理如何通过一个 MCP 工具按需查询归档历史——必要时甚至自动跨代回溯。该子系统横跨请求流水线、路由回放、MCP 服务器与配置文件生成四层，是 CCR 在"能力扩展"维度最具架构深度的一环。

Sources: [context-archive.ts](packages/core/src/gateway/context-archive.ts#L1-L110)

## 设计动机与核心概念

长对话代理（Claude Code、Codex 等）在上下文窗口接近上限时会执行压缩：把历史对话压缩成摘要，丢弃原始细节，再以摘要作为新对话起点。这一机制存在固有信息损失——压缩摘要无法保留精确的错误输出、API 签名、用户原始验收点等关键细节。CCR 的解决方案是**在压缩发生的那一刻拦截请求**，把"压缩前的完整请求体"作为不可变快照持久化，同时将本次压缩改写为一次"交接任务"：让上一代代理产出结构化 handoff，并把归档访问凭据（archive id + session token）注入响应尾部。后继代理在 fresh context 中启动时，若发现 handoff 提示"历史细节存储在归档中"，可调用 MCP 工具 `ccr_history_ask` 查询归档历史。

这一设计的核心是**双向不可变性与显式授权**：归档快照一旦写入即不再修改，回放时只追加一个 task 消息、绝不执行外部工具；访问则需要同时提供 `archive_id` 与 `session_token`，token 以 SHA-256 哈希存储、恒定时间比较校验。

Sources: [context-archive.ts](packages/core/src/gateway/context-archive.ts#L130-L187), [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L103-L164)

### 系统架构总览

```mermaid
flowchart TB
    subgraph Client["客户端代理"]
        CC[Claude Code / Codex]
    end

    subgraph Pipeline["网关请求流水线"]
        DIR[协议识别]
        PREP[prepareContextArchiveRequest]
        CONT[prepareContextArchiveToolContinuationRequest]
        UP[上游执行 fetchUpstreamWithFallback]
        FIN[finalizeContextArchiveRequest]
        STREAM[contextArchiveHandoffResponseStream]
        RES[resolveContextArchiveToolContinuation]
    end

    subgraph Service["ContextArchiveService"]
        SNAP[createSnapshot]
        ASK[ask 跨代回溯]
        MCP[handleContextArchiveMcpRequest JSON-RPC]
        REPLAY[replayContextArchive 回放执行器]
    end

    subgraph Store["ContextArchiveStore SQLite"]
        DB[(archive_snapshots 表)]
    end

    CC -->|压缩请求 + x-ccr-context-compact| DIR
    DIR --> PREP
    PREP --> SNAP --> DB
    PREP -->|改写为 handoff 任务| UP
    UP --> FIN --> DB
    UP --> STREAM -->|注入归档凭据 footer| CC

    CC -->|后继代理带凭据调用历史工具| CONT
    CONT --> RES --> ASK
    ASK --> REPLAY
    REPLAY -->|按原路由回放快照| UP
    ASK -->|沿 lineage 回溯| DB

    CC -->|MCP 直接调用| MCP --> ASK
```

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L528-L624), [context-archive.ts](packages/core/src/gateway/context-archive.ts#L110-L289)

### 配置项总览

归档子系统由 `AppConfig.contextArchive` 驱动，默认**关闭**，配置键支持驼峰与下划线两种写法。默认值与边界约束如下表：

| 配置键 | 类型 | 默认值 | 约束范围 | 含义 |
| --- | --- | --- | --- | --- |
| `enabled` | boolean | `false` | — | 总开关 |
| `mcpEnabled` | boolean | `true` | — | 是否暴露 MCP 查询服务器 |
| `storagePath` | string | `""`（回落到数据目录） | — | SQLite 文件路径，空值回落 `context-archive.sqlite` |
| `maxSnapshotBytes` | number | `32 MiB` | `64 KiB` ~ `1 GiB` | 单快照请求体上限，超限抛 `ARCHIVE_SNAPSHOT_TOO_LARGE` |
| `maxBytes` | number | `512 MiB` | `1 MiB` ~ `64 GiB` | 归档库总字节数上限 |
| `maxSnapshots` | number | `200` | `1` ~ `100000` | 快照数量上限 |
| `retentionDays` | number | `30` | `1` ~ `3650` | 保留天数，写入时折算为 `expiresAt` |
| `replayTimeoutMs` | number | `60000` | `1s` ~ `600s` | 单次历史回放超时 |
| `toolName` | number | `ccr_history_ask` | — | MCP 工具名 |

Sources: [default-config.ts](packages/core/src/config/default-config.ts#L93-L103), [config.ts](packages/core/src/config/config.ts#L911-L954), [context-archive.ts](packages/core/src/gateway/context-archive.ts#L140-L168)

此外，每个 agent 配置（profile）还支持独立的 `managedCompact` 开关：当某 profile 开启 `managedCompact` 时，即便全局 `contextArchive.enabled` 为 false，CCR 也会为该 profile 强制启用归档（`withManagedContextArchiveEnabled` 会覆写 `enabled` 与 `mcpEnabled`）。这允许"按 profile 精确管理"而不影响全局默认。

Sources: [context-archive.ts](packages/core/src/gateway/context-archive.ts#L362-L401), [config.ts](packages/core/src/config/config.ts#L3760-L3777)

## 压缩信号的识别

归档流程的触发前提是识别出"这是一次压缩请求"。CCR 支持三类信号，由 `hasExplicitCompactSignal` 统一判定：

1. **显式请求头**：`x-ccr-context-compact` 或 `x-context-compact`，值命中 `1`、`true`、`compact`、`handoff`（大小写不敏感）。
2. **`context_management` 字段**：请求体（或 `contextManagement` 驼峰变体）中 `edits` 数组包含 `type` 以 `compact_` 或 `compact` 开头的编辑项。
3. **Claude Code 自动压缩提示词**：请求体消息中检测到 Claude Code 内建的自动压缩提示（特征为同时包含 `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.`、`Your task is to create a detailed summary of the conversation so far` 与 `<analysis> block followed by a <summary> block` 三段文本）。
4. **元数据标志**：`metadata.ccr_context_compact === true`（或驼峰变体）。

Sources: [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L177-L265)

此外，Codex 的 Responses 协议有专门的压缩形态：路径 `/v1/responses/compact`（由 `isCodexResponsesCompactPath` 用正则 `/\/responses\/compact\/?$/i` 匹配），或请求体 `input` 中出现 `type === "compaction_trigger"` 的条目。这两类由 `prepareCodexCompactCompatRequest` 单独处理，用于兼容 Codex 内建压缩而不进入完整归档流程。

Sources: [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L267-L284), [context-archive-continuation.ts](packages/core/src/gateway/features/context-archive-continuation.ts#L50-L86)

## 归档快照的创建与持久化

当流水线在 `prepareContextArchiveRequest` 中确认存在压缩信号后，会调用 `contextArchiveService.createSnapshot` 生成快照。关键动作包括：

- **会话 ID 解析**（`resolveArchiveSessionId`）：按优先级从 `x-claude-code-session-id`、`x-claude-session-id`、`x-codex-session-id`、`x-openai-session-id`、`x-agent-session-id`、`x-session-id` 请求头，再到 `metadata.session_id` / `sessionId` / `conversation_id` 与 `body.conversation_id` 依次探测，最终回落为 `request-${requestId}`，经 `safeIdentifier` 清洗（仅保留 `[a-zA-Z0-9._:-]`，截断 160 字符）。
- **凭据生成**：`archiveId = arc_` + 18 字节 base64url 随机串，`sessionToken` 为 32 字节 base64url 随机串，仅以 SHA-256 哈希存入数据库（`tokenHash`），明文 token 只出现在 handoff footer 中。
- **安全请求头白名单**（`replaySafeHeaders`）：仅保留 `anthropic-beta`、`anthropic-version`、`content-type`、`openai-beta`、`openai-organization`、`openai-project`、`user-agent`、`x-ccr-client`、`x-client-name` 九个头用于后续回放，避免泄露凭据头。

Sources: [context-archive.ts](packages/core/src/gateway/context-archive.ts#L130-L187), [context-archive.ts](packages/core/src/gateway/context-archive.ts#L715-L775)

### SQLite 存储层

`ContextArchiveStore` 基于 better-sqlite3，以 WAL 模式运行（`journal_mode = WAL`、`synchronous = NORMAL`、`busy_timeout = 5000`）。核心表 `archive_snapshots` 的主键为 `archive_id`，`request_id` 与 `(session_id, generation)` 均唯一。**代际链（lineage）**是存储层的精髓：`create` 时在同一事务内查询同会话最大 `generation`，新快照的 `generation = 前代 + 1`，`parent_archive_id` 指向前代，从而形成单链表。

快照状态机为三态：`pending`（创建后、路由尚未确定）→ `ready`（`finalize` 写入路由信息）或 `failed`（上游失败）。只有 `ready` 状态快照才能被回放查询。文件权限做了最小硬化：数据库目录 `0o700`，数据库及 WAL/SHM 文件 `0o600`（Windows 与不支持的 POSIX 文件系统静默跳过）。

Sources: [store.ts](packages/core/src/gateway/context-archive/store.ts#L43-L137)

**清理策略**（`prune`）在每次 `create` 时触发，保护当前归档的完整 lineage 不被删除（`protectedLineageIds`），然后依次执行三层清理：

1. **过期清理**：删除 `expiresAt <= now` 且非保护链的快照。
2. **数量清理**：按 `created_at DESC, rowid DESC` 排序，删除超出 `maxSnapshots` 的最旧快照。
3. **字节清理**：累加 `length(body)`，超过 `maxBytes` 后删除最旧的未保护快照。

同时 `extendLineageExpiry` 会把新快照的 `expiresAt` 前向传播到整条保护链，保证历史代际与最新代际同步过期。

Sources: [store.ts](packages/core/src/gateway/context-archive/store.ts#L174-L231)

## 交接任务与响应改写

归档的核心交互产物是 **handoff 任务**与**归档访问 footer**。`compactHandoffTask` 生成一段结构化指令，要求上一代代理以 1200 词为限、按固定六段结构产出交接摘要：

1. 当前目标与状态；2. 精确的剩余阻塞点（含失败命令/测试/错误）；3. 仍重要的原始验收点（至多 8 条）；4. 已完成工作（描述性而非权威性）；5. 已执行的验证（命令与通过/失败结果）；6. 精确的下一步行动。

关键设计约束是明确区分"证据"与"权威"：指令强调后继代理必须把**原始用户需求与失败检查**视为高于 handoff 中实现细节的权威，若冲突应修改实现而非保留摘要中的选择。

Sources: [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L103-L133)

`archiveHandoffFooter` 生成 `CCR ARCHIVED HISTORY ACCESS` 块，携带 `Archive id`、`Archive session id`、`Archive generation`、`Archive session token` 及工具调用说明（区分 Claude Code 的 `mcp__ccr-context-archive__<toolName>` 全名与原始 MCP 工具名）。这个 footer 会被注入到压缩响应的尾部，成为后继代理发现归档入口的唯一凭据来源。

Sources: [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L135-L164)

### 请求体改写

`appendCompactHandoffTask` 将 handoff 任务追加到原始压缩请求中，但会先做**请求清洗**（`sanitizeCompactHandoffRequest`）：移除压缩信号（`context_management` 中的 compact 编辑项、`ccr_context_compact` 元数据、Codex compaction trigger）、移除输出 token 限制键（`max_tokens` 等六种变体）、移除 `response_format`、`stop` 序列、以及工具相关键（`tools`、`tool_choice`、`parallel_tool_calls`、`function_call` 等）。其语义是"上一代代理只需产出文本 handoff，不需要工具调用、不需要受原始 token 上限约束"。

对 Claude Code 自动压缩提示词，`replaceClaudeCodeAutoCompactPrompt` 会**就地替换**而非追加：把原提示词替换为 `claudeCodeCompactHandoffTask`，用 `<analysis>` + `<summary>` 结构包裹 CCR 的 handoff 任务，从而接管 Claude Code 的自动压缩行为。

Sources: [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L37-L101), [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L216-L265), [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L438-L471)

### 响应 footer 注入

`contextArchiveHandoffResponseStream` 是一个 Node.js `Transform` 流，缓冲全部上游响应块后，在 `flush` 时调用 `appendArchiveFooterToResponse` 注入 footer。注入需要处理三种协议形态与两种传输格式（JSON 与 SSE）：

- **Anthropic Messages**：JSON 时追加 `{ text: footer, type: "text" }` 到 `content` 数组；SSE 时在 `message_delta`/`message_stop` 前插入一个新的 `content_block_start` + `content_block_delta` + `content_block_stop` 序列。
- **OpenAI Chat Completions**：JSON 时改写首个 choice 的 `message.content`；SSE 时复制最后一个 choices 模板，在 `finish_reason` 非空事件前插入 delta。
- **OpenAI Responses**：JSON 时在 `output` 数组的消息项中追加 `output_text` 块；SSE 时在 `response.output_text.done`/`response.completed` 前插入 `response.output_text.delta`。

对于 Codex 兼容路径，`renderCodexCompactArchiveResponse` 会丢弃原始响应，重构为 `compaction` 类型的输出项（`encrypted_content` 字段携带 handoff 文本），并按 `codex_responses_compact_json` 或 `codex_responses_compaction_sse` 两种模式渲染，同时尽力从原始响应提取 `usage` 保留计费信息。

Sources: [context-archive.ts](packages/core/src/gateway/context-archive.ts#L549-L598), [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L334-L413), [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L588-L636)

## 归档查询与跨代回溯

后继代理查询归档的入口是 MCP 工具 `ccr_history_ask`（可通过 `toolName` 配置改名）。它暴露在路径 `__ccr/context-archive/mcp`，通过 JSON-RPC 2.0 协议（`initialize`、`tools/list`、`tools/call`）交互。工具的输入 schema 固定为三个必填字段：`archive_id`、`session_token`、`task`。

`contextArchiveService.ask` 的查询流程体现了**跨代回溯**的核心逻辑：

```mermaid
flowchart LR
    A[收到 ask 请求] --> B[校验 archive_id / token / task]
    B --> C[constantTimeEqual 校验 tokenHash]
    C --> D[store.lineage 沿 parentArchiveId 回溯 至多 32 代]
    D --> E{遍历快照}
    E --> F[跳过 expired 或非 ready]
    F --> G[replayArchiveSnapshot 回放并追加 task]
    G --> H{答案是否 insufficient}
    H -->|是且存在父代| E
    H -->|否| I[返回答案 + sourceGeneration]
    H -->|全部 insufficient| J[返回最后 insufficient 答案]
```

`isInsufficientArchiveAnswer` 通过关键词匹配判断答案是否"信息不足"（`context is insufficient`、`not enough information`、`does not contain`、`unknown` 等 15 个短语），若判定不足且有父代，则自动向上一代回溯，直到找到满意答案或穷尽 lineage（上限 32 代）。返回结果会记录 `searchedGenerations`（已搜索的代际数组）与 `sourceArchiveId`/`sourceGeneration`（实际命中来源）。

Sources: [context-archive.ts](packages/core/src/gateway/context-archive.ts#L207-L276), [context-archive.ts](packages/core/src/gateway/context-archive.ts#L334-L352)

### 回放执行器

`replayContextArchive`（定义在 `GatewayRequestPipeline` 上，经 `GatewayService` 注入为执行器）负责把归档快照回放给上游。它使用快照保存的**原始路由信息**（`snapshot.route`），通过 `x-target-providers` 或 `x-gateway-target-provider` 头强制走原供应商与模型，而非重新路由。回放请求体由 `appendArchiveTask` 构造：复制原始请求体，追加一条 `historyReplayTask` 包装的用户消息（要求代理"仅从已有上下文回答、不继续任务、不改文件、不调外部工具"）。回放关闭 fallback（`fallback: { mode: "off" }`），并注入 `x-ccr-context-archive-replay` 标记头。

`replayArchiveSnapshot` 对回放结果做严格校验：非 2xx 抛 `ARCHIVE_UPSTREAM_ERROR`（截断 4000 字符错误），响应为空但检测到工具调用抛 `ARCHIVE_REPLAY_TOOL_REQUIRED`（明确拒绝执行外部工具），完全无文本答案抛 `ARCHIVE_EMPTY_ANSWER`。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L917-L958), [context-archive.ts](packages/core/src/gateway/context-archive.ts#L295-L332)

## 工具续接循环

除了被动等待后继代理调用 MCP 工具，CCR 还实现了**主动工具续接循环**（`context-archive-continuation.ts`）。当检测到入站请求中已包含归档访问块（`CCR ARCHIVED HISTORY ACCESS`），`prepareContextArchiveToolContinuationRequest` 会：

1. 从请求体中解析出 `archive_id` 与 `session_token`（OpenAI Responses 从 `input` 中 `type === "compaction"` 条目的 `encrypted_content` 提取；Anthropic 从 `system` 与 `messages` 的文本中正则提取）。
2. 向请求注入归档工具的 schema 与指令（`contextArchiveToolContinuationGuidance`），并强制 `tool_choice` 为 `auto`（原 `none` 会被覆写），使后继代理在需要时能主动调用历史工具。

`resolveContextArchiveToolContinuation` 循环（最多 4 次迭代）监听上游响应：若响应包含 `function_call`/`tool_use` 且**全部**都是归档工具调用，则执行这些调用（`executeContextArchiveFunctionCall` 委托给 `contextArchiveService.ask`），把工具输出回填为 `function_call_output`/`tool_result`，再重新请求上游。若响应中混有归档工具调用与其他工具调用，则立即终止循环并原样返回（避免干扰代理自身的外部工具执行）。

Sources: [context-archive-continuation.ts](packages/core/src/gateway/features/context-archive-continuation.ts#L88-L206), [context-archive-continuation.ts](packages/core/src/gateway/features/context-archive-continuation.ts#L273-L296)

## 流水线集成时序

在 `GatewayRequestPipeline` 的 enrich 阶段，归档相关处理按严格顺序执行，每个步骤都记录 routeTrace mutation：

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant CA as ContextArchiveService
    participant UP as 上游

    P->>P: 1. prepareContextArchiveToolContinuationRequest
    Note over P: 检测入站是否已含归档凭据，注入工具
    P->>CA: 2. prepareContextArchiveRequest
    CA->>CA: createSnapshot (pending)
    Note over P: 改写为 handoff 任务
    P->>UP: 3. fetchUpstreamWithFallback
    alt 成功
        P->>CA: 4. finalizeContextArchiveRequest (ready + route)
    else 失败
        P->>CA: 4. failContextArchiveRequest (failed)
    end
    P->>P: 5. resolveContextArchiveToolContinuation (如适用)
    P->>P: 6. contextArchiveHandoffResponseStream 注入 footer
```

注意 `prepareCodexCompactCompatRequest` 仅在 `prepareContextArchiveRequest` 未命中时执行（二者互斥），它处理 Codex 的 `/responses/compact` 路径与 compaction trigger，只改写请求/响应而不创建快照。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L528-L624), [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L687-L744)

## 配置文件生成与 MCP 注入

`managedCompact` 开启的 profile 在**配置文件生成阶段**就会注入归档 MCP 服务器，而非运行时动态注入。对 Claude Code，`claudeCodeContextArchiveMcpConfig` 生成 `type: "http"` 的 MCP 服务器配置，URL 指向网关的 `__ccr/context-archive/mcp`，并携带 `Authorization: Bearer <token>` 头；对 Codex，`codexContextArchiveMcpConfig` 生成 `mcp_servers.ccr-context-archive` TOML 表，由 `buildCodexContextArchiveMcpBlock` 以 `# BEGIN CCR managed Context Archive MCP` / `# END ...` 标记行包裹，便于后续配置再生成时幂等移除与重建。

Sources: [service.ts](packages/core/src/profiles/service.ts#L837-L895), [service.ts](packages/core/src/profiles/service.ts#L955-L1022)

MCP 请求的实际路由在 `GatewayHttpRequestHandler` 中：`isContextArchiveMcpPath` 命中后先走 `authorize`（API key 鉴权），再经 `contextArchiveConfigForApiKey` 解析出该 API key 对应的归档配置（匹配 `managedCompact` profile 则强制启用，匹配普通 profile 则禁用，否则沿用全局开关），最后调用 `handleContextArchiveMcpRequest`，把 `replayContextArchive` 作为执行器传入。

Sources: [request-handler.ts](packages/core/src/gateway/http/request-handler.ts#L164-L181), [context-archive.ts](packages/core/src/gateway/context-archive.ts#L376-L387)

## 安全边界与错误语义

归档子系统在多个层面贯彻最小权限与防泄露原则，其错误码体系也值得关注：

| 错误码 | 触发场景 |
| --- | --- |
| `ARCHIVE_SNAPSHOT_TOO_LARGE` | 请求体超过 `maxSnapshotBytes` |
| `ARCHIVE_INVALID_REQUEST` | 请求体非 JSON 对象、缺少 messages、或尾随未解析工具调用 |
| `ARCHIVE_NOT_AT_TURN_BOUNDARY` | 归档请求以未完成的 tool call / tool_use 结尾 |
| `ARCHIVE_NOT_FOUND` / `ARCHIVE_EXPIRED` / `ARCHIVE_NOT_READY` | 归档不存在、已过期、状态非 ready |
| `ARCHIVE_ACCESS_DENIED` | session token 校验失败（恒定时间比较） |
| `ARCHIVE_REPLAY_UNAVAILABLE` / `ARCHIVE_ROUTE_UNAVAILABLE` | 回放执行器缺失、快照未 finalize 路由 |
| `ARCHIVE_REPLAY_TIMEOUT` | 回放超时（`replayTimeoutMs`） |
| `ARCHIVE_REPLAY_TOOL_REQUIRED` | 回放响应要求工具调用（被拒绝） |
| `ARCHIVE_UPSTREAM_ERROR` / `ARCHIVE_EMPTY_ANSWER` | 上游非 2xx、无文本答案 |

`assertAppendableTurn` 在追加 task 前校验"回合边界"：若原始请求以 assistant 的未解析 `tool_calls` / `tool_use` 或 Responses 的 `function_call`/`computer_call`/`custom_tool_call` 结尾，则拒绝追加（`ARCHIVE_NOT_AT_TURN_BOUNDARY`），因为此时追加用户消息会破坏协议语义。token 校验使用 `crypto.timingSafeEqual` 做恒定时间比较，防止时序侧信道。回放时 `fallback` 强制关闭，防止归档查询意外触发模型链降级。

Sources: [protocol.ts](packages/core/src/gateway/context-archive/protocol.ts#L415-L436), [context-archive.ts](packages/core/src/gateway/context-archive.ts#L771-L788), [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L939-L951)

## 下一步阅读

归档子系统依赖网关请求流水线的 enrich 阶段与路由执行，建议按以下顺序继续深入：

- 理解请求如何进入流水线与协议识别：[网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)
- 理解回放时如何按原始路由走原供应商：[路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi)
- 理解归档快照的 route 信息如何关联凭据池：[凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi)
- 理解归档 SQLite 库与其他存储（请求日志、用量）的共生关系：[请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong)
- 理解 profile 配置文件生成机制（managedCompact 注入的宿主）：[CLI 入口与配置文件管理](23-cli-ru-kou-yu-pei-zhi-wen-jian-guan-li)