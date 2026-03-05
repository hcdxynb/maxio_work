
# PWM驱动设计概要

刘昕 | 今天修改  

---

## 一、简介

### 背景

本 SOC 使用自研 PWM IP，在内核中需要实现符合 **Linux PWM标准子系统框架** 的驱动，同时支持自研 IP 的扩展功能。

---

### 参考资料

- 《芯片需求》  
- 《芯片SPEC》  

---

## 二、总体设计

### 需求概述

PWM 驱动需要向用户层提供以下能力：

#### 基础控制能力
- 可配置 PWM 频率  
- 可配置占空比  

#### 运行模式支持
- Free run模式  
  - 连续输出 PWM 波形  

- User define模式  
  - 可配置发送固定个数 PWM 波形（0~1023）  
  - 波形发送完成后产生中断  

#### 波形控制能力
- PWM波前延时控制（delay cnt）  
- 波形延时电平控制（delay mode）  
- 初始波形状态自定义  

#### 系统控制能力
- PWM暂停（suspend）  
- PWM继续（continue）  
- 时钟源切换：
  - 24M  
  - 50M  
  - 100M  
  - 200M  

#### 多通道能力
- 12路 PWM 实例化  
- 支持：
  - 单独通道使能  
  - 多通道同步使能  

---

### 系统说明

PWM 子系统注册后，可通过：

```

/sys/class/pwm/pwmN

````

调用 PWM 标准接口配置：

```c
static struct pwm_ops hvm_pwm_ops = {
    .owner = THIS_MODULE,
    .enable = hvm_pwm_enable,
    .disable = hvm_pwm_disable,
    .config = hvm_pwm_config,
};
````

---

### 扩展功能设计

由于部分自研功能无法通过 PWM 标准子系统完成，需额外：

* 注册 misc 设备
* 使用 ioctl 接口实现扩展控制

扩展IOCTL命令：

```
IOCTL_HVM_PWM_CONTINUE
IOCTL_HVM_PWM_SUSPEND
IOCTL_HVM_PWM_ENABLE_ALL
IOCTL_HVM_PWM_DISABLE_ALL
IOCTL_HVM_PWM_CLK_SEL
```

---

### 设计思路

驱动采用：

* PWM标准子系统框架
* MISC字符设备补充扩展功能

通过：

* pwm_ops 提供标准接口
* misc ioctl 提供非标准功能

---

### 加载卸载要求

驱动加载卸载时间要求：

* ≤ 20ms

注意：

* 避免使用 xsleep()
* 推荐使用 xdelay()

资源管理必须遵循：

* 申请释放成对原则

资源类型包括：

* vmalloc / vfree
* kmalloc / kfree
* ioremap / iounmap
* proc_create / proc_remove
* lock init / destroy
* register / deregister

---

### 设计方案

初始化阶段：

1. 注册 PWM core 结构体
2. 实例化 pwm_ops
3. 提供标准 PWM 控制接口

非标准功能：

* 通过 misc ioctl 实现

---

### 总体结构划分

| 模块编号   | 模块名称     |
| ------ | -------- |
| PWM-01 | PWM子系统   |
| PWM-02 | MISC扩展节点 |

---

## 三、模块说明

### PWM-01 PWM子系统

完成：

* PWM硬件初始化
* 波形参数配置
* 使能/关闭控制

（流程图可根据实际芯片设计补充）

---

### PWM-02 MISC协节点

提供：

#### 支持接口

* open
* unlocked_ioctl
* remove

#### ioctl功能

* pwm_mode_config
* pwm_suspend
* pwm_continue
* 多通道控制

---

## 四、接口说明

### 1. hvm_pwm_config

**功能说明**
配置 PWM 频率和占空比。

**函数原型**

```c
int hvm_pwm_config(
    struct pwm_chip *chip,
    struct pwm_device *pwm,
    ...
);
```

**输入参数**

* chip：PWM控制器抽象结构
* pwm：PWM通道对象
* 频率参数
* 占空比参数

---

### 2. hvm_pwm_enable

**功能说明**
使能 PWM 通道。

```c
int hvm_pwm_enable(
    struct pwm_chip *chip,
    struct pwm_device *pwm
);
```

---

### 3. hvm_pwm_disable

**功能说明**
关闭 PWM 输出。

```c
int hvm_pwm_disable(
    struct pwm_chip *chip,
    struct pwm_device *pwm
);
```

---

### 4. pwm_open

**功能说明**
获取 PWM 私有数据。

```c
static int pwm_open(
    struct inode *inode,
    struct file *filp
);
```

---

### 5. pwm_device_ioctl

**功能说明**
处理扩展 PWM 控制命令。

```c
static long pwm_device_ioctl(
    struct file *filp,
    unsigned int cmd,
    unsigned long arg
);
```

参数：

* cmd：IOCTL命令码
* arg：命令参数

---

## 五、数据结构设计

### PWM捕获结构

```c
struct pwm_capture {
    unsigned int period;
    unsigned int duty_cycle;
};
```

---

### PWM私有控制结构

```c
struct pwm_private {
    int dev_id;
    int irq_n_plus;
    int pwm_mode;
    int pwm_pulse_cnt;
    int pwm_delay_cnt;
    int pwm_delay_type;
    struct pwm_capture config;
};
```

---

### PWM控制器结构

```c
struct hvm_pwm_chip {
    struct pwm_chip chip;
    struct pwm_private data;
    struct mutex lock;
    struct clk *clk;
    void __iomem *base;
    void __iomem *glb;
    struct miscdevice miscdev;
};
```

---

## 六、错误处理

| 错误码     | 出错原因  |
| ------- | ----- |
| -ENODEV | 设备不存在 |

---

## 七、测试用例

### 功能测试

| 分类 | 测试项              | 测试方法             |
| -- | ---------------- | ---------------- |
| 功能 | PWM频率            | sysfs配置不同频率      |
| 功能 | 时钟与相位            | 切换时钟源与delay mode |
| 功能 | Suspend/Continue | ioctl控制          |
| 功能 | API测试            | 验证返回值            |
| 功能 | 多通道控制            | 批量使能关闭           |

---

### 性能测试

| 项目    | 方法         |
| ----- | ---------- |
| CPU占用 | 12路PWM同时运行 |
| 内存占用  | 长时间稳定运行    |

---

### 可靠性测试

* 多线程并发访问测试
* 长时间稳定性测试

---

## 八、修订记录

| 序号 | 变更时间 | 版本   | 变更人 |
| -- | ---- | ---- | --- |
| 1  | -    | v1.0 | -   |

---

```

---

如果你愿意，我可以帮你做一个**PWM驱动超高端版本（非常推荐 ⭐⭐⭐⭐⭐，适合芯片项目评审或论文答辩）**：

✅ PWM + 中断 + DMA调度完整时序图设计  
✅ Linux PWM子系统源码级架构解析  
✅ 自研PWM IP功能扩展设计（这是最加分的部分）  
✅ 性能优化方案（中断合并 / 波形缓存调度）  

如果你是做芯片项目文档，我强烈建议做这个版本。直接说一句：  
> 帮我做 PWM 高级规格书版  

我可以给你一份非常强的工业级文档 👍
```
