# C1 环境常量参数

## C1.1 @ram_all

以内存表达式的形式返回整个可用的内存控件，通常配合`fill`指令进行初始化。

``` asm
fill @ram_all, 75
hexln $4[4125]
```

输出：

``` text
4B4B4B4B
```

## C1.2 @self_id

返回当前正在执行任务的ID，将解析成带格式的38位GUID字符串。这是和任务模块有关的功能，参见[M 任务模块](./M%20任务模块)部分。

``` asm
println @self_id 
```

输出：

``` text
{0AC93496-BDBD-461D-BBF7-398B8864DAA9}
```

## C1.3 @path

返回解释器所在路径。

``` asm
println "软件路径：", @path
```

输出：

``` text
软件路径：K:\pascal\AufScript\
```

## C1.4 @level_path

返回当前脚本所在的路径。

``` asm
[script_test\testing_dict\core\Levels\test.auf]
println "当前路径：", @level_path
```

输出：

``` text
当前路径：script_test\testing_dict\core\Levels\
```

# C2 环境变量

所有环境变量可以通过形如`@k[i]`的形式调用：

``` asm
print @kernel[raise_err]
```

输出：

``` text
0
```

也可以通过`set k i, v`的形式修改：

``` asm
set kernel raise_err, 0
```

## C2.1 @kernel

与解释器内核有关的环境变量。

|参数项|含义|取值|
|---|---|---|
|raise_err|报错时是否中止|`0`或`1`|
|show_warn|是否显示警告信息|`0`或`1`|
|screen_err|警告和报错信息是否始终显示在屏幕上|`0`或`1`|
|clear_run|每次运行前清屏|`0`或`1`|
|max_stack_level|最大堆栈层数|大于`32`|
|max_param_count|最大参数数量|大于`16`|
|max_memory_size|最大内存大小|大于`65536`|

## C2.2 @procbar

与进度条显示有关的环境变量。

|参数项|含义|取值|
|---|---|---|
|mode|进度条模式|`off`、`"auto"`或`"manual"`|
|max|进度条上限值，仅在`"manual"`模式下有效||
|min|进度条下限值，仅在`"manual"`模式下有效||
|pos|进度条显示值，仅在`"manual"`模式下有效||

## C2.3 @editor

与文本编辑器有关的环境变量。

## C2.4 @output

与输出文本框有关的环境变量。

## C2.5 @canvas

与画布有关的环境变量。

# C3 地址偏移参数

## C3.1 @line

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

## C3.2 @next和@prev

***不推荐使用。 ***

同样出于节约标签命名的目的，以及提供额外的跳转可读性，AufScript可以通过`@next[query]`和`@prev[query]`指代当前行向后或向前符合条件的第一行行地址。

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

# C4 非魔法参数：静态宏定义

## C4.1 单次宏定义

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

## C4.2 脚本文件内的静态宏定义

使用`load`调用脚本时，会在第一次加载脚本时替换静态宏定义，多次`load`同一个脚本文件时由于脚本使用缓存而不重新加载，即使静态宏定义改变，也不会改变脚本中已经替换的部分：

``` asm
define ep, "L:/wow/tmptmp/test.auf"
var char mem, 128
mov mem, "println @a"
file.write mem, ep
unvar mem

define a, "修改前"
load ep
deldef a

define a, "修改后"
load ep
deldef a
```

输出：

``` text
修改前
修改前
```

如果需要在调用时重新解析静态宏定义，需要使用`-reload`参数重载：

``` asm
define ep, "L:/wow/tmptmp/test.auf"
var char mem, 128
mov mem, "println @a"
file.write mem, ep
unvar mem

define a, "修改前"
load ep, -reload
deldef a

define a, "修改后"
load ep, -reload
deldef a
```

输出：

``` text
修改前
修改后
```

## C4.3 指令与运算符的别名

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