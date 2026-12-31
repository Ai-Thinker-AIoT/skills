# 参数一致性矩阵（两端/两工程对齐用）

> 用于“能发但收不到 / 丢包 / CRC_ERROR / 距离异常”排查。  
> 原则：**先比实际生效值，再比宏定义**。最好两端都打印 `DeviceConfig_DebugPrint()` / 等价 dump。

## 1. 必须一致的 RF/包参数（两端通信）

| 字段 | 参考默认值 | 代码位置（AT基线） | 必须一致 | 常见症状 | 怎么核对 |
|---|---|---|---:|---|---|
| FrequencyBase | `490300000` Hz | `DeviceConfig_Init()` / `RadioInit.FrequencyBase` | 是 | 完全不通、距离差 | `AT+FREQUENCYBASE?` + 代码 dump |
| FrequencyStep | `0` | `RadioInit.FrequencyStep` | 是 | 信道偏移后不通 | dump |
| FrequencyChannelNumber | `0` | `RadioInit.FrequencyChannelNumber` | 是 | 同上 | dump |
| ModulationSelect | `MOD_2FSK` | `RadioInit.ModulationSelect` | 是 | 完全不通 | dump |
| DataRate | `50000` bps | `RadioInit.DataRate` | 是 | 不通/误码高 | `AT+DATARATE?` |
| TxDeviation | `25000` Hz | `RadioInit.TxDeviation` | 是 | 误码/灵敏度差 | dump |
| RxDeviation | `25000` Hz | `RadioInit.RxDeviation` | 是 | 误码/灵敏度差 | dump |
| Preamble type | `PREAMBLE_0101` | `PacketInit.PreambleSeclect` | 是 | 不收包/前导检测失败 | 代码对比 |
| PreambleLength | `4` | `PacketInit.PreambleLength` | 是 | 不稳/不收 | 代码对比 |
| SyncwordLength | `4` | `PacketInit.SyncwordLength` | 是 | 不收包 | 代码对比 |
| SyncwordPattern | `0x2dd42dd4` | `PacketInit.SyncwordPattern` | 是 | 完全不通 | 代码对比 |
| Packet/DataMode | `DATA_MODE_PACKET` | `PacketInit.DataMode` | 是 | 不通 | 代码对比 |
| CRC Mode | `CRC_MODE_16_BIT` | `CrcInit.CrcMode` | 是 | CRC_ERROR/不收 | 代码对比 |
| CRC Poly | `0x90d9` | `CrcInit.CrcPolynomial` | 是 | CRC_ERROR | 代码对比 |
| CRC Seed | `0x0000` | `CrcInit.CrcSeed` | 是 | CRC_ERROR | 代码对比 |
| CRC BitOrder | `CRC_BIT_ORDER_MSB_FIRST` | `CrcInit.CrcBitOrder` | 是 | CRC_ERROR | 代码对比 |
| CRC ByteSwap | `CRC_BYTE_MSB_FIRST` | `CrcInit.CrcByteSwap` | 是 | CRC_ERROR | 代码对比 |
| CRC Range | `CRC_RANGE_WHOLE_PAYLOAD` | `CrcInit.CrcRange` | 是 | CRC_ERROR | 代码对比 |
| PayloadLength (固定长场景) | `37` (`nPayloadLength`) | `at_command_firmware.c` / Enter_Tx/Rx | 是 | 不收/尾包错/CRC错 | 代码+抓包长度 |
| Whitening/Manchester/FEC | 默认 `WHITENING_DISABLE` / `MANCHESTER_* DISABLE` / `FEC_HAMING_DISABLE` | `PacketInit` | 是 | 完全不通 | 代码对比 |

## 2. 必须与板卡/模式匹配的参数（不一定两端相同，但必须正确）

| 字段 | 参考 | 影响 | 核对点 |
|---|---|---|---|
| PowerSelect | P版代码默认 `POWER_DCDC_0402`；SG01默认 `POWER_LDO_0402` | 功率、DCDC状态、可用功率档 | `AT+POWERSELECT?` + 代码 + 实测 |
| Power | P版代码默认 `POWER_N5dBm`；SG01默认 `POWER_20dBm` | 发射功率 | `AT+POWERDBM?`（注意P版偏移） |
| rf_mode | `1=RX,2=TX,3=TX+ACK,4=RX+ACK` | 收发方向/ACK行为 | `AT+RFMODE?` |
| tx_mode | `0/1/2` | 发包触发方式 | `AT+TXMODE?` |
| tx_period | `50ms` | 发包节奏 | `AT+TXPERIOD?` |
| GC1131 模式（P版） | TX=TRANSMIT, RX=RECEIVE, Sleep=SHUTDOWN | 功率/距离/接收 | 代码里 `PAN312x_GC1131_Set_Mode` 调用点 |
| nRST 引脚 | 以实际编译宏为准 | FWID/复位失败 | `PAN312x_Hal.c` 宏 + 原理图 |
| DIO8 引脚/EXTI | PB1 上升沿（STM32参考） | IRQ 不触发 | HAL + EXTI/NVIC |
| SPI Mode | Mode0, 8bit, MSB first | FWID 不通 | SPI 初始化代码 |

## 3. P 版功率口径（高频误判）

| 场景 | 实际含义 |
|---|---|
| `DeviceConfig_Init()` 里 `Power=N5dBm` | 芯片侧设定值（代码默认） |
| `AT+POWERDBM?` 回显 | P 版代码按 `chip_dbm + POWER_OFFSET(27)` 回显 |
| `AT+POWERDBM=<x>` 输入 | P 版代码按 `x - POWER_OFFSET` 下发到芯片 |
| 频谱仪看到的功率 | 真实空口/前端输出（受 GC1131 模式、匹配、供电、天线影响） |

**结论**：P 版不能用 `AT+POWERDBM` 数值证明 PA 已工作；必须同时满足 GC1131=TRANSMIT + 频谱仪实测。

## 4. Deviation 规则（参考实现）

`AT+DATARATE` 设置时的逻辑（P 版 AT）：
- `DataRate >= 20000`：`TxDeviation = RxDeviation = DataRate / 2`
- `DataRate < 20000`：`TxDeviation = RxDeviation = 10000`

若客户绕过 AT 直接改 `DataRate` 但没改 Deviation，是常见误码根因。

## 5. 快速对比清单（给现场/FAE）

```text
[两端都要一样]
FreqBase / Step / Channel
Modulation
DataRate
TxDeviation / RxDeviation
Preamble type+len
SyncWord len+pattern
Packet/DataMode + payload length
CRC mode/poly/seed/range/bitorder/byteswap
Whitening/Manchester/FEC

[各自正确但不必相同]
rf_mode (一发一收)
tx_mode
PowerSelect/Power (同型号建议先一致)
GC1131 mode (P版随TX/RX切换)
nRST/DIO8 引脚 (按各自板卡)

[必须实测]
FWID
TX_DONE/RX_DONE
CRC_ERROR count
RSSI
P版频谱仪功率
```
