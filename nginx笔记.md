##  Nginx配置
worker_connections 65535 设置nginx的最大连接数

## 反向代理

## 负载均衡
## 限制请求
## 请求限制

## 并发限制
1. limit_zone   one  $binary_remote_addr  10m
1. http域定义一个叫“one”的记录区，总容量为 10M，以变量 $binary_remote_addr 作为会话的判断基准
1. limit_conn   one  1;
1. server或location域 限制 /download/ 目录下，一个IP只能进行1个连接,多过一个，一律503。

# Nginx优化
## nginx响应超时
proxy_connect_timeout :后端服务器连接的超时时间_发起握手等候响应超时时间
proxy_read_timeout:连接成功后_等候后端服务器响应时间_其实已经进入后端的排队之中等候处理（也可以说是后端服务器处理请求的时间）
proxy_send_timeout :后端服务器数据回传时间_就是在规定时间之内后端服务器必须传完所有的数据
keepalive_timeout 60;
underscores_in_headers on  识别下划线
client_max_body_size 8m  设置nginx上传文件大小



