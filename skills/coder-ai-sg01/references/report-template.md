# 客户问题报告模板（给 AI/FAE 的输入）

> 复制后填写。信息越完整，定位越快；不要粘贴密钥/客户私有固件源码。

## 1. 基本信息

- 模组型号：Ai-SG01 / Ai-SG01-P
- 射频芯片：PAN3120（如有改动请说明）
- 主控 MCU/平台：
- 板卡/原理图版本：
- 参考基线（本仓库哪个工程）：
- 客户工程是否基于本仓库修改：是/否
- 固件版本/提交：
- 实际烧录的工程/固件：
- 实际编译的源文件列表是否确认（.uvprojx/build 脚本）：

## 2. 现象

- 问题一句话：
- 复现概率：100% / 偶发 / 特定条件
- 复现条件：上电即现 / 改参数后 / 睡眠唤醒后 / 长时间运行后 / 高低温
- 影响范围：完全不通 / 单向不通 / 丢包 / 距离短 / 功率异常 / AT异常 / 其他

## 3. 已做测试

- FWID 是否可读：
- 单板 SPI 是否确认正常：
- 两板参数是否一致：
- 是否能进入 TX_DONE：
- 是否能进入 RX_DONE：
- CRC_ERROR 是否增长：
- RSSI 记录：
- PingPong 包数/丢包率：
- 频谱仪功率（如有）：
- 天线类型/供电方式/距离：

## 4. 关键配置（两端都要给）

```text
FrequencyBase:
DataRate:
TxDeviation:
RxDeviation:
PowerSelect:
Power/POWERDBM:
Modulation:
Preamble:
SyncWord:
Packet mode/length:
CRC(poly/seed/range/order):
rf_mode/tx_mode:
```

## 5. 关键日志

```text
启动日志：
配置 dump：
AT 查询结果：
错误日志：
```

## 6. 代码证据（请附路径或片段）

- 初始化代码：
- HAL 引脚宏（SPI/nRST/DIO8/GC1131）：
- IRQ 回调：
- TX/RX 发送接收函数：
- 睡眠/唤醒代码（如相关）：

## 7. 期望 AI 输出

- [ ] 根因定位（带文件:行）
- [ ] 最小修改建议
- [ ] 验证步骤
- [ ] 是否需要客户补测硬件
