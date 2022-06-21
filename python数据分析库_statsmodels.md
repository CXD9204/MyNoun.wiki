[Statsmodels 中经典的11种时间序列预测方法](https://zhuanlan.zhihu.com/p/410812961)
# 时间序列模型_ARIMAX
> ARIMA方法适用于有趋势且无季节性成分的单变量时间序列
## 定义模型
> model = ARIMA(data, order=(1, 1, 1))
## 训练模型
> model_fit = model.fit()
## 样本数据内内预测
yhat = model_fit.predict(len(data), len(data), typ='levels')
## 样本数据外预测,预测XXX时间段后的数据大小与趋势
forecast = model_fit.forecast(20)