# 代码配方（从参考实现抽取）

> 用于“对照客户代码”。以下片段是关键模式，不是可直接跨平台编译的完整工程。

## 1. 推荐初始化（STM32 P 版 AT）

```c
bsp_Init();
AT_Command_Init();
DeviceConfig_Load(&device_config);   // 失败则 Init + Save

PAN312x_Fsk_Init();
PAN312x_Get_FwId(&fwid);

PAN312x_RadioInit(&device_config.RadioInit);
PAN312x_PktInit(&PacketInit);
PAN312x_CrcInit(&CrcInit);
PAN312x_System_Ctrl(SYS_CTRL_AUTO_CLEAR_STATUS);
PAN312x_Irq_Clear_AllStatus();

DIO8_EnableInterrupt();
Init_PAN312x_Gpio_Mode();
bsp_InitGC1131();                    // 仅 P 版
Set_PAN312x_RF_Mode_Config();
```

## 2. 模式切换（核心）

```c
static void Set_PAN312x_RF_Mode_Config(void)
{
    if (device_config.rf_mode == 1) {          // RX
        // DCDC on/off
        PAN312x_Set_RxPacket_Config(RxFixedPackedCrcEnable);
        PAN312x_GpioIrq_Config((PAN312xIrqList)(IRQ_MASK_TX_DONE | IRQ_MASK_ACK_TIMEOUT), S_DISABLE);
        PAN312x_GpioIrq_Config((PAN312xIrqList)(IRQ_MASK_RX_DONE | IRQ_MASK_RX_CRC_ERROR | IRQ_MASK_WAKEUP), S_ENABLE);
        PAN312x_Set_RxTimeOut(400000);
        PAN312x_Set_RxTimeout_ExitState(STATE_RX);
        PAN312x_Set_RxInvalid_ExitState(STATE_RX);
        PAN312x_Set_RxValid_ExitState(STATE_RX);
        PAN312x_Enter_Rx(0, START_COND_ENABLE_TIMEOUT, nPayloadLength);
        PAN312x_GC1131_Set_Mode(GC1131_MODE_RECEIVE);   // P 版
    } else if (device_config.rf_mode == 2) {   // TX
        PAN312x_Set_TxPacket_Config(TxFixedPackedCrcEnable);
        PAN312x_GpioIrq_Config((PAN312xIrqList)(IRQ_MASK_TX_DONE | IRQ_MASK_WAKEUP), S_ENABLE);
        PAN312x_GpioIrq_Config((PAN312xIrqList)(IRQ_MASK_RX_DONE | IRQ_MASK_ACK_TIMEOUT), S_DISABLE);
        PAN312x_GC1131_Set_Mode(GC1131_MODE_TRANSMIT);  // P 版
    }
    // rf_mode 3/4: ACK 模式见 at_command_firmware.c
}
```

## 3. TX 发送（最小可靠路径）

```c
xTxDoneFlag = S_RESET;
DIO8_EnableInterrupt();
PAN312x_Flush_TxFifo();
PAN312x_Reset_Modem();
PAN312x_Write_Fifo((uint8_t *)vectTxBuffer, nPayloadLength);

if (device_config.rf_mode == 3) {
    PAN312x_Enter_Tx(0, START_COND_ENABLE_ACK, nPayloadLength);
} else {
    PAN312x_Enter_Tx(0, 0, nPayloadLength);
}

/* 参考实现为忙等；客户项目必须增加超时保护，避免主循环卡死 */
uint32_t t0 = HAL_GetTick(); /* 按平台替换计时来源：HAL_GetTick / bsp 定时器 / 软件计数 */
while (!xTxDoneFlag) {
    if ((HAL_GetTick() - t0) > 500) {
        /* 记录超时并执行恢复：Reset_Modem/重配模式/错误计数 */
        break;
    }
}

xTxDoneFlag = S_RESET;
if (!xAckTimeoutFlag) {
    tx_cnt++;
} else {
    xAckTimeoutFlag = S_RESET;
    rx_error_cnt++;
}
```

