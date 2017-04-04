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

心跳机制是TCP在一段时间间隔后发送确认连接端是否还存在，如果存在的话就会回传一个包确定网络有效，如果心跳包有问题，则通知上层应用当前网络有问题了。 <br>
这取决于你的server端的超时配置， 每个socket连接都是长连接，它是一个相当占用系统资源的通信管道， 如果这个长连接什么事也没干硬是要占着资源，则server端可以选择关闭这个连接，以省下资源让更多的用户连接进来。 <br>
所以，即便客户端的是采用死循环while(true)方式连到服务端，对于特定的客户端和服务端类型来说也需要一定时间间隔的心跳（告诉服务端，我还活着，虽然我没干活也没说话，但别把我关了）<br> 
心跳包一般来说都是在逻辑层发送空的echo包来实现的。下一个定时器，在一定时间间隔下发送一个空包给客户端，然后客户端反馈一个同样的空包回来，服务器如果在一定时间内收不到客户端发送过来的反馈包，那就只有认定说掉线了。<br>
其实，要判定掉线，只需要send或者recv一下，如果结果为零，则为掉线。

###窗口控制与重发控制
首先，我们先考虑确认应答未能返回的情况。在这种情况下，数据已经到达对端，是不需要在进行重发的。然而，在没有使用窗口控制的时候，没有收到确认应答的数据都会被重发。而使用了窗口控制，某些确认应答即便丢失也无需重发。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/1990324-59829fb0a995993c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![Paste_Image.png](http://upload-images.jianshu.io/upload_images/1990324-14caece6b9383442.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

参考：<br>
http://www.jianshu.com/p/3f42172f582b<br>
http://youbingchenyoubing.leanote.com/post/%E4%BB%8E%E5%8E%9F%E7%90%86%E4%B8%8A%E8%AF%A6%E8%A7%A3socket-TCP%E8%BF%9E%E6%8E%A5

