
# GMAC软件/驱动概要设计规格书（完整版）

---

## 一、简介

### 背景

本SOC使用自研GMAC IP，在内核中通过 **Platform Driver** 实现GMAC的初始化、数据收发、PHY管理等功能，为上层网络协议栈提供稳定可靠的网络通信能力。

GMAC驱动是系统网络通信核心组件之一，承担：

- 数据链路层数据转发  
- DMA高速数据收发  
- PHY链路状态维护  

---

### 参考资料

- 《芯片SPEC》  
- 《IP Design Spec》  
- Linux参考驱动：
  - drivers/net/ethernet/  

---

## 二、总体设计

### 需求概述

GMAC驱动需要实现：

#### ⭐ 基础通信能力
- 支持 10/100/1000Mbps 自适应速率  
- 支持全双工 / 半双工  

#### ⭐ 协议与控制能力
- MDIO接口PHY管理  
- 链路状态自动检测  

#### ⭐ 高性能数据收发
- DMA描述符环机制  
- NAPI中断优化  

#### ⭐ 可选扩展能力
- Wake-on-LAN  
- 网络唤醒  

---

### 系统说明

GMAC驱动属于Linux网络子系统：

主要通过：

- net_device接口与内核交互  
- platform_driver与硬件绑定  

典型工作流程：

```

probe → 硬件初始化 → 网络设备注册 → PHY连接 → 数据收发

````

---

### 设计思路

采用三层架构：

#### （1）硬件寄存器控制层
负责：
- MAC控制寄存器  
- 中断控制  
- 状态寄存器访问  

---

#### （2）DMA管理层
负责：
- TX/RX描述符管理  
- skb缓存管理  

---

#### （3）网络协议适配层
负责：
- 与TCP/IP协议栈交互  

---

### 关键设计原则

#### 分层设计
降低驱动耦合度。

#### 事件驱动
利用：
- 中断  
- NAPI  

提升系统吞吐。

#### PHY独立
通过 phylib 管理PHY。

---

### 设计方案

#### ① 平台驱动注册
probe阶段完成：

- 设备树资源解析  
- 时钟复位初始化  
- 中断号注册  

---

#### ② 网络设备注册

使用：

```c
alloc_etherdev()
register_netdev()
````

---

#### ③ DMA描述符初始化

建立：

* TX Ring Buffer
* RX Ring Buffer

使用连续物理内存。

---

#### ④ 中断管理

中断流程：

```
硬件中断 → 关闭中断源 → 调度NAPI → 批量处理数据
```

---

#### ⑤ PHY管理

使用：

* struct mii_bus
* phylib库

处理：

* 链路协商
* 速率自适应

---

## 三、模块划分

| 模块编号    | 模块名称      | 功能             |
| ------- | --------- | -------------- |
| GMAC-01 | 平台驱动模块    | 设备探测与初始化       |
| GMAC-02 | 网络适配模块    | net_device接口实现 |
| GMAC-03 | DMA管理模块   | 描述符环管理         |
| GMAC-04 | PHY管理模块   | MDIO通信         |
| GMAC-05 | 中断与NAPI模块 | 数据包处理          |

---

## 四、模块说明

### GMAC-01 平台驱动模块

核心函数：

* hn_probe
* hn_remove

流程：

1. 解析设备树
2. 映射寄存器
3. 硬件软复位
4. 申请私有结构体
5. 注册网络设备

---

### GMAC-02 网络设备模块

核心函数：

* hn_open
* hn_stop
* hn_start_xmit

#### hn_open

执行：

* 使能MAC收发引擎
* 注册PHY
* 启动NAPI

---

#### hn_stop

执行：

* 停止MAC引擎
* 注销PHY
* 释放资源

---

#### hn_start_xmit

流程：

```
skb → DMA映射 → 填写TX描述符 → 启动发送
```

---

### GMAC-03 DMA管理模块

#### RX处理

* 接收数据
* 构建skb
* 上报协议栈

#### TX处理

* 发送完成后回收资源

核心函数：

* hn_alloc_rxring_desc
* hn_tx_clean

---

### GMAC-04 PHY管理模块

核心函数：

* hn_mdio_read
* hn_mdio_write
* hn_set_speed

流程：

```
PHY链路协商 → adjust_link回调 → 配置MAC速率
```

