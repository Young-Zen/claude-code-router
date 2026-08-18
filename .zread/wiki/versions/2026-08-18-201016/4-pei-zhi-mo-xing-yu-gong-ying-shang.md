本页聚焦 CCR（Claude Code Router）的**模型与供应商配置层**：它回答了"系统如何描述一个上游供应商、如何声明它支持哪些模型、以及这些声明最终如何被编译成可路由的模型标识符"。配置体系由三块正交的数据结构支撑——**供应商预设（Provider Preset）** 提供开箱即用的目录，**供应商配置（`GatewayProviderConfig`）** 是持久化到磁盘的实际状态，**模型目录（Model Catalog）** 则是为模型补齐上下文窗口、定价与能力元数据的知识库。理解这一层是后续掌握[路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)与[供应商预设与目录体系](10-gong-ying-shang-yu-she-yu-mu-lu-ti-xi)的前提。

## 配置的存储与来源

CCR 的配置经历了一次从 JSON 文件到 SQLite 的迁移。当前生效的配置落在 `config.sqlite` 数据库的 `app_config` 表中（键为 `default`），同时兼容从旧版 `config.json` 及 Windows 数据目录读取，并在加载后将其归档。存储路径由 `CONFIGDIR` 解析而来，与 API 密钥数据库、请求日志、用量统计等数据文件并列在同一数据目录下。

```mermaid
flowchart LR
    subgraph 来源
        L1["legacy config.json"]
        L2["Windows config.json"]
        L3["config.sqlite (app_config)"]
    end
    L1 --> R[ConfigRepository]
    L2 --> R
    L3 --> R
    R -->|"readAppConfig()"| C[AppConfig]
    C --> N[parseProviders 归一化]
    N --> P["GatewayProviderConfig[]"]
    P -->|"持久化"| R
```

配置加载时按 `default → legacy-json → sqlite` 的优先级解析，`RawAppConfigSource` 枚举明确区分这三种来源。整个 `AppConfig` 是一个庞大的类型，其中与"模型与供应商"直接相关的字段是 `Providers`（供应商数组）、`preferredProvider`（首选供应商）、`profile`（各 Agent 的模型选择）与 `virtualModelProfiles`（虚拟模型画像）。

