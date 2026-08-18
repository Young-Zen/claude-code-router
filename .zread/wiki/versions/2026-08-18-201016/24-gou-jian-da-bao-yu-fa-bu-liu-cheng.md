本页系统梳理 claude-code-router 从源码到桌面安装包、Docker 镜像以及 npm 包的完整工程化流水线。该项目是一个 Monorepo，通过 `build/` 目录下的一批 Node 脚本编排 esbuild 多入口构建、electron-builder 桌面打包、多平台签名公证以及 GitHub Actions 发布。理解这条流水线，需要先把握三个相互独立的构建目标——桌面应用（Electron）、容器镜像（Docker）、CLI npm 包——它们共享同一套 `esbuild.config.mjs` 构建定义，但在入口点和产物组装上各有侧重。

Sources: [package.json](package.json#L36-L76)

## 构建编排总览

整个构建体系的"神经中枢"是 `build/esbuild.config.mjs`，它集中定义了所有路径常量、所有 esbuild 构建选项工厂函数以及复制/同步逻辑。顶层调度由 `build/build.mjs`（生产构建）和 `build/dev.mjs`（开发监视构建）完成，二者都导入 `esbuild.config.mjs` 导出的函数。生产构建流程遵循"清理 → 复制静态资源 → 并行打包 → 同步产物"四阶段模式：先 `cleanDist()` 清空全部 `dist` 目录，再复制应用资源、内置 Claude 运行时插件、模型目录和 HTML 模板，随后通过 `Promise.all` 并行执行主进程、浏览器渲染器、主渲染器、请求日志 Worker、托盘渲染器、Web 客户端桥接与样式构建，最后由 `syncUiRendererToRuntimeDists()` 将 UI 渲染器产物同步分发到 CLI、core、electron 三个包的运行时目录。

Sources: [build/build.mjs](build/build.mjs#L1-L26)

Monorepo 的产物目录布局是理解构建的关键。`esbuild.config.mjs` 为每个包分配独立的 `dist` 目录（`packages/cli/dist`、`packages/core/dist`、`packages/electron/dist`、`packages/ui/dist`），并声明 `distDir = electronDistDir` 作为桌面应用的默认产物根。模型目录 `packages/core/models.json` 是唯一的输入源，会被 `copyModelCatalog()` 复制到三个运行时包的 `dist/models.json`；UI 渲染器只构建一次到 `packages/ui/dist/renderer`，再由 `syncUiRendererToRuntimeDists()` 复制到其余三个包，避免重复打包同一套前端资源。

Sources: [build/esbuild.config.mjs](build/esbuild.config.mjs#L11-L66)

下面这张图展示了构建体系的核心角色与数据流关系：

```mermaid
graph TD
    subgraph 入口
        A[package.json scripts]
        B[build/build.mjs 生产]
        C[build/dev.mjs 开发监视]
        D[build/docker-build.mjs 容器]
    end

    subgraph 共享定义
        E[build/esbuild.config.mjs<br/>路径常量 + 构建选项工厂]
    end

    subgraph 构建产物
        F[packages/cli/dist]
        G[packages/core/dist]
        H[packages/electron/dist]
        I[packages/ui/dist/renderer]
    end

    subgraph 打包发布
        J[electron-builder]
        K[Dockerfile 多阶段构建]
        L[npm publish @musistudio/claude-code-router]
    end

    B --> E
    C --> E
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    E -->|syncUiRendererToRuntimeDists| F
    E -->|syncUiRendererToRuntimeDists| G
    E -->|syncUiRendererToRuntimeDists| H
    H --> J
    G --> K
    F --> L
```

Sources: [build/esbuild.config.mjs](build/esbuild.config.mjs#L246-L250)

## 多入口 esbuild 构建

`esbuild.config.mjs` 为不同运行时环境提供了六个构建选项工厂函数，每个都针对目标平台配置了不同的入口点、external 依赖和输出格式。桌面应用的主进程构建 `createMainBuildOptions` 以 `packages/electron/src/main/main.ts` 和 `browser-preload.ts` 为入口，同时打包网关运行时 `next-ai-gateway.js`、五个 MCP 子进程（浏览器网页搜索、Fusion 视觉、Fusion 工具回退、媒体工具、ToolHub）、请求日志 Worker、路由脚本 Worker 以及若干运行时钩子，输出为 `cjs` 格式并指定 `node22` 目标。

Sources: [build/esbuild.config.mjs](build/esbuild.config.mjs#L223-L261)

CLI 与 core 服务器的构建选项采用对称结构，二者都以 `core` 包的网关运行时、MCP 子进程和 Worker 为共同入口，区别在于 CLI 以 `packages/cli/src/cli.ts` 为入口，core 服务器以 `packages/core/src/entrypoints/server.ts` 为入口。关键差异在于 external 依赖处理：CLI 和 core 的构建通过 `nodeExternals.filter(m => m !== "electron")` 移除 `electron`，同时挂载 `forbidCliElectronPlugin()` 插件——该插件在构建解析阶段一旦发现 `import electron` 就抛出 "CLI bundle must not import electron" 错误，从构建层面强制实施桌面端与 CLI 的依赖边界。

Sources: [build/esbuild.config.mjs](build/esbuild.config.mjs#L263-L329)

渲染器侧的三个构建选项共享 `createRendererBuildOptions` 基础配置（`platform: "browser"`、`format: "esm"`、`target: "chrome120"`、`jsx: "automatic"`），分别针对 `pages/home`（主窗口）、`pages/tray`（托盘）和 `pages/browser`（浏览器）三个入口生成 `main.js`、`tray.js`、`browser.js`。此外还有两个独立的前端构建：`createWebClientBridgeBuildOptions` 以 `iife` 格式产出注入到 Web 管理界面的桥接脚本，`createRequestLogBodyWorkerBuildOptions` 产出在浏览器中解析日志体的 Web Worker。样式构建 `buildStyles` 通过调用 `tailwindcss` 二进制处理 `packages/ui/src/styles/globals.css`。

Sources: [build/esbuild.config.mjs](build/esbuild.config.mjs#L331-L402)

| 构建函数 | 入口点 | 平台/格式 | 产物位置 | 目标环境 |
|---|---|---|---|---|
| `createMainBuildOptions` | electron/main.ts、MCP 子进程、Worker | node/cjs | electron/dist/main | Electron 主进程 |
| `createCliBuildOptions` | cli/cli.ts、core 运行时 | node/cjs | cli/dist/main | Node CLI |
| `createCoreServerBuildOptions` | core/server.ts、core 运行时 | node/cjs | core/dist/main | Node 服务器 |
| `createRendererBuildOptions` | ui/pages/home/main.tsx | browser/esm | ui/dist/renderer/assets | Chrome 120 |
| `createWebClientBridgeBuildOptions` | ui/web-client-bridge.ts | browser/iife | renderer/assets | Web 页面 |
| `createRequestLogBodyWorkerBuildOptions` | ui/log-body.worker.ts | browser/esm | renderer/assets | Web Worker |

Sources: [build/esbuild.config.mjs](build/esbuild.config.mjs#L223-L402)

`buildMain` 函数揭示了桌面主进程构建的真实编排：它通过 `Promise.all` 并行触发主进程打包、Bot Gateway SDK 运行时构建、core 服务器构建和 CLI 构建，随后调用 `copyCliRuntimeToElectronDist()` 将 CLI 入口复制到 Electron 的 `dist/main/cli.js`，最后调用 `validateLightweightMcpBundles()` 用 metafile 校验轻量 MCP 子进程的依赖边界。这个校验机制是构建阶段的一道"架构护栏"：它检查 `browser-web-search-proxy-mcp.js`、`fusion-vision-mcp.js` 等轻量 MCP 包的体积是否超过 128KB，并拒绝它们引入 `packages/core/src/config/`、`packages/core/src/storage/`、`better-sqlite3`、`electron` 等会带入原生 SQLite 副作用或 Electron 运行时依赖的模块。

Sources: [build/esbuild.config.mjs](build/esbuild.config.mjs#L418-L454)

## 开发监视与热重启

`build/dev.mjs` 是面向开发者的监视构建脚本，接受 `ui`、`cli`、`electron` 三种目标参数（默认 `electron`）。它区别于生产构建的核心在于：使用 esbuild 的 `context.watch()` API 建立增量构建上下文，而不是一次性 `esbuild.build()`；并通过 `watchPlugin` 在每个构建完成且无错误时触发 `markReady()` 回调。当 Electron 目标启用且所有激活的构建目标都就绪后，`scheduleRestart()` 会以 160ms 的防抖延迟重启 Electron 进程。

Sources: [build/dev.mjs](build/dev.mjs#L301-L343)

dev 脚本实现了一套精巧的"内容签名"文件监视机制。对于静态资源（HTML 模板、应用资源、内置插件），它通过 `contentSignature()` 计算 SHA-1 摘要或目录聚合签名，并在一个 1 秒间隔的轮询定时器中调用 `pollSourceWatchTargets()` 检测变化；对于模型目录则用 `metadataSignature()` 只比较文件大小和 mtime/ctime。样式文件走独立的 `pollStyleWatchRoots()` 轮询，检测到变化后以 160ms 防抖触发 `rebuildStyles()`。这套基于签名轮询（而非原生文件系统事件）的设计跨平台更稳定，且能精确区分"内容未变"与"真的变了"。

Sources: [build/dev.mjs](build/dev.mjs#L88-L270)

Electron 进程的热重启是 dev 脚本最复杂的部分。`restartElectron()` 维护 `restartInFlight` 和 `restartQueued` 两个标志处理重启期间的并发变更：先通过 `stopElectron()` 优雅地 `kill()` 当前进程，若 2 秒未退出则强制 `SIGKILL`，最多等待 5 秒；随后以 `NODE_ENV=development` 环境重新 `spawn` Electron。整个 dev 脚本通过 `SIGINT`/`SIGTERM` 信号处理函数 `shutdown()` 清理定时器、停止子进程并 dispose 所有 esbuild context，确保干净退出。

Sources: [build/dev.mjs](build/dev.mjs#L345-L398)

## 模型目录生成

模型目录 `packages/core/models.json` 是整个发布流水线的"上游数据"，它在 `prepack`、`version` 生命周期钩子和发布工作流中都会被重新生成。`scripts/generate-models-json.mjs` 从三个外部数据源——models.dev API、LiteLLM 价格/上下文窗口表、OpenRouter 模型 API——抓取模型元数据，按 `models.dev → litellm → openrouter` 的优先级顺序合并，通过正则 `providerHints` 和 `firstPartyProviderAliases` 将模型 ID 归一到第一方供应商（如 `claude-` 前缀归入 `anthropic`，`gpt-` 归入 `openai`），最终去重后写入带 `schemaVersion: 2` 元数据的 JSON。

Sources: [scripts/generate-models-json.mjs](scripts/generate-models-json.mjs#L16-L98)

该脚本具有优雅的降级策略：如果所有远程数据源抓取都失败（每个源最多重试 3 次，超时 15 秒），它会尝试读取已检入的现有目录，若存在则保留旧数据并告警，而不是让构建失败；只有当既抓取失败又没有本地目录时才抛出错误。这保证了在无网络或上游服务异常的环境下，打包流程不会因为模型数据而中断。

Sources: [scripts/generate-models-json.mjs](scripts/generate-models-json.mjs#L98-L118)

## 桌面应用打包（electron-builder）

`electron-builder.json` 是桌面打包的根配置，`build/electron-builder.local.cjs` 是它的本地变体（用于未经签名的本地构建）。根配置声明了应用 ID `com.claudecoderouter.desktop`、启用 `asar` 打包（并将 `*.node` 原生模块和 `dist/bundled-plugins` 解包到 `app.asar.unpacked`）、`npmRebuild: true` 强制重建原生依赖，以及 GitHub 发布目标 `musistudio/claude-code-router`。`directories.app` 指向 `packages/electron`，产物输出到 `release/${version}`。

Sources: [electron-builder.json](electron-builder.json#L1-L32)

三个平台采用差异化的打包策略。macOS 配置了 `hardenedRuntime`、强制代码签名、公证（`notarize: true`）以及自定义 entitlements（`allow-jit` 和 `disable-library-validation`），目标产物为 `dmg` 和 `zip` 双格式；Windows 仅产出 x64 的 NSIS 安装器（`oneClick: false`，允许选择安装目录并创建桌面/开始菜单快捷方式）；Linux 产出 AppImage。`files` 字段显式排除了 `better-sqlite3` 的源码、文档、基准测试目录，只保留编译好的原生二进制，显著缩小安装包体积。

Sources: [electron-builder.json](electron-builder.json#L33-L81)

本地构建配置 `electron-builder.local.cjs` 通过浅合并覆写了几个关键项：输出目录改为 `release-local`，macOS 配置中 `identity: "-"`（临时签名）、`notarize: false`、`forceCodeSigning: false`，并删除 `afterSign` 钩子。这使开发者能在本地无证书的情况下构建可运行的 macOS 应用，而无需完整的 Apple 开发者凭据。对应的 npm 脚本中，`build:app:mac:local` 和 `build:app:win:local` 使用该本地配置，而 `build:app:mac:release`、`build:app:win:release` 使用根配置。

Sources: [build/electron-builder.local.cjs](build/electron-builder.local.cjs#L1-L20)

打包流程内置了三道"打包后校验"防线，通过 electron-builder 的 `afterPack`、`afterSign`、`afterAllArtifactBuild` 钩子挂载。`verify-packaged-app.cjs` 在 `afterPack` 阶段校验 `app.asar` 存在、清理 `better-sqlite3` 的冗余目录，并读取原生模块的二进制魔数（PE/ELF/Mach-O/Fat Mach-O）验证其平台和架构与打包目标一致，防止在错误平台上交叉打包出不匹配的原生模块；`verify-macos-notarization.cjs` 在 `afterSign` 阶段依次执行 `codesign --verify`、`stapler validate`、`spctl --assess` 三重公证校验；`verify-update-metadata.cjs` 在全部产物构建后解析 `latest-*.yml` 更新元数据，验证其中引用的每个本地产物文件确实存在。

Sources: [build/verify-packaged-app.cjs](build/verify-packaged-app.cjs#L1-L100)

## 平台发布前置检查

在正式发布构建前，两个前置检查脚本会验证构建环境是否满足平台要求。`macos-release-preflight.mjs` 只能在 macOS 上运行，它会检查 Xcode 是否为完整版本（而非仅 CommandLineTools，否则无法完成公证 stapling）、验证 `notarytool` 和 `stapler` 工具可用、在 keychain 中查找 `Developer ID Application` 签名身份，并确认存在至少一组完整的公证凭据（Apple API Key 三件套、或 Apple ID + 应用专用密码 + Team ID、或 keychain profile）。任一条件不满足都会收集错误并统一报告退出。

Sources: [build/macos-release-preflight.mjs](build/macos-release-preflight.mjs#L1-L73)

Windows 前置检查 `windows-package-preflight.mjs` 相对简单但原因明确：它强制要求在 Windows x64 环境构建，因为 `better-sqlite3` 的原生二进制无法通过 `node-gyp` 从 macOS 或 Linux 交叉编译到 Windows。错误信息直接指向使用 Windows 机器或 GitHub Actions 的 Windows 发布作业。这两个前置检查体现了"在错误环境构建会得到静默损坏的产物，因此必须提前失败"的工程原则。

Sources: [build/windows-package-preflight.mjs](build/windows-package-preflight.mjs#L1-L28)

## GitHub Actions 发布流水线

`.github/workflows/release.yml` 以 `v*` 标签推送为触发条件，编排了 `model-catalog → macos → publish-macos → windows/linux` 的依赖链。第一个 `model-catalog` 作业在 Ubuntu 上运行 `npm run models:update` 并将 `packages/core/models.json` 作为工件上传，后续各平台作业下载该工件替换本地目录，确保所有平台打包使用的是同一份最新模型目录，而非各自抓取可能产生不一致的数据。

Sources: [.github/workflows/release.yml](release.yml#L1-L44)

macOS 作业采用矩阵策略并行构建 Apple Silicon（`arm64`，runner `macos-14`）和 Intel（`x64`，runner `macos-15-intel`）两个架构。每个作业都会校验 tag 版本与 `package.json` 版本一致（剥离 `v` 前缀后比较），使用 `electron-builder.local.cjs` 构建临时的 ad-hoc 产物，并将 `release-local/` 下的 DMG、ZIP 及 `latest-mac.yml` 作为工件上传。`publish-macos` 作业下载两个架构的工件，运行 `merge-macos-update-metadata.mjs` 将两份 `latest-mac.yml` 合并为一份同时含 arm64 和 x64 产物的统一更新元数据，然后创建 GitHub Release 并上传全部产物。

Sources: [.github/workflows/release.yml](release.yml#L45-L138)

`merge-macos-update-metadata.mjs` 的合并逻辑值得关注：它从多个 `latest-mac.yml` 中聚合 `files` 数组并按 URL 去重，优先选择 arm64 的 ZIP 作为默认下载产物（`fileRank` 中 ZIP 和 Apple Silicon 权重最低），校验所有输入版本一致且至少存在一个带 `sha512` 的 ZIP，最后写出合并后的 YAML。这解决了 electron-builder 原生为单架构生成更新元数据的局限，使 `electron-updater` 能够基于一份元数据同时服务 Apple Silicon 和 Intel 用户。

Sources: [build/merge-macos-update-metadata.mjs](merge-macos-update-metadata.mjs#L1-L79)

Windows 和 Linux 作业都依赖 `publish-macos` 完成（因为它们复用同一个 GitHub Release），分别下载模型目录工件、校验版本后运行 `build:app:win:release -- --publish always` 和 `electron-builder --linux AppImage --publish always`，通过 electron-builder 的 GitHub provider 自动上传产物到 Release。整个流水线使用 `concurrency` 分组防止同一 tag 的重复发布，并通过 `permissions: contents: write` 授予创建 Release 的权限。

Sources: [.github/workflows/release.yml](release.yml#L139-L248)

## Docker 镜像构建与发布

Docker 镜像的构建走独立的 `build/docker-build.mjs`，它与桌面构建的关键差异在于入口点：不构建 Electron 主进程，而是构建 `core` 服务器的 `entrypoints/server.ts`（即 `buildCoreServer`），产出无头网关服务。其余渲染器、托盘、浏览器、Web 桥接和样式构建与桌面一致，最终 `syncUiRendererToRuntimeDists()` 将 UI 分发到 core 的 `dist`。

Sources: [build/docker-build.mjs](build/docker-build.mjs#L1-L36)

`Dockerfile` 采用三阶段构建。`build` 阶段基于 `node:22-bookworm` 安装全部依赖并执行 `npm run build:docker`；`production-deps` 阶段只安装 `@claude-code-router/core` 的生产依赖（`npm ci --omit=dev --workspace=@claude-code-router/core`）；`runtime` 阶段基于 `node:22-bookworm-slim`，安装 `ca-certificates`、`libstdc++6`、`nginx`，从 build 阶段复制 `packages/core/dist` 和 UI 渲染器到 `/usr/share/nginx/html`，复制入口脚本 `docker/entrypoint.sh` 和 `pm2.config.cjs`，并删除 npm/yarn/corepack 等不必要的运行时工具以减小镜像体积。镜像配置了 `/data` 卷、`8080` 端口健康检查和 pm2 进程管理入口。

Sources: [Dockerfile](Dockerfile#L1-L76)

Docker 镜像的发布由 `.github/workflows/docker-release.yml` 手动触发（`workflow_dispatch`），要求输入 `ref`（发布 tag）和 `version`（无 `v` 前缀的版本号）。作业先校验输入版本与 `package.json` 一致、`ref` 的 `v` 前缀与版本匹配，然后使用 QEMU + Buildx 以 `linux/amd64,linux/arm64` 双平台构建并推送到 Docker Hub 的 `musistudio/claude-code-router`，同时打上完整版本、`major.minor` 和 `latest` 三个标签，最后用 `buildx imagetools inspect` 验证推送结果。

Sources: [.github/workflows/docker-release.yml](docker-release.yml#L1-L85)

## CLI npm 包发布

CLI 包 `@musistudio/claude-code-router` 是唯一对外发布的 npm 包（`core` 包标记为 `private: true`）。其 `package.json` 声明了 `bin` 入口 `ccr → dist/main/cli.js`，并通过 `prepack` 钩子在打包前先更新模型目录并构建资源，`prepublishOnly` 钩子执行 `typecheck` 类型检查。`files` 字段限定只发布 `dist`、`LICENSE` 和 README，确保 `dist/main/cli.js` 是用户实际获得的可执行入口。

Sources: [packages/cli/package.json](packages/cli/package.json#L1-L51)

根 `package.json` 中的 `version` 脚本（`npm run models:update`）意味着执行 `npm version` 提版本号时会自动刷新模型目录，配合 CLI 包的 `prepack` 再次触发更新，形成"版本变更 → 模型刷新 → 资源构建 → 类型检查 → 发布"的完整链条。根包的 `prepack` 同样更新模型并构建资源，而 `publishConfig.access: public` 和 `.npmrc` 中的 `install-links=true` 表明 npm workspace 采用符号链接安装策略，使得跨包的本地开发引用直接指向源码。

Sources: [package.json](package.json#L38-L52)

## 流程关系与下一步

构建、打包与发布流程是三个目标环境的共同工程底座，它们共享 `esbuild.config.mjs` 的构建定义，但在打包层分道扬镳：Electron 走 electron-builder + 三平台签名公证，Docker 走多阶段镜像构建，CLI 走 npm 生命周期钩子。下表对比了三者的核心差异：

| 维度 | 桌面应用 | Docker 镜像 | CLI npm 包 |
|---|---|---|---|
| 构建入口 | electron/main.ts + MCP 子进程 | core/server.ts | cli/cli.ts |
| 构建脚本 | `build/build.mjs` | `build/docker-build.mjs` | `build/build.mjs`（via prepack） |
| 打包工具 | electron-builder | Dockerfile 三阶段 | npm publish |
| 发布触发 | `v*` tag 推送 | 手动 workflow_dispatch | npm publish 命令 |
| 平台覆盖 | macOS(x64/arm64)/Win/Linux | amd64/arm64 | 纯 Node（跨平台） |

Sources: [build/build.mjs](build/build.mjs#L1-L26) [Dockerfile](Dockerfile#L1-L76) [packages/cli/package.json](packages/cli/package.json#L1-L51)

若要进一步深入工程化体系，建议继续阅读 [Docker 与容器化部署](25-docker-yu-rong-qi-hua-bu-shu) 了解容器运行时与 pm2/nginx 的进程编排细节，[测试策略与架构约束](26-ce-shi-ce-lue-yu-jia-gou-yue-shu) 了解构建阶段之外的另一道架构护栏（如 `package-boundaries.test.mjs`），以及 [文档站点与国际化](27-wen-dang-zhan-dian-yu-guo-ji-hua) 了解 `docs.yml` 工作流如何用 Astro 构建并部署本套文档。