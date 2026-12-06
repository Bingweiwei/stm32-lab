---
name: h750-m100z
description: STM32H750VBT6（正点原子 M100Z-M7 核心板）与 STM32F103C8T6（蓝药丸）寄存器级开发参考。用于在两块板上快速搭建 OLED/串口/PWM/ADC/DMA/IIC/EXTI 外设、定位"屏不亮/读不到/不搬数/烧不进"等故障、查阅实测引脚与踩坑清单，以及两板互相移植。当任务涉及这两块板、或出现 ADCSEL/DMAMUX/AXISRAM/24C02 找不到/AFIO/EXTICR/-FL010000 等关键词时使用。
---

# H750 M100Z-M7 + 蓝药丸 C8T6 开发参考（skill）

## 什么时候用

- 要在 H750 板上加外设（OLED、舵机、EEPROM、光传感、ADC、DMA 串口）
- 要在蓝药丸（STM32F103C8T6）上做任何课程实验，或把 H750 工程移植过去（反之亦然）
- 现象是：屏不亮 / 读回 `0xFFFF` / DMA 不搬数 / IIC 扫不到器件 / 舵机不动 / **Keil 烧不进**
- 需要确认"这个脚到底能不能用、被谁占了"

## 三分钟起步（H750；蓝药丸见上方速查表）

1. **时钟**：不管 PLL，`SystemCoreClock = 64000000`，HSI 复位就是 64MHz，APB1/APB2 不分频。
2. **延时**：SysTick 轮询，`delay_us/ms`（不要用 HAL）。
3. **串口**：`UART8 = PE1(TX) / PE0(RX)`，AF8，115200；`printf` 重定向到 UART8。
4. **上电先刷屏**：证明显示链路活着，再谈逻辑。
5. **每个外设配一条诊断命令**（`scan` / `dbg` / `info` / `adctest`），先看硬件在不在。

## 引脚速查（实测）

| 用途 | 引脚 | 备注 |
|---|---|---|
| OLED（4 线 SPI） | SCK **PB8**、MOSI **PB9**、CS **PA1**、DC **PA12**、RST **PA11** | 屏侧 BS1/BS2 桥 GND，**RW/RD 接 GND** |
| 串口 | **PE1/PE0**（TX/RX） | AF8，板载 CH340 若损坏用外置 USB-TTL |
| 舵机 PWM | **PA8**（TIM1_CH1）、**PA9**（TIM1_CH2） | 外部 5V + **必须共地** |
| 板载 24C02 | **PB10/PB11** | **排针上没有**，但 MCU 可直接驱动 |
| 光传感 AP3216C | **PA6/PA7**（← 底板 PH4/PH5）、INT **PB12** | 软件 IIC |
| 光敏 ADC（兜底） | **PC2** = ADC2_IN2 | 分压节点直接进 ADC |
| 底板 DS0 | 座子 PB1（排针无）→ 用 **A5** 飞线 | 低电平点亮 |

**排针上没有的脚**：PB0/PB1/PB2/PB3/PB5/PB6、PB10/PB11、PC5/PC8~PC12、PD0~PD15（除 D3）、PE7~PE15、PH0/PH1、PH4/PH5。

**冲突**：PB8/PB9 = OLED 的 SPI，同时也是 I2C1 默认脚，还是 4 针 I2C 屏的 IIC 脚 —— 同一时刻只能用一种。

## 蓝药丸 C8T6 速查（STM32F103C8T6，药丸实验 1~7 + ADC/DAC 移植版实测）

| 用途 | 引脚/参数 | 备注 |
|---|---|---|
| 时钟 | `Stm32_Clock_Init(9)` = HSE 8M×9 = **72MHz** | **晶振坏自动退 HSI 64MHz**；跑不起来先查这条 |
| 定时器时钟 | APB1 分频≠1 → 定时器 ×2 = **72MHz** | F1 独有规则，套书里 PSC/ARR 前先确认 |
| LED | 板载 **PC13**（低有效，灌电流≤8mA）；PB1→底板DS0、PB0→DS1 | PB0/1 若被 TIM3 PWM 占用就别再用 IO 操作 |
| 按键 | PA4=KEY0 PA5=KEY1 PA6=KEY2（低有效上拉）、PA7=UP（高有效下拉） | KEY_Scan 10ms 消抖，优先级 KEY0>KEY1>KEY2>UP |
| 串口 | **USART1 PA9/PA10**（挂 APB2，BRR 按 APB2 频率算），115200 | XCOM 勾「发送新行」；CH340 坏用外置 USB-TTL，VCC 不接 |
| ADC | PA0=ADC1_IN0；内部温度=**通道16，无出厂校准**：V25=1.43V、4.3mV/°C | 丝印 A0 好认；±1.5°C 够用 |
| DAC | **C8T6 没有 DAC**！等效方案：TIM3_CH1(PA6) 15.6kHz PWM + RC(10k/1µF) | V=VAL×3.3/4096，12 位等效，纹波≈20mV |
| 捕获/定时 | **无 TIM5/6/7** → TIM2_CH1(PA0) 捕获、TIM2 做基本定时；计数器 16 位（65ms@1MHz 溢出） | TIM2_CH1 默认映射即 PA0，不用 AFIO |
| IWDG | LSI≈40kHz，`Tout=(4×2^prer)×rlr/40 ms`（prer≤6） | 0x5555解锁→配置→0xCCCC启动（启动后只能复位停）→0xAAAA喂 |
| USB | PA11/PA12 = D-/D+ | OLED 用这两脚当 RST/DC 时**别插 USB 线** |

