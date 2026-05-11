# B1 内存地址

虽然AufScript通过定义列表的机制支持变量名，但是变量存储的核心还是内存区域的确定地址，因此推荐直接使用静态地址存储数据。

## B1.1 内存地址的结构

数据以字节的形式存储在内存中，只在读写时规定数据类型，数据类型分为**整型**（int）、**浮点型**（float）和**字符串**（str）。整型和浮点型小端存储，字符串大端存储。一个有效的内存位置定义包含三个部分：**类型**、**长度**和**起始位置**，类型用特殊符号“$”、“~”和“#”表示，其后是内存长度，长度后方括号内为起始地址。例如以下几个均为有效的内存地址：

``` asm
$4[0]     ;开始于0的4字节整型，即int32；
~8[16]    ;开始于16的8字节浮点型，即IEEE754规定的binary64；
#32[128]  ;开始于128的字符串，长度为32个字节；
$10H[10H] ;开始于0x10的长度为0x10的整型数；
~4[880H]  ;开始于0x880的长度为4字节浮点型，即IEEE754规定的binary32；
```

长度部分和地址部分可以用宏定义表示，例如以下形式：

``` asm
$size[head]     ;从head开始的size个字节长度整型数
~8[cursor]      ;从cursor开始的8个字节长度浮点型，即IEEE754规定的binary64；
#lenData[0]     ;从0开始的长度为lenData的字符串；
```

宏定义具体用法见第3部分。

## B1.2 内存赋值与显示

### B1.2.1 十进制数和字符串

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

### B1.2.2 十六进制赋值与显示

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
32767
FF7F0000
74564.999999999971
FEFFFFFF4F34F240
45736.999999999964
FBFFFFFF1F55E640
15.102596342563629
0000008287342E40
AufScriptString
417566536372697074537472696E670000000000
```

### B1.2.3 二进制赋值与显示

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
1111111100000000
26.640625
0020D541
00000000001000001101010101000001
```

# B2 内存操作

## B2.1 内存填充

### B2.1.1 值填充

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

### B2.1.2 随机填充

使用`rand`随机填充给定的内存空间，需要注意这种随机填充不能作为随机浮点数的生成方法。

``` asm
define a, $16[0]
rand a
hexln a
rand a
hexln a 
```

输出：

``` text
C78F46DF4A69347FA133D88275614224
42022B22B362C50921EF64C53DD2F7BE
```

## B2.2 内存转置

使用`swap`指令将给定内存值进行倒序，用于大端序和小端序之间的转换。

``` asm
define a, $8[0]
rand a
hexln a
swap a
hexln a
```

输出：

``` text
A8C4EF7AB9E1BBDD
DDBBE17AB9EFC4A8
```

## B2.3 内存位运算

AufScript提供以下六种位运算：**与 and**、**或 or**、**非 not **、**异或 xor**、**左移 shl**和**右移 shr**。以下以异或为例：

``` asm
define a, $4[0]
define b, $4[4]
rand a
rand b
binln a
binln b
xor a, b
binln a
```

输出：

``` text
01001110010011001100001001001010
01000110011011101001011010111011
00001000001000100101010011110001
```

# B3 宏定义

## B3.1 创建宏定义

直接通过内存头地址和长度访问内存不利于可读性，因此可以通过`define`方法创建宏定义，用一个字符串表示一段内存地址。

``` asm
define a, #8[0]
define b, #8[8]
define c, #16[0]
mov a, "ABCDEFGH"
mov b, "12345678"
println c
```

输出：

``` text
ABCDEFGH12345678
```

## B3.2 判断宏定义是否存在

创建宏定义后可以使用`deflist`查看，还可以通过`ifdef`和`ifndef`判断是否有定义后选择跳转。

``` asm
deflist a
define a, #4[4]
ifdef a, :skip
define a, #8[4]
skip:
define c, #16[0]
fill c, 65
fill a, 64
println c
deflist a 
```

输出：

``` text
找不到a的定义。
AAAA@@@@AAAAAAAA
a = #"@@@@@@@@@@@@@@@D|@@@@@@@@@@@@@@@D"
```

注：`deflist a`显示的是解释器硬解析后的内存地址形式，不同解释器可能有区别。

## B3.3 重命名和删除宏定义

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

注：`deflist a`显示的是解释器硬解析后的内存地址形式，不同解释器可能有区别。

## B3.4 宏定义的作用域

### B3.4.1 局部宏定义

一般情况下，不作额外规定时，宏定义默认为局部宏定义。这里的“局部”指的是单个线程的“局部”，线程内不同逻辑层次共用一个作用域。对于同一个代码执行任务，相同宏定义名称代表的含义始终相同，不会因为`load`或`call`造成同名宏定义解析内容差异。例如：

``` asm
[主脚本]
define definition, "定义"
load "L:/test.auf"
deldef definetion
load "L:/test.auf"

[L:/test.auf]
println "definition = ", definition
```

输出：

``` text
definition = 定义
[In "L:/test.auf" Line 1]  println "definition = ", definition
警告：未找到定义definition，代码未执行！
```

以上代码中，第一次执行`load`后由于有定义`definition`，指令`println`返回定义的值`"定义"`；第二次由于定义已删除，找不到名为`definition`的宏定义，因此参数解析错误代码未执行。

### B3.4.2 全局宏定义

