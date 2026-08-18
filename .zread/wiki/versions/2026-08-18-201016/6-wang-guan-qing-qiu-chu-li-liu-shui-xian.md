本页深入剖析 Claude Code Router 核心网关（CCR）如何处理一次从客户端进入、经路由决策、转发上游供应商、再到流式返回的完整请求。核心代码集中在 `GatewayRequestPipeline`，它是整个网关的「处理中枢」，将一次请求拆解为九个可观测的阶段（phase），并在每个阶段记录路由轨迹（route trace）以供后续审计。本页只关注请求进入网关后的处理流程本身；路由规则编译、协议适配细节、凭据池与限流等内容分别由相邻页面负责。

## 入口：从 HTTP 服务器到流水线

一次请求的旅程始于 `GatewayService` 创建的 Node HTTP 服务器。`createServer` 的回调把每个 `IncomingMessage`/`ServerResponse` 对转发给 `GatewayHttpRequestHandler.handleRequest`，而 `handleRequest` 本质上是一个「前置调度器」——它先处理所有不属于模型推理的专用端点（健康检查、计费同步、远程控制、MCP 路径、`/v1/messages/count_tokens` 等），只有真正的模型请求才会落到 `proxyRequest`，即 `GatewayRequestPipeline.proxyRequest` 的执行入口。这个两层结构（`GatewayHttpRequestHandler` 负责分发，`GatewayRequestPipeline` 负责流水线执行）在 `GatewayService` 的构造函数中被显式装配，`proxyRequest` 与 `replayContextArchive` 两个方法通过依赖注入桥接到流水线实例。

