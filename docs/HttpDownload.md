# HTTP 文件下载 (HttpDownload)

通过 HTTP/HTTPS 协议高速多线程分块下载远程文件至本地磁盘，支持 IDM (Internet Download Manager) 级别的 `Range` 多连接并发加速、跨周期磁盘断点续传（`.xy_part` + `.xy_part.meta`）、`Content-Disposition` 智能文件名推导、浏览器 User-Agent / Referer 防屏蔽伪装、指数退避自动重试与全局带宽限速。

## 运行参数

* **下载链接 (URL) (`url`)**
  * 类型: `string`
  * 默认值: `"https://"`
  * 描述: 远程资源下载 URL 地址。
* **保存目录 (`folder`)**
  * 类型: `DirectoryPicker`
  * 默认值: `""`
  * 描述: 本地保存目标目录路径（留空则自动保存至系统临时下载目录）。
* **保存文件名 (可选) (`filename`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 自定义保存的文件名（留空则依次按响应头 `Content-Disposition` -> 重定向最终 URL 路径 -> 安全清洗默认名自动推导）。
* **覆盖已有文件 (`overwrite`)**
  * 类型: `bool`
  * 默认值: `true`
  * 描述: 若目标文件已存在是否直接覆盖（设为 `false` 且文件已存在时直接跳过并返回该文件对象）。
* **并发连接数 (多线程分块) (`connections`)**
  * 类型: `number`
  * 默认值: `8`
  * 描述: HTTP Range 多线程并发分块连接数（`1..=32`，不支持 Range 或小于分块阈值的文件自动平滑降级为单流）。
* **失败自动重试次数 (`retry_count`)**
  * 类型: `number`
  * 默认值: `3`
  * 描述: 网络波动或单个分块中断时的指数退避自动断点重试次数。
* **超时时间 (秒) (`timeout_secs`)**
  * 类型: `number`
  * 默认值: `300`
  * 描述: 下载操作的最大超时时长。
* **忽略 SSL 证书错误 (`ignore_ssl_errors`)**
  * 类型: `bool`
  * 默认值: `false`
  * 描述: 是否跳过无效或自签名证书校验。
* **最大下载限速 (KB/s) (`max_rate_kbps`)**
  * 类型: `number`
  * 默认值: `0`
  * 描述: 跨所有并发下载线程的总传输速率限制（KB/s），0 表示不限制。

## 输出

* 类型: `File` (`xy.File` 领域对象)
* 描述: 下载完成后的 `xy.File` 文件对象（可直接通过 `${http_download_1.path}`、`${http_download_1.get_file_name()}`、`${http_download_1.read_bytes()}` 等访问属性）。同时自动写入 `last_download_path`、`last_download_bytes`、`last_download_connections` 与 `last_download_resumed` 流程变量。

## 使用示例

```json
{
  "tag": "HttpDownload",
  "url": "https://example.com/archive.zip",
  "folder": "D:/downloads",
  "filename": "",
  "overwrite": true,
  "connections": 8,
  "retry_count": 3,
  "timeout_secs": 300,
  "ignore_ssl_errors": false,
  "max_rate_kbps": 0
}
```
