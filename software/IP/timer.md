
# TIMER驱动概要设计

作者：李翔、庄晓楠
最后修改时间：2024年12月20日

---

# 一、简介

## 1.1 背景

本设计实现芯片内部 **Timer 控制器的 Linux 驱动程序**，用于提供系统定时功能以及用户空间定时接口。

Timer 控制器支持多个定时器并行运行，并可通过寄存器进行灵活配置，满足操作系统和应用程序的定时需求。

Timer 控制器具有如下功能特性：

1. 支持 **6 个 Timer 同时计数**
2. **32-bit 减法计数器**
3. Timer 时钟与 **PCLK 可同步或异步**
4. 支持 **三种计数模式**
5. 支持 **寄存器装载初始计数值**
6. 当前计数值 **可实时读取**
7. 当计数值减至 **0 时产生中断**

---

# 二、Timer工作模式

Timer 支持三种工作模式。

---

## 2.1 自由运行模式（Free-running Mode）

在自由运行模式下：

* Timer 持续进行递减计数

* 当计数值减到 **0** 时：

  ```
  自动回绕为 0xFFFFFFFF
  ```

* Timer 不停止，而是继续递减计数

特点：

* 持续运行
* 适合系统时间基准
* 不需要重新装载计数值

同时用户也可以：

* 重新写入 **LoadCount**
* Timer 会从新的值重新开始计数

但当计数到 **0** 时仍然回绕为 **0xFFFFFFFF**。

---

## 2.2 周期模式（Periodic Mode）

周期模式用于产生 **周期性中断**。

工作流程：

```
装载初值
      ↓
开始递减
      ↓
计数到0
      ↓
重新加载初值
      ↓
继续计数
```

特点：

* 自动 reload
* 周期稳定
* 常用于：

  * 系统 tick
  * 周期调度
  * 定时任务

---

## 2.3 单次模式（One-shot Mode）

单次模式用于 **一次性定时任务**。

工作流程：

```
装载初始计数值
      ↓
Timer 开始递减
      ↓
计数到0
      ↓
Timer 停止
```

特点：

* 计数结束后 **停止**
* 计数值保持 **0**
* 需要重新 enable 才能再次运行

适合：

* 超时控制
* 延时触发
* 单次定时事件

---

# 三、中断处理机制

Timer 的主要作用是 **定时产生中断**。

当 Timer 计数到 **0** 时：

```
触发 Timer IRQ
```

驱动中断处理流程如下：

```
Timer interrupt
      ↓
进入 IRQ Handler
      ↓
读取中断状态寄存器
      ↓
清除中断
      ↓
执行后续处理
```

### 清除中断方式

Timer 使用 **读清方式（Read Clear）**：

读取寄存器即可清除中断。

支持两种清除方式：

#### 清除单个Timer

读取：

```
timerX_eoi
```

#### 清除全部Timer

读取：

```
timer_seoi
```

即可一次性清除 6 个 Timer 的中断。

---

# 四、总体设计

## 4.1 需求概述

驱动需要提供用户空间接口，使应用程序可以通过 **ioctl** 控制 Timer。

主要功能包括：

* Timer 启动
* Timer 停止
* Timer 参数配置
* Timer 等待完成
* Timer 状态查询
* Timer 寄存器访问

---

## 4.2 系统说明

驱动系统结构如下：

```
用户应用 (APP)
        │
        │ ioctl
        ▼
Timer Driver
        │
        │ 寄存器访问
        ▼
Timer Hardware
```

驱动通过 **misc device（杂项设备）** 提供接口。

设备节点：

```
/dev/mtimer
```

---

# 五、设计思路

驱动整体设计思路如下：

1. 将 Timer 驱动注册为 **杂项设备**
2. 用户通过 **ioctl 接口控制 Timer**
3. 驱动内部实现

* Timer 寄存器配置
* Timer 启停控制
* Timer 中断处理
* Timer 同步等待

---

# 六、总体结构和模块划分

驱动主要模块如下：

```
                 Timer Driver
                       │
 ┌─────────────────────┼─────────────────────┐
 │                     │                     │
底层寄存器操作      中断处理模块          用户接口
 │                     │                     │
_timer_start()      maxio_timer_handler()  mtimer_ioctl()
_timer_stop()
_timer_cfg()
```

---

# 七、驱动模块说明

## 7.1 底层接口

底层操作 Timer 寄存器。

主要函数：

### `_timer_start`

功能：

```
启动 Timer
```

---

### `_timer_stop`

功能：

```
停止 Timer
```

---

### `_timer_cfg`

功能：

```
配置 Timer 参数
```

配置内容包括：

* mode
* loadcount
* clock

---

## 7.2 中断处理模块

### `maxio_timer_handler`

主要处理：

* oneshot 完成
* 定时完成
* 调度唤醒

主要流程：

```
进入IRQ
   ↓
清除Timer中断
   ↓
更新状态
   ↓
complete()
   ↓
唤醒等待线程
```

---

## 7.3 驱动入口

驱动初始化流程：

```
platform driver probe
        ↓
maxio_timer_probe()
        ↓
maxio_timer_init()
        ↓
注册 misc device
        ↓
申请 IRQ
```

---

