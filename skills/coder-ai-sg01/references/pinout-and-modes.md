# 引脚、模式与模块差异（Ai-SG01 / Ai-SG01-P）

> 以仓库参考工程源码为准。改引脚只改 HAL/BSP 头文件里的宏，不要散改业务层。  
> **排障铁律：以实际原理图 + 实际编译的 HAL 宏 + 实际烧录工程为准，不要只信 README/注释。**

## 1. 模块差异（必须先确认）

| 项目 | Ai-SG01 | Ai-SG01-P |
|---|---|---|
| RF 前端 | 无 | GC1131（PA/LNA） |
| 射频芯片 | PAN3120 | PAN3120 |
| nRST（STM32 AT 工程生效宏） | **PB14**（`Ai-SG01/STM32F103C8T6-AT-Command/PAN312x_Hal.c` 生效 `#else`） | **PB14**（`Ai-SG01-P/.../PAN312x_Hal.c` 生效宏） |
| nRST（仓库 README 文字） | **PB0**（与生效宏冲突，KI-001） | PB14（与宏一致） |
| DIO8/IRQ | PB1，EXTI 上升沿 | PB1，EXTI 上升沿 |
| DIO0/DIO1/DIO2/DIO9/DIO10（STM32 AT） | DIO0=PA11, DIO1=PB0, DIO2=PA0, DIO10=PA12, DIO9未用（生效宏） | P 版 AT 中 DIO0/DIO2/DIO9/DIO10 未启用；DIO1=PA0 宏存在；RF 前端占用控制脚 |
| GC1131 控制脚 | 无 | CPS=PB0, CSD=PB11, CTX=PAN312x GPIO2（模块内部 GPIO，由 PAN312x 寄存器控制） |
| 功率上报 | 芯片设定值 | `AT+POWERDBM` = 芯片设定值 + `POWER_OFFSET 27dB`（上报口径） |
| 初始化 | `bsp_Init()` + PAN312x 初始化 | 还需 `bsp_InitGC1131()`，并在模式切换时调 `PAN312x_GC1131_Set_Mode()` |

**刷错固件/错配后果（高频）：**
- P 板刷 SG01 固件：GC1131 不受控、TX 无 PA、距离极短；引脚映射也可能不匹配。
- SG01 板刷 P 固件：会驱动不存在的 GC1131 控制路径，DIO 引脚映射不一致。
- 只改了 README 没改宏：编译行为不变，现场按文档接线会误判。

## 2. STM32 参考引脚（以生效宏为准）

### 2.1 Ai-SG01（`Ai-SG01/STM32F103C8T6-AT-Command/PAN312x/PAN312x_Hal.c`）

生效分支：`#else`（文件中前面有 `#if 0` 旧映射块）。

| 信号 | STM32F103C8T6 | 方向/模式 | 证据/备注 |
|---|---|---|---|
| SPI1_CSN | PA4 | 推挽输出，空闲高 | `PAN312x_SPIx_CSN_*` |
| SPI1_SCK | PA5 | SPI1 |  |
| SPI1_MISO | PA6 | SPI1 |  |
| SPI1_MOSI | PA7 | SPI1 |  |
| nRST | **PB14** | 推挽输出，低有效 | 生效宏 `PAN312x_RESET_PIN=GPIO_PIN_14`；**README 冲突写 PB0** |
| DIO8 / IRQ | PB1 | EXTI 上升沿输入 | `PAN312x_DIO8_INPUT()` |
| DIO0 | PA11 | GPIO | `PAN312x_DIO0_GPIO=GPIOA, PIN_11`；**但 DIO0_CLK_ENABLE 宏写了 GPIOB（可疑）** |
| DIO1 | PB0 | GPIO | GPIOB/PB0 |
| DIO2 | PA0 | GPIO | GPIOA/PA0 |
| DIO10 | PA12 | GPIO | `PAN312x_DIO10_GPIO=GPIOA, PIN_12`；**但 DIO10_CLK_ENABLE 宏写了 GPIOB（可疑）** |
| DIO9 | 未使用 | — | `#if 0` 旧块里有 PA12，生效块未启用 |
| USART1_TX/RX | PA9 / PA10 | 115200 8N1 | BSP |
| GREEN_LED / BLUE_LED | PA8 / PB15 | 输出 | BSP |
| SWD | PA13 / PA14 | 调试 |  |

**已知风险（必须现场确认）：** DIO0/DIO10 的“时钟使能端口宏”和“引脚端口宏”不一致；`PAN312x_Set_AllGPIO_Analog()` 会统一开 GPIOA/B 时钟，可能掩盖问题。若客户 GPIO 控制异常，优先核对这里。

### 2.2 Ai-SG01-P（`Ai-SG01-P/STM32F103C8T6-AT-Command/PAN312x/PAN312x_Hal.c`）

