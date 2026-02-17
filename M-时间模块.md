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

## 候时休眠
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

# 日期与时间

# 耗时分析
