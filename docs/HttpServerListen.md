# HTTP API 服务监听 (HttpServerListen)

开启高性能 HTTP API 服务端监听端口，捕获并发客户端请求并将 Socket 连接挂起入池，配合子节点 `Switch` 动作与下游 `HttpResponse` 算子实现多路由动态 API 服务。

## 运行参数

* **监听绑定地址与端口 (`bind_address`)**
  * 类型: `string`
  * 默认值: `"0.0.0.0:8080"`
  * 描述: 本地监听的服务绑定 IP 与端口。
* **监听路由路径过滤 (`path_pattern`)**
  * 类型: `string`
  * 默认值: `"/*"`
  * 描述: 接收 API 请求的 HTTP 路由通配过滤（如 `/*` 或 `/api/v1/*`）。
* **等待超时时间 (秒，0为一直等待) (`timeout_secs`)**
  * 类型: `number`
  * 默认值: `60`
  * 描述: 等待远程 API 请求的最大超时秒数，0 为无限阻塞。

## 执行模式 (Action Mode)

* **`sync_callback`（同步阻塞模式）**: 当 HTTP 请求到达时，当前线程同步等待子分支节点（如 `Switch` -> `HttpResponse`）执行完并将动态响应发回给客户端后再完成回调。
* **`async_callback`（异步非阻塞模式）**: 当 HTTP 请求到达时，后台线程并发调起子分支节点处理，主回调不等子分支完成立即返回。

## 输出变量

* `request_id`: 挂起请求的全局唯一会话 ID。
* `request_path`: 实际请求的 HTTP 路由路径（如 `/api/v1/user`）。
* `request_method`: HTTP 请求方法（如 `GET`, `POST`）。
* `request_headers`: JSON 字典格式的请求头映射表（包含 `Content-Type`, `User-Agent` 等）。
* `request_body`: 客户端发送的原始请求体负载。
* `request_sender_ip`: 客户端 IP 与端口。
* `request_json`: 自动解析的 JSON 对象（若 Request Body 为有效 JSON）。
* `request_body_spool_path`: 当请求体超过 10MB 动态水位线时，系统自动流式切写落盘的溢出转储临时文件路径。

## 大文件防御与内存水位线 (Spooling Defense)

底层采用**动态累加流式读取器 (Streaming Buffer Accumulator)**，不依赖 Content-Length，支持 `Transfer-Encoding: chunked` 无缝切盘。当单个 HTTP 请求体突破 10MB 时，自动写出到 `%TEMP%/xy_spool_*.tmp`，并在作用域结束时通过 `Drop` 机制确定性自动物理回收，防止 OOM 与磁盘泄露。

## 使用示例

```json
{
  "tag": "HttpServerListen",
  "mode": "sync_callback",
  "bind_address": "0.0.0.0:8080",
  "path_pattern": "/*",
  "timeout_secs": 60
}
```
