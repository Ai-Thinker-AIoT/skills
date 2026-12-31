# PAN312x 驱动关键 API 与初始化顺序

> 基于 `Ai-SG01-P/STM32F103C8T6-AT-Command` 参考实现（SG01 版同构，差异主要在 GC1131/引脚）。客户移植时按此顺序核对。

## 1. 推荐初始化顺序（STM32 AT 参考）

来源：`Core/Src/at_command_firmware.c` 的 `main()`

```c
bsp_Init();                 // HAL/时钟/UART/LED/Timer/Flash
AT_Command_Init();

DeviceConfig_Load(&device_config);  // 或 Init 默认值

PAN312x_Fsk_Init();         // IO + SPI + Reset + RegMap + RC校准
PAN312x_Get_FwId(&fwid);    // 可选：确认 SPI 通信正常
PAN312x_RadioInit(&device_config.RadioInit);
PAN312x_PktInit(&PacketInit);
PAN312x_CrcInit(&CrcInit);
PAN312x_System_Ctrl(SYS_CTRL_AUTO_CLEAR_STATUS);
PAN312x_Irq_Clear_AllStatus();

bsp_StartAutoTimer(0, 1000);
DIO8_EnableInterrupt();
Init_PAN312x_Gpio_Mode();   // 按需
bsp_InitGC1131();           // 仅 P 版：放在 PAN312x 初始化之后

Set_PAN312x_RF_Mode_Config(); // 配 IRQ + 进入 RX/TX + 切 GC1131 模式
```

**常见错序：**
- 先 `RadioInit` 再 `Fsk_Init/Reset`：寄存器状态不可靠。
- 忘记 `PktInit/CrcInit`：两端包格式/CRC 不一致或用到脏默认值。
- P 版忘记 `bsp_InitGC1131()` 或忘记按模式切 GC1131。
- 先开中断后清 IRQ 状态：可能吃到上电残留中断。

## 2. `PAN312x_Fsk_Init()` 内部做了什么

来源：`PAN312x/PAN312x_Driver.c`

1. `PAN312x_InitIo()` -> DIO8 输入/EXTI
2. `PAN312x_SPI_Init()`
3. `PAN312x_Reset()`：nRST 拉低 20ms，拉高 20ms（参考实现）
4. （可选）3-wire SPI 使能
5. TCXO GPIO 控制（如启用）
6. `PAN312x_Trigger()`
7. `PAN312x_RegMap_Init()`：写一组推荐寄存器值
8. `PAN312x_RC_Calibration()`

**排查点：** 客户若自己写初始化，缺 `RegMap_Init` 或 `RC_Calibration` 会导致性能/稳定性问题。

## 3. 射频参数结构

来源：`Core/Src/at_command_firmware.c`

```c
/* SG01 STM32F103C8T6-AT-Command DeviceConfig_Init() 实际默认值 */
PAN312xRadioInit RadioInit_SG01 = {
    490300000,      // FrequencyBase (Hz)
    0,              // FrequencyStep
    0,              // FrequencyChannelNumber
    MOD_2FSK,       // ModulationSelect
    50000,          // DataRate (bps)
    25000,          // TxDeviation (Hz)
    25000,          // RxDeviation (Hz)
    POWER_LDO_0402, // PowerSelect (SG01 AT 默认)
    POWER_20dBm,    // Power
};

/* SG01-P STM32F103C8T6-AT-Command DeviceConfig_Init() 实际默认值（注意与 README 文字不一致，见 known-issues KI-007） */
PAN312xRadioInit RadioInit_SG01P = {
    490300000,      // FrequencyBase
    0,              // FrequencyStep
    0,              // FrequencyChannelNumber
    MOD_2FSK,       // ModulationSelect
    50000,          // DataRate
    25000,          // TxDeviation
    25000,          // RxDeviation
    POWER_DCDC_0402,// PowerSelect (P版代码实际默认)
    POWER_N5dBm,    // Power (P版代码实际默认；AT POWERDBM 显示会 +27dB 偏移)
};
```

