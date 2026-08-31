# M4A-1 网络任务结构

不同设备之间的任务在设置主机的情况下，可以实现非本地的消息传输。如果设置主机时没有指定端口号，默认使用15616端口。AufScript向指定主机发送数据时User-Agent包含`aufscript task`，主机可以过滤不包含这个特征的UA请求。

# M4A-2 网络任务API

## M4A-2.1 通用的消息结构

任务（客户端）发送给主机（服务器）的消息通用结构如下：

``` json
{
	"sender-id" : "00000000-0000-0000-0000-000000000001",	
	"time-send" : "2026-04-30T08:30:00Z",
	"task-token" : "8CAE46E8782371248C944ED5E8E6D62B",
	...
}
```

主机（服务器）返回给任务（客户端）的消息通用结构如下：

``` json
{
	"result" : "Success",
	"time-send" : "2026-04-30T08:30:00Z",
	...
}
```

## M4A-2.2 AufScript Task Server API

### M4A-2.2.1 任务登录 login

每一个联机任务在执行`task.enable`时都会创建一个任务ID，通过`login`在服务器中登陆，以便让其他任务可以判断它是否可接收消息。登录需要至少3个参数：`sender-id`、`name`和`prompt`，分别表示任务的唯一性标记、任务名称和其他任务发送消息时需要额外提供的口令。如果提供的任务ID符合要求且没有重复，服务器会返回成功标记`"result":"SUCCESS"`以及该任务与服务器通信时的密钥`task-token`。

``` curl
-X POST http://{host}:15616/login
-d {
    "sender-id" : "{12345678-1234-1234-1234-123456789ABC}",
    "name" : "AufTask #002",
    "prompt" : "消息放行口令"
}
->
{"result":"SUCCESS", "task-token":"A37B36037E5A"}
```

### M4A-2.2.2 主动登出 logout

任务长时间无动作时，服务器可以将其清退，除此之外，联机任务也可以主动从服务器登出。通过`logout`实现登出，至少需要2个参数：`sender-id`和`task-token`，即该任务的唯一性标记和其与服务器通信时的密钥。如果提供的任务ID符合要求且密钥正确，服务器会登出该任务并返回成功标记`"result":"SUCCESS"`。

``` curl
-X POST http://{host}:15616/logout
-d {
    "sender-id" : "{12345678-1234-1234-1234-123456789ABC}",
    "task-token" : "A37B36037E5A"
}
->
{"result":"SUCCESS"}
```

注意，执行`task.disable`正常情况不会主动登出，这样可以保证具体一个任务短时间禁用后再启用时任务ID发生变化。任务随程序一并释放时会主动登出。

### M4A-2.2.3 更新元数据 upd_meta

每个任务包含多个元数据信息，可以通过`upd_meta`实现修改登出，需要4个参数：`target-id`、`task-token`、`key`和`value`。如果提供的任务ID符合要求、密钥正确并且`key`是有效的元数据标签，服务器会修改该任务的元数据并返回成功标记`"result":"SUCCESS"`。

``` curl
-X POST http://{host}:15616/upd_meta
-d {
    "target-id" : "{12345678-1234-1234-1234-123456789ABC}",
    "task-token" : "A37B36037E5A",
    "key" : "name",
    "value" : "新的任务名称"
}
->
{"result":"SUCCESS"}
```

有效的元数据标签`key`包括：`name`、`prompt`和`task-token`。


### M4A-2.2.4 查询任务 tasklist

登录在服务器的任务可以查询网络上还有哪些任务可以访问，执行`task.list`时会将结果输出在屏幕上或报错在数组中。需要2个参数：`target-id`和`task-token`。

``` curl
-X POST http://{host}:15616/tasklist
-d {
    "target-id" : "{12345678-1234-1234-1234-123456789ABC}",
    "task-token" : "A37B36037E5A"
}
->
{
    "result":"SUCCESS",
    "messages":[
    {
        "name" : "MessageRountiner Rule 01",
        "guid" : "{013CE283-65D3-4D4D-97B8-F9C97764698D}"
    },
    ...
    ]
}
```

默认只返回名称不为空的任务，如需查询名称为空的任务，需要追加参数`allow-empty-name: true`。

### M4A-2.2.5 发送消息 send

### M4A-2.2.6 拉取消息 fetch

### M4A-2.2.7 建立连接 connect

### M4A-2.2.8 取消连接 disconnect