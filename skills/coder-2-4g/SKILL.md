---
name: coder-2-4g
description: Ai-Thinker 2.4G module driver development and troubleshooting guide (SI24R1, BK2425, CI24R1, NRF24L01+). Use when analyzing or porting customer 2.4G projects, reviewing RF register configuration, debugging no TX/RX, MAX_RT, IRQ hang, address mismatch, payload mismatch, power/rate mismatch, CW/MOD certification issues, or adapting NF-01/02/03/04/05 module firmware on STM32/AI8051U/STC15/other MCU. 适用于安信可 2.4G 系列模组（SI24R1/BK2425/CI24R1/NRF24L01+）客户代码排查、驱动移植、寄存器参数对齐、收发/中断/认证测试问题定位。
metadata:
  version: "1.0"
  domain: coder-2-4g
  owner: ai-thinker
  last_verified: "2026-12-30"
---

# Ai-Thinker 2.4G 模组开发与排障指南（SI24R1 / BK2425 / CI24R1 / NRF24L01+）

安信可 2.4G 系列模组驱动仓库：https://github.com/Ai-Thinker-AIoT/Ai-Thinker-2.4G-Driver

本 Skill 面向该仓库参考实现与客户工程（待排查/待移植对象）。目标是给出**可落地、带证据**的结论：将问题定位到芯片型号、引脚/接口、寄存器配置、时序或代码路径，并给出可验证的修复建议。

## 适用边界

- 适用芯片：`SI24R1`、`BK2425`、`CI24R1`、`NRF24L01+`（安信可 NF-01/02/03/04/05 系列模组）。
- 适用场景：驱动移植、双板联调、收发不通/MAX_RT/IRQ 卡死、寄存器配置审查、CW/MOD 认证测试配置、仓库文档与示例维护。
- 关键边界：**模块型号不等于射频芯片**（如 NF-02-PA/PE 历史上存在 SI24R1 与 nRF24L01+ 版本）；寄存器语义相近不代表功率表/接口时序完全相同。
- `CI24R1` 与 SI24R1/BK2425/nRF24L01+ 不是同一套物理接口：CI24R1 为 2-wire DATA 复用（SPI/IRQ 切换）+ 命令控制 CE，不能按 4 线 nRF24 座子直接接线。

## 强制工作方式

收到客户问题后，按此顺序执行；不要跳过 Step 0/1 直接猜根因。

### Step 0 — 建立事实（先问/先查）

最少收集这 7 项，缺一项标“待确认”（模板见 `references/report-template.md`，分流见 `references/intake-and-decision-tree.md`）：

1. 模组/芯片：NF-xx 丝印、实际射频芯片（SI24R1/BK2425/CI24R1/nRF24L01+）、原理图
2. MCU/平台：STM32/AI8051U/STC15/ESP32/其他，SDK/编译器
3. 基线：参考本仓库哪个工程（工程名/是否有改动）
4. 现象：不通/单向/丢包/MAX_RT/IRQ 卡死/只能近距/功率异常/认证 OBW 不过/串口无日志
5. 复现条件：上电即现/偶发/改参后/两板角色/距离/天线/供电
6. 已有证据：寄存器回读值、串口日志、IRQ 电平、SPI 波形、频谱仪截图、实际烧录固件与源码是否一致
7. 两端配置：RF_CH、RF_SETUP、TX_ADDR/RX_ADDR_P0、SETUP_AW、RX_PW_P0、EN_AA、SETUP_RETR、CONFIG(PRIM_RX/PWR_UP/CRC)

### Step 1 — 先跑硬探针（决定主分支）

1. **SPI/寄存器回读探针**：回读 `CONFIG/RF_CH/RF_SETUP/STATUS/TX_ADDR/RX_ADDR_P0` 是否合理  
   - 否 -> SPI/CSN/CE/IRQ/供电/引脚宏/端口模式分支（最高优先级）
