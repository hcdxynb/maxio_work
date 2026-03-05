
# Apollo芯片 Romcode 概要设计说明书

---

# 1. 简介

## 1.1 编写目的

本文档主要介绍 **Apollo 芯片 Romcode 的设计**，主要包括：

* 安全启动与非安全启动介绍
* 总体启动流程
* 启动出错信息

**预期读者：**

* 系统设计者
* 使用者
* 各 IP Designer
* 产品经理

---

## 1.2 背景

Apollo 系列产品是公司自主打造的 **嵌入式芯片系列**，属于新一代 **LED 显示智能芯片**。

芯片参考公司现有主流产品应用，提供完整的：

* 图像采集
* 图像处理
* 视频编码

等功能。

---

## 1.3 术语和缩写

| 缩写     | 说明                            |
| ------ | ----------------------------- |
| EFUSE  | 一次性可编程存储单元，用于存储关键配置和安全信息      |
| AES    | 高级加密标准，对称加密算法                 |
| RSA    | 非对称加密算法，用于数字签名和密钥交换           |
| SHA256 | 安全哈希算法，用于生成数据摘要               |
| FMC    | Flash Memory Controller，闪存控制器 |
| SPINOR | 串行接口 NOR Flash                |
| UART   | 通用异步收发传输器                     |
| PLL    | 锁相环                           |
| DDR    | 双倍数据率动态随机存储器                  |
| XIP    | Execute In Place，就地执行         |

---

## 1.4 参考资料

* Apollo Romcode 需求文档

---

# 2. 总体架构

---

# 2.1 系统说明

Apollo 芯片集成以下模块：

* 单核 **RISC-V 32bit ECLIC 处理器**
* **Cipher 硬件加解密模块**
* **EFUSE**
* **FMC Flash 控制器**
* **视频子系统**

本文档描述 **Romcode 设计思想**以及 **芯片上电后 Romcode 如何引导系统启动**。

包括：

* 安全启动流程
* 非安全启动流程

---

# 2.1.1 地址空间映射

RISC-V 处理器上电默认：

```
PC = 0x00000000
```

因此 **0 地址必须存放程序代码**。

通常：

* SoC 内置 **ROM**
* 或外部支持 **XIP 的存储器**

---

## 标准启动流程

```
Romcode
   ↓
Bootloader
   ↓
RTOS(APP)
```

详细流程：

1️⃣ Romcode 从外部存储读取 **stage1 + uboot**

2️⃣ Romcode 将 **stage1** 读入 **SRAM 运行**

3️⃣ stage1 完成：

* DDR 初始化
* PLL 初始化

4️⃣ stage1 将 **uboot** 读取到 DDR

5️⃣ uboot 读取 **RTOS 镜像**

6️⃣ RTOS 启动 **用户应用程序**

---

## Apollo 支持启动方式

* SPI NOR Flash 启动
* UART 串口启动

---

# 2.1.2 系统启动方式选择

所有启动方式均由 **Romcode 引导**

映射关系：

```
bootrom
   ↓
地址 0x00000000
   ↓
CPU 从 0 地址启动
```

支持模式：

* IRAM 启动（Debug）
* 外部 SPI NOR Flash 启动
* BOOTROM 引导 SPI NOR 启动（2线模式）
* UART 升级模式
* 快速启动模式

---

# 2.1.3 Bootloader 启动

**stage1 第一阶段启动程序**

主要功能：

* DDR 初始化
* PLL 初始化
* 引导第二阶段

---

## stage1 头部

```
前 32 字节
存储 stage1 大小
```

---

# 2.5 可测试性设计

---

# 2.5.1 白板寄存器

Romcode 通过 **白板寄存器记录执行过程**

用于：

* Debug
* 启动问题定位

宏定义：

```c
#define SIM_VAL(v) ((*(volatile unsigned int *)(0x10010054)) = (v))
```

正式版本：

```
宏为空
```

---

# 2.5.2 代码执行过程记录

执行过程写入：

```
scratch3 = 0x10010054
```

例如：

```
0x5c5c0301
```

表示：

```
nor模块执行阶段
```

具体含义：

以代码为准。

---

# 2.5.3 测试结果保存

启动成功标志：

读取寄存器：

```
0x10010050
```

成功值：

```
0x5a6b7c8d
```

---

## 仿真结果存储位置

```
SRAM
0x0602FF00
```

---

## 数据结构

```c
typedef struct _TEST_CASE_RESULT
{
    volatile GLOBAL_BITS modu_flash;
    volatile WORD_BITS base_case;
    volatile WORD_BITS cipher_case;
    volatile WORD_BITS uart_case;
    volatile WORD_BITS nor_case;
} TEST_CASE_RESULT;
```

Romcode 测试需覆盖：

* 所有错误分支
* 所有测试项

---

# 2.6 可配置设计

使用宏：

```
COSIM_ASIC
```

用于区分：

* cosim 仿真环境
* ASIC 实际环境

---

# 3. 模块说明

---

# 3.1 PD-001 SPI NOR 启动

功能：

初始化 **FMC 控制器**

从：

```
SPI NOR Flash
```

读取数据到：

```
RAM 0x06020000
```

子模块：

* PD-001-001 `hvmfmc_host_init_nor`
* PD-001-002 `nor_x1_read_only`

---

# 3.2 PD-002 安全启动

功能：

对 Bootloader 执行：

* 解密
* 验签

确保：

* 来源合法
* 内容未被篡改

---

子模块：

* PD-002-001 `chanx_cipher_dma_flow`
* PD-002-002 `hash_mult_dma_new`
* PD-002-003 `cipher_rsa_flow`

---

# 3.3 PD-003 UART 启动

功能：

用于：

* 调试
* 系统恢复

当外部存储损坏时：

通过 **UART 下载 Bootloader**

并：

* 运行系统
* 回写 Flash

---

子模块：

* PD-003-001 `uart_early_init`
* PD-003-002 `uart_fflush`
* PD-003-003 `uart_early_putc`
* PD-003-004 `uart_early_puts`
* PD-003-005 `uart_early_put_hex`

---

# 4. 系统出错处理设计

---

# 4.1 出错信息

错误信息存放寄存器：

```
scratch3
0x10010054
```

错误格式：

```
0x55050001
```

含义：

| 字段   | 含义        |
| ---- | --------- |
| 0x55 | Romcode阶段 |
| 0x06 | SPI NOR模块 |

---

# 4.1.1 NOR 启动错误码

| 错误码        | 含义                          |
| ---------- | --------------------------- |
| 0x55060000 | SPINOR_CMD_EXE_TIMEOUT      |
| 0x55060001 | SPINOR_FPU_TASK_STATUS_ERR  |
| 0x55060002 | SPINOR_READ_STAGE1_HASH_ERR |

---

# 4.1.2 Cipher 启动错误码

| 错误码        | 含义                     |
| ---------- | ---------------------- |
| 0x55030000 | CIPHER_STAGE1_SIZE     |
| 0x55030001 | CIPHER_BIN_SIZE        |
| 0x55030005 | CIPHER_DEC_RSA         |
| 0x55030006 | CIPHER_DEC_RSA_POLLING |

---