**约束：**
- `DataRate >= 20000` 时参考逻辑：`RxDeviation = TxDeviation = DataRate/2`。
- 频段/功率表分段：420-445 / 470-510 / 863-870 / 902-928 MHz（见 `PAN312x_Driver.c` 功率表）。
- DCDC 模式功率上限低于 LDO（驱动内有 DCDC/LDO 两套表）；P 版 AT 层有额外 `POWER_OFFSET` 上报。

## 4. 收发模式配置（参考 `Set_PAN312x_RF_Mode_Config()`）

### RF mode 1：普通接收
- 关/开 DCDC（按 `dcdc_enable`）
- `PAN312x_Set_RxPacket_Config(RxFixedPackedCrcEnable)`
- IRQ：使能 RX_DONE / RX_CRC_ERROR / WAKEUP；关闭 TX_DONE / ACK_TIMEOUT
- `PAN312x_Set_RxTimeOut(400000)`（400ms）
- ExitState：Timeout/Invalid/Valid -> RX（持续接收）
- `PAN312x_Enter_Rx(0, START_COND_ENABLE_TIMEOUT, nPayloadLength)`（或不带 timeout）
- P 版：`GC1131_MODE_RECEIVE`

### RF mode 2：普通发送
- 配 DCDC
- `PAN312x_Set_TxPacket_Config(TxFixedPackedCrcEnable)`
- IRQ：使能 TX_DONE / WAKEUP；关闭 RX_DONE / ACK_TIMEOUT
- P 版：`GC1131_MODE_TRANSMIT`

### RF mode 3：发送+ACK
- 配 AckTimeout(400000)、AckTimeout ExitState=READY
- IRQ：使能 TX_DONE / ACK_TIMEOUT / WAKEUP
- 发包用 `PAN312x_Enter_Tx(0, START_COND_ENABLE_ACK, nPayloadLength)`

### RF mode 4：接收+ACK
- 配 AckTxDelay2、RX 包配置
- IRQ：使能 RX_DONE / RX_CRC_ERROR / WAKEUP
- `PAN312x_Enter_Rx(0, START_COND_ENABLE_ACK, nPayloadLength)`

## 5. 发包/收包关键调用

### 发送
```c
DIO8_EnableInterrupt();
PAN312x_Flush_TxFifo();
PAN312x_Reset_Modem();
PAN312x_Write_Fifo((uint8_t *)vectTxBuffer, nPayloadLength);
PAN312x_Enter_Tx(0, 0 /*或 START_COND_ENABLE_ACK*/, nPayloadLength);

/* 必须增加超时保护，避免 IRQ 异常时卡死 */
uint32_t t0 = HAL_GetTick(); /* 按平台替换计时来源 */
while (!xTxDoneFlag) {
    if ((HAL_GetTick() - t0) > 500) {
        /* 记录超时并恢复：Reset_Modem/重配模式/错误计数 */
        break;
    }
}
xTxDoneFlag = S_RESET;
```

### 接收（IRQ 回调置位后）
```c
rssi_value = PAN312x_GetRSSI();
cRxData = PAN312x_Get_RxLengthInPacket();
PAN312x_Read_Fifo(vectRxBuffer, cRxData);
PAN312x_Irq_Clear_RxDone_Status();
// 业务校验 payload/CRC/序号
```

**排查点：**
- `Write_Fifo` 长度必须与接收端期望一致（固定包长模式尤其敏感）。
- 发送前 `Flush_TxFifo()` + `Reset_Modem()` 是参考实现的稳妥做法。
- RX 完成后要清标志；CRC error 有独立清除。
- 长时间 `while(!xTxDoneFlag)` 无超时会卡死主循环/任务。

## 6. IRQ 处理

来源：`at_command_firmware.c` `HAL_GPIO_EXTI_Callback()`

