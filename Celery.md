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
* 实例化celery,配置中间件地址
* @celery.task 注册函数单元
* 任务单元执行delay()方法,执行任务
* 任务执行结果返回一个异步结果实例,用以检测任务状态
* 保存或调取任务执行情况与结果(需要配置后端保存结果,默认不开启结果保存)
## 配置
Celery().config_from_object("celeryUtil")配置专门的模块加载celery配置信息<br>
@celery().task(ignore_result=True) 针对单个任务,忽略保存结果<br>
celery默认的并发数为当前计算机的 CPU 数，可以通过设置 celery worker-c 项进行自定义设置并发数,最好不要超过CPU数量的2倍

## 设计工作流
将任务调用的签名传递给另外一个进程或其他函数的参数，Celery 提供signature((参数))函数,支持件任务当成参数传递<br>
group并行任务:

>     myGroup = group(task1.s(1, 1), task2.s(2, 2), task3.s(3, 3), task4.s(4, 4))
>     ret = myGroup()  # 执行组任务
>     print("并发同步执行", ret.get())
chain并发任务:<br>

>     myChain = chain(task1.s(1, 1) | task2.s(2) | task3.s(3) | task4.s(4))
>     ret2 = myChain()  # 执行任务链
>     print("同步执行", ret2.get())
## 路由规划
* 在celery配置参数中利用task_routes参数设置一个按名称分配的路由任务队列
> app.conf.update(
>     task_routes = {
>         'proj.tasks.add': {'queue': 'hipri'},
>     },
> )
* 在程序中使用queue参数指定队列:add.apply_async((2, 2), queue='hipri')


### 后台启动worker
 python -m celery -A task  worker --pool=solo -l info
### 启动flower监控
python -m celery -A task flower --port=5556
### 访问
http://IP地址+端口



