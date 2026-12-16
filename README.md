# 📡 网络请求与文件下载套件 (Network & Downloader Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.56.0-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Network-indigo.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

企业级跨平台全栈网络通信、流媒体抓取与分布式数据传输套件。涵盖工业级 RESTful API 请求客户端、HTTP 回调监听服务 (Webhook)、TCP/UDP 网络连接池与监听收发、WebSocket 全双工长连接、高性能分布式数据下载与动态做种分发、流媒体视频高清下载、点对点加密穿透与中继共享，以及网络往返延迟探测 (Ping) 与端口连通性检测。

---

## 📖 简介 (Overview)

`xy_network` 是桌面自动化与分布式协同系统的核心网络通信枢纽，集成了多项企业级能力：
- **HTTP / RESTful 通信矩阵**：
  - **旗舰请求客户端 (`HttpRequest`)**：支持全量 HTTP 谓词、`multipart/form-data` 文件上传、命令行指令一键解析导入、网络代理配置、自动 Cookie Session 保持、SSE 流式解析 (AI/LLM Stream)、网络故障自动重试与状态码断言。
  - **基础请求算子 (`HttpGet`, `HttpPost`, `HttpHead`)** 与流式大文件下载器 (`HttpDownload`)，支持断点覆盖、传输限速 (`max_rate_kbps`) 与安全校验配置。
  - **动态 Webhook 监听服务 (`HttpWebhook`)**：内置轻量级监听微服务，支持 Token 签名鉴权、自定义 HTTP 状态码与 Response Body 应答，轻松通过钉钉/微信/GitHub 等 Challenge 校验。
- **全双工 WebSocket 长连接**：
  - 提供高可靠的全双工长连接客户端：`WebSocketConnect`、`WebSocketSend` 与 `WebSocketReceive`，支持全局连接池管理与文本/二进制帧传输。
- **网络连接池与数据通道**：
  - 提供 `NetworkConnect`（支持普通及 TCPS/TLS 加密套接字连接）、`NetworkListen`（服务监听）、`NetworkSend` 与 `NetworkReceive`（支持定界符分包、定长分帧、工控 1/2/4 字节 `LengthField` 报头粘拆包、纯文本与 Hex 工业报文解析），以及统一的连接资源安全释放机制 (`NetworkClose`)。
- **工业 Modbus 主站 / 轮询 / 从站套件（基于 `rmodbus` + `serialport`）**：
  - 提供 `ModbusConnect`（支持 Modbus TCP、RS-232/RS-485 RTU 串口与 RTU-over-TCP 连接池与断线自动重连）、`ModbusRead` / `ModbusWrite`（FC01–FC06/FC15/FC16 与 `U16`/`I16`/`U32`/`I32`/`F32`/`Bool` 四种字节序编解码）、`ModbusPoll`（周期轮询异步事件监听，支持 `OnChange`/`Always`）以及 `ModbusSlaveListen` / `ModbusSlaveData`（本地 TCP/RTU 从站四区内存服务与主站写入异步事件回调），并接入 `NetworkClose` 统一释放。
- **分布式文件共享与传输**：
  - **分布式下载与做种 (`BtDownload`, `BtSeed`)**：内嵌高性能数据分发服务，支持磁力链接与 Torrent 文件下载，支持传输速率限速（`max_rate_kbps`）、单种子及动态监听目录自动做种共享。
  - **点对点穿透与中继 (`P2PHost`, `P2PServer`)**：实现网络穿透直连与受限环境加密中继回退，支持秒级配对共享本地文件夹。
- **流媒体视频解析下载 (`VideoDownload`)**：
  - 进程级内嵌流媒体视频解析引擎，支持从主流浏览器读取已登录 Cookie，实现免登录态解析与高清格式下载。
- **网络诊断与远程输入协同**：
  - 跨平台 RTT 往返延迟探测 (`NetworkPing`)、域名 DNS 解析 (`DomainQuery`)、端口连通性开放检测 (`PortCheck`)，以及基于 Token 鉴权的键鼠控制远程透传 (`SendInput`, `ReceiveInput`)。
- **正向与隧道代理服务 (`ForwardProxy`)**：
  - 启动高性能本地代理服务，支持多协议中继与用户身份认证。

---

## ✨ 核心特性 (Features)

