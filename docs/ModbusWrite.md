# Modbus 写入 (ModbusWrite)

作为 Modbus Master / Client 向从站写入线圈（FC05/FC15）或保持寄存器（FC06/FC16），支持单值、逗号分隔多值或 JSON 数组输入，以及多数据类型与大小端编码。

## 运行参数

* **连接句柄标识 (`handle_name`)**
  * 类型: `string`
  * 默认值: `"default_modbus"`
  * 描述: 由 `ModbusConnect` 注册的连接句柄名称。
* **从站站号 (`slave_id`)**
  * 类型: `integer`
  * 默认值: `1`
  * 描述: 目标从站单元号（`0–255`）。
* **目标写入区 (`area`)**
  * 类型: `enum`
  * 默认值: `"HoldingRegisters"`
  * 可选值: `HoldingRegisters`, `Coils`
  * 描述: 可写入的 Modbus 存储区（`DiscreteInputs` 与 `InputRegisters` 为只读区）。
* **起始地址 (`address`)**
  * 类型: `integer`
  * 默认值: `0`
  * 描述: 0 基起始寄存器或线圈地址（`0–65535`）。
* **写入数值 (`values`)**
  * 类型: `string`
  * 默认值: `"0"`
  * 描述: 支持单值（如 `100`、`true`、`0x1A2B`）、逗号分隔（如 `1, 2, 3`）或 JSON 数组（如 `[12.5, 34.0]`）。寄存器单次最多写入 123 个字，线圈单次最多写入 1968 位。
* **数据类型 (`data_type`)**
  * 类型: `enum`
  * 默认值: `"U16"`
  * 可选值: `U16`, `I16`, `U32`, `I32`, `F32`, `Bool`
  * 描述: 写入寄存器时的数据编码类型。
* **32位字节序 (`byte_order`)**
  * 类型: `enum`
  * 默认值: `"ABCD"`
  * 可选值: `ABCD`, `CDAB`, `BADC`, `DCBA`
  * 描述: 仅 `U32`/`I32`/`F32` 时生效。
* **强制使用多写功能码 (FC15/FC16) (`force_multiple`)**
  * 类型: `boolean`
  * 默认值: `false`
  * 描述: 设为 `true` 时，即使仅写入单个线圈或单个 16 位寄存器，也强制发送 FC15/FC16（兼容禁用 FC05/FC06 的 PLC/仪表）。

## 输出变量

* `last_modbus_status` (`boolean`): 写入是否成功。
* `modbus_written_count` (`integer`): 实际写入的寄存器字数或线圈数量。

## 使用示例

```json
{
  "tag": "ModbusWrite",
  "handle_name": "plc_main",
  "slave_id": 1,
  "area": "HoldingRegisters",
  "address": 200,
  "values": "[12.5, 25.0]",
  "data_type": "F32",
  "byte_order": "CDAB",
  "force_multiple": false
}
```