2. **角色与模式探针**：TX 侧 `CONFIG.PRIM_RX=0`，RX 侧 `PRIM_RX=1`，`PWR_UP=1`  
   - 否 -> 模式配置分支
3. **参数一致性探针**：两端 RF_CH、air data rate、地址、地址宽度、payload、CRC/AA 规则一致  
   - 否 -> 参数对齐分支
4. **中断/状态探针**：TX 后 `TX_DS/MAX_RT` 是否变化；RX 后 `RX_DR` 是否变化；IRQ 是否被正确等待/清除  
   - 否 -> IRQ/状态机分支
5. **链路质量探针**：重发计数、距离、天线、供电、同频干扰
6. **测试模式探针**（认证场景）：CW 还是 MOD；CE/EN_AA/SETUP_RETR/载荷是否满足连续调制要求

### Step 2 — 静态扫描 + 症状路由

先做静态扫描（`references/review-redflags.md`），再按症状读取对应参考：

| 症状 | 优先读取 | 关键判断 |
|---|---|---|
| SPI 回读异常/全 0x00/0xFF | `references/diagnostic-matrix.md`, `references/porting-checklist.md`, `references/pinout-and-modes.md` | 先确认 CSN/SCK/MOSI/MISO/CE/IRQ/3.3V/共地/端口模式 |
| 两板不通/MAX_RT | `references/param-matrix.md`, `references/diagnostic-matrix.md`, `references/code-recipes.md` | 对齐 RF_CH、速率、地址、宽度、payload、CRC、ACK/RETR |
| IRQ 卡死/一直等待 | `references/review-redflags.md`, `references/troubleshooting.md` | `while(IRQ==1)` 是否无超时；IRQ 引脚/极性/清标志是否正确 |
| 能通但距离短/丢包 | `references/param-matrix.md`, `references/troubleshooting.md` | 功率表是否按实际芯片解释；天线/供电/重发/速率 |
| 认证 OBW/6dB 带宽不过 | `references/param-matrix.md`, `references/code-recipes.md` | CW 不是 MOD；MOD 必须连续载荷、EN_AA/RETR 关闭、CE 常高 |
| CI24R1 完全不通 | `references/pinout-and-modes.md`, `references/known-issues.md` | 是否误按 4 线 nRF 接法；是否 SELSPI/SELIRQ/CE_ON/CE_OFF |
| 移植到新 MCU | `references/porting-checklist.md`, `references/api-quickref.md` | SPI 回读 -> 角色模式 -> TX_DS/RX_DR -> 参数一致性 |

证据采集最少读取客户工程这些位置：

- 主流程：`main.c` / 收发任务 / 中断回调
- 驱动：`*24*.c/.h`（SI24R1/BK2425/CI24R1/nRF24L01P）
- 板级：GPIO/SPI/UART/延时初始化
- 配置：RF_CH/RF_SETUP/CONFIG/SETUP_RETR/地址/payload 宏
- 构建：`.uvproj/.uvprojx/build.*`（确认实际编译对象）

每个结论至少绑定一条证据：`文件:行号` / 串口日志 / 寄存器回读 / IRQ计数 / 波形。

在本仓库根目录执行以下基线对照（按客户芯片选择目录）：

```bash
# SI24R1 配置对照
grep -rn "RF_CH\|RF_SETUP\|SETUP_RETR\|TX_ADDRESS\|SI24R1_ROLE" SI24R1
# BK2425
grep -rn "RF_CH\|RF_SETUP\|SETUP_RETR\|TX_ADDRESS" BK2425
# CI24R1
grep -rn "RF_CH\|RF_SETUP\|SETUP_AW\|TR_ADDRESS\|SELSPI\|CE_ON" CI24R1
# NRF24L01+
grep -rn "RF_CH\|RF_SETUP\|SETUP_RETR\|TX_ADDRESS" NRF24L01P
# IRQ 阻塞等待
grep -rn "while(IRQ" SI24R1 BK2425 CI24R1 NRF24L01P
```

