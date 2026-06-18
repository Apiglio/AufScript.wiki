# A1 行结构

行结构分为指令行、标签行和注释行。指令行用于执行逻辑，标签行用于实现跳转，注释行无执行意义、相当于空行。

## A1.1 指令行

代码以行作为最小执行单元，每一行即一条指令，执行一条指令后默认执行下一条。

### A1.1.1 顺序执行

代码以行为单位，按顺序一行一行执行，直到`end`指令：

``` asm
println "AufScript:"
print "  "
print "Hello"
print " "
println "World"
end
println "这一行不会执行"
```

输出：

``` text
AufScript:
  Hello World
```

### A1.1.2 片段

行内通过空格` `或逗号`,`分割出多个片段，其中第0个片段即指令名，最多支持0~31个片段。成对的双引号`"`内空格和逗号不分割片段，不成对的双引号在行末自动成对。以下几行都可以解析为三个片段：
``` asm
code 123 123
指令 0.2 "2,1,4"
func "A", 214
_test_,::::,!!!
```

注：以上案例仅满足每行片段数为3，具体片段未必有意义。

#### A1.1.2.1 指令名

第0个片段表示指令名，根据不同的指令名执行不同的逻辑动作。指令名不区分大小写，对于指令`println`，以下写法均可正确执行：

``` asm
println "A"
PRINTLN "A"
PrintLn "A"
```

输出：

``` text
A
A
A
```

#### A1.1.2.2 运算符

运算符类似于指令名，只在条件跳转指令`if`和对比赋值指令`check`的第2个片段位置时有效，在其他指令行中则无特殊含义。同一个关系运算符存在一个或多个形式，可相互替换，前后两个变量类型有要求：

|含义|字母形式|符号形式|类型1|类型2|
|---|---|---|---|---|
|等于|eq eql|==|任意类型|同前|
|不等于|ne neq|<> !=|任意类型|同前|
|大于|gt|>|整型、浮点型|同前|
|小于|lt|<|整型、浮点型|同前|
|大于等于|ge|>=|整型、浮点型|同前|
|小于等于|le|<=|整型、浮点型|同前|
|在其内|in||字符串|字符串|
|符合正则表达式|reg|~=|字符串|字符串|
|文件状态运算符|file||字符串文件名|exists 判断文件是否存在|

#### A1.1.2.3 参数

由分割符号`,`和` `分割的片段，除了第0个片段直接作为指令名，并除`if`和`check`指令中第2个片段作为运算符外，其他片段通过第一个字符判断类型。

|第一个字符|类型|案例|案例含义|
|---|---|---|---|
|`:`|行地址|:label|指向label:所在行|
|`"`|字符串|"aufscript"|字符串|
|`0`~`9`|整型或浮点型立即数|0.12|浮点型数据|
|`$`|整型数内存地址|$4[0]|从0字节开始长度为4的整型数值内存区域|
|`~`|整型数内存地址|~8[8]|从8字节开始长度为8的浮点型数值内存区域|
|`#`|整型数内存地址|#32[0]|从0字节开始长度为32的字符串内存区域|
|`@`|魔法参数|@ram_all|具体介绍见[C-魔法参数](./C-魔法参数)部分|
|`&`|保留前缀|-|-|

不满足以上第一个字符条件、并且不是指令名和运算符的片段，在宏定义（变量）列表中寻求配对并循环解析到无法进一步解析为止。

### A1.1.3 行计数器

每一行包含一个计数器（status），开始执行时默认值为0，用于记录执行次数。`loop`、`init`、`enum`指令会修改这个值。

## A1.2 非指令行

### A1.2.1 注释行

一个行以两个斜杠`//`开头则视为空行。

### A1.3.2 标签行

一个不是注释的行，如果以冒号`:`结尾，则视为行地址标签，用于跳转定位。标签名称不区分大小写。

# A2 简易循环结构

## A2.1 死循环

使用标签跳转实现循环：

``` asm
loo:
print "A"
print "B"
jmp :loo
```

输出：

``` text
ABABABABABABA...
```

## A2.2 计数循环

向上跳转固定次数实现最简单的次数循环（参数并非循环次数，而是循环次数+1）：

``` asm
loo_1:
  loo_2:
    print "A"
  loop :loo_2, 3
  println ""
loop :loo_1, 3
```

输出：

``` text
AAAA
AAAA
AAAA
AAAA
```

# A3 变量

变量是带有名字的内存地址，这一部分只涉及最基础的变量创建与使用，`var`和`unvar`指令本质上是带有占用判断的`define`和`deldef`，这是因为AufScript的变量本质上是内存位置的宏定义。变量是具有防碰撞机制的内存位置宏定义，宏定义的概念不属于基础语法，参见[B 内存访问](./B%20内存访问)部分。

## A3.1 变量类型