| 信号 | STM32F103C8T6 | 方向/模式 | 证据/备注 |
|---|---|---|---|
| SPI1_CSN | PA4 | 推挽输出，空闲高 |  |
| SPI1_SCK | PA5 | SPI1 |  |
| SPI1_MISO | PA6 | SPI1 |  |
| SPI1_MOSI | PA7 | SPI1 |  |
| nRST | **PB14** | 推挽输出，低有效 | P 版生效宏 |
| DIO8 / IRQ | PB1 | EXTI 上升沿输入 |  |
| DIO1 | PA0 | GPIO（宏存在） | 生效块保留 DIO1；DIO0/2/9/10 注释掉 |
| GC1131 CPS | PB0 | 推挽输出 | `bsp_gc1131.c` |
| GC1131 CSD | PB11 | 推挽输出 | `bsp_gc1131.c` |
| GC1131 CTX | PAN312x GPIO2（模块内部） | 通过 PAN312x 寄存器配置为输出后写电平 | `bsp_gc1131.c`：`IOMUX_GPIO2_AS_GPIO` + `PAN312x_Set_Gpio_Mode(GPIO2, OUTPUT)` |
| DIO0/DIO2/DIO9/DIO10 | 未启用 | — | P 版释放给前端控制 |
| USART1_TX/RX | PA9 / PA10 | 115200 8N1 |  |
| SWD | PA13 / PA14 | 调试 |  |

## 3. GC1131 模式（仅 Ai-SG01-P）

来源：`Ai-SG01-P/STM32F103C8T6-AT-Command/BSP/src/bsp_gc1131.c`

| 模式 | CSD (PB11) | CPS (PB0) | CTX (PAN312x GPIO2) | 用途 |
|---|---:|---:|---:|---|
| SHUTDOWN | 0 | 1（代码建议省电） | 0 | 睡眠/关前端 |
| RECEIVE | 1 | 0 | 0 | 接收 |
| TRANSMIT_BYPASS | 1 | 0 | 1 | 旁路发射 |
| TRANSMIT | 1 | 1 | 1 | PA 发射（正常 TX） |

调用：`PAN312x_GC1131_Set_Mode(GC1131_MODE_xxx);`（内部 `HAL_Delay(1)`）。

排查要点：
- TX 前必须 `GC1131_MODE_TRANSMIT`（或设计指定 BYPASS）。
- RX 前必须 `GC1131_MODE_RECEIVE`。
- 睡眠前必须 `GC1131_MODE_SHUTDOWN`。
- 只 `bsp_InitGC1131()` 不切模式不够；模式要跟随 RF 状态机。
- P 版距离短/功率低，先看 GC1131，再看 RF 功率参数。

## 4. AI8051U Demo 引脚（P 版）

来源：`Ai-SG01-P/AI8051U-Demo/README.zh-CN.md`、`Source/pan312x/PAN312x_Hal.c`

| 信号 | AI8051U | 说明 |
|---|---|---|
| CSN | P1.4 | 软件片选（NSS，空闲高） |
| MOSI | P1.5 | 硬件 SPI1 MOSI，推挽输出 |
| MISO | P1.6 | 硬件 SPI1 MISO，高阻输入 |
| SCLK | P1.7 | 硬件 SPI1 SCLK，推挽输出 |
| nRST | P3.5 | 复位，低有效 |
| DIO8 / IRQ | P3.2 | 中断输入（端口中断上升沿） |
| 第二路 GPIO | P3.3 | 端口中断输入（按工程回调定义） |
| UART1 TX/RX | P3.7 / P3.6 | 115200 8N1 |
| GREEN_LED / BLUE_LED | P2.0 / P2.1 | 高电平点亮 |

> AI8051U 参考实现使用硬件 SPI1（Mode0）+ 软件 NSS；`SPCTL` 初始化后以 `SPDAT/SPIF` 轮询收发。移植时以 `PAN312x_Hal.c` 实际配置为准。

## 5. RF 默认参数（AT 参考）

| 项目 | 默认值 |
|---|---|
| FrequencyBase | 490300000 Hz (490.3 MHz) |
| Modulation | MOD_2FSK |
| DataRate | 50000 bps |
| TxDeviation | 25000 Hz |
| RxDeviation | 25000 Hz |
| PowerSelect (P 版 AT 代码默认) | `POWER_DCDC_0402`（`DeviceConfig_Init()` 实际值；README 文字写 LDO+20dBm，冲突见 KI-007） |
| Power (P 版 AT 代码默认) | `POWER_N5dBm`（`DeviceConfig_Init()` 实际值；AT 显示会 +27dB） |
| PowerSelect (SG01 AT 代码默认) | `POWER_LDO_0402` |
| Power (SG01 AT 代码默认) | `POWER_20dBm` |
| tx_period | 50 ms |
| nPayloadLength | 37 |
| SyncWord | 0x2dd42dd4, 4 bytes |
| Preamble | 0101, 4 bytes |
| CRC | CRC16, poly 0x90d9, seed 0x0000, MSB/MSB, whole payload |
| Config Flash | `0x0800FC00` |

> 两端通信必须参数一致。排查时打印/导出双方“实际生效值”，不要只看宏。