Sources: [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L62-L92)
Sources: [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L435-L485)
Sources: [request-handler.ts](packages/core/src/gateway/http/request-handler.ts#L54-L288)

`GatewayHttpRequestHandler.handleRequest` 的分发顺序体现了网关的「端点在先、推理在后」原则。它先执行 `applyCors` 并短路 `OPTIONS` 预检，随后依次判断计费同步路径、原始追踪同步路径、运行时配置控制路径、远程控制前缀、浏览器自动化 MCP、上下文归档 MCP、媒体工具 MCP、网络捕获 MCP，最后再尝试插件路由匹配。只有在确认 `shouldServeGatewayRequest` 为真、且请求通过 `authorize` 鉴权之后，才把剩余的模型请求交给 `proxyRequest`。这意味着网关既是一个推理代理，也是一个承载多种管理能力与 MCP 端点的「自托管控制面」，而流水线只承担其中的推理代理职责。

Sources: [request-handler.ts](packages/core/src/gateway/http/request-handler.ts#L54-L287)

## 流水线全貌与阶段模型

`GatewayRequestPipeline.proxyRequest` 是理解整个网关行为的关键。整个方法长达数百行，但其结构是线性的：它读取请求体、规范化请求头、依次应用「兼容性变换 → 路由决策 → 能力路由 → 请求增强」，然后调用上游执行器发起请求，最后把上游响应流经一系列响应变换器管道回客户端。这条流水线的可观测性由 `RequestRouteTracePhase` 类型定义的九个阶段贯穿始终，每一个阶段在 `routeTrace` 中留下带时间戳的「变更（mutation）」「决策（decision）」「尝试（attempt）」「结果（outcome）」记录，形成一份完整的请求路径审计档案。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L90-L915)
Sources: [app.ts](packages/core/src/contracts/app.ts#L2027-L2036)

下面的 Mermaid 图展示了从入口到返回的完整数据流，其中每个阶段都对应 `proxyRequest` 中的一段代码与 `routeTrace` 中的一种 `phase` 标记：

```mermaid
flowchart TD
    A["HTTP 服务器<br/>GatewayService.createServer"] --> B["GatewayHttpRequestHandler.handleRequest<br/>端点分发 + 鉴权"]
    B --> C["GatewayRequestPipeline.proxyRequest"]

    subgraph Pipeline["请求处理流水线"]
        C --> D["ingress<br/>读体 + 头规范化 + 客户端识别"]
        D --> E["compatibility<br/>Cursor/Claude/Codex 请求改写"]
        E --> F["routing<br/>routeRequest 路由决策"]
        F --> G["profile 模型白名单校验<br/>reserveApiKeyLimits 限流"]
        G --> H["compatibility<br/>Codex Patch / Multi-Agent 桥接"]
        H --> I["enrichment<br/>Web Search / 上下文归档增强"]
        I --> J["fetchUpstreamWithFallback<br/>planning + attempt + 重试回退"]
        J --> K["响应头过滤 + 能力重写"]
        K --> L["流式变换管道<br/>codex/hosted-search/archive 变换"]
        L --> M["pipe 回客户端 + 采样日志 + 用量归因"]
    end

    J -.-> N["routing/execution-plan.ts<br/>createRouteExecutionPlan 尝试规划"]
    J -.-> O["upstream/retry-policy.ts<br/>状态分类 + 指数退避"]
```

## 入口阶段：头规范化与客户端识别

流水线开工的第一步是「入口（ingress）」。`proxyRequest` 首先调用 `readRequestBody` 读取完整请求体，计算请求模型、生成 `requestId`（UUID）、记录开始时间，并在启用请求日志时创建一个 `RequestRouteTraceRecorder` 并立即 `captureIngress`。随后是头规范化：`forwardHeaders` 依据 `proxyHeaderDenyList` 过滤掉不应转发的代理头，当存在 `apiKey` 时调用 `stripLocalGatewayAuthHeaders` 删除本地的 `authorization`/`x-api-key`/`api-key`，改写入 `x-auth-api-key-id` 与 `x-auth-sub`，最后强制覆盖 `x-client-request-id` 为本次请求的 UUID。这一系列「替换/删除」操作都被 `reportedRouteChange` 捕获为 `gateway.header-normalization` 变更，是 `routeTrace` 的第一条记录。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L90-L138)
Sources: [io.ts](packages/core/src/gateway/http/io.ts#L81-L98)

客户端识别由 `inferGatewayClient` 完成，它遵循「显式头 > API Key 名称 > User-Agent」的优先级。显式信号来自 `x-ccr-client`、`x-client-name` 或 `x-forwarded-client-cert`；否则从 API Key 的 `name`/`id` 取值，再退回到对 User-Agent 的模式匹配——包含 `codex` 判定为 Codex、包含 `@anthropic-ai/claude-code` 或 `claude code` 判定为 Claude Code、包含 `claude` 判定为 Claude、`curl`/`python`/`node` 等则直接归类。这个 `client` 值贯穿后续的用量归因与请求日志，是计费与审计的维度之一。

Sources: [io.ts](packages/core/src/gateway/http/io.ts#L10-L60)

## 兼容性阶段：多客户端请求改写

路由决策发生之前，流水线需要把不同客户端的方言统一为网关能理解的形式，这构成了「兼容性（compatibility）」阶段。第一个变换是 `prepareCursorOpenAiCompatChatBody`，针对 Cursor 客户端的 OpenAI 兼容对话体做改写，并把诊断信息写入 `x-ccr-cursor-openai-compat` 头。随后是两个模型发现改写：`prepareClaudeCodeDiscoveredModelRequest` 与 `prepareClaudeAppDiscoveredModelRequest`，前者处理 Claude Code 客户端上报的已发现模型，后者处理 Claude App 的模型改写并直接设置 `routedModel`。这两个改写的共同模式是：返回一个包含「改写后的 body + 诊断字符串」的对象，流水线据此替换 `bodyToForward` 并写入对应的 `x-ccr-*` 头，同时用 `routeTrace.capture` 记录 `model-discovery.claude-code` 或 `model-discovery.claude-app` 变更。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L139-L199)

值得强调的是「bodyToForward」这一核心状态变量：从读体开始，它承载着「即将转发给上游的请求体」，贯穿流水线始终，每一步变换都可能替换它，而 `requestedModel`/`routedModel` 则分别记录「客户端请求的模型」与「路由决策后的模型」。在进入路由之前，`modelBeforeRouting` 会被快照保存，供后续 profile 白名单校验对比使用——这是理解路由决策「前后模型差异」的关键锚点。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L200-L200)

## 路由阶段：协议适配与决策

只有当 `shouldApplyGatewayRouting(method, path)` 返回真时，流水线才会执行路由。该函数要求方法必须是 `POST`，且路径能匹配到五种已知协议端点之一：`anthropic_messages`（`/v1/messages`）、`openai_chat_completions`（`/v1/chat/completions`）、`openai_responses`（`/v1/responses`）、`gemini_generate_content`（`/v1/models/*:generateContent`）与 `gemini_interactions`。路由的第一步是 `adaptRouteRequestBody` 把请求体适配为路由引擎能读的结构，如果模型的定位在「路径」中（如 Gemini 的模型写在 URL），适配器会把模型提升到 body 的 `model` 字段。随后调用 `this.plugin.routeRequest`，这是 `ClaudeCodeRouterPlugin` 的核心入口，它先应用内置 Agent 请求增强器（如注入 Claude Code 子代理工具描述），再解析自定义路由与配置路由，最终产出一个 `decision`（包含 `reason`、`source`、`diagnostics`、`model`）。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L308-L360)
Sources: [protocol-endpoints.ts](packages/core/src/routing/protocol-endpoints.ts#L3-L32)
Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L62-L140)

