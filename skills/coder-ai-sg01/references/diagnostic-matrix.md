# 诊断决策矩阵（按证据收敛）

> 使用方法：先做“硬探针”拿到事实，再按矩阵收敛。每条结论必须绑定证据（文件:行 / 日志 / 波形）。

## 0. 硬探针（先做，决定主分支）

| 探针 | 通过标准 | 不通过时主分支 |
|---|---|---|
| 读 FWID | `PAN312x_Get_FwId()` 返回 `0x0003`（或与芯片一致的有效值） | SPI/复位/引脚/供电 |
| DIO8 IRQ | 发 TX 或进入 RX 能进 IRQ 回调并读到 IRQ 状态 | EXTI/NVIC/引脚/IRQ mask |
| 双端参数 dump | 两端频率/速率/偏差/包/CRC 完全一致 | 参数一致性 |
| P 版前端模式 | TX 前 GC1131=TRANSMIT，RX 前=RECEIVE | GC1131 控制 |
| CRC 统计 | CRC_ERROR 可见且可区分 | 链路质量/参数/前端 |
| 唤醒后重初始化 | DeepSleep 唤醒后执行完整 RF+GC1131+模式恢复 | 睡眠流程 |

## 1. 症状 -> 鉴别检查 -> 根因

| 症状 | 先查（高收益） | 常见根因 | 关键证据 |
|---|---|---|---|
| FWID 读不到/全 0x00/0xFF | SPI Mode0、CSN 空闲高、nRST 引脚/时序、MISO 是否有波形 | HAL 引脚宏错、SPI 模式错、nRST 错（SG01/PB0/PB14 冲突）、没上电共地 | `PAN312x_Hal.c` 引脚宏；逻辑分析仪 CSN/SCK/MOSI/MISO/nRST |
| FWID 正常但 TX/RX 全不通 | 两端 `RadioInit/PktInit/CrcInit`；RF mode；DIO8 IRQ | 参数不一致、IRQ 没配、没 Enter_Rx/Tx | 配置 dump；`Set_PAN312x_RF_Mode_Config()`；IRQ 回调 |
| TX_DONE 永远等不到 | IRQ_MASK_TX_DONE 是否使能；DIO8 EXTI；回调是否读 IRQ 状态 | 中断没触发/没清标志/忙等无超时卡死 | `PAN312x_GpioIrq_Config()`；`HAL_GPIO_EXTI_Callback`；NVIC/EXTI |
| TX_DONE 正常，对端无 RX_DONE | RX 是否持续 Enter_Rx；ExitState；两端 SyncWord/CRC/长度 | 接收端不在 RX、参数不一致、CRC_ERROR 被忽略 | RX 分支 ExitState；CRC 错误计数；收包日志 |
| 有 RX_DONE 但数据全错/CRC_ERROR 多 | CRC 配置、Deviation、DataRate、FIFO 读长度、前导/同步字 | CRC/包参数不一致、偏差不当、读错长度 | `CrcInit/PktInit/RadioInit` 对比；IRQ 状态 |
| 近距离通、距离很短（P 版） | GC1131 初始化/模式切换；TX 前是否 TRANSMIT | P 版前端未启用（刷了 SG01 固件/没调 GC1131） | `bsp_InitGC1131()` 调用；`PAN312x_GC1131_Set_Mode()`；功率实测 |
| `AT+POWERDBM` 正常但实测功率不对 | 确认是否 P 版偏移口径；频谱仪实测 | 把上报值当实测；DCDC/LDO/功率表不匹配；GC1131 旁路/关断 | `POWER_OFFSET`；`PowerSelect/Power`；频谱仪 |
| Sleep 后唤不醒 | 睡前序列、唤醒延时、R003 状态、SPI/DIO8 重配 | RCL 未处理、GPIO 模拟化后未恢复、唤醒时序不对 | `AT_Sleep_Mode/AT_Wake_Up` 对照；R003 值 |
| DeepSleep 唤醒后能响应但不收发 | 唤醒后是否全量重初始化 RF+GC1131+模式 | 只 WakeUp 没 RadioInit/PktInit/CrcInit/IRQ/mode | 唤醒分支代码 |
| AT 指令无响应 | 串口波特率/引脚/`\\r\\n`；主循环是否卡死 | UART 配置错、TX_DONE 忙等卡死、命令解析缓冲区问题 | 串口波形；主循环；`while(!xTxDoneFlag)` |
| 配置保存后重启丢失 | Flash 地址/擦写返回值；CRC 校验；结构体版本 | Flash 冲突、CRC 不匹配回默认、保存失败未检查 | `CONFIG_FLASH_ADDR`；`DeviceConfig_IsValid()`；日志 |
| 8051 移植后不通 | 先 FWID，再 IRQ，再参数 | 软件 SPI 时序/位序、delay 单位、ISR 语义不等价 | AI8051U Demo 对照；示波器 |

## 2. 最小证据包（让结论可落地）

排障输出至少包含：

```text
[基本信息]
- 模组: Ai-SG01 / Ai-SG01-P
- MCU/板卡: 
- 基线工程: 
- 现象: 
- 复现条件: 上电即现/偶发/睡眠后/改参后

[探针结果]
- FWID: 
- IRQ_TX_DONE: 
- IRQ_RX_DONE: 
- CRC_ERROR 计数: 
- RSSI: 
- 两端配置 dump: 

[代码证据]
- HAL 引脚: path:line
- 初始化顺序: path:line
- IRQ 回调: path:line
- RF 参数: path:line
- GC1131(仅P): path:line

[结论]
- 根因:
- 置信度: 高/中/低
- 修复:
- 验证:
```

## 3. 置信度规则（防止瞎猜）

- **高**：有代码证据 + 现象机制一致（例如 FWID 不通且 SPI 引脚宏与原理图不符）。
- **中**：代码证据存在，但缺实测（例如 GC1131 模式缺失，但未测功率）。
- **低**：仅症状推测（例如怀疑天线/供电），必须标“待实测”。

禁止输出无证据的“可能是硬件问题”作为唯一结论；硬件怀疑只能放在软件排除后。