Sources: [config-repository.ts](packages/core/src/config/config-repository.ts#L200-L343) [config.ts](packages/core/src/config/config.ts#L107-L118) [constants.ts](packages/core/src/config/constants.ts#L10-L17)

`GatewayProviderConfig` 是供应商配置的核心类型。它同时保留 `api_base_url` / `baseUrl` / `baseurl` 与 `api_key` / `apiKey` / `apikey` 三组等价拼写，`parseProviders` 在归一化时用 `readString` 逐字段兜底读取，保证旧配置、不同命名习惯的配置都能正确解析。归一化完成后还会调用 `withProviderIds` 为每个供应商补齐运行时 ID。

Sources: [app.ts](packages/core/src/contracts/app.ts#L156-L192) [config.ts](packages/core/src/config/config.ts#L1397-L1465)

## 供应商预设目录

预设是"供应商模板"，通过 `providerPresets` 数组静态声明了约 30 个主流供应商的默认信息。每个 `ProviderPreset` 包含 `id`、`name`、`aliases`（别名，用于模糊匹配）、`endpoints`（一组 baseUrl + 支持的协议）、`defaultModels`（默认模型）、`officialApiKeyPatterns`（官方密钥格式正则，用于安全校验）以及可选的 `account` 账户连接器配置。

```mermaid
flowchart TB
    subgraph 预设目录
        A[openai] -->|"api.openai.com/v1"| P1["openai_responses<br/>openai_chat_completions"]
        B[anthropic] -->|"api.anthropic.com"| P2["anthropic_messages"]
        C[gemini] -->|"generativelanguage..."| P3["gemini_generate_content"]
        D[openrouter] -->|"openrouter.ai/api/v1"| P4["openai_responses<br/>openai_chat_completions"]
    end
    P1 & P2 & P3 & P4 --> U[utils.ts 匹配逻辑]
    U -->|"findProviderPresetByBaseUrl"| R1[按 URL 反查预设]
    U -->|"findProviderPreset"| R2[按 ID 精确查]
```

预设的匹配逻辑在 `utils.ts` 中实现。`providerPresetMatchesBaseUrl` 会将候选 URL 解析后与预设 endpoint 逐项比对协议、主机与路径前缀，路径匹配支持双向前缀关系（`/` 视为通配）；`providerPresetIdentityMatchScore` 则对 `id`、`name`、`aliases` 做归一化打分，精确匹配权重远高于子串匹配。这些能力支撑了供应商的"自动识别"：用户只需填写一个 baseUrl，系统就能推断出它属于哪个已知供应商、支持哪些协议。

Sources: [index.ts](packages/core/src/providers/presets/index.ts#L35-L114) [types.ts](packages/core/src/providers/presets/types.ts#L10-L40) [utils.ts](packages/core/src/providers/presets/utils.ts#L33-L140)

以 OpenAI 与 Anthropic 为例，预设极简而信息密集。OpenAI 预设声明 baseUrl `https://api.openai.com/v1` 支持 `openai_responses` 与 `openai_chat_completions` 双协议，官方密钥正则 `^sk-(?:proj|svcacct)-...` 用于识别用户是否误填了第三方中转密钥；Anthropic 预设则只支持 `anthropic_messages`，默认模型为 `claude-sonnet-4-20250514`。

Sources: [openai/index.ts](packages/core/src/providers/presets/openai/index.ts#L3-L20) [anthropic/index.ts](packages/core/src/providers/presets/anthropic/index.ts#L3-L20)

## 供应商配置的核心字段

实际的供应商配置 `GatewayProviderConfig` 远比预设丰富，因为预设只提供"模板"，而配置承载用户的具体选择。下表梳理其关键字段与语义：

| 字段 | 类型 | 语义 |
|------|------|------|
| `name` / `id` | string | 供应商显示名与可选显式 ID（运行时 ID 由 `providerRuntimeId` 派生） |
| `api_base_url` / `baseUrl` | string | 上游 API 地址，三种拼写等价 |
| `api_key` / `apiKey` / `apikey` | string | 上游密钥，三种拼写等价 |
| `models` | string[] | 该供应商暴露的模型 ID 列表（核心字段） |
| `capabilities` | GatewayProviderCapability[] | 协议能力，每个含 `type`（协议）+ `baseUrl` + `source`（`detected`/`preset`） |
| `credentials` | ProviderCredentialConfig[] | 凭据池，每条含独立密钥、`weight` 权重、`priority` 优先级、`limits` 限额 |
| `account` | ProviderAccountConfig | 账户余额/配额查询连接器配置 |
| `autoFetchModels` / `autoFetchKnownModels` | boolean / string[] | 是否自动拉取模型，以及已知模型的基线快照 |
| `modelMetadata` | Record<string, ProviderModelMetadata> | 每个模型的上下文窗口、定价、能力、推理等级等元数据 |
| `modelDisplayNames` / `modelDescriptions` | Record<string, string> | 模型的展示名与描述 |
| `enabled` | boolean | 是否启用（`isGatewayProviderEnabled` 判断 `!== false`） |
| `extraBody` / `extraHeaders` | unknown | 透传到上游的额外请求体/头 |
| `transformer` | unknown | 自定义请求/响应转换器 |

其中 `capabilities` 的协议类型是系统的一等公民，`GatewayProviderProtocol` 枚举了 `openai_responses`、`openai_chat_completions`、`anthropic_messages`、`gemini_generate_content`、`gemini_interactions` 五种，另加媒体协议 `openai_image_generations` 等。这些协议决定了[协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie)层如何把请求翻译成上游能接受的格式。

Sources: [app.ts](packages/core/src/contracts/app.ts#L135-L192) [app.ts](packages/core/src/contracts/app.ts#L228-L262) [app.ts](packages/core/src/contracts/app.ts#L521-L531)

模型元数据 `ProviderModelMetadata` 是"模型的知识档案"，独立于供应商声明存在，可从模型目录补全。它包含 `contextWindow` / `maxContextWindow` / `maxOutputTokens`（上下文与输出上限）、`pricing`（输入/输出/缓存写定价，按百万 token 计价）、`capabilities`（`imageInput` / `webSearch`）、`supportedReasoningLevels`（支持的推理等级及描述）等字段。这些数据直接驱动[用量统计与计费归因](17-yong-liang-tong-ji-yu-ji-fei-gui-yin)与模型能力发现。

Sources: [app.ts](packages/core/src/contracts/app.ts#L198-L227)

## 模型目录与元数据补全

`packages/core/models.json` 是一份 54 万行、约 3867 个模型的聚合目录，由 `scripts/generate-models-json.mjs` 从 LiteLLM、models.dev、OpenRouter 三个上游合并生成。它通过 `modelCatalogPathCandidates` 定位——优先 `CCR_MODEL_CATALOG_PATH` 环境变量，再回退到多个相对路径与 `__dirname` 派生路径，因此打包后的应用也能找到它。

Sources: [catalog-file.ts](packages/core/src/models/catalog-file.ts#L21-L46) [models.json](packages/core/models.json#L1-L50)

`getProviderCatalogModels` 将"用户填写的 baseUrl / 预设 ID / 供应商名"映射到目录中的具体供应商条目，返回其完整模型列表与元数据。映射通过 `presetCatalogProviderIds`（预设 ID → 目录供应商 ID 的对照表，如 `anthropic → ["anthropic"]`）与 `presetCatalogModelOverrides`（少数供应商的硬编码覆盖，如 `kimi-coding` 被重定向到 `K2.7 Code`）完成。当用户为某个已知供应商配置模型时，UI 能借此自动填充模型清单与上下文窗口、定价等元数据，而无需手动逐项录入。

Sources: [model-catalog.ts](packages/core/src/providers/model-catalog.ts#L65-L152)

模型目录在运行时被编译成一个 `CatalogIndex`（按供应商分组的 `providers` 列表），`findBestCatalogProviderMatch` 通过 baseUrl、providerId、providerName 三种方式打分匹配，命中后返回 `matchedBy` 指明匹配依据。这是"模型自动发现"的基础设施，与探针式发现（`probeGatewayProvider` 主动请求上游 `/models` 接口）形成互补：目录提供静态知识，探针提供实时数据。

Sources: [model-catalog.ts](packages/core/src/providers/model-catalog.ts#L152-L220) [probe.ts](packages/core/src/providers/probe.ts#L96-L185)

## 供应商的发现、探测与导入

供应商并非只能手工配置。系统提供了三种"引入供应商"的途径，其数据最终都收敛为 `ProviderDeepLinkPayload`（即一个精简版的供应商描述，含 `baseUrl`、`models`、`protocol`、`apiKey`、`modelMetadata` 等）。

```mermaid
flowchart LR
    subgraph 引入途径
        M[Provider Manifest<br/>远程 JSON 清单] --> V[validateRemoteManifestProvider]
        D[ccr:// Deep Link] --> P[parseProviderDeepLinkPayload]
        L[本地 Agent<br/>claude-code/codex/grok...] --> I[LocalAgentProviderImport]
    end
    V --> C[ProviderDeepLinkPayload]
    P --> C
    I --> C
    C --> G[GatewayProviderConfig]
```

Manifest 导入通过 `fetchProviderManifest` 拉取远程 JSON，经过严格的安全校验——仅允许 HTTPS、禁用压缩、限制 128KB 大小、最多 3 次重定向，并对 baseUrl 做 SSRF 防护（解析 DNS 后校验目标地址）。Deep Link 导入则解析 `ccr://provider` 协议的 URL，`parseProviderDeepLinkPayload` 对每个字段施加长度上限（名称 120 字符、模型 256 字符、模型总数 300 个等）。本地 Agent 导入把 claude-code、codex、grok、kimi、opencode、zcode 等本地代理暴露的模型注册为供应商。

Sources: [manifest-service.ts](packages/core/src/providers/manifest-service.ts#L23-L100) [deep-link.ts](packages/core/src/contracts/deep-link.ts#L102-L190) [app.ts](packages/core/src/contracts/app.ts#L410-L450)

探针（probe）是"配置后验证"的关键。`probeGatewayProvider` 支持 `connectivity`（连通性）、`models`（模型拉取）、`protocols`（协议探测）三种模式，结果按 TTL 缓存（协议 60s、连通性 15s、失败 10s）。协议探测按固定顺序（`openai_responses → openai_chat_completions → anthropic_messages → gemini_*`）依次尝试，产出每个候选协议的 `supported` 布尔值，供 UI 与 `normalizeProviderPresetCapabilities` 用来确定供应商的实际能力。

Sources: [probe.ts](packages/core/src/providers/probe.ts#L55-L96) [config.ts](packages/core/src/config/config.ts#L504-L524)

## 模型自动刷新与账户服务

供应商配置中的 `autoFetchModels` 标志会激活后台的模型自动刷新服务。`syncProviderModelAutoRefreshService` 检查是否存在启用了 `autoFetchModels` 的供应商，若存在则调度定时刷新（默认间隔 10 分钟）。刷新过程对每个启用自动拉取的供应商调用探针的 `models` 模式，将新发现的模型与 `autoFetchKnownModels` 基线做差集，得到 `addedModels`，再合并回 `provider.models`、`modelDisplayNames` 与 `modelMetadata`。

```mermaid
flowchart TB
    T[定时器 10min] --> S[syncProviderModelAutoRefreshService]
    S -->|"hasAutoFetchModelProviders?"| C{有供应商开启<br/>autoFetchModels?}
    C -->|否| Stop[停止服务]
    C -->|是| R[runProviderModelAutoRefresh]
    R --> P[probe mode=models]
    P --> D[与 autoFetchKnownModels 求差集]
    D --> M[合并 models / metadata / displayNames]
    M --> U[更新 profile 模型白名单]
```

这个机制的价值在于：接入像 OpenRouter 这类模型频繁迭代的供应商时，用户无需手动维护模型清单，系统会自动把上游新增的模型纳入路由。同时它还会更新 profile 的模型白名单（`profileAllowlistsUpdated` 计数），让新模型立即可被 Agent 选择。

Sources: [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L28-L105) [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L105-L195)

与"模型"并列的是"账户"维度。`ProviderAccountConfig` 通过 `connectors` 描述如何查询供应商的余额、订阅或配额，连接器分五种来源：`standard`（标准端点）、`http-json`（自定义 HTTP JSON 解析）、`webcontent-json`（浏览器登录后抓取）、`plugin`（插件实现）、`local-estimate`（本地估算）。`account-service.ts` 负责执行这些连接器、缓存快照（默认刷新间隔 5 分钟）、并归一化为 `ProviderAccountSnapshot`，供概览面板展示账户状态。

Sources: [app.ts](packages/core/src/contracts/app.ts#L251-L300) [account-service.ts](packages/core/src/providers/account-service.ts#L1-L120)

## 从供应商到可路由模型

配置的最终产物是"可路由模型标识符"。`availableGatewayModelIds` 将每个启用供应商的每个模型展开为 `<providerName>/<modelName>` 形式的全局标识符，例如 `OpenAI/gpt-4o` 或 `Anthropic/claude-sonnet-4-20250514`。这个标识符是路由引擎与模型解析的入口：`ModelRegistry` 据此建立大小写不敏感的模型索引，`resolve` 方法支持 `provider/model` 显式选择器、裸模型名（唯一匹配时）与网关虚拟模型三种解析方式。

```mermaid
flowchart LR
    Providers["GatewayProviderConfig[]"] --> A[availableGatewayModelIds]
    A -->|"provider/model"| G[网关模型标识符集合]
    V[virtualModelProfiles] -->|"前缀/后缀/别名展开"| G
    G --> M[ModelRegistry]
    M -->|"resolve()"| R[RouteModelRef]
    R --> E[路由执行计划]
```

供应商的运行时 ID（`providerRuntimeId`）是一个稳定的哈希派生标识符：优先使用显式 `id`，否则对 `name` 做 NFKD 归一化 + 去重音 + 转小写 + 替换非法字符，再拼接 SHA256 哈希的前 10 位，确保同名供应商不会冲突。这个 ID 用于请求头注入、路由追踪等下游环节。

Sources: [app.ts](packages/core/src/contracts/app.ts#L1086-L1140) [model-registry.ts](packages/core/src/routing/model-registry.ts#L11-L58) [model-registry.ts](packages/core/src/routing/model-registry.ts#L180-L200)

供应商与"Agent 的模型选择"通过 `profile` 配置衔接。`ProfileConfig` 针对 claude-code 区分了 `model`、`sonnetModel`、`opusModel`、`haikuModel`、`fableModel`、`smallFastModel` 等细分槽位，针对 codex 使用单一的 `model` + `providerId`。这些槽位最终填写的值，正是上文所述"可路由模型标识符"，从而把"用户想用哪个模型"与"这个模型由哪个供应商服务"绑定起来。若一个模型在多个供应商下都可用，`preferredProvider` 与路由规则（详见[路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi)）决定最终落点。

Sources: [app.ts](packages/core/src/contracts/app.ts#L1414-L1478) [default-config.ts](packages/core/src/config/default-config.ts#L122-L160)

## 小结与阅读建议

本页梳理了 CCR 模型与供应商配置的完整链路：从 SQLite 持久化与旧配置迁移，到供应商预设目录的匹配逻辑，再到 `GatewayProviderConfig` 的字段语义、模型目录的元数据补全、探针与 manifest 的引入途径、模型自动刷新与账户服务，最终收敛为可路由的 `provider/model` 标识符。

要深入理解这些配置如何被消费，建议继续阅读：[供应商预设与目录体系](10-gong-ying-shang-yu-she-yu-mu-lu-ti-xi) 深入预设的实现细节；[路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 了解 `ModelRegistry` 如何把模型标识符编译为路由目标；[凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi) 了解 `credentials` 凭据池的调度；[账户服务与模型自动刷新](12-zhang-hu-fu-wu-yu-mo-xing-zi-dong-shua-xin) 深入了解账户连接器与自动刷新。