### Step 3 — 输出结论（固定格式）

按 `references/report-template.md` 输出：

```text
## 诊断结论
- 模组/芯片：
- MCU/平台：
- 基线参考：
- 根因等级：高/中/低

## 已确认问题
1. [问题]
   - 证据：path:line / 日志 / 寄存器回读 / 波形
   - 机制：为什么会导致该现象
   - 修复：最小改动
   - 验证：如何确认已修复

## 待确认项
- 需要补充的日志/实测/硬件信息

## 验证步骤
- 寄存器回读 / TX_DS-MAX_RT / RX_DR / 双板 PingPong / 频谱仪
```

置信度规则：

- **高**：代码证据 + 机制一致（可直接复现/可静态证明）
- **中**：代码证据有，但缺实测（如功率/距离/芯片丝印）
- **低**：仅症状推测，必须标“待实测”，不能当唯一结论

## 编程范式 / 移植边界

2.4G 收发芯片为 SPI（或 CI24R1 2-wire）从设备，**不运行客户业务逻辑**；应用逻辑运行在主机 MCU。

两种常见接入方式：

1. **移植仓库驱动（推荐）**：保留寄存器/收发 API 语义，重写板级 GPIO/SPI/延时/串口。
2. **在客户现有驱动上做最小修复**：只修根因，不顺手重构业务逻辑。

最小改动面：

- 必改：引脚宏、GPIO 模式、SPI 收发、CE/CSN/IRQ 控制、延时。
- 按需改：RF 参数、地址/宽度/payload、超时处理、日志。
- 尽量不改：寄存器封装与收发状态机，除非有明确 bug 证据。

## 产品/工程速览

| 芯片 | 典型模组 | 参考工程（本仓库） | 接口要点 |
|---|---|---|---|
| SI24R1 | NF-03/NF-01-S/NF-02-PA/NF-02-SM/NF-02-PE（部分版本） | `SI24R1/AI8051U-Demo`、`SI24R1/STC15W408AS-Demo`、`SI24R1/STM32F103C8T6-FreeRTOS-Demo`、`SI24R1/*Single-Carrier*` | nRF24L01 兼容寄存器；SI24R1 `RF_SETUP` 功率为 3-bit 编码 |
| BK2425 | NF-04/NF-04-MI | `BK2425/STC15W408AS-Demo` | 寄存器兼容 nRF24 系列；功率档需以 BK2425 数据手册为准 |
| CI24R1 | NF-05/NF-05-S | `CI24R1/STC15W408AS-Demo` | 2-wire DATA 复用，`SELSPI/SELIRQ` 切换，`CE_ON/CE_OFF` 命令控制 CE |
| NRF24L01+ | NF-01-N/NF-02-PA/NF-02-PE（部分版本） | `NRF24L01P/STC15W408AS-Demo` | `RF_SETUP` 功率为 2-bit（0dBm/-6/-12/-18dBm） |

## 关键事实（排障时优先核对）

- 公共地址/宽度/payload 必须两端一致：`TX_ADDR`、`RX_ADDR_P0`、`SETUP_AW`、`RX_PW_P0`（固定宽度场景）、CRC/EN_AA 策略。
- 频率：`F0 = 2400 + RF_CH(MHz)`；两端 `RF_CH` 与 air data rate 必须一致。
- `CONFIG`：`PRIM_RX=1` 接收，`PRIM_RX=0` 发送；`PWR_UP=1` 上电工作；CRC 位需按项目一致。
- `STATUS`：`RX_DR=0x40`、`TX_DS=0x20`、`MAX_RT=0x10`；处理后需写 1 清除对应标志。
- `SETUP_RETR`：高 4 位 ARD，`delay = (ARD + 1) * 250us`；低 4 位 ARC 为重发次数。`0x1A` 表示 500us/10 次，`0x0A` 表示 250us/10 次。
- SI24R1 `RF_SETUP`（常见 1Mbps/2Mbps 场景）：`0x07`=1Mbps/+7dBm，`0x0F`=2Mbps/+7dBm；同值在 nRF24L01+ 上功率含义不同（`0x07` 对应 1Mbps/0dBm，`0x0F` 对应 2Mbps/0dBm）。
- CI24R1 默认示例使用 2480MHz（`RF_CH=80`）、2Mbps、地址 `0A 01 07 0E 10`、软件 SPI + IRQ 线复用；STC15 示例时钟为 11.0592MHz（与其他 STC15 示例不同）。
- CW/MOD 认证：CW 只能测载波/频偏/杂散，不用于占用带宽；MOD 测带宽时需连续调制载荷，关闭自动应答/重发，CE 保持高电平。
- 关键判断顺序：先寄存器回读（SPI/接口）-> 再模式/IRQ（CONFIG/STATUS/CE）-> 再参数一致性（CH/ADDR/RATE/CRC/PW）-> 再功率/链路质量/测试模式。