**F1↔F767 教材三大差异**（照书直写必踩）：
1. EXTI 映射：`SYSCFG->EXTICR` → **`AFIO->EXTICR` + 开 AFIO 时钟**；PA5/6/7 共用 `EXTI9_5_IRQn`，服务函数查 `EXTI->PR` 区分；PR 写 1 清零
2. 复用选择：`GPIOx->AFR` → **`AFIO->MAPR` 重映射位**（默认映射：TIM3 CH3/CH4=PB0/PB1）
3. 外设有无：C8T6 无 TIM5/6/7、无 DAC、无 FSMC/LCD —— 屏继续用 SPI OLED（驱动只改 GPIO 宏）

**Keil 烧不进（药丸三连败总结）**：
- `Flash Download failed - "Cortex-M3"` = **算法范围不匹配**，不是没找到芯片：工程 `-FL010000`(64K) vs 算法 128K → 改 `-FL020000`；旁证 Address Range 只显示到 08000FFFH
- `RDDI-DAP Error`/`Flash Time Out` = **uvoptx 带着别的芯片的调试参数** → **删 test.uvoptx 让 Keil 重建**，CMSIS-DAP + Max Clock **1MHz**
- `RAM Size=0x1000` 对错配置里一模一样——**不变量不是变量**；拿"能烧的工程"逐项对照，别逐参数试错

## 代码骨架

### 软件 IIC（任意两脚，带超时、抗假应答）

```c
static void iic_delay(void) { delay_us(3); }        /* ≈80kHz，飞线长时更稳 */

uint8_t iic_waitack(...)
{
    SDA_OUT(); SDA_H(); iic_delay();   /* 关键: 先推挽拉高再释放 */
    SDA_IN();  iic_delay();
    SCL_H();   iic_delay(); iic_delay();
    for (t = 0; t < 200; t++) if (SDA_READ() == 0) return 0;   /* ACK */
    SCL_L(); iic_delay(); SDA_OUT();
    return 1;                          /* NAK */
}
```

要点：
- **采样前先用推挽把 SDA 拉高**，否则内部上拉太慢，会把高电平读成 0 → 扫出一堆假地址
- 每个地址探完 **打 9 个 SCL + STOP** 放空总线（从机可能一直拉住 SDA）
- 扫描做**二次确认**，连续两次应答才算
- 所有等待带计数上限，短接不会死机

### 24C02

```c
写: START → 0xA0 → 字地址 → 数据 → STOP → delay_ms(6)
读: START → 0xA0 → 字地址 → 重复START → 0xA1 → 读 → NACK → STOP
```
一页 8 字节，**跨页要重新发起**（否则页内回卷）。WP 接高 = 只读（读回全 0xFF）。

### TIM1 双路 50Hz PWM（舵机）

```c
TIM1->PSC = 63;      /* 64MHz/64 = 1MHz，1 tick = 1μs */
TIM1->ARR = 19999;   /* 20ms = 50Hz */
TIM1->CCMR1 = (6UL<<4)|(1UL<<3)|(6UL<<12)|(1UL<<11);  /* PWM1 + 预装载 */
TIM1->CCER  = (1UL<<0)|(1UL<<4);
TIM1->BDTR |= TIM_BDTR_MOE;    /* 高级定时器必须开主输出！ */
TIM1->CCR1 = 1500;             /* 中位 90° */
```
角度↔脉宽：`us = 500 + deg*2000/180`；占空比 = us/20000。

### ADC + DMA 循环（H7 专有坑）

