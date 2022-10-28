# Nginx配置与优化
## 反向代理
## 负载均衡
## 限制请求
## 请求限制
请求限制的功能来于 `ngx_http_limit_req_module` 模块,使用它需要首先在 http 配置段中定义限制的参照标准和状态缓存区大小

 #限制请求

 limit_req_zone $uri zone=api_read:20m rate=50r/s;

 #按ip配置一个连接 zone

 limit_conn_zone $binary_remote_addr zone=perip_conn:10m;

 #按server配置一个连接 zone

 limit_conn_zone $server_name zone=perserver_conn:100m;

server {

location / {

 if (!-e $request_filename){

  rewrite ^/(.*) /index.php last;

 }

 #请求限流排队通过 burst默认是0

 limit_req zone=api_read burst=100;

 #连接数限制,每个IP并发请求为50

 limit_conn perip_conn 50;

 #服务所限制的连接数(即限制了该server并发连接数量)

 limit_conn perserver_conn 200;

 #连接限速

 #limit_rate 100k;

  }
}
limit_req_zone 只能配置在http范围内
`$binary_remote_addr` 表示客户端请求的IP地址；
`mylimit` 自己定义的变量名；
`rate` 请求频率，每秒允许多少请求；
`limit_req` 与 `limit_req_zone` 对应，`burst` 表示缓存住的请求数，也就是任务队列。

