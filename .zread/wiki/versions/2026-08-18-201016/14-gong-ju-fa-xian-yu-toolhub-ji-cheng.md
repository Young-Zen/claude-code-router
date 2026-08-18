本页聚焦于 CCR 的「工具发现」能力——即如何在运行时动态枚举外部 MCP 服务器所暴露的工具，并借助一个名为 **ToolHub** 的元 MCP 服务器，让智能体能够根据用户任务语义「检索 → 选择 → 调用」这些懒加载的工具。ToolHub 的核心价值在于将数百个潜在工具从「急切加载（eager loading）」的负担中解放出来，改为「渐进式披露（progressive disclosure）」：只有当任务真正需要某个外部能力时，才通过一个 LLM 驱动的解析流程定位并加载对应工具。这与 [Fusion 视觉与网络搜索 MCP](13-fusion-shi-jue-yu-wang-luo-sou-suo-mcp) 中的内置工具注入机制形成互补——前者面向静态内置能力，后者面向动态外部能力。

Sources: [toolhub-config.ts](packages/core/src/mcp/toolhub-config.ts#L5-L10)

## 整体架构：三层职责分离

工具发现与 ToolHub 集成在代码层面被清晰划分为三个彼此独立却又协作的层次。理解这个分层是理解整个能力的关键：最底层是**传输层的工具发现**，负责用标准 MCP 协议向任意服务器发起 `tools/list` 请求；中间层是**ToolHub 运行时**，作为一个独立的 stdio MCP 服务器进程，聚合所有后端服务器的工具目录并进行语义检索；最上层是**网关集成**，将 ToolHub 服务器作为一个普通 MCP 服务器注入到编译后的配置中，并向 Claude Code 注入系统指令引导其调用。

```mermaid
flowchart TB
    subgraph L1["第一层：传输工具发现"]
        TD["tool-discovery.ts<br/>listMcpServerTools()"]
        S1["stdio 子进程"]
        S2["streamable-http"]
        S3["legacy sse"]
        TD --> S1
        TD --> S2
        TD --> S3
    end

    subgraph L2["第二层：ToolHub 运行时（独立 stdio MCP 进程）"]
        RT["toolhub-mcp.ts<br/>ToolHubRuntime"]
        RG["ToolHubRegistry<br/>目录聚合 + 缓存"]
        LLM["OpenAiToolHubSearchAgent<br/>LLM 语义检索"]
        LOCAL["本地回退匹配<br/>scoreLocalCatalogMatch"]
        CL["Sse/Http/Stdio McpClient"]
        RT --> RG
        RT --> LLM
        RT --> LOCAL
        RG --> CL
    end

    subgraph L3["第三层：网关集成"]
        CC["config-compiler.ts<br/>toolHubMcpServer()"]
        PL["claude-code-router-plugin.ts<br/>injectClaudeCodeToolHubInstructions()"]
        RH["request-handler.ts<br/>browser-automation 端点"]
    end

    CC -->|"编译为 mcpServers 条目"| RT
    PL -->|"注入系统指令"| RT
    TD -.->|"供 UI/IPC 手动探测"| L3

    style L1 fill:#f0f4f8
    style L2 fill:#eef7ee
    style L3 fill:#fdf6ec
```

第一层与第二层之间有一个微妙的职责区分：`tool-discovery.ts` 提供的是**一次性、无状态的探测**，服务于管理界面（Web 管理服务与 Electron IPC）中「保存 MCP 服务器前先验证工具列表」的交互场景；而 `toolhub-mcp.ts` 内部自己实现了一套功能等价但**有状态的客户端**（`SseMcpClient`/`HttpMcpClient`/`StdioMcpClient`），用于持续维持与后端服务器的连接并缓存目录。二者协议逻辑高度相似（`initialize` → `notifications/initialized` → `tools/list`），但生命周期与缓存策略不同。

Sources: [tool-discovery.ts](packages/core/src/mcp/tool-discovery.ts#L34-L47) [management-server.ts](packages/core/src/web/management-server.ts#L344-L355) [ipc.ts](packages/electron/src/main/ipc.ts#L145-L145)

## 配置模型：`toolHub` 配置段

ToolHub 的开关与参数全部收敛在配置对象的 `toolHub` 字段中。默认情况下 `enabled` 为 `false`，意味着这是一个**显式启用的能力**。配置结构由 `ToolHubConfig` 类型定义，包含六个字段，其中 `llm` 是决定检索质量的核心——它指定了用于语义检索的模型、API Key 与 base URL（默认为 OpenAI 兼容端点）。

Sources: [app.ts](packages/core/src/contracts/app.ts#L929-L936)

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `false` | ToolHub 总开关，关闭时不注入任何相关服务器 |
| `browserAutomation` | `boolean` | `false` | 是否启用内置浏览器自动化后端服务器（`ccr-browser-automation`） |
| `llm` | `ToolHubLlmConfig` | `{}` | 语义检索模型配置，含 `apiKey`/`baseUrl`/`model` |
| `mcpServers` | `GatewayMcpServerConfig[]` | `[]` | 需要被 ToolHub 聚合的外部后端 MCP 服务器列表 |
| `maxTools` | `number` | `10` | 单次解析最多返回的工具数量（被限制在 1–20 之间） |
| `requestTimeoutMs` | `number` | `60000` | 解析请求的超时上限（被限制在 8000–300000 之间） |

配置解析在 `parseToolHub` 中完成，它对 `maxTools` 与 `requestTimeoutMs` 做了硬性的边界钳制（clamp），防止不合理配置导致资源耗尽。值得注意的是，解析器同时兼容 `toolHub` 与旧式 `tool_hub` 两种键名，体现了向后兼容的考量。

Sources: [default-config.ts](packages/core/src/config/default-config.ts#L222-L233) [config.ts](packages/core/src/config/config.ts#L999-L1043)

### 后端服务器聚合策略

ToolHub 并不直接使用 `toolHub.mcpServers`，而是通过 `toolHubBackendServers` 函数聚合多路来源。这是一个关键的设计决策：ToolHub 的「后端服务器」既包括用户显式在 `toolHub.mcpServers` 中声明的服务器，也包括 `agent.mcpServers` 中的服务器，还可能包含内置的浏览器自动化服务器。

Sources: [toolhub-config.ts](packages/core/src/mcp/toolhub-config.ts#L33-L47)

```mermaid
flowchart LR
    A["agent.mcpServers"] --> MERGE["toolHubBackendServers()"]
    B["toolHub.mcpServers"] --> MERGE
    C["内置 ccr-browser-automation<br/>(需 browserAutomation=true)"] --> MERGE
    D["extraServers（插件等）"] --> MERGE
    MERGE --> F["filter(isToolHubBackendServer)"]
    F --> G["生成 ToolHub 运行时 env<br/>TOOLHUB_MCP_SERVERS_JSON"]
```

内置的浏览器自动化服务器只有在**同时满足**「`browserAutomation` 为真」且「存在网关端点」两个条件时才会被加入。它指向网关自身的 `/__ccr/browser-automation/mcp` 路径，意味着浏览器自动化能力由 CCR 网关自身托管，而非外部服务。该服务器的握手超时被显式设为 10 分钟（`600000ms`），以应对浏览器启动的冷启动延迟。

Sources: [toolhub-config.ts](packages/core/src/mcp/toolhub-config.ts#L49-L71)

## ToolHub 运行时：从 stdio 进程到工具调用

ToolHub 以**独立的 stdio MCP 服务器进程**形式运行，入口是 `toolhub-mcp.ts`。它通过 `process.stdin` 读取上游（Claude Code 或网关）发来的 JSON-RPC 消息，自动识别 `content-length` 与 `newline-json` 两种消息帧格式，并维护一个单例的 `ToolHubRuntime` 实例。整个进程的对外契约只有三个 MCP 方法：`initialize`、`tools/list` 与 `tools/call`。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L208-L223) [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L298-L338)

### 元工具契约：`resolve` 与 `invoke`

ToolHub 对外暴露的不是后端服务器的原始工具，而是两个**元工具（meta tool）**：`tool_hub.resolve` 与 `tool_hub.invoke`。`resolve` 接收一个任务描述，返回匹配的工具目录条目与执行计划；`invoke` 接收一个已被解析加载的工具名，将其代理到真正的后端服务器执行。这一「两级调用」模式是渐进式披露的核心——智能体先 `resolve` 发现能力，再 `invoke` 执行能力。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L345-L355)

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant TH as ToolHub (stdio MCP)
    participant BE as 后端 MCP 服务器

    CC->>TH: tools/call tool_hub.resolve { task }
    TH->>BE: tools/list (发现/刷新目录)
    BE-->>TH: 工具定义列表
    TH->>TH: LLM 语义检索 / 本地回退
    TH-->>CC: selectedTools + executionPlanJs
    CC->>TH: tools/call tool_hub.invoke { tool, args }
    TH->>BE: tools/call { remoteToolName, args }
    BE-->>TH: 工具执行结果
    TH-->>CC: 结果（透传）
```

`invoke` 具有**会话级的门禁机制**：只有当某个工具在本次会话中已被 `resolve` 显式加载过（`loadedTools` 集合中存在），才允许调用，否则返回 `TOOL_NOT_RESOLVED` 错误。这防止了智能体绕过解析流程直接调用未知工具，保证了「先检索、后执行」的语义闭环。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L446-L466)

### 目录聚合与命名空间

后端服务器发现的每个原始工具都会被 `ToolHubRegistry` 规范化成一个 `CatalogEntry`，并赋予一个全局唯一的命名空间化名称 `mcp.<namespace>.<remoteToolName>`。命名空间通过 `serverNamespaces` 函数在多个服务器名之间去重分配，确保同名工具来自不同服务器时不会冲突。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L851-L882)

每个 `CatalogEntry` 携带丰富元数据，包括 `alias`（用于模糊匹配的标识符别名）、`canonicalName`、`invocation`（副作用与工作流模式的推断结果）以及 `status`（`online`/`offline`/`unknown`）。其中 `inferInvocation` 通过**启发式关键词匹配**判断一个工具是否具有副作用（如 `create`、`delete`、`publish` 等动词），以及是否为「仅工作流」模式（如 `batch`、`foreach`、`iterate` 等关键词）。这一副作用标记在 `resolve` 阶段被用于过滤——当约束 `allowSideEffects === false` 时，具有副作用的工具会被排除。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L2550-L2582)

### 目录缓存与持久化

工具发现是昂贵的操作（尤其对 stdio 服务器需要冷启动子进程），因此 ToolHub 实现了**双层缓存**：内存层的 `entries` Map 缓存了每个服务器的在线状态与工具列表，磁盘层的 `toolhub-cache.json` 则持久化发现结果（通过 SHA-256 配置哈希作为失效依据）。`discoveryCacheMaxAgeMs`（10 秒）控制内存缓存的刷新窗口，配置哈希变化会触发重新发现。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L841-L849) [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L2701-L2735)

## 语义检索：LLM 驱动与本地回退的双轨制

`resolve` 的核心是 `executeFreshResolve`，它采用**双轨制检索策略**：首选由 `OpenAiToolHubSearchAgent` 驱动的 LLM 语义检索，一旦失败或超时则退回到 `resolveCatalogLocally` 的本地关键词匹配。这种「先精确、后兜底」的设计保证了即使在没有配置 LLM 或 LLM 服务不可用时，ToolHub 仍能基于简单的文本匹配返回一个次优但可用的结果。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L468-L518)

```mermaid
flowchart TB
    START["resolve(task)"] --> CHECK{"有最近解析缓存?"}
    CHECK -->|是| RETURN["直接返回已解析工具"]
    CHECK -->|否| LLM["resolveCatalogWithLlm()<br/>OpenAiToolHubSearchAgent"]
    LLM -->|成功| MERGE["合并确定性工具<br/>+ 伴生工具扩展"]
    LLM -->|失败/超时| LOCAL["resolveCatalogLocally()<br/>本地关键词评分匹配"]
    LOCAL --> MERGE
    MERGE --> FILTER{"allowSideEffects === false?"}
    FILTER -->|是| STRIP["过滤副作用工具"]
    FILTER -->|否| BUILD["构建 executionPlanJs + nextAction"]
    STRIP --> BUILD
    BUILD --> OUT["返回 ResolveOutput"]
```

### LLM 检索代理：AST 辅助的工具引用收集

`OpenAiToolHubSearchAgent` 是检索质量的关键。它并非简单地让模型「从列表里挑工具」，而是要求模型先**生成一段 TypeScript 工作流草图（workflow sketch）**，再通过一个名为 `tree_sitter_collect_tool_references` 的工具调用（由 `ToolReferenceAnalyzer` 实现）用 AST 解析从草图中精确收集被引用的工具标识符。这个「先写代码、再静态分析」的两阶段设计大幅提高了工具选择的精确度，避免了模型「幻觉」出不存在的工具名。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L1458-L1489) [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L1524-L1561)

检索过程是一个**多轮迭代循环**，受 `deadlineAt` 总超时约束。每一轮调用 OpenAI 兼容接口，模型可以选择调用 tree-sitter 工具来收集代码引用，或者返回包含 `summary`/`steps`/`workflowSketch`/`toolNames` 的最终 JSON。如果模型返回的 JSON 无法解析、或解析出的工具数收敛为零，会触发「精炼反馈」（refinement feedback）继续下一轮迭代，直到超时或收敛。温度被固定为 `0`，保证检索结果的确定性。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L1509-L1640)

### 本地回退：评分匹配

当 LLM 检索失败时，`resolveCatalogLocally` 采用经典的文本评分策略：将任务文本与每个工具的名称、标题、描述进行分词匹配，结合一组「确定性偏好工具」的加权评分，取分数最高者。这一回退路径虽然不如 LLM 检索精确，但保证了 ToolHub 的**可用性下限**。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L556-L591) [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L2304-L2331)

## 执行计划与伴生工具扩展

`resolve` 的产出不仅是工具列表，还包括一个**执行计划**——`executionPlanJs`（以及等价的 `workflowSketch`）。这是一段 JavaScript 代码，用于向调用方传达工具调用之间的**依赖顺序**：`await` 表示串行依赖（后一个调用必须等前一个结果），而分组在同一个 `Promise.all` 中的 `callTool` 调用则可以并行发出。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L2507-L2542)

此外，`expandToolBundleWithCompanionTools` 会基于启发式规则为选中的工具**自动附加伴生工具**——例如当选择了浏览器自动化相关的导航工具时，可能连带加载其依赖的登录或截图工具。这一「工具束（tool bundle）」扩展机制让解析结果更加完整，减少智能体因缺少前置工具而陷入死循环的概率。

Sources: [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L2441-L2487)

## 网关集成：编译注入与系统指令

ToolHub 服务器最终通过 `toolHubMcpServer` 函数被编译进网关的 MCP 服务器列表。当 `toolHub.enabled` 为真且存在后端服务器时，该函数生成一个 stdio 类型的 MCP 服务器条目，其命令为 `process.execPath`（即 Electron 或 Node 自身），参数为打包后的 `toolhub-mcp.js` 入口路径，并通过环境变量传递所有后端服务器配置（`TOOLHUB_MCP_SERVERS_JSON`）与 LLM 配置。

Sources: [fusion-config.ts](packages/core/src/mcp/fusion-config.ts#L193-L210) [toolhub-config.ts](packages/core/src/mcp/toolhub-mcp.ts#L104-L117)

在 `config-compiler.ts` 中，ToolHub 服务器与外部 MCP 服务器存在**互斥的替换关系**：一旦 ToolHub 被启用，外部 MCP 服务器列表（`agent.mcpServers` 与 `toolHub.mcpServers`）就不再作为独立条目注入，而是全部成为 ToolHub 的后端，由 ToolHub 统一代理。这解释了为何 ToolHub 是「能力聚合器」而非「并列的又一个 MCP 服务器」。

Sources: [config-compiler.ts](packages/core/src/gateway/core-runtime/config-compiler.ts#L91-L102)

### Claude Code 系统指令注入

对于 Claude Code 客户端，网关会在请求进入时通过 `injectClaudeCodeToolHubInstructions` 动态注入系统指令。这些指令明确要求模型：在遇到「外部服务、已安装 MCP 能力、业务 API、订单、优惠券、账户」等非本地能力诉求时，**必须**先调用 `resolve` 工具，而不能仅凭急切加载的工具列表就声称「没有此能力」。指令还会根据实际注入的工具名动态适配（因为不同客户端的工具命名前缀可能不同，如 `mcp__ccr-toolhub__tool_hub_resolve`）。

Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L756-L773)

```mermaid
flowchart LR
    REQ["Claude Code 请求"] --> PLUGIN["claude-code-router-plugin.ts"]
    PLUGIN --> CHECK{"toolHub.enabled<br/>& body.tools 存在?"}
    CHECK -->|否| PASS["原样转发"]
    CHECK -->|是| DETECT["claudeCodeToolHubToolNames()<br/>识别 resolve/invoke 工具名"]
    DETECT --> INJECT["appendSystemInstruction()<br/>注入 ToolHub 调用指引"]
    INJECT --> FORWARD["转发到上游模型"]
```

## 传输工具发现：三种协议的探测

`tool-discovery.ts` 的 `listMcpServerTools` 是管理界面的独立探测入口，支持三种传输协议的统一抽象。它同样遵循 MCP 标准握手流程，但对协议细节做了健壮性处理——例如 streamable-http 探测失败时自动回退到 legacy SSE 探测。

Sources: [tool-discovery.ts](packages/core/src/mcp/tool-discovery.ts#L34-L47)

| 传输协议 | 探测方式 | 关键实现 |
| --- | --- | --- |
| `stdio` | 启动子进程，读写 `content-length` 或 `newline-json` 帧 | `listStdioMcpServerTools`，带超时与 stderr 诊断 |
| `streamable-http` | POST JSON-RPC，维护 `mcp-session-id` 会话 | `listStreamableHttpMcpServerTools` |
| `sse` | GET 建立 SSE 流获取 `endpoint`，再 POST 消息 | `listLegacySseMcpServerTools`（作为 http 的回退） |

stdio 探测的细节值得关注：它通过 `spawn` 启动子进程，用 `Map` 维护未决请求的 ID 关联，支持 `content-length` 与 `newline-json` 两种消息帧格式的自动识别，并在服务器提前退出或超时时捕获 stderr 尾部（最多 4000 字节）作为错误诊断信息。这一探测逻辑与 ToolHub 运行时内部的 `StdioMcpClient` 高度对称，只是前者一次性、后者常驻。

Sources: [tool-discovery.ts](packages/core/src/mcp/tool-discovery.ts#L49-L150) [toolhub-mcp.ts](packages/core/src/mcp/toolhub-mcp.ts#L1220-L1348)

## 小结与阅读建议

工具发现与 ToolHub 集成的本质，是将「静态的工具列表」转化为「动态的能力检索」：通过独立的 stdio MCP 进程聚合外部服务器目录，用 LLM 语义检索（辅以 AST 精确解析与本地回退）匹配任务，再通过 `resolve`/`invoke` 两级元工具实现渐进式的能力披露。这一设计让智能体无需在每次对话中加载数百个工具，而是按需检索、按需调用。

如需进一步理解 ToolHub 与其他能力扩展的关系，建议阅读 [Fusion 视觉与网络搜索 MCP](13-fusion-shi-jue-yu-wang-luo-sou-suo-mcp)（了解内置工具的注入机制），以及 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)（理解 `injectClaudeCodeToolHubInstructions` 在请求流水线中的位置）。对于 ToolHub 与模型自动刷新、账户服务的协同，可参考 [账户服务与模型自动刷新](12-zhang-hu-fu-wu-yu-mo-xing-zi-dong-shua-xin)。