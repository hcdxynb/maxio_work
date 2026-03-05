
# Shell脚本编程速查笔记

## 1 Shell简介

### 1.1 Shell是什么

Shell 是 **用户与 Linux 内核之间的命令解释器**，负责：

* 接收用户命令
* 解释执行
* 调用系统程序

常见 Shell 类型：

| Shell | 全称                 |
| ----- | ------------------ |
| sh    | Bourne Shell       |
| bash  | Bourne Again Shell |
| csh   | C Shell            |
| ksh   | Korn Shell         |
| tcsh  | TENEX C Shell      |
| zsh   | Z Shell            |

---

### 1.2 查看当前 Shell

```bash
echo $SHELL
```

示例

```
/bin/csh
```

---

### 1.3 查看系统安装的 Shell

```bash
cat /etc/shells
```

示例：

```
/bin/sh
/bin/bash
/usr/bin/bash
/bin/tcsh
/bin/csh
/bin/ksh
/bin/zsh
```

---

# 2 第一个 Shell 程序

## Hello World

```bash
#!/bin/csh -f

echo "** Hello World"

set now_time = `date +%Y%m%d`

echo "** now time is: $now_time"
echo "** My first shell script: $0"
```

---

## 执行方式

### 方式1

```bash
csh -f hello_world.sh
```

### 方式2（推荐）

```bash
chmod +x hello_world.sh
./hello_world.sh
```

### 方式3

```bash
source hello_world.sh
```

---

## 执行结果示例

```
** Hello World
** now time is: 20260302
** My first shell script: hello_world.sh
```

---

# 3 Shell基本语法

## 3.1 元字符

| 符号 | 作用      |
| -- | ------- |
| =  | 变量赋值    |
| $  | 变量引用    |
| >  | 输出重定向   |
| >> | 追加输出    |
| <  | 输入重定向   |
| |  | 管道      |
| &  | 后台运行    |
| () | 子Shell  |
| {} | 当前Shell |
| && | 前成功再执行  |
| || | 前失败再执行  |
| ~  | Home目录  |

---

## 3.2 条件表达式

### 比较运算

```
<  <=  ==  >=  >
```

### 字符串匹配

```
a =~ *.str
a !~ *.str
```

### 逻辑运算

```
&&
||
!
```

---

# 4 变量

## 定义变量

```bash
set var1 = val1
```

使用：

```bash
echo $var1
```

---

## 从命令获取变量

```bash
set date = `date +%Y%m%d`
```

---

## 取消变量

```bash
unset var1
```

---

## 判断变量是否存在

```
$?var
```

示例：

```bash
if ($?PATH) then
  echo "PATH exist"
endif
```

---

# 5 数组

定义数组

```bash
set sh_array = (bash csh tcsh zsh)
```

特点：

* 下标 **从1开始**

获取所有元素：

```bash
$array_name
$array_name[*]
```

获取数组长度：

```bash
$#array_name
```

---

# 6 条件语句

## if

```bash
if (condition) then
  command
else
  command
endif
```

---

## 多条件

```bash
if (condition1) then
  do AAA
else if (condition2) then
  do BBB
else
  do CCC
endif
```

---

# 7 循环

## foreach

```bash
foreach var ($array)
  echo $var
end
```

---

## while

```bash
set idx = 1

while (1)
  echo $idx
  @ idx++

  if ($idx >= 5) break
end
```

输出

```
1
2
3
4
```

---

# 8 switch语句

```bash
switch ($var)

case val1:
  command
  breaksw

case val2:
  command
  breaksw

default:
  command
  breaksw

endsw
```

注意：

```
breaksw 必须写
```

否则会 **继续执行后面的case**。

---

# 9 文件状态检测

| 参数 | 说明   |
| -- | ---- |
| -e | 文件存在 |
| -d | 目录存在 |
| -r | 可读   |
| -w | 可写   |
| -x | 可执行  |
| -l | 链接   |
| -s | 文件非空 |

示例

```bash
if (-e test.txt) then
  echo "file exist"
endif
```

---

# 10 参数处理

## 特殊变量

| 变量     | 含义   |
| ------ | ---- |
| $0     | 脚本名  |
| $1 $2  | 参数   |
| $#argv | 参数数量 |
| $*     | 所有参数 |
| $<     | 标准输入 |

---

## 获取参数

```bash
if ($#argv == 0) then
  echo "no argv"
  exit 1
endif
```

---

## 获取用户输入

```bash
echo "yes or no\c"

set input = ($<)

if ($input == yes) then
  echo "OK"
endif
```

---

# 11 常用系统命令

## setenv

设置环境变量

```bash
setenv SIM_DIR $VERIFY_DIR
```

---

## find

查找文件

```bash
find . -name "*.c"
```

示例

```
find . -type f -name "*.log"
```

---

## grep

文本搜索

```
grep -n error log.txt
```

常用参数：

| 参数 | 作用    |
| -- | ----- |
| -i | 忽略大小写 |
| -n | 显示行号  |
| -v | 反向匹配  |
| -o | 只显示匹配 |
| -c | 统计    |

---

## sed

文本替换

示例

```bash
sed 's/old/new/g' file.txt
```

直接修改文件

```bash
sed -i 's/old/new/g' file.txt
```

---

## awk

按列处理文本

示例

```bash
awk '{print $1}' file.txt
```

按分隔符：

```bash
awk -F ':' '{print $1}' /etc/passwd
```

---

# 12 实例脚本

自动拷贝上传文件

```bash
#!/bin/csh -f

set upload_dir = "/upload/upload_y"
set dest_dir = "/work/upload"

set upload_file = (`ls $upload_dir`)

if ($#upload_file == 0) then
  echo "no file"
  exit 1
endif

foreach file ($upload_file)

  set src = "$upload_dir/$file"
  set dst = "$dest_dir/$file"

  if (-e $dst) then
    echo "exist skip"
    continue
  endif

  cp -rf $src $dst

end
```

---

# 13 Shell编程注意事项

⚠ **脚本开头必须指定Shell**

```
#!/bin/csh -f
```

---

⚠ **避免source .cshrc**

```
#!/bin/csh -f
```

参数 `-f` 可以 **跳过 .cshrc**。

---

⚠ **删除文件必须判断路径**

危险写法

```
rm -rf $dir/*
```

如果 `$dir` 为空：

```
rm -rf /*
```

会直接删系统。

---

⚠ **PATH避免重复**

```
PATH
LD_LIBRARY_PATH
```

重复添加会导致 **环境变量过长报错**。

---

# 总结（培训核心）

Shell脚本主要掌握：

1️⃣ 基本语法
2️⃣ 条件判断
3️⃣ 循环
4️⃣ 文件检测
5️⃣ 参数处理
6️⃣ Linux工具（grep sed awk）

---

💡 如果你愿意，我可以 **帮你把这份资料升级成三样更实用的版本**：

1️⃣ **带目录可打印 PDF（培训资料版）**
2️⃣ **Shell 命令速查表（1页A4版）**
3️⃣ **Linux常用脚本模板库（10个常用脚本）**

比如这种：

```
scripts/
│
├── backup.sh
├── auto_compile.sh
├── log_clean.sh
├── auto_upload.sh
└── env_init.sh
