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

### M4A-2.2.2 主动登出 logout

### M4A-2.2.3 查询任务 tasklist

### M4A-2.2.4 建立连接 connect

### M4A-2.2.5 取消连接 disconnect

### M4A-2.2.6 发送消息 send

### M4A-2.2.7 接收消息 update