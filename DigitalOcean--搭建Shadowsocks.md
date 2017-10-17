##  安装Shadowsocks和Supervisor
安装命令

```
 # yum -y install epel-release
 # yum update
 # yum -y install python-setuptools supervisor
 # easy_install pip
 # pip install shadowsocks
```

##   配置Shadowsocks
执行一下命令
```
# vi /etc/shadowsocks.json  
```
复制一下命令到 /etc/shadowsocks.json中（请自行修改server-portserver-port和password，其他参数不用修改）

```
{
     "server": "0.0.0.0",
     "server_port": 5080,
     "local_address": "127.0.0.1",
     "local_port": 1080,
     "password": "123456",
     "timeout": 500,
     "method": "rc4-md5",
     "fast_open": true
}
```

配置文件说明

- server：服务监听的地址，服务端可填写的0.0.0.0
- server-port:服务器端口
- local-port：本地端的端口
- local-address：本地端监听的地址
- password：用于加密的密码
- timeout：超时时间
- method：加密方式，建议rc4-md5，因为这个速度快
- fast-open：

##配置：Supervisor

配置Supervisor是为了方便管理Supervisor进程
执行如下命令：
```
# vi /etc/supervisord.conf
```

 用方向键将光标调整至文件部的空行处，然后一次性复制一下的内容到下面：
```
[program:shadowsocks]
command=ssserver -c /etc/shadowsocks.json
autostart=true
autorestart=true
user=root
``` 

添加服务冰启动supervisord 
```
 # systemctl enable supervisord
 # systemctl start supervisord
 # supervisorctl reload
```   

重启：
```
reboot
``` 

到这一步done：     

远程登陆VPS
```
ssh root@ip     
```  

##　SwitchyOmega的使用

![](https://github.com/AndroidPreView/AndroidNote/blob/master/blog/blogpicture/auto-switch.png)

![](https://github.com/AndroidPreView/AndroidNote/blob/master/blog/blogpicture/ss.png)

之后添加：https://github.com/gfwlist/gfwlist



     
使用我的推荐链接:你会得到10美刀,何乐而不为.<br>
http://www.digitalocean.com/?refcode=c24dd0493f09         