- **全协议栈覆盖**：支持 HTTP/1.1 & HTTP/2、WebSocket、TCP/UDP 通信（含 TCPS 加密）、分布式 P2P 与种子传输。
- **指令一键逆向解析**：在 `HttpRequest` 中可直接粘贴外部复制的命令行请求语句，自动拆解填充 Method、URL、Headers 与 Payload。
- **大模型流式解析与 Session 保持**：自动提取与保持 `Set-Cookie` 标头，原生支持 `text/event-stream` (SSE) 事件分块提取注入。
- **双向 Webhook 自定义应答**：支持配置 Webhook 回执状态码（如 200, 201）与自定义 JSON/文本 Response Body。
- **工控报头长度拆包与限速**：网络连接全局复用托管，支持自签名证书忽略、Hex 工业报文收发、1/2/4 字节大端/小端 `LengthField` 粘拆包与下载速率平滑限速。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- |
| `HttpRequest` | 通用 HTTP 请求 | 综合 HTTP 客户端，支持任意请求方法、文件上传、Session Cookie 保持、SSE 流式解析、自动重试、网络代理与状态断言 | `string` |
| `HttpGet` | HTTP GET 请求 | 发送标准 HTTP GET 请求并获取服务器返回的文本响应内容与状态信息 | `string` |
| `HttpPost` | HTTP POST 请求 | 发送携带数据载荷的 HTTP POST 请求，支持 JSON、表单与纯文本等多种编码格式 | `string` |
| `HttpHead` | HTTP HEAD 请求 | 发送标准 HTTP HEAD 请求，仅快速获取目标资源的响应头部元数据 | `string` |
| `HttpDownload` | HTTP 文件下载 | 通过 HTTP 网址下载文件，支持覆盖判断、超时设置、忽略证书校验与下载限速 | `string` |
| `HttpWebhook` | HTTP 回调监听 | 在本地启动轻量级微服务，等待并捕获远程系统推送的 Webhook 回送，支持自定义状态码与 Response Body 应答 | `string` |
| `SendEmail` | 邮件发送 | 通过 SMTP 协议或邮件服务 API 发送邮件，支持抄送、密送、HTML 格式与多附件 | `string` |
| `WebSocketConnect` | WebSocket 建立长连接 | 建立全双工实时长连接通道并注册至全局连接池 | `string` |
| `WebSocketSend` | WebSocket 发送消息 | 通过指定的 WebSocket 长连接通道向远端发送文本或二进制数据帧 | `string` |
| `WebSocketReceive` | WebSocket 接收消息 | 从已建立的 WebSocket 长连接通道中等待并读取单条消息 | `string` |
| `NetworkConnect` | 网络建立连接 | 创建 TCP（支持 TCPS 加密）或 UDP 客户端网络连接并注册到全局连接池 | `string` |
| `NetworkListen` | 网络服务监听 | 本地绑定并监听指定端口上的网络连接或入站数据报文 | `string` |
| `NetworkSend` | 网络数据发送 | 向指定的网络连接发送纯文本内容或十六进制字节报文 | `string` |
| `NetworkReceive` | 网络数据接收 | 从已连接的网络通道中按定界符、固定长度、`LengthField` 报头拆包或全部可用流读取数据 | `string` |
| `ModbusConnect` | Modbus 主站连接 | 建立 Modbus TCP / RTU / RTU-over-TCP 主站连接并注册到全局连接池 | `string` |
| `ModbusRead` | Modbus 读取 | 主站读取线圈、离散输入、保持寄存器或输入寄存器 (FC01–FC04)，支持多类型与字节序解码 | `string` |
| `ModbusWrite` | Modbus 写入 | 主站写入线圈或保持寄存器 (FC05/FC06/FC15/FC16)，支持单/多值与强制 FC16 | `string` |
| `ModbusPoll` | Modbus 周期轮询监听 | 按固定周期后台轮询从站寄存器/线圈，支持 OnChange / Always 异步事件回调 | `string` |
| `ModbusSlaveListen` | Modbus 从站服务监听 | 启动本地 TCP/RTU 从站监听服务，维护四区内存并在外部主站写入时触发异步事件 | `string` |
| `ModbusSlaveData` | Modbus 从站寄存器读写 | 在工作流中读写本地 Modbus 从站的四区寄存器或线圈数据 | `string` |
| `NetworkClose` | 关闭网络连接 | 安全释放已打开的网络连接句柄、代理服务、Modbus 连接/轮询/从站与 Session 变量 | `string` |
| `BtDownload` | BT/种子下载 | 通过 BT 种子文件或磁力链接高速下载网络资源，支持下载速率限制 | `string` |
| `BtSeed` | BT/种子做种分发 | 将本地完整文件或目录作为种子进行持续做种与分发共享 | `string` |
| `VideoDownload` | 流媒体视频下载 | 高速解析并下载网页流媒体音视频，支持浏览器登录态 Cookie 读取与格式转码配置 | `string` |
| `P2PHost` | P2P 文件共享节点 | 共享本地文件夹并通过点对点直连或服务端中继进行分布式文件分发与传输 | `string` |
| `P2PServer` | P2P 信令与中继服务 | 启动 P2P 网络信令发现服务与加密流量中继中心 | `string` |
| `NetworkPing` | 网络连通性探测 | 跨平台探测目标主机的网络往返延迟 (RTT) 与连通可用性 | `string` |
| `PortCheck` | 端口可用性检测 | 探测目标主机指定网络端口的连通开放状态与握手耗时 | `string` |
| `DomainQuery` | 域名解析查询 | 调用 DNS 解析服务，将目标域名查询解析为对应的 IP 地址与网络服务信息 | `string` |
| `SendInput` | 发送远程输入事件 | 将本地操作捕获的键鼠动作与控制指令向远端受控设备传输 | `string` |
| `ReceiveInput` | 接收远程输入事件 | 本地监听接收来自远端设备的输入动作与协同控制指令 | `string` |
| `ForwardProxy` | 正向代理服务 | 启动本地正向代理或隧道代理服务，支持多协议中继与用户鉴权 | `string` |

---

## 📦 插件清单定义 (Manifest Reference)

```json
{
  "plugin_id": "xy_network",
  "name": "网络请求与文件下载 (Network & Downloader)",
  "version": "0.52.0",
  "group": "Network",
  "group_icon": "📡",
  "description": "提供发送 HTTP 接口请求 (API)、大文件高速下载、WebSocket 实时长连接、网络状态检测与局域网文件互传功能",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
