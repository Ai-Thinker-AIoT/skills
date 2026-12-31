# 构建 / 烧录 / 串口验证（按工程类型）

> 以各工程目录内 README/工程文件为准。本文给排障时的最小复现路径。

## 1. STM32 Keil 工程（STM32F103C8T6）

适用：`Ai-SG01/STM32F103C8T6-AT-Command`、`Ai-SG01-P/STM32F103C8T6-AT-Command`、`STM32F103C8T6-SleepMode`、`STM32F103C8T6-DeepSleepMode`、`STM32F103C8T6-FreeRTOS-*`、PingPong/OLED 示例。

- IDE：Keil uVision5（ARM-ADS）
- Device：`STM32F103C8`
- 宏：`USE_HAL_DRIVER,STM32F103xB`（以工程为准）
- 工程文件：各工程 `MDK-ARM/*.uvprojx`
- 烧录：ST-Link，SWD（SWDIO/SWCLK/3V3/GND）
- 串口：USART1 `PA9(TX)/PA10(RX)`，`115200 8N1`

最小验证：
```text
AT
AT+HELP
AT+RFMODE?
AT+FREQUENCYBASE?
AT+DATARATE?
AT+POWERDBM?
```

## 2. STM32 命令行构建（部分工程提供）

部分工程提供 `build.cmd` / `gcc/build.ps1`（例如 SleepMode/DeepSleepMode）。执行前看该工程 README。

```bat
build.cmd
build.cmd clean
```

若工程 `build.cmd` 依赖 `gcc/` 但目录缺失，先从同系列带 gcc 的工程复制（README 中有说明的以 README 为准）。

## 3. AI8051U Keil C51 工程

适用：`Ai-SG01-P/AI8051U-Demo`、`Ai-SG01-P/AI8051U-Single-Carrier`。

- IDE：Keil C51（含 C351 编译器）
- Device：`STC8051U-8Bit Series`
- 工程文件：`AI8051U-AISG01.uvproj`
- 产物：`Objects/*.hex`
- 烧录：STC-ISP，按提示冷启动/重新上电
- 串口：UART1 `P3.7(TX)/P3.6(RX)`，`115200 8N1`

## 4. 双机联调最小步骤

1. 两板烧同一套兼容固件（SG01 对 SG01，SG01-P 对 SG01-P）。
2. 两端确认默认参数一致（频率/速率/偏差/CRC/前导/SyncWord）。
3. 一板设 RX，一板设 TX（或用 PingPong 角色固件）。
4. 观察计数：TX_DONE 递增、RX_DONE 递增、CRC_ERROR 不增长。
5. 记录 RSSI、丢包率、测试距离、天线/供电方式。

## 5. 排障时建议采集的日志

```text
固件版本/FWID
上电配置 dump（DeviceConfig_DebugPrint）
AT+RFMODE? / TXMODE? / FREQUENCYBASE? / DATARATE? / POWERDBM? / POWERSELECT?
发送计数/接收计数/CRC错误计数
RSSI
唤醒前后状态（SLEEPMODE?/WAKEUP 响应）
```
