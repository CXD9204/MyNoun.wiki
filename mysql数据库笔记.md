[来源链接](https://mp.weixin.qq.com/s/iy9mAwahHWo4V3tyYGm6jw)
# 数据库运维
## mysql连接数问题
> mysql参数max_connections表示数据库的最大连接数，默认参数是151，如果请求参数大于默认连接数，提示too many connections报错；最大连接参数为100000,生产环境一般建议5000-10000
>*  故障排查:是否存在大量刷mysql连接如:短连接 未正常关闭  代码逻辑

## CPU %user特别高
> 如果CPU的%user比较高，一般都是索引不当引起，此时关注慢SQL，重点关注执行状态为send data/ creating sort index/ copying to tmp table / creating tmp table 的SQL，跟踪并优化
## 查询被hang住了
> 1. 系统硬件问题
> 2. 系统负载太高
> 3. mysql连接/线程异常
> 4. InnoDB因素
## df看空间越来越少，du确没有发现大文件
> 在使用rm命令删除大文件时，如果有进程打开了这个大文件，却没有关闭文件句柄，linux内核是不会释放该文件的磁盘空间
> * 解决方式：lsof -n| grep deleted  查看占用进程  然后kill -9 消灭进程
> * 批量处理命令：lsof |awk '/deleted/{print }'| xargs kill -9

## drop大表被hang住的问题
对大表执行drop table 删除可能导致mysql Hang住，造成业务影响，在删除大表的前提下下该表是独立表空间
1. 表创建硬链接  ln  表  硬连接
2. 执行drop表删除，在Linux中，每个存储文件都会指向改文件的Inode Index，多个文件名可以通过相同的Inode Index指向相同的存储文件 



## SQL偶尔不走索引
> 某条SQL有索引，查询性能也非常高，但是偶尔会收到这个关于这条sql的慢查询报警，通过索引扫描行数过多（大约20%左右数据量），数据库优化器认为使用全表扫描更合适，从而会走全表扫描
## 