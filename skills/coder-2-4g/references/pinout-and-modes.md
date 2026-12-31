# 接线与模式说明（按芯片/平台）

> 以仓库参考工程与实际原理图为准。改引脚只改头文件宏，不散改业务逻辑。

## 1. 通用 6 引脚（SI24R1 / BK2425 / NRF24L01+）

| 信号 | 方向 | 说明 |
|---|---|---|
| VCC | 电源 | 3.3V（不要 5V） |
| GND | 电源 | 共地 |
| CE | MCU 输出 | 收发模式控制/发射触发 |
| CSN | MCU 输出 | SPI 片选，低有效 |
| SCK | MCU 输出 | SPI 时钟 |
| MOSI | MCU 输出 | 主机输出 |
| MISO | MCU 输入 | 主机输入 |
| IRQ | MCU 输入 | 中断输出，通常开漏，需上拉/按板卡处理 |

## 2. CI24R1 2-wire 接口（重点差异）

| 信号 | 说明 |
|---|---|
| CSN | 片选 |
| SCK | 时钟 |
| DATA | 数据线复用：SPI 模式/MOSI-MISO 复用/IRQ 输出切换 |
| IRQ | 通过 `SELIRQ` 切换到 DATA 输出观察（参考示例） |
| CE | 通过 `CE_ON/CE_OFF` 命令控制 |

仓库 STC15 示例（`CI24R1/STC15W408AS-Demo`）：

| CI24R1 信号 | STC15W408AS |
|---|---|
| CSN | P1.5 |
| SCK | P1.2 |
| DATA（MOSI/IRQ 复用） | P1.0 |
| KEY1/KEY2 | P3.0/P3.1 |
| LED3/LED4 | P1.6/P3.5 |

> 不能把 CI24R1 当 nRF24L01+ 4 线模块直插。

## 3. STC15 + SI24R1/BK2425/NRF24L01+（仓库示例）

| 模组信号 | STC15W408AS |
|---|---|
| CE | P1.4 |
| CSN | P1.5 |
| SCK | P1.2 |
| MOSI | P1.3 |
| MISO | P1.0 |
| IRQ | P1.1 |

时钟：
- SI24R1/BK2425/NRF24L01+ STC15 示例：22.1184MHz
- CI24R1 STC15 示例：11.0592MHz

## 4. AI8051U + SI24R1（仓库示例）

| SI24R1 信号 | AI8051U |
|---|---|
| CE | P1.4 |
| CSN | P1.5 |
| SCK | P1.2 |
| MOSI | P1.3 |
| MISO | P1.0 |
| IRQ | P1.1 |
| UART TXD/RXD | P3.7 / P3.6 |
| LED | P2.0（示例） |

注意：AI8051U 需要配置端口模式（如 `P1M1/P1M0`，`P2M1/P2M0`，`P3M1/P3M0`）。

## 5. STM32F103C8T6 + SI24R1（仓库示例）

| SI24R1 信号 | STM32F103C8T6 | 说明 |
|---|---|---|
| CSN | PA4 | 软件 SPI 片选 |
| SCK | PA5 | 软件 SPI 时钟 |
| MISO | PA6 | 输入 |
| MOSI | PA7 | 输出 |
| CE | PA11 | 输出（需按转接板飞线） |
| IRQ | PB0 | 输入，上拉 |
| USART1 TX/RX | PA9 / PA10 | 115200 |
| LED1/LED2 | PC13 / PA8 | 心跳/收发指示 |

## 6. 模式说明

| 模式 | 关键配置 | 用途 |
|---|---|---|
| RX | `CONFIG.PWR_UP=1, PRIM_RX=1`，CE 高 | 持续接收 |
| TX | `CONFIG.PWR_UP=1, PRIM_RX=0`，写 payload 后 CE 脉冲/高 | 发包 |
| CW（单载波） | `CONT_WAVE=1`，`PLL_LOCK=1`，CE 高 | 载波功率/频偏/杂散 |
| MOD（连续调制） | 关闭 EN_AA/RETR，CE 高，持续填 TX FIFO 伪随机数据 | 占用带宽/6dB/PSD |

## 7. 认证注意

- CW 不是占用带宽测试模式。
- MOD 不能用“逐包发送”代替连续调制。
- 频谱仪参数（RBW/VBW/Span/Detector/Attenuation）需与测试要求一致。
