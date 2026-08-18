本页深入剖析 CCR（Claude Code Router）核心中「路由配置编译」与「模型解析」两个紧密耦合的子系统。它们共同构成了从用户配置声明到请求级路由决策、再到上游协议级模型重写的完整链路：`compileRouterConfig` 将 `AppConfig` 一次性编译为带诊断信息的不可变中间表示，`ModelRegistry` 则提供一套确定性的「模型选择器解析级联」算法，将任意字符串形式的选择器（`provider/model`、裸模型名、逗号分隔等）归一化并绑定到具体的供应商与模型。理解这两个模块，是理解后续 [路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi) 与 [协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie) 的前提。

Sources: [contracts.ts](packages/core/src/routing/contracts.ts#L1-L35)

## 配置编译：从 AppConfig 到 CompiledRouterConfig

路由编译的入口是 `compileRouterConfig(config, options)`，它接收完整的 `AppConfig`，返回一个 `CompiledRouterConfig` 对象，其中包含四个核心产物：`diagnostics`（编译期诊断集合）、`fallback`（经校验后的默认降级配置）、`modelRegistry`（供后续请求期解析复用）以及 `rules` / `profileRoutings`（已编译的规则数组）。编译过程首先实例化一个 `ModelRegistry`，随后并行编译顶层 `Router.rules` 与 `profile.profiles` 各自的 `routing.rules`，最后合并所有来源的诊断信息。值得注意的是，若默认降级配置引用了未配置的模型，编译器会主动过滤掉这些非法条目，返回一个 `models` 字段被裁剪后的 `fallback` 副本，而不是原样透传。

Sources: [config-compiler.ts](packages/core/src/routing/config-compiler.ts#L35-L75)

单条规则的编译核心是 `compileRouterRule`，它按顺序完成四件事：先通过 `routerRuleRewrites` 归一化规则的三种重写写法（`rewrites` 数组、单数 `rewrite`、以及遗留的 `target` 简写——后者会被展开为 `request.body.model` 的 `set` 操作），再逐条调用 `compileConfiguredRouteRewrite` 编译；随后生成脚本规则的静态诊断（`scriptRuleDiagnostics`）；接着从已编译重写中提取「目标供应商名」与「目标模型值」，通过 `ModelRegistry.resolve` 校验模型是否存在、是否与目标供应商冲突；最后追加降级模型的诊断。一个规则的 `active` 标志只有在「非空且无诊断」时才为 `true`——脚本规则要求 `script` 存在，其余规则要求至少有一条有效重写。

Sources: [config-compiler.ts](packages/core/src/routing/config-compiler.ts#L118-L180)

Profile 维度的编译遵循相同的规则编译函数，但有一个关键差异：`compileProfileRoutings` 在调用 `compileRouterRule` 时显式传入 `allowScript: false`，这意味着 Agent Profile 内的路由规则不支持 Node.js 脚本类型，编译期会直接产出 `script-api-unsupported` 诊断。此外，`configuredProfileDiagnostics` 会单独扫描每个启用 Profile 的 `model` 字段，若其引用了未配置的模型则生成 `profile-model-not-configured` 诊断——这类诊断的 `source` 被标记为 `builtin`，区别于规则诊断的 `rule` / `profile` 来源。

Sources: [config-compiler.ts](packages/core/src/routing/config-compiler.ts#L76-L118)

诊断码由 `RouteDiagnosticCode` 联合类型统一约束，覆盖了编译期与运行期所有可预期的失败模式，包括模型未配置（`rule-model-not-configured`、`fallback-model-not-configured`、`profile-model-not-configured`、`custom-model-not-configured`、`script-model-not-configured`）、供应商模型冲突（`rule-provider-model-conflict`）、重写非法（`rule-rewrite-invalid`）以及脚本相关的四类错误（`script-api-unsupported`、`script-source-invalid`、`script-runtime-error`、`script-timeout`）。每个诊断都携带 `source` 字段用于归因到 `builtin` / `custom` / `default` / `profile` / `rule` / `subagent` 六种来源之一。

Sources: [contracts.ts](packages/core/src/routing/contracts.ts#L20-L35)

```mermaid
flowchart LR
    A[AppConfig] --> B["compileRouterConfig()"]
    B --> C["new ModelRegistry(config)"]
    B --> D["compile Router.rules"]
    B --> E["compile profile.routing.rules"]
    B --> F["fallbackModelDiagnostics"]
    B --> G["configuredProfileDiagnostics"]
    D --> H["compileRouterRule"]
    E --> H
    H --> I["compileConfiguredRouteRewrite"]
    H --> J["scriptRuleDiagnostics"]
    H --> K["modelRegistry.resolve()"]
    D & E & F & G --> L[diagnostics 合并]
    L --> M["CompiledRouterConfig"]
    C --> M
```

## ModelRegistry：模型选择器解析级联

`ModelRegistry` 是整个模型解析体系的中枢。它接收 `Providers` 与 `virtualModelProfiles` 两个配置片段，在构造时通过 `availableGatewayModelIds(config)` 预计算所有「网关可见模型 ID」，并以小写形式存入 `gatewayModels` Map 作为后续精确匹配的索引。这个索引包含了所有启用供应商的 `providerName/modelName` 组合，以及由虚拟模型 Profile（`match.prefixes`、`match.suffixes`、`match.exactAliases`）扩展出来的额外别名。

Sources: [model-registry.ts](packages/core/src/routing/model-registry.ts#L12-L22)

`resolve(value, options)` 方法实现了一个**优先级严格的四级解析级联**。第一级：当 `options.providerName` 存在时，先通过 `findProvider` 定位供应商，再在该供应商的 `models` 列表中做不区分大小写的精确匹配；第二级：将选择器按 `/` 解析为 `provider/model` 形式，定位供应商后匹配其模型；第三级：在预构建的 `gatewayModels` 索引中做小写精确命中（返回 `kind: "gateway"` 的引用）；第四级：遍历所有启用供应商的模型列表做全量匹配——若精确命中恰好一个则返回，命中多个则返回 `undefined`（歧义拒绝），否则降级为不区分大小写匹配，同样要求唯一命中。

Sources: [model-registry.ts](packages/core/src/routing/model-registry.ts#L23-L70)

选择器的归一化由两个纯函数完成。`normalizeRouteSelector` 负责去除空白，并将「逗号分隔」的 `provider, model` 形式归一化为 `provider/model` 形式——这是为了兼容部分用户习惯用逗号书写供应商与模型的历史用法。`parseProviderModelSelector` 则在此基础上按第一个 `/` 切分供应商与模型部分。这两个函数构成了所有下游选择器处理（包括条件匹配、执行计划、用量归因）的统一前置步骤。

Sources: [model-registry.ts](packages/core/src/routing/model-registry.ts#L137-L163)

`findProvider` 通过 `providerAliases` 生成的别名集合来定位供应商，别名集合包含 `name`、`id`、`provider` 以及 `providerRuntimeId` 四个维度的值（均归一化为小写）。`providerRuntimeId` 是一个确定性哈希：若供应商显式提供了 `id` 则直接使用其净化后的值，否则基于 `name` 规范化后与 `baseUrl` 拼接做 SHA-256 取前 10 位，生成形如 `provider-<normalized>-<hash>` 的运行时标识。此外，`providerSelectorBase` 会剥离内部协议后缀（如 `openai_chat_completions`、`anthropic_messages` 等 `::` 协议标记），使 `findProvider` 能正确识别带协议能力后缀的供应商引用。

Sources: [model-registry.ts](packages/core/src/routing/model-registry.ts#L72-L100)

`ModelRegistry` 实例通过 `modelRegistryForConfig` 被缓存在一个 `WeakMap<object, ModelRegistry>` 中，以配置对象为键。这意味着同一份 `AppConfig` 对象在整个进程生命周期内复用一个注册表实例，避免了重复构建 `gatewayModels` 索引的开销；同时也保证了缓存会随配置对象被垃圾回收，不会造成内存泄漏。`resolveProviderModel` 与 `resolveUniqueProviderModel` 是两个便捷包装：前者将解析结果限定为 `kind === "provider"`，后者还额外要求选择器不含显式 `provider/model` 前缀（即只能通过「裸模型名唯一匹配」的方式解析）。

Sources: [model-registry.ts](packages/core/src/routing/model-registry.ts#L86-L123)

| 解析方法 | 输入约束 | 返回类型 | 典型调用方 |
| --- | --- | --- | --- |
| `resolve` | 任意选择器 | `RouteModelRef \| undefined` | 规则编译、脚本结果归一化、执行计划 |
| `resolveProviderModel` | 任意选择器 | `{model, provider} \| undefined`（仅 provider 类型） | 上游执行器、核心网关配置编译 |
| `resolveUniqueProviderModel` | 裸模型名（无 `/`） | `{model, provider} \| undefined`（唯一匹配） | 上游执行器、核心网关配置编译 |
| `isConfigured` | 任意选择器 | `boolean` | 编译期诊断、降级校验 |
| `findProvider` | 供应商别名 | `GatewayProviderConfig \| undefined` | 目标供应商解析、运行时拓扑 |

Sources: [model-registry.ts](packages/core/src/routing/model-registry.ts#L23-L123)

## 重写编译与模型提取

重写（rewrite）是规则改变请求行为的唯一载体。`compileConfiguredRouteRewrite` 与 `compileScriptRouteRewrite` 是两个编译入口，前者处理配置中声明的静态重写（`configured = true`），后者处理脚本动态返回的重写（`configured = false`）。编译产物 `CompiledRouteRewrite` 将原始 `key` 字符串（如 `request.body.model`）解析为 `scope`（`body` / `headers`）与 `path`（字符串数组）两部分，并校验操作的合法性。支持的操作有六种：`set`、`delete`、`array-append`、`array-prepend`、`array-remove`、`array-replace`。

Sources: [rewrite.ts](packages/core/src/routing/rewrite.ts#L51-L124)

`parseRewritePath` 承担路径解析与安全防护的双重职责。它要求路径必须以 `request` 开头，第二段必须是 `header` / `headers` / `body` 之一，并拒绝任何包含 `__proto__`、`constructor`、`prototype` 等原型污染段的路径。对于 header 作用域，配置声明的重写（`protectHeaders = true`）还额外禁止修改一组受保护的 header——包括 `authorization`、`api-key`、`cookie` 等敏感字段，以及所有 `x-auth-*`、`x-ccr-*` 前缀的自定义头，防止路由规则意外篡改认证与网关内部状态。

Sources: [rewrite.ts](packages/core/src/routing/rewrite.ts#L126-L148)

两个提取函数是编译期「模型解析」与「目标供应商解析」的桥梁。`effectiveBodyModelRewriteValue` 遍历所有已编译重写，仅识别 `scope === "body"` 且 `path === ["model"]` 的重写，按顺序应用 `set` / `delete` 操作，返回最终生效的模型字符串值。`effectiveTargetProviderName` 则聚焦于三个目标供应商 header（`x-target-provider`、`x-gateway-target-provider`、`x-target-providers`），返回优先级最高的目标供应商名。`configuredRewriteValue` 对 `request.body.model` 做了特殊处理：其值会先经 `normalizeRouteSelector` 归一化，再回退为原值。

Sources: [rewrite.ts](packages/core/src/routing/rewrite.ts#L172-L199)

```mermaid
flowchart TB
    subgraph 编译期
        R1["RouterRuleRewrite (配置)"] --> C1["compileConfiguredRouteRewrite"]
        R2["脚本返回的 rewrite"] --> C2["compileScriptRouteRewrite"]
        C1 --> P["parseRewritePath"]
        C2 --> P
        P --> M["CompiledRouteRewrite"]
    end
    subgraph 提取
        M --> E1["effectiveBodyModelRewriteValue"]
        M --> E2["effectiveTargetProviderName"]
        E1 --> MR["modelRegistry.resolve()"]
        E2 --> FP["modelRegistry.findProvider()"]
    end
    subgraph 应用
        M --> A["applyCompiledRouteRewrite"]
        A --> BODY["setPathValue / deletePathValue"]
        A --> HDR["header 读写"]
    end
```

## 执行计划与降级模型链

`createRouteExecutionPlan` 是编译产物从「声明」走向「可执行尝试序列」的落点。它接收请求体中的模型、降级配置与 `ModelRegistry`，依据 `fallback.mode` 生成 `RouteExecutionPlan`：当 `mode === "off"` 或请求无 body 时，仅生成单一尝试（index 0）；当 `mode === "retry"` 时，按 `retryCount`（被 clamp 到 `[0, 9999]`）生成 N+1 个相同模型的重复尝试；当 `mode === "model-chain"` 时，则将主模型与降级模型列表拼接去重后逐一映射为尝试。每个尝试都会通过 `modelRegistry.resolve` 预解析出 `target`（`RouteModelRef`），供上游执行器直接使用。

Sources: [execution-plan.ts](packages/core/src/routing/execution-plan.ts#L11-L73)

上游执行器 `buildUpstreamAttempts` 是执行计划的消费方。它先判断协议是否为 `gemini_generate_content`（该协议下模型编码在 URL 路径而非 body 中），据此决定从 body 还是从 `routedModel` 取主模型，然后调用 `createRouteExecutionPlan` 生成尝试列表，再映射为 `UpstreamAttempt` 数组。这标志着模型解析从「路由决策层」过渡到「上游传输层」的边界——执行计划中的 `target` 已经包含了具体的 `provider` 与 `model`，后续的凭据选择、协议适配都以此为锚点。

Sources: [executor.ts](packages/core/src/gateway/upstream/executor.ts#L1025-L1050)

## 脚本结果归一化中的模型解析

脚本类型规则是唯一能在**运行期**动态产出模型选择的规则类型。`normalizeRouteScriptResult` 接收脚本执行结果与编译产物，完成「动态值 → 结构化路由决策」的归一化。它首先校验返回值的形态（`null` / `false` / `true` / 对象），限制结果体不超过 64KB、动态重写不超过 32 条；随后将脚本返回的 `model` 字段（或重写中隐含的 `request.body.model` 值）通过 `modelRegistry.resolve(selectedModel, { providerName })` 解析，其中 `providerName` 来自重写中提取的目标供应商头。

Sources: [route-script-result.ts](packages/core/src/routing/route-script-result.ts#L26-L115)

脚本结果的模型解析优先级与编译期一致但更动态：`dynamicModel`（脚本显式返回的 `result.model`）优先于 `rewrittenModel`（重写中的 `request.body.model`），两者都未提供时回退到编译期已解析的 `compiledRule.model`。若脚本返回了无法解析的模型，则生成 `script-model-not-configured` 诊断并使 `matched = false`；若目标供应商与解析出的模型供应商不一致，则标记为 `script-invalid-result`。脚本还可动态返回 `fallback` 配置，经 `normalizeScriptFallback` 校验其 `mode`、`retryCount`、`models` 的合法性，且每个降级模型都必须通过 `isConfigured` 校验。

Sources: [route-script-result.ts](packages/core/src/routing/route-script-result.ts#L66-L156)

## 编译产物的运行期消费

编译产物最终被 `ClaudeCodeRouterPlugin` 在构造时一次性消费：构造函数中调用 `compileRouterConfig(config, { scriptValidationErrors })` 并持有结果。`scriptValidationErrors` 来自脚本运行时的 `prepare` 预校验阶段——它会对所有启用的脚本规则执行 `validate`，将失败信息以 `Map<ruleId, error>` 的形式注入编译过程，使脚本的语法/运行时错误能在编译期就被捕获并反映在诊断中。

Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L57-L61)

请求期的 `resolveConfiguredRouteDecision` 将编译产物组装成一个有序的 `RoutePolicyEngine` 策略链：自定义路由（`custom`）→ Claude Code 内置子代理（`builtin-agent-claude-code-subagent`）→ Profile 规则 → 顶层规则 → 子代理环境变量 → 客户端模型 → 内置代理 → 默认兜底。每个策略通过 `resolveRouterRule` 评估已编译规则，其中 `condition` 类型规则评估条件表达式，`model-prefix` 类型规则做模型名前缀匹配，`script` 类型规则执行脚本运行时。规则的 `active` 标志（编译期确定）决定了其是否参与评估。

Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L292-L432)

模型解析在请求期还有一个「公开模型 ID」的间接层。`resolveGatewayPublicModelId` 仅处理以 `claude-` 开头的选择器：它先判断该选择器是否已经是已配置的网关模型，若是则原样返回；否则尝试通过 Claude Code 的「可发现模型」逻辑（`resolveClaudeCodeDiscoveredModelId`）或 Claude App 网关路由（`resolveClaudeAppGatewayRouteModel`）将其映射到真实的底层模型。这一层使得客户端发送的 Claude 原生模型别名（如 `claude-sonnet-4-5`）能够被透明地重定向到 CCR 配置中对应的供应商模型。

Sources: [model-discovery.ts](packages/core/src/gateway/features/model-discovery.ts#L598-L608)

```mermaid
sequenceDiagram
    participant C as 客户端
    participant P as ClaudeCodeRouterPlugin
    participant CP as CompiledRouterConfig
    participant R as ModelRegistry
    participant S as RouteScriptRuntime
    C->>P: routeRequest(body)
    P->>CP: 使用编译产物 + modelRegistry
    P->>R: resolve(显式 body.model)
    P->>S: 脚本规则 execute()
    S-->>P: { status, value }
    P->>P: normalizeRouteScriptResult()
    P->>R: resolve(脚本模型)
    P->>P: 策略引擎评估 + 应用重写
    P-->>C: { body, decision(model, fallback, source) }
```

## 模型解析的协议感知重写

当路由决策完成后，上游执行器还需要将「逻辑模型选择器」重写为「协议感知的物理模型选择器」。`rewriteModelSelectorForProtocol` 的流程是：先经 `resolveGatewayPublicModelId` 归一化公开模型 ID，再通过 `modelRegistry.resolve(publicModel, { providerName })` 解析出供应商与模型，最后调用 `providerSelectorNameForProtocol` 依据目标协议选出供应商的能力内部名（`providerCapabilityInternalName`）或运行时 ID（`providerRuntimeId`），拼接为 `providerName/model` 形式。这一步是模型解析与协议适配的交汇点，其详细机制见 [协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie)。

Sources: [executor.ts](packages/core/src/gateway/upstream/executor.ts#L210-L248)

核心网关配置编译（`compileCoreGatewayConfig`）中也存在一个平行的解析包装 `rewriteModelSelectorForCoreGatewayProfile`，它复用 `resolveConfiguredProviderModelSelector` 与 `resolveUniqueConfiguredProviderModelSelector` 两个封装（分别对应 `resolveProviderModel` 与 `resolveUniqueProviderModel`），将客户端协议下的模型选择器映射为核心网关内部使用的供应商选择器名。这两个封装定义在 [model-resolution.ts](packages/core/src/routing/model-resolution.ts#L1-L17)，是 `ModelRegistry` 面向不同消费场景的最小化门面。

Sources: [config-compiler.ts](packages/core/src/gateway/core-runtime/config-compiler.ts#L414-L440)

## 小结

「路由配置编译」与「模型解析」共同构成了 CCR 路由决策链路的静态骨架：编译阶段将分散的配置声明收敛为带诊断的不可变中间表示，并在编译期就完成绝大多数模型引用的合法性校验，将错误尽早暴露而非延迟到请求期；模型解析则以 `ModelRegistry` 的确定性级联算法为核心，为编译期校验、请求期决策、执行计划构建、上游协议重写四个阶段提供统一的解析语义。理解这一骨架后，建议继续阅读 [路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi) 以了解运行期规则评估与脚本隔离执行的细节，以及 [协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie) 以深入模型选择器向物理协议选择器转换的完整链路。