# HTTP 动态响应 (HttpResponse)

根据 `request_id` 从挂起连接池检索客户端 Socket，将下游动作计算/生成的 HTTP 状态码、请求头与 Response Body 动态发回客户端并结束会话。

## 运行参数

* **请求句柄 ID (`request_id`)**
  * 类型: `string`
  * 默认值: `"${request_id}"`
  * 描述: 由 `HttpServerListen` 传递的挂起请求句柄 ID。
* **响应状态码 (`status_code`)**
  * 类型: `number`
  * 默认值: `200`
  * 描述: 写回客户端的 HTTP 状态码（如 200, 201, 400, 404, 500）。
* **响应内容类型 Content-Type (`content_type`)**
  * 类型: `string`
  * 默认值: `"application/json"`
  * 描述: 发送的 HTTP Headers 中的 Content-Type 值。
* **响应正文内容 (`response_body`)**
  * 类型: `string`
  * 默认值: `"{\"status\":\"success\"}"`
  * 描述: 写回客户端的自定义响应正文（支持 JSON、HTML 或动态变量，如 `${final_calculated_json}`）。

## 输出变量

* `http_response_bytes_sent`: 成功写入 Socket 并发出的 HTTP 报文字节数。

## 使用示例

### 1. 返回 JSON 响应
```json
{
  "tag": "HttpResponse",
  "request_id": "${request_id}",
  "status_code": 200,
  "content_type": "application/json",
  "response_body": "${final_calculated_json}"
}
```

### 2. 返回内存图像对象 (Image) 或图片文件 (File)
系统支持直接在 `response_body` 引用内存中的 `Image` 领域对象（如 `${processed_image}`）或 `File` 对象。系统将在内存中完成 PNG 无损编码降级并发送：

```json
{
  "tag": "HttpResponse",
  "request_id": "${request_id}",
  "status_code": 200,
  "content_type": "image/png",
  "response_body": "${processed_image}"
}
```
*注：当 `response_body` 解析出的 Payload 包含 PNG 二进制魔数且 `content_type` 仍为 `application/json` 时，系统会自动修正对齐为 `image/png`。*
