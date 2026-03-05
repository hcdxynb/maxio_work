
# Tsen驱动概要设计

蒋林军 | 2025年1月6日修改  

---

## 一、简介

### 背景

本 SOC 使用自研 **Thermal Sensor（Tsen）IP**。  

在内核中通过 **Platform Driver** 完成 Tsen 初始化，并通过 **proc 文件系统节点** 获取当前芯片温度值。

### 参考资料

1. 《芯片SPEC》  
2. 《IP design spec》  
3. G2S驱动《drivers/...》  

---

## 二、总体设计

### 需求概述

Tsen 驱动需要实现：

- TSEN硬件初始化  
- 若芯片已经校准，则加载 efuse 校准参数  
- 通过 proc 节点显示当前 TSAD 值  
- 将 TSAD 值通过公式转换为温度值  

---

### 系统说明

Tsen 驱动主要功能包括：

- 读取 efuse map 中校准信息  
- 解析校准参数  
- 将 TSAD 转换为实际温度  

---

### 设计思路

Tsen 驱动采用：

- Platform Driver 架构  
- Proc 文件系统作为用户态交互接口  

驱动工作流程：

- Probe阶段完成硬件初始化  
- Proc节点提供温度查询能力  

---

### 设计方案

整体实现较简单：

1. Platform driver probe接口初始化TSEN  
2. 创建 proc 文件系统节点  
3. 通过 proc 节点输出温度数据  

优点：
- 实现简单  
- 调试方便  

缺点：
- 功能扩展性一般  

---

### 总体结构和模块划分

| 模块编号 | 模块名称 |
|---|---|
| PD-01 | TSEN初始化模块 |
| PD-02 | Proc节点模块 |

---

### 属性设计

#### 性能

- TSEN初始化时间 < 20ms  

#### 可靠性

- 必须严格遵循硬件上电时序  
- 初始化流程必须符合 Spec 规范  

#### 可调试性

- 通过 proc 节点输出：  
  - 当前温度  
  - TSAD值  
  - 校准参数  

#### 可测试性

（待补充）

#### 可维护性

- 温度计算公式来源于 TSEN Spec  
- 校准流程需严格对应 IP 设计文档  

---

## 三、模块说明

### TSEN初始化模块

初始化流程：

1. start  
2. hvm_tsen_probe  
3. hvm_tsen_init  
4. cpu_thermal_init  
5. tsen_c0_cfg  
6. tsen_c0_on  
7. end  

主要完成：
- 时钟配置  
- 寄存器初始化  
- 校准参数加载  

---

### Proc节点模块

Proc节点创建流程：

1. start  
2. tsen_proc_create  
3. proc_create_data  
4. end  

实现方式：

- 使用 `proc_create_data`  
- 绑定 `tsen_proc_fops`  
- 通过 `proc_tsen_open` 调用 `tsen_get_val`  

用于：
- 计算温度  
- 显示当前温度值  

---

## 四、接口说明

### 1. get_trim_from_efuse

功能：
- 从 efuse map 中读取 trim 信息  

函数原型：
```c
void get_trim_from_efuse(struct hvm_tsen_dev *hvm_dev);
````

调用关系：

* cpu_thermal_init → 该函数

---

### 2. tsen_c0_cfg

功能：

* TSEN硬件上电流程配置

函数原型：

```c
void tsen_c0_cfg(struct hvm_tsen_dev *hvm_dev);
```

---

### 3. tsen_c0_on

功能：

* 使能 TSEN

函数原型：

```c
void tsen_c0_on(struct hvm_tsen_dev *hvm_dev);
```

---

### 4. tsen_get_val

功能：

* Proc接口获取温度值

函数原型：

```c
static int tsen_get_val(struct seq_file *m, void *v);
```

调用路径：

* proc_tsen_open → tsen_get_val

---

## 五、数据结构设计

### hvm_tsen_dev 结构体

```c
struct hvm_tsen_dev {
    struct device *dev;      // 设备节点
    u32 index;               // tsen c0编号
    u16 trim[2];             // trim参数
    u16 tsad[4];             // ATE 30℃和75℃校准值
    int temp_k[2];           // 简单校准模式参数
    int trim_flag;           // 校准标志位
    void __iomem *glb_base;  // global寄存器基地址
    void __iomem *clk_base;  // clock寄存器基地址
    void __iomem *tsen_base; // tsen寄存器基地址
    void __iomem *efuse_base;// efuse寄存器基地址
};
```

---

## 六、出错处理

| 错误码    | 出错原因   |
| ------ | ------ |
| ENOMEM | 内存不足   |
| EIO    | IO访问错误 |

---

## 七、修订记录

| 版本   | 修改内容 | 日期         |
| ---- | ---- | ---------- |
| v1.0 | 初始版本 | 2025-01-06 |

---

