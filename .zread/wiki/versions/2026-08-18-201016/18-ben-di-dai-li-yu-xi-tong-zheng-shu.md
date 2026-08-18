本页解析 Claude Code Router（CCR）的本地 HTTP/HTTPS 中间人（MITM）代理与系统证书体系：它是如何通过动态 CA 证书签发伪造目标主机证书、如何把流量按规则转发到网关或原样透传、如何管理 macOS/Windows 的系统级代理设置，以及证书的生成、信任检测与安装流程。这一机制是 CCR 让外部 AI 客户端（浏览器、Cursor、Claude Desktop 等）无需改造代码即可接入路由网关的基础设施。

## 代理服务与核心数据流

`ProxyService` 是整个本地代理的编排中心，以单例形式承载 MITM 代理的生命周期管理。它同时持有 HTTP 服务器（处理普通 HTTP 请求与 `CONNECT` 隧道）与一张按主机名缓存的 MITM HTTPS 服务器映射表。当 `config.proxy.enabled` 为真时，服务启动一个监听在 `config.proxy.port` 端口的 HTTP 服务器：普通请求走 `handleProxyRequest`，而浏览器发起的 HTTPS 请求先进入 `connect` 事件，由 `handleConnect` 建立本地 MITM 隧道。

Source: [service.ts](packages/core/src/proxy/service.ts#L147-L199)

请求到达后的转发决策遵循一条清晰的分流逻辑：先由插件服务 `pluginService.resolveProxyRoute` 尝试匹配插件注册的代理路由（如 Cursor 代理），未命中再通过 `shouldRouteToGateway` 判断目标 URL 是否命中 `config.proxy.targets` 中的主机与路径前缀，命中则改写为网关地址，否则进入透明透传模式。三种转发模式分别对应 `plugin`、`gateway`、`transparent`，并以 `x-ccr-proxy-mode` 响应头标记，网关模式下会剥离原始 `authorization` 与 `x-api-key` 头，注入配置中第一个可用 API Key 作为 `Bearer` 令牌。

Source: [service.ts](packages/core/src/proxy/service.ts#L699-L724)

```mermaid
flowchart TD
    A[客户端 HTTP/HTTPS 请求] --> B{协议类型}
    B -->|HTTP| C[handleProxyRequest]
    B -->|HTTPS CONNECT| D[handleConnect<br/>建立本地 MITM 隧道]
    D --> C
    C --> E{插件路由匹配?}
    E -->|是| F[mode=plugin<br/>转发到插件上游]
    E -->|否| G{命中 proxy.targets?}
    G -->|是且 mode=gateway| H[mode=gateway<br/>改写为网关地址]
    G -->|否| I[mode=transparent<br/>原样透传]
    F --> J[forwardRequest]
    H --> J
    I --> J
    J --> K{存在上游代理?}
    K -->|否| L[forwardDirectRequest<br/>直连上游]
    K -->|是| M{目标协议}
    M -->|HTTP| N[forwardHttpRequestViaHttpProxy]
    M -->|HTTPS| O[forwardHttpsRequestViaHttpProxy<br/>CONNECT 隧道]
```

## MITM 证书体系

MITM 的核心在于证书签发：CCR 维护一个本地的自签名 CA（Certificate Authority），并用它为每个被拦截的 HTTPS 主机动态签发叶子证书。CA 的根证书与私钥存放在数据目录的 `certs/` 子目录下，分别命名为 `ca.pem`、`key.pem` 与 `ca.cer`（DER 格式，用于 Windows 导入）。

Source: [constants.ts](packages/core/src/config/constants.ts#L26-L32)

`ensureProxyCertificateAuthority` 负责 CA 的惰性生成：若证书文件已存在则直接复用，否则用 `node-forge` 生成 2048 位 RSA 密钥对，签发一个有效期为 20 年、`basicConstraints` 标记为 CA 的自签名证书，其 `commonName` 形如 `Claude Code Router CA (<hostname>)`。私钥文件权限被收紧为 `0o600`，证书目录为 `0o700`，证书文件为 `0o644`（Windows 平台跳过 chmod 逻辑）。

Source: [certificates.ts](packages/core/src/proxy/certificates.ts#L24-L86)

当 `handleConnect` 收到客户端对某主机名的 `CONNECT` 请求时，它并不直接连接目标主机，而是通过 `getMitmServer` 获取（或按主机名缓存新建）一个仅监听 `127.0.0.1` 随机端口的 HTTPS 服务器，该服务器使用 `createCertificateForHost` 动态签发的主机叶子证书。叶子证书有效期 10 年，`subjectAltName` 依据主机名是否为 IP 地址选择 `type 7`（IP）或 `type 2`（DNS），并由根 CA 私钥签名。客户端与本地 MITM 服务器建立 TLS 握手后，MITM 服务器以解密后的明文调用 `handleProxyRequest`，从而完成对整个 HTTPS 流量的透明拦截。

Source: [service.ts](packages/core/src/proxy/service.ts#L630-L698)

```mermaid
flowchart LR
    CA[根 CA<br/>ca.pem / key.pem] -->|签发| Leaf[目标主机叶子证书<br/>subjectAltName=hostname]
    Client[客户端] -->|CONNECT host:443| S[HTTP 代理服务器]
    S -->|200 Connection Established| Client
    S -->|连接本地| MITM[按主机缓存<br/>MITM HTTPS 服务器]
    MITM -->|TLS 握手<br/>呈现叶子证书| Client
    MITM -->|明文 HTTP| P[handleProxyRequest]
```

叶子证书与根 CA 的签发关系体现在 `createCertificateForHost` 的 `setIssuer` 调用中——它直接把根 CA 的 subject 属性复制为叶子证书的颁发者，并设置 `authorityKeyIdentifier` 扩展指向根 CA 的密钥标识符，从而让客户端能够沿信任链验证到已安装的根证书。

Source: [certificates.ts](packages/core/src/proxy/certificates.ts#L137-L197)

## 系统代理管理与上游链

`SystemProxyManager` 封装了操作系统级代理的捕获、应用与恢复，仅支持 macOS（通过 `/usr/sbin/networksetup`）与 Windows（通过注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings`），其他平台返回 `unsupported` 状态。启用系统代理前，管理器会先捕获一份完整的快照并持久化到 `system-proxy-snapshot.json`，以便退出时精确还原用户原有的代理配置。

Source: [system-proxy.ts](packages/core/src/proxy/system-proxy.ts#L72-L112)

macOS 的实现遍历 `networksetup -listallnetworkservices` 列出的所有启用的网络服务，逐一读取 HTTP、HTTPS 与 SOCKS 代理设置，然后在应用时把 HTTP/HTTPS 代理指向 CCR 的受管端点、关闭 SOCKS 代理。Windows 的实现读取并保存 `ProxyEnable`、`ProxyServer`、`ProxyOverride`、`AutoConfigURL`、`AutoDetect` 及 WinHTTP 设置，应用时写入 `http=...;https=...` 格式的代理服务器地址。

Source: [system-proxy.ts](packages/core/src/proxy/system-proxy.ts#L339-L493)

快照恢复采用"惰性回滚"策略：`restore` 方法只有在确认当前系统代理仍指向 CCR 受管端点（或存在内存快照）时才会执行还原，避免覆盖用户在 CCR 运行期间手动修改的代理设置。同时 `restorePersistedSnapshotIfCurrentProxyIsManaged` 会在下次启动前检查持久化快照，若检测到上次退出时未能正常恢复，则自动完成回滚。

Source: [system-proxy.ts](packages/core/src/proxy/system-proxy.ts#L138-L238)

一个关键设计是"上游代理链"：CCR 作为本地代理的同时，自身也可能需要通过用户原有的系统代理访问外网。当系统代理被 CCR 接管后，管理器从快照中提取出用户原先的代理地址作为 `upstreamProxy`，供 `forwardRequest` 在转发时使用，从而形成"客户端 → CCR 本地代理 → 用户原代理 → 上游服务"的链式拓扑。

Source: [service.ts](packages/core/src/proxy/service.ts#L842-L880)

上游代理支持三种模式（`proxy.upstream.mode`）：`none` 表示直连、`custom` 使用手动配置的代理服务器（支持用户名/密码 Basic 认证）、`system` 表示跟随系统代理。对于 HTTPS 目标，转发逻辑先向上游代理发起 `CONNECT` 建立隧道，再在隧道内发起真实的 HTTPS 请求；对于 HTTP 目标则直接以绝对 URL 作为请求路径。

Source: [service.ts](packages/core/src/proxy/service.ts#L1067-L1217)

## 证书信任检测与安装

证书是否被系统信任是 HTTPS MITM 能否正常工作的前提。`getCertificateStatus` 返回一个包含五种状态的结构化结果，`requireTrustedCertificate` 会在代理启动前强制校验，未通过则拒绝启动。

Source: [service.ts](packages/core/src/proxy/service.ts#L623-L629)

| 状态 | 含义 | 触发条件 |
|------|------|---------|
| `missing` | 证书不存在 | `ca.pem` 或 `key.pem` 缺失 |
| `unknown` | 状态未知 | 证书与私钥不匹配（模数/指数不一致） |
| `untrusted` | 证书存在但未被系统信任 | 未导入系统钥匙串/Root 存储 |
| `trusted` | 已被系统信任 | 指纹匹配系统信任存储 |
| `unsupported` | 平台不支持自动检测 | 非 macOS/Windows |

macOS 的信任检测通过 `/usr/bin/security find-certificate -a -Z` 读取 System 钥匙串与 login 钥匙串的证书指纹（SHA-256），与本地 `ca.pem` 的指纹比对。只有导入 System 钥匙串才被视为 `trusted`，仅存在于 login 钥匙串会被判定为 `untrusted`，因为 Chrome 只信任 System 钥匙串。

Source: [service.ts](packages/core/src/proxy/service.ts#L1531-L1547)

Windows 的信任检测依赖 `certutil.exe -user -store Root <thumbprint>`，使用 SHA-1 指纹（Windows 根证书存储以 SHA-1 指纹为索引）比对当前用户的 Root 存储。

Source: [service.ts](packages/core/src/proxy/service.ts#L1567-L1583)

证书安装是平台特异性的操作。macOS 路径通过 `osascript` 以管理员权限执行 `security add-trusted-cert -d -r trustRoot -p ssl -k /Library/Keychains/System.keychain`；若用户拒绝授权或系统不允许弹窗授权，则回退到在临时目录生成一个 `.command` 脚本并用 `open` 唤起 Terminal 手动执行。Windows 路径直接调用 `certutil.exe -user -addstore Root`，安装后再次校验信任状态。两者的失败分支都会返回可供用户手动执行的命令字符串。

Source: [service.ts](packages/core/src/proxy/service.ts#L398-L474)

```mermaid
flowchart TD
    A[installCertificate] --> B{平台}
    B -->|darwin| C[请求管理员授权]
    C -->|批准| D[osascript 执行<br/>security add-trusted-cert]
    C -->|拒绝/失败| E[生成 .command 脚本<br/>open 唤起 Terminal]
    D --> F[getCertificateStatus 校验]
    E --> F
    B -->|win32| G[certutil -user -addstore Root]
    G --> F
    B -->|其他| H[提示手动导入<br/>ok=false]
    F --> I{trusted?}
    I -->|是| J[返回 ok=true]
    I -->|否| K[返回 manualCommand]
```

## 网络捕获与请求观测

代理内置了可选的网络捕获能力（`proxy.captureNetwork`），默认关闭。开启后，每个经过代理的请求会被记录为一个 `ProxyNetworkCaptureRecord`，包含请求/响应头、经过采样（默认上限 256KB）的请求体与响应体、耗时、路由模式与上游 URL 等字段。捕获记录保存在内存中，以最近优先的顺序排列，上限 200 条，超出后丢弃最旧记录。

Source: [service.ts](packages/core/src/proxy/service.ts#L104-L113)

请求体与响应体通过 `NetworkBodySampler` 进行流式采样：采样器累计字节数，超过 `maxBytes` 后标记 `truncated` 并停止存储，避免大文件传输撑爆内存。响应体内容还会根据 `Content-Type` 判断是否为文本，决定以 UTF-8 还是 Base64 形式展示。

Source: [service.ts](packages/core/src/proxy/service.ts#L1635-L1653)

捕获能力通过 IPC 通道暴露给桌面端 UI：`appGetProxyNetworkCaptures`、`appClearProxyNetworkCaptures` 与 `appSetProxyNetworkCaptureEnabled` 分别对应查询、清空与开关捕获。

Source: [ipc-channels.ts](packages/core/src/contracts/ipc-channels.ts#L20-L71)

## 与网关的协作模式

代理服务存在两种运行形态：独立监听模式（`start`）与挂载共享模式（`attach`）。独立模式在 `config.proxy.port` 上新建 HTTP 服务器；共享模式则是当 CCR 的网关服务器与代理端口一致时，把 `CONNECT` 处理器直接挂载到网关已有的 HTTP 服务器上，复用同一端口，由 `shouldHandleHttpRequest` 通过判断请求 URL 是否为绝对形式来区分代理请求与普通网关请求。

Source: [service.ts](packages/core/src/proxy/service.ts#L147-L236)

网关服务启动时调用 `proxyService.attach(config, this.server)` 完成挂载，并在网关进程启动前通过 `getUpstreamProxyUrl` 获取上游代理地址，将其注入到子进程环境中（`HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY` 等），同时写入一个 `gateway-proxy-preload.cjs` 预加载脚本，使网关进程内的 `undici` 请求也经由同一上游代理链出网。

Source: [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L179-L201)

```mermaid
flowchart LR
    subgraph CCR 进程
        G[网关 HTTP 服务器<br/>config.gateway.port]
        P[ProxyService<br/>attach 到 G]
        CA[CA 证书签发]
    end
    Browser[外部客户端<br/>Chrome/Cursor] -->|系统代理指向| G
    G -->|绝对 URL| P
    P -->|gateway 模式| Core[核心网关子进程]
    Core -->|undici + preload| Up[上游代理链]
    P -->|transparent 模式| Direct[直连上游]
    CA -.-> P
```

代理的默认目标集 `DEFAULT_PROXY_TARGETS` 覆盖了主流 AI 供应商的端点：Anthropic 的 `/v1/messages`、OpenAI 的 `/v1/chat/completions` 与 `/v1/responses`、Gemini 的 `/v1beta/models`、OpenRouter、DeepSeek 与 Mistral 的聊天补全与模型列表端点。命中这些目标且 `mode=gateway` 的请求会被改写为指向本地网关，从而让任意通过代理的客户端透明地享受路由与多供应商切换能力。

Source: [default-config.ts](packages/core/src/config/default-config.ts#L12-L20)

## 上游代理的读取与旁路

`system-proxy-fetch` 模块为 CCR 进程内部的出站请求（配置加载、模型探测、图标下载等）提供了一套统一的系统代理感知 fetch 封装。它维护一个 30 秒 TTL 的缓存与按代理 URL 复用的 `undici` `ProxyAgent` 分发器，通过 `shouldBypassProxy` 实现旁路判断：`localhost`、回环地址、以及 `NO_PROXY` 环境变量中列出的主机、域名后缀与 CIDR 网段都会被直连，避免本地请求被代理回环。

Source: [system-proxy-fetch.ts](packages/core/src/proxy/system-proxy-fetch.ts#L22-L42)

旁路判断同时支持 `NO_PROXY` 的 `.example.com` 域名后缀匹配与 `192.168.0.0/16` 形式的 CIDR 网段匹配，后者通过将 IP 转换为 32 位整数并应用掩码实现精确判断。

Source: [system-proxy-fetch.ts](packages/core/src/proxy/system-proxy-fetch.ts#L227-L289)

## 生命周期与安全边界

代理服务的停止流程体现了对系统状态的谨慎处理：先以 10 秒超时恢复系统代理（桌面端退出时延长到 30 秒），再解绑共享服务器的 `CONNECT` 处理器、关闭主服务器，最后通过 `Promise.allSettled` 关闭所有缓存的 MITM 服务器。即使关闭过程中某个 MITM 服务器已经失败，也不会中断其余服务器的清理。

Source: [service.ts](packages/core/src/proxy/service.ts#L253-L293)

安全边界设计贯穿证书生命周期：私钥文件 `0o600` 权限、证书与私钥的模数/指数一致性校验（防止密钥损坏导致签发无效证书）、以及启动前的 `requireTrustedCertificate` 强制校验共同构成三道防线。证书状态检测若发现证书与私钥不匹配，会返回 `unknown` 状态并提示用户"重新生成 CA、信任新 CA、再重启代理模式"。

Source: [certificates.ts](packages/core/src/proxy/certificates.ts#L89-L107)

## 深入阅读

本页聚焦代理与证书基础设施本身。若需了解代理流量进入网关后的完整处理链路，可参考 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)；若需了解多智能体客户端如何通过本地供应商接入，可参考 [多智能体接入（CDP 与本地供应商）](19-duo-zhi-neng-ti-jie-ru-cdp-yu-ben-di-gong-ying-shang)；若需了解代理相关配置如何通过 IPC 暴露给桌面端，可参考 [IPC 通道与主进程服务](21-ipc-tong-dao-yu-zhu-jin-cheng-fu-wu)。