AufScript提供三类变量类型：**整型**、**浮点型**和**字符串型**，三类变量的长度都需要人为规定内存实际大小。整型数和浮点数以小端序存储，整型数强制为有符号整型数，浮点数符合IEEE754标准；字符串以大端序存储，字符串以内存地址的末尾结束，如果有"\0"则提前结束。

## A3.2 变量创建

创建变量使用`var`指令，例如以下代码创建一个名为`num`的64位整型数（占据8个字节）：

``` asm
var int num 8
```

其中：第1个参数规定变量的类型；第2个参数规定变量的名称；第3个参数规定变量的长度，此参数可以省略，如无规定长度，创建的变量将以8字节位默认长度。

|类型|参数1|长度|
|---|---|---|
|整型|int|推荐长度1、2、4、8，更长的整型类型由解释器选择性支持|
|浮点型|float|推荐长度4、8，其他的浮点型类型由解释器选择性支持|
|字符串型|char||
|对象|object|由解释器的指针位宽决定|

对象类型实际上是一个数据指针，数据本身不存储在这几个字节中，字节值也不能通过`mov`、`add`等方法修改。AufScript内置的对象类型有数组（array）、字典（dict）和流（stream），详见相应的模块介绍。

## A3.3 变量释放

释放变量与创建变量相似，但是不需要类型和长度：

``` asm
unvar num
```

## A3.4 变量使用

变量可以作为指令的参数，创建、释放和使用期间，变量名均不区分大小写。例如以下代码：

``` asm
var int num
mov num, 12
print NUM
unvar NUM
```

输出：

``` text
12
```

### A3.4.1 变量赋值与显示

使用`mov`指令可以实现变量的赋值，使用`print`或`println`指令可以将变量值输出在屏幕上：

``` asm
var float f 8
mov f, 12.345
println f
mov f, 2.43e-2
println f
mov f, B.7FH
println f
mov f, 10.00101010B
println f
unvar f         
```

输出：

``` text
12.345
0.0243
11.49609375
2.1640625
```

`mov`指令也可以将变量值赋值给另一个变量：

``` asm
var int a 4
var int b 4
mov a, 42
mov b, 6
println "a=", a " b=", b
mov a, b
println "a=", a " b=", b
unvar a
unvar b         
```

输出：

``` text
a=42 b=6
a=6 b=6
```

### A3.4.2 变量计算

AufScript提供一类指令用于变量之间的计算，包括整型数和浮点型数的四则运算、字符串的合并替换等。这类指令以第1个参数为修改变量，例如：

``` asm
var int a 4
var int b 4
mov a, 7
mov b, 6
calc_again:
  println "a=", a " b=", b
  add a, b
loop :calc_again, 3
unvar a
unvar b             
```

输出：

``` text
a=7 b=6
a=13 b=6
a=19 b=6
a=25 b=6
```

以上代码中`add v d`相当于多数高级语言中的`v+=d`。字符串的计算也采用类似的形式：

``` asm
var char line 10
var char letter 1
var int num 4
mov line, ""
mov num, 0
loo:
  mov letter, num
  cat line, letter
  add num, 1
loop :loo, 9
print line
unvar line
unvar letter
unvar num
```

输出：

``` text
0123456789
```
以上代码中`loo:`的下一行`mov`指令将整型、浮点型变量转换为字符串值，`cat`指令将第2个字符串参数追加在第1个字符串参数之后。

# A4 分支结构

## A4.1 单行简易分支结构

使用`if`指令配合`else`关键字和运算符号组成一个完整的分支结构：

``` asm
var string s1 16
var string s2 16
mov s1 "Script"
mov s2 "AufScript"
if s1 in s2 println "包含" else println "不包含"
mov s1 "script"
if s1 in s2 println "包含" else println "不包含"
unvar s1
unvar s2
```

输出：

``` text
包含
不包含
```

## A4.2 结合跳转的分支结构

`if`指令行中`else`前后的代码仅支持一行，如果需要实现多行分支，需要借助跳转代码：

``` asm
var string filename, 256
mov filename "aufscript"
if ".auf" in filename jmp :skip
cat filename, ".auf"
println "文件名无.auf后缀，已自动追加"
skip:
println filename
unvar filename
```

输出：

``` text
文件名无.auf后缀，已自动追加
aufscript.auf
```

如果修改第2行为：

``` asm
mov filename "aufscript.auf"
```

将直接输出：

``` text
aufscript.auf
```

## A4.3 if-else结构

`if`是一个具有行内结构指令，通用的结构为：`if v1 op v2 [yea] else [nay]`，其中`v1 op v2`是比较表达式，占用3个参数位置，比较运算符`op`的列表见前文**1.4.1 运算符**小节 。这三个参数之后一直到`else`之前为**真分支**，else之后为**假分支**，分支只能是一个指令，通常是`jmp`或`call`，也可以是其他指令。如果分支中有`if`可以嵌套解析，但必须确保`if`和`else`一一对应。

