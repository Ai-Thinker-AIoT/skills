# 接手客户问题：最少信息 + 决策树

## A. 最少信息（缺失就先补）

```text
1. 模组：Ai-SG01 / Ai-SG01-P（实物/原理图/订单型号）
2. 芯片：PAN3120（是否确认）
3. 主控：STM32/AI8051U/其他，具体型号
4. 基线：拷贝自本仓库哪个工程（路径/提交）
5. 现象：不通/单向/丢包/距离短/功率低/卡死/唤醒失败/AT无响应
6. 复现：上电即现/偶发/改参后/睡眠后/高低温
7. 已有证据：FWID读值、串口日志、IRQ计数、RSSI、CRC错误计数、频谱仪图、波形
8. 两端配置：频率/速率/偏差/功率/CRC/前导/SyncWord/payload长度/rf_mode
9. 板卡差异：是否自制板、天线、供电、是否共地、是否改过引脚
```

## B. 决策树（按顺序）

### 节点 0：能读 FWID 吗？
执行：上电后调用 `PAN312x_Get_FwId()` 打印。

- **否（0x0000/0xFFFF/读不到/超时）** -> 走 `SPI/复位/引脚` 分支
  - 查 CSN/SCK/MISO/MOSI 引脚宏与原理图
  - 查 SPI Mode0、8bit、MSB first、CSN 空闲高
  - 查 nRST 宏与实际板卡（SG01/SG01-P 均需以编译宏和原理图为准；SG01 AT 工程存在 README/HAL 冲突，见 KI-001）
  - 查 `PAN312x_Reset()` 是否执行（低-延时-高）
  - 查 3.3V 供电/共地/芯片焊接
  - 需要证据：逻辑分析仪或示波器看 CSN/SCK/MOSI/MISO/nRST

- **是（FWID=0x0003）** -> 节点 1

### 节点 1：TX_DONE / RX_DONE 能触发吗？
执行：固定参数最小收发测试，打印 IRQ 状态。

- **TX 发了但 TX_DONE 不来** -> `DIO8/IRQ` 分支
  - DIO8 GPIO 是否 EXTI 上升沿输入
  - NVIC/EXTI 线是否使能，是否与引脚冲突
  - `PAN312x_GpioIrq_Config(IRQ_MASK_TX_DONE, S_ENABLE)` 是否调用
  - 回调是否 `DIO8_GetState()==SET` 后 `PAN312x_Irq_Get_Status()`
  - 是否有 `while(!xTxDoneFlag)` 死等卡住主循环

- **TX_DONE 正常，RX_DONE 不来** -> 节点 2

- **RX_DONE 来，但数据不对** -> 节点 3

### 节点 2：两端参数一致吗？RX 是否真的在 RX？
执行：两端 dump RadioInit/PktInit/CrcInit/rf_mode。

- **参数不一致** -> 参数对齐分支（见 `param-matrix.md`）
  - 频率/DataRate/Deviation/SyncWord/Preamble/CRC/payload长度任一不同都可能不通
- **参数一致但 RX 不在 RX** -> 模式/状态机分支
  - RX ExitState 是否为 STATE_RX（持续接收）
  - 收包后是否重新 Enter_Rx
  - 是否误处于 TX/Sleep/Ready
  - P 版 GC1131 是否停在 TRANSMIT/SHUTDOWN

### 节点 3：有 RX_DONE 但 CRC_ERROR 多 / payload 错
- 对比 CRC 配置（poly/seed/range/bitorder/byteswap）
- 对比 Deviation：`DataRate>=20000 -> Deviation=DataRate/2`
- 检查 payload 长度：固定长两端必须一致
- 检查 FIFO 读长度是否用 `Get_RxLengthInPacket()`
- 检查是否把 CRC_ERROR 当有效包（必须清 CRC_ERROR 并单独计数）
- 检查 RSSI：RSSI 很差则看 RF/天线/供电/前端

### 节点 4：能通但距离短/功率低（尤其 P 版）
- **P 版先查 GC1131**：
  - `bsp_InitGC1131()` 是否调用
  - TX 前 `GC1131_MODE_TRANSMIT`，RX 前 `GC1131_MODE_RECEIVE`
  - CPS/CSD/CTX 引脚宏是否与原理图一致
- 再查功率配置：
  - `PowerSelect` LDO/DCDC 与 `Power` 是否匹配
  - P 版 `AT+POWERDBM` 含 +27dB 偏移，不能当实测
- 再查硬件：天线、匹配、供电纹波、地、PA 供电
- 需要证据：频谱仪实测、RSSI/丢包距离表

### 节点 5：睡眠后异常
- Sleep 前是否：DCDC off（若开）-> GC1131 SHUTDOWN(P版) -> Enter_Sleep -> delay 120us -> ClkRcl_Disable -> Set_AllGPIO_Analog
- Wake 后是否：SPI_Init + DIO8_INPUT + DIO8 interrupt -> delay 120us -> 读 R003 -> ClkRcl_Enable -> WakeUp_BySpi
- DeepSleep 后是否**全量重初始化**：Fsk/Radio/Pkt/Crc/SystemCtrl/IRQ clear/GC1131/模式恢复
- MCU Stop 唤醒：先恢复时钟再恢复外设

### 节点 6：AT 无响应/配置不生效
- 串口 115200 8N1，TX/RX 是否接反
- 命令以 `\r`/`\n` 结尾
- 是否处于 Sleep（多数命令拒绝，返回 `+EVENT:Sleep_Mode`）
- 是否卡在 `while(!xTxDoneFlag)` 等忙等
- 配置保存：Flash 地址 `0x0800FC00` 是否冲突；`DeviceConfig` CRC 变化会回默认

## C. 输出要求（每次诊断）

必须给：
1. 根因（1句话）
2. 证据（`path:line` / 日志 / 波形）
3. 机制（为什么导致现象）
4. 最小修复
5. 验证步骤
6. 置信度（高/中/低）和待实测项
