本页深入剖析 CCR 网关在多供应商、多协议场景下最核心的一层能力：**协议适配**与**模型重写**。协议适配解决的是「同一网关入口如何识别并规范化 Anthropic、OpenAI、Gemini 等多种上游协议」的问题；模型重写解决的是「请求/响应中的 `model` 字段如何在路由决策、供应商选择、凭据绑定、流式响应四个环节被安全且可追踪地改写」的问题。二者共同构成 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian) 中「路由」与「上游执行」两个阶段之间的关键桥梁。

本文属于解释型文档，读者需已理解 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 中描述的模型注册表与路由规则编译，以及 [路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi) 中描述的路由决策产出。文中所有引用均以精确行号指向源码，便于读者对照验证。

## 协议识别与入口规范化

网关需要在 `POST` 请求进入路由前判定其协议类型，这决定了后续「模型在 body 还是 path」的适配策略。协议识别集中在 `requestProtocolForPath` 与 `shouldApplyGatewayRouting` 两个纯函数中，通过路径特征匹配五类协议：`anthropic_messages`、`openai_chat_completions`、`openai_responses`、`gemini_generate_content`、`gemini_interactions`。

```mermaid
flowchart LR
    subgraph 协议识别
        A[POST 请求路径] --> B{路径模式匹配}
        B -->|/v1/messages| C[anthropic_messages]
        B -->|/chat/completions| D[openai_chat_completions]
        B -->|/responses| E[openai_responses]
        B -->|models/:generateContent| F[gemini_generate_content]
        B -->|/interactions| G[gemini_interactions]
    end
    C & D & E & F --> H{shouldApplyGatewayRouting}
    G --> I{仅允许 /interactions 根路径}
    H --> J[进入网关路由]
    I --> J
```

识别采用「后缀容忍」策略：`/messages`、`/v1/messages`、以及任何以 `/v1/messages` 结尾的路径（如 `/proxy/v1/messages`）都被归一化为同一种协议。Gemini 的 `generateContent` 与 `streamGenerateContent` 通过不区分大小写的正则匹配被归并为同一协议，而 `interactions` 协议则在路由应用层额外限制为仅根路径（`/v1/interactions` 或 `/v1beta/interactions`），子资源如 `/interactions/{id}/cancel` 不参与网关路由。单元测试覆盖了所有公开端点形态的识别结果。