## 已知一致性风险（会误导排障）

- SI24R1/nRF24L01+/BK2425/CI24R1 的 `RF_SETUP` 功率编码不完全一致；不要跨芯片套用“dBm 注释”。
- CI24R1 不是 nRF24L01+ 的 4 线直插替代；误接会表现为 SPI 回读异常或完全不通。
- 部分 STC15 示例的 `while(IRQ == 1);` 无超时保护；模块未接、SPI 不通或配置错误时会卡死。
- 部分示例头文件 guard 沿用 `__nRF24L01P__` 命名（历史遗留）；移植时应避免同名 guard 冲突。
- AI8051U 示例需要正确配置端口模式（`P1M1/P1M0` 等）；否则软件 SPI 读写会异常。
- CI24R1 示例中 `SETUP_AW` 注释与写值存在历史歧义（注释写“4 字节”但代码写 `0x03`，且地址宽度宏为 5）；以实际地址宽度宏和芯片手册确认为准。
- NF-02-PA/PE 可能对应不同射频芯片版本；不能仅凭模块型号决定功率表和驱动分支。

## 禁止项

- 禁止在未回读寄存器/未确认芯片型号前下结论“模块坏了/射频参数问题”。
- 禁止跨芯片套用 `RF_SETUP` 功率 dBm 注释。
- 禁止把 CW 单载波结果当作占用带宽/6dB 带宽合格依据。
- 禁止把 `MAX_RT` 简单归因为“距离远”；先查地址、通道、速率、ACK、payload、CE 时序。
- 禁止无超时地阻塞等待 IRQ 作为最终产品方案。
- 禁止无证据归因“天线/硬件问题”；硬件怀疑放在软件证据链排除后，并标“待实测”。
- 禁止顺手重构客户业务代码；只做最小可验证修复。

## Coding Standard

若需要修改本仓库 C 代码，遵循 `ai-thinker-c-coding-standard`：函数 Doxygen 中文注释、命名/格式规范；不要顺手重构无关驱动逻辑。

## 参考（按需加载）

- `references/intake-and-decision-tree.md`：接手问题先问什么、怎么分流（先看）
- `references/diagnostic-matrix.md`：症状 -> 硬探针 -> 根因 -> 证据
- `references/review-redflags.md`：代码审查红旗/危险模式（先 grep 再读代码）
- `references/param-matrix.md`：两端参数一致性矩阵与芯片差异
- `references/porting-checklist.md`：移植/bring-up 勾选清单
- `references/api-quickref.md`：关键寄存器/命令/API 速查
- `references/code-recipes.md`：初始化/TX/RX/CW/MOD 代码配方
- `references/troubleshooting.md`：高频问题清单（现象/根因/证据/修复）
- `references/pinout-and-modes.md`：芯片/平台接线与模式说明
- `references/build-and-flash.md`：构建/烧录/串口验证
- `references/casebook.md`：典型案例与新增模板
- `references/known-issues.md`：已知风险与一致性冲突
- `references/report-template.md`：给客户/FAE 的取证模板
