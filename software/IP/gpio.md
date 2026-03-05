
# GPIO驱动概要设计

康宗远、李翔 | 2024年12月9日修改  

---

## 一、简介

### 背景

本SOC使用 DesignWare 的 GPIO IP，在内核中实现符合 **gpiolib 标准框架** 的 GPIO 控制器驱动。

---

### 参考资料

- 《芯片需求》  
- 《芯片SPEC》  
- drivers/gpio/gpiolib.c  
- drivers/gpio/gpio-mmio.c  
- drivers/irqchip/irqchip.c  

---

## 二、总体设计

### 需求概述

GPIO驱动需要实现：

- 输出高低电平控制  
- 输入电平检测  
- 边沿触发中断  
- 电平触发中断  

---

### 系统说明

GPIO驱动需要实现 gpiolib 内核回调函数，使上层驱动通过标准 GPIO API 控制硬件。

---

### 设计思路

本GPIO控制器符合 gpio-mmio 驱动模型，因此：

- 可注册为 MMIO GPIO 控制器  

中断模型：

- GPIO bank共享GIC中断线  
- 同一bank GPIO中断为 shared 类型  

---

### 设计方案

驱动实现：

1. 注册 MMIO GPIO 控制器  
2. 注册 IRQ domain 中断控制  

---

## 三、总体结构和模块划分

| 模块编号 | 模块名称 |
|---|---|
| PD-01 | IO控制模块 |
| PD-02 | 中断模块 |

---

## 四、属性设计

### 性能

- GPIO初始化时间 < 1ms  

---

### 可靠性

- 支持接口乱序调用  
- 参数检查：
  - 指针合法性  
  - offset范围检查  

寄存器访问必须使用：

```

spin_lock_irq

```

---

### 可调试性

支持：

- DEBUG宏  
- Dynamic Debug  
- proc调试节点  

---

### 可测试性

可通过：

- sysfs  
- gpiod接口  

测试：

```

gpiod_set_value()
gpiod_get_value()
gpiod_direction_input()
gpiod_direction_output()

```

---

### 可维护性

- 关键函数必须注释  
- 关键流程必须文档化  

---

## 五、模块说明

---

### PD-01 IO控制模块

本驱动采用 MMIO GPIO 框架。

不需要实现：

- get  
- set  
- direction_input  
- direction_output  

而直接使用：

```

bgpio_init()

````

适用于：

- Memory mapped GPIO控制器  

---

### PD-02 中断模块

特点：

- GPIO bank共享GIC中断  

需要实现：

- set_type  
- enable  
- disable  
- request  

---

## 六、接口说明

---

### 1. dwapb_gpio_to_irq

功能：
GPIO编号转换为IRQ号。

函数：
```c
static int dwapb_gpio_to_irq(
    struct gpio_chip *gc,
    unsigned int offset
);
````

参数：

* gc：GPIO控制器
* offset：GPIO编号

返回：

* > 0 成功IRQ号
* =0 失败

---

### 2. dwapb_irq_enable

功能：
使能中断。

函数：

```c
static void dwapb_irq_enable(struct irq_data *d);
```

---

## 七、数据结构设计

---

### GPIO驱动核心结构体

```c
struct dwapb_gpio {
    struct device *dev;
    void __iomem *regs;
    struct dwapb_gpio_port *ports;
    struct irq_domain *domain;
};
```

字段说明：

* dev：设备节点
* regs：寄存器基地址
* ports：GPIO bank集合
* domain：中断域

---

### GPIO Bank结构

```c
struct dwapb_gpio_port {
    struct gpio_chip gc;
    bool is_registered;
    struct dwapb_gpio *gpio;
    unsigned int idx;
};
```

字段说明：

* gc：gpiolib核心
* idx：bank编号

---

## 八、错误处理

| 错误码     | 含义    |
| ------- | ----- |
| -EINVAL | 参数错误  |
| -EBUSY  | 设备忙   |
| -ENODEV | 设备不存在 |

---

## 九、测试用例

### 功能测试

| 分类    | 测试项     | 方法    |
| ----- | ------- | ----- |
| IO控制  | 高低电平    | sysfs |
| 中断    | 边沿触发    | 中断测试  |
| API测试 | gpiod接口 | 应用层调用 |

---

### 性能测试

* GPIO响应延迟
* 中断响应时间

---

### 可靠性测试

* 并发访问
* 长时间稳定运行

---

## 十、修订记录

| 版本   | 时间         | 修改人  |
| ---- | ---------- | ---- |
| V1.0 | 2024-12-09 | 初始版本 |

---

## ⭐ 后续扩展建议

可进一步补充：

* GPIO电源域控制
* 中断合并机制
* 功耗优化
* 电气特性控制

---

```
```