Sources: [protocol-endpoints.ts](packages/core/src/routing/protocol-endpoints.ts#L3-L31)

## 模型位置适配：Path 与 Body 的双向转换

不同协议放置模型的方式不同：Anthropic 与 OpenAI 将 `model` 放在 JSON body 中，而 Gemini 的 `generateContent` 将模型编码进 URL 路径（`/v1beta/models/{model}:generateContent`）。为了让路由引擎能统一地从 `body.model` 读取与改写模型，网关在路由前执行一次**路径→body 提升**，在路由后执行一次**body→路径还原**。

`adaptRouteRequestBody` 通过 `routeModelFromPath` 提取 Gemini 路径中的模型名（含 `decodeURIComponent` 容错），若提取成功则把模型注入 body 并标记 `modelLocation: "path"`；否则原样返回并标记为 `"body"`。路由完成后，`restoreRouteRequestBody` 依据该标记决定是否从 body 中删除注入的 `model` 字段，避免将不属于 Gemini 协议的字段泄漏给上游。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant P as Pipeline
    participant R as 路由引擎
    participant U as 上游
    C->>P: POST /v1beta/models/gemini-2.5-pro:generateContent
    P->>P: adaptRouteRequestBody<br/>path model → body.model, 标记 path
    P->>R: routeRequest(body.model 已就绪)
    R-->>P: routed.body（model 可能已被改写）
    P->>P: restoreRouteRequestBody<br/>若标记为 path 则删除 body.model
    P->>U: 请求按 URL 与 body 还原
```

模型还原到 URL 的动作发生在更下游的上游执行器中：`rewriteRouteModelInUrl` 仅在 URL 匹配 Gemini `generateContent` 模式时才用 `encodeURIComponent` 重写路径中的模型段，并显式重置正则的 `lastIndex` 以规避共享全局正则的状态污染。这种「提升—路由—还原—URL 重写」四段式设计，使路由引擎完全不必感知 Gemini 的路径语义。

Sources: [protocol-adapter.ts](packages/core/src/routing/protocol-adapter.ts#L1-L54)

## 路由重写的编译与安全防护

路由规则中的 `rewrite`/`rewrites` 字段是模型重写的声明式入口。每条重写描述为「对请求的某条路径执行某种操作」，支持六种操作：`set`、`delete`、`array-append`、`array-prepend`、`array-remove`、`array-replace`。重写的目标路径必须形如 `request.body.*` 或 `request.header[s].*`，且编译阶段会施加三层防护。

第一层是**作用域与路径防护**：路径必须以 `request` 开头，`__proto__`、`constructor`、`prototype` 等不安全段被一律拒绝，防止原型链污染攻击。第二层是**受保护请求头防护**：`authorization`、`api-key`、`x-api-key`、`host`、`cookie`、`content-length`、`x-goog-api-key` 等敏感头，以及所有 `x-auth-`、`x-ccr-` 前缀的网关内部头，均不允许被重写；脚本重写（`allowScript` 场景）会放宽这一限制，但配置重写始终强制。第三层是**JSON 值合法性防护**：重写值必须是可 JSON 序列化的纯数据，嵌套对象也递归校验，杜绝函数或循环引用进入请求体。

```mermaid
flowchart TD
    A[RouterRuleRewrite] --> B[compileRouteRewrite]
    B --> C{key 以 request 开头?}
    C -->|否| X[error: 路径非法]
    C -->|是| D{含不安全段?}
    D -->|是| X
    D -->|否| E{作用域判定}
    E -->|header/s| F{命中受保护头?}
    F -->|是| X
    F -->|否| G[scope=headers]
    E -->|body| H[scope=body]
    G & H --> I{操作合法且值完整?}
    I -->|否| X
    I -->|是| J[CompiledRouteRewrite]
```

配置值与脚本值在编译时采用不同的字面量解析策略：配置值默认按 `parseRewriteLiteral` 将字符串智能解析为布尔、数字、JSON 对象等类型，唯独 `request.body.model` 走 `normalizeRouteSelector` 以支持 `provider,model` 逗号写法归一化为 `provider/model`；脚本值则保持原始 JSON 类型，仅要求操作与键合法。这种区分使配置文件更易写，而脚本则获得精确的类型控制。

Sources: [rewrite.ts](packages/core/src/routing/rewrite.ts#L1-L146)

## 重写执行与路由追踪

编译后的重写通过 `applyCompiledRouteRewrite` 作用于请求。该函数对 headers 作用域执行简单的赋值/删除；对 body 作用域则先读旧值、执行操作、再读新值，并以 JSON Pointer 编码产出 `RequestRouteTraceChange`，供路由追踪记录器（`RequestRouteTraceRecorder`）捕获「变更前/后」的完整差异。`setPathValue` 会在写入过程中自动创建中间容器（数组索引段后建数组、否则建对象），`deletePathValue` 支持对数组元素的 `splice` 删除，`arrayElementMatches` 实现了对象/数组的深度递归匹配以支撑 `array-remove` 与 `array-replace`。

在 `ClaudeCodeRouterPlugin` 的路由决策阶段，模型选择与重写存在明确的优先级关系：若决策已选定模型（`selectedModel`），则跳过所有 `body.model` 类型的重写，避免重写覆盖路由结果；其余重写依次执行，每条产出一个独立的追踪记录，命名遵循 `customer.rewrite:{operation}:{key}` 模式。最终 `routedModel` 取自决策模型或改写后的 `body.model`。

```mermaid
flowchart LR
    A[路由决策] --> B{有 selectedModel?}
    B -->|是| C[跳过 body.model 重写]
    B -->|否| D[执行全部重写]
    D --> E[applyCompiledRouteRewrite]
    E --> F[产出 RequestRouteTraceChange]
    C --> G[routedModel = 决策模型]
    D --> H[routedModel = 改写后 body.model]
```

编译器在编译阶段即通过 `effectiveBodyModelRewriteValue`（提取 `body.model` 的最终 `set` 值）与 `effectiveTargetProviderName`（提取 `x-target-provider` 等目标供应商头）预解析重写的模型与供应商归属，并在模型与目标供应商冲突时产出 `rule-provider-model-conflict` 诊断。这一「编译期预检」使配置错误在请求到达前即被暴露，而非在上游调用时才发现。

Sources: [rewrite.ts](packages/core/src/routing/rewrite.ts#L148-L225), [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L130-L178), [config-compiler.ts](packages/core/src/routing/config-compiler.ts#L138-L180)

## 脚本运行时中的动态重写

脚本路由规则可以在运行时返回 `rewrites` 数组，实现配置无法表达的动态改写。`normalizeRouteScriptResult` 将脚本返回对象中的 `rewrites` 与编译期重写合并，并施加严格的运行时约束：重写数量上限 32 条、脚本结果总字节上限 64 KiB、每条重写必须通过 `compileScriptRouteRewrite` 校验。脚本可同时返回 `model` 字符串与 `rewrites`，最终模型选取优先级为「脚本 `model` 字段 > 重写后的 `body.model` > 编译期模型」。

脚本返回的模型与供应商冲突同样会被检测并拒绝（`script-invalid-result` 诊断），保证脚本无法绕过配置期的供应商一致性约束。脚本输入对象（`buildRouteScriptInput`）暴露了 `body`、`headers`、`model`、`summary`（含图片检测、消息计数、工具名等）等只读快照，脚本对 `body.model` 的读取始终反映协议适配后的结果，而脚本的 `rewrites` 输出又反向参与模型解析，形成闭环。

Sources: [route-script-result.ts](packages/core/src/routing/route-script-result.ts#L40-L110), [route-script-context.ts](packages/core/src/routing/route-script-context.ts#L22-L56)

## 客户端兼容层的模型改写

在正式路由之前，网关针对特定客户端执行**兼容性模型改写**，这是「模型重写」在客户端适配维度的延伸。三类改写均在 `GatewayRequestPipeline.proxyRequest` 早期触发：

| 改写器 | 触发条件 | 改写内容 |
| --- | --- | --- |
| `prepareCursorOpenAICompatChatBody` | `client === "Cursor"` 且为 OpenAI 简化 chat 请求 | 注入 system prompt、tools、tool_choice |
| `prepareClaudeCodeDiscoveredModelRequest` | `POST /v1/messages` 且 UA 为 Claude Code | 将发现模型 ID 重写为配置模型 |
| `prepareClaudeAppDiscoveredModelRequest` | `POST /v1/messages` | 将 Claude App 路由模型重写为网关路由模型 |

其中 `prepareClaudeCodeDiscoveredModelRequest` 与 `prepareClaudeAppDiscoveredModelRequest` 是真正的模型改写：前者识别 Claude Code CLI 上报的发现模型名，通过 `resolveClaudeCodeDiscoveredModelId` 映射到配置的网关模型；后者对 Claude App 上报的模型执行 `resolveClaudeAppGatewayRouteModel` 路由解析，返回改写后的 `routedModel` 并直接作为后续路由的输入模型。每次改写都写入 `x-ccr-claude-model-discovery` 或 `x-ccr-claude-app-model-rewrite` 诊断头并记录追踪。

Sources: [cursor-compat.ts](packages/core/src/gateway/features/cursor-compat.ts#L14-L64), [model-discovery.ts](packages/core/src/gateway/features/model-discovery.ts#L27-L101), [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L180-L250)

## 响应侧的协议与模型改写

协议适配不仅发生在请求侧，响应侧同样存在三类改写。第一类是**Anthropic 流式响应模型回写**：当上游返回 `anthropic_messages` 协议的 SSE 流时，`shouldRewriteAnthropicMessageStartModel` 判定是否需要改写，`rewriteAnthropicMessageStartModelStream` 以 `Transform` 流逐块解析 SSE，仅当事件类型为 `message_start` 且 `message.model` 与客户端可见模型不一致时，才重写 `data:` 行中的 `model` 字段。这种精确匹配避免了整块重序列化导致的性能开销。

```mermaid
flowchart LR
    A[上游 SSE 流] --> B[Transform 分块解析]
    B --> C{事件为 message_start?}
    C -->|否| D[原样透传]
    C -->|是| E{message.model ≠ 客户端模型?}
    E -->|否| D
    E -->|是| F[重写 data 行 model 字段]
    D & F --> G[客户端可见响应]
```

第二类是**供应商协议头的规范化**：`rewriteCapabilityResponseHeaders` 依据上游返回的 `x-gateway-target-provider-name` 头，将凭据内部名解析为供应商运行时 ID 与 `x-ccr-provider-protocol` 协议头，供 `resolveResponseProviderProtocol` 在用量统计时归因协议。第三类是托管网络搜索的响应转换（`hostedWebSearchProtocolResponseStream`），它针对 Anthropic/OpenAI/Gemini 三种协议分别重写 SSE 与 JSON 响应，将浏览器搜索结果证据注入模型输出。

Sources: [anthropic-response-model.ts](packages/core/src/gateway/features/anthropic-response-model.ts#L7-L128), [executor.ts](packages/core/src/gateway/upstream/executor.ts#L244-L274), [runtime-topology.ts](packages/core/src/providers/runtime-topology.ts#L444-L469)

## 完整数据流串联

将上述各环节串联，可得「协议适配与模型重写」在网关请求生命周期中的完整位置：

```mermaid
flowchart TB
    A[POST 请求] --> B[协议识别<br/>requestProtocolForPath]
    B --> C[客户端兼容改写<br/>Cursor/Claude Code/App]
    C --> D[路径模型提升<br/>adaptRouteRequestBody]
    D --> E[路由决策 + 重写<br/>routeRequest/applyCompiledRouteRewrite]
    E --> F[脚本动态重写<br/>normalizeRouteScriptResult]
    F --> G[路径模型还原<br/>restoreRouteRequestBody]
    G --> H[上游 URL 模型重写<br/>rewriteRouteModelInUrl]
    H --> I[上游调用]
    I --> J[供应商协议头规范化<br/>rewriteCapabilityResponseHeaders]
    J --> K[Anthropic 响应模型回写<br/>rewriteAnthropicMessageStartModelStream]
    K --> L[客户端响应]
```

值得注意的是，`pipeline.ts` 中 `adaptRouteRequestBody` 之后立即调用 `routeRequest`，`restoreRouteRequestBody` 则在路由返回后、序列化 body 前执行，二者之间隔着整个路由引擎——这保证了路由引擎看到的始终是「模型已在 body 中」的统一视图，而上游看到的则是「符合其原生协议」的还原视图。整条链路通过 `routeTrace` 的 `kind` 字段（`mutation`/`decision`）与 `phase` 字段（`routing`/`compatibility`/`capability`）完整记录了每一次模型改写的因果。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L308-L340)

## 设计要点小结

协议适配与模型重写的设计遵循四条核心原则：**协议隔离**（路由引擎只认 `body.model`，不感知协议差异）、**编译期预检**（重写合法性与模型-供应商冲突在配置编译时暴露）、**安全优先**（受保护头与原型链污染防护）、**全程可追踪**（每次改写都产出带 before/after 的追踪记录）。理解本页后，可继续阅读 [凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi) 了解改写后的模型如何绑定到具体凭据，或 [请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong) 了解这些改写记录如何被持久化与消费。