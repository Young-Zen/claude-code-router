本页系统梳理 claude-code-router 的测试基础设施与架构约束机制。不同于常见的 Jest/Vitest 单框架方案，本项目构建了一套**自研的测试编排器**（esbuild 编译 + 运行时分发），并在此基础上叠加 **node:test 原生断言**、**Playwright 端到端**、**Docker 冒烟测试**三层，同时通过一组**架构约束测试**将关键设计决策固化为可执行的断言。理解这套策略，需要先把握两个核心事实：一是测试本身也是被编译的产物，二是"架构约束"在本项目中不是文档规范，而是通过测试文件硬性执行的不变量。

## 测试金字塔与执行入口

本项目的测试按"隔离边界"而非纯粹的"代码单元"组织，形成了四层结构。最底层是各 workspace 包内的 **unit / integration / component 测试**（使用 Node 内置 `node:test`），中间层是 **架构约束测试**（`tests/architecture/`），再往上是 **Playwright 端到端测试**（`tests/e2e/`），最外层是 **Docker 系统冒烟测试**（`tests/system/`）。顶层入口在根 `package.json` 中串联：`npm test` 会先执行 `test:packages`（遍历所有 workspace 的 `test` 脚本），再执行 `test:architecture`（先 `build/test.mjs architecture` 编译、再 `build/run-tests.mjs architecture` 运行）。

