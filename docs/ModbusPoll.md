# Modbus 周期轮询监听 (ModbusPoll)

后台按固定周期轮询 Modbus 从站寄存器或线圈，以 `async_callback` 事件监听器模式驱动子工作流分支。支持“仅数值变化时触发 (`OnChange`)”或“每次轮询均触发 (`Always`)”，适用于视觉检测触发信号（如 PLC 拍照触发位）或实时数据采集。

## 运行参数

* **连接句柄标识 (`handle_name`)**
  * 类型: `string`
  * 默认值: `"default_modbus"`
  * 描述: 已通过 `ModbusConnect` 建立的主站连接句柄。
* **从站站号 (`slave_id`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 目标从站单元号（`0–255`）。
* **寄存器区 (`area`)**
  * 类型: `enum`
  * 默认值: `"HoldingRegisters"`
  * 可选值: `HoldingRegisters`, `InputRegisters`, `Coils`, `DiscreteInputs`
  * 描述: 轮询读取的存储区。
* **起始地址 (`address`)**
  * 类型: `integer`
  * 默认值: `0`
  * 描述: 0 基起始地址。
* **读取数量 (`count`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 每次轮询读取的数值个数。
* **数据类型 (`data_type`)**
  * 类型: `enum`
  * 默认值: `"U16"`
  * 可选值: `U16`, `I16`, `U32`, `I32`, `F32`, `Bool`
  * 描述: 寄存器解码数据类型。
* **32位字节序 (`byte_order`)**
  * 类型: `enum`
  * 默认值: `"ABCD"`
  * 可选值: `ABCD`, `CDAB`, `BADC`, `DCBA`
  * 描述: 32 位数据类型字节序。
* **轮询间隔 (ms) (`interval_ms`)**
  * 类型: `integer`
  * 默认值: `500`
  * 描述: 轮询周期毫秒数（最低 `20` ms）。停止时采用分段可中断休眠，响应延迟不超过 50 ms。
* **回调触发模式 (`trigger_mode`)**
  * 类型: `enum`
  * 默认值: `"OnChange"`
  * 可选值: `OnChange`, `Always`
  * 描述: `OnChange` 仅当数值相比上次发生变化时触发回调；`Always` 每次轮询成功均触发。
* **轮询器句柄标识 (`poller_name`)**
  * 类型: `string`
  * 默认值: `"default_modbus_poll"`
  * 描述: 轮询器唯一标识，后续可通过 `NetworkClose` 传入该句柄或 `all` 停止轮询。

## 执行模式 (Action Mode)

* **`async_callback`（异步事件监听）**: 启动后台轮询线程并立即返回，后续每次满足触发条件时自动异步派发子分支。

## 输出变量（异步回调载荷）

* `last_modbus_status` (`boolean`): 轮询器启动是否成功。
* `modbus_values` (`string`): 触发时的解码数值 JSON 数组。
* `modbus_first_value` (`string`): 触发时的第一个数值。
* `modbus_hex` (`string`): 原始字节十六进制字符串。
* `modbus_poll_count` (`integer`): 累计轮询次数。
* `modbus_slave_id` (`integer`): 目标从站站号。
* `modbus_address` (`integer`): 起始地址。
* `modbus_changed` (`boolean`): 本次值是否发生变化。

## 使用示例

```json
{
  "tag": "ModbusPoll",
  "mode": "async_callback",
  "handle_name": "plc_main",
  "slave_id": 1,
  "area": "Coils",
  "address": 0,
  "count": 1,
  "interval_ms": 100,
  "trigger_mode": "OnChange",
  "poller_name": "trigger_watch"
}
```
