# 环境常量参数

## ram_all
以内存表达式的形式返回整个可用的内存控件，通常配合`fill`指令进行初始化。
``` asm
fill @ram_all, 75
hexln $4[4125]
```
输出：
``` text
4B4B4B4B
```

## error_raise
返回`true`或`false`，表示当前解释器在执行出错时是否中止运行。

# 地址偏移参数
出于节约标注命名的目的，AufScript提供一种不需要标签的简易跳转方式，通过`@line[n]`的参数形式指代相对地址，表示当前行往前或往后多少行。
``` asm
var int num, 1
loo:
  rand num
  print "abs(" num, ") = "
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
# 非魔法参数：静态宏定义

