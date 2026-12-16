# Modbus 主站连接 (ModbusConnect)

建立 Modbus Master / Client 连接（支持 Modbus TCP、RTU 串口与 RTU-over-TCP），并注册到全局连接池供 `ModbusRead`、`ModbusWrite` 与 `ModbusPoll` 复用。遇到底层连接断开时支持透明单次自动重连。

## 运行参数

* **传输方式 (`transport`)**
  * 类型: `enum`
  * 默认值: `"TCP"`
  * 可选值: `TCP`, `RTU`, `RTU_OVER_TCP`
  * 描述: Modbus 底层传输链路类型。`TCP` 为标准 Modbus TCP (MBAP)；`RTU` 为本机串口 RS-485/RS-232；`RTU_OVER_TCP` 为串口服务器透传模式。
* **主机地址或串口名 (`host_or_port`)**
  * 类型: `string`
  * 默认值: `"127.0.0.1"`
  * 描述: TCP/RTU_OVER_TCP 模式下填写目标 PLC 或网关的 IP/域名（支持 `IP:Port` 形式）；RTU 模式下填写串口设备名（如 `COM3`、`/dev/ttyUSB0`）。
* **TCP 端口号 (`tcp_port`)**
  * 类型: `integer`
  * 默认值: `502`
  * 描述: `TCP` 或 `RTU_OVER_TCP` 模式的网络端口号（当 `host_or_port` 未包含端口时生效）。
* **波特率 (`baud_rate`)**
  * 类型: `integer`
  * 默认值: `9600`
  * 描述: 仅 `RTU` 模式生效，串口通信波特率（常用 `9600`、`19200`、`38400`、`115200`）。
* **数据位 (`data_bits`)**
  * 类型: `integer`
  * 默认值: `8`
  * 描述: 仅 `RTU` 模式生效，串口数据位（`7` 或 `8`）。
* **校验位 (`parity`)**
  * 类型: `enum`
  * 默认值: `"None"`
  * 可选值: `None`, `Odd`, `Even`
  * 描述: 仅 `RTU` 模式生效，串口奇偶校验方式。
* **停止位 (`stop_bits`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 仅 `RTU` 模式生效，串口停止位（`1` 或 `2`）。
* **连接句柄标识 (`handle_name`)**
  * 类型: `string`
  * 默认值: `"default_modbus"`
  * 描述: 注册到全局连接池的唯一句柄名称，可通过 `NetworkClose` 释放。
* **超时时间 (ms) (`timeout_ms`)**
  * 类型: `integer`
  * 默认值: `3000`
  * 描述: 建连与单次请求读写超时毫秒数（最低 `100` ms）。

## 输出变量

* `last_modbus_status` (`boolean`): 连接是否成功。
* `modbus_handle` (`string`): 实际注册的连接池句柄名称。
* `modbus_endpoint` (`string`): 实际连接的端点地址或串口路径。

## 使用示例

```json
{
  "tag": "ModbusConnect",
  "transport": "TCP",
  "host_or_port": "192.168.1.100",
  "tcp_port": 502,
  "handle_name": "plc_main",
  "timeout_ms": 3000
}
```
