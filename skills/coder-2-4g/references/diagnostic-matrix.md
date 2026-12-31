# 诊断决策矩阵（2.4G / nRF24 兼容系列）

> 先拿硬事实，再按矩阵收敛。每条结论必须绑定证据（文件:行 / 寄存器回读 / 日志 / 波形 / 频谱图）。

## 0. 硬探针

| 探针 | 通过标准 | 不通过时主分支 |
|---|---|---|
| 寄存器回读 | `CONFIG/RF_CH/RF_SETUP/TX_ADDR/RX_ADDR_P0` 回读与写入一致 | SPI/CSN/CE/IRQ/供电/端口模式/CI24R1 接口 |
| 角色模式 | TX: `PRIM_RX=0,PWR_UP=1`；RX: `PRIM_RX=1,PWR_UP=1` 且 CE 高 | 模式配置/CE 时序 |
| 参数一致性 | 两端 CH/速率/地址/宽度/payload/CRC/AA 规则一致 | 参数对齐 |
| TX 状态 | 发包后 `TX_DS` 或 `MAX_RT` 置位；`STATUS` 可清除 | IRQ/ACK/链路 |
| RX 状态 | 发包侧 TX_DS 后，RX 侧 `RX_DR` 置位并可读出 payload | RX 模式/地址/宽度/CRC |
| P 版功率/认证 | 频谱仪实测与目标一致；MOD 连续调制 | 测试模式/功率编码/供电 |

## 1. 症状 -> 鉴别检查 -> 根因

| 症状 | 先查（高收益） | 常见根因 | 关键证据 |
|---|---|---|---|
| 回读全 0x00/0xFF/随机 | CSN/SCK/MISO/MOSI/CE/IRQ 接线；SPI Mode0/位序；3.3V 共地 | 引脚宏错、端口模式错、SPI 没初始化、模块没供电、CI24R1 误按 4 线接 | `*24*.h` 引脚宏；逻辑分析仪；回读 dump |
| FWID/寄存器能读但两板不通 | 两端 `RF_CH/RF_SETUP/ADDR/AW/PW/CRC/AA`；RF mode；CE | 参数不一致、RX 未进入接收、CE 未拉高 | 配置 dump；`*_RX_Mode/*_TX_Mode` |
| TX 后一直卡住 | IRQ 接线/极性；是否有超时；STATUS 是否变化 | `while(IRQ==1)` 无超时、IRQ 不触发、模块未响应 | `TxPacket`；IRQ 电平；STATUS |
| MAX_RT 持续出现 | RX 是否在线；地址/CH/速率/CRC/宽度；AA/ARC/ARD | 对端没收、参数不一致、ACK 配置不匹配、距离/干扰 | TX STATUS/OBSERVE_TX；RX 侧计数 |
| TX_DS 正常但 RX 无 RX_DR | RX `PRIM_RX/CE`；RX_ADDR_P0/TX_ADDR；RX_PW_P0；CRC/AA | RX 未就绪、地址错、payload 宽度错、CRC 错包被丢 | RX STATUS/FIFO；两端配置 dump |
| 有 RX_DR 但数据错 | payload 长度、字节序、缓冲区清理、CRC 配置 | 读错长度、旧数据未清、两端 payload 不一致 | FIFO 读取代码；payload dump |
| 近距离通、距离很短 | 实际芯片型号；RF_SETUP 功率编码；天线/供电；速率 | 跨芯片套用功率表、供电不足、天线不良、速率过高 | 模组丝印；RF_SETUP 解码；频谱仪/RSSI |
| 只能单向通 | 两板角色；地址写法；RX/TX 模式切换；ACK 设置 | 一板仍在 TX/RX、地址只写了一侧、ACK 期望不一致 | 两端 CONFIG/ROLE；日志 |
| CI24R1 完全不通 | 是否 `SELSPI`；DATA 线复用；CE 用 `CE_ON/CE_OFF`；地址宽度 | 按 nRF24 4 线接法、未切换 SPI/IRQ 模式、AW 注释歧义 | CI24R1 HAL；接线图；寄存器回读 |
| OBW/6dB 带宽不过 | 是否 CW；若 MOD 是否连续载荷/CE 常高/EN_AA=0/RETR=0 | 用 CW 测带宽、逐包突发、频谱仪设置不当 | RF_SETUP/CONFIG/CE 时序；频谱仪截图 |
| AI8051U/STC15 SPI 异常 | 端口模式、时钟、UART 引脚复用、软件 SPI 延时 | P1M1/P1M0 未配、时钟不对、IRQ/MISO 输入模式错 | 端口模式代码；示波器 |

## 2. 最小证据包

```text
[基本信息]
- 模组/芯片：NF-xx / SI24R1|BK2425|CI24R1|NRF24L01+
- MCU/板卡：
- 基线工程：
- 现象：
- 复现条件：

[探针结果]
- CONFIG/RF_CH/RF_SETUP 回读：
- TX_ADDR/RX_ADDR_P0 回读：
- STATUS (TX_DS/MAX_RT/RX_DR)：
- IRQ 电平/是否超时：
- RSSI/RPD（若有）：

[代码证据]
- HAL/引脚：path:line
- SPI 读写：path:line
- TX/RX 模式：path:line
- 参数宏：path:line
- IRQ 等待/清标志：path:line

[结论]
- 根因：
- 置信度：高/中/低
- 修复：
- 验证：
```

## 3. 置信度规则

- **高**：代码证据 + 机制一致（如两端 RF_CH 不同且回读一致）。
- **中**：代码证据存在，但缺实测（如功率编码可疑但未上频谱仪）。
- **低**：仅症状推测（如怀疑天线/供电），必须标“待实测”。

禁止无证据下结论“模块坏了”或“射频参数问题”。