```c
/* 1) 内核时钟：ADCSEL 只有 00=pll2_p / 01=pll3_r / 10=CLKP；11 是保留值! */
RCC->D3CCIPR = (RCC->D3CCIPR & ~RCC_D3CCIPR_ADCSEL_Msk) | (0UL << 16);  /* PLL2 */
/* 2) 循环模式：DMNGT=11（01=单次，10=送 DFSDM） */
ADC3->CFGR |= ADC_CFGR_CONT | (3UL << ADC_CFGR_DMNGT_Pos);
/* 3) DMA 通道：ch0~7→DMA1_S0~7，ch8~15→DMA2_S0~7 */
DMAMUX1_Channel8->CCR = 115;             /* ADC3 */
DMAMUX1_Channel4->CCR = 82;              /* UART8_TX */
/* 4) 串口要 DMAT */
UART8->CR3 |= (1UL << 7);
/* 5) 缓冲必须在 AXISRAM（DMA 访问不了 DTCM） */
__attribute__((section(".axisram"))) uint16_t buf[200];
```
scatter：`AXISRAM 0x24000000 UNINIT 0x00050000 { obj.o (.axisram) }`

### 温度（内部 TS）

```c
T = 30.0f + (TS_CAL1 - raw) / 41.7f;    /* TS_CAL1 @0x1FF1E820, 16 位刻度 */
```
- 校准值 VREFINT_CAL=24336 ≈ 1.225V，可用来验证"是 16 位刻度"
- 12 位采样时要 `raw << 4`；直接配 16 位（`CFGR.RES=00`）更省事

### OLED 画布

- `ssd1306.c`：软件 SPI **模式 3**，`SSD1306_Flush(fb)` 一次刷 1024B
- `wall.c`：**页主序** `fb[page*128+x]`，bit0~7 是行；图元先写内存再 flush
- 6×8 字库 95 字符，`wall_puts` **7px 字距** → 128px 只能放 18 个字符

## 故障决策树

```
屏全黑 ──┬─ 有背光/闪一下？ ─ 否 → 查 BS1/BS2 桥 GND、RW/RD 接地、RST/DC 接线
         └─ 是 → 查 SPI 模式(模式3)、CS/DC 电平、字库

温度读 0xFFFF ──┬─ ADEN 都置不起来 → ADCSEL 写了 11(保留值)？改 00 或 10
                ├─ 校准卡住 → 带超时，跳过校准再使能
                └─ 能转但 NDTR 不动 → DMNGT 是不是写成 10 了？

串口 0 字节 ──┬─ 进度永远 0% → 漏了 UART8->CR3.DMAT=1
              ├─ DMA 错误标志 → 缓冲在 DTCM？搬到 AXISRAM
              └─ 只发一部分 → NDTR/M0AR 配置顺序、EN 位没清

IIC 扫不到器件 ──┬─ 扫出一堆假地址 → ACK 采样太早，改为推挽拉高后延后采样
                ├─ 只扫到一部分 → 二次确认 + 9 时钟放空总线
                └─ 板上 24C02 完全找不到 → 发 try，把 PB10/11、PB6/7、PB8/9、PC12/11 全试一遍
                                          （本板实际在 PB10/PB11，排针上没有）

舵机不动 ──┬─ 完全没反应 → 5V 有没有共地？（最常见）
           ├─ 只转一半 → 是不是按 0~360 算的？改 0~180
           └─ 角度乱跳 → 串口缓冲残留，解析前 buf[len]=0
```

## 调试命令设计（建议每个工程都带）

| 命令 | 作用 |
|---|---|
| `scan` | 扫 IIC 总线，列所有应答地址 |
| `try` | 在多组候选引脚上找 EEPROM（板子自己报答案） |
| `dbg` | 打关键寄存器（CR/ISR/CFGR/NDTR/DMAMUX…） |
| `info` | 打状态汇总（模式/原始值/INT 电平） |
| `adctest` | 逐通道 + 逐时钟组合试 ADC，打印对照表 |
| `dump` | 打 EEPROM 前 16 字节十六进制 |
| `short` | 总线故障测试：两条总线分别统计 OK/NAK |

## 工程约定

- 寄存器级、不引 HAL；源文件 **GBK**；Keil AC5
- 目录 `USER / SYSTEM(sys,delay,usart) / HARDWARE(按外设)`
- 命令行编译：`UV4.exe -r test.uvprojx -j0 -o build.log`，看 `0 Error(s), 0 Warning(s)`
- 栈至少 2KB（`printf`/`sprintf` 嵌套 + 局部缓冲）

## 已知限制

- 本板 ADC3 校准**偶发卡住**（时好时坏）→ 超时 + 跳过校准
- 底板 CH340 损坏 → 必须外置 USB-TTL
- 没有 LCD 模块 → 实验里统一用 OLED 替代
- 24C02 与光传感模块**不在同一条总线**（PB10/11 vs PA6/7）

## 参考

- 更完整的实验记录、实测数据、踩坑原因分析见同目录 `README.md`（蓝药丸分册在 §4 末尾）
- Keil 烧录三连败全文复盘见同目录 `keil-flash-pitfalls.md`
