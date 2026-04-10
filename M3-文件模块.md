# 1 屏幕文件

在使用`print`等指令时，结果输出在屏幕上，这会造成绘图更新影响执行效率，因此可以将输出屏幕链接给文件，从而节约执行时间。使用`of`和`os`指令在两种屏幕输出中切换。

``` asm
println "开始输出文件……"
of "L:/output.log"
print "B"
loop @line[-1], 11
os
println "屏幕文件已保存。"
```

屏幕输出：

``` text
开始输出文件……
屏幕文件已保存。
```

文件`L:/output.log`中输出：

``` text
BBBBBBBBBBBB
```

在执行`of`时会覆盖生成新文件，执行过程中输出结果会保存在程序内部，只有执行`os`时才将保存的结果存入文件中。如果没有执行`os`程序就结束了，会在执行退出流程时自动输出。

# 2 字节文件

使用`file.read`和`file.write`可以将内存中的数据存入指定文件：

``` asm
define v, #16[0]
define fn, "L:/output.log"

mov @v, "AufScript"
file.write @v, @fn
fill @v, 0
hexln @v
println @v

println "--------------"

file.read @v, @fn
println @v
hexln @v   
```

输出：

``` text
00000000000000000000000000000000

--------------
AufScript
00000000000000747069726353667541
```

# 3 文件状态判断

通过`file.size`指令可以将文件大小保存在整型变量中。可以通过`file`运算符判断文件状态，需要结合`if`指令实现跳转或选择性执行。例如：判断文件是否存在，`file`运算符右边需为`exists`。

``` asm
define fname, "L:\output.log"
if fname file exists call :open_file else print "未找到" fname
define fname, "L:\output22.log"
if fname file exists call :open_file else print "未找到" fname
end

open_file:
  var int fsize, 8
  file.size fsize, fname
  var char file, fsize
  file.read file, fname
  hexln file
  unvar file
  unvar fsize
ret
```

输出：

``` text
41756653637269707400000000000000
未找到L:\output22.log
```

在以上示例中，L盘存在output.log文件，且包含8个字节数据；没有output22.log文件。

# 4 文件查找

