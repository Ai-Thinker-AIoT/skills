# API / 寄存器速查（2.4G）

> 以仓库驱动与芯片手册为准；本文收排障高频项。

## 1. 常用寄存器

| 地址 | 名称 | 作用 | 排障要点 |
|---:|---|---|---|
| 0x00 | `CONFIG` | 电源/角色/CRC/中断屏蔽 | TX=`PRIM_RX=0`，RX=`PRIM_RX=1`，`PWR_UP=1` |
| 0x01 | `EN_AA` | 自动应答 | 两端策略需兼容 |
| 0x02 | `EN_RXADDR` | 接收通道使能 | 至少开 pipe0 |
| 0x03 | `SETUP_AW` | 地址宽度 | 与地址字节数一致 |
| 0x04 | `SETUP_RETR` | 自动重发 | ARD/ARC 影响 MAX_RT 与吞吐 |
| 0x05 | `RF_CH` | 信道 | `2400+RF_CH MHz`，两端一致 |
| 0x06 | `RF_SETUP` | 速率/功率/特殊位 | 跨芯片功率编码不同 |
| 0x07 | `STATUS` | 中断与 RX pipe | `RX_DR/TX_DS/MAX_RT` 写 1 清除 |
| 0x0A | `RX_ADDR_P0` | pipe0 地址 | ACK/接收关键 |
| 0x10 | `TX_ADDR` | 发送地址 | TX 端必须正确 |
| 0x11 | `RX_PW_P0` | pipe0 payload 宽度 | 固定长度场景必须一致 |
| 0x17 | `FIFO_STATUS` | FIFO 状态 | 卡包时可辅助判断 |

## 2. 常用命令

| 命令 | 值 | 作用 |
|---|---:|---|
| `R_REGISTER | reg` | `0x00+reg` | 读寄存器 |
| `W_REGISTER | reg` | `0x20+reg` | 写寄存器 |
| `R_RX_PAYLOAD` | `0x61` | 读 RX FIFO |
| `W_TX_PAYLOAD` | `0xA0` | 写 TX FIFO |
| `FLUSH_TX` | `0xE1` | 清 TX FIFO |
| `FLUSH_RX` | `0xE2` | 清 RX FIFO |
| `NOP` | `0xFF` | 读 STATUS |

CI24R1 扩展命令（仓库示例）：

| 命令 | 值 | 作用 |
|---|---:|---|
| `SELIRQ` | `0x75` | DATA 线切到 IRQ 输出 |
| `SELSPI` | `0x74` | DATA 线切回 SPI |
| `CE_ON` | `0x70` | 打开 CE |
| `CE_OFF` | `0x71` | 关闭 CE |
| `W_TX_PAYLOAD_NOACK` | `0xB0` | 该包禁用 ACK |

## 3. 关键状态位

| 位 | 含义 | 处理 |
|---|---|---|
| `STATUS.RX_DR` (`0x40`) | 收到数据 | 读 payload 后写 1 清除；必要时 `FLUSH_RX` |
| `STATUS.TX_DS` (`0x20`) | 发送完成 | 写 1 清除 |
| `STATUS.MAX_RT` (`0x10`) | 达到最大重发 | 写 1 清除；通常 `FLUSH_TX` |

## 4. `SETUP_RETR` 解码

`SETUP_RETR = (ARD << 4) | ARC`

| 字段 | 含义 |
|---|---|
| ARD[7:4] | 自动重发延时，`(ARD + 1) * 250us` |
| ARC[3:0] | 自动重发次数，`0` 表示关闭自动重发 |

示例：
- `0x0A` = 250us / 10 次
- `0x1A` = 500us / 10 次
- `0x1F` = 500us / 15 次
- `0x00` = 不自动重发

## 5. `RF_SETUP` 速查

### 速率位（兼容语义）

| `RF_DR_LOW(bit5)` | `RF_DR_HIGH(bit3)` | 速率 |
|---:|---:|---|
| 0 | 0 | 1Mbps |
| 0 | 1 | 2Mbps |
| 1 | 0 | 250kbps（部分芯片文档称 256k） |
| 1 | 1 | 保留 |

### SI24R1 常用功率（3-bit）

| 值 | 含义（示例） |
|---:|---|
| `0x07` | 1Mbps / +7dBm |
| `0x0F` | 2Mbps / +7dBm |
| `0x06` | 1Mbps / +4dBm（按位组合） |

> SI24R1 功率位是 3-bit；不要直接套 nRF24L01+ 的 2-bit dBm 表。

### nRF24L01+ 常用功率（2-bit）

| RF_PWR | 含义 |
|---:|---|
| 11 | 0dBm |
| 10 | -6dBm |
| 01 | -12dBm |
| 00 | -18dBm |

> 因此 nRF24L01+ 示例里 `0x0F` 常见含义是 2Mbps/0dBm。

### BK2425 / CI24R1

- BK2425：仓库示例使用 `0x0F`（2Mbps），功率档按数据手册确认，不要写死“等同 SI24R1 +7dBm”。
- CI24R1：仓库示例使用 `0x0D`（2Mbps，注释为 9dBm 量级），以手册为准。

## 6. 最小排障 API 序列

```c
init_io_spi();
chip_init();

write_reg(CONFIG, ...);
write_reg(RF_CH, ...);
write_reg(RF_SETUP, ...);
write_reg(SETUP_AW, ...);
write_reg(SETUP_RETR, ...);
write_buf(TX_ADDR, addr, 5);
write_buf(RX_ADDR_P0, addr, 5);
write_reg(RX_PW_P0, 32);

read_reg(CONFIG); read_reg(RF_CH); read_reg(RF_SETUP); read_reg(STATUS);
```

TX：
```c
flush_tx();
clear_status();
write_payload(buf, len);
ce_pulse_or_high();
wait_tx_ds_or_max_rt_with_timeout();
```

RX：
```c
flush_rx();
clear_status();
enter_rx_mode();
wait_rx_dr_with_timeout();
read_payload(buf, len);
```
