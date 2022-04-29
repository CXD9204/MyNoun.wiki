[参考来源](https://mp.weixin.qq.com/s/BZ5pCo50I3FgRap7ODe_7g)
查看进程使用端口
lsof -i:port
## iptables(CentOS6的防火墙service命令  CentOS7使用系统管理firewalld)
> 封停一个ip地址
> iptables -I INPUT -s IP地址 -j DROP(-I:表示添加)
***
> 解封IP地址
> iptables -I INPUT -s IP地址 -j DROP(-D:表示删除)
***
> 开启端口
***
> iptables -I INPUT -p tcp --dport 端口  -j ACCEPT
***
> 防火墙开启 关闭 重启
***
> iptables start|restart|stop|status
## nc命令,tcp调试器
> 给某个endpoint发送TCP请求，并将data内容发送到对端
nc IP地址<data.txt
## traceroute跟踪网络路由路径
> 端口跟踪
> traceroute -p 端口 ip地址
> traceroute默认使用udp方式, 如果是-I则改成icmp方式
> traceroute -I www.163.com``
## dmesg 查看系统日志
> dmesg
## iostat,磁盘IO情况监控
> iostat -xz 1
***
> r/s, w/s, rkB/s, wkB/s：
分别表示每秒读写次数和每秒读写数据量（千字节）。读写量过大，可能会引起性能问题
> await：IO操作的平均等待时间，单位是毫秒。这是应用程序在和磁盘交互时，需要消耗的时间，包括IO等待和实际操作的耗时。如果这个数值过大，可能是硬件设备遇到了瓶颈或者出现故障。
***
> avgqu-sz：向设备发出的请求平均数量。如果这个数值大于1，可能是硬件设备已经饱和（部分前端硬件设备支持并行写入）。
***
> %util：设备利用率。这个数值表示设备的繁忙程度，经验值是如果超过60，可能会影响IO性能（可以参照IO操作平均等待时间）。如果到达100%，说明硬件设备已经饱和。
***
>如果显示的是逻辑设备的数据，那么设备利用率不代表后端实际的硬件设备已经饱和。值得注意的是，即使IO性能不理想，也不一定意味这应用程序性能会不好，可以利用诸如预读取、写缓存等策略提升应用性能。
## sar 
> 查看网络吞吐量
> sar -n DEV 1
***
> 查看TCP连接状态
> sar -n TCP,ETCP 1
> > active/s：每秒本地发起的TCP连接数，既通过connect调用创建的TCP连接；
> > passive/s：每秒远程发起的TCP连接数，即通过accept调用创建的TCP连接；
> > retrans/s：每秒TCP重传数量；
## vmstat,定时间监控CPU 内存 虚拟内存交互 IO读写
> 没2秒采集一次状态信息 只采集1次
> vmstat 2 1
> r:表示运行队列，该数值超过CPU数目说明CPU瓶颈了，超过3个就比较高 超过5个就有点影响服务运行超过10个，服务器状态就很危险，队列过大表示CPU很繁忙，导致CPU使用率过高
> ***
> b:表示阻塞的进程
> ***
> swpd:虚拟内存已使用大小,大于0,表示物理内存不足
> ***
> si:从磁盘读入虚拟内存大小,大于0 表示物理内存不足或者内存泄露,需要找出内存进程保证内存充裕
> ***
> so:虚拟内存写入磁盘大小，影响同上
> ***
> cs:每秒上下文切换,每次调用系统函数 代码就会进入内核空间导致上下文切换，消耗资源； 该数值越小越好，上下文切换过多浪费服务器资源，导致CPU不干正事
> ***
> us:用户CPU时间
> ***
> sy:系统CPU时间，如果数值太太表示系统调用时间长，例如频繁的IO操作
> ***
> id:空闲CPU时间
> wt:等待IO CPU时间


