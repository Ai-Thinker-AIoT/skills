# PAN312x API 速查（排障/移植用）

> 来源：`Ai-SG01-P/STM32F103C8T6-AT-Command/PAN312x/PAN312x_Driver.h/.c`、`Core/Src/at_command_firmware.c`。以源码为准；本文只收排障高频项。

## 1. 关键常量 / 默认值

| 项目 | 值 | 证据 |
|---|---|---|
| FWID | `0x0003` (`FIRMWARE_ID`) | `PAN312x_Driver.h` |
| P 版功率上报偏移 | `POWER_OFFSET=27` dB | `Ai-SG01-P/.../at_command_firmware.c` |
| 配置 Flash 地址 | `0x0800FC00` | `at_command_firmware.c` |
| 配置大小 | `sizeof(DeviceConfig)` | `at_command_firmware.c` |
| 默认频率 | `490300000` Hz | `DeviceConfig_Init()` |
| 默认调制 | `MOD_2FSK` | `DeviceConfig_Init()` |
| 默认速率 | `50000` bps | `DeviceConfig_Init()` |
| 默认频偏 | TX/RX `25000` Hz | `DeviceConfig_Init()` |
| 默认 P 版功率（代码实际） | `POWER_DCDC_0402` + `POWER_N5dBm`（**README 写 LDO+20dBm，冲突 KI-007**） | `DeviceConfig_Init()` |
| 默认 SG01 功率 | `POWER_LDO_0402` + `POWER_20dBm` | `DeviceConfig_Init()` |
| 默认 tx_mode/rf_mode | `2 / 2` | `DeviceConfig_Init()` |
| 默认 tx_period | `50` ms | `DeviceConfig_Init()` |
| 默认 payload 长度 | `nPayloadLength = 37` | `at_command_firmware.c` |
| SyncWord | `0x2dd42dd4`，长度 4 | `PacketInit` |
| Preamble | `PREAMBLE_0101`，长度 4 | `PacketInit` |
| CRC | `CRC_MODE_16_BIT, poly 0x90d9, seed 0x0000, MSB/MSB, CRC_RANGE_WHOLE_PAYLOAD` | `CrcInit` |
| Sleep 唤醒状态 | `WAKE_UP_READY = -1` | `at_command_firmware.c` |

## 2. 模式语义（参考 AT 固件）

| rf_mode | 含义 | 进入函数/状态 |
|---:|---|---|
| 1 | 普通接收 RX | `Set_PAN312x_RF_Mode_Config()` -> `PAN312x_Enter_Rx(...timeout...)`, GC1131 RECEIVE |
| 2 | 普通发送 TX | TX 配置，GC1131 TRANSMIT，业务触发发送 |
| 3 | TX + ACK | 使能 `IRQ_ACK_TIMEOUT`，`Enter_Tx(...START_COND_ENABLE_ACK...)` |
| 4 | RX + ACK | `Enter_Rx(...START_COND_ENABLE_ACK...)`，GC1131 RECEIVE |

| tx_mode | 含义 |
|---:|---|
| 0 | 连续发送（按定时器） |
| 1 | 发送 1000 包计数测试 |
| 2 | 按按键/触发发送一次（默认） |

## 3. 初始化/控制 API

| API | 用途 | 排障要点 |
|---|---|---|
| `PAN312x_Fsk_Init()` | IO+SPI+Reset+RegMap+RC 校准 | 必须在 RadioInit 前；内部会 reset |
| `PAN312x_Get_FwId(uint16_t*)` | 读 FWID | 第一探针；失败先查 SPI/CSN/nRST/电源 |
| `PAN312x_RadioInit(PAN312xRadioInit*)` | 频率/调制/速率/偏差/功率 | 参数变更后需重新生效到模式 |
| `PAN312x_PktInit(PAN321xPacketInit*)` | 前导/同步字/包模式 | 两端必须一致 |
| `PAN312x_CrcInit(PAN312xCrcInit*)` | CRC | 两端必须一致 |
| `PAN312x_System_Ctrl(SYS_CTRL_AUTO_CLEAR_STATUS)` | 状态自动清理 | 参考实现上电后调用 |
| `PAN312x_Irq_Clear_AllStatus()` | 清 IRQ | 开中断前清残留 |
| `PAN312x_Set_RxPacket_Config(...)` / `PAN312x_Set_TxPacket_Config(...)` | 包配置 | 与固定长/CRC 配置匹配 |
| `PAN312x_GpioIrq_Config(mask, ENABLE/DISABLE)` | IRQ 使能 | 不使能就不会有 DONE 标志 |
| `PAN312x_Enter_Rx(ch, cond, len)` | 进入 RX | 固定长时 len 要对；持续收听看 ExitState |
| `PAN312x_Enter_Tx(ch, cond, len)` | 进入 TX | ACK 模式 cond 用 `START_COND_ENABLE_ACK` |
| `PAN312x_Enter_Ready()` | 进入 Ready | 切模式前常用 |
| `PAN312x_Reset_Modem()` | 复位 modem 状态机 | 参考 TX 前调用 |

