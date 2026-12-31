# 参数一致性矩阵（两端/芯片差异）

> 用于“能回读但收不到 / MAX_RT / 丢包 / 距离短 / 认证异常”排查。  
> 原则：**先比实际生效值（回读/日志），再比宏定义**。

## 1. 必须两端一致（固定宽度、同 ACK 策略）

| 字段 | 参考（SI24R1 STC15 Demo） | 影响 | 必须一致 | 怎么核对 |
|---|---:|---|---:|---|
| `RF_CH` | `40` (2440MHz) | 频率错=完全不通 | 是 | 回读 `RF_CH`；看 `TX/RX Mode` 写值 |
| air data rate | `2Mbps`（`RF_SETUP` 相关位） | 速率错=完全不通 | 是 | 解码 `RF_SETUP` |
| `TX_ADDR` | `0A 01 07 0E 01` | 地址错=不通/MAX_RT | 是 | 回读/代码 |
| `RX_ADDR_P0` | 与 `TX_ADDR` 相同 | ACK 或接收地址错 | 是 | 回读/代码 |
| `SETUP_AW` | `0x03`（5 字节） | 地址宽度错=不通 | 是 | 回读/代码 |
| `RX_PW_P0` | `32` | 固定长度不匹配=收不到/错包 | 是（固定长） | 回读/代码 |
| CRC 配置 | `CONFIG` 16-bit CRC（示例 `0x0E/0x0F`） | CRC 不兼容=丢包 | 是 | 回读 `CONFIG` |
| EN_AA | pipe0 开 `0x01`（示例） | ACK 期望不一致=MAX_RT | 通常是 | 回读 `EN_AA` |
| SETUP_RETR | `0x0A`(250us/10) 或 `0x1A`(500us/10) | 重发行为不同 | 通常是 | 回读 `SETUP_RETR` |

## 2. 可不同但必须正确

| 字段 | 说明 |
|---|---|
| `CONFIG.PRIM_RX` | TX 端应 0，RX 端应 1 |
| CE 电平 | RX 期间高；TX 发包时脉冲/按流程拉高 |
| IRQ 处理方式 | 轮询/中断均可，但必须清标志且有超时 |
| 串口/日志 | 不影响空口，但影响定位 |
| CI24R1 CE 控制 | 用 `CE_ON/CE_OFF` 命令，不是独立 CE 引脚电平 |

## 3. 芯片差异矩阵（重点）

| 项目 | SI24R1 | nRF24L01+ | BK2425 | CI24R1 |
|---|---|---|---|---|
| 接口 | SPI + CE + IRQ | SPI + CE + IRQ | SPI + CE + IRQ（兼容） | 2-wire DATA 复用 + CSN/SCK，CE/IRQ 通过命令切换 |
| 地址示例（仓库） | `0A 01 07 0E 01` | `0A 01 07 0E 01` | `0A 01 07 0E 01` | `0A 01 07 0E 10` |
| RF_CH 示例 | 40 / 75 / 100 | 40 | 40 | 80 |
| RF_SETUP 示例 | `0x07`/`0x0F` | `0x0F`（仓库示例） | `0x0F` | `0x0D`（仓库示例） |
| 功率编码 | 3-bit（SI24R1 表） | 2-bit（0/-6/-12/-18dBm） | 芯片专用，勿套 SI24R1 | 芯片专用，需手册确认 |
| SETUP_AW 示例 | `0x03`（5B） | `0x03`（5B） | `0x03`（5B） | 代码 `0x03`，注释“4 字节”有歧义（KI） |
| STC15 时钟示例 | 22.1184MHz | 22.1184MHz | 22.1184MHz | 11.0592MHz |

## 4. `RF_SETUP` 解码提醒

### 通用速率位（nRF24 兼容语义）

| `RF_DR_LOW(bit5)` | `RF_DR_HIGH(bit3)` | 速率 |
|---:|---:|---|
| 0 | 0 | 1Mbps |
| 0 | 1 | 2Mbps |
| 1 | 0 | 250kbps（部分芯片文档写 250k/256k） |
| 1 | 1 | 保留/非法（按芯片手册） |

### SI24R1 常用功率（3-bit，仓库/头文件约定）

| RF_PWR[2:0] | 典型值 |
|---:|---:|
| 111 | +7 dBm |
| 110 | +4 dBm |
| 101 | +3 dBm |
| 100 | +1 dBm |
| 011 | 0 dBm |
| 010 | -4 dBm |
| 001 | -6 dBm |
| 000 | -12 dBm |

### nRF24L01+ 常用功率（2-bit）

| RF_PWR[1:0] | 典型值 |
|---:|---:|
| 11 | 0 dBm |
| 10 | -6 dBm |
| 01 | -12 dBm |
| 00 | -18 dBm |

> 这就是为什么 `0x0F` 在 SI24R1 示例里常被解释为 2Mbps/+7dBm，而在 nRF24L01+ 里是 2Mbps/0dBm。

## 5. CW/MOD 测试参数

| 模式 | 目的 | 关键配置 | 常见错误 |
|---|---|---|---|
| CW | 载波功率/频偏/杂散 | `CONT_WAVE=1`、`PLL_LOCK=1`、CE 高、进入 TX 后持续载波 | 用 CW 去测占用带宽 |
| MOD | 占用带宽/6dB/PSD | 关闭 EN_AA/RETR，CE 常高，持续填 TX FIFO 伪随机数据 | 逐包发送导致突发、频谱仪测不准 |

## 6. 现场快速对比命令

```bash
# 对比两端配置宏
grep -n "RF_CH\|RF_SETUP\|SETUP_RETR\|EN_AA\|TX_ADR_WIDTH\|TX_PLOAD_WIDTH\|TX_ADDRESS" <project>

# 对比状态处理
grep -n "TX_DS\|MAX_RT\|RX_DR\|STATUS\|FLUSH_TX\|FLUSH_RX" <project>

# 对比 IRQ 等待
grep -n "IRQ" <project>
```
