# ReverseProxy — 高性能反向代理服务

`ReverseProxy` 是 `xy_network` 插件内置的高性能反向代理动作，基于 Rust `hyper` 1.x + `rustls` + `tokio` 异步零拷贝引擎构建，可直接替代 Caddy / Nginx 承担生产环境 HTTPS 网关职责。

---

## 核心特性

1. **L7 流式反向代理（连接池 + 零内存缓冲）**：原生支持 HTTP/1.1 与 HTTP/2（ALPN `h2` / `http/1.1`），内置上游 HTTP/1.1 连接池与 HTTP/2 多路复用，支持大文件流式透传，自动保留完整 Query String、自定义请求头、`Set-Cookie`、`Location`、`Range` 断点续传，合并全部 `X-Forwarded-For` 并安全覆盖 `X-Forwarded-Proto`、`X-Forwarded-Host` 与 `X-Real-IP`。
2. **WebSocket 与 gRPC (h2c) 支持**：自动识别 `Upgrade: websocket` 并建立全双工双向隧道（支持空闲超时与停机关闭）；路由配置 `"upstream_http2": true` 时支持向后端直连 HTTP/2 / gRPC (h2c)，对接 HTTPS 后端时按协商 ALPN 自动分派 `h2` 或 `http/1.1`。
3. **L4 TLS SNI 透明透传（`tcp_passthrough`）**：在 TLS 握手之前通过零轮询预读流（最高 16 KiB，兼容后量子大 ClientHello 与跨 TLS Record 分片）解析 ClientHello 中的 SNI，命中 `tcp_passthrough` 路由时**不终止 TLS**，直接将原始加密字节流转发给后端（完美兼容 Xray VLESS + REALITY 等专用协议）。
4. **多种 TLS 证书模式**：
   - `pem`：加载本地 PEM 证书链与私钥（如 Cloudflare Origin Certificate 15 年源站证书，配合 Cloudflare 小橙云 `Full (strict)` 模式免续签），后台异步轮询 `mtime` + 文件大小自动热重载（零热路径阻塞，替换证书无需重启）。
   - `internal`：启动时自动在内存中生成覆盖所有路由域名的自签名证书（适合内网或 Cloudflare `Full` 模式）。
   - `none`：纯 HTTP 明文监听模式。
5. **自定义与内置默认 404 页面**：未匹配任何路由时返回 HTTP `404 Not Found`；支持配置 `not_found_html` 指向自定义 HTML 文件（后台异步热重载；文件被删除或不可读时立即清空缓存并降级返回内置默认 404 页面）。
6. **抗 DoS 防护与优雅停机排空**：内置并发连接上限（4096）、HTTP/1 读头超时（30s 防 Slowloris）与上游建连/响应头超时；支持相同 `handle_name` 确定性重启，响应工作流取消令牌、`NetworkClose` 与 `SIGTERM` 优雅排空在途连接。

---

## 参数说明

| 参数名 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `handle_name` | String | `default_reverse_proxy` | 实例唯一句柄标识，供 `NetworkClose` 停止指定实例 |
| `bind_address` | String | `0.0.0.0` | 监听绑定 IP（`0.0.0.0` IPv4 全网卡、`::` IPv6/IPv4 双栈、`127.0.0.1` 仅本机） |
| `port` | Integer | `443` | 监听 TCP 端口 |
| `tls_mode` | Enum | `pem` | TLS 模式：`pem` / `internal` / `none` |
| `tls_cert_path` | String | `""` | PEM 证书链文件路径（`tls_mode = "pem"` 时必填） |
| `tls_key_path` | String | `""` | PEM 私钥文件路径（`tls_mode = "pem"` 时必填） |
| `routes_json` | String | 示例路由 | JSON 数组形式的路由规则列表（见下方格式说明） |
| `not_found_html` | String | `""` | 自定义 404 HTML 文件路径；留空或文件不可读时返回内置默认 404 页面 |
| `connect_timeout_secs` | Integer | `10` | 连接上游后端的 TCP/TLS 建连超时（秒） |
| `idle_timeout_secs` | Integer | `0` | L4 透传连接超时（秒，0 表示不限制） |
| `upstream_tls_insecure` | Boolean | `false` | 转发至 HTTPS 后端时是否跳过自签名证书校验 |

---

## 路由规则 (`routes_json`) 格式

`routes_json` 为 JSON 数组，每条规则支持以下字段：

```json
[
  {
    "hosts": ["winui.net", "www.winui.net", "api.winui.net"],
    "path_prefix": "/api",
    "mode": "http",
    "upstream": "127.0.0.1:4443",
    "upstream_http2": false,
    "upstream_tls_insecure": false,
    "preserve_host": true,
    "response_timeout_secs": 300,
    "proxy_protocol": false
  }
]
```

