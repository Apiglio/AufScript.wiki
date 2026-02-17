# 计时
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

# 延时
## 计时休眠

## 候时休眠

# 日期与时间

# 耗时分析