Sources: [package.json](package.json#L64-L88)

这个编排方式的一个关键细节是：**测试编译与测试运行是两个独立脚本**。`build/test.mjs` 负责用 esbuild 将 TypeScript 测试源文件与运行时入口点打包为 CommonJS，输出到 `.test-dist/` 目录；`build/run-tests.mjs` 则负责为每个测试项目选择合适的 Node/Electron 运行时，并通过 `node --test` 启动编译产物。两者的分工使得"编译期"可以注入别名插件（如 `@ccr/core/*`、`@/*`），而"运行期"可以注入隔离环境变量。

Sources: [test.mjs](build/test.mjs#L1-L130) [run-tests.mjs](build/run-tests.mjs#L1-L99)

测试项目与运行时之间存在一个**运行时矩阵**，这是本项目测试策略最具特色的设计：

| 测试项目 | 运行时 | 说明 |
|---|---|---|
| `architecture` | `node` | 纯静态约束断言，无需 Electron |
| `cli` | `node` | 编译后的 CLI 可执行文件（`.test-dist/cli/runtime/cli.js`） |
| `core` | `node-with-electron-fallback` | 优先 Node，若 `better-sqlite3` 无法加载则回退到 Electron |
| `electron` | `electron` | 以 `ELECTRON_RUN_AS_NODE=1` 让 Electron 二进制充当 Node |
| `ui` | `node` | UI 组件与逻辑测试，不依赖 DOM 渲染 |

Sources: [run-tests.mjs](build/run-tests.mjs#L10-L16)

`core` 项目的 `node-with-electron-fallback` 运行时尤其值得注意：它通过 `spawnSync` 先探测 `better-sqlite3` 能否在当前 Node 版本下加载（执行 `new Database(':memory:')`），探测失败则改用 Electron 运行时。这是因为 `better-sqlite3` 是原生模块，其 ABI 与 Electron 而非系统 Node 绑定，这一设计解决了"测试代码引用 SQLite、但 CI/本地 Node 版本与 Electron ABI 不匹配"的经典难题。

Sources: [run-tests.mjs](build/run-tests.mjs#L78-L88)

## 编译期机制与运行时入口点

`build/test.mjs` 的核心职责不仅是打包测试文件，还包括打包**运行时入口点（runtime entry points）**。对于 `core` 项目，它额外编译了 8 个独立运行时模块——包括 `gateway-bootstrap`、`route-script-worker`、`request-log-worker`、`fusion-vision-mcp`、`toolhub-mcp` 等。这些模块并非测试文件，而是**被测系统的运行时组件**，测试需要在子进程或 Worker 中实际启动它们，因此必须在编译期与测试产物一同产出。

Sources: [test.mjs](build/test.mjs#L20-L46)

一个典型的例子是路由脚本运行时测试：`route-script-runtime.test.mjs` 通过 `path.resolve(__dirname, "../../runtime/route-script-worker.js")` 定位编译后的 Worker 文件，并以 `new RouteScriptRuntime({ workerFile })` 启动真实的 Worker 线程执行用户路由脚本。这解释了为何测试必须先经过 esbuild 编译——`__dirname` 指向的是 `.test-dist/core/test/...`，而 `runtime/` 是编译期才生成到 `.test-dist/core/runtime/` 的产物。

Sources: [route-script-runtime.test.mjs](packages/core/test/unit/routing/route-script-runtime.test.mjs#L10-L20)

编译期还注入了两个关键的 esbuild 插件：`rendererAliasPlugin` 将 `@/` 解析到 `packages/ui/src`，`packageAliasPlugin` 将 `@ccr/{cli,core,electron,ui}/*` 解析到对应包的 `src` 目录。这两个插件让测试代码可以用与源码完全一致的别名导入被测模块，避免了"测试用相对路径、源码用别名"导致的路径漂移。别名解析采用**多候选扩展名探测**（`.tsx`、`.ts`、`.jsx`、`.js`、`.json`、`index.*`），与 TypeScript 的模块解析语义保持一致。

Sources: [test.mjs](build/test.mjs#L148-L199)

`--scope` 参数提供了粒度控制：`node build/test.mjs core --scope unit` 只编译 `test/unit` 子树。这映射到各包的 `test:unit`、`test:integration`、`test:component` 脚本，例如 UI 包拥有 `test:component` 这一其他包没有的粒度，对应其 `test/component/` 目录下的 React 组件测试。

Sources: [core/package.json](packages/core/package.json#L15-L18) [ui/package.json](packages/ui/package.json#L6-L12)

## 测试隔离与状态管理

所有测试共享一套严格的**文件系统隔离约定**：通过 `CCR_INTERNAL_APP_DATA_DIR`、`CCR_INTERNAL_HOME_DIR`、`CCR_INTERNAL_USER_DATA_DIR`、`HOME` 四个环境变量，将测试进程的配置目录、应用数据目录、用户数据目录全部重定向到 `mkdtempSync` 创建的临时目录。`build/run-tests.mjs` 在每次运行前创建 `ccr-<project>-test-home-` 临时目录，运行结束后在 `finally` 块中强制清理。

Sources: [run-tests.mjs](build/run-tests.mjs#L46-L77)

这套隔离机制的意义远超"避免测试互相污染"——它实际上**验证了配置存储的迁移语义**。以 Electron CDP 端到端测试为例，测试显式断言：种子 `config.json`（legacy）在启动后被迁移为 `config.sqlite`，且 `config.json` 不再存在；同时断言 SQLite 数据库中存在 `api_keys`、`app_config`、`config_schema_migrations`、`legacy_storage_backups`、`runtime_state` 等表。换言之，隔离环境不仅是测试卫生手段，更是"legacy JSON → SQLite 迁移"这一关键架构演进的回归保障。

Sources: [electron-cdp.spec.ts](tests/e2e/electron-cdp.spec.ts#L85-L100)

Docker 冒烟测试则把隔离边界扩展到容器层级：每次运行生成随机 `containerName` 与 `volumeName`，在 `finally` 块中清理容器与卷。测试还刻意**播种 legacy 配置**（`seedLegacyDockerConfig` 写入 `config.json`），随后断言容器内最终只存在 `config.sqlite`，`config.json`、`gateway.config.json`、`gateway-runtime.json` 全部不存在——这验证了"网关运行时状态不再落盘为独立 JSON 文件，而是写入 SQLite"的架构约束。

Sources: [docker-smoke.mjs](tests/system/docker-smoke.mjs#L11-L30) [docker-smoke.mjs](tests/system/docker-smoke.mjs#L153-L160)

## 架构约束测试：以测试固化设计决策

`tests/architecture/` 目录下的测试是本项目测试策略的灵魂——它们不测试业务逻辑，而是**测试代码库本身是否遵守架构边界**。`package-boundaries.test.mjs` 定义了三条不可违反的约束：

- **包边界约束**：任何包的源码/测试文件不得通过 `packages/<name>/src/` 相对路径直接引用另一个包的源码（正则匹配 `from ... packages/(cli|core|electron|ui)/src/`），强制跨包引用只能走 `@ccr/*` 别名或已发布的接口。
- **测试结构约束**：每个 workspace 包必须暴露 `test` 脚本并拥有 `test` 目录。
- **legacy 清理约束**：根目录的 `tests/main`、`tests/renderer` 不得残留旧的测试源码（这些目录是早期 Electron 进程级测试的遗留位置）。

Sources: [package-boundaries.test.mjs](tests/architecture/package-boundaries.test.mjs#L8-L47)

`ui-build-contract.test.mjs` 验证的是**构建契约**而非源码契约：它断言 `build/esbuild.config.mjs` 中 `beforeModuleScriptTags` 必须在应用 bundle 之前注入 `web-client-bridge.js`，且该桥接脚本必须以 `if (!window.ccr)` 守卫避免重复注入。这个测试的存在理由是——Web 管理 UI 与 Electron 桌面端共享同一套渲染层，`window.ccr` 桥接对象的加载顺序决定了 IPC 契约是否在 React 应用挂载前就绪，一旦顺序被破坏会导致运行时白屏，属于"构建期不可见的隐性依赖"。

Sources: [ui-build-contract.test.mjs](tests/architecture/ui-build-contract.test.mjs#L1-L14)

更深入的是 `core` 包内的 `test/architecture/gateway-service-architecture.test.mjs`，它固化了网关重构的核心不变量：

- `gateway/service.ts` 必须保持为**兼容性门面（compatibility facade）**，实现行数 ≤ 20、不含 `class GatewayService`、不含 `node:http`，只做转发到 `gateway/application/gateway-service` 与 `routing/protocol-endpoints`。
- 网关实现模块**不得反向依赖**公共门面（遍历 `gateway/` 下所有 `.ts` 文件，断言没有文件引用 `gateway/service`）。
- 核心配置编译器**不得做文件系统持久化**（`config-compiler.ts` 不得含 `node:fs`、`writeFileSync`、`mkdirSync`，且 `config-writer.ts` 不得存在）。

Sources: [gateway-service-architecture.test.mjs](packages/core/test/architecture/gateway-service-architecture.test.mjs#L17-L51)

这三条断言共同防御的是**架构腐化**：门面与实现的反向依赖会重新引入循环引用，编译器混入持久化会破坏"编译是纯函数、写入是独立职责"的分层。这种"以测试约束架构"的思路，与 `@ccr/core/gateway/service.ts` 作为兼容层、`config-compiler.ts` 作为纯函数编译器的设计意图完全对应。

## 端到端测试的两条路径

Playwright 端到端测试覆盖两个截然不同的运行时入口，体现了"同一套 UI，两种宿主"的架构现实。

**CLI Web 路径**（`cli-web.spec.ts`）：直接 spawn 编译后的 CLI（`packages/cli/dist/main/cli.js serve --no-gateway`），通过 stdout 正则捕获 `CCR web management is running at http://...` 来确定服务就绪，再通过 `page.goto` 驱动浏览器验证 UI 渲染、静态资源加载、RPC 鉴权。它验证的关键点是**无 Electron 环境下的 Web 管理模式**，以及 `window.ccr` 桥接对象在纯浏览器上下文中同样可用（`getProviderPresets` 返回 `openai` 预设）。

Sources: [cli-web.spec.ts](tests/e2e/cli-web.spec.ts#L128-L180)

**Electron CDP 路径**（`electron-cdp.spec.ts`）：通过 `--remote-debugging-port` 启动真实 Electron 进程，用 `chromium.connectOverCDP` 连接并操作桌面渲染进程。这条路径能验证 CLI 路径无法覆盖的能力——IPC 通道、preload 桥接、以及**配置写入 SQLite 后网关的真实启动**。值得注意的是它在 Linux 上有一个显式的 `test.skip` 守卫：无 `DISPLAY` 或 `WAYLAND_DISPLAY` 的 CI 环境会跳过，因为 Electron 需要桌面会话。

Sources: [electron-cdp.spec.ts](tests/e2e/electron-cdp.spec.ts#L40-L56)

Playwright 配置本身也体现了明确的约束：`fullyParallel: false` 与 `workers: 1` 强制串行执行，因为两个 spec 都会占用端口、启动长驻进程；`forbidOnly: !!process.env.CI` 阻止 CI 中提交 `.only` 的测试；`trace: "retain-on-failure"` 仅在失败时保留追踪。这些配置反映了一个理念——端到端测试的**确定性优先于速度**。

Sources: [playwright.config.ts](playwright.config.ts#L1-L26)

## 架构约束的运行时体现

测试不仅验证源码结构，还验证**运行时的架构不变量**。`profile-model-allowlist-http.test.mjs` 是一个代表性案例：它构造真实的 `GatewayRequestPipeline` 与 `GatewayHttpRequestHandler`，启动本地 HTTP 服务器，然后断言 Profile API Key 的模型白名单在 `/v1/models`、`/v1/messages`、`count_tokens`、`/api/claude_cli/bootstrap` 等所有端点一致生效——越权模型返回 403 且错误码为 `profile_model_not_allowed`。

Sources: [profile-model-allowlist-http.test.mjs](packages/core/test/integration/gateway/profile-model-allowlist-http.test.mjs#L12-L98)

这揭示了架构约束测试的第二个维度：**安全边界必须通过集成测试验证，而非仅靠单元测试**。模型白名单是授权层的关键决策，单测可以验证 `resolve()` 的返回值，但只有启动真实 HTTP 服务器才能确认"403 发生在请求进入路由之前"。测试同时覆盖了 `claude-cli` User-Agent 的模型发现、`count_tokens` 端点的鉴权、以及 `/__ccr/runtime/config` 这一管理端点对普通 Profile Key 的 403 拒绝。

Sources: [profile-model-allowlist-http.test.mjs](packages/core/test/integration/gateway/profile-model-allowlist-http.test.mjs#L54-L145)

路由脚本运行时测试则验证了另一类运行时约束——**沙箱语义**。测试断言路由脚本收到的 `input` 是冻结的（修改 `input.body.model`、`input.headers`、`api.fs.readText` 都会抛异常）、`globalThis` 跨执行不泄漏（两次执行之间 `routeScriptLeak` 标记不残留）、`api.hash` 对同一 `sessionId` 返回稳定整数值。这些断言将"路由脚本是受限的、无副作用的、确定性的"这一安全设计转化为可回归的行为契约。

Sources: [route-script-runtime.test.mjs](packages/core/test/unit/routing/route-script-runtime.test.mjs#L131-L180)

## CI 与测试的边界现状

一个值得注意的架构事实是：**本项目的 GitHub Actions 工作流中不存在专门的测试 CI**。三个工作流分别是 `release.yml`（tag 触发，构建 macOS/Windows/Linux 产物）、`docker-release.yml`（手动触发，构建并推送多架构 Docker 镜像）、`docs.yml`（推送 `docs/**` 时构建文档站点）。release 工作流中仅有"版本号校验"（tag 版本必须匹配 `package.json` 版本）作为发布前置检查，但没有运行 `npm test`。

Sources: [release.yml](.github/workflows/release.yml#L1-L25) [docker-release.yml](.github/workflows/docker-release.yml#L1-L20) [docs.yml](.github/workflows/docs.yml#L1-L20)

这意味着测试的执行目前**依赖本地开发者的显式调用**（`npm test`、`npm run test:e2e`、`npm run test:system`）。这一现状可以从两个角度解读：一方面，架构约束测试、隔离环境设计、运行时矩阵已经为未来接入 CI 做好了充分准备（测试天然支持临时目录、端口自动分配、Electron 回退）；另一方面，"测试不随 CI 自动运行"本身也是一个应当被约束的事实——若团队希望将架构约束升级为持续保障，只需在 release 工作流中加入测试步骤即可，现有测试的确定性设计（串行 E2E、自动清理、无外部依赖）使其天然适合 CI 化。

## 测试策略的完整图景

```mermaid
graph TD
    subgraph "入口 npm test"
        A[npm test] --> B[test:packages]
        A --> C[test:architecture]
    end

    subgraph "编译期 build/test.mjs"
        B --> D[esbuild 打包]
        D --> D1[测试源文件]
        D --> D2[runtime 入口点]
        D --> D3[别名插件 @ccr/* @/*]
    end

    subgraph "运行期 build/run-tests.mjs"
        E[node:test 运行 .test-dist]
        E --> E1[architecture / cli / ui: node]
        E --> E2[core: node-with-electron-fallback]
        E --> E3[electron: ELECTRON_RUN_AS_NODE]
    end

    subgraph "外部测试层"
        F[Playwright e2e]
        F --> F1[cli-web.spec]
        F --> F2[electron-cdp.spec]
        G[Docker smoke]
        G --> G1[docker-smoke.mjs]
    end

    subgraph "架构约束"
        H[tests/architecture]
        H --> H1[package-boundaries]
        H --> H2[ui-build-contract]
        I[core/test/architecture]
        I --> I1[gateway facade]
        I --> I2[compiler no-fs]
    end

    D --> E
    H --> C
    I --> B

    style H fill:#f9f,stroke:#333
    style I fill:#f9f,stroke:#333
    style F fill:#bbf,stroke:#333
    style G fill:#bbf,stroke:#333
```

这张图的核心洞察是：**架构约束测试与功能测试共享同一套编译/运行编排器**。`tests/architecture/` 与 `core/test/architecture/` 不是"旁路"的 lint 工具，而是通过 `build/test.mjs` + `build/run-tests.mjs` 与所有其他测试一同编译、一同运行。这意味着架构约束的违反会以"测试失败"这一统一信号暴露，而非以独立的静态分析工具的告警形式存在——这与本项目的工程哲学一致：**约束必须是可执行、可回归、可并入主测试流的**。

Sources: [package.json](package.json#L74-L76) [test.mjs](build/test.mjs#L14-L19) [run-tests.mjs](build/run-tests.mjs#L7-L13)

## 阅读建议

理解测试策略的下一站，应回到其约束对象的实现细节：架构约束测试反复断言 `gateway/service.ts` 的门面性质与 `config-compiler.ts` 的纯函数性质，这些设计的完整图景在 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian) 与 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 中展开。而 `profile-model-allowlist` 测试所验证的授权边界，则与 [凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi) 中的安全模型直接相关。若关注测试所验证的"legacy JSON → SQLite"迁移，可回到 [配置模型与供应商](4-pei-zhi-mo-xing-yu-gong-ying-shang) 理解存储层的演进动因。