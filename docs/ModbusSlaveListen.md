# Modbus 从站服务监听 (ModbusSlaveListen)

启动本地 Modbus Server / Slave 从站监听服务（支持 Modbus TCP 与 RTU 串口），内置四区寄存器内存表（Coils、DiscreteInputs、HoldingRegisters、InputRegisters），自动响应外部主站的 FC01–FC06 / FC15 / FC16 请求，并在外部主站写入线圈或保持寄存器时以 `async_callback` 模式触发子工作流分支。

## 运行参数

* **传输方式 (`transport`)**
  * 类型: `enum`
  * 默认值: `"TCP"`
  * 可选值: `TCP`, `RTU`
  * 描述: 从站监听传输方式。
* **监听地址或串口名 (`bind_or_port`)**
  * 类型: `string`
  * 默认值: `"0.0.0.0:502"`
  * 描述: TCP 模式下填写本地绑定地址与端口（如 `0.0.0.0:502` 或 `127.0.0.1:5020`）；RTU 模式下填写串口设备名（如 `COM4`、`/dev/ttyUSB1`）。
* **从站站号 (`unit_id`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 本从站响应的 Unit ID；设为 `0` 时响应所有站号请求。
* **每区寄存器容量 (`register_size`)**
  * 类型: `integer`
  * 默认值: `1000`
  * 描述: 底层基于 `rmodbus::ModbusStorageFull`，每区固定提供 `10000` 容量（保留该配置项用于兼容范围 `16–10000`）。
* **波特率 (`baud_rate`)**
  * 类型: `integer`
  * 默认值: `9600`
  * 描述: 仅 `RTU` 模式生效，串口波特率。
* **校验位 (`parity`)**
  * 类型: `enum`
  * 默认值: `"None"`
  * 可选值: `None`, `Odd`, `Even`
  * 描述: 仅 `RTU` 模式生效，串口奇偶校验。
* **从站句柄标识 (`slave_name`)**
  * 类型: `string`
  * 默认值: `"default_modbus_slave"`
  * 描述: 从站实例标识，供 `ModbusSlaveData` 读写本地寄存器以及 `NetworkClose` 停止服务。

## 执行模式 (Action Mode)

* **`async_callback`（异步事件监听）**: 启动后台监听服务；当外部主站执行 FC05/FC06/FC15/FC16 写入时自动触发子分支处理。

## 输出变量（主站写入事件载荷）

* `last_modbus_status` (`boolean`): 从站服务启动是否成功。
* `modbus_event` (`string`): 事件类型（固定为 `"write"`）。
* `modbus_function_code` (`integer`): 主站使用的功能码（`5`/`6`/`15`/`16`）。
* `modbus_area` (`string`): 被写入的区域（`"Coils"` 或 `"HoldingRegisters"`）。
* `modbus_slave_id` (`integer`): 请求中的从站站号。
* `modbus_address` (`integer`): 写入起始地址。
* `modbus_count` (`integer`): 写入的线圈或寄存器数量。
* `modbus_values` (`string`): 主站写入的数值 JSON 数组。
* `modbus_sender_ip` (`string`): 外部主站的来源 IP:Port 或串口名。

## 使用示例

```json
{
  "tag": "ModbusSlaveListen",
  "mode": "async_callback",
  "transport": "TCP",
  "bind_or_port": "0.0.0.0:5020",
  "unit_id": 1,
  "register_size": 1000,
  "slave_name": "sim_plc"
}
```
