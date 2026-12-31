# 接手客户问题：最少信息 + 决策树

## A. 最少信息（缺失就先补）

```text
1. 模组/芯片：NF-xx 丝印、实际射频芯片（SI24R1 / BK2425 / CI24R1 / NRF24L01+）、原理图/采购链接
2. MCU/平台：STM32/AI8051U/STC15/ESP32/其他，SDK/HAL/编译器版本
3. 基线：参考本仓库哪个工程（工程名/是否有改动）
4. 现象：不通/单向/丢包/MAX_RT/IRQ 卡死/只能近距/功率异常/认证 OBW 不过/串口无日志
5. 复现条件：上电即现/偶发/改参后/两板角色/距离/天线/供电/温度
6. 已有证据：寄存器回读值、串口日志、IRQ 电平、SPI 波形、频谱仪截图、实际烧录固件与源码是否一致
7. 两端配置：RF_CH、RF_SETUP、TX_ADDR/RX_ADDR_P0、SETUP_AW、RX_PW_P0、EN_AA、SETUP_RETR、CONFIG(PRIM_RX/PWR_UP/CRC)
8. 板卡差异：是否自制板、3.3V 供电质量、天线型号、地线、是否改过引脚/模块版本
```

## B. 决策树（按顺序）

### 节点 0：能回读寄存器吗？

执行：上电初始化后回读 `CONFIG`、`RF_CH`、`RF_SETUP`、`TX_ADDR`、`RX_ADDR_P0`、`STATUS`。

- **否（全 0x00/0xFF/随机/与写入不符）** -> `SPI/引脚/供电` 分支
  - 查 CSN/SCK/MOSI/MISO/CE/IRQ 引脚宏与原理图
  - 查 SPI 模式/时序（软件 SPI 位序、时钟空闲电平、CSN 片选包裹）
  - 查 3.3V 供电、共地、去耦；模块是否 5V 误供电
  - 查 MCU 端口模式：AI8051U 必须配置 `P1M1/P1M0`；STM32 IRQ 应上拉/输入
  - CI24R1：确认是否先 `SELSPI`，是否误按 4 线 nRF24 座子接线
  - 需要证据：逻辑分析仪看 CSN/SCK/MOSI/MISO，万用表量 VCC

- **是（回读值合理）** -> 节点 1

### 节点 1：角色与模式正确吗？

- **TX 侧**：`CONFIG` 应为发送模式（`PWR_UP=1, PRIM_RX=0`，如 `0x0E/0x5E` 视 CRC/掩码而定）
- **RX 侧**：`CONFIG` 应为接收模式（`PWR_UP=1, PRIM_RX=1`，如 `0x0F`）
- CE 在 RX 模式下应保持高；TX 模式下按发包流程拉高触发

异常 -> 模式配置分支：检查 `*_RX_Mode()/*_TX_Mode()`、`CONFIG` 写值、CE 时序。

### 节点 2：两端关键参数一致吗？

执行：两端分别 dump `RF_CH/RF_SETUP/SETUP_AW/SETUP_RETR/EN_AA/RX_PW_P0/TX_ADDR/RX_ADDR_P0/CONFIG`。

- **不一致** -> 参数对齐分支（见 `param-matrix.md`）
  - RF_CH 不同：完全不通
  - air data rate 不同：完全不通
  - 地址或地址宽度不同：完全不通
  - 固定长度时 RX_PW_P0 与发送长度不匹配：收不到/数据错
  - CRC/AA 配置不兼容：MAX_RT 或丢包

- **一致** -> 节点 3

### 节点 3：TX 有 TX_DS/MAX_RT 吗？RX 有 RX_DR 吗？

- **TX 侧一直等 IRQ，不返回** -> IRQ/超时分支
  - IRQ 引脚是否接对、是否开漏需上拉
  - 是否有超时保护；无超时会卡死主循环
  - STATUS 是否被清除；中断标志写 1 清除
- **TX 侧得到 MAX_RT** -> ACK/链路分支
  - RX 端是否开机、是否同通道同地址同速率
  - EN_AA/SETUP_RETR 是否匹配
  - 距离/天线/供电/干扰
- **TX_DS 正常但 RX 无 RX_DR** -> RX 配置/模式分支
  - RX 是否停留在 RX 模式且 CE 为高
  - RX_PW_P0/动态长度配置
  - RX_ADDR_P0 是否与 TX_ADDR 一致
- **RX_DR 有但数据错** -> payload/字节序/缓冲区分支

### 节点 4：能通但距离短/丢包高

- 先确认实际芯片型号，再核对 `RF_SETUP` 功率编码（SI24R1 3-bit 与 nRF24L01+ 2-bit 不同）
- 检查天线/匹配/供电纹波/地线/模块版本
- 检查数据速率与重发参数：低速率通常更稳；重发间隔需覆盖 ACK 往返时间
- 记录 RSSI/丢包率/距离/供电方式

### 节点 5：认证 OBW/6dB 带宽不过

- **CW 模式**：只有单根谱线，占用带宽极窄，不能用于占用带宽合格判据
- **MOD 模式**：必须连续调制载荷（伪随机），CE 常高，关闭 EN_AA/SETUP_RETR；不能逐包通断突发
- 确认中心频率、RBW/VBW/Span、衰减、校准状态
- 确认 `RF_SETUP` 实际写值与目标速率/功率一致

### 节点 6：CI24R1 特有问题

- 是否调用 `SELSPI` 进入 SPI 模式、读 IRQ 前是否按需要切换
- CE 是否通过 `CE_ON/CE_OFF` 命令控制（而非独立 CE 引脚）
- `SETUP_AW` 写值与 `TR_ADR_WIDTH` 是否一致（仓库示例存在注释与值冲突，见 known-issues）
- 时钟：STC15 CI24R1 示例使用 11.0592MHz，不能照搬其他 22.1184MHz 工程

## C. 输出要求

每次诊断至少给：

1. 根因（1 句话）
2. 证据（`path:line` / 日志 / 寄存器回读 / 波形）
3. 机制（为什么导致现象）
4. 最小修复
5. 验证步骤
6. 置信度（高/中/低）和待实测项
