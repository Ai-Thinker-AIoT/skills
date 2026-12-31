# 已知风险 / 一致性问题（排障前必看）

> 这里只记录“会误导排障”的已知问题。状态分：`已确认` / `待硬件确认` / `待发布决策`。

## KI-001：Ai-SG01 STM32F103C8T6-AT-Command 的 nRST README 与 HAL 生效宏冲突
- 状态：已确认（代码/文档冲突），最终板卡映射待硬件确认
- 现象风险：客户按 README 接 nRST 到 PB0，但实际编译宏可能是 PB14，导致复位不生效/FWID 读不到。
- 证据：
  - `Ai-SG01/STM32F103C8T6-AT-Command/README.zh-CN.md`：写 `nRST | PB0`
  - `Ai-SG01/STM32F103C8T6-AT-Command/README.md`：写 `nRST | PB0`
  - `Ai-SG01/STM32F103C8T6-AT-Command/PAN312x/PAN312x_Hal.c`：`#if 0` 旧块为 `PB0`，生效 `#else` 为 `PB14`
- 处理原则：排障时以**客户实际原理图 + 实际编译宏 + 实测**为准；不要凭 README 下结论。
- 建议后续：硬件确认后统一 README/HAL 注释/Docs。

## KI-002：SG01 HAL 存在新旧引脚映射并存，DIO 时钟宏可疑
- 状态：待硬件确认
- 风险：DIO0/DIO10 的 GPIO 时钟使能宏与引脚端口看起来不一致（可能被全局 GPIOA/B 时钟使能掩盖）。
- 证据：`Ai-SG01/STM32F103C8T6-AT-Command/PAN312x/PAN312x_Hal.c` 生效宏块。
- 处理原则：功能异常时先核对实际端口时钟与引脚初始化；不要只做“看起来对”的静态判断。

## KI-003：FreeRTOS 系列 README nRST 与 HAL 生效宏冲突
- 状态：已确认（文档/代码冲突）
- 证据：
  - `Ai-SG01-P/STM32F103C8T6-FreeRTOS-Demo/README.zh-CN.md`：写 `nRST | PB0`
  - `Ai-SG01-P/STM32F103C8T6-FreeRTOS-AT-Command/README.zh-CN.md`：写 `nRST | PB0`
  - `Ai-SG01-P/STM32F103C8T6-FreeRTOS-Single-Carrier/README.zh-CN.md`：写 `nRST | PB0`
  - 对应 `PAN312x/PAN312x_Hal.c` 生效宏均为 `PB14`（`#else` 分支）
- 影响：按 README 移植/排障会误判复位脚。

## KI-004：AI8051U-LowPower 目录未纳入发布基线
- 状态：待发布决策
- 现状：`Ai-SG01-P/AI8051U-LowPower/` 当前未纳入版本控制，且尚未完成发布评审。
- 处理原则：当前不纳入根 README 工程表格；待纳入版本控制、完成评审并确认支持状态后再发布。

## KI-005：P 版 `AT+POWERDBM` 是上报口径，不是实测功率
- 状态：已确认（设计口径）
- 证据：`Ai-SG01-P/.../at_command_firmware.c` 中 `POWER_OFFSET=27`，设置/查询都会加减偏移。
- 影响：客户把 AT 值当频谱仪值，误判“功率已够”。
- 处理原则：认证/对外功率结论以频谱仪实测为准。

## KI-006：DeepSleep 唤醒后不全量重初始化会“假唤醒”
- 状态：已确认（参考实现要求）
- 证据：`STM32F103C8T6-DeepSleepMode` / SleepMode 参考代码在唤醒后重配 SPI/DIO8 并在 DeepSleep 分支重初始化 Radio/Pkt/Crc/GC1131/模式。
- 影响：唤醒后 AT 可能响应，但 RF 收发异常。

## KI-007：Ai-SG01-P AT README 默认功率与代码默认值冲突
- 状态：已确认（文档/代码冲突，需确认哪一个是 intended 默认）
- 证据：
  - `Ai-SG01-P/STM32F103C8T6-AT-Command/README.zh-CN.md`：写 `POWER_LDO_0402 + POWER_20dBm`
  - `Ai-SG01-P/STM32F103C8T6-AT-Command/Core/Src/at_command_firmware.c` `DeviceConfig_Init()`：`PowerSelect = POWER_DCDC_0402; Power = POWER_N5dBm;`
- 影响：客户按 README 预期功率/电源模式，实际固件默认可能是 DCDC + N5dBm；排障时会误判“功率被改坏”。
- 处理原则：以 `DeviceConfig_Init()`/实际上电 dump/Flash 加载结果为准；对外说明前先实测确认。

## KI-008：SG01 AT README 默认功率与 P 版不同（但 SG01 README/代码一致）
- 状态：已确认（用于对照）
- 证据：
  - `Ai-SG01/STM32F103C8T6-AT-Command/README.zh-CN.md`：`POWER_LDO_0402 + POWER_20dBm`
  - `Ai-SG01/STM32F103C8T6-AT-Command/Core/Src/at_command_firmware.c` `DeviceConfig_Init()`：`POWER_LDO_0402 + POWER_20dBm`
- 影响：SG01/P 版默认值本来就不同；不能把 SG01 默认值当 P 版预期。
