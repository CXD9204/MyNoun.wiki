[参考文章](https://blog.csdn.net/colorfully_lu/article/details/121933910)
# 数据预处理
* 模块preprocessing：几乎包含数据预处理的所有内容
* 模块impute：填补缺失值专用
* 模块feature_selection：包含特征选择的各种方法的实践
* 模块decomposition：包含降维算法
* 数据与处理：preprocessing和impute
## 数据无量纲化
* 数据的无量纲化可以是线性的，也可以是非线性的。线性的无量纲化包括 中心化 （ Zero-centered 或者Mean  subtraction ）处理和 缩放处理 （ Scale）
* 中心化的本质是让所有记录减去一个固定值，即让数据样本数据平移到 某个位置。缩放的本质是通过除以一个固定值，将数据固定在某个范围之中，取对数也算是一种缩放处理。
### preprocessing.MinMaxScaler数据归一化
 使用feature_range参数,确定数据归一化取值范围
* scaler=MinMaxScaler(feature_range=[min,max])  #实例化
* scaler=scaler.fit(data)  #fit,在这里本质就是生成min(x)和max(x)
* result=scaler.transform(data)   #通过接口导出结果
* data1=scaler.inverse_transform(result)  #数据归一化后的结果逆转恢复

### preprocessing.StandardScaler数据标准化
* 当数据 (x) 按均值 (μ) 中心化后，再按标准差 (σ) 缩放，数据就会服从为均值为 0 ，方差为 1的正态分布（即标准正态分 布），而这个过程，就叫做 数据标准化
* scaler=StandardScaler()    #实例化
* scaler.fit(data)   #fit,本质是生成均值和方差
* scaler.mean_  #查看均值的属性mean_  array([-0.125,  9.   ])
* scaler.var_   #查看方差的属性var  array([ 0.546875, 35.      ])
* x_std = scaler.transform(data)    #通过接口导出结果
* x_std.mean()    #导出的结果是一个数组，用mean()查看均值0
* x_std.std()     #用std()查看方差，1

## 缺失值
* 数据挖掘之中，常常会有重要的字段缺失值很多，但又不能舍弃字段的情况。因  此，数据预处理中非常重要的一项就是处理缺失值
* sklearn.impute.SimpleImputer ( missing_values=nan , strategy=’mean’ , fifill_value=None , verbose=0, copy=True )
* missing_values:告诉SimpleImputer缺失值长啥样
* strategy:缺失值填补策略:mean 均值填补  median 中值填补  most_frequent众数填补 constant参考值填补
* fill_value:参数startegy为”constant"的时候可用，可输入字符串或数字表示要填充的值，常用0

## 分类特征
* preprocessing.LabelEncoder:标签专用，能够将分类转换为分类数值
* preprocessing.OrdinalEncoder：特征专用，能够将分类特征转换为分类数值
* preprocessing.OneHotEncoder：独热编码，创建哑变量
* preprocessing.Binarizer:处理连续型特征  二值化分段
> 根据阈值将数据二值化（将特征值设置为 0 或 1 ），用于处理连续型变量。大于阈值的值映射为 1，而小于或等于阈值的值映射为 0 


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

