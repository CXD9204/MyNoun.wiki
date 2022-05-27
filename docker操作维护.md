## 容器自启
***
docker update --restart=always 容器id 或 容器名称
***
## 容器取消自启
***
docker update --restart=no 容器id 或 容器名称
***

### mysql5.7数据持久化(关闭selinux  否则数据持久化出错)
***
docker  run -idt -p 3306:3306   -v /data/mysql:/var/lib/mysql -v /etc/data/mysql/cnf:/etc/mysql/cond.d  -e MYSQL_ROOT_PASSWORD=123456  --name 别名  镜像ID

docker run -itd  -p 3306:3306  \
-v /docker-run/mysql/log:/var/log/mysql \
-v /docker-run/mysql/data:/var/lib/mysql \
-v /docker-run/mysql/conf:/etc/mysql \
-v /docker-run/mysql/mysql-files:/var/lib/mysql-files \
--privileged=true    #赋予该容器权限,否则提示权限拒绝
-e MYSQL_ROOT_PASSWORD=123456 \
--name mysql  b2500a44757f