# 高频问题定位清单（现象 -> 根因 -> 证据 -> 修复）

> 用于分析客户工程代码时快速分流。每条都应落到客户代码证据；没有证据不要下结论。

## 0. 先做的基线检查（5 分钟）

- [ ] 模组是 Ai-SG01 还是 Ai-SG01-P？客户板子丝印/采购型号与固件工程是否一致。
- [ ] 参考工程选对了吗（SG01 AT / SG01-P AT / Sleep / FreeRTOS / AI8051U）。
- [ ] 能读到 PAN312x FWID 吗（`PAN312x_Get_FwId`）？读不到优先查 SPI/复位/供电。
- [ ] 两端射频参数完全一致吗（频率/速率/偏差/调制/前导/同步字/包长/CRC）。
- [ ] P 版是否初始化并切换了 GC1131？

---

## 1. SPI 不通 / FWID 读不到 / 芯片无响应

**现象**
- `Get_FwId` 返回异常/全 0/全 FF；收发都无中断；寄存器读写无效。

**根因**
- CSN/SCK/MISO/MOSI 引脚宏与实际硬件不一致。
- SPI 模式错误（应 Mode0，CPOL=0 CPHA=0，8bit，MSB first）。
- CSN 未默认拉高，或片选时序不对。
- nRST 没拉/引脚错。**不要凭 README 猜**：以实际原理图与编译宏为准。SG01-P AT 参考生效宏为 PB14；SG01 `STM32F103C8T6-AT-Command` README 写 PB0，但 HAL 生效 `#else` 宏为 PB14（见 `references/known-issues.md`，KI-001）。
- 芯片未供电、地不共、3.3V 电平不匹配。
- SPI 总线被其他设备占用，CSN 冲突。

**证据怎么找**
- 客户 `PAN312x_Hal.c`：`PAN312x_SPIx_*` 宏、`PAN312x_SPI_Init()`、`PAN312x_Reset()`。
- 对照参考：`Ai-SG01-P/STM32F103C8T6-AT-Command/PAN312x/PAN312x_Hal.c`。
- 看客户是否在初始化后打印 FWID；若无，让其加读 FWID 作为硬性探针。

**修复**
- 按实际硬件修正 HAL 宏；确认 SPI Mode0；确认复位脚；先打通 FWID 再谈射频。

---

## 2. P 版板子距离极短 / 功率很低 / 像没 PA

**现象**
- 近距离能通，隔几米就不行；频谱仪看功率明显偏低；换 SG01 固件/P 固件行为异常。

**根因**
- 用了 SG01 固件（没 GC1131 驱动）烧到 P 版板子。
- 有 GC1131 代码但没调用 `bsp_InitGC1131()`。
- TX 前没切 `GC1131_MODE_TRANSMIT`（仍在 SHUTDOWN/RECEIVE/BYPASS）。
- CPS/CSD/CTX 引脚接错或宏错。
- 把 `AT+POWERDBM` 的显示值当成实测输出（P 版有 +27dB 偏移，只是上报口径）。

**证据怎么找**
- 搜 `bsp_InitGC1131` / `PAN312x_GC1131_Set_Mode` 调用链。
- 看 `Set_PAN312x_RF_Mode_Config()`：TX 分支是否 `GC1131_MODE_TRANSMIT`，RX 分支是否 `GC1131_MODE_RECEIVE`。
- 看 `bsp_gc1131.h/.c` 引脚宏是否与硬件一致。

**修复**
- P 版必须初始化 GC1131，并在每次 RF 模式切换时同步切换 GC1131 模式。
- 认证/实测功率以频谱仪为准，不以 AT 显示值为准。

---

## 3. 两板参数不一致导致不通

**现象**
- 单板 SPI/FWID 正常；一发一收就是收不到，或偶尔收到乱码。

**根因**
- 频率不同（一个 490.3MHz，一个 433/491.3MHz）。
- DataRate/TxDeviation/RxDeviation 不一致。
- SyncWord、Preamble 长度/模式不一致。
- CRC 配置不一致（poly/seed/range/bit order/byte order）。
- 包长度模式不一致（固定长/可变长）；固定长时两端长度不一致。
- 白化/曼彻斯特/FEC 编码不一致。

**证据怎么找**
- 对比两端 `RadioInit`、`PacketInit`、`CrcInit` 字面值。
- 对比 `PAN312x_Rf_CTK_Setting.h`（CTK 生成的参数）是否同一份。
- 打印实际生效配置（参考 `DeviceConfig_DebugPrint`）。

**修复**
- 以一端为基线导出参数，另一端完全对齐；优先用同一份 `PAN312x_Rf_CTK_Setting`。

---

## 4. TX_DONE 等不到 / 卡死在 while(!xTxDoneFlag)

**现象**
- 第一包后卡住；或发送函数阻塞；TX LED 常亮/不变。

**根因**
- DIO8 中断没配（GPIO/EXTI/NVIC）。
- `PAN312x_GpioIrq_Config()` 没使能 `IRQ_MASK_TX_DONE`。
- 中断回调里没读 IRQ 状态/没置位标志。
- 发包前没清旧标志；上次中断残留。
- 忙等没有超时，异常时死等。

**证据怎么找**
- `HAL_GPIO_EXTI_Callback` / GPIO ISR 是否处理 DIO8。
- 是否调用 `PAN312x_Irq_Get_Status()` 并检查 `IRQ_TX_DONE`。
- 发送路径是否有超时退出。

**修复**
```c
xTxDoneFlag = S_RESET;
PAN312x_Flush_TxFifo();
PAN312x_Reset_Modem();
PAN312x_Write_Fifo(buf, len);
PAN312x_Enter_Tx(0, 0, len);
/* 加超时 */
uint32_t t0 = HAL_GetTick();
while (!xTxDoneFlag) { if (HAL_GetTick() - t0 > 500) { /* timeout */ break; } }
```