```c
if (DIO8_GetState() == GPIO_PIN_SET) {
    PAN312x_Irq_Get_Status(&xIrqStatus);
    if (xIrqStatus.IRQ_STATUS0_F.IRQ_TX_DONE) { xTxDoneFlag = S_SET; }
    if (rf_mode == 3 && IRQ_ACK_TIMEOUT) { xTxDoneFlag = S_SET; xAckTimeoutFlag = S_SET; }
    if (IRQ_RX_DONE) { xRxDoneFlag = S_SET; }
    if (IRQ_RX_CRC_ERROR) { xRxDoneFlag = S_SET; PAN312x_Irq_Clear_RxCrcError_Status(); }
    if (IRQ_WAKEUP) { wakeup_flag = true; ... }
}
```

**排查点：**
- 只判断 GPIO 电平不读 IRQ 状态：无法区分中断源，也可能不清内部状态。
- CRC error 也会置 RX 标志但 payload 不可信；必须区分处理。
- ACK 模式下超时要同时给上层可见结果（参考实现置 `xAckTimeoutFlag`）。

## 7. 睡眠/唤醒

### 进入睡眠（参考 AT_Sleep_Mode）
1. 拒绝在非 WAKE_UP_READY 状态重复进睡眠。
2. 如 DCDC 开启则 `PAN312x_DCDC_Disable()`。
3. P 版：`GC1131_MODE_SHUTDOWN`。
4. `PAN312x_Enter_Sleep(SLEEP_MODE/DEEP_SLEEP_MODE, WAKE_UP_STATE_READY)`。
5. `bsp_DelayUS(120)`。
6. `PAN312x_ClkRcl_Disable()`。
7. `PAN312x_Set_AllGPIO_Analog()`（降漏电）。

### 唤醒（参考 AT_Wake_Up + 主循环 wakeup_flag 处理）
1. `PAN312x_SPI_Init()` + `PAN312x_DIO8_INPUT()` + `DIO8_EnableInterrupt()`。
2. delay 120us，读 `R003` 判断是否仍在 sleep/deepsleep。
3. 若是：`PAN312x_ClkRcl_Enable()` + `PAN312x_WakeUp_BySpi()`。
4. DeepSleep 唤醒后：全量重初始化（Fsk/Radio/Pkt/Crc/SystemCtrl/IRQ clear）+ `bsp_InitGC1131()` + `Set_PAN312x_RF_Mode_Config()`。
5. 清 `sleep_mode = WAKE_UP_READY`，清 `wakeup_flag`。

## 8. 版本/配置存储

- `DeviceConfig` 包含 RadioInit + tx_mode/rf_mode/tx_period/crc。
- Flash 地址：`0x0800FC00`，大小 `sizeof(DeviceConfig)`。
- 加载失败或 CRC 无效时回默认并保存。
- 改变结构体字段会导致旧配置 CRC 不匹配（预期行为，应回默认）。

## 9. 快速对照命令（给 agent 用）

```bash
# 看初始化顺序
grep -n "PAN312x_Fsk_Init\|PAN312x_RadioInit\|PAN312x_PktInit\|PAN312x_CrcInit\|Set_PAN312x_RF_Mode_Config" Ai-SG01-P/STM32F103C8T6-AT-Command/Core/Src/at_command_firmware.c

# 看 GC1131 切换点
grep -n "GC1131_MODE_" Ai-SG01-P/STM32F103C8T6-AT-Command/Core/Src/at_command_firmware.c Ai-SG01-P/STM32F103C8T6-AT-Command/BSP/src/bsp_gc1131.c

# 看收发入口
grep -n "Enter_Tx\|Enter_Rx\|Write_Fifo\|Read_Fifo\|IRQ_TX_DONE\|IRQ_RX_DONE" Ai-SG01-P/STM32F103C8T6-AT-Command/Core/Src/at_command_firmware.c
```
