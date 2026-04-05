# 参数类型

|参数类型|符号|含义|
|---|---|---|
|内存地址|r|一段确切的内存地址|
|类型内存地址|r$ r~ r#|特定类型规则的内存地址：$整型，~浮点型，#字符串|
|立即数|<$> <~> <#>|由字符串定义的明确数值常量，括号内表示支持的类型：$整型，~浮点型，#字符串|
|数据|data|包含r和<>|
|类型数据|<r$> <r~> <r#>|特定类型要求的data|
|文件名|filename|表示文件路径的字符串，是data的一种|
|变量类型|type|表示数据类型的字符串|包括int, float, char等|
|对比运算符|op|用于数值比较的符号|
|参数表达式|expr|以上所有形式的参数，可以解析成数据的表达式|
|行地址|:label|行地址|
|子句|[cmd_*]|完整的指令，主要在if-else中使用，在条件判断后脱壳执行|

# 指令参数表

|指令|参数|解释|备注|
|---|---|---|---|
|print|data1, ...|将若干个数值输出在屏幕||
|println|data1, ...|将若干个数值输出在屏幕并换行||
|cwln|-|屏幕换行||
|clear|-|清空屏幕||
|of|filename|屏幕输出改为指向文件||
|os|-|屏幕输出改为默认屏幕，并保存已打开的输出文件||
|hex|data|将data的十六进制输出在屏幕|用于调试|
|hexln|data|将data的十六进制输出在屏幕并换行|用于调试|
|bin|data|将data的二进制输出在屏幕|用于调试|
|binln|data|将data的二进制输出在屏幕并换行|用于调试|
|mov|r, data|将data保存在r中||
|add|r, data|将data + r保存在r中||
|sub|r, data|将data - r保存在r中||
|mul|r, data|将data * r保存在r中||
|div|r, data|将data整除r保存在r中||
|mod|r, data|将data除以r的余数保存在r中||
|fill|r, <r$>|将r$赋值给r的每一个字节||
|rand|r, <r$>|将不大于r$的随机数赋值给r的每一个字节||
|swap|r|将r的字节序倒置||
|if|data op data [cmd_yea]<br>else [cmd_nay]|无条件跳转至:label的下一行||
|jmp|:label|无条件跳转至:label的下一行||
|loop|:label, <$>|跳转至:label的下一行<$>次后执行下一条||
|load|filename|跳转至给定文件脚本的第一行，并压栈当前行||
|call|:label|跳转至:label的下一行，并将当前行压栈||
|ret|-|从栈中取出行地址跳转至其下一行||
|fend|-|结束当前脚本文件，退出至load的下一行||
|halt|-|强制结束程序||
|end|-|根据栈的情况选择执行ret,fend或halt||
|define|<#>, expr|定义名为<#>的宏定义|第3参数-global时创建全局宏定义|
|rendef|<#>1, <#>2|将宏定义<#>1改名为<#>2|第3参数-global时从全局宏定义中重命名|
|dupdef|<#>1, <#>2|将宏定义<#>1复制为<#>2|第3参数-global时复制为全局宏定义|
|castdef|<#>, type|将宏定义<#>的数据类型改为type|第3参数-global时从全局宏定义中修改|
|deldef|<#>|删除宏定义<#>|第3参数-global时删除全局宏定义|
|ifdef|<#>, addr|如果有宏定义<#>就跳转至addr|第3参数-global时判断全局宏定义|
|ifndef|<#>, addr|如果没有宏定义<#>就跳转至addr|第3参数-global时判断全局宏定义|
|var|type, <#>, <r$>|创建数据类型为type名为<#>长度为<r$>的变量，长度未给定时默认为4||
|unvar|<#>|删除名为<#>的变量||
|sleep|<r$>|原地等待<r$>毫秒||
|pause|-|暂停等待人工恢复||
|settimer|-|内置计时器归零||
|gettimer|r$|将计时器读数存给r$，如果没有参数则直接输出读数||
|waittimer|r$|原地等待计时器读数达到r$后执行下一条||
|getdatestr|r#|将当前日期保存成字符串|[参数说明](./M-时间模块)|
|gettimestr|r#|将当前时间保存成字符串|[参数说明](./M-时间模块)|
|file.read|r, filename|将文件内容读取到r||
|file.write|r, filename|将r的字节内容写入文件内||

# 指令用法索引

## A

## C

### clear

`clear`——清空当前屏幕。

## O

### of

`of "F/temp.log"`——之后的屏幕输出写入f:/temp.log文件。

### os

`os`——之后的屏幕输出写入屏幕同时保存之前的屏幕文件。

## P

### print / println

`print 1000`——在屏幕中输出整型数1000；

`print 1.414`——在屏幕中输出浮点数1.414；

`print "AUFS"`——在屏幕中输出字符串“AUFS”；

`print $4[0]`——在屏幕中输出整型内存空间`$4[0]`的值；

`print msg_text`——在屏幕中输出变量`msg_text`的值；

`print a, b, c`——在屏幕中依次输出变量`a`、`b`、`c`的值；

`println 1.414`——在屏幕中输出浮点数1.414，并换行；

`println a, b, c`——在屏幕中依次输出变量`a`、`b`、`c`的值，并在最后换行。

## S

### sleep

`sleep 1000`——使用计时器延时等待1000毫秒；

`sleep $4[0]`——使用计时器延时等待从整型内存空间`$4[0]`中读取的毫秒长度；

`sleep second_ms`——使用计时器延时等待整型变量`second_ms`的毫秒长度。
