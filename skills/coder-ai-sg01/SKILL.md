---
name: coder-ai-sg01
description: Ai-Thinker Ai-SG01 / Ai-SG01-P (PAN3120, 433MHz Sub-1G) driver integration and troubleshooting guide. Use when analyzing customer projects or reference firmware for issues such as no TX/RX link, packet loss, short range, wrong RF power, FWID/SPI read failure, reset/pin mismatch, DIO8 IRQ not firing, GC1131 PA/LNA not enabled (P variant), sleep/wakeup failure, DeepSleep re-init issues, AT command no response, or Flash config not taking effect. Also use when porting PAN312x driver to STM32/AI8051U/other MCU, reviewing HAL pin mapping, RF params, packet/CRC config, or IRQ handling. 适用于安信可 Ai-SG01/Ai-SG01-P/PAN3120/GC1131/433MHz 客户代码排查、驱动移植、参数对齐、收发/中断/睡眠问题定位。
metadata:
  version: "1.0"
  domain: coder-ai-sg01
  owner: ai-thinker
  last_verified: "2026-12-14"
---

# Ai-SG01 / Ai-SG01-P 驱动排障与移植指南（PAN3120）

安信可 Ai-SG01 / Ai-SG01-P 驱动 Github 仓库地址：https://github.com/Ai-Thinker-AIoT/Ai-Thinker-RF433-Driver，本 SKILL 面向本仓库参考实现与客户工程（待排查对象）。目标是给出**可落地、带证据**的定位结论：将问题定位到文件、函数、宏、时序或参数，并给出可验证的修复方案。

## 适用边界

- 适用：`Ai-SG01` / `Ai-SG01-P` + `PAN3120` 433MHz Sub-1G 驱动接入、移植、联调、排障。
- `Ai-SG01-P` 比 `Ai-SG01` 多 `GC1131` 射频前端（PA/LNA），引脚、初始化、TX/RX 模式切换、功率口径不同。
- 本 SKILL 针对 PAN3120。,查时优先以对应参考工程的实际代码为基线。

## 强制工作方式（智能排障流程）

收到客户问题后，按此顺序执行；不要跳过第 0/1 步直接猜根因。

### Step 0 — 建立事实（先问/先查）
最少收集这 6 项，缺一项就标“待确认”（模板见 `references/report-template.md`，分流见 `references/intake-and-decision-tree.md`）：
1. 模组：SG01 还是 SG01-P（丝印/型号/原理图）
2. MCU/平台：STM32/AI8051U/其他，SDK/HAL 版本
3. 基线：参考本仓库哪个工程（工程名/提交/是否有改动）
4. 现象：不通/单向/丢包/距离短/功率低/唤醒失败/AT无响应
5. 复现条件：上电即现/改参后/睡眠后/偶发
6. 已有证据：FWID、串口日志、IRQ计数、RSSI、CRC错误计数、频谱仪/波形、实际烧录固件与源码是否一致

### Step 1 — 先跑硬探针（决定主分支）
按顺序，不通过就停在该分支：
1. **SPI/FWID 探针**：`PAN312x_Get_FwId()` 是否读到 `0x0003`（`FIRMWARE_ID`）  
   - 否 -> SPI/CSN/nRST/供电/引脚宏分支（最高优先级）
2. **IRQ 探针**：TX 能否进 `IRQ_TX_DONE`，RX 能否进 `IRQ_RX_DONE`  
   - 否 -> DIO8 EXTI/NVIC/IRQ mask/回调分支
3. **参数一致性探针**：两端 Radio/Pkt/Crc 实际生效值一致  
   - 否 -> 参数对齐分支
4. **P 版前端探针**（仅 SG01-P）：`bsp_InitGC1131()` + TX=TRANSMIT/RX=RECEIVE  
   - 否 -> GC1131 分支
5. **链路质量探针**：CRC_ERROR/RSSI/丢包统计  
6. **睡眠探针**：DeepSleep 唤醒后是否全量重初始化 RF+GC1131+模式

### Step 2 — 静态扫描 + 症状路由
先做静态扫描（`references/review-redflags.md`），再按症状读取对应参考：

