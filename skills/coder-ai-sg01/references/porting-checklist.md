# PAN312x 移植检查清单（STM32 / AI8051U / 其他 MCU）

> 用于客户工程 bring-up。每项都要给出“证据”（代码位置/串口日志/示波器现象）。不满足前一项，不要进入下一阶段。

## 阶段 0：对象确认
- [ ] 模组：Ai-SG01 / Ai-SG01-P（丝印/采购型号/原理图）
- [ ] 参考基线工程：`____`
- [ ] MCU/SDK：`____`
- [ ] 问题现象：`____`
- [ ] 供电：3.3V 稳定、地共地；P 版前端供电正常

## 阶段 1：SPI 与复位（先打通 FWID）
- [ ] `CSN/SCK/MISO/MOSI` 引脚宏与原理图一致
- [ ] SPI Mode0（CPOL=0, CPHA=0），8-bit，MSB first
- [ ] CSN 空闲高，事务期间拉低，结束拉高
- [ ] `PAN312x_SPI_Init()` 被调用
- [ ] nRST 引脚宏正确；执行 `PAN312x_Reset()`（低-延时-高）
- [ ] `PAN312x_Get_FwId()` 返回有效值（期望 FWID `0x0003`）
- [ ] 若失败：测 CSN/SCK/MOSI/nRST 波形，确认不是引脚映射/供电问题

## 阶段 2：DIO8 中断
- [ ] DIO8 配置为输入 + 上升沿 EXTI
- [ ] NVIC 已使能对应 EXTI
- [ ] ISR/回调绑定到 DIO8 实际引脚
- [ ] 回调中先 `DIO8_GetState()==SET` 再 `PAN312x_Irq_Get_Status()`
- [ ] `PAN312x_Irq_Clear_AllStatus()` 在开中断前执行
- [ ] 能观察到 TX_DONE/RX_DONE 对应标志置位

## 阶段 3：RF 初始化顺序
- [ ] `PAN312x_Fsk_Init()`
- [ ] `PAN312x_RadioInit()`
- [ ] `PAN312x_PktInit()`
- [ ] `PAN312x_CrcInit()`
- [ ] `PAN312x_System_Ctrl(SYS_CTRL_AUTO_CLEAR_STATUS)`
- [ ] `PAN312x_Irq_Clear_AllStatus()`
- [ ] `DIO8_EnableInterrupt()`
- [ ] P 版：`bsp_InitGC1131()`（在 PAN312x 初始化后）
- [ ] `Set_PAN312x_RF_Mode_Config()`

## 阶段 4：参数一致性（两端）
- [ ] FrequencyBase / Step / Channel 一致
- [ ] Modulation / DataRate / TxDeviation / RxDeviation 一致
- [ ] PowerSelect / Power 一致（注意 LDO/DCDC、0402/0603）
- [ ] Preamble/SyncWord/Packet/Crc 一致
- [ ] 固定长 payload 长度一致
- [ ] 通过日志打印双方实际生效配置（不是只看宏）

## 阶段 5：最小收发闭环
- [ ] TX：Flush_TxFifo -> Reset_Modem -> Write_Fifo -> Enter_Tx
- [ ] TX_DONE 在超时内到达（建议 500ms 超时）
- [ ] RX：Enter_Rx 后能收到 RX_DONE
- [ ] RX_DONE 后读长度+FIFO+清状态
- [ ] CRC_ERROR 单独统计并清除
- [ ] PingPong 100 包无卡死、丢包/CRC 可解释

## 阶段 6：GC1131（仅 Ai-SG01-P）
- [ ] CPS/CSD/CTX 引脚宏与原理图一致
- [ ] `bsp_InitGC1131()` 已调用
- [ ] RX 前 `GC1131_MODE_RECEIVE`
- [ ] TX 前 `GC1131_MODE_TRANSMIT`（或设计要求的 BYPASS）
- [ ] Sleep 前 `GC1131_MODE_SHUTDOWN`
- [ ] 频谱仪实测功率（`AT+POWERDBM` 仅为上报口径）

## 阶段 7：睡眠/唤醒
- [ ] Sleep 前：DCDC off（若开）-> GC1131 SHUTDOWN -> Enter_Sleep -> delay 120us -> ClkRcl_Disable -> Set_AllGPIO_Analog
- [ ] Wake：重配 SPI/DIO8 -> delay 120us -> 读 R003 -> ClkRcl_Enable -> WakeUp_BySpi
- [ ] DeepSleep 唤醒后全量重初始化 RF + GC1131 + 模式恢复
- [ ] 连续唤醒 10 次后可正常收发

## 阶段 8：发布前检查
- [ ] 忙等都加超时（尤其 TX_DONE）
- [ ] 错误路径有日志（FWID fail / IRQ timeout / CRC error / wakeup fail）
- [ ] Flash 配置地址不与 bootloader/应用冲突
- [ ] README/接线文档与实际生效宏一致
- [ ] 未引入密钥/客户私有信息
