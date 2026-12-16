# HTTP 回调监听 (HttpWebhook)

在本地启动轻量级微服务，等待并捕获远程系统推送的 Webhook 回调通知，支持自定义返回 HTTP 响应码与响应正文。

## 运行参数

* **监听绑定地址与端口 (`bind_address`)**
  * 类型: `string`
  * 默认值: `"0.0.0.0:8088"`
  * 描述: 本地监听的服务绑定地址与端口。
* **监听路由路径 (`path`)**
  * 类型: `string`
  * 默认值: `"/webhook"`
  * 描述: 接收回调请求的 HTTP 路由路径。
* **等待超时时间 (秒，0为一直等待) (`timeout_secs`)**
  * 类型: `number`
  * 默认值: `60`
  * 描述: 等待远程请求的最大超时秒数，0 为无限阻塞。
* **鉴权密钥 Token (可选) (`expected_secret`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 用于验证远程请求合法性的安全签名或密钥 Token。
* **返回状态码 (`response_code`)**
  * 类型: `number`
  * 默认值: `200`
  * 描述: 成功接收回调后返回给请求方的 HTTP 状态码（如 200, 201, 202）。
* **返回内容 (Response Body) (`response_body`)**
  * 类型: `string`
  * 默认值: `"{\"status\":\"received\"}"`
  * 描述: 成功接收回调后返回给请求方的自定义 HTTP 响应正文（支持 JSON 或纯文本）。

## 输出

* 类型: `string`
* 描述: 接收到的远程请求报文内容（JSON 或文本）。同时自动写入 `webhook_sender_ip`、`webhook_payload` 与 `webhook_json` 流程变量。

## 使用示例

```json
{
  "tag": "HttpWebhook",
  "bind_address": "0.0.0.0:8088",
  "path": "/webhook/notice",
  "timeout_secs": 120,
  "expected_secret": "my_secret_token",
  "response_code": 200,
  "response_body": "{\"code\": 0, \"message\": \"success\"}"
}
```
