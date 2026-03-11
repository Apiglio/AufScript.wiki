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


# 非魔法参数：静态宏定义

