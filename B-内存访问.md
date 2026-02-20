# 1 内存地址
虽然AufScript通过定义列表的机制支持变量名，但是变量存储的核心还是内存区域的确定地址，因此推荐直接使用静态地址存储数据。

数据以字节的形式存储在内存中，只在读写时规定数据类型，数据类型分为**整型**（int）、**浮点型**（float）和**字符串**（str）。整型和浮点型小端存储，字符串大端存储。一个有效的内存位置定义包含三个部分：**类型**、**长度**和**起始位置**，类型用特殊符号“$”、“~”和“#”表示，其后是内存长度，长度后方括号内为起始地址。例如以下几个均为有效的内存地址：
``` asm
$4[0]     ;开始于0的4字节整型，即int32；
~8[16]    ;开始于16的8字节浮点型，即IEEE754规定的binary64；
#32[128]  ;开始于128的字符串，长度为32个字节；
$10H[10H] ;开始于0x10的长度为0x10的整型数；
~4[880H]  ;开始于0x880的长度为4字节浮点型，即IEEE754规定的binary32；
```
## 1.1 内存赋值与显示
使用`mov`指令将后一个参数的值赋值给前一个：
``` asm
mov $4[0], 12345
println $4[0]
mov $4[0], 123456789
println $4[0]
mov ~8[4], 123.45
println ~8[4]
mov ~8[4], -7.64e-2
println ~8[4]
mov #20[12], "AufScriptString"
println #20[12]
```
输出：
``` text
12345
123456789
123.45
-0.0764
AufScriptString
```

## 1.2 十六进制赋值与显示
在`mov`等指令的参数中写带有`H`结尾的数字，可以解析为十六进制数值，使用`hex`和`hexln`可以查看内存的十六进制数值：
``` asm
mov $4[0], 7FFFH
println $4[0]
hexln $4[0]
mov ~8[4], 12345H
println ~8[4]
hexln ~8[4]
mov ~8[4], B2A9H
println ~8[4]
hexln ~8[4]
mov ~8[4], F.1A43C1H
println ~8[4]
hexln ~8[4]
mov #20[12], "AufScriptString"
println #20[12]
hexln #20[12]    
```
输出：
``` text
+32767
00007FFF
74564.999999999971000
40F2344FFFFFFFFE
45736.999999999964000
40E6551FFFFFFFFB
15.102596342563629
402E348782000000
AufScriptString
0000000000417566536372697074537472696E67
```

## 1.3 二进制赋值与显示
在`mov`等指令的参数中写带有`B`结尾的数字，可以解析为二进制数值，使用`bin`和`binln`可以查看内存的二进制数值：
``` asm
mov $2[32], 255
hexln $2[32]
binln $2[32]
mov ~4[34], 11010.1010010B
println ~4[34]
hexln ~4[34]
binln ~4[34] 
```
输出：
``` text
00FF
0000000011111111
26.640625
41D52000
01000001110101010010000000000000
```

# 2 内存操作
## 2.1 内存填充
### 2.1.1 值填充
使用`fill`指令将第2个参数的字节值填充至第1个参数的整段内存。
``` asm
fill $16[0], 0
println $16[0]
fill $16[0], 255
hexln $16[0]
fill #16[0], 65
println #16[0]
```
输出：
``` text
0
FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF
AAAAAAAAAAAAAAAA
```
使用`@ram_all`参数可以指定整个工作区内存，因此使用以下代码可以将所有可用内存归零以便使用：
``` asm
fill @ram_all, 0 
```
### 2.1.2 随机填充
使用`rand`随机填充给定的内存空间，需要注意这种随机填充不能作为随机浮点数的生成方法。
``` asm
define a, $16[0]
hexln @a
rand @a
hexln @a 
```
输出：
``` text
00000000000000000000000000000000
42022B22B362C50921EF64C53DD2F7BE
```
## 2.2 内存转置
使用`swap`指令将给定内存值进行倒序，用于大端序和小端序之间的转换。
``` asm
define a, $8[0]
rand @a
hexln @a
swap @a
hexln @a
```
输出：
``` text
A8C4EF7AB9E1BBDD
DDBBE17AB9EFC4A8
```
## 2.3 内存位运算
AufScript提供以下六种位运算：**与 and**、**或 or**、**非 not **、**异或 xor**、**左移 shl**和**右移 shr**。以下以异或为例：
``` asm
define a, $4[0]
define b, $4[4]
rand @a
rand @b
binln @a
binln @b
xor @a @b
binln @a
```
输出：
``` text
01001110010011001100001001001010
01000110011011101001011010111011
00001000001000100101010011110001
```

