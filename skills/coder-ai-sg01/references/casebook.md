# 排障案例模板（持续积累）

> 目标：把客户问题沉淀成可复用证据链。新增案例只记录可公开信息；不要写客户名称、源码、密钥、日志原文中的敏感路径。

## 案例 001：P 版刷了 SG01 固件，距离极短
- 现象：近距离偶通，离开 1~2 米丢包严重；`AT+POWERDBM` 看起来正常。
- 根因：Ai-SG01-P 硬件烧入 SG01 工程，GC1131 未初始化，TX 未切 PA。
- 证据：
  - 工程目录/宏不含 `bsp_gc1131`；`main()` 无 `bsp_InitGC1131()`。
  - `Set_PAN312x_RF_Mode_Config()` 无 `PAN312x_GC1131_Set_Mode()`。
  - HAL nRST/DIO 映射按 SG01，而板子是 P 版。
- 修复：改用 `Ai-SG01-P/STM32F103C8T6-AT-Command` 基线；确认 GC1131 引脚与模式切换。
- 验证：双板 PingPong 100 包；频谱仪确认发射功率较修复前提升。

## 案例 002：能发但对端收不到（参数不一致）
- 现象：发送端 TX_DONE 正常；接收端无 RX_DONE 或仅 CRC_ERROR。
- 根因：两端 DataRate/Deviation 或 CRC 配置不一致。
- 证据：
  - 发送端 `RadioInit.DataRate=50000, TxDeviation=25000`；接收端为旧值。
  - `CrcInit` poly/seed/range 不一致。
- 修复：两端统一 `RadioInit/PktInit/CrcInit`；打印实际生效配置。
- 验证：双方配置 dump 一致；100 包无 CRC error。

## 案例 003：TX_DONE 卡死
- 现象：发送一次后卡在 `while(!xTxDoneFlag);`。
- 根因：DIO8 EXTI 未触发或 IRQ 未使能。
- 证据：
  - `DIO8` GPIO 未配置为 EXTI 上升沿/NVIC 未开。
  - 未调用 `PAN312x_GpioIrq_Config(IRQ_MASK_TX_DONE, S_ENABLE)`。
  - 回调未读 `PAN312x_Irq_Get_Status()`。
- 修复：按参考配置 DIO8+IRQ；加超时退出与错误日志。
- 验证：连续发送 1000 次无卡死；超时路径可恢复。

## 案例 004：DeepSleep 唤醒后收不到
- 现象：唤醒命令返回成功，但后续收发失败。
- 根因：DeepSleep 唤醒后只做了 WakeUp，未全量重初始化 RF/GC1131。
- 证据：
  - 唤醒分支缺 `PAN312x_RadioInit/PktInit/CrcInit/Set_PAN312x_RF_Mode_Config`。
  - P 版缺 `bsp_InitGC1131()`。
- 修复：按 `SleepMode/DeepSleepMode` 参考实现补齐唤醒重初始化。
- 验证：睡眠-唤醒 10 次，唤醒后 PingPong 正常。

## 案例 005：Flash 配置“保存后不生效”
- 现象：`AT+CONFIGSAVE` 后重启参数回默认。
- 根因：`DeviceConfig` 结构变化导致旧数据 CRC 校验失败；或 Flash 地址冲突。
- 证据：
  - `DeviceConfig_IsValid()` 因 CRC mismatch 返回 false。
  - 启动日志走“using defaults”。
- 修复：确认结构体升级策略（擦页/版本迁移）；确认 `CONFIG_FLASH_ADDR` 不冲突。
- 验证：保存-重启-读取参数一致。

---

## 新增案例模板

```md
## 案例 XXX：<一句话现象>
- 现象：
- 根因：
- 证据：
  - `path:line`：
- 修复：
- 验证：
- 适用范围：SG01/SG01-P，MCU，固件分支
```