``` asm
define a, $1[0]
mov a, 1
loo:
  if a > 3 if a > 5 print "A" else print "B" else if a > 5 print "C" else print "D"
  add a, 1
loop :loo, 5
```

输出：

``` text
DDDBBA
```

虽然`if ... else`支持嵌套，但这种做法会占用大量参数并且有悖于按行执行的整体风格，因此建议仅在有限的场景下谨慎使用，非嵌套的`if ... else`可以只包含一个分支：

``` asm
define a, $1[0]
mov a, 42
if a > 50 println "a>50"
if a > 50 else println "a<=50"
```

输出：

``` text
a<=50
```

由于`if ... else` 结构包含不同分支，因此子句内不应出现`loop`和`enum`这类会修改当前行计数器的指令。

``` asm
define a, $4[0]
mov a, 9
loo:
  sub a, 1
lo2:
  print a, " "
if a > 8 loop :lo2, 3 else loop :loo, 5
println 
```

输出：

``` text
[In "" Line 7]  if a > 8 loop &"@@@@@@@@@@@@@@@D" 3 else loop &"@@@@@@@@@@@@@@@B" 5
警告：if子句内不应包含loop指令！
```

# A5 变量循环结构

## A5.1 迭代循环

在循环体末尾自增1的经典循环实现方法：

``` asm
var int i 4
mov i, 0
for_loop:
  print i, " "
  add i, 1
if i < 10 jmp :for_loop
unvar i
```

输出：

``` text
0 1 2 3 4 5 6 7 8 9 
```

## A5.2 条件循环

将累加变量替换成一般的变量即可：

``` asm
var string s 20
var int L 4

mov s, "AufScript"
while_loop:
  println s
  len s, L
  sub L, 1
  mid s, 0, L
if "A" in s jmp :while_loop

unvar s
unvar L 
```

输出：

``` text
AufScript
AufScrip
AufScri
AufScr
AufSc
AufS
Auf
Au
A

```

# A6 三种跳转结构

跳转行为只会改变指令当前行的位置，内存和宏定义列表不会发生变化。跳转只发生在单一任务内，**任务**的定义参见[M4 任务模块](./M4%20任务模块)部分。

## A6.1 直接跳转

如前文简易循环和条件、循环结构中呈现的，AufScript可以通过`jmp`加冒号`:`开头的地址标签将下一条执行的代码行改为该标签。跳转是特殊的行为，如果跳转指令执行出错，程序会直接继续执行下一行。除了使用地址标签，还可以使用偏移量`@line[n]`语法：

``` asm
jmp @line[+2]
print "A "
print "B "
print "C "
```

输出：

``` text
B C 
```

偏移量`@line[n]`语法属于地址魔法参数，还有`@next`和`@prev`两个地址魔法参数，详见[C-魔法参数](./C-魔法参数)部分。

## A6.2 堆栈跳转

与直接跳转`jmp`不同，使用`call`可以在跳转之前记录当前行位置，在执行`ret`后重新回到这一行之下，使用`call`和`ret`可以实现简单的函数调用：

``` asm
var string name, 12
var string surname, 12
mov name, "张三"
call :hello_name
mov name, "李四"
call :hello_name
unvar name
unvar surname
end

hello_name:
  print "您好，", name, "！"
  mov surname, name
  mid surname, 0, 3
  println "您姓", surname, "。"
ret
```

输出：

``` text
您好，张三！您姓张。
您好，李四！您姓李。
```

## A6.3 文件跳转

与`jmp`和`call`不同，`load`之后跟字符串类型而非地址，执行`load`时，会从指定文件中读取AufScript代码并从第一行开始执行，如需要在文件的代码中退出，可使用`fend`指令：

``` asm
[主脚本]
load "L:/test.auf"
loop @line[-1], 3

[L:/test.auf]
println "AAA"
fend
```

输出：

``` text
AAA
AAA
AAA
AAA
```

## A6.4 中止与退出

堆栈跳转和文件跳转涉及跳转前所在的行地址的信息，可以嵌套，以栈的形式存储。当最后一次跳转是堆栈跳转（call）时，推荐使用`ret`返回上一层；当最后一次是文件跳转时，推荐使用`fend`，混用会报错。

如需要立刻中止程序可以使用`halt`指令：

``` asm
loo:
rand $1[0]
print $1[0]
if $1[0] == 0 halt else print ","
jmp :loo   
```

输出（随机结果）：

``` text
-76,88,-114,4,-86,101,-48,-49,106,43,39,17,-60,-42,100,22,-102,-123,-21,-54,27,0
```

以上`ret`、`fend`、`halt`三种指令可以统一写成`end`指令，根据当前栈的情况执行`ret`、`fend`、`halt`三种指令。

