Claude Code Router（CCR）提供三种互斥的发行方式，覆盖从日常本机使用到容器化常驻部署的全部场景：**桌面应用**（Electron，含系统托盘与自动更新）、**npm CLI**（`ccr` 命令，无需 Electron）和 **Docker 镜像**（Nginx 单入口）。本页聚焦于如何选择、安装并启动这三种形态，以及它们各自的端口拓扑、进程生命周期和数据落盘位置。完成本页后，你将能够把 CCR 跑起来，并理解管理界面与模型网关这两个入口的关系——它们才是后续配置供应商与模型的载体，详见 [配置模型与供应商](4-pei-zhi-mo-xing-yu-gong-ying-shang)。

Sources: [package.json](package.json#L1-L30)

## 三种运行形态的对比

在动手安装前，先建立一个核心认知：CCR 在运行时同时暴露**两个逻辑入口**——面向浏览器的**管理界面**（Web/RPC 服务）和面向编程 Agent 的**模型网关**（转发到上游供应商）。桌面版与 CLI 版让这两个入口使用不同端口，而 Docker 通过 Nginx 把它们合并到同一个公开端口。下表总结了三种形态的关键差异：

| 维度 | 桌面应用 | npm CLI | Docker |
| --- | --- | --- | --- |
| 入口命令 | 应用界面、`ccr-app` | `ccr` | Nginx（无 `ccr` 命令） |
| 依赖 | 需安装应用、图形会话 | Node.js ≥ 22 | Docker / Docker Compose |
| 默认管理地址 | 应用内窗口 | `http://127.0.0.1:3458` | 与网关共用 `http://127.0.0.1:3458` |
| 默认网关地址 | `http://127.0.0.1:3456` | `http://127.0.0.1:3456` | 经 Nginx 转发至 `3456` |
| 适合场景 | 日常本机、托盘、多开 Agent App | 终端 / SSH、无桌面、进程管理器 | 常驻服务器、容器运维 |
| 特色能力 | 托盘、桌面通知、自动更新、桌面浏览器集成 | 按 Agent 配置启动本机 CLI | 单端口、PM2 托管、健康检查 |

这一区分来自各发行版的入口定义：CLI 的 `bin` 字段指向 `dist/main/cli.js`，管理端口默认值硬编码为 `3458`，而网关端口默认 `3456`。桌面版复用同一套 `@claude-code-router/core`，只是外层壳不同。

Sources: [packages/cli/package.json](packages/cli/package.json#L1-L25), [packages/core/src/web/management-server.ts](packages/core/src/web/management-server.ts#L122-L123), [packages/core/src/config/default-config.ts](packages/core/src/config/default-config.ts#L32-L33)

## 安装桌面应用

桌面应用是面向大多数个人开发者的推荐路径，因为它把网关、托盘、桌面集成和自动更新打包成一次安装。安装过程完全脱离命令行：

1. 打开 [GitHub Releases](https://github.com/musistudio/claude-code-router/releases) 页面。
2. 按操作系统下载对应产物——macOS 使用 `.dmg`（Apple Silicon 与 Intel 各一份），Windows 使用 `.exe`，Linux 使用 `.AppImage`。
3. 安装并启动 **Claude Code Router**。
4. 在 **供应商** 页添加供应商和模型，在 **API 密钥** 页创建 CCR 客户端 Key，最后在 **服务** 页点击 **启动**。

桌面版打包目标由 `electron-builder.json` 定义：macOS 产物为 `dmg` 与 `zip`（强制签名与公证），Windows 为 `nsis` 安装包（仅 x64），Linux 为 `AppImage`。产物目录统一输出到 `release/${version}`。桌面版启动后，模型网关同样默认监听 `http://127.0.0.1:3456`；如需应用打开时自动拉起网关，可在 **服务** 页开启自动启动。

Sources: [electron-builder.json](electron-builder.json#L42-L67), [packages/electron/package.json](packages/electron/package.json#L1-L19)

## 安装并运行 npm CLI

npm CLI 是桌面版的轻量替代，适合无图形会话的服务器或偏好终端的用户。它安装的是 `ccr` 命令，与桌面版安装的 `ccr-app` 命令是两个不同入口，但二者读取**同一套本机配置目录**，因此不可混用命令名。安装与首次启动如下：

```sh
node --version                          # 确认 >= 22
npm install -g @musistudio/claude-code-router
ccr --help
ccr ui                                  # 后台启动并打开浏览器
```

`ccr ui` 会启动后台服务并打开 `http://127.0.0.1:3458` 管理界面；在 SSH 或无桌面环境改用 `ccr ui --no-open`。随后仍需按「供应商 → API 密钥 → 服务」的顺序完成配置，模型网关默认位于 `http://127.0.0.1:3456`。升级与卸载命令为 `npm install -g @musistudio/claude-code-router@latest` 与 `npm uninstall -g @musistudio/claude-code-router`，卸载 npm 包**不会**删除本地配置和数据库。

Sources: [packages/cli/README_zh.md](packages/cli/README_zh.md#L15-L40), [docs/src/content/docs/zh/guides/cli.md](docs/src/content/docs/zh/guides/cli.md#L1-L40)

### 服务命令与进程生命周期

CLI 的核心是围绕「后台服务」的状态管理。它维护一个 `service.json` 文件记录进程 ID、URL 与私有 Token，并通过 RPC 验证进程身份。命令总览如下：

| 命令 | 运行方式 | 行为 |
| --- | --- | --- |
| `ccr start` | 后台 | 启动管理服务 + 网关，打印带认证信息的管理 URL |
| `ccr ui` | 后台 | 复用或启动后台服务，并打开浏览器 |
| `ccr stop` | 一次性 | 停止由 `start` / `ui` 启动的后台服务 |
| `ccr serve` | 前台 | 留在当前终端运行，`ccr web` 为别名 |
| `ccr <配置>` | 前台 | 按名称或 ID 启动一个已启用的 Agent 配置 |

关键差异在于前台与后台：`ccr serve` 会留在终端并处理 `SIGINT` / `SIGTERM`，适合交给进程管理器托管；而 `ccr stop` 只能停止后台服务，前台服务需在终端或外部管理器中停止。当首选管理端口被占用时，CCR 会继续尝试后续端口并打印实际 URL。

Sources: [packages/cli/README_zh.md](packages/cli/README_zh.md#L42-L75), [packages/cli/src/cli.ts](packages/cli/src/cli.ts#L73-L106)

命令分发逻辑清晰反映在 CLI 源码中：`main()` 先解析参数，按 `start` / `ui` / `stop` / `web` 分别调用对应处理函数，否则进入按 Agent 配置启动的分支。`start` 与 `ui` 共享同一个后台服务，通过 `service.json` 记录状态（`ServiceState` 类型包含 `pid`、`url`、`serviceToken` 等字段），再次执行时会先验证进程与 RPC 身份，有效则直接复用而不再启动第二个进程。

Sources: [packages/cli/src/cli.ts](packages/cli/src/cli.ts#L49-L71), [packages/cli/src/cli.ts](packages/cli/src/cli.ts#L376-L432)

### 服务命令参数

`ccr start`、`ccr ui` 和 `ccr serve` 共享同一组参数，语义一致：

```text
ccr <start|ui|serve> [--host <host>] [--port <port>] [--open|--no-open] [--gateway|--no-gateway]
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--host <host>` | `127.0.0.1` | 管理服务监听地址，接受 `--host=value` 形式 |
| `--port <port>` | `3458` | 管理服务首选端口，接受 `--port=value`，须为 1–65535 整数 |
| `--open` / `--no-open` | `ui` 默认 open | 是否启动后打开浏览器 |
| `--gateway` | 默认开启 | 明确要求启动模型网关 |
| `--no-gateway` | — | 只启动管理服务，不在启动阶段拉起网关 |

参数解析在源码 `parseWebArgs` 中实现，`--gateway` 与 `--no-gateway` 分别设置 `startGateway` 布尔值，`--host` 与 `--port` 走 `requiredArg` 与 `parsePort` 校验。管理服务与网关的「解耦」是理解 `--no-gateway` 的关键：管理服务可以在没有可用网关时独立运行，这对排查启动问题尤其有用。

Sources: [packages/cli/src/cli.ts](packages/cli/src/cli.ts#L313-L375), [docs/src/content/docs/zh/guides/cli.md](docs/src/content/docs/zh/guides/cli.md#L60-L100)

### 后台服务的复用与端口偏移

「复用规则」是 CLI 最易产生困惑的行为，值得单独说明。当 `start` 或 `ui` 发现一个有效后台服务时：

- 直接复用，不会再启动第二个后台进程。
- 新传入的 `--host`、`--port` 和 `--no-gateway` **不会**重配已运行的进程。
- 若新命令要求网关运行，CCR 会尝试在现有管理进程中启动网关。
- 状态文件失效或进程已退出时，清理旧状态并启动新服务。

因此要修改监听参数，必须先 `ccr stop` 再以新参数 `ccr start`。端口偏移（打印的实际端口与预期不符）几乎总是因为首选端口被占用。

Sources: [docs/src/content/docs/zh/guides/cli.md](docs/src/content/docs/zh/guides/cli.md#L101-L140)

### 按 Agent 配置启动本机 CLI

CLI 的独特能力是直接启动本机已安装的编程 Agent。先在 **Agent 配置** 页创建并启用配置，然后：

```sh
ccr "Codex - Work"
ccr "Codex - Work" app
ccr "Claude - Review" cli -- --model sonnet
ccr profile-id -- --help
```

完整语法为 `ccr <配置名称或 ID> [cli|app] [-- <Agent 参数>]`。`--cli` / `--app` 可替代位置形式；Agent 自身参数应统一放在 `--` 之后以避免被误判为 CCR 参数。省略入口类型时，Claude Code、Codex、Grok CLI、Kimi CLI、Pi 默认 CLI，ZCode 默认 App。启动桌面 App 需要本机已安装对应应用且存在图形会话。大多数配置要求 CCR 网关已运行，但 Grok CLI、Kimi CLI 和 Pi 是例外——它们可在服务不存在时自动启动一个受管的临时共享服务，并在最后一个会话退出后关闭。

Sources: [packages/cli/README_zh.md](packages/cli/README_zh.md#L77-L100), [packages/cli/src/cli.ts](packages/cli/src/cli.ts#L108-L120)

### CLI 配置与运行文件

CLI 与桌面版共享同一套本地数据目录，落盘位置取决于平台：

| 平台 | 配置目录 |
| --- | --- |
| macOS / Linux | `~/.claude-code-router` |
| Windows | `%APPDATA%\claude-code-router` |

其中关键文件如下，理解它们能帮助排查状态问题：

| 文件 / 目录 | 用途 |
| --- | --- |
| `config.sqlite` | 当前应用配置（权威来源） |
| `app-data/` | API Key、用量、请求日志、证书等运行数据库 |
| `service.json` | 后台 CLI 服务状态与私有 Token |
| `gateway.config.json` | 生成的网关运行配置 |
| `profiles/` | 按 Agent 配置隔离的文件 |
| `bin/` | CCR 生成的 Agent 启动包装器 |

不要在 CCR 运行时直接编辑或复制活跃的 SQLite 文件，优先使用 **Settings → Export data**；文件级备份前先停止 CLI 与桌面应用。

Sources: [docs/src/content/docs/zh/guides/cli.md](docs/src/content/docs/zh/guides/cli.md#L141-L165)

## 使用 Docker 运行

Docker 镜像面向常驻网关与浏览器管理，将管理 UI、管理 RPC、模型网关与健康检查合并到 Nginx 单一入口。它**不包含** Electron、`ccr` 命令、系统托盘、桌面 Agent/App 启动与自动更新。理解其端口拓扑是正确部署的前提：

```mermaid
flowchart LR
    H["宿主机 :3458"] -->|"发布唯一端口"| N["容器内 Nginx :8080"]
    N -->|"静态管理 UI"| UI["/ 与 /pages/home/index.html"]
    N -->|"管理 RPC"| RPC["127.0.0.1:3459"]
    N -->|"模型网关"| GW["127.0.0.1:3456"]
    N -->|"网关核心"| GC["127.0.0.1:3457"]
```

只有 Nginx 的 `8080` 端口应对外发布；`3459`、`3456`、`3457` 都是容器内部实现端口，不应单独暴露。Nginx 将不同路径路由到不同后端：`/api/ccr/rpc` 转管理 RPC，`/health` 转网关健康检查，`/v1/*`、`/messages`、`/chat/completions`、`/responses`、`/interactions`、`/mcp/*` 等转模型网关请求（且关闭缓冲以支持 SSE 流式响应）。

Sources: [docker/README.md](docker/README.md#L1-L30), [docker/entrypoint.sh](docker/entrypoint.sh#L160-L220)

### 快速启动与端口绑定

在源码仓库根目录执行：

```sh
docker compose up -d --build
docker compose logs -f ccr
```

打开 <http://127.0.0.1:3458>。仓库默认 Compose 文件将 `3458:8080` 发布为「所有网卡」，数据存储在命名卷 `ccr-data` 中，并设置 `restart: unless-stopped`。若只允许本机访问，应将映射改为 `127.0.0.1:3458:8080`。停用或删除容器而不删除数据卷，用 `docker compose stop` / `docker compose down`（**不要**加 `--volumes`，否则会删除全部持久化数据）。

Sources: [docker-compose.yml](docker-compose.yml#L1-L15), [docker/README.md](docker/README.md#L32-L55)

### 镜像结构与进程托管

Dockerfile 采用多阶段构建：`build` 阶段用 `node:22-bookworm` 构建产物，`production-deps` 阶段安装生产依赖，`runtime` 阶段基于 `node:22-bookworm-slim` 精简运行。运行时通过 PM2 托管两个进程——`ccr-core-server`（核心服务）与 `ccr-nginx`（前台运行 Nginx），入口点为 `ccr-docker-entrypoint`。健康检查每 30 秒探测 Nginx 端口。

Sources: [Dockerfile](Dockerfile#L1-L75), [docker/pm2.config.cjs](docker/pm2.config.cjs#L1-L40)

### Docker 环境变量与鉴权

Docker 部署有两层独立鉴权：`CCR_WEB_AUTH_TOKEN` 保护管理 RPC（Nginx 将其写入管理页 URL，浏览器以 `x-ccr-web-auth` 头回传），而 **API 密钥** 页创建的 CCR 客户端 Key 保护模型网关请求。二者都与上游供应商凭据相互独立。关键环境变量如下：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `CCR_WEB_AUTH_TOKEN` | 每次启动随机生成 | 管理 UI/RPC Token，持久或远程部署应设固定强值 |
| `CCR_PUBLIC_BASE_URL` | `http://127.0.0.1:3458` | 写入客户端使用的公开地址，覆盖 HOST/PORT 推导 |
| `CCR_DATA_DIR` | `/data` | 容器数据根与进程 `HOME`，须持久化挂载 |
| `CCR_NGINX_PORT` | `8080` | 容器内 Nginx 监听端口（唯一应发布的端口） |
| `CCR_WEB_PORT` / `CCR_GATEWAY_PORT` / `CCR_GATEWAY_CORE_PORT` | `3459` / `3456` / `3457` | 容器内私有端口，正常部署无需修改 |
| `CCR_NO_GATEWAY` | `0` | 设为 `1` 时仅启动管理 UI，不拉起网关 |
| `CCR_DOCKER_SYNC_PUBLIC_ENDPOINT` | `1` | 启动时同步既有配置的监听地址与公开端点 |

若 `CCR_WEB_AUTH_TOKEN` 未设置，entrypoint 会在每次启动时用 `crypto.randomBytes(32)` 生成新 Token；因此持久或远程部署务必通过 `--env-file` 或 Compose `environment` 指定固定值，并避免将 Token 直接写入 shell 历史。

Sources: [docker/entrypoint.sh](docker/entrypoint.sh#L1-L30), [docker/README.md](docker/README.md#L95-L140)

### Docker 数据持久化与备份

entrypoint 将 `HOME=/data`，因此 CCR 的实际数据落在 `/data/.claude-code-router/` 下，包括 `config.sqlite`、`gateway.config.json`、`app-data/`（含 API Key、请求日志、用量、证书）、`profiles/` 和 `bin/`。首次启动引导会在既无 `config.json` 也无 `config.sqlite` 时写入最小 `config.json`；一旦 UI 保存设置，SQLite 成为权威来源。

备份最安全的应用级方式是 **Settings → Export data**；文件级全量备份需先停止写入：

```sh
docker compose stop ccr
docker compose cp ccr:/data/. ./ccr-data-backup/
docker compose start ccr
```

备份包含密钥与请求数据，须按敏感数据保存。恢复时应复制到新的空卷或空 `/data`，不要把旧备份覆盖到仍有新数据的目录（避免 SQLite WAL/SHM 陈旧文件造成不一致）。

Sources: [docker/entrypoint.sh](docker/entrypoint.sh#L31-L100), [docker/README.md](docker/README.md#L141-L165)

## 从源码构建与开发运行

对于需要修改源码或本地开发的场景，仓库提供了从源码运行的入口。构建桌面应用需先安装 Node.js 22+ 并执行 `npm ci`：

| 目标 | 命令 | 产物目录 |
| --- | --- | --- |
| macOS 本地 DMG/ZIP | `npm run build:app:mac` | `release-local/` |
| Windows 本地 NSIS 安装包 | `npm run build:app:win` | `release-local/` |

Windows 打包必须在 Windows x64 上运行，因为 `better-sqlite3` 含 Electron 原生模块，无法从 macOS/Linux 交叉编译。开发态热更新入口由 `build/dev.mjs` 提供，通过 `npm run dev:cli` / `dev:ui` / `dev:electron` 分别构建并监听 CLI、UI 或 Electron 目标。核心服务入口 `packages/core/src/entrypoints/server.ts` 则定义了 `--host`、`--port`、`--no-gateway` 等底层参数，Docker 的 PM2 正是直接以该文件作为 `ccr-core-server` 进程脚本。

Sources: [README_zh.md](README_zh.md#L100-L140), [build/dev.mjs](build/dev.mjs#L60-L90), [packages/core/src/entrypoints/server.ts](packages/core/src/entrypoints/server.ts#L15-L43)

## 验证安装与下一步

完成供应商、模型与 CCR 客户端 Key 配置后，按以下步骤验证三种形态的运行状态：

1. 在 **服务** 页确认状态为「运行中」。
2. 请求当前部署的 `/health`，成功时应返回 `200`。
3. 用 CCR 客户端 Key 向兼容路径发送最小模型请求。
4. 在 **日志** 页确认模型、最终供应商、状态码与耗时。

需特别注意：管理界面能打开**并不代表**模型网关可用——没有供应商/模型时，Docker 的 `/health` 返回 `502` 属预期行为。当遇到「`/` 返回 302」时也无需惊慌，那是 Nginx 正在跳转到带管理 Token 的页面。

本页完成了「跑起来」的使命，但一个可用的 CCR 还需要配置供应商与模型。建议继续阅读 [配置模型与供应商](4-pei-zhi-mo-xing-yu-gong-ying-shang)，理解上游供应商预设、协议探测与模型发现；若想深入网关背后的请求处理机制，可参考 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)。