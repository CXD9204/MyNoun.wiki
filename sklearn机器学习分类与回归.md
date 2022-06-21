# 模型选择
* 分类问题预测的是类别、标签，一般来说是二分类即（0，1），比如是否下雨,植物分类,商品分类
* 回归问题预测的是连续的数值，比如股票的价格,房地产价格
## 分类模型:
* 随机森林分类预测:RandomForestClassifier
* svm分类器:SVM
* KNN分类:KNeighborsClassifier
* 朴素贝叶斯概率分类器:GaussianNB
* 决策树:DecisionTreeClassifier

## 回归模型
* 线性回归:LinearRegression
* 随机森林回归:RandomForestRegressor
* 极限树回归:ExtraTreeRegressor
* 决策树回归: DecisionTreeRegressor
* svm回归:SVR
* KNN回归:KNeighborsRegressor
* 岭回归:Ridge
* LASSO回归:Lasso
* 梯度回归:GradientBoostingRegressor
* Bagging回归:BaggingRegressor

## 类别预测
*  给定模型并训练数据实例后，通过scikit-learn的predict()函数预测新数据实例的类别。
*  数据集的类别可能是字符串，比如（是，否）、（热，冷）等，但模型并不接受字符串输入输出，必须将字符串类别转化为整数的形式，比如（1，0）对应（是，否）。
*  scikit-learn提供LabelEncoder函数，用以将字符串转换为整数
## 分类概率预测
* 预测数据实例属于每个类别的概率，如果有2个类别（0，1），则预测输出值为0的概率和1概率。
## 回归预测
* 回归预测和分类预测一样，都是一种监督学习。通过训练给定的示例即训练集，模型学习到输入特征和输出值之间的映射关系，如输出值为0.1，0.4，0.8......
最常见的LinearRegression线性回归预测模型