路由决策的产物通过一组响应头透传给后续环节与日志：`x-ccr-route-reason`（决策原因）、`x-ccr-route-source`（决策来源）、`x-ccr-route-diagnostics`（诊断数量）、`x-ccr-routed-model`（路由后的模型）。当决策指定了模型，`routedModel` 会被更新；`routeFallback` 也会被决策中的 `fallback` 覆盖。这一「决策 → 头 → 状态」的映射模式在流水线中反复出现，是网关「通过头传递元数据」设计约定的体现。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L329-L359)

## 授权与限流：profile 白名单与 API Key 配额

路由决策之后、发起上游请求之前，流水线插入两道「闸门」。第一道是 profile 模型白名单：`profileDeniedModel` 用「路由后的模型，否则路由前的模型」作为待授权模型，若该模型不在当前 API Key 所属 profile 的允许列表内，直接返回 403（错误码 `profile_model_not_allowed`）。`profileAllowedRouteFallback` 则进一步过滤 `model-chain` 回退配置，剔除 profile 不允许的候选模型。第二道是 `reserveApiKeyLimits`：它基于请求体预估 token 用量并尝试从 API Key 的限流窗口中「预留」额度，失败则提前拒绝，避免无谓的上游调用。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L362-L376)
Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L961-L990)

## 能力路由与请求增强：桥接与上下文注入

在真正调用上游之前，流水线还有两类「最后一公里」变换。第一类是 Codex 兼容桥接：`prepareCodexApplyPatchBridgeRequest` 与 `prepareCodexMultiAgentBridgeRequest` 分别处理 Codex 的 `apply_patch` 与多智能体请求，它们改写 body 并设置 `x-ccr-codex-patch-bridge` 或 `x-ccr-codex-multi-agent-bridge` 头，同时置位 `codexApplyPatchBridgeActive`/`codexMultiAgentBridgeActive` 标志——这两个标志会在响应阶段激活对应的流式变换。第二类是请求增强（enrichment），包括托管网络搜索（hosted web search）与上下文归档（context archive）：`createHostedWebSearchProtocolContext` 会从浏览器 Web Search MCP 集成预取搜索结果并注入 tools/messages，`prepareContextArchiveRequest` 则可能改写 body 并把上游路径改写到归档续接端点。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L378-L432)
Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L434-L592)

