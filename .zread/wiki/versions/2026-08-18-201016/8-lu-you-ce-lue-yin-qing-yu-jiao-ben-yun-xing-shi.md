本页深入解析 claude-code-router 路由决策层的两大核心机制：**策略引擎（Policy Engine）** 与 **脚本运行时（Script Runtime）**。策略引擎以「有序策略链 + 首个命中」的模型组织整个路由决策流程，将内置规则、自定义规则、Profile 规则、脚本规则与兜底决策统一为可插拔的 `RoutePolicy` 抽象；脚本运行时则为 `type: "script"` 的路由规则提供隔离、受限、可熔断的 JavaScript 执行环境，允许开发者用一段代码完全接管「匹配 + 选型 + 重写 + 回退」的决策过程。二者共同构成了网关路由从「静态配置编译」到「动态决策执行」的闭环。

## 策略引擎：有序策略链的「首个命中」模型

策略引擎的核心是一个极简的泛型类 `RoutePolicyEngine<TContext, TDecision>`，它接收一组有序的 `RoutePolicy`，顺序调用每个策略的 `evaluate` 方法，返回**第一个返回非空值**的策略决策。`RoutePolicy` 的契约仅包含一个 `id` 标识和一个 `evaluate` 函数——后者既可以是同步返回，也可以是异步 `Promise`，这使内置的静态判断（如同步返回 subagent 环境决策）与脚本规则（需要跨线程异步执行）能在同一套抽象下共存。引擎本身不包含任何路由语义，它只负责「顺序求值 + 短路返回」，真正决定优先级的是策略数组的**构造顺序**。

```mermaid
graph TD
    REQ[路由请求 RouteRequest] --> PE[RoutePolicyEngine.evaluate]
    PE --> P1["policy: custom<br/>(customModel 决策)"]
    P1 -->|返回决策| OUT[RoutePolicyMatch]
    P1 -->|undefined| P2["policy: builtin-agent-claude-code-subagent"]
    P2 -->|返回决策| OUT
    P2 -->|undefined| P3["policy: profile:<id>:rule:<id>..."]
    P3 -->|undefined| P4["policy: rule:<id>..."]
    P4 -->|undefined| P5["policy: client-model"]
    P5 -->|undefined| P6["policy: builtin-agent"]
    P6 -->|undefined| P7["policy: default（兜底）"]
    P7 --> OUT
    OUT --> D[ConfiguredRouteDecision]
```

Sources: [policy-engine.ts](packages/core/src/routing/policy-engine.ts#L1-L24)

策略链在网关插件中被显式装配成一个固定优先级序列：`custom`（自定义路由）→ `builtin-agent-claude-code-subagent`（子代理）→ 若干 `profile:<id>:rule:<id>`（Profile 规则）→ 若干 `rule:<id>`（自定义规则）→ `client-model`（客户端显式模型）→ `builtin-agent`（内置智能体）→ `default`（兜底）。每个策略的 `evaluate` 内部都调用 `resolveRouterRule`，将单个编译后的规则转换成一个「命中即返回决策、未命中返回 `undefined`」的函数。这种设计使得「规则类型」的差异（条件匹配、前缀匹配、脚本）被完全封装在策略内部，策略引擎只看到统一的 `evaluate` 接口。

Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L340-L429)

策略命中后，引擎返回 `{ decision, policyId }`，其中 `policyId` 由构造策略时生成的 `rule:<id>` 或 `profile:<id>:rule:<id>` 字符串决定。插件随后通过 `findMatchedCompiledRule` 依据 `policyId` 反查出命中的编译规则，将 `ruleId` 与 `ruleName` 附加到决策上用于诊断与追踪。这种「策略 ID 即规则定位键」的模式，将执行期的策略命中与编译期的规则元数据解耦，避免了在策略闭包中冗余传递完整规则对象。

Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L429-L468)

## 三类路由规则的统一决策入口

策略链中每个 `rule:<id>` 策略最终都汇聚到 `resolveRouterRule` 函数，它根据规则的 `type` 字段分发到三种处理路径。`condition` 类型调用 `routerRuleConditionMatches`，用配置的比较运算符（`==`、`!=`、`>`、`contains`、`starts-with` 等）对请求体进行值比较；`model-prefix` 类型检查请求体中的 `model` 字段是否以指定前缀开头；`script` 类型则走完整脚本执行流程。三种类型共享一个决策产出函数 `routerRuleRewriteDecision`，将预编译的重写（rewrites）、回退配置（fallback）与目标模型组装为统一的 `ConfiguredRouteDecision`。

Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L1246-L1289)

规则类型与匹配机制的关系如下表所示：

