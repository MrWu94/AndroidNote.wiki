server的生命周期大致如下：

1、创建socket。<br>
2、绑定（bind）地址端口<br>
3、监听网络连接<br>
4、接受连接<br>
5、关闭连接<br>

clinet的生命周期则稍微简单点：

1、创建socket
2、绑定地址
3、发起连接
4、关闭连接

socket与握手细节

握手的连接发生在客户端connect，服务端的accept返回连接。握手的细节其实是客户端connet和服务端的listen过程，而accept只是返回队列里的连接。下面通过nc和wireshaker抓包来分析tcp三次握手和socket的通信细节。

server进行listen监听


listen&accept函数

通过上述的实验，可见tcp三次握手发生在client的connect调用之后，server端的listen函数调用之后，但是并不是由listen函数完成的，listen()的作用仅仅告诉内核一些信息，即连接队列的大小，三次握手是以后内核完成的。一旦完成了三次握手，内核就把连接放入连接队列之中。

当socket对象调用accpet函数的时候，就从连接队列中将tcp连接取出并返回。如果连接队列中没有连接，那么accept函数调用将会阻塞（如果socket是非阻塞模式，accept此时会返回，并触发一个异常）

TCP保活计时器（keepalive timer）

客户已主动与服务器建立TCP连接，但是后来客户端的主机突然出故障了，显然，服务器以后就不能再收到客户端发来的数据，因此，应当有措施，这时就是这个保活计时器，通常是两个小时，服务器每收到一次客户端的数据，就重置这个计时器，若是这个计时器到了，还没有收到客户的数据，服务器就会发送一个探测报文段，75分钟发送一次 ，若一连发送10个探测报文段后仍然无客户的响应，服务器就认为客户端出了故障，接着关闭这个连接。

关闭连接shutdown

如果无论如何都立即关闭终止连接，shutdown系统调用（相对close函数来说，这个是专门为网络编程设计的）

关闭连接close

三次握手其实在socket编程中的listen函数完成的

我以前以为三次握手是在accept函数中，但是最近在处理我程序高并发的时候发现了，其实三次握手是在listen函数中完成的。（再次证明懂底层才是优化的王道）

参考：<br>
http://www.jianshu.com/p/3f42172f582b<br>
http://youbingchenyoubing.leanote.com/post/%E4%BB%8E%E5%8E%9F%E7%90%86%E4%B8%8A%E8%AF%A6%E8%A7%A3socket-TCP%E8%BF%9E%E6%8E%A5

