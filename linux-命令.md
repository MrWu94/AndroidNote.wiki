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
wget -O androidnote.zip https://github.com/AndroidPreView/AndroidNote/archive/master.zip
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

## telnet

telnet命令通常用来远程登录。telnet程序是基于TELNET协议的远程登录客户端程序。Telnet协议是TCP/IP协议族中的一员，是Internet远程登陆服务的标准协议和主要方式。它为用户提供了在本地计算机上完成远程主机工作的能力 在终端使用者的电脑上使用telnet程序，用它连接到服务器。终端使用者可以在telnet程序中输入命令，这些命令会在服务器上运行，就像直接在服务器的控制台上输入一样。可以在本地就能控制服务器。要开始一个 telnet会话，必须输入用户名和密码来登录服务器。Telnet是常用的远程控制Web服务器的方法。

　　但是，telnet因为采用明文传送报文，安全性不好，很多Linux服务器都不开放telnet服务，而改用更安全的ssh方式了。但仍然有很多别的系统可能采用了telnet方式来提供远程登录，因此弄清楚telnet客户端的使用方式仍是很有必要的。

```
telnet www.baidu.com
telnet 192.169.20.10
```

## gzip命令
gzip命令

减少文件大小有两个明显的好处，一是可以减少存储空间，二是通过网络传输文件时，可以减少传输的时间。gzip是在Linux系统中经常使用的一个对文件进行压缩和解压缩的命令，既方便又好用。gzip不仅可以用来压缩大的、较少使用的文件以节省磁盘空间，还可以和tar命令一起构成Linux操作系统中比较流行的压缩文件格式。据统计，gzip命令对文本文件有60%～70%的压缩率。

```
gzip * //把目录中所有文件压缩
gzip -dv *　//把目录所有文件解压缩

gzip -l *　//每个压缩的文件的信息，并不解压

gzip -r xx.tar //压缩一个tar备份文件，此时压缩文件的扩展名为.tar.gz
```

参考：http://www.cnblogs.com/peida/archive/2012/12/06/2804323.html