## 4. RX 接收（IRQ 置位后）

```c
if (xRxDoneFlag) {
    xRxDoneFlag = S_RESET;
    rssi_value = PAN312x_GetRSSI();
    cRxData = PAN312x_Get_RxLengthInPacket();
    PAN312x_Read_Fifo(vectRxBuffer, cRxData);
    PAN312x_Irq_Clear_RxDone_Status();

    if (memcmp(vectRxBuffer, vectExpectBuffer, cRxData) == 0) {
        rx_cnt++;
    } else {
        rx_error_cnt++;
    }
}
```

注意：CRC_ERROR 也可能置 `xRxDoneFlag`（参考实现如此），因此业务必须区分 IRQ 来源/CRC 状态，不要把坏包当成功。

## 5. IRQ 回调（模式）

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (DIO8_GetState() == GPIO_PIN_SET) {
        PAN312x_Irq_Get_Status(&xIrqStatus);

        if (xIrqStatus.IRQ_STATUS0_F.IRQ_TX_DONE) { xTxDoneFlag = S_SET; }

        if (device_config.rf_mode == 3 && xIrqStatus.IRQ_STATUS1_F.IRQ_ACK_TIMEOUT) {
            xTxDoneFlag = S_SET;
            xAckTimeoutFlag = S_SET;
        }

        if (xIrqStatus.IRQ_STATUS0_F.IRQ_RX_DONE) { xRxDoneFlag = S_SET; }

        if (xIrqStatus.IRQ_STATUS0_F.IRQ_RX_CRC_ERROR) {
            xRxDoneFlag = S_SET;
            PAN312x_Irq_Clear_RxCrcError_Status();
        }

        if (xIrqStatus.IRQ_STATUS1_F.IRQ_WAKEUP) {
            wakeup_flag = true;
            wakeup_cnt = 0;
            HAL_TIM_Base_Stop_IT(&TIM2_InitStruct);
        }
    }
}
```

## 6. Sleep 进入（参考）

```c
if (dcdc_enable) { PAN312x_DCDC_Disable(); }
PAN312x_GC1131_Set_Mode(GC1131_MODE_SHUTDOWN);  // P 版
PAN312x_Enter_Sleep(SLEEP_MODE /*或 DEEP_SLEEP_MODE*/, WAKE_UP_STATE_READY);
bsp_DelayUS(120);
PAN312x_ClkRcl_Disable();
PAN312x_Set_AllGPIO_Analog();
```

## 7. WakeUp（DeepSleep 需要全量重初始化）

```c
PAN312x_SPI_Init();
PAN312x_DIO8_INPUT();
DIO8_EnableInterrupt();
bsp_DelayUS(120);

PAN312x_Read(R003, &rf_status);
if ((rf_status == 0x01) || (rf_status == 0x02)) {
    PAN312x_ClkRcl_Enable();
    PAN312x_WakeUp_BySpi();
}

/* DeepSleep 唤醒后：全量重初始化 */
PAN312x_Fsk_Init();
PAN312x_Get_FwId(&fwid);
PAN312x_RadioInit(&device_config.RadioInit);
PAN312x_PktInit(&PacketInit);
PAN312x_CrcInit(&CrcInit);
PAN312x_System_Ctrl(SYS_CTRL_AUTO_CLEAR_STATUS);
PAN312x_Irq_Clear_AllStatus();
bsp_InitGC1131();                  // P 版
Set_PAN312x_RF_Mode_Config();
```

## 8. 常见“看起来像驱动 bug”其实是接入问题

- FWID 读不到：先查 SPI/CSN/nRST/供电，不要先怀疑 RF 参数。
- 能发但收不到：先对齐两端 Radio/Pkt/Crc，再查 RX exit state 是否回 RX。
- P 版距离近：先查 GC1131 是否初始化+模式切换，再查功率表/LDO-DCDC。
- 唤醒后不通：DeepSleep 后没全量重初始化是第一嫌疑。
