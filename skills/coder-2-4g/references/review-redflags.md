# 代码审查红旗清单（先 grep，再读代码）

> 用于快速扫描客户工程。命中红旗不等于最终根因，但必须进入对应分支验证。

## P0 — 直接导致不通/卡死

| 红旗 | 怎么查 | 为什么致命 | 下一步 |
|---|---|---|---|
| 没有寄存器回读/自检 | `grep -rn "Read_Reg\|Read_Buf" .` 无有效调用 | SPI/接口不通时后面全是误导 | 先回读 `CONFIG/RF_CH/RF_SETUP/TX_ADDR` |
| TX/RX 地址不一致 | 对比 `TX_ADDR` 与 `RX_ADDR_P0` 写值 | 接收端收不到包；ACK 也可能失败 | 两端 dump 地址与 `SETUP_AW` |
| RF_CH 或速率不一致 | 对比两端 `RF_CH`、`RF_SETUP` 速率位 | 完全不通 | 统一后再测 |
| IRQ 阻塞无超时 | `grep -rn "while(IRQ" .` | 模块未接/SPI错/配置错时主循环卡死 | 加超时、错误码、恢复路径 |
| IRQ 标志不清 | 查 `TX_DS/MAX_RT/RX_DR` 是否写 1 清除 | 状态机卡住，后续收发异常 | 发送/接收后按 STATUS 处理并清标志 |
| CI24R1 按 nRF24 4 线接法使用 | 查是否有独立 CE 引脚控制且无 `SELSPI/SELIRQ/CE_ON/CE_OFF` | 接口协议不匹配，回读/收发异常 | 对照 CI24R1 2-wire 接口与命令 |
| CE 时序错误 | RX 模式 CE 未常高；TX 未按流程拉高 | RX 不监听或 TX 不发射 | 核对 `*_RX_Mode/*_TX_Mode/*_TxPacket` |
| 角色两端相同 | 两端都 TX 或都 RX | 不会互通 | 明确一发一收或 PingPong 状态机 |

## P1 — 导致 MAX_RT/丢包/距离短

| 红旗 | 影响 | 处理 |
|---|---|---|
| 跨芯片套用 `RF_SETUP` 功率注释 | 实际功率与预期不符 | 按实际芯片数据手册解码（SI24R1 3-bit，nRF24L01+ 2-bit） |
| `SETUP_RETR` 误解 | 重发间隔/次数不符合预期 | ARD 高4位：`(ARD+1)*250us`；ARC 低4位：重发次数 |
| 固定长度 payload 不一致 | RX 不收或数据错 | 统一 `RX_PW_P0` 与发送长度 |
| ACK 开关两端不一致 | MAX_RT 或发送方误判 | 对齐 `EN_AA`/`EN_RXADDR`/发送命令策略 |
| AUTO_ACK 开但对端 RX 未配置正确地址 | MAX_RT | 先保证 RX_P0/TX_ADDR/AW 一致 |
| RF_CH 只看十进制注释 | 频率配错 | 以寄存器值换算 `2400+RF_CH` |
| CI24R1 `SETUP_AW` 注释与值冲突 | 地址宽度可能误配 | 以 `TR_ADR_WIDTH`、实际地址长度和手册确认为准 |
| SPI/端口模式未初始化（AI8051U） | 读写异常 | 配置 `P1M1/P1M0` 等端口模式 |
| 忙等无超时且无错误恢复 | 卡死后无法自恢复 | 加超时、清 FIFO、清状态、返回错误码 |
| 发送前不清 MAX_RT/TX_DS | 旧状态误判 | 发包前清 `STATUS`；必要时 `FLUSH_TX` |
| 接收后不清 RX_DR/不 flush | 重复读旧包/状态异常 | 读包后清 `RX_DR`，必要时 `FLUSH_RX` |

## P2 — 认证/维护类

| 红旗 | 影响 | 处理 |
|---|---|---|
| 用 CW 测占用带宽 | 结论无效（CW 谱线很窄） | MOD 连续调制，伪随机载荷，CE 常高 |
| MOD 逐包突发发送 | 扫频仪测不准 | 关闭 EN_AA/RETR，持续填 TX FIFO |
| 头文件 guard 冲突（如多个 `__nRF24L01P__`） | 编译包含错头文件 | 统一命名或按芯片区分 guard |
| 注释与寄存器值不一致 | 误导后续排障 | 以回读/手册为准修正文档和注释 |
| 改了宏但未确认实际编译文件 | “改了没生效” | 检查 `.uvproj/.uvprojx/build.*` 源文件列表 |
| CI24R1 时钟照搬 22.1184MHz | 定时/串口异常 | CI24R1 STC15 示例为 11.0592MHz（按工程确认） |

## 快速 grep 包

```bash
# 配置
grep -rn "RF_CH\|RF_SETUP\|SETUP_RETR\|EN_AA\|SETUP_AW\|RX_PW_P0\|TX_ADDR\|RX_ADDR_P0\|CONFIG" .

# 收发与状态
grep -rn "TxPacket\|RxPacket\|TX_DS\|MAX_RT\|RX_DR\|STATUS\|FLUSH_TX\|FLUSH_RX" .

# 阻塞与中断
grep -rn "while(IRQ" .

# CI24R1
grep -rn "SELSPI\|SELIRQ\|CE_ON\|CE_OFF\|W_TX_PAYLOAD_NOACK" .

# 角色/测试模式
grep -rn "ROLE_TX\|ROLE_RX\|TEST_MODE\|CW_Mode\|Continuous_Tx_Test" .
```