| 规则类型 | 匹配机制 | 模型来源 | 是否支持脚本 API |
| --- | --- | --- | --- |
| `condition` | 比较运算符作用于请求体字段 | 预编译重写中的模型或规则模型 | 否 |
| `model-prefix` | `body.model` 前缀匹配 | 预编译重写中的模型或规则模型 | 否 |
| `script` | 脚本返回 `true` 或结果对象 | 脚本返回的 `model` 字段动态决定 | 是 |

Sources: [app.ts](packages/core/src/contracts/app.ts#L623-L688)

值得注意的是，Profile 规则与顶层规则在脚本支持上存在**能力边界差异**：`compileProfileRoutings` 在编译 Profile 规则时显式传入 `allowScript: false`，因此任何 `type: "script"` 的 Profile 规则都会被标记为 `script-api-unsupported` 诊断，无法在 Profile 上下文中使用脚本。脚本规则仅允许存在于顶层的 `Router.rules` 中，这一约束在编译阶段即被强制执行，而非执行期才暴露。

Sources: [config-compiler.ts](packages/core/src/routing/config-compiler.ts#L83-L114)

## 脚本运行时：跨线程隔离执行与熔断保护

`RouteScriptRuntime` 是脚本规则的执行宿主，其设计核心是「**Worker 线程隔离 + 资源限制 + 熔断器**」。运行时启动时创建 `workerCount`（默认 2，上限 4）个 `RouteScriptWorkerSlot`，每个槽位封装一个独立的 `node:worker_threads` Worker，并通过 `resourceLimits` 将每个 Worker 的老生代内存限制为 64MB、新生代限制为 16MB、栈大小限制为 4MB。这从内存层面为不受信任的脚本设置了硬边界，防止脚本内存泄漏拖垮主进程。

Sources: [route-script-runtime.ts](packages/core/src/routing/route-script-runtime.ts#L19-L57)

每个 `RouteScriptWorkerSlot` 维护一个「串行队列 + 请求关联」的调度模型。`rpc` 方法通过 `turn` Promise 实现同一槽位内请求的**串行化**（每个请求等待前一个完成），同时用 `pending` Map 将 `requestId` 与待决 Promise、超时定时器关联。主进程向 Worker `postMessage` 后，Worker 返回的消息通过 `requestId` 匹配回对应的待决请求。超时采用「双保险」：`rpc` 在调用方设置硬超时（`timeoutMs + 250ms`），超时后不仅 reject 请求，还会主动 `failWorker` 终止整个 Worker 并重建，因为一个超时的脚本可能使 Worker 陷入不可恢复状态。

Sources: [route-script-runtime.ts](packages/core/src/routing/route-script-runtime.ts#L215-L269)

运行时内建了一个**按规则 + 脚本哈希为键的熔断器**。每个键维护一个滑动窗口（60 秒）内的失败时间戳列表，当失败次数在窗口内达到阈值（3 次）时，熔断器进入「打开」状态 30 秒，期间该脚本的所有执行请求直接被拒绝并返回 `circuit-open` 状态，不再派发到 Worker。成功执行会立即清除该键的熔断状态（`recordSuccess` 删除整个键）。此外还有一个全局队列上限 `maxPendingRequests = 64`，超过时返回 `queue-full` 并计入失败——这一层防止脚本执行请求在主进程侧无限堆积。

Sources: [route-script-runtime.ts](packages/core/src/routing/route-script-runtime.ts#L143-L169)

执行结果的状态机可归纳为五种互斥状态：

| 状态 | 触发条件 | 是否计入熔断失败 |
| --- | --- | --- |
| `ok` | Worker 正常返回且序列化成功 | 否（清除熔断） |
| `error` | 脚本抛异常或返回非法结果 | 是 |
| `timeout` | 执行超过脚本配置的 `timeoutMs` | 是 |
| `circuit-open` | 熔断器处于打开状态 | 不派发，直接返回 |
| `queue-full` | 全局待决请求超过 64 | 是 |

Sources: [route-script-runtime.ts](packages/core/src/routing/route-script-runtime.ts#L31-L37)

## 脚本输入契约：从请求提取结构化上下文

脚本不能直接访问原始 HTTP 请求，而是通过 `buildRouteScriptInput` 函数将 `RouteRequest` 转换为一个**受限、深度克隆、预摘要**的 `RouteScriptInput` 对象。这个输入对象包含完整的请求体（`body`）、标准化后的请求头（`headers`）、方法、URL、token 计数，以及一个关键的 `summary` 摘要对象。摘要对象是性能优化的核心：它只保留「最后一条用户消息」的前 16KB 文本、系统提示的前 8KB、消息总数、是否包含图片的布尔标记、以及最多 128 个工具名称，避免脚本因解析完整的多轮对话而耗费大量时间。

Sources: [route-script-context.ts](packages/core/src/routing/route-script-context.ts#L31-L76)

输入构造包含多个安全与性能细节。`body` 通过 `cloneJson`（`JSON.parse(JSON.stringify(...))`）做深度克隆，切断脚本与主进程请求对象的引用共享；`hasImage` 通过递归检查 `type` 包含 `image` 或 `media_type` 以 `image/` 开头来判定，递归深度上限 8 层防止恶意深层嵌套导致栈溢出；`lastUserText` 从消息数组**反向遍历**取最后一个 `role === "user"` 的内容，避免遍历整个历史。`apiKeyId` 从 `x-auth-api-key-id` 头读取、`profileId` 从认证上下文注入，为脚本提供了「谁在调用、哪个 Profile」的身份维度。

Sources: [route-script-context.ts](packages/core/src/routing/route-script-context.ts#L78-L123)

## 脚本执行沙箱：受限 API 与序列化边界

脚本本身在 Worker 内部通过 Node.js 的 `vm` 模块执行。`compileScript` 用 `vm.compileFunction` 将脚本源码包裹为 `(async () => { ... })()` 形式，并注入 `input` 和 `api` 两个参数；`vm.createContext` 时设置了 `codeGeneration: { strings: false, wasm: false }`，禁止动态代码生成（如 `eval`、`Function` 构造器）和 WebAssembly 编译，这是防逃逸的关键防线。脚本函数签名固定为 `(input, api) => Promise<结果>`，结果必须可 JSON 序列化。

Sources: [route-script-worker.ts](packages/core/src/routing/route-script-worker.ts#L45-L95)

脚本可用的 `api` 对象提供了四类受限能力，全部通过 `__routeBridge` 桥接回 Worker 主线程执行，而非在 `vm` 沙箱内直接暴露 Node API：

| API | 方法 | 限制 |
| --- | --- | --- |
| `api.env(name)` | 读取环境变量 | 仅返回字符串类型的环境变量 |
| `api.fetch(url, options)` | HTTP 请求 | 仅 HTTP(S)、无内嵌凭据、响应体 ≤1MB、随 deadline 中止 |
| `api.fs.*` | 文件系统读写 | 单文件 ≤1MB、目录列表 ≤256 项、`~` 路径展开 |
| `api.hash(value)` | FNV-1a 哈希 | 纯函数，无副作用 |

Sources: [route-script-worker.ts](packages/core/src/routing/route-script-worker.ts#L97-L175)

`api.fetch` 的 `controlledFetch` 实现体现了「纵深防御」思想：`assertHttpUrl` 拒绝非 HTTP(S) 协议、带用户名密码的 URL、无 hostname 的 URL；请求体限制 256KB；响应通过流式读取并实时校验 `content-length` 与累计字节数，超过 1MB 立即 `cancel` 读取流。`api.fs` 的所有路径都经过 `resolveScriptPath` 规范化（展开 `~`、拒绝空字节注入），且读写均有 1MB 大小上限。这些限制确保脚本即使被恶意利用，其能造成的影响也被严格限定在文件与网络的局部范围内。

Sources: [route-script-worker.ts](packages/core/src/routing/route-script-worker.ts#L200-L263)

## 结果规范化：脚本返回值到路由决策的映射

脚本的返回值并非直接成为路由决策，而是经过 `normalizeRouteScriptResult` 的严格规范化。返回值契约允许四种形态：`null`/`undefined`/`false` 表示「不匹配」（返回 `matched: false`）；`true` 表示「匹配但不指定模型」；对象则是一个可选包含 `model`、`rewrites`、`fallback`、`match` 字段的决策描述。规范化函数执行一系列校验：结果 JSON 序列化后不得超过 64KB，`rewrites` 数组最多 32 项，`model` 必须是非空字符串且能被 `ModelRegistry` 解析，`fallback` 引用的所有模型必须已配置。

Sources: [route-script-result.ts](packages/core/src/routing/route-script-result.ts#L29-L80)

规范化过程中有一个关键的**冲突检测**逻辑：脚本返回的 `model` 若解析为 `provider` 类型，而其所属供应商与重写目标指定的 `providerName` 不一致，则判定为 `script-model-not-configured` 或直接 `invalid` 错误。这防止脚本同时指定「目标供应商 A」和「属于供应商 B 的模型」这类自相矛盾的决策。脚本返回的动态 `rewrites` 通过 `compileScriptRouteRewrite` 与规则预编译的静态 `rewrites` **合并**（静态在前、动态在后），形成最终的模型重写序列。

Sources: [route-script-result.ts](packages/core/src/routing/route-script-result.ts#L60-L110)

脚本返回的 `fallback` 也经过 `normalizeScriptFallback` 的独立校验：`mode` 必须是 `off`/`retry`/`model-chain` 之一，`retryCount` 必须是 0 到 `ROUTER_FALLBACK_MAX_RETRY_COUNT`（9999）之间的整数，`models` 数组中的每个模型必须通过 `modelRegistry.isConfigured` 验证。未通过校验的回退配置会触发 `script-invalid-result` 诊断，使整条脚本规则失效。这种「脚本可动态覆盖回退策略，但覆盖内容仍受配置真实性约束」的设计，保证了脚本的灵活性不会破坏全局的模型可用性保证。

Sources: [route-script-result.ts](packages/core/src/routing/route-script-result.ts#L117-L151)

## 编译期预检与运行期诊断的协同

脚本规则经过「编译期静态校验 → 启动时 Worker 验证 → 执行期动态诊断」三层防线。编译期由 `config-compiler.ts` 的 `scriptRuleDiagnostics` 执行纯静态检查：`apiVersion` 必须等于 1、`language` 必须是 `javascript`、必须提供本地 `.js`/`.mjs`/`.cjs` 文件（旧版内联 `source` 已弃用）、源码不超过 5MB、`timeoutMs` 在 10 到 30000ms 之间。任何静态错误都会使规则 `active` 置为 `false`，从策略链中彻底移除。

Sources: [config-compiler.ts](packages/core/src/routing/config-compiler.ts#L177-L243)

启动时，`gateway-service` 调用 `routeScriptRuntime.prepare(config.Router.rules)`，对每条启用的脚本规则执行 `validate`——这会在 Worker 中**实际编译并执行一次**脚本（`type: "validate"` 请求），以捕获语法错误等静态检查无法发现的问题。验证结果以 `Map<ruleId, errorMessage>` 的形式传入插件，再回传给 `compileRouterConfig`，使 Worker 层的编译错误也能反映到规则的 `active` 状态。验证结果按「脚本源码 + 超时」的 SHA-256 哈希缓存，同一脚本重复验证不产生额外 Worker 开销。

Sources: [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L140-L146)

执行期，当脚本返回 `error`/`timeout`/`circuit-open`/`queue-full` 时，插件会生成对应的 `script-runtime-error` 或 `script-timeout` 诊断，并通过 `runtime.trace.capture` 记录一条 `customer.script:<ruleId>` 的追踪观测，包含决策结果、耗时、目标模型与错误信息。这条观测进入 `RequestRouteTraceRecorder`，后者对敏感字段（`authorization`、`api-key` 等）自动脱敏，并受 256KB 总追踪字节上限约束，确保脚本决策的可观测性不会泄漏敏感数据或产生无限体积的追踪。

Sources: [claude-code-router-plugin.ts](packages/core/src/gateway/claude-code-router-plugin.ts#L1209-L1265)

## 架构关系总览

策略引擎、脚本运行时与编译配置三者之间的协作关系如下：

```mermaid
graph TD
    CFG[AppConfig Router.rules] --> CC[compileRouterConfig<br/>静态校验 + ModelRegistry]
    CC --> COMPILED[CompiledRouterConfig<br/>active rules]
    GST[gateway-service.start] --> PREP[routeScriptRuntime.prepare<br/>Worker 预验证]
    PREP --> COMPILED
    COMPILED --> PLUGIN[ClaudeCodeRouterPlugin<br/>构造策略链]
    PLUGIN --> PE[RoutePolicyEngine<br/>顺序求值]
    PE --> RESOLVE[resolveRouterRule]
    RESOLVE -->|type=script| RT[RouteScriptRuntime.execute]
    RT --> WORKER[RouteScriptWorker<br/>vm 沙箱 + 受限 api]
    WORKER --> NORM[normalizeRouteScriptResult]
    NORM --> DECISION[ConfiguredRouteDecision]
    DECISION --> EXEC[upstream/executor<br/>createRouteExecutionPlan]
```

Sources: [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L140-L146)

脚本规则产出的最终决策（模型 + 重写 + 回退）会流入 `upstream/executor.ts` 的 `createRouteExecutionPlan`，将回退配置展开为「尝试序列」（`retry` 模式展开为 `retryCount + 1` 次同模型尝试，`model-chain` 模式展开为主模型 + 回退模型链），再由执行器逐次尝试。这标志着脚本决策从「策略层」进入「执行层」的边界。关于执行计划的展开逻辑与重试策略，可参见 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 与 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)。

Sources: [execution-plan.ts](packages/core/src/routing/execution-plan.ts#L12-L51)

## 下一步阅读

策略引擎与脚本运行时解决了「如何动态决定路由目标」的问题，但决策落地的完整链路还涉及以下环节，建议按序阅读：

- [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) —— 理解 `ModelRegistry` 如何解析脚本返回的模型选择器，以及规则如何被编译为 `active` 状态
- [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian) —— 追踪路由决策如何流入请求处理与上游执行
- [协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie) —— 深入 `rewrite.ts` 中脚本动态重写与静态重写的合并与应用细节
- [请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong) —— 理解脚本决策的追踪观测如何被脱敏与持久化