# 代码配方（从仓库参考实现抽取）

> 用于“对照客户代码”。片段展示关键模式；具体平台头文件/延时函数按工程实际替换。

## 1. SI24R1（STM32，软件 SPI）— 初始化

```c
void SI24R1_Init(void)
{
    /* 1) 使能 GPIO 时钟，配置 CE/CSN/SCK/MOSI 输出，MISO 输入，IRQ 上拉输入 */
    /* 2) 空闲电平：CSN=1, SCK=0, CE=0 */
    /* 3) 初始化延时基准（示例：DWT） */

    SI24R1_DWT_Init();
}
```

要点：
- IRQ 为模块开漏输出，MCU 侧建议上拉输入。
- SPI 模式 0（CPOL=0, CPHA=0），MSB first。
- 发送/接收前先保证寄存器可回读。

## 2. SI24R1（STM32）— 配置 RX / TX

```c
void SI24R1_RX_Mode(void)
{
    SI24R1_CE_LOW();
    SI24R1_Write_Buf(SI24R1_WRITE_REG + RX_ADDR_P0, TX_ADDRESS, TX_ADR_WIDTH);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + EN_AA,       0x01);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + EN_RXADDR,   0x01);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + RF_CH,       100);              /* 2500MHz */
    SI24R1_Write_Reg(SI24R1_WRITE_REG + RX_PW_P0,    TX_PLOAD_WIDTH);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + RF_SETUP,    0x07);             /* 1Mbps, +7dBm (SI24R1 编码) */
    SI24R1_Write_Reg(SI24R1_WRITE_REG + CONFIG,      0x0F);             /* PWR_UP=1, PRIM_RX=1, CRC16 */
    SI24R1_Write_Reg(SI24R1_WRITE_REG + STATUS,      0xFF);             /* 清中断标志 */
    SI24R1_CE_HIGH();                                                   /* RX 必须 CE 高 */
}

void SI24R1_TX_Mode(void)
{
    SI24R1_CE_LOW();
    SI24R1_Write_Buf(SI24R1_WRITE_REG + TX_ADDR,    TX_ADDRESS, TX_ADR_WIDTH);
    SI24R1_Write_Buf(SI24R1_WRITE_REG + RX_ADDR_P0, TX_ADDRESS, TX_ADR_WIDTH); /* ACK 地址 */
    SI24R1_Write_Reg(SI24R1_WRITE_REG + EN_AA,      0x01);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + EN_RXADDR,  0x01);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + SETUP_RETR, 0x1F);             /* 500us, 15 次 */
    SI24R1_Write_Reg(SI24R1_WRITE_REG + RF_CH,      100);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + RF_SETUP,   0x07);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + CONFIG,     0x0E);             /* PWR_UP=1, PRIM_RX=0 */
}
```

## 3. 发送/接收（带超时）

```c
uint8_t SI24R1_TxPacket(uint8_t *txbuf)
{
    uint8_t state;
    SI24R1_CE_LOW();
    SI24R1_Write_Buf(WR_TX_PLOAD, txbuf, TX_PLOAD_WIDTH);
    SI24R1_CE_HIGH();

    /* 等待 IRQ 拉低（TX_DS / MAX_RT），必须带超时 */
    uint32_t t0 = DWT->CYCCNT;
    while (SI24R1_IRQ_READ() == 1)
    {
        if ((DWT->CYCCNT - t0) > 50UL * (SystemCoreClock / 1000UL)) /* 50ms */
            break;
    }
    SI24R1_CE_LOW();

    state = SI24R1_Read_Reg(STATUS);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + STATUS, state); /* 写1清中断 */
    if (state & MAX_RT) { SI24R1_Write_Reg(FLUSH_TX, 0xFF); return MAX_RT; }
    if (state & TX_DS)  { return TX_DS; }
    return 0xFF;
}

uint8_t SI24R1_RxPacket(uint8_t *rxbuf)
{
    uint8_t state = SI24R1_Read_Reg(STATUS);
    SI24R1_Write_Reg(SI24R1_WRITE_REG + STATUS, state);
    if (state & RX_DR)
    {
        SI24R1_Read_Buf(RD_RX_PLOAD, rxbuf, TX_PLOAD_WIDTH);
        SI24R1_Write_Reg(FLUSH_RX, 0xFF);
        return 0;
    }
    return 1;
}
```

## 4. AI8051U / STC15（软件 SPI）关键模式

```c
void SI24R1_Init(void)
{
    /* AI8051U：必须配置端口模式 */
    P1M1 = 0x03;   /* P1.0/P1.1 输入(MISO/IRQ) */
    P1M0 = 0x0F;   /* P1.2~P1.5 推挽输出(SCK/MOSI/CE/CSN) */
    P1   = 0xFF;

    SCK = 0;
    CSN = 1;
    CE  = 0;
}
```

STC15 原厂示例也采用同一套软件 SPI 思路；移植时重点核对端口模式、时钟和 IRQ 等待超时。

## 5. CI24R1（2-wire DATA 复用）

```c
void CI24R1_Init(void)
{
    CSN = 0; CSN = 1; SCK = 0; CSN = 0;
    SPI1_WriteByte(SELSPI);   /* DATA 切回 SPI */
    CSN = 1;
}

/* 发送：写 payload 后 CE_ON，必要时切 SELIRQ 读状态，再切回 SELSPI */
CI24R1_Write_Reg(CE_OFF, 0xff);
CI24R1_Write_Buf(W_TX_PAYLOAD_NOACK, txbuf, TR_PLOAD_WIDTH);
CI24R1_Write_Reg(CE_ON, 0xff);
```

CI24R1 要点：
- 不是 nRF24L01+ 4 线直插接口。
- CE 由命令控制（`CE_ON/CE_OFF`）。
- 读 IRQ/状态时注意 `SELSPI/SELIRQ` 切换。

## 6. CW 单载波（认证：功率/频偏/杂散）

```c
CE = 0;
Write_Reg(WRITE_REG + CONFIG, 0x0E);      /* PWR_UP=1, PRIM_RX=0 */
DelayMs(2);                                /* >=1.5ms 进入 standby */
Write_Reg(WRITE_REG + RF_SETUP, RF_SETUP_TX_CW); /* CONT_WAVE + PLL_LOCK + 速率 + 功率 */
Write_Reg(WRITE_REG + RF_CH, RF_CH_SEL);
CE = 1;                                    /* 持续输出载波 */
while (1) { }
```

说明：CW 是单根谱线，**不能**用于占用带宽合格判据。

## 7. MOD 连续调制（认证：占用带宽/6dB/PSD）

```c
CE = 0;
Write_Reg(WRITE_REG + CONFIG, 0x0E);
DelayMs(2);

Write_Buf(WRITE_REG + TX_ADDR,    addr, 5);
Write_Reg(WRITE_REG + EN_AA,      0x00);   /* 关自动应答 */
Write_Reg(WRITE_REG + SETUP_RETR, 0x00);   /* 关自动重发 */
Write_Reg(WRITE_REG + RF_SETUP,   RF_SETUP_VALUE);
Write_Reg(WRITE_REG + RF_CH,      RF_CH_SEL);
Write_Reg(WRITE_REG + STATUS,     0xFF);

CE = 1;                                    /* 不再翻转 */
for (;;)
{
    fill_pseudo_random(payload, 32);       /* 不能全 0x00 / 0xFF */
    Write_Buf(WR_TX_PLOAD, payload, 32);   /* 持续喂 FIFO */
}
```

要点：逐包 `TxPacket()` 会产生通断突发，扫频仪测不准。
