# Celery笔记
celery参考网址:https://www.celerycn.io/ru-men/celery-chu-ci-shi-yong
## 任务队列
任务队列一般用于线程或者计算机之间分配工作的机制<br>
任务队列的输入称为工作单元,有专门的worker进行不断监视和执行新的任务工作<br>
celery信息机制:
1. 客户端向消息队列发送消息
1. 中间件(redis kafka rabbitmq....)承接客户端请求,向worker消息分配任务
1. worker执行分配任务
1. flower可视化执行任务执行情况
## 代码流程
* 实例化celery,配置中间件
* @celery.task 注册函数单元
* 任务单元执行delay()方法,执行任务
* 保存或调取任务执行情况与结果


### 后台启动worker
 python -m celery -A task  worker --pool=solo -l info
### 启动flower监控
python -m celery -A task flower --port=5556
### 访问
http://IP地址+端口



