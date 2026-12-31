# AT 命令速查（排障用）

> 来源：`Ai-SG01-P/STM32F103C8T6-AT-Command/Core/Src/at_command_firmware.c`（SG01 版命令框架同构；差异：SG01 无 GC1131/无 `POWER_OFFSET` 功率偏移，默认功率配置也不同，细节以各工程代码为准）。

## 通用规则

- 串口：`115200 8N1`（STM32: USART1 PA9/PA10；AI8051U: P3.7/P3.6）。
- 结束符：`\r` 或 `\n`。
- 命令格式：`AT+XXX?` 查询；`AT+XXX=<params>` 设置；`AT+XXX` 执行（无参）。
- 响应：成功 `OK`，失败 `ERROR`；错误码常见 `:2` 参数不合法/状态不允许，`:3` 格式不支持，`:4` 值越界。
- 忙/睡眠态：多数 RF 命令在非 `WAKE_UP_READY` 时返回 `+EVENT:Sleep_Mode` / `Deep_Sleep_Mode` + ERROR。

## 命令表（P 版 AT 基线）

| 命令 | 查询 | 执行 | 带参 | 作用 | 排障要点 |
|---|:---:|:---:|:---:|---|---|
| `AT` | - | Y | - | 连通性测试 | 不回说明串口/波特率/供电/固件未跑 |
| `AT+RFMODE` | Y | - | Y | 切换 RF 模式 | `1=RX,2=TX,3=TX+ACK,4=RX+ACK`；切换会重配 RF+GC1131 |
| `AT+TXMODE` | Y | - | Y | 发包模式 | 仅 rf_mode=2/3 时可设；`0=连续,1=1000包,2=触发` |
| `AT+DATARATE` | Y | - | Y | 速率 bps | 仅允许 `50000/62500/80000/100000/125000/200000/250000/400000/500000`；>=20000 时偏差自动设为 `DataRate/2` |
| `AT+FREQUENCYBASE` | Y | - | Y | 频率 Hz | 两端必须一致；改后会 RadioInit+模式重配 |
| `AT+POWERDBM` | Y | - | Y | 功率 dBm | **P 版显示/输入含 `POWER_OFFSET=27dB` 偏移**；不是频谱仪实测值 |
| `AT+POWERSELECT` | Y | - | Y | 电源/电感档 | `0=LDO_0402,1=DCDC_0402`；切换会影响 dcdc_enable 和可用功率 |
| `AT+ENTERCARRIER` | - | Y | - | 单载波 | 用于频点/功率/频谱仪排查 |
| `AT+CLEARCNT` | Y | - | Y | 清计数 | `=1` 清 tx/rx/rx_error；排查前先清零 |
| `AT+SLEEPMODE` | Y | - | Y | 睡眠 | `0=SLEEP_MODE,1=DEEP_SLEEP_MODE`；睡前关 DCDC、GC1131 SHUTDOWN、模拟 GPIO |
| `AT+WAKEUP` | - | Y | - | 唤醒 | DeepSleep 唤醒后代码会全量重初始化 RF+GC1131+模式 |
| `AT+GPIOMODE` | Y | - | Y | GPIO 输入/输出 | 参数 `pin,mode`；mode `1=output,2=input` |
| `AT+GPIOWRITE` | - | - | Y | GPIO 输出电平 | 参数 `pin,level` |
| `AT+GPIOREAD` | - | - | Y | GPIO 读电平 | 参数 `pin` |
| `AT+CONFIGSAVE` | - | Y | - | 保存配置到 Flash | 写入 `0x0800FC00`，带 CRC |
| `AT+CONFIGRESET` | - | Y | - | 恢复默认配置 | 恢复默认并按实现处理 |
| `AT+TXPERIOD` | Y | - | Y | 发包周期 ms | 配合连续发送排查丢包/时序 |
| `AT+TXSTOP` | - | Y | - | 停止发送 |  |
| `AT+TXSTART` | - | Y | - | 开始发送 |  |
| `AT+RESET` | - | Y | - | 模组复位 |  |
| `AT+FTMASTER` | - | Y | - | 产测主机 | 使用产测预设参数；会改配置/模式 |
| `AT+FTSLAVE` | - | Y | - | 产测从机 | 同上 |
| `AT+HELP` | - | Y | - | 打印命令列表 | 现场先执行，确认固件版本能力 |

## 排障用命令序列

### A. 连通性/基线
```text
AT
AT+HELP
AT+RFMODE?
AT+FREQUENCYBASE?
AT+DATARATE?
AT+POWERDBM?
AT+POWERSELECT?
AT+TXMODE?
```

### B. 双板收发（手动）
```text
# RX 板
AT+FREQUENCYBASE=490300000
AT+DATARATE=50000
AT+RFMODE=1
AT+CLEARCNT=1

# TX 板
AT+FREQUENCYBASE=490300000
AT+DATARATE=50000
AT+RFMODE=2
AT+TXMODE=0
```

### C. P 版功率/频点核查
```text
AT+POWERSELECT?      # 0=LDO_0402,1=DCDC_0402
AT+POWERDBM?         # 注意 P 版有 +27dB 上报偏移
AT+ENTERCARRIER      # 配合频谱仪看实际频点/功率
```

### D. 睡眠唤醒
```text
AT+SLEEPMODE?
AT+SLEEPMODE=1       # DeepSleep
AT+WAKEUP
AT+SLEEPMODE?
AT+RFMODE?           # 唤醒后确认模式/收发是否恢复
```

## 易错点

- `AT+POWERDBM` 在 P 版不是实测功率：代码按 `chip_dbm = input_dbm - POWER_OFFSET` 下发，查询按 `chip_dbm + POWER_OFFSET` 回显。
- `AT+DATARATE` 只接受白名单速率；非法值返回错误。
- 改频率/速率/功率后代码会 `PAN312x_RadioInit()` 并重配模式；若客户自己移植漏了模式重配，会出现“设置成功但射频没生效”。
- `AT+FTMASTER/FTSLAVE` 会写入产测专用参数（如 491300000Hz/10kbps 等），测完要恢复正式配置。
- Sleep 模式下多数命令被拒绝，先看 `+EVENT:Sleep_Mode/Deep_Sleep_Mode`。