## 4. FIFO / 接收

| API | 用途 | 排障要点 |
|---|---|---|
| `PAN312x_Write_Fifo(buf, len)` | 写 TX FIFO | len 与接收端期望一致 |
| `PAN312x_Read_Fifo(buf, len)` | 读 RX FIFO | len 用实际包长 |
| `PAN312x_Flush_TxFifo()` | 清 TX FIFO | 参考每次发包前调用 |
| `PAN312x_Flush_RxFifo()` | 清 RX FIFO | 异常恢复时可用 |
| `PAN312x_Get_RxLengthInPacket()` | 包内长度 | RX_DONE 后读取 |
| `PAN312x_Get_RxLengthInFifo()` | FIFO 长度 | 调试用 |
| `PAN312x_GetRSSI()` | RSSI | 收包后记录，定位链路余量 |

## 5. IRQ

### 关键 IRQ 位（`PAN312xIrqs`）
- `IRQ_STATUS0_F.IRQ_TX_DONE`
- `IRQ_STATUS0_F.IRQ_RX_DONE`
- `IRQ_STATUS0_F.IRQ_RX_CRC_ERROR`
- `IRQ_STATUS1_F.IRQ_WAKEUP`
- `IRQ_STATUS1_F.IRQ_ACK_TIMEOUT`

### 关键 IRQ mask
- `IRQ_MASK_TX_DONE`
- `IRQ_MASK_RX_DONE`
- `IRQ_MASK_RX_CRC_ERROR`
- `IRQ_MASK_ACK_TIMEOUT`
- `IRQ_MASK_WAKEUP`（按头文件实际定义）

### 处理规则
```c
if (DIO8_GetState() == GPIO_PIN_SET) {
    PAN312x_Irq_Get_Status(&xIrqStatus);
    if (xIrqStatus.IRQ_STATUS0_F.IRQ_TX_DONE) { xTxDoneFlag = S_SET; }
    if (rf_mode == 3 && xIrqStatus.IRQ_STATUS1_F.IRQ_ACK_TIMEOUT) { xTxDoneFlag = S_SET; xAckTimeoutFlag = S_SET; }
    if (xIrqStatus.IRQ_STATUS0_F.IRQ_RX_DONE) { xRxDoneFlag = S_SET; }
    if (xIrqStatus.IRQ_STATUS0_F.IRQ_RX_CRC_ERROR) { xRxDoneFlag = S_SET; PAN312x_Irq_Clear_RxCrcError_Status(); }
    if (xIrqStatus.IRQ_STATUS1_F.IRQ_WAKEUP) { wakeup_flag = true; ... }
}
```

禁止只看 GPIO 不读 IRQ 状态；禁止把 CRC_ERROR 当有效包。

## 6. 电源/睡眠

| API | 用途 |
|---|---|
| `PAN312x_DCDC_Enable/Disable()` | DCDC 控制 |
| `PAN312x_Enter_Sleep(mode, wake_state)` | 进入 SLEEP/DEEP_SLEEP |
| `PAN312x_WakeUp_BySpi()` | SPI 唤醒 |
| `PAN312x_ClkRcl_Enable/Disable()` | RC 时钟控制 |
| `PAN312x_Set_AllGPIO_Analog()` | 睡眠前降漏电 |

DeepSleep 唤醒后必须全量重初始化 RF（见 `code-recipes.md`）。

## 7. GC1131（仅 Ai-SG01-P）

| API/调用 | 用途 |
|---|---|
| `bsp_InitGC1131()` | 初始化 CPS/CSD/CTX |
| `PAN312x_GC1131_Set_Mode(GC1131_MODE_xxx)` | 按 RF 状态切前端 |

模式：`SHUTDOWN / RECEIVE / TRANSMIT_BYPASS / TRANSMIT`。
