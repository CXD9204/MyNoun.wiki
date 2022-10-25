## 数据类型:string  hash  list  set
1. string:基本的数据操作
1. hash:hash数据类型是一个string类型的key和value的映射表,是一种关联性很强的数据,比较适合存储对象,一个hash数据储 232 - 1 键值对数据,数据不可重复
1. list:属于简单的字符串列表,可以按插入和读取方式实现先入先出和先入后出的效果,列表最多可以包含 232 - 1 个元素,数据可重复
1. set:属于string数据类型的无序集合,数据唯一

### string操作
* get获取字符串
* set获取字符串
* getset 获取字符串的value并设置新的value
* mset 批量设置字符串value
* mget 批量获取字符串值
* append key value  在存在的字符串后追加一个value


### hash操作
### list操作