这个阶段的「增强」并非无条件执行——每个变换函数都依据配置、路径、方法与 body 内容判断是否适用，返回 `undefined` 表示「不干预」。当网络搜索上下文已建立但既无预取记录、又无浏览器 MCP 集成可用时，流水线会直接返回 503 并写入请求日志，形成一个「增强失败即短路」的语义分支。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L479-L487)

## 上游执行：执行计划与重试回退

所有前置变换完成后，流水线删除 `content-length` 头（因为 body 已被改写，长度不再可信），构造上游 URL，然后调用 `fetchUpstreamWithFallback`。这是上游执行的真正核心，它把「一次网关请求」展开为「一串供应商尝试（attempts）」。其流程是：先调用 `applyProviderCapabilityRouting` 依据协议重写目标供应商头与 body 中的模型选择器，再通过 `buildUpstreamAttempts` → `createRouteExecutionPlan` 根据回退配置（`fallback.mode`：`off`/`model-chain`/`retry`）生成一个有序的尝试列表，每个尝试对应一个候选模型。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L626-L648)
Sources: [executor.ts](packages/core/src/gateway/upstream/executor.ts#L279-L310)
Sources: [executor.ts](packages/core/src/gateway/upstream/executor.ts#L1025-L1047)

`fetchUpstreamWithFallback` 的尝试循环体现了「逐次尝试 + 状态分类回退」策略。每个尝试先经 `prepareUpstreamCredentialAttempt` 解析出具体的凭据链（credential chain）、目标供应商与模型，然后注入核心网关认证头 `withCoreGatewayAuthHeader` 与 `x-ccr-route-attempt` 尝试序号，再经 `fetchWithSystemProxy` 发起真实请求。若当前尝试是「最后一个」且状态码触发 `shouldFallbackAfterStatus`，则记录失败、`drainResponseBody` 排空响应体、按 `retryDelayAfterStatus`（优先 `retry-after` 头，否则指数退避）延时后继续；网络异常同理走 `retryDelayAfterNetworkError`。当所有尝试耗尽仍失败时，抛出一个携带 `failedAttempts` 的 `UpstreamRequestError`。

Sources: [executor.ts](packages/core/src/gateway/upstream/executor.ts#L345-L580)
Sources: [retry-policy.ts](packages/core/src/gateway/upstream/retry-policy.ts#L9-L53)

下表总结了三种回退模式在 `createRouteExecutionPlan` 中的语义差异，以及状态分类如何决定是否回退：

| 回退模式 (`fallback.mode`) | 尝试列表构造 | 触发回退的状态分类依据 |
| --- | --- | --- |
| `off` | 仅主模型，单个尝试 | 不启用回退，任何失败直接抛出 |
| `model-chain` | 主模型 + 回退模型列表，逐个尝试 | `classifyRouteFailure(status, mode)` 判定 `shouldFallback` |
| `retry` | 同一模型重复尝试 | 网络错误或可重试状态码触发重试 |

Sources: [execution-plan.ts](packages/core/src/routing/execution-plan.ts#L8-L44)
Sources: [retry-policy.ts](packages/core/src/gateway/upstream/retry-policy.ts#L9-L11)

## 响应阶段：头过滤与流式变换管道

上游返回后，流水线进入响应处理。它先通过 `mergeFallbackResponseHeaders` 合并回退尝试的响应头，再用 `rewriteCapabilityResponseHeaders` 依据协议重写能力相关的头，随后判断 `upstreamResponse.ok` 决定是 `finalizeContextArchiveRequest` 还是 `failContextArchiveRequest`。在写入响应头之前，还需处理客户端断开与上游流取消的竞态：若客户端已断开或信号已中止，则 `cancelResponseBody` 取消上游流并记录「客户端关闭」日志后直接返回。这些防御性分支贯穿整个响应阶段，确保主进程不会被 EPIPE/ECONNRESET 等客户端中断错误击穿。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L687-L770)

当上游有响应体时，流水线会构建一条**流式变换管道**，这是网关最精妙的部分之一。上游 body 先转为 Node `Readable`，然后依据激活的标志逐层包装：`codexApplyPatchBridgeActive` 时经 `codexApplyPatchBridgeResponseStream`、`codexMultiAgentBridgeActive` 时经 `codexMultiAgentBridgeResponseStream`、存在 `hostedWebSearchProtocolContext` 时经 `hostedWebSearchProtocolResponseStream`、存在归档记录时经 `contextArchiveHandoffResponseStream` 或 `codexCompactResponseStream`、需要 Anthropic 模型重写时经 `rewriteAnthropicMessageStartModelStream`。`uniqueStreams` 去重后，这些流统一挂接错误处理与 `data`/`end` 采样回调，最终 `clientResponseBody.pipe(response)` 回写给客户端。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L792-L914)

## 可观测性：请求日志、用量归因与流结果判定

流水线的可观测性由三条独立但交织的线构成。**请求日志**（`writeRequestLog`）在流结束时被 `writeStreamLog` 触发，通过 `resolveStreamRequestLogOutcome` 综合「客户端是否断开、是否检测到 SSE 错误、是否见到终止事件、上游状态码」来判定最终状态码与错误，并结合 `createBodySampler` 的采样结果（支持 `all`/`errors` 两种 body 捕获策略与采样率）落库。**用量归因**（`recordUsage`）在 `shouldCaptureUsage` 为真时，在流结束时记录 `bodyText`、`providerName`、`providerProtocol` 与 `statusCode`，供计费同步使用。**路由轨迹**（`routeTrace.finish`）则把九个阶段的所有 mutation/decision/attempt/outcome 记录序列化进请求日志，形成一份可回放的请求路径档案。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L234-L288)
Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L832-L909)

一个值得注意的细节是 `createSseErrorDetector`：它根据响应 `content-type` 判断是否为 SSE 流，并在流式数据中检测 `error` 事件与终止事件，作为「流中途失败」的权威判定依据。同时，`response.once("finish")`、`response.once("close")` 与 `response.on("error")` 三个监听器协同工作，确保无论客户端正常结束、中途断开还是写入失败，都能触发一次且仅一次 `writeStreamLog`（由 `logRecorded` 标志防重入），并正确销毁尚未完成的响应流。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L205-L232)
Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L828-L892)