| 症状 | 优先读取 | 关键判断 |
|---|---|---|
| FWID 读不到/SPI不通 | `references/diagnostic-matrix.md`, `references/porting-checklist.md`, `references/pinout-and-modes.md` | 先确认 CSN/SCK/MISO/MOSI/nRST/Mode0/供电；以实际引脚宏与原理图为准 |
| 收发不通/单向不通 | `references/diagnostic-matrix.md`, `references/param-matrix.md`, `references/code-recipes.md` | 先 FWID+IRQ+参数一致性，再查 RX exit state/Enter_Rx |
| 丢包/CRC_ERROR 多 | `references/param-matrix.md`, `references/api-quickref.md`, `references/troubleshooting.md` | 对齐 Radio/Pkt/Crc/Deviation；区分 CRC_ERROR 与 RX_DONE |
| 距离短/功率低（P版） | `references/pinout-and-modes.md`, `references/known-issues.md`, `references/param-matrix.md` | 先查 GC1131 init+模式，再查 DCDC/LDO/功率表；`AT+POWERDBM`≠实测功率 |
| IRQ/TX_DONE 卡死 | `references/review-redflags.md`, `references/code-recipes.md`, `references/diagnostic-matrix.md` | 查 EXTI/NVIC/mask/回调读 IRQ 状态；发送必须有超时恢复 |
| 睡眠唤醒失败 | `references/code-recipes.md`, `references/known-issues.md` | DeepSleep 唤醒后必须全量重初始化 RF + GC1131 + 模式 |
| AT 无响应/配置不生效 | `references/at-commands.md`, `references/build-and-flash.md`, `references/troubleshooting.md` | 串口/结束符/睡眠态拒绝/忙等卡死/Flash CRC 回默认 |
| 移植到新 MCU | `references/porting-checklist.md`, `references/api-quickref.md`, `references/code-recipes.md` | FWID -> IRQ -> 参数 -> 收发闭环 |

证据采集最少读取客户工程这些位置：
- 主流程：`main.c` / `at_command_firmware.c` / RF task
- HAL：`PAN312x_Hal.c/.h`（SPI/CSN/nRST/DIO8/模拟态；确认 `#if/#else` 生效分支与实际编译文件）
- 驱动：`PAN312x_Driver.c/.h`、`PAN312x_Rf_CTK_Setting.h/.c`
- P 版前端：`bsp_gc1131.c/.h`
- BSP/中断：`bsp.c`、EXTI 回调、串口/定时器
- 构建：`.uvprojx` / `build.cmd` / 源文件列表（确认实际编译对象，避免修改未参与编译的副本）

每个结论至少绑定一条证据：`文件:行号` / 串口日志 / IRQ计数 / 配置dump / 波形。

在本仓库根目录执行以下基线对照：
```bash
# 初始化/模式切换
grep -rn "PAN312x_Fsk_Init\|PAN312x_RadioInit\|PAN312x_PktInit\|PAN312x_CrcInit\|Set_PAN312x_RF_Mode_Config" Ai-SG01-P/STM32F103C8T6-AT-Command/Core/Src
# SPI/复位/IRQ
grep -rn "PAN312x_Reset\|PAN312x_SPI_Init\|PAN312x_DIO8_INPUT\|DIO8_GetState\|PAN312x_Irq_Get_Status" Ai-SG01-P/STM32F103C8T6-AT-Command/PAN312x
# GC1131
grep -rn "bsp_InitGC1131\|PAN312x_GC1131_Set_Mode\|GC1131_MODE_" Ai-SG01-P/STM32F103C8T6-AT-Command
# 收发/FIFO/IRQ
grep -rn "PAN312x_Write_Fifo\|PAN312x_Read_Fifo\|PAN312x_Enter_Tx\|PAN312x_Enter_Rx\|IRQ_TX_DONE\|IRQ_RX_DONE\|IRQ_RX_CRC_ERROR" Ai-SG01-P/STM32F103C8T6-AT-Command
```

### Step 3 — 输出结论（固定格式）
按 `references/report-template.md` 输出，至少包含：

```text
## 诊断结论
- 模组/平台：
- 基线参考：
- 根因等级：高/中/低

## 已确认问题
1. [问题]
   - 证据：path:line / 日志 / 波形
   - 机制：为什么会导致该现象
   - 修复：最小改动
   - 验证：如何确认已修复

## 待确认项
- 需要补充的日志/实测/硬件信息

## 验证步骤
- FWID / IRQ / 参数dump / PingPong / 频谱仪 / 睡眠唤醒回归
```