在创建和删除变量时追加`-global`参数可以创建、释放全局宏定义，并行的任务之间共用一个宏定义表，由于并行任务之间使用不同的内存区域。

``` asm
[线程A]
define g, "这是全局立即数", -global
define l, "这是局部立即数"

[线程B]
println g
println l

```

输出：

``` text
[线程B]
这是全局立即数
[In "" Line 2]  println l
警告：未找到定义l，代码未执行！
```

不同任务之间相同的内存地址表述并不共用内存，因此全局宏定义不允许定义内存地址，只能用于立即数、指令名和运算符的宏定义。

``` asm
define global_var, $100[0], -global
```

输出：

``` text
[In "" Line 1]  define global_var $"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@FD" -global
警告：不能将内存地址或行地址定义为全局宏定义
```


### B3.4.3 作用域优先级

参数解析时，同一个宏定义名在局部和全局都有定义时优先解析局部宏定义。

``` asm
define aa, "这是全局宏定义", -global
define aa, "这是局部宏定义"
println aa
```

输出：

``` text
这是局部宏定义
```

判断是否存在定义时，如无指定`-global`参数，默认判断局部宏定义，加`-global`参数时只判断全局宏定义。

``` asm
define gb, "这是全局宏定义"
define lc, "这是局部宏定义"
ifndef gb, @line[+2], -global
println "找到全局gb"
ifndef gb, @line[+2]
println "找到局部gb"
ifndef lc, @line[+2], -global
println "找到全局lc"
ifndef lc, @line[+2]
println "找到局部lc" 
```

输出：

``` text
找到局部gb
找到局部lc
```

``` asm
define macro "这是全局宏定义", -global
define macro "这是局部宏定义"
println macro
```

输出：

``` text
这是局部宏定义
```

# 4 B地址变量

## B4.1 地址变量是特殊的宏定义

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

## B4.2 创建变量副本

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

## B4.3 宏定义改型

表示内存地址的宏定义可以通过`castdef`修改内存地址的数据类型，因为改类型不涉及地址变化，所以变量和一般的地址宏定义都可以修改类型：

``` asm
var char mem, 4
mov mem, "42"
castdef mem, int
println mem
hexln mem
unvar mem
```

输出：

``` text
12852
34320000
```

如果给定的宏定义不是内存地址，就会报错：

``` asm
define m1, $4[0]
castdef m1, float
define m2, 1000
castdef m2, float
define m3, "test"
castdef m3, float
```

输出：

``` text
[In "" Line 4]  castdef m2 float
警告：宏定义m2不是内存地址，无法修改内存类型
[In "" Line 6]  castdef m3 float
警告：宏定义m3不是内存地址，无法修改内存类型
```

指令`castdef`可以用于创建复杂字节布局的文件。例如在一个很长的字节流中写入一个数值信息：

``` asm
var char stream, 28
mov stream, "X=DDDD,Y=DDDD,Z=DDDD,M=DDDD."

//从stream定义中创建长度为4的整型数并向右位移2字节
dupdef stream, cursor
castdef cursor, int
ptrmr cursor, 4
pshr cursor, 2

//随机赋值X, Y, Z, M
assign_xyzm:
  rand cursor
  pshr cursor, 7
loop :assign_xyzm, 3

//检验结果
println stream
hexln stream

unvar stream
```

输出：

``` text
X=?勆,Y=廖*?Z=_?M=錣?.
583DE53284C92C593DC1CE2AC52C5A3D1B185FDA2C4D3DE559EB072E
```

# B5 地址操作

AufScript允许地址变量按照特定规则修改自己代表的内存位置，具体分为五类：**截取**、**位移**、**偏移**、**拓展**和**压缩**。

## B5.1 地址截取 Trim

截取是将一个宏定义指向的内存位置截取到指定长度的地址操作，分为舍左截取`ptrml`和舍右截取`ptrmr`。

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`ptrml mem, 8`|0|1|2|3|4|5|6|7|||||

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`ptrmr mem, 2`|||||4|5|||||||

## B5.2 地址位移 Shift

位移是将一个宏定义指向的内存位置按给定的字节数平移的地址操作，分为左平移`pshl`和右平移`pshr`。

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pshl mem, 1`||||3|4|5|6||||||

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pshr mem, 1`||||||5|6|7|8||||

## B5.3 地址偏移 Offset

偏移是将一个宏定义指向的内存位置按其自身字节长度平移给定个身位的地址操作，分为左偏移`pofl`和右偏移`pofr`。

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pofl mem, 1`|0|1|2|3|||||||||

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pofr mem, 1`|||||||||8|9|10|11|

## B5.4 地址拓展 Extend

拓展是将一个宏定义指向的内存位置向一个方向增大自己宽度的地址操作，分为左拓展`pexl`和右拓展`pexr`。

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pexl mem, 1`||||3|4|5|6|7|||||

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pexr mem, 1`|||||4|5|6|7|8||||

## B5.5 地址压缩 Compress

压缩是将一个宏定义指向的内存位置向一个方向减小自己宽度的地址操作，分为左拓展`pcpl`和右拓展`pcpr`。

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pcpl mem, 1`||||||5|6|7|||||

|`define mem, $4[4]`|||||4|5|6|7|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|`pcpr mem, 1`|||||4|5|6||||||