---

### GMAC-05 中断与NAPI模块

核心函数：

* hn_interrupt
* hn_rx_poll

中断流程：

```
中断触发
↓
屏蔽中断
↓
调度NAPI
↓
批量收包
```

---

## 五、接口说明

---

### 14. hn_descriptor_init

功能：
初始化TX/RX描述符环。

函数：

```c
int hn_descriptor_init(struct hn_local *p_hn_local);
```

返回：

* 0 成功
* 非0 失败

---

### 15. hn_set_speed

功能：
配置MAC速率与双工模式。

调用：
PHY adjust_link回调。

```c
void hn_set_speed(struct hn_local *p_hn_local);
```

---

### 16. hn_alloc_rxring_desc

功能：
初始化RX skb缓存。

```c
static void hn_alloc_rxring_desc(struct hn_local *p_hn_local, int index);
```

示例：

```c
for (i = 0; i < HN_RX_DCNT; i++) {
    hn_alloc_rxring_desc(p_hn_local, i);
}
```

---

### 17. hn_mdio_read

功能：
读取PHY寄存器。

```c
int hn_mdio_read(struct mii_bus *bus, int phy_addr, int reg_addr);
```

返回：

* data & 0xffff
* 失败返回0xffff

---

### 18. hn_mdio_write

功能：
写PHY寄存器。

```c
int hn_mdio_write(
    struct mii_bus *bus,
    int phy_addr,
    int reg_addr,
    unsigned short value
);
```

---

### 19. hn_rx_poll

功能：
NAPI批量收包。

```c
static int hn_rx_poll(struct napi_struct *rx_napi, int budget);
```

返回：
实际处理包数。

---

### 20. hn_tx_clean

功能：
回收TX资源。

```c
static int hn_tx_clean(struct hn_local *hn_local, int budget);
```

---

## 六、数据结构设计

### 私有结构体 hn_local

核心成员：

* 寄存器基地址
* DMA资源
* PHY资源
* NAPI结构
* 统计信息

```c
struct hn_local {
    void __iomem *iobase;
    void __iomem *sysbase;
    void __iomem *phybase;

    struct net_device *ndev;
    struct platform_device *pdev;

    struct napi_struct rx_napi;
    struct napi_struct tx_napi;

    struct hn_dma_desc *tx_descs;
    struct hn_dma_desc *rx_descs;

    dma_addr_t tx_descs_addr;
    dma_addr_t rx_descs_addr;

    spinlock_t tx_lock;
    spinlock_t hw_lock;

    bool phy_defer;

    int hn_dbg;
    int hn_tx_packets;
    int hn_tx_interrupts;
};
```

---

## 七、错误处理

| 错误码     | 含义     |
| ------- | ------ |
| -ENOMEM | 内存分配失败 |
| -EIO    | 硬件访问错误 |
| -ENODEV | 设备不存在  |
| -EBUSY  | 设备忙    |

---

## 八、测试用例

### 功能测试

| 项目    | 方法               |
| ----- | ---------------- |
| 网络连通  | ping             |
| 吞吐量   | iperf3           |
| 速率自适应 | 强制PHY速率          |
| 中断测试  | /proc/interrupts |

---

### 性能测试

* CPU占用率
* 内存占用

---

### 可靠性测试

* 长时间稳定性测试
* 并发通信测试

---

## 九、修订记录

| 版本   | 时间   | 说明 |
| ---- | ---- | -- |
| V1.0 | 初始版本 |    |

---

## ⭐ 后续建议增强（高级版本建议）

如果是芯片级项目，建议进一步补充：

* ✔ GMAC寄存器映射表
* ✔ DMA时序图
* ✔ PHY状态机设计
* ✔ 中断合并机制
* ✔ QoS流控设计

---

```

---

如果你愿意，我可以再给你做一个：

🔥 **GMAC驱动终极论文/芯片规格书版本（非常强，适合答辩和评审）**  
包含：
- ⭐ 完整GMAC通信架构图  
- ⭐ DMA + NAPI + PHY完整时序设计  
- ⭐ 性能优化方案（吞吐量提升方案，非常加分）  
- ⭐ Linux网络驱动源码级结构解析  

如果你想冲 **顶级项目文档质量**，直接说：  
> 帮我做 GMAC 终极规格书版 🚀
```
