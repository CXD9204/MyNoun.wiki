# Celery笔记
celery参考网址:https://www.celerycn.io/ru-men/celery-chu-ci-shi-yong
### 后台启动worker
 python -m celery -A task  worker --pool=solo -l info
### 启动flower监控
python -m celery -A task flower --port=5556
### 访问
http://IP地址+端口



