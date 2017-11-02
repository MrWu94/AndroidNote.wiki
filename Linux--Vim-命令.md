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
## tar打包解包命令

通过SSH访问服务器，难免会要用到压缩，解压缩，打包，解包等，这时候tar命令就是是必不可少的一个功能强大的工具

tar命令可以为linux的文件和目录创建档案。利用tar，可以为某一特定文件创建档案（备份文件），也可以在档案中改变文件，或者向档案中加入新的文件。tar最初被用来在磁带上创建档案，现在，用户可以在任何设备上创建档案。利用tar命令，可以把一大堆的文件和目录全部打包成一个文件，这对于备份文件或将几个文件组合成为一个文件以便于网络传输是非常有用的。

首先要弄清两个概念：打包和压缩。打包是指将一大堆文件或目录变成一个总的文件；压缩则是将一个大的文件通过一些压缩算法变成一个小文件。
为什么要区分这两个概念呢？这源于Linux中很多压缩程序只能针对一个文件进行压缩，这样当你想要压缩一大堆文件时，你得先将这一大堆文件先打成一个包（tar命令），然后再用压缩程序进行压缩（gzip bzip2命令）。

```
tar -cvf log.tar log2012.log    仅打包，不压缩！ 
tar -zcvf log.tar.gz log2012.log   打包后，以 gzip 压缩 
tar -zcvf log.tar.bz2 log2012.log  打包后，以 bzip2 压缩 
在参数 f 之后的文件档名是自己取的，我们习惯上都用 .tar 来作为辨识。 如果加 z 参数，则以 .tar.gz 或 .tgz 来代表 gzip 压缩过的 tar包； 如果加 j 参数，则以 .tar.bz2 来作为tar包名。
```
## pwd命令

Linux中用 pwd 命令来查看”当前工作目录“的完整路径。 简单得说，每当你在终端进行操作时，你都会有一个当前工作目录。 
在不太确定当前位置时，就会使用pwd来判定当前目录在文件系统内的确切位置。
```
pwd -P
```
## file命令

显示文件的属性

```
file 文件
```
## 管道
简单来说, Linux 中管道的作用是将上一个命令的输出作为下一个命令的输入, 像 pipe 一样将各个命令串联起来执行, 管道的操作符是 |
比如, 我们可以将 cat 和 grep 两个命令用管道组合在一起
```
cat /etc/passwd | grep 'root'
```
过滤出 /etc 目录中名字包含 ssh 的目录(不包括子目录)
```
ls /etc | grep 'ssh'
```

## 重定向
可以使用 > 或 < 将命令的输出重定向到一个文件中
```
echo 'Hello World' > ~/test.txt
```


## Vim

vim filename进入vim模式.

输入a或者i,进入编辑模式.

按Esc退出编辑模式.

如果要保存,在浏览模式下输入:wq,保存并退出.

如果有所改动但是又不想保存则输入:q!,不然会提示有错误.

## 移动

“h” to go left, 往左

“j” to go down, 往下

“k” to go up, 往上

“l” to go right. 往下


## 退出

:wq<Enter> 保存修改并退出

:q!<Enter> 退出但不保存修改

## vim 模式

在vim模式下输入:help可以进入help界面


参考：http://www.cnblogs.com/peida/archive/2012/12/06/2804323.html