# 3 宏定义
## 3.1 创建宏定义
直接通过内存头地址和长度访问内存不利于可读性，因此可以通过`define`方法创建宏定义，用一个字符串表示一段内存地址。
``` asm
define a, #8[0]
define b, #8[8]
define c, #16[0]
mov @a, "ABCDEFGH"
mov @b, "12345678"
println @c
```
输出：
``` text
12345678ABCDEFGH
```
## 3.2 判断宏定义是否存在
创建宏定义后可以使用`deflist`查看，还可以通过`ifdef`和`ifndef`判断是否有定义后选择跳转。
``` asm
deflist a
define a, #4[4]
ifdef a, :skip
define a, #8[4]
skip:
define c, #16[0]
fill @c, 65
fill @a, 64
println @c
deflist a 
```
输出：
``` text
找不到a的定义。
AAAA@@@@AAAAAAAA
a = #"@@@@@@@@@@@@@@@D|@@@@@@@@@@@@@@@D"
```

## 3.3 重命名和删除宏定义
还可以通过`rendef`和`deldef`重命名和删除宏定义。
``` asm
define a, #4[0]
deflist a
mov @a, "aufs"
rendef a, new_a
println @new_a
deflist a
deflist new_a
deldef new_a
deflist new_a
```
输出：
``` text
a = #"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@D"
aufs
找不到a的定义。
new_a = #"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@D"
找不到new_a的定义。
```

## 3.4 地址变量
地址变量是一类特殊的宏定义，它有专门的占用管理，因此不需要人工设置内存的位置，创建地址变量只需要类型和长度。使用`var`创建地址变量，使用`unvar`删除地址变量。
``` asm
var int a, 8
ifdef a :s1
  println "a没有定义"
s1:
ifndef a :s2
  println "a有定义"
s2:
deflist a
unvar a
ifdef a :s3
  println "a没有定义"
s3:
ifndef a :s4
  println "a有定义"
s4:
```
输出：
``` text
a有定义
a = $"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@H"
a没有定义
```
使用`var`创建的宏定义只能通过unvar删除，使用`deldef`删除或使用后文的地址操作指令修改内存指向将会报错。
``` asm
var int b, 8
deldef b
unvar b  
```
输出：
``` text
[In "" Line 2]  deldef b
警告：删除宏定义b时出错，该定义属于只读定义或变量
```

非常不建议`define`和`var`混合使用，因为`var`创建定义时无法判断一段内存区域是否被`define`使用。

## 3.5 创建变量副本
使用`dupdef`指令可以将一个地址变量定义的指向复写给新的变量，这么做的主要目的是将不可修改的地址变量抄写出可以修改指向的临时宏定义，创建的副本可以配合地址操作实现更复杂的寻址。
``` asm
var int b, 8
deflist b
dupdef b, nb
deflist nb
deldef nb
unvar b
```
输出：
``` text
b = $"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@H"
nb = $"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@H"
```

# 4 地址操作
AufScript允许地址变量按照特定规则修改自己代表的内存位置，具体分为五类：**截取**、**位移**、**偏移**、**拓展**和**压缩**。

## 4.1 地址截取（Trim）
截取是将一个宏定义指向的内存位置截取到指定长度，分为舍左截取`ptrml`和舍右截取`ptrmr`。
|`define mem, $4[4]`|_|_|_|_|4|5|6|7|_|_|_|_|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`ptrml mem, 8`|0|1|2|3|4|5|6|7|_|_|_|_|

|`define mem, $4[4]`|_|_|_|_|4|5|6|7|_|_|_|_|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`ptrmr mem, 2`|_|_|_|_|4|5|_|_|_|_|_|_|

## 4.2 地址位移
pshl @var, byte  定义指针左位移byte个字节

pshr @var, byte  定义指针右位移byte个字节
## 4.3 地址偏移
pofl @var, n     以定义指针宽度为基准向左偏移n个单位

pofr @var, n     以定义指针宽度为基准向右偏移n个单位
## 4.4 地址拓展
pexl @var, byte  定义指针向左拓展byte个字节

pexr @var, byte  定义指针向右拓展byte个字节
## 4.5 地址压缩
pcpl @var, byte  定义指针向左压缩byte个字节

pcpr @var, byte  定义指针向右压缩byte个字节