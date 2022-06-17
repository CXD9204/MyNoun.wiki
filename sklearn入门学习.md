[参考文章](https://blog.csdn.net/weixin_41907245/article/details/120063960)
# 模型和参数选择问题
## 交叉验证得分cross_val_score
* sklearn.model_selection.cross_val_score 函数选择和测试最佳匹配模型
### 模型选择和验证方式
* 分类问题:roc_auc,neg_log_loss,f1
* 回归问题:neg_mean_absolute_error,neg_mean_squared_errorm,r2
### 批量验证模型,输出均数和标准差,越接近0 表示损失越小 模型越好,标准差则是越小越好