置信度规则：
- **高**：代码证据 + 机制一致（可直接复现/可静态证明）
- **中**：代码证据有，但缺实测（如功率/距离）
- **低**：仅症状推测，必须标“待实测”，不能当唯一结论

## 编程范式 / 移植边界

PAN3120 是 SPI 从设备射频收发芯片，**不运行客户应用逻辑**；应用逻辑运行在主机 MCU（STM32/AI8051U/其他）上。

1. **移植 PAN312x 驱动（推荐）**：保留 Driver API 语义，重写 HAL/板级原语（SPI、CSN、nRST、DIO8 IRQ、delay、GC1131 GPIO）。
2. **AT 固件做串口控制基线**：适合产测/联调/快速验证。

最小改动面：
- 必改：`PAN312x_Hal.c/.h`、时钟/UART/Timer/EXTI 板级。
- 按需改：`bsp_gc1131.c/.h`（仅 P 版）、Flash 地址、IRQ 绑定。
- 尽量不改：`PAN312x_Driver.c` 状态机/寄存器封装，除非有明确 bug 证据。

## 产品/工程速览

| 项目 | Ai-SG01 | Ai-SG01-P |
|---|---|---|
| 射频芯片 | PAN3120 | PAN3120 |
| 前端 | 无 | GC1131（PA/LNA） |
| 典型参考工程 | `Ai-SG01/STM32F103C8T6-AT-Command` | `Ai-SG01-P/STM32F103C8T6-AT-Command` |
| nRST（STM32 AT 工程生效宏） | PB14（**README 写 PB0，冲突见已知风险**） | PB14 |
| GC1131 控制 | 无 | CPS=PB0, CSD=PB11, CTX=PAN312x GPIO2（模块内部 GPIO） |
| 功率显示口径 | 芯片设定值 | 芯片设定值 + `POWER_OFFSET 27dB`（上报口径，非频谱仪实测） |

参考工程选择：
| 场景 | 优先对照 |
|---|---|
| STM32 AT/基础收发 | `Ai-SG01/STM32F103C8T6-AT-Command` / `Ai-SG01-P/STM32F103C8T6-AT-Command` |
| 睡眠/唤醒/DeepSleep | `Ai-SG01-P/STM32F103C8T6-SleepMode`、`Ai-SG01-P/STM32F103C8T6-DeepSleepMode` |
| 最小双机收发 | `Ai-SG01-P/STM32F103C8T6-PingPong-Dual` |
| FreeRTOS 任务内收发 | `Ai-SG01-P/STM32F103C8T6-FreeRTOS-Demo`、`STM32F103C8T6-FreeRTOS-AT-Command` |
| AI8051U 移植 | `Ai-SG01-P/AI8051U-Demo` |
| 单载波/频点/功率排查 | `Ai-SG01-P/AI8051U-Single-Carrier`、`STM32F103C8T6-FreeRTOS-Single-Carrier` |

## 关键事实（排障时优先核对）

- FWID：`FIRMWARE_ID=0x0003`，命令 `GET_FWID=0x25`（`PAN312x_Driver.h`）。
- 默认 RF：`490300000Hz, MOD_2FSK, 50000bps, TxDev=25000, RxDev=25000, Preamble 0101 len4, SyncWord 0x2dd42dd4 len4, CRC16 poly 0x90d9 seed 0x0000 MSB whole payload, payload 37B, tx_period 50ms`（`at_command_firmware.c`）。
- 默认功率（代码实际）：SG01 = `POWER_LDO_0402 + POWER_20dBm`；SG01-P = `POWER_DCDC_0402 + POWER_N5dBm`。P 版 `AT+POWERDBM` 显示/设置会 ±`POWER_OFFSET(27dB)`。
- Flash 配置：`CONFIG_FLASH_ADDR=0x0800FC00`，`sizeof(DeviceConfig)`，CRC 校验；CRC 不匹配回默认。
- IRQ 关键位：`IRQ_TX_DONE / IRQ_RX_DONE / IRQ_RX_CRC_ERROR / IRQ_WAKEUP / IRQ_ACK_TIMEOUT`（`PAN312xIrqs`）。
- TX 最小路径：`Flush_TxFifo -> Reset_Modem -> Write_Fifo -> Enter_Tx -> wait TX_DONE(timeout)`。
- RX 最小路径：`IRQ_RX_DONE -> GetRSSI/Get_RxLengthInPacket -> Read_Fifo -> Clear_RxDone_Status`；CRC_ERROR 要单独清。
- DeepSleep 唤醒：重配 SPI/DIO8 -> delay 120us -> 读 `R003` 确认 sleep/deepsleep -> `ClkRcl_Enable` -> `WakeUp_BySpi` -> **全量重初始化 RF + GC1131 + 模式恢复**。
- GC1131（P 版）：TX 前 TRANSMIT，RX 前 RECEIVE，睡眠前 SHUTDOWN；没切模式=常见“功率低/距离短”。
- 关键判断顺序：先 FWID（SPI/复位）-> 再 IRQ（DIO8/回调）-> 再参数一致性（Radio/Pkt/Crc）-> 再 GC1131/功率/链路质量。

