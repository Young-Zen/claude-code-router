本页聚焦 Claude Code Router（CCR）中"供应商"这一核心概念的**静态描述层**：如何用一套类型化的预设（Preset）描述已知供应商的端点、协议、别名与账户凭据连接器，以及如何通过一份庞大的模型目录（Catalog）为任意供应商动态补充模型元数据与计费信息。这里不涉及请求如何路由到具体模型（见[路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)），也不展开凭据轮换与限流（见[凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi)），而是聚焦"供应商长什么样、系统如何识别并补全它"这一前置问题。

Sources: [index.ts](packages/core/src/providers/presets/index.ts#L1-L114)

## 核心概念：ProviderPreset 类型

整个目录体系建立在一个核心类型 `ProviderPreset` 之上。它把"一个供应商"抽象为六个字段：`id`（唯一标识）、`name`（显示名）、`aliases`（别名列表，用于身份模糊匹配）、`endpoints`（端点数组，每个端点绑定一组协议）、`account`（账户凭据连接器配置，可为空）以及若干可选的默认模型、官网地址与官方密钥正则。其中 `endpoints` 是最关键的部分——一个供应商可以同时暴露多个 Base URL，每个 URL 上声明它支持哪些协议，例如 MiniMax 同时提供 OpenAI 兼容端点和 Anthropic 兼容端点，二者以不同的子路径区分。

Sources: [types.ts](packages/core/src/providers/presets/types.ts#L1-L38)

`ProviderPresetEndpoint` 的 `protocols` 字段直接引用网关协议枚举 `GatewayProviderProtocol`，其取值包括 `openai_responses`、`openai_chat_completions`、`anthropic_messages`、`gemini_generate_content`、`gemini_interactions` 五种。这意味着预设层与协议适配层共享同一套协议词汇表，供应商预设声明"我支持哪些协议"，而[协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie)负责在运行时把请求翻译到对应协议。

Sources: [app.ts](packages/core/src/contracts/app.ts#L146-L160)

`account` 字段引用了更复杂的 `ProviderAccountConfig` 类型，它描述供应商账户如何连接以获取余额、配额等计量信息。连接器（Connector）有五种来源：`standard`（标准端点）、`http-json`（自定义 HTTP + JSONPath 映射）、`webcontent-json`、`plugin`、`local-estimate`。DeepSeek 预设就是一个典型例子——它声明了一个 `http-json` 连接器，请求 `https://api.deepseek.com/user/balance`，用三条 JSONPath 表达式（`$.balance_infos[0].total_balance` 等）把响应映射为余额、赠送余额与充值余额三个计量项。

Sources: [app.ts](packages/core/src/contracts/app.ts#L251-L300) · [deepseek/index.ts](packages/core/src/providers/presets/deepseek/index.ts#L3-L53)

## 预设注册表与统一导出

所有供应商预设被集中注册在 `presets/index.ts` 的 `providerPresets` 数组中，目前共 **30 个预设**（对应 25 个目录、多个供应商因地域或计费计划拆分出多个预设）。数组顺序本身有意义：它决定了后续按 Base URL 或身份匹配时的优先级。同时该文件导出了两个关键的查询函数：`findProviderPreset(id)` 按精确 ID 查找，`findProviderPresetByBaseUrl(baseUrl)` 通过 `providerPresetMatchesBaseUrl` 做 URL 归一化匹配。

Sources: [index.ts](packages/core/src/providers/presets/index.ts#L40-L83)

值得注意的设计细节是 `getProviderPresets()` 通过 `JSON.parse(JSON.stringify(...))` 做**深拷贝**后再返回，防止调用方直接修改内部注册表。这个注册表被管理服务器（Web/Electron 主进程）通过 `getProviderPresets` 暴露给 UI 层，用于供应商选择器、预设图标映射和身份安全校验等场景。

Sources: [index.ts](packages/core/src/providers/presets/index.ts#L85-L88) · [management-server.ts](packages/core/src/web/management-server.ts#L34-L333)

### 预设全景表

| 预设 ID | 名称 | 主要协议 | 是否带账户连接器 |
|---------|------|---------|----------------|
| `openai` | OpenAI | openai_responses / chat_completions | 否 |
| `anthropic` | Anthropic | anthropic_messages | 否 |
| `gemini` | Google Gemini | gemini_* | 否 |
| `openrouter` | OpenRouter | openai_chat_completions | 是（余额） |
| `deepseek` | DeepSeek | openai_chat_completions | 是（余额） |
| `minimax-global` / `minimax-cn` | MiniMax 全球/中国 | openai + anthropic | 否 |
| `xiaomi` + 三个 token-plan | Xiaomi MiMo | openai + anthropic | 否 |
| `zhipu-cn-coding` / `zhipu-cn-general` | 智谱（编码/通用） | openai_chat_completions | 是（5h/周配额） |
| `zai-global-coding` / `zai-global-general` | Z.AI | openai_chat_completions | 是（配额） |
| `kimi-coding` | Kimi Code - Coding Plan | anthropic_messages | 否 |
| `code0` / `claudeapi` | code0.ai / claudeapi | anthropic + openai | 否 |

Sources: [index.ts](packages/core/src/providers/presets/index.ts#L40-L75) · [minimax/index.ts](packages/core/src/providers/presets/minimax/index.ts#L5-L45)

## 身份识别与 URL 匹配

系统识别"某个自定义 Base URL 到底对应哪个已知供应商"依赖两套匹配逻辑，均位于 `presets/utils.ts`。

**URL 匹配**：`providerEndpointMatchesBaseUrl` 先把两个 URL 解析为协议 + 主机 + 路径三元组，协议与主机必须严格一致，路径则采用"前缀包含"策略——只要候选路径是端点路径的前缀（或反之），或其中一方是根路径 `/`，即判定匹配。这保证了用户粘贴的 `https://api.openai.com/v1/chat/completions` 仍能被识别为 OpenAI（端点路径为 `/v1`）。URL 解析前还会经过 `providerUrlWithDefaultScheme` 补全协议，无协议输入默认走 `https://`，而 `localhost` 与环回地址则走 `http://`。

Sources: [utils.ts](packages/core/src/providers/presets/utils.ts#L27-L146) · [url.ts](packages/core/src/providers/url.ts#L69-L86)

**身份匹配**：`findProviderPresetsByIdentity` 对预设的 `id`、`name`、`aliases` 做归一化（去空格、转小写、只保留字母数字与中文字符），然后计算匹配得分——完全相等得 10000+，子串包含得长度分，取最高分排序。这套机制让"minimaxi"这类用户输入能正确落到 `minimax-cn` 预设的别名 `minimaxi` 上。

Sources: [utils.ts](packages/core/src/providers/presets/utils.ts#L91-L128)

此外，`utils.ts` 还预留了三个安全校验函数（`providerIdentitySafetyIssueInList`、`providerApiKeySafetyIssueInList`、`providerEndpointCanReceiveProviderApiKeyInList`），当前实现均返回 `undefined`（占位），但被 `manifest-service.ts` 在导入远程供应商清单时调用，用于未来防止伪装成官方供应商的钓鱼清单。

Sources: [utils.ts](packages/core/src/providers/presets/utils.ts#L44-L86) · [manifest-service.ts](packages/core/src/providers/manifest-service.ts#L128-L180)

## 账户连接器与预设工厂模式

并非所有预设都只是静态数据。当供应商需要展示实时余额或配额时，预设内嵌了账户连接器。智谱与 Z.AI 系列预设展示了**配额型连接器**：用 JSONPath 过滤器（如 `$.data.limits[?(@.type=="TOKENS_LIMIT" && @.unit==3)].percentage`）从智谱的用量接口提取 5 小时配额与周配额的百分比，并映射到 `quota` 类型的计量项。这些连接器的实际抓取与刷新逻辑属于账户服务范畴，见[账户服务与模型自动刷新](12-zhang-hu-fu-wu-yu-mo-xing-zi-dong-shua-xin)。

Sources: [zhipu-cn-general/index.ts](packages/core/src/providers/presets/zhipu-cn-general/index.ts#L3-L37)

另一个值得注意的模式是**预设工厂函数**。Xiaomi MiMo 因存在"主端点 + 三个 token-plan 地域端点（中国/新加坡/欧洲）"，使用了 `createXiaomiMimoProviderPreset` 工厂函数，以同一套模板参数化出四个预设，共享 `defaultModels` 与官网地址，仅 `id`、`name`、`aliases` 和 Base URL 不同。这种工厂模式避免了四个高度相似对象的重复声明。

Sources: [xiaomi/index.ts](packages/core/src/providers/presets/xiaomi/index.ts#L10-L66)

以下 Mermaid 图概括预设体系的静态结构及其与协议/账户层的关系：

```mermaid
graph TD
    subgraph Preset["供应商预设层"]
        PT[ProviderPreset] --> E[ProviderPresetEndpoint]
        PT --> A[ProviderAccountConfig]
        PT --> AL[aliases / defaultModels / officialApiKeyPatterns]
        E --> P[GatewayProviderProtocol]
        A --> C[Connector: standard / http-json / webcontent-json / plugin]
    end
    REG[providerPresets 注册表] --> PT
    REG --> FID[findProviderPreset]
    REG --> FBURL[findProviderPresetByBaseUrl]
    PT --> CATALOG[模型目录匹配]
    P --> ADAPTER[协议适配层]
    C --> ACCOUNT[账户服务层]
```

Sources: [types.ts](packages/core/src/providers/presets/types.ts#L1-L48) · [index.ts](packages/core/src/providers/presets/index.ts#L40-L88)

## 模型目录：从预设到元数据补全

预设只声明了"供应商有哪些端点与协议"，却通常不携带完整的模型列表与计费信息。这一缺口由 **models.json 模型目录**填补。`models/catalog-file.ts` 定义了目录文件的查找顺序：依次尝试环境变量 `CCR_MODEL_CATALOG_PATH`、`CCR_MODELS_JSON_PATH`，再到当前工作目录与 `packages/core/models.json` 等多个固定候选路径，找到第一个存在的文件即加载。

Sources: [catalog-file.ts](packages/core/src/models/catalog-file.ts#L10-L42)

这份 `models.json` 体积庞大（约 55 万行），由 `scripts/generate-models-json.mjs` 从三个上游数据源聚合而成：LiteLLM 的 `model_prices_and_context_window.json`、models.dev API 以及 OpenRouter 模型 API。文件头部记录了 `schemaVersion`、生成时间、三个源以及一个 `summary`（当前聚合了 3867 个模型、194 个供应商、8720 条计费报价）。每个模型条目以 `provider + model` 组合为键，携带 `displayName`、来源列表等元数据。

Sources: [models.json](packages/core/models.json#L1-L49) · [generate-models-json.mjs](scripts/generate-models-json.mjs#L1-L30)

`providers/model-catalog.ts` 负责把这份原始目录"索引化"并响应查询。`getProviderCatalogModels` 接收一个包含 `providerPresetId`、`baseUrl`、`name` 等字段的请求，返回该供应商的模型列表、显示名映射、模型元数据与匹配方式（`matchedBy`）。整个索引构建流程为：遍历目录中的每个模型条目及其 `sourceRecords`，过滤掉无法路由文本的模型，按 `provider` 聚合出每个供应商的模型集合、API URL 集合、Token 集合（用于匹配）以及模型元数据。

Sources: [model-catalog.ts](packages/core/src/providers/model-catalog.ts#L75-L132) · [model-catalog.ts](packages/core/src/providers/model-catalog.ts#L132-L200)

模型元数据的提取尤其重要：从 `limits` 字段取上下文窗口（`contextTokens`/`inputTokens`/`maxTokens` 三者取最大）、最大输出 token 数；从 `capabilities` 取 `imageInput`、`webSearch` 能力；从 `metadata.reasoningOptions` 推断支持的推理强度级别（low/medium/high/xhigh/max/ultra）；从 `pricing.offers` 匹配出该模型对应的计费报价，并归一化为 `inputUsdPerMillionTokens`、`outputUsdPerMillionTokens`、缓存读写等标准字段。

Sources: [model-catalog.ts](packages/core/src/providers/model-catalog.ts#L253-L385)

### 预设 ID 到目录供应商的桥接

模型目录中的 `provider` 标识符与预设的 `id` 并不总是一一对应，因此 `model-catalog.ts` 维护了一张映射表 `presetCatalogProviderIds`，例如预设 `bailian` 对应目录中的 `alibaba-cn`，`kimi-coding` 对应 `kimi-for-coding`，`zhipu-cn-coding` 对应 `zhipuai-coding-plan`。此外还有 `presetCatalogModelOverrides`，用于少数预设需要**完全覆盖**目录数据的情况（如 `kimi-coding` 只暴露单个 `kimi-for-coding` 模型并自定义显示名 "K2.7 Code"）。

Sources: [model-catalog.ts](packages/core/src/providers/model-catalog.ts#L43-L73)

### 匹配策略与优先级

`findBestCatalogProviderMatch` 采用三级降级匹配策略，按得分从低到高（越低越优）排序选出最优供应商：

| 匹配方式 | matchedBy | 得分基准 | 说明 |
|---------|-----------|---------|------|
| Base URL 匹配 | `base-url` | 0~12+ | URL 主机/路径前缀匹配，最精确 |
| 预设 ID 匹配 | `provider-id` | 20+ | 通过预设 ID 映射到目录供应商 Token |
| 名称匹配 | `provider-name` | 40+ | 名称/主机名的 Token 包含匹配，最模糊 |

Base URL 匹配优先的原因在于它是**确定性最强**的信号——用户提供的 Base URL 直接对应目录中某个供应商的 `apiUrls` 集合。而名称匹配仅在既无 URL 也无预设 ID 时兜底，得分最高（最不可靠）。匹配完成后按模型数量降序作为次要排序，保证结果稳定。

Sources: [model-catalog.ts](packages/core/src/providers/model-catalog.ts#L450-L504)

## 供应商图标与远程清单

目录体系还包含两个外围能力。**图标检测**（`providers/icons.ts`）在用户未提供图标时，从供应商 Base URL 推导站点地址，依次尝试 favicon 服务（Google faviconV2）、HTML 页面中 `<link rel="icon">` 标签以及直接的 `/favicon.ico`、`/apple-touch-icon.png` 候选，下载后缓存到 `provider-icons` 目录。**远程清单**（`providers/manifest-service.ts`）则允许从外部 HTTPS URL 拉取供应商清单（manifest），并用与预设相同的解析逻辑校验其 Base URL、账户连接器与 API Key 目标，防止 SSRF 与钓鱼——它复用了 `parseProviderManifestPayload`（见 `contracts/deep-link.ts`），该解析器同时服务于 deep link 与 manifest 两种入口。

Sources: [icons.ts](packages/core/src/providers/icons.ts#L14-L60) · [manifest-service.ts](packages/core/src/providers/manifest-service.ts#L20-L60) · [deep-link.ts](packages/core/src/contracts/deep-link.ts#L180-L250)

## 小结与阅读建议

供应商预设与目录体系共同构成了 CCR 的"供应商知识库"：预设提供**静态骨架**（端点、协议、别名、账户连接器），目录提供**动态血肉**（模型列表、能力元数据、计费信息），二者通过预设 ID 映射桥接，再由 URL/ID/名称三级匹配策略在运行时对接用户输入。理解了这一层后，建议继续阅读以下页面以了解其下游消费方式：

- 预设声明的协议如何被用于请求转发：见[协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie)
- 账户连接器如何真正抓取并刷新余额/配额：见[账户服务与模型自动刷新](12-zhang-hu-fu-wu-yu-mo-xing-zi-dong-shua-xin)
- 供应商凭据如何被池化、限流与冷却：见[凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi)