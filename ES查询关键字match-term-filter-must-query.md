[Elasticsearch官网文档](https://www.elastic.co/guide/en/elasticsearch/reference/6.0/query-dsl-match-query.html)
## 查询上下文(must)
查询上下文中使用的查询子句回答了“该文档与该查询子句匹配程度如何？” 除了决定文档是否匹配之外，查询子句还计算_score表示文档相对于其他文档的匹配程度。
## 过滤上下文(filter)
在过滤器上下文中，查询子句回答“此文档是否与此查询子句匹配,是或否——不计算分数。过滤上下文主要用于过滤结构化数据
## 全文查询
* match
## 术语查询
* term
* range
* prefix
* exists
### match查询与term查询的区别
* term 代表完全匹配,不进行分词分析器,文档中必须包含整个搜索的词汇,属于精确搜索
* match 查询是ES会根据给定的字段提供合适的分析器,同时match查询相当于模糊匹配,只要包含其中一部分的关键字即可
* match查询会先对搜索词进行分词,分词完毕后再逐个对分词结果进行匹配,属于分词匹配搜索

### query查询分为must查询和filter查询
> filter是简单的过滤查询,对集合内的数据只进行满足/不满足条件的筛选,所以处理速度比较快,因为filter过滤的工作原理,每次对文档做相同的过滤操作都会重新启用此信息,所以filter有缓存功能<br>
> query不仅有查询操作,还要计算符合条件的文档的相关度得分,底层操作复杂导致处理速度没有filter快,query的查询结果是不可缓存的
###ES查询结构
GET /索引/文档/_search
{
query:{
bool:{
must:[match:{...},match{...}],
filter:[term:{...}]
}
}
}