- **`hosts`**（必填）：域名列表，不区分大小写，支持精确匹配（`winui.net`）、泛域名（`*.winui.net`）及兜底通配（`*`）。匹配优先级：**精确域名 > 泛域名 > `*`**。
- **`path_prefix`**（可选）：仅对 `mode = "http"` 生效；同域名下按**最长路径前缀**匹配，且严格校验路径边界（`/api` 匹配 `/api` 与 `/api/v1`，不会误匹配 `/apiv2`）。
- **`mode`**（可选，默认 `"http"`）：
  - `"http"`：L7 HTTP/1.1、HTTP/2、WebSocket、gRPC 反向代理。
  - `"tcp_passthrough"`：L4 TLS ClientHello SNI 透传（不解密 TLS）。
- **`upstream`**（必填）：后端目标地址，如 `127.0.0.1:4443`、`[::1]:8088`，或显式带协议前缀（HTTP / HTTPS / TCP）。
- **`upstream_http2`**（可选，默认 `false`）：设为 `true` 时使用 HTTP/2 (h2c 或 ALPN h2) 与后端通信，适用于 gRPC / Xray gRPC；HTTPS 后端若协商回退至 `http/1.1` 将自动以 HTTP/1.1 转发。
- **`upstream_tls_insecure`**（可选）：单条路由覆盖全局 `upstream_tls_insecure` 设置。
- **`preserve_host`**（可选，默认 `true`）：设为 `true` 时透传客户端原始 `Host` / `:authority`；对接校验 SNI-Host 一致性的虚拟主机 HTTPS 后端时可设为 `false` 自动改写为上游主机名。
- **`response_timeout_secs`**（可选，默认 `300`）：等待上游返回响应头的超时秒数，`0` 表示不限制。
- **`proxy_protocol`**（可选，默认 `false`）：仅在 `mode = "tcp_passthrough"` 时生效，在转发原始流量前自动写入 HAProxy PROXY protocol v1 报文头，方便后端获取真实客户端 IP。

---

## 典型场景配置示例

### 1. 替代 Caddy + Cloudflare 小橙云（15 年 Origin Certificate）

```json
{
  "handle_name": "main_https_gateway",
  "bind_address": "0.0.0.0",
  "port": 443,
  "tls_mode": "pem",
  "tls_cert_path": "/etc/ssl/cloudflare/winui.net.pem",
  "tls_key_path": "/etc/ssl/cloudflare/winui.net.key",
  "not_found_html": "/var/www/html/404.html",
  "routes_json": "[{\"hosts\":[\"winui.net\",\"www.winui.net\",\"api.winui.net\"],\"upstream\":\"127.0.0.1:4443\"},{\"hosts\":[\"backup.winui.net\",\"download.winui.net\"],\"upstream\":\"127.0.0.1:8088\"}]"
}
```

> 若未提供 `not_found_html` 或 `/var/www/html/404.html` 不存在，将自动返回内置默认 404 页面。

### 2. 单 443 端口共存：普通 HTTPS 网站 + Xray VLESS+REALITY（L4 SNI 透传）

当后台 Xray（如监听 `127.0.0.1:80`）运行 VLESS + REALITY 时，将 REALITY 的伪装域名（`serverNames`）配置为 `tcp_passthrough`，其余业务域名正常走 L7 HTTP 反代：

```json
[
  {
    "hosts": ["your-reality-sni.example.com"],
    "mode": "tcp_passthrough",
    "upstream": "127.0.0.1:80"
  },
  {
    "hosts": ["winui.net", "www.winui.net", "api.winui.net"],
    "upstream": "127.0.0.1:4443"
  },
  {
    "hosts": ["backup.winui.net", "download.winui.net"],
    "upstream": "127.0.0.1:8088"
  }
]
```

> 注意：REALITY 客户端必须直连 VPS IP（不可开启 Cloudflare 小橙云代理），且 `hosts` 中填写的是客户端配置里的 `sni` / Xray `serverNames` 域名，而非 IP 地址。

### 3. 后台 Xray 使用 WebSocket 或 gRPC (h2c)

若后台 Xray 监听 `127.0.0.1:80` 使用 WebSocket 或 gRPC 传输，可直接走 L7 路径分流（支持 Cloudflare 小橙云）：

```json
[
  {
    "hosts": ["winui.net"],
    "path_prefix": "/ray-ws",
    "upstream": "127.0.0.1:80"
  },
  {
    "hosts": ["winui.net"],
    "path_prefix": "/ray-grpc",
    "upstream": "127.0.0.1:80",
    "upstream_http2": true
  },
  {
    "hosts": ["winui.net", "www.winui.net", "api.winui.net"],
    "upstream": "127.0.0.1:4443"
  }
]
```

---

## 输出上下文变量

执行成功后，`ReverseProxy` 会在工作流上下文中写入以下变量：

- `${reverse_proxy_handle}`：已启动的实例句柄名
- `${reverse_proxy_bind_address}`：实际绑定的地址与端口（如 `0.0.0.0:443`）
- `${reverse_proxy_port}`：实际监听的端口号
- `${reverse_proxy_status}`：运行状态（`running`）
- `${last_http_response}`：包含完整启动状态的 JSON 摘要

## 优雅停止

使用 `NetworkClose` 动作并将 `socket` 参数设为对应的 `handle_name`（或 `all`）即可立即停止监听并释放端口。
