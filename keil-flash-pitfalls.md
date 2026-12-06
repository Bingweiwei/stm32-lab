# 蓝色药丸 Keil 烧录踩坑记：同一个 Size=0x1000，为什么之前失败、后来成功

> 环境：STM32F103C8T6 蓝色药丸（大概率兼容芯片）+ ATK CMSIS-DAP 烧录器 + Keil MDK (AC5)。
> 工程：寄存器级 ADC 实验，脚本从另一块芯片（STM32H750）的工程改造生成。
> 结果：烧录三连败，报错三种形态，最后发现 **RAM Size 参数从头到尾都是对的**。

## 一、现象：三种报错轮番出现

| 阶段 | 配置状态 | 报错 |
|---|---|---|
| ① 初次下载 | 调试器配置从 H750 工程复制而来；flash 范围声明 64K | `RDDI-DAP Error` + `Flash Download failed - Target DLL has been cancelled` |
| ② 手动把 RAM for Algorithm 的 Size 填成 0x1000 | 残留配置仍在 | `Flash Download failed - "Cortex-M3"` |
| ③ 删除残留配置文件 + flash 范围声明改为 128K | 与"能烧的工程"逐项一致 | `Erase Done, Programming Done, Verify OK` ✅ |

中间还观察到一个细节：Flash Download 选项卡的 **Address Range 只显示到 08000FFFH（4KB）**，而标准 STM32F10x Med-density 算法应该是 **0801FFFFH（128K）**——程序约 7KB，超出 4KB 覆盖范围，直接被拒。

## 二、误判：把 Size 当成了变量

阶段②报错恰好出现在"改 Size=0x1000"这个动作之后，很容易得出"Size 不对"的结论。
但对比一个**能正常烧录的同芯片工程**后发现：它的 RAM Size 同样是 0x1000——

**Size=0x1000 在失败和成功的配置里一模一样，它是"不变量"，不是"变量"。**

## 三、真正的两个根因

### 根因 1：FlashDriverDll 里的 flash 范围声明与算法文件不匹配

生成工程时，我按 C8 芯片的实际容量把 flash 范围填成了 64K：

```diff
- UL2CM3(... -FF0STM32F10x_128 -FS08000000 -FL010000 -FP0(...STM32F10x_128.FLM))
+ UL2CM3(... -FF0STM32F10x_128 -FS08000000 -FL020000 -FP0(...STM32F10x_128.FLM))
```

Keil 加载烧录算法（.FLM）时要求工程声明的范围与算法内部声明一致——
64K vs 128K 不匹配 → 算法加载被拒 → `Flash Download failed - "Cortex-M3"`。
（注意这个报错**不是**"没找到芯片"：SWD 连接一直是好的，IDCODE 0x1BA01477 都读到了。）

### 根因 2：test.uvoptx 跨芯片复用，残留 H750 调试器参数

uvoptx 里存着从 H750 工程带来的调试器参数（SWD 10MHz 时钟、H750 的算法引用等）。
这些参数在 F103 上把调试会话搞死 → 擦写启动后目标停止应答 → RDDI-DAP Error / Flash Time Out。

修复：**删除 test.uvoptx**，让 Keil 按当前器件重新生成，再手动确认
CMSIS-DAP、Max Clock 1MHz、算法条目即可。

## 四、修复后的配置（与"能烧的工程"逐项一致）

```
Flash Download 选项卡:
  Programming Algorithm: STM32F10x Med-density Flash, 128k,
                         Address Range 08000000H - 0801FFFFH   ← 128K 全覆盖
  RAM for Algorithm:     Start 0x20000000, Size 0x1000         ← 与之前相同！
  Erase: Sectors          勾选 Program / Verify / Reset and Run
调试器: CMSIS-DAP, Max Clock 1MHz
```

## 五、收获

1. **单个参数没有对错，参数组合才有对错。**
   `Size=0x1000` 在坏配置里"看起来是错的"，在好配置里就是对的——
   逐参数试错会绕远路，**拿一个能工作的完整配置做对照**一击即中。
2. **报错文本要读透**：`failed - "Cortex-M3"` 引号里是目标名，真实含义是
   "找不到覆盖该地址范围的算法"，而非"没找到芯片"——SWD 连接从头到尾都是好的。
3. **跨芯片复用工程文件，先删 uvoptx**：调试器参数、时钟、算法引用都是器件相关的，
   复制工程后让 Keil 重新生成一遍，再确认关键项。
4. **Address Range 显示是算法健康度的直观指标**：显示范围明显小于器件标称容量，
   就说明算法条目有问题，烧录必失败。

> 附：这块 H750 主控（另一块板）的 ADC12 外部输入级经三套自证实验确认损坏，
> 属硬件缺陷，与本烧录问题无关——硬件坏了要换板，配置错了要对齐，两者别混为一谈。