---

## 5. RX 收不到 / 只能收一包

**现象**
- 发送端显示 TX_DONE，但接收端无 RX_DONE；或只收到第一包。

**根因**
- RX 模式没进入：没 `PAN312x_Enter_Rx()`。
- IRQ 没使能 RX_DONE / RX_CRC_ERROR。
- 收完后没回到 RX（ExitState 配置为 READY/SLEEP，或业务没重新 Enter_Rx）。
- CRC 错误被当成“没收到”，但没清 CRC 错误状态导致状态机异常。
- P 版仍在 TX/SHUTDOWN 前端模式。
- FIFO 读长度用错（固定长应按约定长度；可变长读包内长度）。

**证据怎么找**
- `Set_PAN312x_RF_Mode_Config()` RX 分支：ExitState、Enter_Rx 条件。
- IRQ 回调：RX_DONE/CRC_ERROR 分支。
- 收包后业务是否再次 `Enter_Rx()`（当 ExitState 不是 RX 时必须手动回 RX）。

**修复**
- 对持续接收：`RX_TIMEOUT/INVALID/VALID ExitState` 设为 `STATE_RX`（参考实现）。
- CRC error 也要清状态：`PAN312x_Irq_Clear_RxCrcError_Status()`。
- P 版确认 `GC1131_MODE_RECEIVE`。

---

## 6. CRC 错误多 / 误码多

**现象**
- RX_DONE 偶发，但 CRC_ERROR 频繁；RSSI 看起来还行。

**根因**
- 两端 CRC 参数不一致。
- 频偏设置不当（过小对不上频偏，过大抗噪差）。
- DataRate/Deviation 与实际不匹配；参考：`DataRate>=20000 => Deviation=DataRate/2`。
- 供电噪声/天线问题（软件排除后再怀疑）。
- FIFO 里读到了旧数据（没 flush/没按长度读）。

**证据怎么找**
- 对比 CRC init：`CRC_MODE_16_BIT, 0x90d9, 0x0000, MSB_FIRST, MSB_FIRST, CRC_RANGE_WHOLE_PAYLOAD`（参考）。
- 检查 Deviation 计算逻辑。
- 检查是否在 CRC error 时仍把 buffer 当有效数据。

**修复**
- 先对齐 CRC/Deviation/DataRate；加打印原始 RSSI、长度、IRQ 状态。

---

## 7. 睡眠后唤不醒 / 唤醒后收发异常

**现象**
- `AT+SLEEPMODE` 后无响应；或 `WAKEUP` 报错；或唤醒后收不到包。

**根因**
- 进睡眠前没按顺序关前端/关 DCDC/关 RCL/设 GPIO 模拟。
- 唤醒后没重配 SPI/DIO8。
- DeepSleep 唤醒后没全量重初始化 RF（Fsk/Radio/Pkt/Crc/IRQ/GC1131/mode）。
- 没等 120us 就读状态/发命令。
- MCU 侧进了 Stop 但没恢复时钟再恢复外设（顺序错会串口乱码）。

**证据怎么找**
- 对照 `STM32F103C8T6-SleepMode` / `DeepSleepMode` 的 `AT_Sleep_Mode`、`AT_Wake_Up`、主循环 wakeup 分支。
- 检查 `sleep_mode` 状态机和 `wakeup_flag`。

**修复**
- 严格按参考顺序。DeepSleep 唤醒后必须全量 RF 重初始化 + GC1131 重初始化 + 模式恢复。

---

## 8. 配置保存/加载异常

**现象**
- 上电丢配置；改了参数重启又回默认；`CONFIGSAVE` 后行为怪。

**根因**
- Flash 地址 `0x0800FC00` 与客户程序/bootloader 冲突。
- 结构体布局变了但 Flash 里是旧数据（CRC 不匹配，回默认）——这是保护机制。
- 保存后立即复位/断电时机不当。
- 未检查 `Flash_Init/Write` 返回值。

**证据怎么找**
- `CONFIG_FLASH_ADDR/CONFIG_FLASH_SIZE` 定义。
- `DeviceConfig_Save/Load/IsValid/CalculateCRC`。
- 客户是否改过 `DeviceConfig` 字段。

**修复**
- 确认 Flash 页未被占用；结构体升级时主动擦除旧页或做版本迁移。

---

## 9. 8051/非 STM32 移植问题

**现象**
- STM32 参考能跑，移植到 AI8051U/其他 MCU 后不通。

**根因**
- 软件 SPI 时序/位序不对。
- GPIO 中断触发方式不一致（边沿/电平）。
- `HAL_GPIO_EXTI_Callback` 等 STM32 名字被替换但语义没对齐。
- 定时器节拍/延时单位错误（ms/us 混用）。
- 中断里做了过重的打印/阻塞操作。

**证据怎么找**
- 对照 `Ai-SG01-P/AI8051U-Demo/Source/hal_compat/` 与 `pan312x/`。
- 检查 delay 实现、SPI bit-bang、IRQ 标志清除。

**修复**
- 先保证 SPI 读 FWID 正常；再对齐 DIO8 中断；最后对齐 RF 参数和包处理。

---

## 10. 输出结论模板（给客户）

```markdown
## 结论
- 根因：<一句话>
- 置信度：高/中/低
- 证据：<文件:行>

## 影响
- <会导致什么现象，为什么>

## 修改建议
1. ...

## 验证
1. 读 FWID = 0x0003
2. 两板固定参数 PingPong 100 包，丢包率=0
3. P 版频谱仪实测 TX 功率符合预期
4. 睡眠-唤醒 10 次，唤醒后可正常收发
```
