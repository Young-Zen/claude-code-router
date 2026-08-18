本页深入解析 CCR（Claude Code Router）的 Fusion 扩展机制中的两个核心内置能力——**视觉理解（Vision）**与**网络搜索（Web Search）**。Fusion 的核心理念是：在不更换底层模型的前提下，通过「虚拟模型 Profile + 独立 MCP 子进程」的组合，把模型本身不具备的能力（看图、联网）外挂到任意路由目标上。视觉能力通过 OpenAI 兼容的 `/v1/chat/completions` 端点调用任意视觉模型；搜索能力则统一抽象出 8 种 Provider（含内置浏览器），由网关侧或 MCP 子进程侧分别消费。

理解这套机制的要点在于区分两个**执行平面**：其一，`fusion-vision-mcp.ts` 是一个独立的 stdio MCP 服务器子进程，它被网关以 `content-length` 帧协议拉起，负责真正发起视觉/搜索请求；其二，`hosted-web-search` 是网关内部的特性模块，它拦截客户端原生（Anthropic/OpenAI/Gemini）的 `web_search` 工具声明，并将搜索结果**协议重写**回各家的原生格式。两者共享同一套 Provider 配置语义，但服务于不同的调用路径。

Sources: [fusion-vision-mcp.ts](packages/core/src/mcp/fusion-vision-mcp.ts#L1-L100), [discovery.ts](packages/core/src/gateway/features/hosted-web-search/discovery.ts#L1-L120)

## 架构总览

Fusion 的视觉与搜索能力由三个相互协作的模块构成：`fusion-config.ts` 负责在配置编译期把 Profile 元数据转化为 MCP 服务器描述与 Provider 注入；`fusion-vision-mcp.ts` 是实际执行视觉与搜索请求的运行时；`fusion-tool-fallback-mcp.ts` 则在真实 MCP 服务器发现失败时兜底注册工具定义，避免客户端因工具缺失而直接报错。

```mermaid
graph TB
    subgraph ConfigCompile["配置编译期（config-compiler）"]
        VP["virtualModelProfiles<br/>metadata.fusionVision / fusionWebSearch"]
        FBC["fusionBuiltinToolArtifacts()"]
        FBC --> VS["vision MCP 服务器描述"]
        FBC --> WS["web_search MCP 服务器描述"]
        FBC --> FB["fusionToolFallbackMcpServer()"]
    end

    subgraph Runtime["运行时 MCP 子进程"]
        FV["fusion-vision-mcp.ts<br/>stdio / content-length"]
        FV --> |"FUSION_BUILTIN_TOOL_KIND=vision"| VT["analyzeVision()"]
        FV --> |"FUSION_BUILTIN_TOOL_KIND=web_search"| ST["analyzeWebSearch()"]
        TF["fusion-tool-fallback-mcp.ts"]
    end

    subgraph Gateway["网关内部特性"]
        HWS["hosted-web-search"]
        HWS --> DIS["discovery.ts<br/>fusionWebSearchToolNameForRequest()"]
        HWS --> RT["request-transform.ts"]
        HWS --> RS["response-transform.ts"]
    end

    VP --> FBC
    VT --> |"OpenAI chat/completions"| VISION["视觉模型<br/>（网关路由或外部 baseUrl）"]
    ST --> |"8 种 Provider"| SEARCH["Brave/Bing/GoogleCSE/<br/>Serper/SerpAPI/Tavily/Exa/浏览器"]
    HWS --> |"原生 web_search 声明"| SEARCH
```

关键的设计约束是：**每个（Profile × 工具名）组合最多产生一个 MCP 服务器实例**。`fusion-config.ts` 通过 `toolServerKeys` 集合去重，键为 `vision:<toolName>` 或 `web_search:<toolName>`，因此多个 Profile 共享同一工具名时只拉起一个子进程；只有工具名不同的 Profile 才会各自拥有独立的 MCP 服务器。这一去重语义决定了工具名是 Fusion 能力的**主键**。

Sources: [fusion-config.ts](packages/core/src/mcp/fusion-config.ts#L28-L130), [config-compiler.ts](packages/core/src/gateway/core-runtime/config-compiler.ts#L60-L110)

## 配置模型与 Profile 元数据

Fusion 的视觉与搜索配置并不直接写在 `virtualModelProfiles` 的顶层，而是嵌入在 `metadata` 字段中。类型定义位于契约层，视觉配置 `VirtualModelFusionVisionConfig` 包含 `apiKey`、`baseUrl`、`model`、`modelSelector`、`timeoutMs`、`toolName` 六个字段；搜索配置 `VirtualModelFusionWebSearchConfig` 包含 `env`、`provider`、`resultCount`、`timeoutMs`、`toolName` 五个字段，其中 `provider` 是 8 选一的联合类型。

| 配置字段 | 类型 | 视觉 | 搜索 | 语义 |
|---|---|---|---|---|
| `toolName` | string | ✓ | ✓ | 工具主键，决定 MCP 服务器实例去重与客户端可见工具名 |
| `baseUrl` | string | ✓ | ✗ | 外部视觉端点；缺省时走网关路由（`coreEndpoint/v1`） |
| `apiKey` | string | ✓ | ✗ | 外部视觉端点的鉴权；走网关路由时忽略 |
| `model` / `modelSelector` | string | ✓ | ✗ | 视觉模型选择器，支持 `provider/model` 或 `provider,model` 语法 |
| `provider` | enum | ✗ | ✓ | `browser`/`brave`/`bing`/`google_cse`/`serper`/`serpapi`/`tavily`/`exa` |
| `env` | record | ✗ | ✓ | 搜索 Provider 的 API Key 等环境变量透传 |
| `resultCount` | number | ✗ | ✓ | 搜索返回结果数（默认 5，上限 20） |
| `timeoutMs` | number | ✓ | ✓ | 单次请求超时（默认 30000ms，钳制到 [100, 600000]） |

配置读取遵循「新 metadata 优先、旧顶层字段回退」的兼容策略。`readFusionVisionConfig(metadata?.fusionVision)` 优先，失败后回退到 `legacyFusionVisionConfig(profile)`；后者扫描 `profile.tools` 数组中名称匹配 `vision_understand` 前缀的工具，或检查 `execution.matchMultimodal === true` 这一旧标志。搜索侧同理，`execution.matchWebSearch` 是旧版开启搜索的开关。

Sources: [app.ts](packages/core/src/contracts/app.ts#L1015-L1053), [fusion-config.ts](packages/core/src/mcp/fusion-config.ts#L481-L500), [fusion-config.ts](packages/core/src/mcp/fusion-config.ts#L620-L660)

## 视觉运行时：从工具调用到模型推理

视觉能力由 `fusion-vision-mcp.ts` 中的 `analyzeVision()` 函数实现。该子进程在启动时通过 `FUSION_BUILTIN_TOOL_KIND` 环境变量决定自己承载的工具类型：值为 `vision` 时暴露 `vision_understand` 工具（默认可改名），值为 `web_search` 时暴露 `web_search` 工具。工具名与标题分别由 `FUSION_TOOL_NAME` 与 `FUSION_TOOL_TITLE` 注入，这使同一个可执行文件能复用为两种完全不同的 MCP 服务器。

视觉请求的目标端点通过**三元回退**决定：`VISION_GATEWAY_BASE_URL`（走网关自身路由，`coreEndpoint/v1`）→ `VISION_BASE_URL` / `OPENAI_BASE_URL`（外部端点）→ 默认 `https://api.openai.com/v1`。当走网关路由时，鉴权使用 `VISION_GATEWAY_API_KEY`（即网关的 core auth token）；走外部端点时使用 `VISION_API_KEY`。这一设计允许 Fusion 视觉在「复用 CCR 已配置的视觉供应商」与「直连外部 OpenAI 兼容服务」之间二选一，无需在子进程内理解路由策略。

```mermaid
flowchart LR
    A["tools/call<br/>name=vision_understand"] --> B["analyzeVision()"]
    B --> C["buildImageParts()<br/>imageUrl/imagePath/imageBase64/images"]
    C --> D["组装 OpenAI chat/completions<br/>messages: system + user[text+image_url]"]
    D --> E{"gatewayBaseUrl?"}
    E -->|"是"| F["POST /v1/chat/completions<br/>走 CCR 网关路由"]
    E -->|"否"| G["POST baseUrl/chat/completions<br/>直连外部视觉服务"]
    F --> H["extractResponseText()<br/>choices[0].message.content"]
    G --> H
    H --> I["textResult() 返回工具结果"]
```

图像输入支持四种形态并统一归一化为 OpenAI 的 `image_url` 消息块：单张 `imageUrl`（HTTP(S) 或 data URL）、单张 `imagePath`（本地文件，读取后 base64 编码）、单张 `imageBase64`、以及多图 `images` 数组（每项可含 `url`/`path`/`base64`/`mimeType`/`label`）。本地图像有 20MB 的上限保护，超限会直接抛错；MIME 类型按扩展名推断（jpg/webp/gif 有专门映射，其余默认 png）。`detail` 参数支持 `auto`/`low`/`high` 三档，透传给 OpenAI 的 `image_url.detail` 字段。

Sources: [fusion-vision-mcp.ts](packages/core/src/mcp/fusion-vision-mcp.ts#L250-L330), [fusion-vision-mcp.ts](packages/core/src/mcp/fusion-vision-mcp.ts#L714-L790)

## 搜索运行时：八种 Provider 的统一抽象

搜索能力的 Provider 矩阵是 Fusion 最复杂的部分。`analyzeWebSearch()` 首先解析 `SEARCH_PROVIDER` 环境变量，支持 `auto` 模式——在 `brave`/`bing`/`google_cse`/`serper`/`serpapi`/`tavily`/`exa` 中按顺序探测第一个已配置了对应 API Key 的 Provider。每种 Provider 的请求形态差异显著：

| Provider | 鉴权方式 | 请求方法 | 结果字段 | 特殊要求 |
|---|---|---|---|---|
| Brave | `x-subscription-token` 头 | GET `/res/v1/web/search` | `web.results[].title/url/description` | `BRAVE_SEARCH_API_KEY` |
| Bing | `ocp-apim-subscription-key` 头 | GET `/v7.0/search` | `webPages.value[].name/url/snippet` | `BING_SEARCH_API_KEY` |
| Google CSE | `key` + `cx` 查询参数 | GET `/customsearch/v1` | `items[].title/link/snippet` | `GOOGLE_SEARCH_API_KEY` + `GOOGLE_SEARCH_CX` |
| Serper | `x-api-key` 头 | POST `/search` | `organic[].title/link/snippet` | `SERPER_API_KEY` |
| SerpAPI | `api_key` 查询参数 | GET `/search.json` | `organic_results[].title/link/snippet` | `SERPAPI_API_KEY` |
| Tavily | body 内 `api_key` | POST `/search` | `results[].title/url/content` | `TAVILY_API_KEY` |
| Exa | `authorization: Bearer` 头 | POST `/search` | `results[].title/url/text` | `EXA_API_KEY` |

搜索查询支持**域范围语法**：`includeDomains`（及别名 `allowedDomains`）会被转换为 `site:domain` 前缀拼接进查询串，`excludeDomains`（及别名 `blockedDomains`）转换为 `-site:domain`。此外还支持 `freshness`（day/week/month，经 `freshnessToGoogleTbs()` 映射为 Google 的 `qdr:d/w/m`）、`country`、`language`、`safeSearch`（off/moderate/strict）等精细化参数。所有 Provider 的响应都经 `normalizeSearchResult()` 归一化为 `{title, url, snippet}` 三元组，最后格式化为带序号的文本返回给客户端。

Sources: [fusion-vision-mcp.ts](packages/core/src/mcp/fusion-vision-mcp.ts#L540-L700), [fusion-vision-mcp.ts](packages/core/src/mcp/fusion-vision-mcp.ts#L820-L900)

## 网关侧搜索：协议重写与 hosted-web-search

与 MCP 子进程侧的「显式工具调用」不同，网关还维护了一条**隐式拦截路径**。当客户端（Claude Code、Codex、OpenAI 客户端等）在其原生请求体中声明了 `web_search` 工具时，`hosted-web-search` 特性会拦截该请求，识别出这是对搜索能力的需求，然后**代理执行** Fusion 配置的搜索 Provider，并把结果重写回客户端原生协议的搜索结果格式。

这条路径的核心是 `fusionWebSearchToolNameForRequest()`：它根据请求路由到的模型（`body.model` 或 `routedModel`）在 `fusionWebSearchToolCandidates()` 生成的候选列表中匹配——候选来自所有启用的虚拟 Profile 的 `metadata.fusionWebSearch` 配置，每个候选携带其 `aliases`（Profile 的 id/key/displayName/exactAliases）。匹配成功后返回该 Profile 配置的 `toolName`，随后 `selectHostedWebSearchProtocolRecords()` 按 `maxUses` 限制（默认 5）实际调用对应的搜索 Provider，并将结果包装为 `BrowserWebSearchProtocolRecord`。

搜索结果的选择顺序体现了一种**多级缓存/回退**设计：先复用 `context.records`（历史结果）与浏览器集成最近结果，按查询匹配分数 `queryMatchScore()` 排序；若无缓存命中，则调用 `integration.runBrowserWebSearch`（仅桌面端可用）；最后回退到 `selectConfiguredWebSearchProtocolRecords()` 直接请求配置的 API Provider。这意味着同一套 Fusion 搜索配置能同时服务「MCP 显式工具」与「原生协议隐式声明」两条路径，而后者还能利用浏览器历史搜索的缓存加速。

Sources: [discovery.ts](packages/core/src/gateway/features/hosted-web-search/discovery.ts#L379-L520), [request-transform.ts](packages/core/src/gateway/features/hosted-web-search/request-transform.ts#L15-L60)

## 兜底机制：工具发现失败的容错

Fusion 的 MCP 服务器是独立子进程，其启动与工具发现可能失败（例如 Provider 配置缺失、子进程崩溃）。`fusion-tool-fallback-mcp.ts` 解决的是「客户端声明了工具但 MCP 服务器未注册该工具」的尴尬场景：当网关在编译期发现某个 Profile 的 `tools` 数组中声明了 Fusion 工具名、但该工具名未被任何真实 MCP 服务器 `backed`（由 `fusionToolNamesBackedByMcpServers()` 判断），就会生成一个 fallback 服务器。

fallback 服务器通过 `FUSION_FALLBACK_TOOLS_JSON` 环境变量接收工具定义 JSON，在 `tools/list` 时照常返回这些工具（让客户端认为工具存在），但在 `tools/call` 时返回 `isError: true` 的文本，提示工具暂时不可用并引导检查日志。这避免了一个更糟的后果：若客户端在工具声明中引用了不存在的工具，整个请求可能直接失败。一个典型的兜底场景是 `provider: "browser"`——该 Provider 依赖 Electron 桌面端的浏览器集成，在纯 CLI 运行时中 `browserWebSearchMcpIntegration` 为 `undefined`，`browserWebSearchFallbackToolDefinition()` 会生成专门的不可用消息，引导用户切换到 Brave/Bing 等 API Provider 或改用桌面端。

Sources: [fusion-tool-fallback-mcp.ts](packages/core/src/mcp/fusion-tool-fallback-mcp.ts#L100-L180), [fusion-config.ts](packages/core/src/mcp/fusion-config.ts#L300-L380)

## 用量同步与优雅停机

视觉 MCP 子进程内置了一套**轻量级用量同步**机制，用于在视觉请求完成后把 token 用量与成本事件上报给网关的计费系统。当 `CCR_FUSION_USAGE_SYNC_ENDPOINT`/`HEADER`/`TOKEN` 三个环境变量齐备时，每次视觉请求（无论成功失败）都会触发 `scheduleVisionUsageSync()`，构造一个 `ccr.fusion-usage.v1` schema 的事件并异步发布。

事件的用量字段 `readVisionUsage()` 体现了对**网关计费头**的优先信任：`input_tokens`/`output_tokens`/`cache_read_tokens`/`cache_write_tokens` 优先读取响应头中的 `x-gateway-billing-*` 系列（这些是网关路由时注入的标准计费头），其次回退到响应体的 `usage` 字段，再次回退到 `input_tokens_details.cached_tokens` 等细节字段。成本 `readVisionCost()` 同样优先 `x-gateway-billing-total-cost` 头。当视觉走网关路由时（`gatewayRuntime: true`），模型名会被 `splitGatewayVisionModelTarget()` 拆解为 `{providerName, model, credentialId}`，其中 `credentialId` 从 `provider::cred:<id>` 语法中提取。

发布采用**指数退避重试**（3 次，基础延迟 100ms，`2^attempt` 倍增），可重试的错误包括 HTTP 408/409/425/429/5xx，但端点明确返回 `applied: false` 时视为不可重试的拒绝。进程在 SIGINT/SIGTERM 信号下会进入 `shutdownAfterUsageSyncDrain()`：最多等待 15 秒让所有挂起的用量同步完成（`Promise.race` 与 `Promise.allSettled` 配合），随后以对应退出码退出，避免异步发布被进程终止截断。

Sources: [fusion-vision-mcp.ts](packages/core/src/mcp/fusion-vision-mcp.ts#L320-L470), [fusion-vision-mcp.ts](packages/core/src/mcp/fusion-vision-mcp.ts#L440-L500)

## 配置编译管线中的位置

Fusion 能力的激活贯穿整个配置编译流程。`coreGatewayVirtualModelProfiles()` 首先对原始 Profile 应用三个变换：`withFusionVirtualModelAliases()` 为每个 Profile 追加 `Fusion/<alias>` 与 `<alias>` 形式的模型别名（使客户端能通过 `Fusion/xxx` 路由到该 Profile）；`withCodexCompatibleVirtualModelProfiles()` 将非 `allow` 的客户端工具策略改写为 `allow`，确保 Codex 兼容；最后 `normalizeCoreGatewayVirtualModelProfiles()` 执行模型选择器重写。在单 Profile 归一化 `normalizeCoreGatewayVirtualModelProfile()` 中，视觉配置的 `modelSelector` 会经 `rewriteModelSelectorForCoreGatewayProfile()` 被重写为网关可解析的 `provider/model` 格式，搜索配置的工具名则经 `normalizeFusionWebSearchProfileToolName()` 规范化为以 `web_search` 结尾的兼容名。

最终的 MCP 服务器编排在 `fusionBuiltinToolArtifacts()` 的返回结果中完成组装：`builtinToolArtifacts.mcpServers` 包含所有视觉与搜索子进程描述，`builtinToolArtifacts.providers` 则向网关注入视觉所需的 Provider 配置。这两个产物随后与 media-tools、toolHub、外部 MCP 服务器按固定优先级合并——`builtinToolArtifacts` 始终排在最前，fallback 服务器永远追加在最后。这意味着 Fusion 工具在网关的工具发现顺序中享有最高优先级。

Sources: [config-compiler.ts](packages/core/src/gateway/core-runtime/config-compiler.ts#L316-L410), [fusion-config.ts](packages/core/src/mcp/fusion-config.ts#L40-L100)

## 与相邻能力的边界

Fusion 视觉与搜索只是「Fusion」这一概念下的两个子能力，与之并列的还有**媒体工具**（`image_generation`/`video_generation`/`grok_media`，由 `ccr-media-tools` 服务器承载）与**自定义 MCP 工具**（`custom_mcp_tool`）。在工具名匹配逻辑 `fusionBuiltinToolNameMatches()` 与 `fusionToolIsBacked()` 中，媒体工具的前缀（`MEDIA_IMAGE_EDIT_TOOL_PREFIX` 等）会被特殊处理，确保媒体工具名不会被误判为普通 Fusion 工具的 fallback。同样，`hosted-web-search` 特性虽然与 Fusion 搜索共享 Provider 配置，但它属于「协议重写」范畴，其完整的请求/响应变换逻辑应在网关请求处理流水线一节中理解。关于媒体工具的具体实现，请参考 [工具发现与 ToolHub 集成](14-gong-ju-fa-xian-yu-toolhub-ji-cheng)。

Sources: [app.ts](packages/core/src/contracts/app.ts#L109-L140), [fusion-config.ts](packages/core/src/mcp/fusion-config.ts#L340-L370)

## 阅读建议

理解了 Fusion 视觉与搜索 MCP 后，建议按以下顺序继续深入：先回到 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 理解 `normalizeCoreGatewayVirtualModelProfiles()` 上游的模型选择器解析规则；再进入 [请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong) 了解视觉用量事件如何汇入网关的计费归因体系；最后阅读 [工具发现与 ToolHub 集成](14-gong-ju-fa-xian-yu-toolhub-ji-cheng) 以补全媒体工具与自定义工具的全貌，从而形成对 CCR 能力扩展机制的完整认知。