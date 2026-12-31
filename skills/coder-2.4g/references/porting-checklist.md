# 2.4G 移植/Bring-up 检查清单

> 按顺序执行。每项都要有证据（回读值/日志/波形/代码位置）。前一项不通过，不进入下一阶段。

## 阶段 0：对象确认

- [ ] 模组丝印与实际射频芯片确认（SI24R1 / BK2425 / CI24R1 / NRF24L01+）
- [ ] 参考基线工程选定（同芯片优先）
- [ ] MCU/工具链/时钟确认
- [ ] 供电 3.3V、共地、天线正常

## 阶段 1：引脚与端口模式

- [ ] `CE/CSN/SCK/MOSI/MISO/IRQ` 引脚宏与原理图一致
- [ ] 输出脚配置为推挽/输出；MISO/IRQ 配置为输入（IRQ 按需上拉）
- [ ] AI8051U：配置 `P1M1/P1M0` 等端口模式（不能只设引脚电平）
- [ ] STM32：开启对应 GPIO 时钟；IRQ 如开漏则上拉
- [ ] CI24R1：确认 2-wire DATA 复用方案，不按 nRF24 4 线直插

## 阶段 2：SPI/接口读写

- [ ] SPI 模式与时序正确（软件 SPI 位序、SCK 空闲、CSN 包裹）
- [ ] 能写后回读 `RF_CH`、`SETUP_AW`、`TX_ADDR`
- [ ] 回读值稳定，不是全 `0x00/0xFF`
- [ ] CI24R1：初始化后发送 `SELSPI`；读 IRQ 前按需要切换 `SELIRQ/SELSPI`

通过标准：至少 2 个寄存器写入后回读一致。

## 阶段 3：基础 RF 配置

- [ ] `CONFIG`：`PWR_UP=1`，CRC 配置正确，角色正确
- [ ] `RF_CH`、`RF_SETUP`、`SETUP_AW`、`SETUP_RETR`、`EN_AA`、`RX_PW_P0` 写入
- [ ] `TX_ADDR` 与 `RX_ADDR_P0` 按场景配置
- [ ] 清 `STATUS` 中断标志；必要时 `FLUSH_TX/FLUSH_RX`

## 阶段 4：最小收发闭环

- [ ] RX 端进入 RX 模式并保持 CE 高
- [ ] TX 端写 payload、触发 CE、等待 `TX_DS` 或 `MAX_RT`（带超时）
- [ ] RX 端收到 `RX_DR` 并读出 payload
- [ ] 清 `STATUS`，错误时清 FIFO
- [ ] 双板 100 包统计：成功数、MAX_RT、CRC/错包（如可观测）

## 阶段 5：异常恢复

- [ ] IRQ 等待有超时（避免死等）
- [ ] MAX_RT 后清标志并 `FLUSH_TX`
- [ ] RX 异常后可 `FLUSH_RX` 并恢复接收
- [ ] 串口日志包含状态码/计数

## 阶段 6：认证/测试模式（如需要）

- [ ] CW：`CONT_WAVE=1`、`PLL_LOCK=1`（按芯片支持）、CE 常高
- [ ] MOD：关闭 EN_AA/RETR，持续填 TX FIFO 伪随机数据，CE 常高
- [ ] 频谱仪设置记录：中心频率、Span、RBW/VBW、Detector、衰减
- [ ] 不把 CW 结果当占用带宽结论

## 阶段 7：发布前检查

- [ ] README/注释与实际寄存器值一致（速率/功率/信道/地址宽度）
- [ ] 芯片功率编码按实际芯片解释
- [ ] 头文件 guard 无冲突
- [ ] 未引入密钥/客户私有信息
