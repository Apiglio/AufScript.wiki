# 1 环境常量参数

## 1.1 @ram_all

以内存表达式的形式返回整个可用的内存控件，通常配合`fill`指令进行初始化。

``` asm
fill @ram_all, 75
hexln $4[4125]
```

输出：

``` text
4B4B4B4B
```

## 1.2 @error_raise

返回`true`或`false`，表示当前解释器在执行出错时是否中止运行。

## 1.3 @self_id

返回当前正在执行任务的ID，将解析成带格式的38位GUID字符串。这是和任务模块有关的功能，参见[M 任务模块](./M%20任务模块)部分。

``` asm
println @self_id 
```

输出：

``` text
{0AC93496-BDBD-461D-BBF7-398B8864DAA9}
```

# 2 地址偏移参数

## 2.1 @line[n]

出于节约标注命名的目的，AufScript提供一种不需要标签的简易跳转方式，通过`@line[n]`的参数形式指代相对地址，表示当前行往前或往后多少行。

``` asm
var int num, 1
loo:
  rand num
  print "abs(", num, ") = "
  if num > 0 jmp @line[+2]
  mul num -1
  println num
loop :loo, 6
unvar num
```

输出：

``` text
abs(-15) = 15
abs(-38) = 38
abs(83) = 83
abs(64) = 64
abs(104) = 104
abs(-43) = 43
abs(-9) = 9
```

## 2.2 @next[query]和@prev[query]

同样出于节约标签命名的目的，以及提供额外的跳转可读性，AufScript可以通过`@next[]`和`@prev`指代当前行向后或向前符合条件的第一行行地址。

``` asm
var int a
loo:
  if a == 7 jmp @next[add]
  print a
  print " "
  add a, 1
if a < 12 jmp :loo
unvar a
```

输出：

``` text
0 1 2 3 4 5 6 8 9 10 11 
```

方括号内的检索语法规则如下：

`label:`——查找第一个完全匹配的标签行；

`func`——查找第一个指令名为func的指令行。

# 3 非魔法参数：静态宏定义

## 3.1 单次宏定义

如果不满足以上魔法参数的情况，`@`之后的字符串会按照宏定义解析，并根据解析替换运行时代码：

``` asm
define staticDef, "静态"
loo:
  print " _" staticDef
  println " @" @staticDef
  define staticDef, "改变"
loop :loo, 1
```

输出：

``` text
 _静态 @静态
 _改变 @静态
```

带`@`的宏定义会在第一次执行时静态解析，因此虽然第5行修改了宏定义`staticDef`，第4行已经在第1次执行时用`"静态"`替换了`@staticDef`。

## 3.2 指令与运算符的别名

静态宏定义是创建指令和运算符别名的唯一方法。

``` asm
define _定义, define
@_定义 _大于, >
var int num, 1
mov num 12
if num @_大于 0 print "A" else print "B"
unvar num

define _定义, define
_定义 _大于, >
var int num, 1
mov num 12
if num _大于 0 print "A" else print "B"
unvar num
```

输出：

``` text
A
[In "" Line 9]  _定义 _大于 >
警告：未找到函数_定义！
[In "" Line 12]  if num _大于 0 print "A" else print "B"
警告：第2个参数不在[==,eq,eql,<>,!=,≠,ne,neq,>,gt,<,lt,>=,≥,ge,<=,≤,le,in,~=,reg]范围内，代码未执行。
```