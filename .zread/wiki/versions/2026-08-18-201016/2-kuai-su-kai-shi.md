本页面向初次接触 Claude Code Router（CCR）的开发者，介绍如何用最短路径把它跑起来。CCR 是面向编程 Agent 的**本地模型网关与控制平面**，为 Claude Code、Codex、Grok CLI、Kimi CLI、Kilo Code、OpenCode、Pi、ZCode、WorkBuddy 等 Agent 提供统一的本地入口，让你在一个地方完成请求的路由、降级、增强与观测。快速开始的目标不是穷尽所有配置项，而是带你走通「安装 → 配置供应商 → 启动服务 → 接入 Agent → 验证」这条最小闭环。

Sources: [README_zh.md](README_zh.md#L1-L100)

## 快速开始前的架构直觉

在动手之前，先建立一张关于 CCR 如何工作的心智地图。所有 Agent 客户端并不直接连接上游模型供应商，而是把请求发到本地的 CCR 网关，由 CCR 依据配置档案、路由规则和凭据信息决定最终命中哪个供应商、哪个模型、哪个账号，然后把响应原样返回。理解这条单向流水线，就能明白为什么后续每个配置步骤都服务于「网关能正确转发请求」这一个目标。

```mermaid
flowchart LR
    subgraph Agents["Agent 客户端"]
        A1["Claude Code"]
        A2["Codex / Grok CLI"]
        A3["Kimi CLI / Pi"]
    end
    subgraph CCR["Claude Code Router"]
        G["模型网关 :3456"]
        subgraph Control["控制平面"]
            P["配置档案"]
            R["路由与凭据"]
            L["日志与观测"]
        end
    end
    subgraph Upstream["上游供应商"]
        U1["Anthropic"]
        U2["OpenAI / OpenRouter"]
        U3["DeepSeek / Kimi"]
    end
    A1 --> G
    A2 --> G
    A3 --> G
    G --> P
    G --> R
    G --> L
    G --> U1
    G --> U2
    G --> U3
```

这条流水线的核心是「**供应商 → 服务 → Agent 配置档案**」三步：先登记供应商与 API Key，再启动本地网关，最后把 Agent 指向网关并指定模型。三个步骤之间没有严格依赖的服务注册，但逻辑上必须按此顺序完成，否则网关启动后没有可用的上游供应商，Agent 也就无从转发。

Sources: [README_zh.md](README_zh.md#L100-L140)

## 选择你的运行方式

CCR 提供三种运行形态，分别面向不同场景。三者共享同一套网关与配置模型，差异只在于「谁来承载管理界面」和「是否需要图形桌面环境」。初学者建议优先选择桌面端或 CLI，Docker 更适合服务器与团队部署。

| 运行方式 | 适用场景 | 管理界面入口 | 模型网关地址 | 额外要求 |
| --- | --- | --- | --- | --- |
| **桌面端（推荐）** | 有图形界面的个人开发机，需要托盘、通知、自动更新 | 应用内控制台 | `http://127.0.0.1:3456` | 下载对应平台安装包 |
| **CLI（npm）** | 无桌面的服务器、远程开发机 | `http://127.0.0.1:3458` | `http://127.0.0.1:3456` | Node.js 22+ |
| **Docker** | 团队共享、容器化部署 | `http://127.0.0.1:3458` | 经 Nginx 转发 | Docker / Docker Compose |

桌面端与 CLI 都启动同一个本地网关，默认监听 `http://127.0.0.1:3456`。Docker 的差异在于它通过 Nginx 对外只暴露 `3458` 端口，网关与管理界面都经过 Nginx 转发，而内部网关仍监听 `3456`。理解这三个端口的职责，是排查「连不上」问题的第一步。

Sources: [README_zh.md](README_zh.md#L140-L200) [docker-compose.yml](docker-compose.yml#L1-L16) [docker/entrypoint.sh](docker/entrypoint.sh#L1-L16)

## 方式一：桌面端（推荐）

桌面端是个人开发机上最省心的入口，因为系统托盘、桌面通知、自动更新和浏览器集成都已内置。整个启动流程可以浓缩为五步，其中前四步都在应用内完成。

```mermaid
flowchart TD
    S1["1. 下载并启动应用"] --> S2["2. 供应商 → 添加供应商<br/>选预设、填 API Key、选模型"]
    S2 --> S3["3. 服务 → 启动<br/>网关监听 127.0.0.1:3456"]
    S3 --> S4["4. Agent配置 → 选 Agent<br/>指定模型并应用配置档案"]
    S4 --> S5["5. 开始使用 Agent<br/>在日志中确认路由结果"]
```

第一步从 GitHub Releases 下载对应平台的安装包（Windows、Linux、macOS Apple Silicon / Intel 四种）。第二步打开「供应商 → 添加供应商」，选择内置预设或自定义端点，填写 API Key，再选定协议与模型后保存。第三步打开「服务」并点击「启动」，本地模型网关即开始监听 `http://127.0.0.1:3456`。第四步打开「Agent配置」，从 Claude Code、Codex、Grok CLI、Kimi CLI、Kilo Code、OpenCode、Pi、ZCode、WorkBuddy 中选择目标 Agent，指定模型并应用配置档案。第五步直接使用 Agent 工作，并在「日志」页确认最终命中的供应商、模型、状态、Token、耗时与错误。

Sources: [README_zh.md](README_zh.md#L140-L200)

如果你需要更精细的控制——条件规则、自动重试、请求改写或 Fallback 模型——在完成上述最小闭环后打开「路由」即可。这些能力属于[路由策略引擎](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi)的范畴，快速开始阶段不必展开，但要知道它们的存在，避免误以为 CCR 只能做「一对一转发」。

Sources: [README_zh.md](README_zh.md#L140-L200)

## 方式二：CLI（npm）

CLI 是面向无桌面环境（远程服务器、CI、开发容器）的轻量方案，不需要 Electron，通过 npm 全局安装即可获得与桌面端相同的网关与管理界面。

```sh
npm install -g @musistudio/claude-code-router
ccr ui
```

安装完成后，`ccr ui` 会启动后台服务并打开浏览器管理界面 `http://127.0.0.1:3458`，随后的配置流程与桌面端完全一致——仍然是「供应商 → 服务 → Agent 配置档案」三步。模型网关依旧位于 `http://127.0.0.1:3456`。

Sources: [README_zh.md](README_zh.md#L200-L220) [packages/cli/README_zh.md](packages/cli/README_zh.md#L1-L40)

CLI 的核心命令如下表，`ccr ui` 只是其中最常用的一个。理解「后台服务」与「前台服务」的区别，能帮你在不同环境中做出正确选择。

| 命令 | 行为 | 典型场景 |
| --- | --- | --- |
| `ccr ui` | 复用或启动后台服务，然后打开管理界面 | 快速上手、日常使用 |
| `ccr start` | 后台启动管理服务与网关，打印带认证的 URL | SSH 环境、脚本化启动 |
| `ccr serve` | 前台运行，处理 `SIGINT`/`SIGTERM` | 交给进程管理器托管 |
| `ccr stop` | 停止由 `start`/`ui` 启动的后台服务 | 清理后台进程 |
| `ccr <配置>` | 按名称或 ID 打开一个已启用的 Agent 配置 | 命令行直接启动 Agent |

`ccr ui` 默认会打开浏览器，在 SSH 等无桌面环境中应加 `--no-open`。`ccr stop` 只管理后台服务，前台 `serve` 服务需要在终端或进程管理器中自行停止。如果首选管理端口 `3458` 被占用，CCR 会自动尝试后续端口并打印实际 URL。

Sources: [packages/cli/README_zh.md](packages/cli/README_zh.md#L40-L80) [packages/cli/src/cli.ts](packages/cli/src/cli.ts#L604-L670)

CLI 安装要求 Node.js 22 或更高版本，配置与数据统一存放在本机配置目录（macOS/Linux 为 `~/.claude-code-router`，Windows 为 `%APPDATA%\claude-code-router`）。卸载 npm 包不会删除这些本地配置和数据库，这便于你后续升级或迁移。关于 CLI 的完整命令、Agent 配置启动语法与配置文件管理的深入内容，请参阅 [CLI 入口与配置文件管理](23-cli-ru-kou-yu-pei-zhi-wen-jian-guan-li)。

Sources: [packages/cli/README_zh.md](packages/cli/README_zh.md#L1-L40) [packages/core/src/runtime/app-paths.ts](packages/core/src/runtime/app-paths.ts#L1-L41)

## 方式三：Docker

Docker 适合团队共享或服务器部署。一条命令即可拉起整个栈：

```sh
docker compose up -d --build
```

Docker 默认通过 `http://127.0.0.1:3458` 同时提供管理界面与网关路由，因为容器内用 Nginx 作为统一入口对外只暴露 `3458` 端口。容器内部的网关仍监听 `3456`，Nginx 会把 `/v1`、`/messages`、`/chat/completions` 等路由反向代理到内部网关。数据通过命名卷 `ccr-data` 持久化，重启不会丢失配置。

Sources: [README_zh.md](README_zh.md#L220-L230) [docker-compose.yml](docker-compose.yml#L1-L16) [docker/entrypoint.sh](docker/entrypoint.sh#L130-L200)

Docker 环境有一个值得注意的安全细节：容器启动时会自动生成一个随机的管理 Token，并注入到 Nginx 的重定向规则中，用于保护浏览器管理界面与 RPC 接口。远程暴露 CCR 之前务必阅读 [Docker 与容器化部署](25-docker-yu-rong-qi-hua-bu-shu)了解认证与网络暴露的完整注意事项。

Sources: [docker/entrypoint.sh](docker/entrypoint.sh#L15-L30) [docker/entrypoint.sh](docker/entrypoint.sh#L130-L175)

## 验证最小闭环

无论选择哪种方式，完成配置后都应验证「请求确实经过 CCR 并正确路由」。验证分两个层面，对应 CCR 的两个端口。

| 验证对象 | 检查方式 | 预期结果 |
| --- | --- | --- |
| **管理界面可达** | 访问 `http://127.0.0.1:3458`（Docker 同此端口） | 出现配置控制台 |
| **网关监听** | 检查 `http://127.0.0.1:3456` 是否就绪 | 网关健康响应 |
| **路由正确** | 在管理界面「日志」页观察一次 Agent 请求 | 显示最终供应商、模型、状态、Token、耗时 |

日志页是快速开始阶段最重要的观测窗口，它直接回答了「我的请求最终打到了哪个供应商、用了哪个模型、花了多少钱」。这条观测能力对应 [请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong)与[用量统计与计费归因](17-yong-liang-tong-ji-yu-ji-fei-gui-yin)两页，快速开始阶段只需确认能看到一条完整记录即可。

Sources: [README_zh.md](README_zh.md#L100-L200)

## 下一步读什么

完成最小闭环后，你可以按以下顺序继续深入。若只是想换一个供应商或加模型，优先读[配置模型与供应商](4-pei-zhi-mo-xing-yu-gong-ying-shang)；若想理解请求在网关内部如何流转，从[整体架构与 Monorepo 结构](5-zheng-ti-jia-gou-yu-monorepo-jie-gou)和[网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)入手；若要部署到服务器或团队环境，直接进入[Docker 与容器化部署](25-docker-yu-rong-qi-hua-bu-shu)。

- [安装与运行方式](3-an-zhuang-yu-yun-xing-fang-shi)：三种运行方式的完整安装细节与平台差异
- [配置模型与供应商](4-pei-zhi-mo-xing-yu-gong-ying-shang)：供应商预设、API Key 与模型选择的系统说明
- [整体架构与 Monorepo 结构](5-zheng-ti-jia-gou-yu-monorepo-jie-gou)：理解 CCR 的分层设计
- [Docker 与容器化部署](25-docker-yu-rong-qi-hua-bu-shu)：容器化部署与远程暴露的完整指南