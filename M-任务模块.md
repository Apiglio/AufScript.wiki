# 1 任务与消息队列

每一个正在运行的AufScript脚本都是一个任务，任务模块通过消息队列的机制进行数据传递。

**任务**包含执行栈（指令行列表+指令文件名+当前行位置）、局部内存和局部宏定义列表几个部分，执行是只能有一个当前状态。执行`jump`时修改执行栈当前行位置，执行`call`时将当前行地址压入执行栈后赋值新的当前行位置，执行`load`会创建新的指令行列表，当前行位置、指令文件名和指令行列表压入执行栈中后赋值新的当前行位置。执行`ret`、`fend`和`end`时都是从执行栈中还原上一次跳转，区别在于`ret`和`fend`不满足对应条件不跳转并报错，`end`根据执行栈情况跳到上一层。第一层文件名为`""`，执行到`halt`或从第一层退出时任务结束。

因此对于一个任务，无论执行几层脚本，只会有一个当前行位置和同一片内存空间、同一个局部宏定义表。不同的任务之间不共享前面这些结构，只通过全局宏定义列表和消息队列沟通，全局宏定义不支持内存地址，因此任务之间的数据传递必须通过消息队列。

## 1.1 启用与停用任务

由于任务模块可以发送和接收信息，出于保护的目的，每个脚本的任务功能是默认未启用的。如需使用任务模块的功能，需要执行`task.enable`指令，如果从未启用过任务功能，此时会随机生成一个任务ID，如果别的任务需要向该任务发送消息，需要指定这个ID。执行`task.disable`指令时停用任务功能，但保留任务ID，再次启用时ID不会变化。可以在`task.enable`后跟一个字符变量参数，将任务ID保存在变量中，也可以直接使用魔法参数`@self_id`。

``` asm
var char taskId, 38
task.enable taskId
println taskId
task.disable
unvar taskId 
```

输出：

``` text
{0AC93496-BDBD-461D-BBF7-398B8864DAA9}
```

任务ID是38位带格式的GUID字符串，本质上是16个字节的数据。

## 1.2 发送与接收消息

通过`task.send`和`task.read`指令发送和接收消息，传递的消息是内存字节数据，没有长度的限制，发送时需要指定目标任务。以下案例为向自己发送消息随后读取：

``` asm
var char msg_send, 128
var char msg_read,  128
mov msg_send, "这是一条经由任务模块传递的消息"
mov msg_read,  "消息未收到"

task.enable
println msg_read
task.send msg_send, @self_id
task.read msg_read
println msg_read
task.disable

unvar msg_send
unvar msg_read
```

输出：

``` text
消息未收到
这是一条经由任务模块传递的消息
```

## 1.3 消息队列

任务接收消息后只会将接收到的消息存在队列中，只有执行`task.read`时取出最早的一条。如果消息队列容量达到上限，新的消息内容将被丢弃。如果队列中没有消息，执行`task.read`时不会有内存操作。

``` asm
var char msg_send, 128
var char msg_read,  128

task.enable
mov msg_send, "AAA"
task.send msg_send, @self_id
mov msg_send, "BBB"
task.send msg_send, @self_id

mov msg_read, ""
task.read msg_read
println msg_read
task.read msg_read
println msg_read
task.read msg_read
println msg_read
task.disable

unvar msg_send
unvar msg_read
```

输出：

``` text
AAA
BBB
BBB
```

# 1.4 等待获取消息

使用`task.wait`指令可以让当前脚本原地等待，直到消息队列中接收到消息时跳转至给定的标签。

``` asm
ifdef msg @line[+2]
var char msg, 128

task.enable
mov msg, "AAA"
task.send msg, @self_id
mov msg, "BBB"
task.send msg, @self_id

task.wait :proc_msg
task.wait :proc_msg
task.wait :proc_msg

task.disable

unvar msg
println "结束"
end

proc_msg:
  task.read msg
  println "收到消息：", msg
  sleep 1000
ret
```

输出（持续等待不会输出“结束”）：

``` text
收到消息：AAA
收到消息：BBB
```


# 2 自身参数传递

# 3 跨任务协同