## 上下文归档重放：一条独立的迷你流水线

`replayContextArchive` 是流水线类的第二个公开方法，用于「回放」已归档的请求。它与主流水线共享上游执行器，但路径更短：从归档快照中取出已固化的路由（`snapshot.route`）、回放头与请求体，重建 `content-type` 与 `x-ccr-context-archive-replay` 头，并根据快照中的 `credentialChain`/`logicalProvider` 设置目标供应商头，然后直接调用 `fetchUpstreamWithFallback` 并以固定 `{ mode: "off", retryCount: 1 }` 的回退配置执行单次尝试，最后把上游响应体与状态码原样返回。这个方法是「上下文归档续接」能力在网关侧的执行后端，由 `GatewayHttpRequestHandler` 通过依赖注入桥接给 MCP 处理器。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L917-L958)
Sources: [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L83-L83)

## 小结与延伸阅读

网关请求处理流水线是一条「线性阶段 + 状态变换 + 可观测轨迹」三位一体的设计：它以 `bodyToForward`、`routedModel`、`routeFallback` 三个状态变量贯穿始终，以九个 `routeTrace` 阶段划分职责，以「改写函数返回 undefined 表示不干预」的约定实现条件式变换，以流式管道实现无缓冲的响应变换。理解这条流水线后，建议按以下顺序深入相邻主题：路由决策的具体规则与脚本运行时见 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 与 [路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi)，协议适配与模型重写细节见 [协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie)，凭据池与冷却机制见 [凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi)，请求日志与追踪的存储细节见 [请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong) 与 [用量统计与计费归因](17-yong-liang-tong-ji-yu-ji-fei-gui-yin)。