[欧拉官网](https://docs.openeuler.org/zh/docs/22.03_LTS/docs/SecHarden/%E8%B4%A6%E6%88%B7%E5%8F%A3%E4%BB%A4.html)
## 管理指南
查看系统信息
cat /etc/os-release
## 用户管理
* 管理用户:useradd 用户名
* 修改用户密码:passwd userexample
* 用户有效期:usermod -e  时间
* 删除用户:userdel
* 管理用户组:groupadd 组名
* 修改用户组名称:groupmod -n newname oldname
* 删除用户组:groupdel 组名
* 用户加入组:gpasswd -a 用户 组名
* 移除用户组:gpasswd -d 用户 组名
## 使用DNF管理软件包
DNF用以管理RPM包,且DNF与YUM完全兼容
## 管理服务
systemd开启和监督整个系统是基于unit的概念。unit是由一个与配置文件对应的名字和类型组成的<br>
systemd提供systemctl命令来运行、关闭、重启、显示、启用/禁用系统服务
## 管理进程
### 查看进程
* who命令主要用于查看当前系统中的用户情况
* ps命令最常用的还是用来监控后台进程的工作情况
* top命令动态显示系统当前的进程和其他状况
* kill命令杀死或者中断进程

### 调度启动进程
at命令在指定时刻执行命令序列
* crontab命令用于安装、删除或者显示用于驱动cron后台进程的表格
* crontab -u 设置某个用户的cron服务，root用户在执行crontab时需要此参数。
* crontab -l 列出某个用户cron服务的详细内容。
* crontab -r 删除某个用户的cron服务。
* crontab -e 编辑某个用户的cron服务
crontab文件中每行都包括6个域，其中前5个域是指定命令被执行的时间，最后一个域是要被执行的命令。每个域之间使用空格或者制表符分隔
### 挂起恢复进程
## 配置网络
### 配置IP
nmcli命令是NetworkManager的命令行工具,提供了使用命令行配置由NetworkManager管理网络连接的方法
* 显示所有连接:nmcli connection show
* 只显示当前活动连接:nmcli connection show -a
* 显示由NetworkManager识别到设备及其状态:nmcli device  status
* 启动和停止网络接口:nmcli connection up id 网卡;nmcli device disconnect 网卡
* 列出可用网络连接:nmcli con show


