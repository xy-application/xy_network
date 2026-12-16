# Modbus 读取 (ModbusRead)

作为 Modbus Master / Client 从指定从站读取线圈、离散输入、保持寄存器或输入寄存器（FC01–FC04），支持 `U16`/`I16`/`U32`/`I32`/`F32`/`Bool` 解码及 4 种 32 位大小端字节序。

## 运行参数

* **连接句柄标识 (`handle_name`)**
  * 类型: `string`
  * 默认值: `"default_modbus"`
  * 描述: 由 `ModbusConnect` 注册的连接句柄名称。
* **从站站号 (`slave_id`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 目标从站单元号（Unit ID / Slave ID，范围 `0–255`，常用 `1–247` 或 TCP 默认 `255`）。
* **寄存器区 (`area`)**
  * 类型: `enum`
  * 默认值: `"HoldingRegisters"`
  * 可选值: `HoldingRegisters` (FC03), `InputRegisters` (FC04), `Coils` (FC01), `DiscreteInputs` (FC02)
  * 描述: 目标读取的 Modbus 存储区。
* **起始地址 (`address`)**
  * 类型: `integer`
  * 默认值: `0`
  * 描述: 0 基起始寄存器或线圈地址（`0–65535`）。
* **读取数量 (`count`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 按目标数据类型计算的读取数值个数（寄存器单次上限 125 个字，32 位类型单次最多 62 个值；线圈单次上限 2000 位）。
* **数据类型 (`data_type`)**
  * 类型: `enum`
  * 默认值: `"U16"`
  * 可选值: `U16`, `I16`, `U32`, `I32`, `F32`, `Bool`
  * 描述: 寄存器区的解码数据类型（位区 `Coils`/`DiscreteInputs` 自动解码为布尔数组）。
* **32位字节序 (`byte_order`)**
  * 类型: `enum`
  * 默认值: `"ABCD"`
  * 可选值: `ABCD`, `CDAB`, `BADC`, `DCBA`
  * 描述: 仅在 `U32`/`I32`/`F32` 时生效，用于适配不同品牌 PLC 的高低字与字节顺序。

## 输出变量

* `last_modbus_status` (`boolean`): 读取是否成功。
* `modbus_values` (`string`): 解码后的结果数组 JSON 字符串（如 `[12.5, 25.0]`）。
* `modbus_first_value` (`string`): 读取结果中的第一个数值字符串，便于单值直接引用。
* `modbus_hex` (`string`): 完整原始 Modbus 响应帧（含 TCP MBAP 头或 RTU 站号/功能码/CRC）的十六进制表示。

## 使用示例

```json
{
  "tag": "ModbusRead",
  "handle_name": "plc_main",
  "slave_id": 1,
  "area": "HoldingRegisters",
  "address": 100,
  "count": 2,
  "data_type": "F32",
  "byte_order": "CDAB"
}
```
