# 构建 / 烧录 / 串口验证（按工程类型）

> 以各工程目录内 README/工程文件为准。本文给排障时的最小复现路径。

## 1. STC15 Keil C51 工程

适用：`SI24R1/STC15W408AS-Demo`、`BK2425/STC15W408AS-Demo`、`NRF24L01P/STC15W408AS-Demo`、`CI24R1/STC15W408AS-Demo`、`SI24R1/STC15W408AS-Single-Carrier`。

- IDE：Keil C51
- 工程：对应 `USER/*.uvproj`
- 烧录：STC-ISP，下载时按提示冷启动/重新上电
- 时钟：
  - SI24R1/BK2425/NRF24L01+ STC15 示例：22.1184MHz
  - CI24R1 STC15 示例：11.0592MHz（必须核对）

## 2. AI8051U Keil C51 工程

适用：`SI24R1/AI8051U-Demo`、`SI24R1/AI8051U-Single-Carrier`、`SI24R1/AI8051U-LowPower`。

- IDE：Keil C51
- 工程：`*.uvproj`
- 烧录：STC-ISP
- 串口：`P3.7(TXD)` / `P3.6(RXD)`，115200 8N1（示例）
- 注意：代码中配置端口模式（如 `P1M1/P1M0`）

## 3. STM32 Keil MDK 工程

适用：`SI24R1/STM32F103C8T6-FreeRTOS-Demo`、`SI24R1/STM32F103C8T6-FreeRTOS-Single-Carrier`、`SI24R1/STM32F103C8T6-DeepSleepMode`、`SI24R1/STM32F103C8T6-SleepMode`。

- IDE：Keil MDK
- 设备：STM32F103C8（按工程为准）
- 烧录：ST-Link
- 串口：USART1 `PA9(TX)` / `PA10(RX)`，115200 8N1（示例）

## 4. 双机联调最小步骤

1. 两板烧同芯片、同参数固件（一发一收）。
2. 上电先看串口日志和寄存器回读。
3. TX 侧确认 `TX_DS` 增长；RX 侧确认 `RX_DR`/收包计数增长。
4. 记录 MAX_RT、丢包率、RSSI（如有）、距离和供电方式。

## 5. 排障时建议采集

```text
芯片型号/模组丝印
固件版本/角色(TX/RX)
CONFIG/RF_CH/RF_SETUP/SETUP_AW/SETUP_RETR/EN_AA/RX_PW_P0/TX_ADDR/RX_ADDR_P0 回读
STATUS/TX_DS/MAX_RT/RX_DR 计数
串口完整日志
SPI/IRQ 波形（如有）
频谱仪截图（认证场景）
```
