## cat 命令

cat命令的用途是连接文件或标准输入并打印。这个命令常用来显示文件内容，或者将几个文件连接起来显示，或者从标准输入读取内容并显示，它常与重定向符号配合使用。
 
## 1．命令格式：　
　　cat [选项] [文件]...
## 2．命令功能：
　　cat主要有三大功能：

1.一次显示整个文件:cat filename

2.从键盘创建一个文件:cat > filename 只能创建新文件,不能编辑已有文件.

3.将几个文件合并为一个文件:cat file1 file2 > file

## 3．命令参数：

-A, --show-all           等价于 -vET

-b, --number-nonblank    对非空输出行编号

-e                       等价于 -vE

-E, --show-ends          在每行结束处显示 $

-n, --number     对输出的所有行编号,由1开始对所有输出的行数编号

-s, --squeeze-blank  有连续两行以上的空白行，就代换为一行的空白行 

-t                       与 -vT 等价

-T, --show-tabs          将跳格字符显示为 ^I

-u                       (被忽略)

-v, --show-nonprinting   使用 ^ 和 M- 引用，除了 LFD 和 TAB 之外

## wget命令

实例1：使用wget下载单个文件

命令：
```
wget https://github.com/AndroidPreView/AndroidNote/archive/master.zip
```
说明：
以下的例子是从网络下载一个文件并保存在当前目录，在下载的过程中会显示进度条，包含（下载完成百分比，已经下载的字节，当前下载速度，剩余下载时间）。

实例2：使用wget -O下载并以不同的文件名保存
命令：
```
:	wget -O androidnote.zip https://github.com/AndroidPreView/AndroidNote/archive/master.zip
```

实例3：使用wget –limit -rate限速下载
命令：
```
wget --limit-rate=300k https://github.com/AndroidPreView/AndroidNote/archive/master.zip
```
说明：

当你执行wget的时候，它默认会占用全部可能的宽带下载。但是当你准备下载一个大文件，而你还需要下载其它文件时就有必要限速了。

实例4：使用wget -c断点续传
命令：
```
wget -c https://github.com/AndroidPreView/AndroidNote/archive/master.zip
```
说明：

使用wget -c重新启动下载中断的文件，对于我们下载大文件时突然由于网络等原因中断非常有帮助，我们可以继续接着下载而不是重新下载一个文件。需要继续中断的下载时可以使用-c参数。

实例5：使用wget -b后台下载
命令：
```
wget -b https://github.com/AndroidPreView/AndroidNote/archive/master.zip
```
说明：
对于下载非常大的文件的时候，我们可以使用参数-b进行后台下载。
```
wget -b https://github.com/AndroidPreView/AndroidNote/archive/master.zip
```
Continuing in background, pid 1840.
Output will be written to `wget-log'.
你可以使用以下命令来察看下载进度：
```
tail -f wget-log
```