## 已知一致性风险（会误导排障）

- `Ai-SG01/STM32F103C8T6-AT-Command`：README 写 `nRST=PB0`，HAL 生效宏 `PB14`（`#else` 分支）；HAL 注释含新旧映射。
- SG01 HAL：`DIO0_CLK_ENABLE` 使能 GPIOB 但引脚宏为 `PA11(GPIOA)`；`DIO10_CLK_ENABLE` 使能 GPIOB 但引脚宏为 `PA12(GPIOA)`（可能被全局 GPIO 时钟掩盖）。
- `Ai-SG01-P/STM32F103C8T6-FreeRTOS-*`（Demo/AT-Command/Single-Carrier）：README 写 `nRST=PB0`，HAL 生效宏为 `PB14`（`#else` 分支）。
- SG01-P AT 代码默认功率为 `POWER_DCDC_0402 + POWER_N5dBm`，与部分 README 文档描述不一致（见 KI-007）；以代码/实测为准。
- `AI8051U-LowPower` 当前未纳入发布基线，排障时不作为对外推荐基线。

## 禁止项（防止误判）

- 禁止在未读 FWID/未看 HAL 引脚宏前下结论“射频参数问题/芯片坏了”。
- 禁止把 P 版 `AT+POWERDBM` 当频谱仪实测功率（含 `POWER_OFFSET=27dB` 上报偏移）。
- 禁止仅凭 README 判定引脚；SG01 存在 README 与 HAL 生效宏冲突（见 `references/known-issues.md`）。
- 禁止把 CRC_ERROR 当“没收到包”；必须区分 RX_DONE 与 CRC_ERROR 并清错误状态。
- 禁止在 DeepSleep 唤醒后只做 `WakeUp_BySpi()` 就认为恢复完成；必须全量重初始化 RF+GC1131+模式。
- 禁止无证据归因“天线/硬件问题”；硬件怀疑只能放在软件证据链排除后，并标“待实测”。
- 禁止顺手重构客户业务代码；只做最小可验证修复。

## Coding Standard

若需要修改本仓库 C 代码，遵循 `ai-thinker-c-coding-standard`：函数 Doxygen 中文注释、命名/格式规范；不要顺手重构无关驱动逻辑。

## 参考（按需加载）

- `references/intake-and-decision-tree.md`：接手问题时先问什么、怎么分流（先看）
- `references/diagnostic-matrix.md`：症状 -> 硬探针 -> 根因 -> 证据
- `references/review-redflags.md`：代码审查红旗/危险模式（先 grep 再读代码）
- `references/param-matrix.md`：两端参数一致性矩阵（收不到/CRC/距离必查）
- `references/porting-checklist.md`：移植/bring-up 勾选清单
- `references/api-quickref.md`：关键 API/常量/IRQ/模式速查
- `references/code-recipes.md`：初始化/TX/RX/IRQ/睡眠唤醒代码配方
- `references/troubleshooting.md`：高频问题清单（现象/根因/证据/修复）
- `references/at-commands.md`：AT 命令速查（排障序列）
- `references/pinout-and-modes.md`：SG01/SG01-P 引脚、GC1131 真值表
- `references/pan312x-api.md`：初始化顺序与 API 细节
- `references/build-and-flash.md`：构建/烧录/串口验证
- `references/casebook.md`：案例模板与典型案例
- `references/known-issues.md`：已知风险与一致性冲突
- `references/report-template.md`：给客户/FAE 的取证模板
