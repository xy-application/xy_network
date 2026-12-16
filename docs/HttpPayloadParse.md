# HTTP 报文自适应解析器 (HttpPayloadParse)

一键根据请求头的 `Content-Type` 智能识别或按需强制解析 `multipart/form-data`（上传文件与表单）、`application/x-www-form-urlencoded`（表单解码）及 `application/json`（JSON 反序列化与字段展平）报文，具备 Path Traversal 路径清毒与系统保留键防冲撞保护机制。

## 运行参数

* **数据源 (`payload_source`)**
  * 类型: `string`
  * 默认值: `"${request_body}"`
  * 描述: 待解析的 HTTP 报文 Payload 数据源。自动兼容内存字节数据与 `${request_body_spool_path}` 溢出临时转储文件。
* **解析模式 (`parse_mode`)**
  * 类型: `string`
  * 默认值: `"Auto"`
  * 预设值: `Auto`, `Multipart`, `FormUrlencoded`, `JSON`, `RawBytes`
  * 描述: 报文解析模式。默认 `Auto` 会根据 `request_headers["content-type"]` 智能识别自动路由分发。
* **请求头数据源 (`headers_source`)**
  * 类型: `string`
  * 默认值: `"${request_headers}"`
  * 描述: 上游透传的 HTTP 请求头 JSON 映射表，用于提取 `Content-Type` 与 `boundary` 标识。

## 输出变量

* `uploaded_file_bytes`: 提取的文件二进制字节对象。
* `uploaded_file_name`: 经过 Path Traversal 清毒后的安全文件名（如 `upload.png`）。
* `uploaded_original_filename`: 客户端原始显示文件名。
* `parse_mode_used`: 实际匹配使用的解析模式（如 `Multipart`）。
* 自动展平注入的 Context 变量（在 JSON / Form 模式下展开表单或 JSON 键值对，具备 Reserved Key 保护）。

## 安全与防御机制

1. **Path Traversal 路径穿越防御**:
   强制通过 `Path::new(&raw_filename).file_name()` 剥离 `../../` 等目录提权路径。
2. **系统保留键保护 (Reserved Key Shield)**:
   禁止外部恶意 JSON 或表单覆盖 `request_id`, `request_path`, `request_method`, `request_headers`, `request_body`, `request_sender_ip` 等系统运行时变量。

## 使用示例

```json
{
  "tag": "HttpPayloadParse",
  "payload_source": "${request_body}",
  "parse_mode": "Auto",
  "headers_source": "${request_headers}"
}
```
