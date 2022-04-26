# Celery笔记
celery参考网址:https://www.celerycn.io/ru-men/celery-chu-ci-shi-yong
### 后台启动worker
 python -m celery -A task  worker --pool=solo -l info

