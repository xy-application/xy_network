# TUN游戏加速代理 (TunProxy)

启动高性能 TUN 虚拟网卡游戏加速与分流代理服务，支持 UDP Full-Cone、进程精准反查与物理网卡接口强绑定。

## 平台及权限要求

* **操作系统支持**:
  * **Windows (x64)**：完整原生支持 Wintun 虚拟网卡驱动与 Win32 进程端口精准反查。
  * **Linux (x86_64 / aarch64)**：完整原生支持 `/dev/net/tun` 虚拟网卡、Netlink 策略路由防环路、`NETLINK_SOCK_DIAG` / `/proc` 进程端口反查及 Wine/Proton `.exe` 进程名匹配。
  * **其他平台 (macOS 等)**：当前暂未支持，非支持平台运行将自动降级为非驱动模式 (`degraded_unsupported_os`)。
* **管理员权限要求**:
  * **必须以管理员 / root / `CAP_NET_ADMIN,CAP_NET_RAW` 权限运行**：创建与配置 TUN 虚拟网卡、策略路由表及物理网卡接口绑定 (`SO_BINDTODEVICE`) 属于操作系统底层网络权限操作。若采用 Linux 文件权能运行，需赋予 `sudo setcap cap_net_admin,cap_net_raw+ep <binary>`。
  * **未提权表现**：若以普通用户权限运行，服务 `driver_status` 将降级为 `"degraded_no_driver"`，工作流执行将显式失败并提示权限不足，无法创建 TUN 设备或捕获流量。
* **进程匹配与生效机制**:
  * **即时生效与无需重启**：拦截基于 Socket 端口实时反查 PID，目标进程在 `TunProxy` 启动前或启动后启动均可即时捕获，无需重启目标应用。
  * **子进程适配规则**：匹配基于实际发起网络通信的可执行文件名。若目标程序由启动器 (Launcher) 派生独立的子进程，需在 `target_processes` 中显式包含子进程可执行文件名（例如 `"Launcher.exe, GameClient.exe"`），或配置 `"*"` 通配符拦截全量流量。

## 运行参数

* **服务句柄标识 (`handle_name`)**
  * 类型: `string`
  * 默认值: `"default_tun_proxy"`
  * 描述: TUN 代理服务唯一句柄标识，供 NetworkClose 联动释放。
* **目标加速进程列表 (`target_processes`)**
  * 类型: `string`
  * 默认值: `"PathOfExile.exe, LastEpoch.exe"`
  * 描述: 需要拦截分流并加速的进程名称列表（英文逗号分割）。
* **出站绑定网卡 IP (`egress_interface`)**
  * 类型: `string`
  * 默认值: `"0.0.0.0"`
  * 描述: 强制绑定走物理出站网卡的 IP 地址（0.0.0.0 为自动）。
* **远端代理服务器 (`proxy_server`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 可选中继代理节点地址 (IP:Port 或 SOCKS5)，为空则直接直连加速。
* **虚拟网卡 MTU (`mtu`)**
  * 类型: `Integer`
  * 默认值: `1400`
  * 描述: TUN 虚拟网卡最大传输单元，建议设为 1400 防止 IP 分片丢包。
* **UDP会话超时时间 (秒) (`timeout_secs`)**
  * 类型: `Integer`
  * 默认值: `120`
  * 描述: UDP Full Cone 会话空闲垃圾回收超时时间。

## 输出

* 类型: `string`
* 描述: TUN 游戏加速代理服务启动运行状态提示（包含服务句柄与分流配置）。

## 与 NetworkClose 联动与生命周期

`TunProxy` 服务在后台异步持续运行，可通过指定 `handle_name` 配合 **`NetworkClose`** 动作实现精准联动控制：

* **停止指定实例**：调用 `NetworkClose` 并将参数 `socket` 设为对应的 `handle_name`（如 `"poe_accelerator"`），即可平滑优雅地停止并释放对应的 TUN 虚拟网卡代理服务。
* **一键全部停止**：将 `NetworkClose` 的 `socket` 设为 `"all"` 或留空，可一次性释放所有 TUN 加速代理、正向代理 (ForwardProxy)、Socket 及 WebSocket 句柄。
* **同名句柄热重启**：再次运行相同的 `handle_name` 时，系统会自动先平滑停止并释放旧实例，再以新配置启动，无需显式手动关闭。

## 使用示例

```json
{
  "tag": "TunProxy",
  "handle_name": "poe_accelerator",
  "target_processes": "PathOfExile.exe, PathOfExileSteam.exe",
  "egress_interface": "192.168.1.100",
  "proxy_server": "",
  "mtu": 1400,
  "timeout_secs": 120
}
```
