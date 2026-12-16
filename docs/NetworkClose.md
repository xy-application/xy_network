# 关闭网络连接 (NetworkClose)

安全释放已打开的网络连接句柄、代理服务资源（正向代理 `ForwardProxy` / TUN 游戏加速代理 `TunProxy`）或 P2P/WebSocket 句柄。

## 运行参数

* **连接或代理句柄标识符 (`socket`)**
  * 类型: `string`
  * 默认值: `"default_socket"`
  * 描述: 准备关闭的句柄标识符（支持 Socket 句柄、WebSocket 客户端句柄、`ForwardProxy` 代理句柄、`TunProxy` 游戏加速句柄等）；留空或填写 `'all'` 可一次性批量释放全部资源。

## 支持关闭的资源类型

1. **TUN 游戏加速代理句柄 (`TunProxy`)**：传入 `TunProxy` 启动时指定的 `handle_name`（如 `"poe_accelerator"`）。
2. **正向代理服务句柄 (`ForwardProxy`)**：传入 `ForwardProxy` 启动时指定的 `handle_name`（如 `"default_proxy"`）。
3. **TCP/UDP Socket 句柄**：传入 `NetworkConnect` 或 `NetworkListen` 创建的句柄标识。
4. **WebSocket 客户端句柄**：传入 `WebSocketConnect` 创建的连接句柄。
5. **P2P 主机/服务端句柄**：传入 `P2PHost` 或 `P2PServer` 创建的服务句柄。

## 输出

* 类型: `string`
* 描述: 操作执行结果提示。

## 使用示例

### 关闭指定 TUN 游戏加速代理

```json
{
  "tag": "NetworkClose",
  "socket": "poe_accelerator"
}
```

### 一键清理所有网络服务句柄

```json
{
  "tag": "NetworkClose",
  "socket": "all"
}
```