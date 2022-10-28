##  Nginx配置
* worker_connections 65535 设置nginx的最大连接数
* work_process 4 表示运行4个工作进程,一般小于等于CPU核心数
* worker_cpu_affinity 0001 0010 0100 1000 将工作进程绑定到 CPU

## 反向代理
* server {
* : listen          80;
* : server_name     www.domain2.com;
* : access_log      logs/domain2.access.log main;
* : location / {
* : index index.html;
* : root  /var/www/domain2.com/htdocs;
* : }
* : }


## 负载均衡
*  http {
*   upstream myproject {
*   server 127.0.0.1:8000 weight=3; weight表示访问权重
*   server 127.0.0.1:8001;
*   server 127.0.0.1:8002;
*   server 127.0.0.1:8003;
*   }

*   server {
*   listen 80;
*   server_name www.domain.com;
*   location / {
*   proxy_pass http://myproject;
*   }
*   }
*  }

## 限制请求
location / {
: deny    192.168.1.1;
: allow   192.168.1.0/24;
: allow   10.1.1.0/16;
: deny    all;
}
模块内设置关键字:allow和deny 允许或拒绝某些请求
## 请求限制
1. limit_req_zone  $binary_remote_addr  zone=one:10m   rate=1r/s;
1. 会话状态分配 10MB 作为称为“一”的区域，并且该区域的平均查询速度限制为每秒 1 个请求
1.  location /search/ {
1.             limit_req   zone=one  burst=5;}
1. 指定search目录下该区域请求速率和最大可能的请求突发量,如果不需要限制突发延迟内的超额请求，则应使用 nodelay

## 并发限制
1. limit_zone   one  $binary_remote_addr  10m
1. http域定义一个叫“one”的记录区，总容量为 10M，以变量 $binary_remote_addr 作为会话的判断基准
1. limit_conn   one  1;
1. server或location域 限制 /download/ 目录下，一个IP只能进行1个连接,多过一个，一律503。

# Nginx优化
## nginx响应超时
* proxy_connect_timeout :后端服务器连接的超时时间_发起握手等候响应超时时间
* proxy_read_timeout:连接成功后_等候后端服务器响应时间_其实已经进入后端的排队之中等候处理（也可以说是后端服务器处理请求的时间）
* proxy_send_timeout :后端服务器数据回传时间_就是在规定时间之内后端服务器必须传完所有的数据
* keepalive_timeout 60;
* underscores_in_headers on  识别下划线
* client_max_body_size 8m  设置nginx上传文件大小
* nginx最大的反向代理数= worker_processes * worker_connections/4



