# 已知风险 / 一致性问题（排障前必看）

> 这里只记录“会误导排障”的已知问题。状态：`已确认` / `待手册确认` / `待硬件确认`。

## KI-001：跨芯片 `RF_SETUP` 功率编码不一致
- 状态：已确认（仓库代码与注释存在差异）
- 证据：
  - `SI24R1/STM32F103C8T6-FreeRTOS-Demo/Hardware/SI24R1/SI24R1.c`：`RF_SETUP=0x07` 注释为 `1Mbps, 0dBm, LNA high`。
  - `SI24R1/AI8051U-Demo/Source/SI24R1.c`：`RF_SETUP=0x07` 注释为 `2Mbps, 发射功率 7dBm`（速率注释也与 STM32 示例不一致）。
  - `NRF24L01P/STC15W408AS-Demo/24L01/nRF24L01P.c`：`RF_SETUP=0x0f` 注释为 `2Mbps,0dBm,...`。
- 影响：按错误 dBm 表判断功率会误导距离/认证排查。
- 处理原则：以实际芯片型号 + 手册 + 频谱仪实测为准；不要跨芯片照搬。

## KI-002：CI24R1 地址宽度注释与代码值存在歧义
- 状态：待手册确认
- 证据：
  - `CI24R1/STC15W408AS-Demo/CI24R1/CI24R1.c`：`TR_ADR_WIDTH=5`，但写 `SETUP_AW=0x03` 时注释写“设置接收地址宽度为4个字节”。
- 影响：客户按注释改 AW 可能导致两端地址宽度不一致。
- 处理原则：以实际地址长度、寄存器回读和 CI24R1 手册确认为准。

## KI-003：STC15 示例存在无超时 IRQ 阻塞
- 状态：已确认
- 证据：
  - `SI24R1/STC15W408AS-Demo/SI24R1/SI24R1.c`：`while(IRQ == 1);`
  - `BK2425/STC15W408AS-Demo/BK2425/BK2425.c`：`while(IRQ == 1);`
  - `NRF24L01P/STC15W408AS-Demo/24L01/nRF24L01P.c`：`while(IRQ == 1);`
  - `CI24R1/STC15W408AS-Demo/CI24R1/CI24R1.c`：`while(IRQ != 0);`
- 影响：模块未接、SPI 不通、配置错误时主循环卡死。
- 处理原则：产品代码必须增加超时与错误恢复；排障时优先检查卡死点。

## KI-004：CI24R1 与 nRF24L01+ 接口不兼容
- 状态：已确认
- 证据：
  - `CI24R1/STC15W408AS-Demo/CI24R1/CI24R1.c` 使用 `SELSPI/SELIRQ/CE_ON/CE_OFF` 和单线 DATA 复用。
- 影响：按 nRF24L01+ 4 线模块接法移植会完全不通。
- 处理原则：CI24R1 必须按其 2-wire/命令协议接线与驱动。

## KI-005：头文件 guard 命名历史遗留
- 状态：已确认
- 证据：
  - SI24R1 STC15 示例头文件使用 `#ifndef __nRF24L01P__`。
  - BK2425/NRF24L01P 示例也存在类似 guard 命名。
- 影响：多芯片代码混合编译时可能出现头文件被错误屏蔽。
- 处理原则：移植/合并工程时统一 guard 命名。

## KI-006：CI24R1 STC15 示例时钟与其他示例不同
- 状态：已确认
- 证据：
  - `CI24R1/STC15W408AS-Demo/README.zh-CN.md`：内部 IRC 11.0592MHz。
  - 其他 STC15 示例 README 多为 22.1184MHz。
- 影响：照搬时钟配置会导致串口/时序异常。
- 处理原则：以对应工程 README 和实际板卡配置为准。
