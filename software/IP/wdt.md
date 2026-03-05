
# WDT驱动概要设计

吴江宇 | 2024年12月30日修改  

---

## 一、简介

### 背景

看门狗（WatchDog）用于系统异常情况下，在一定时间内发出复位信号，以复位整个系统。系统复位后计数器的初始值为 **32'h3EF1480**。如果没有继续进行 `load` 操作，计数器将开始进行减法计数，直到计数器减至0，或通过向寄存器 `WdRestart` 写入 **16'h5AB9** 触发计数器重新加载。  

计数器的加载值由寄存器 `WdLoad` 配置。计数时钟源可以是 **pclk**，也可以是经过采样后的 **watchdog clock**，可通过寄存器 `WdCR[4]` 进行配置。  

当计数器减到0后，将产生中断信号和复位信号，其输出受寄存器中断/复位使能位控制。

### 参考资料

1. 《芯片需求》  
2. 《芯片SPEC》  
3. 《drivers/watchdog/wdt-hvm030.c》  
4. 《drivers/watchdog/wdt-hvm030.h》  

---

## 二、总体设计

### 需求概述

- 内部具有一个32bit减法计数器，计数时钟源可配置  
- 支持超时时间间隔（计数初值）可配置  
- 支持寄存器锁定，防止寄存器被误改  
- 支持超时中断产生  
- 支持复位信号产生  
- 支持中断超时未处理触发复位  
- 支持调试模式  
- 系统复位后计数值重置  
- 支持CPU进入Debug状态后停止计数  
- 支持寄存器写保护功能  

### 系统说明

WDT驱动采用**杂项设备（miscdevice）**方式注册，通过 **ioctl** 接口向用户层提供控制能力。

### 设计思路

WDT驱动被注册为杂项设备，用户可通过如下接口控制：

- open：使能WDT  
- write：喂狗操作  
- ioctl：配置WDT参数  
- release：释放设备  

### 设计方案

驱动整体结构如下：

1. WDT probe函数完成设备注册  
2. 提供 open 回调函数（使能WDT）  
3. 提供 write 回调函数（喂狗）  
4. 提供 unlocked_ioctl 回调函数（配置WDT参数）  
5. 提供 release 回调函数  

### 总体结构和模块划分

| 模块编号 | 模块名称 |
|---|---|
| PD-01 | open模块 |
| PD-02 | ioctl模块 |
| PD-03 | write模块 |
| PD-04 | release模块 |

---

### 属性设计

#### 性能

（略，待补充）

#### 可靠性

1. 接口调用顺序无关性  
2. 参数合法性校验：  
   - 指针有效性  
   - 偏移量是否溢出  
   - 配置参数范围检查  

#### 可调式性

- 通过 `#define DEBUG` 宏  
- 配合内核 Dynamic Debug 机制控制打印信息  

#### 可测试性

- 提供用户层 Demo 程序进行功能测试  

#### 可维护性

- 关键回调函数必须添加功能注释  
- 关键流程必须添加操作说明  

---

## 三、模块说明

### PD-01 open模块

功能包括：

1. 设置WDT喂狗超时时间  
2. 设置中断超时时间  
3. 配置为超时复位模式  
4. 使能WDT  

---

### PD-02 ioctl模块

支持的控制命令包括：

- WDIOC_GETSUPPORT：获取驱动支持功能  
- WDIOC_GETSTATUS：获取WDT状态  
- WDIOC_KEEPALIVE：喂狗  
- WDIOC_SETTIMEOUT：设置新的load值  
- WDIOC_GETTIMEOUT：获取当前load值  
- WDIOC_SETOPTIONS：设置运行模式  

---

### PD-03 write模块

实现：

- 用户态写操作触发喂狗功能  

---

### PD-04 release模块

- 将 `g_driver_open` 原子变量清零  
- 防止设备被重复注册  
- 关闭WDT资源  

---

## 四、接口说明

### 1. hvm_wdt_ioctl

功能：
- 实现喂狗  
- 设置超时时间  

函数原型：
```c
static long hvm_wdt_ioctl(
    struct file *file,
    unsigned int cmd,
    unsigned long arg
);
````

输入参数：

* file：文件结构体指针
* cmd：控制命令
* arg：参数

返回值：

* -ENOTTY：无效控制命令
* 0：执行成功

---

### 2. hvm_wdt_write

功能：

* 喂狗回调函数

函数原型：

```c
static ssize_t hvm_wdt_write(
    struct file *file,
    const char *buf,
    size_t count,
    loff_t *ppos
);
```

---

### 3. hvm_wdt_open

功能：

* 打开WDT功能

函数原型：

```c
static int hvm_wdt_open(
    struct inode *inode,
    struct file *file
);
```

返回值：

* 0：成功
* -EINVAL：打开失败

---

## 五、数据结构设计

### 1. file_operations结构

```c
static struct file_operations hvm_wdt_fops = {
    .owner = THIS_MODULE,
    .llseek = no_llseek,
    .write = hvm_wdt_write,
    .unlocked_ioctl = hvm_wdt_ioctl,
    .open = hvm_wdt_open,
    .release = hvm_wdt_release,
};
```

---

### 2. miscdevice结构

```c
static struct miscdevice hvm_wdt_miscdev = {
    .minor = WATCHDOG_MINOR,
    .name = "watchdog",
    .fops = &hvm_wdt_fops,
};
```

---

### 3. 错误处理

| 错误码    | 原因      |
| ------ | ------- |
| EINVAL | 打开WDT失败 |
| ENOTTY | 无效控制命令  |

---

## 六、修订记录

| 版本   | 修改内容 | 日期         |
| ---- | ---- | ---------- |
| v1.0 | 初始版本 | 2024-12-30 |

---

## 七、附录