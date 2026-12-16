# Modbus 从站寄存器读写 (ModbusSlaveData)

在 `ModbusSlaveListen` 启动本地从站后，从工作流内部读写本地从站的四区内存表（Coils、DiscreteInputs、HoldingRegisters、InputRegisters），便于将视觉检测结果、状态码或仿真数据写入供外部主站读取，或读取主站写入的最新值。

## 运行参数

* **从站句柄标识 (`slave_name`)**
  * 类型: `string`
  * 默认值: `"default_modbus_slave"`
  * 描述: 由 `ModbusSlaveListen` 启动的从站句柄标识。
* **操作类型 (`operation`)**
  * 类型: `enum`
  * 默认值: `"Write"`
  * 可选值: `Write`, `Read`
  * 描述: `Write` 更新本地从站内存；`Read` 读取本地从站内存。
* **寄存器区 (`area`)**
  * 类型: `enum`
  * 默认值: `"HoldingRegisters"`
  * 可选值: `HoldingRegisters`, `InputRegisters`, `Coils`, `DiscreteInputs`
  * 描述: 目标四区存储区（本地工作流对四区均具备读写权限）。
* **起始地址 (`address`)**
  * 类型: `integer`
  * 默认值: `0`
  * 描述: 0 基起始地址。
* **读取数量 (`count`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 仅 `Read` 操作生效，按目标数据类型计算的读取个数。
* **写入数值 (`values`)**
  * 类型: `string`
  * 默认值: `"0"`
  * 描述: 仅 `Write` 操作生效，支持单值、逗号分隔或 JSON 数组。
* **数据类型 (`data_type`)**
  * 类型: `enum`
  * 默认值: `"U16"`
  * 可选值: `U16`, `I16`, `U32`, `I32`, `F32`, `Bool`
  * 描述: 寄存器编解码类型。
* **32位字节序 (`byte_order`)**
  * 类型: `enum`
  * 默认值: `"ABCD"`
  * 可选值: `ABCD`, `CDAB`, `BADC`, `DCBA`
  * 描述: 32 位数据类型大小端字序。

## 输出变量

* `last_modbus_status` (`boolean`): 读写是否成功。
* `modbus_values` (`string`): 读取或写入后的数值 JSON 数组。
* `modbus_first_value` (`string`): 结果中的第一个数值。

## 使用示例

```json
{
  "tag": "ModbusSlaveData",
  "slave_name": "sim_plc",
  "operation": "Write",
  "area": "InputRegisters",
  "address": 10,
  "values": "[99.5]",
  "data_type": "F32",
  "byte_order": "ABCD"
}
```