# 八、控制接口设计

## 8.1 ioctl接口

核心接口：

```
mtimer_ioctl()
```

函数定义：

```
static long mtimer_ioctl(
        struct file *f,
        unsigned int cmd,
        unsigned long arg)
```

---

## 8.2 功能说明

支持以下操作：

| 命令               | 功能          |
| ---------------- | ----------- |
| MTIMER_CMD_CFG   | 配置 Timer    |
| MTIMER_CMD_START | 启动 Timer    |
| MTIMER_CMD_STOP  | 停止 Timer    |
| MTIMER_CMD_WAIT  | 等待 Timer 完成 |

---

## 8.3 参数说明

### 输入参数

| 参数   | 类型            | 说明      |
| ---- | ------------- | ------- |
| file | struct file * | 文件对象    |
| cmd  | unsigned int  | ioctl命令 |
| arg  | unsigned long | 参数      |

---

### 返回值

| 返回值     | 含义     |
| ------- | ------ |
| -EFAULT | 参数拷贝失败 |
| -1      | 不支持命令  |
| >=0     | 成功     |

---

# 九、使用示例

用户空间示例代码：

```c
void test_timer_oneshot(void)
{
    int ret;
    struct mtimer_cfg cfg;

    cfg.mode = MTIMER_MODE_ONESHOT;
    cfg.time_ms = 10;

    printf("test one shot start\n");

    ret = ioctl(fd, MTIMER_CMD_CFG, &cfg);
    if(ret){
        printf("err: ioctl cfg\n");
        return;
    }

    ret = ioctl(fd, MTIMER_CMD_START, 0);
    if(ret){
        printf("err: ioctl start\n");
        return;
    }

    ret = ioctl(fd, MTIMER_CMD_WAIT, 0);
    if(ret){
        printf("err: ioctl wait\n");
        return;
    }

    printf("test one shot done\n");
}
```

执行流程：

```
cfg
 ↓
start
 ↓
wait
 ↓
timer interrupt
 ↓
complete
 ↓
返回用户态
```

---

# 十、数据结构设计

## 10.1 Timer设备结构

```c
struct mtimer{
    u32 id;
    void __iomem *base;
    int irq;
    spinlock_t lock;
    char *procbuffer;
    struct completion done;
    struct miscdevice miscdev;
    int freq;
    int mode;
    int status;
    u32 loadcnt;
};
```

字段说明：

| 字段         | 说明      |
| ---------- | ------- |
| id         | Timer编号 |
| base       | 寄存器基地址  |
| irq        | 中断号     |
| lock       | 自旋锁     |
| procbuffer | proc缓冲  |
| done       | 完成同步    |
| miscdev    | 杂项设备    |
| freq       | 时钟频率    |
| mode       | Timer模式 |
| status     | 运行状态    |
| loadcnt    | 初始计数    |

---

## 10.2 本地设备结构

```c
struct mtimer_local{
    u32 num;
    void __iomem *base;
    struct mtimer *timer;
    struct platform_device *pdev;
};
```

字段说明：

| 字段    | 说明         |
| ----- | ---------- |
| num   | Timer数量    |
| base  | 控制器基地址     |
| timer | Timer实例    |
| pdev  | platform设备 |

---

# 十一、驱动属性设计

## 11.1 性能要求

* 驱动加载时间

```
< 10ms
```

* 驱动卸载时间

```
< 10ms
```

---

## 11.2 可靠性

要求：

1. 检查用户输入参数
2. 验证指针合法性
3. 检查寄存器 offset
4. 避免非法访问

锁使用规范：

* 加锁后不能调用可能 **sleep 的函数**
* 锁必须 **成对释放**

资源管理：

```
申请
  ↓
使用
  ↓
释放
```

确保：

* 无内存泄露
* 无资源泄露

---

## 11.3 并发安全

所有寄存器访问必须使用：

```
spin_lock_irqsave()
spin_unlock_irqrestore()
```

避免：

* 多线程并发访问
* 中断竞争
* 配置错误

---

## 11.4 可调试性

支持 **调试打印控制**

通过 ioctl 控制：

```
enable debug
disable debug
```

---

## 11.5 可维护性

代码规范：

1. 核心函数必须添加注释
2. 用户接口返回值必须明确
3. 关键路径添加日志

---

# 十二、出错处理

驱动应处理以下错误情况：

| 错误类型             | 处理方式       |
| ---------------- | ---------- |
| 参数错误             | 返回 -EINVAL |
| copy_from_user失败 | 返回 -EFAULT |
| 不支持命令            | 返回 -ENOTTY |
| 资源申请失败           | 返回 -ENOMEM |
| IRQ申请失败          | 打印错误并退出    |

---

# 十三、参考资料

1. 芯片 **Timer Controller SPEC**
2. Linux Kernel Driver Model
3. Linux Device Driver Documentation

---

如果你需要，我还可以帮你把这份文档 **升级成更完整的驱动设计文档版本（约8000字级别）**，包括：

* 📊 **驱动流程图**
* 📊 **Timer寄存器结构图**
* 📊 **完整驱动调用时序图**
* 📊 **Linux驱动框架分析**

这样基本就是 **芯片厂驱动设计说明书级别的文档**。
