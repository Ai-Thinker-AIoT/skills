# 代码审查红旗清单（grep 即可发现）

> 用于快速扫描客户工程。命中红旗不等于最终根因，但必须进入对应分支验证。  
> 在客户工程根目录执行 `grep -rn ...`。

## P0 — 直接导致不通/卡死

| 红旗 | 怎么查 | 为什么致命 | 证据/下一步 |
|---|---|---|---|
| 没读 FWID 就开始射频调参 | `grep -rn "Get_FwId" .` 无调用 | SPI 不通时后面全是误导 | 先打通 `PAN312x_Get_FwId()`=0x0003 |
| P 版工程无 GC1131 初始化 | `grep -rn "bsp_InitGC1131\|GC1131" .` 为空 | PA/LNA 不受控，距离/功率异常 | 对照 `Ai-SG01-P/.../bsp_gc1131.c` |
| P 版有 GC1131 但没按模式切换 | `grep -rn "PAN312x_GC1131_Set_Mode" .` | TX/RX 前端方向错误 | TX 前 TRANSMIT，RX 前 RECEIVE |
| TX 忙等无超时 | `grep -rn "while.*xTxDoneFlag\|while(!xTxDoneFlag)" .` | IRQ 丢失时主循环永久卡死，AT 也死 | 加超时+错误计数+恢复 |
| 中断里不读 IRQ 状态 | 回调里只有 GPIO 判断，无 `PAN312x_Irq_Get_Status` | 不知道中断源，状态不清，行为随机 | 按 `code-recipes.md` IRQ 模式 |
| CRC_ERROR 不清 | `grep -rn "IRQ_RX_CRC_ERROR" .` 有判断但无 `Clear_RxCrcError_Status` | 状态机/标志异常，后续收包受影响 | CRC_ERROR 分支必须清状态 |
| DeepSleep 唤醒后只 WakeUp 不重初始化 | 唤醒分支无 `PAN312x_RadioInit/PktInit/CrcInit/Set_PAN312x_RF_Mode_Config` | “假唤醒”：命令可能回，射频不工作 | 按 DeepSleep 配方全量恢复 |
| RF 参数两端不一致 | 比对双方 `RadioInit/PktInit/CrcInit` 实际值 | 完全不通或 CRC 多 | 打印 dump，不看宏 |

## P1 — 导致距离短/丢包/功率异常

| 红旗 | 怎么查 | 影响 | 处理 |
|---|---|---|---|
| P 版把 `+POWERDBM` 当实测功率 | 查 POWER_OFFSET 逻辑/客户日志 | 误判功率足够 | 以频谱仪为准；P 版上报有 +27dB 偏移 |
| DCDC/LDO 与功率档不匹配 | 查 `PowerSelect/Power/dcdc_enable` | 功率不可达或异常 | 对照驱动功率表与工程默认 |
| Deviation 未随 DataRate 调整 | 查设置 DataRate 后是否更新 Tx/RxDeviation | 误码/灵敏度差 | 参考：`DataRate>=20000 => Deviation=DataRate/2` |
| RX ExitState 不是 RX | 查 `Set_RxTimeout_ExitState/Set_RxInvalid_ExitState/Set_RxValid_ExitState` | 只能收一包或超时后停收 | 持续接收场景设为 `STATE_RX` |
| 发包前不 Flush/Reset_Modem | `grep -rn "Flush_TxFifo\|Reset_Modem" .` | FIFO/状态机脏数据 | 参考 TX 配方 |
| 固定包长不一致 | 对比 `nPayloadLength`、`Enter_Rx/Tx` len、Write/Read 长度 | 收不到/长度错/CRC 错 | 两端统一 |
| 用 SG01 固件给 P 版板子 | 看工程名/GC1131 代码/nRST 映射 | 前端不工作 | 换 P 版基线 |

## P1 — 睡眠/唤醒类

| 红旗 | 怎么查 | 影响 | 处理 |
|---|---|---|---|
| 睡前没关 GC1131 | `grep -rn "GC1131_MODE_SHUTDOWN" .` | P 版漏电/唤醒后状态异常 | 睡前 SHUTDOWN |
| 睡前没处理 DCDC/RCL/GPIO | 查 `DCDC_Disable/ClkRcl_Disable/Set_AllGPIO_Analog` | 电流高/唤醒异常 | 按参考顺序 |
| 唤醒后没重配 SPI/DIO8 | 唤醒分支缺 `SPI_Init/DIO8_INPUT/EnableInterrupt` | 中断/通信异常 | 先恢复 IO 再唤醒 RF |
| 唤醒后没等 120us/没读 R003 | 缺 delay 或 R003 判断 | 唤醒时序不稳 | 对照参考 |
| MCU Stop 后先 UART 再恢复时钟 | 看唤醒顺序 | 串口乱码/死机 | 先 `SystemClock_Config()` 再外设重配 |

## P2 — 工程/可维护性问题

| 红旗 | 影响 | 处理 |
|---|---|---|
| README 引脚与 HAL 宏冲突 | 现场接错线/误判 | 以实测+宏为准，记录到 known-issues |
| 复制工程但没改 `.uvprojx` 源文件列表 | 编译的不是你以为的文件 | 检查工程包含的 .c |
| Flash 地址与客户分区冲突 | 配置丢失/覆盖代码 | 核对 linker/bootloader/Flash map |
| `DeviceConfig` 结构改了但没迁移 | CRC 失败回默认（看起来“保存失效”） | 版本迁移或擦页策略 |
| 中断里 heavy printf/阻塞 | 丢中断/时序乱 | ISR 只置标志，主循环处理 |

## 快速 grep 包

```bash
# 基本存在性
grep -rn "PAN312x_Get_FwId\|bsp_InitGC1131\|PAN312x_GC1131_Set_Mode\|Set_PAN312x_RF_Mode_Config" .
grep -rn "PAN312x_Irq_Get_Status\|IRQ_TX_DONE\|IRQ_RX_DONE\|IRQ_RX_CRC_ERROR" .
grep -rn "Flush_TxFifo\|Reset_Modem\|Write_Fifo\|Enter_Tx\|Enter_Rx" .
grep -rn "Enter_Sleep\|WakeUp_BySpi\|ClkRcl_Disable\|Set_AllGPIO_Analog" .

# 危险模式
grep -rn "while.*TxDoneFlag" .
grep -rn "POWER_OFFSET" .
grep -rn "CONFIG_FLASH_ADDR" .
grep -rn "HAL_GPIO_EXTI_Callback\|EXTI" .
```
