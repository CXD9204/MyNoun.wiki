## 容器自启
***
docker update --restart=always 容器id 或 容器名称
***
## 容器取消自启
***
docker update --restart=no 容器id 或 容器名称
***

### mysql5.7数据持久化
***
docker  run -idt -p port:3306 --name 别名  -v /data/mysql:/var/lib/mysql -v /etc/data/mysql/my.cnf:/etc/mysql/my.cnf