本页深入解析 Claude Code Router 的可观测性子系统，重点阐述请求日志（Request Log）与原始追踪（Raw Trace）两条数据采集路径的架构设计。核心问题在于：一个请求从网关入口到上游响应的完整生命周期，如何在**不阻塞网关事件循环**、**不泄露敏感信息**、**不受超大请求体拖累**的前提下被忠实记录，并最终汇入可查询、可分析的持久化存储。

本模块的代码集中在 `packages/core/src/observability/` 目录，构成一个相对独立的可观测性领域。它与上游的网关请求处理流水线（见 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)）以及下游的用量统计（见 [用量统计与计费归因](17-yong-liang-tong-ji-yu-ji-fei-gui-yin)）通过明确的边界协作：流水线负责"触发记录"，用量模块负责"消费 token 数据"。

Sources: [request-log-store.ts](packages/core/src/observability/request-log-store.ts#L1-L80)

## 架构总览：双写入路径与进程隔离

请求日志的采集并非单一入口，而是根据运行模式分化为两条路径。这种分化的根源在于核心网关可能以**独立子进程**方式运行（`spawnGatewayProcess` 产出的托管子进程），此时统一服务（unified server）与核心网关分属不同进程，需要一个跨进程的传输通道来汇拢追踪数据。

第一条路径是**直录（record）**：当统一服务与网关同进程时，请求流水线在响应完成后直接调用 `recordGatewayRequestLog`，将完整的 `RequestLogRecordInput` 入队。第二条路径是**原始追踪同步（raw-trace sync）**：核心网关子进程将原始追踪数据打包为 bundle，通过一个带 token 鉴权的 HTTP 端点 `POST /__ccr/raw-trace-sync` 投递到统一服务，由 `RawTraceSynchronizer` 落盘到 spool 目录后异步回放。

```mermaid
flowchart TB
    subgraph Producer["请求产生方"]
        Pipeline["请求流水线<br/>pipeline.ts"] -->|"recordGatewayRequestLog"| Runtime
        Core["核心网关子进程"] -->|"POST /__ccr/raw-trace-sync"| Sync["RawTraceSynchronizer"]
    end

    subgraph Runtime["RequestLogRuntime（主线程）"]
        Runtime["enqueueRecord / enqueueRawTrace"]
        Admission["RequestLogAdmissionStore<br/>准入账本 SQLite"]
        Queue["内存命令队列<br/>queueMaxBytes / queueMaxItems"]
    end

    subgraph Workers["Worker 线程池"]
        Writer["Writer Worker<br/>request-log-worker.js (mode=writer)"]
        Query["Query Worker<br/>request-log-worker.js (mode=query)"]
    end

    subgraph Storage["持久化层"]
        DB[("request-logs.sqlite<br/>request_logs / request_route_traces / request_route_hops")]
        Bodies[("request-log-bodies/<br/>sidecar 大体积文件")]
        Spool[("raw-trace-spool/<br/>inbox / staging / dead-letter")]
    end

    Pipeline --> Runtime
    Sync -->|"持久化 bundle"| Spool
    Sync -->|"enqueueRawTrace"| Runtime
    Runtime --> Admission
    Runtime -->|"批处理命令"| Writer
    Writer --> DB
    Writer --> Bodies
    Query -->|"list / getDetail / analyze"| DB
    Sync -->|"回放 replay"| Spool
```

Sources: [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L105-L198), [raw-trace-sync.ts](packages/core/src/observability/raw-trace-sync.ts#L164-L240)

## 准入账本：协调两条路径的去重与决策

一个逻辑请求可能同时触发直录路径与原始追踪路径（例如统一服务记录了请求头，而核心网关随后又回传了响应体）。若两条路径各自独立入队，就会产生重复记录或状态竞争。`RequestLogAdmissionStore` 正是为解决这一问题而设计的一块独立 SQLite 账本（`request-logs.sqlite.admissions.sqlite`），它以 `request_id` 为主键，记录了每个请求的**准入决策**：`accepted`、`bodyCapturePolicy`、`bodyCaptureMaxBytes` 以及 `state`（`pending` / `committed` / `rejected`）。

准入账本引入了一个关键的时间窗口概念。直录路径在 `enqueueRecord` 时调用 `rememberRecordAdmission` 写入一条 `pending` 状态的准入记录；当原始追踪稍后到达时，`enqueueRawTrace` 会通过 `readRecordAdmission` 查询这条记录，从而获知"该请求的 body 捕获策略与字节上限"已经由直录路径确定。反之，若原始追踪先到而直录尚未发生（`deferOutcomeUntilRecord` 场景），则会返回 `record_pending` 状态拒绝立即处理，等待直录记录最终落地。

准入账本的存储设计刻意采用了 `busy_timeout = 0` 与 WAL 日志模式——因为账本操作发生在网关主线程，任何阻塞式的 SQLite 竞争都可能拖垮事件循环，所以失败必须**立即抛出**，由 `RequestLogRuntime` 将精确的操作在异步重试队列中延后重放，而不是原地等待。

Sources: [request-log-admission-store.ts](packages/core/src/observability/request-log-admission-store.ts#L24-L100), [request-log-runtime.ts](packages/core/src/observability/request-log-runtime.ts#L246-L306)

## 运行时与背压：有界的异步写入队列

`RequestLogRuntime` 是采集路径的调度中枢，运行在网关主线程，但**从不直接触碰 SQLite**。它维护一个内存命令队列，将 `record` 与 `raw-trace-update` 两类命令累积成批，交由独立的 Writer Worker 线程持久化，查询则走另一个 Query Worker 线程。这种双 Worker 隔离保证了重量级的 SQLite 写入与聚合分析都不会阻塞网关的请求处理事件循环。

背压控制是运行时的核心职责之一。队列受四个硬性上限约束：`queueMaxBytes`（默认 128 MiB）、`queueMaxItems`（默认 2000）、`batchMaxBytes`（4 MiB）与 `batchMaxItems`（50）。当队列压力超过阈值时，系统采取**分级降级**而非简单丢弃的策略：

| 压力状态 | 处理行为 | 结果 |
|---|---|---|
| 普通成功请求 + 压力 ≥ 0.95 | 直接丢弃（`queue_full`） | 成功日志在高压下最先被牺牲 |
| 入队时体积超限 | 移除 body，仅记录元数据（`body_removed`） | 保留请求骨架，损失响应/请求体 |
| 队列完全满 | 拒绝并计数 `dropped` | 记录丢失但网关不阻塞 |
| 已关闭或 Writer 不可用 | 拒绝（`closed` / `writer_unavailable`） | 优雅停机期间的最终请求可能丢失 |

这种分级设计体现了"错误日志优先、成功日志可采样"的取舍：失败请求的诊断价值远高于成功请求，因此在资源紧张时，成功请求先被采样率（`requestLogSuccessSampleRate`）过滤，再被背压丢弃，而错误请求始终尽力保留。

Sources: [request-log-runtime.ts](packages/core/src/observability/request-log-runtime.ts#L108-L218), [request-log-runtime.ts](packages/core/src/observability/request-log-runtime.ts#L388-L420)

## 路由追踪：有界的 hop-by-hop 变更记录

请求日志的价值不仅在于"最终结果"，更在于**路由决策的过程**。`RequestRouteTraceRecorder` 实现了一个轻量级的事件记录器，用于捕获一个请求在网关内部经历的每一次"变异"（mutation）与"决策"（decision）。与直接快照请求体不同，它要求各个变异点**主动上报自己的路径与值**，通过 `changes` 数组描述发生了什么变化（例如 `protocol-adapter.route-input` 添加了 `/body/model` 字段），从而将追踪成本与上报的变更数量成正比，而非请求总大小。

该记录器通过多级预算实现有界性，确保恶意或超大的请求无法耗尽内存：

| 预算维度 | 上限 | 超限行为 |
|---|---|---|
| hop 总数 | 64 | 封存（seal），拒绝后续记录 |
| 每个 hop 的变更数 | 64 | 截断变更列表 |
| 单个字符串长度 | 1024 字符 | 截断 |
| 预览对象字节数 | 2 KiB | 截断 |
| 追踪总字节数 | 256 KiB | 封存并标记 `truncated` |

追踪记录器刻意**从不快照、解析或比较请求体**——这是与"原始追踪"数据形态的关键区分。路由追踪只关心"谁改了什么"，而 body 的完整内容属于请求日志的捕获范畴，二者通过 `finish({ captureBodyValues })` 的布尔参数在最终落库时决定是否合并 body 值。

Sources: [route-trace.ts](packages/core/src/observability/route-trace.ts#L33-L120), [route-trace.ts](packages/core/src/observability/route-trace.ts#L120-L200)

## 敏感信息防护与 Base64 压缩

请求日志会接触到 API 密钥、Authorization 令牌等高度敏感信息，防护机制分为两层。第一层是**请求头过滤**：`isSensitiveRequestLogHeaderName` 采用"白名单 + 模式匹配"的双保险策略，白名单覆盖 `authorization`、`cookie`、`x-api-key` 等常见头，模式匹配则通过正则识别任意 `*-token`、`*-secret`、`*-key` 形式的新增敏感头，实现**默认拒绝（fail-closed）**——供应商插件引入的任意新鉴权头名都会被自动拦截。

第二层是**请求体中的 Base64 图片压缩**。多模态请求常包含内联的 `data:image/...;base64,...` 图片负载，动辄数 MB，若原样写入 SQLite 会迅速撑爆存储。`compactBase64ImagePayloads` 直接在字节层面扫描（而非 `JSON.parse`），识别超过 16 KiB 的 Base64 图片段，替换为一个 JSON 安全的描述符 `[base64 image omitted from log; encoded_bytes=...]`。这种字节级扫描避免了在请求路径上为超大图片构造完整的 JS 字符串/对象图，是性能敏感场景下的关键取舍。

Sources: [sensitive-headers.ts](packages/core/src/observability/sensitive-headers.ts#L1-L24), [request-log-body.ts](packages/core/src/observability/request-log-body.ts#L1-L60)

## 持久化模型：SQLite 主表与 Sidecar 文件

落库层由 `RequestLogStore` 承担，运行在 Writer Worker 线程内。主表 `request_logs` 记录了每个请求的完整元数据：请求/响应头（JSON 序列化）、token 用量（`input_tokens` / `output_tokens` / `reasoning_tokens` / `cache_read_tokens` / `cache_write_tokens`）、成本（`cost_usd` 与 `pricing_json`）、凭据链（`credential_chain`）以及路由追踪的摘要字段（`route_trace_version` / `route_hop_count` / `route_attempt_count`）。

路由追踪的 hop 明细被拆分为两张关联表：`request_route_traces` 保存追踪的整体元数据与快照，`request_route_hops` 按 `seq` 顺序保存每个 hop 的 phase、name、kind、decision、target 与 changes。这种拆分允许列表查询时只读取摘要字段（避免解析海量 JSON），仅在用户展开某条日志的详情时才 JOIN 出完整 hop 链路。

请求体与响应体采用**混合存储策略**：小体积（< 160 KiB）的 body 以内联文本形式存入 `request_body_text` 列，大体积 body 则写入 `request-log-bodies/` 目录的 sidecar 文件，主表只保存 `request_body_ref` 引用。这种设计将 SQLite 的主数据文件保持紧凑，同时通过 `requestLogBodyChunkMaxBytes`（1 MiB）支持对超大 body 的分块读取。

```mermaid
erDiagram
    REQUEST_LOGS ||--o| REQUEST_ROUTE_TRACES : "request_log_id"
    REQUEST_LOGS ||--o{ REQUEST_ROUTE_HOPS : "request_log_id"
    REQUEST_LOGS {
        int id PK
        text request_id
        text model
        text provider
        int status_code
        int input_tokens
        real cost_usd
        text request_body_ref
        text response_body_ref
    }
    REQUEST_ROUTE_TRACES {
        int request_log_id PK
        int version
        text trace_json
        int hop_count
    }
    REQUEST_ROUTE_HOPS {
        int id PK
        int request_log_id FK
        int seq
        text phase
        text name
        text changes_json
    }
```

Sources: [request-log-store.ts](packages/core/src/observability/request-log-store.ts#L1330-L1445), [request-log-store.ts](packages/core/src/observability/request-log-store.ts#L600-L730)

## 原始追踪同步：跨进程的可靠投递

`RawTraceSynchronizer` 解决了核心网关子进程与统一服务之间的**可靠投递**问题。核心网关将追踪数据打包成 bundle，携带 `x-ccr-raw-trace-token` 鉴权头投递到同步端点。同步器收到 bundle 后，先将其**持久化到 spool 目录**（`.ccr-inbox/`），再向生产者返回 `202 accepted` 确认——这一"先落盘、后确认"的顺序保证了即使统一服务随后崩溃，bundle 也不会丢失。

spool 目录采用三级目录结构管理生命周期：

- **`.ccr-inbox/`**：已持久化但尚未成功写入数据库的 bundle 队列，由定时回放（默认 1 秒间隔）驱动。
- **`.ccr-staging/`**：回放过程中临时移动的 bundle，防止进程中断造成半写入状态。
- **`.ccr-dead-letter/`**：重试超过上限（默认 2 万次）或超过最大保留期（48 小时）的 bundle，进入死信队列等待人工排查。

回放过程受 `replayMaxBundlesPerPass`（100）与 `replayTimeBudgetMs`（25 毫秒）双重约束，确保批处理不会在一次事件循环 tick 中阻塞过久。死信目录同样受容量上限（500 个 bundle / 512 MiB）与保留期（7 天）约束，防止磁盘被无限期的失败 bundle 占满。

Sources: [raw-trace-sync.ts](packages/core/src/observability/raw-trace-sync.ts#L120-L175), [raw-trace-sync.ts](packages/core/src/observability/raw-trace-sync.ts#L200-L280)

## 配置开关与采样策略

请求日志的启停由 `observability` 配置块控制，默认**关闭**（`requestLogs: false`），需要用户显式开启。值得注意的联动关系是：`agentAnalysis`（智能体分析）开启时也会隐式启用请求日志，因为智能体分析完全建立在请求日志的数据之上。

```typescript
// default-config.ts 中的默认值
observability: {
  requestLogs: false,
  agentAnalysis: false,
  requestLogBodyCapture: "all",     // all | errors | none
  requestLogMaxBodyBytes: 50 MiB,
  requestLogSuccessSampleRate: 1,   // 0~1，成功请求采样率
}
```

三个关键配置项决定了采集行为：

| 配置项 | 作用 | 默认值 |
|---|---|---|
| `requestLogBodyCapture` | body 捕获策略：`all` 全捕获、`errors` 仅错误、`none` 不捕获 | `all` |
| `requestLogMaxBodyBytes` | 单个 body 的最大字节数，硬上限 50 MiB | 50 MiB |
| `requestLogSuccessSampleRate` | 成功请求的采样率，用于降低存储开销 | 1（全量） |

采样采用基于 `requestId` 的 **FNV-1a 哈希**实现，保证同一请求在多次判定中结果一致（幂等），且分布均匀。成功请求的过滤发生在直录路径的 `recordGatewayRequestLog` 调用之前——若请求未通过采样，会调用 `markGatewayRequestLogDropped` 在准入账本中标记 `record_dropped`，从而阻止后续原始追踪对该请求的"复活"。

Sources: [config.ts](packages/core/src/config/config.ts#L981-L995), [raw-trace-sync.ts](packages/core/src/observability/raw-trace-sync.ts#L1433-L1500)

## 模型归因与流式响应解析

请求日志需要准确回答"这次请求实际使用了哪个模型"与"响应中返回了哪个模型"这两个问题，而答案往往隐藏在请求路径、请求体或 SSE 流式响应中。`requestLogRequestedModel` 优先从 URL 路径中解析模型（如 `/v1/messages` 之外的自定义路由），失败后回退到解析请求体 JSON 中的 `model` 字段。`requestLogResponseModel` 则需处理两种响应形态：直接 JSON 响应（如 Anthropic 的 `model` 字段）与 SSE 流式响应（逐行解析 `data:` 前缀的 JSON 片段），后者需要遍历所有事件行以捕获模型字段。

`isStream` 的判定同样依赖多信号推理：结合路径特征、请求体的编码、响应头的 `content-type` 等多个维度，推断该请求是否为流式传输。这一推断结果直接决定了后续 token 用量解析的策略——流式响应需要在 SSE 事件流中逐段累加 usage 数据，而非流式响应则直接从单一 JSON 对象提取。

Sources: [request-log-model.ts](packages/core/src/observability/request-log-model.ts#L1-L69), [request-log-store.ts](packages/core/src/observability/request-log-store.ts#L530-L600)

## 查询接口与智能体分析

持久化的日志通过 `RequestLogRuntime` 的查询方法暴露给上层，包括 `list`（分页列表 + 过滤选项）、`getDetail`（单条详情 + 路由 hop 链）、`getBodyChunk`（大 body 分块读取）与 `analyze`（智能体聚合分析）。这些查询全部路由到 Query Worker 线程，避免与 Writer 竞争 SQLite 写锁。

`analyze` 是建立在请求日志之上的**聚合分析层**，它将扁平化的请求日志重构为有意义的智能体会话：通过解析工具调用与子智能体（subagent）的关联，生成 sessions（会话）、agents（智能体）、tools（工具）、subagents（子智能体）等多维度的聚合视图。分析结果带 revision 缓存——每次写提交递增 revision，Query Worker 检测到 revision 变化时主动失效缓存，保证分析快照与写入进度的一致性。

UI 与 Electron 主进程通过 IPC 通道消费这些查询能力：`ccr:app:get-request-logs`、`ccr:app:get-request-log-detail`、`ccr:app:get-request-log-body-chunk`、`ccr:app:get-agent-analysis` 等通道在管理服务层（`management-server.ts`）直接转发到 `request-log-store` 的对应函数。

Sources: [request-log-runtime.ts](packages/core/src/observability/request-log-runtime.ts#L306-L340), [ipc-channels.ts](packages/core/src/contracts/ipc-channels.ts#L8-L25)

## 数据流时序：从请求到可查询日志

综合上述各组件，一条请求的完整记录生命周期可以概括为以下时序。直录路径的时序相对简单，而原始追踪路径则涉及跨进程的异步投递与回放，体现了两阶段提交式的可靠性设计：

```mermaid
sequenceDiagram
    participant P as 请求流水线
    participant RT as RequestLogRuntime
    participant AS as AdmissionStore
    participant WW as Writer Worker
    participant DB as SQLite
    participant CG as 核心网关子进程
    participant RS as RawTraceSynchronizer

    Note over P,CG: 直录路径（同进程）
    P->>RT: recordGatewayRequestLog
    RT->>AS: rememberRecordAdmission (pending)
    RT->>RT: 入队 + 背压检查
    RT->>WW: 批量 writeBatch
    WW->>DB: INSERT request_logs + hops
    WW->>AS: markCommitted

    Note over CG,RS: 原始追踪路径（跨进程）
    CG->>RS: POST /__ccr/raw-trace-sync
    RS->>RS: 持久化到 .ccr-inbox
    RS-->>CG: 202 accepted (durable)
    RS->>RT: enqueueRawTrace (回放)
    RT->>AS: readRecordAdmission
    RT->>WW: raw-trace-update 命令
    WW->>DB: UPDATE request_logs（补全 body/结果）
```

这一设计的关键洞察在于：**直录路径负责"骨架"，原始追踪路径负责"血肉"**。直录在请求完成时立即写入元数据与路由追踪（骨架），而响应体、最终状态码等"结果"数据可能由原始追踪异步补全。准入账本通过 `request_id` 将两条路径的写入串行化，确保骨架先于血肉落地，且二者不会产生重复的 body 捕获。

Sources: [request-log-store.ts](packages/core/src/observability/request-log-store.ts#L407-L460), [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L240-L280)

## 小结

请求日志与原始追踪子系统通过"准入账本协调双路径、双 Worker 隔离读写、sidecar 文件分流大体积数据、spool 目录保证跨进程可靠投递"四层设计，在网关事件循环零阻塞的前提下实现了完整的请求可观测性。理解本模块后，建议继续阅读 [用量统计与计费归因](17-yong-liang-tong-ji-yu-ji-fei-gui-yin)，了解 token 数据如何从请求日志中被提取、归一并折算为成本；或回看 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)，理解触发记录的流水线各阶段如何与路由追踪的 phase 划分对应。