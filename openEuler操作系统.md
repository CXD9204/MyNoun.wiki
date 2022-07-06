## 管理指南
查看系统信息
cat /etc/os-release
## 用户管理
管理用户:useradd 用户名
修改用户密码:passwd userexample
用户有效期:usermod -e  时间
删除用户:userdel
管理用户组:groupadd 组名
修改用户组名称:groupmod -n newname oldname
删除用户组:groupdel 组名
