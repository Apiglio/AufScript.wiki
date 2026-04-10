# 1 计时

每一次执行AufScript都会创建一个计时器，通过`settimer`归零计时器，通过`gettimer`显示计时器当前的读数，以毫秒为单位。

``` asm
define acc, $8[0]
mov @acc, 0
settimer
loo:
add @acc, 1
if @acc < 10000 jmp :loo
gettimer
```

输出：

``` text
定时器读数：1734毫秒
```
如果需要将计时器结果存入变量，可以追加一个参数：
``` asm
define acc, $8[0]
define tim, $8[8]
mov @acc, 0
settimer
loo:
add @acc, 1
if @acc < 10000 jmp :loo
gettimer @tim
if @tim > 1000 print "测试耗时大于1000毫秒，具体为", @tim, "毫秒" else print "测试通过"
```

# 2 延时

## 2.1 计时休眠

使用`sleep`指令可以使代码在当前行原地等待特定毫秒数，这种延时方法不对累计误差负责：

``` asm
settimer
sleep 1000
gettimer
sleep 500
gettimer
sleep 300
gettimer
sleep 200
gettimer      
```

输出：

``` text
定时器读数：1018毫秒
定时器读数：1518毫秒
定时器读数：1831毫秒
定时器读数：2033毫秒
```

## 2.2 候时休眠

多次延时的时长总和需要控制在单次误差范围内，需要`settimer`和`waittimer`配合：

``` asm
settimer
waittimer 1000
gettimer
waittimer 1500
gettimer
waittimer 1800
gettimer
waittimer 2000
gettimer
```

输出：

``` text
定时器读数：1007毫秒
定时器读数：1508毫秒
定时器读数：1806毫秒
定时器读数：2006毫秒
```

# 3 日期与时间

## 3.1 显示日期

指令`getdatestr`返回当前日期，如果完全不带参数，该指令将结果输出在屏幕上，带参数时保存在字符串中而不显示：

``` asm
getdatestr
var string date 10
getdatestr @date
print @date
unvar date 
```

输出：

``` text
当前日期：2026-02-17
2026-02-17
```

## 3.2 显示时间

指令`gettimestr`返回当前时间，如果完全不带参数，该指令将结果输出在屏幕上，带参数时保存在字符串中而不显示：

``` asm
gettimestr
var string date 12
gettimestr @date
print @date
unvar date
```

输出：

``` text
当前时间：18:23:12
18:23:12
```

## 3.3 日期时间格式参数

对于以上`getdatestr`和`gettimestr`指令，除了给定字符串变量以外，还可以给定第2个参数规定字符串格式：

|参数形式|格式|示例|
|---|---|---|
|-d, -display|默认屏幕显示格式，可省略|2026-02-17<br>18:23:12|
|-f, -filename|文件名友好格式|2026-02-17<br>18_23_12|
|-D, -DISPLAY|日期与时间一并按屏幕显示格式输出|2026-02-17 18:23:12|
|-F, -FILENAME|日期与时间一并按文件名友好格式输出|2026-02-17 18_23_12|

# 4 耗时分析

使用`tmcsm`指令可以返回当前每一行代码的执行累计时间，用于分析代码性能，建议只在即将结束执行时使用。

``` asm
mov  $4[0], 0
mov  $4[4], 0
loo:
  add  $4[4], 1
  add  $4[0], $4[4]
loop :loo, 9999
println $4[0]
tmcsm       
```

输出：

``` text
50005000
Time Consuming By Lines:
0.000000000	 mov $"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@D" 0
0.000000000	 mov $"@@@@@@@@@@@@@@@D|@@@@@@@@@@@@@@@D" 0
0.000000000	loo:
0.497697329	 add $"@@@@@@@@@@@@@@@D|@@@@@@@@@@@@@@@D" 1
0.520813046	 add $"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@D" $"@@@@@@@@@@@@@@@D|@@@@@@@@@@@@@@@D"
0.312502380	loop &"@@@@@@@@@@@@@@@B",9999
0.034720870	 println $"@@@@@@@@@@@@@@@@|@@@@@@@@@@@@@@@D"
0.000000000	 tmcsm
```