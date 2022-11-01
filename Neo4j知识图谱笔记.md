[Neo4j官方参考](https://neo4j.com/docs/cypher-manual/current/clauses/)
## Neo4j CQL操作
### 关键字
* 添加:create
* 查询:match
* 返回:return
* 条件过滤:where
* 删除:delete
* 强制删除:detach
* 删除属性:remove
* 设置更新:set
* 联合查询:union
* 合并查询:merge
* unwind
* with
* 导入文件:load
* 去除重复操作:distinct
* 限制返回个数:limit
* 开始:starts with
* 结束: ends with
* 包含: contains 
* 跳过个数:ship

### CQL操作
* 修改属性名称
> match(n:CAR) ``SET` `n.new_property ``=` `n.old_property remove n.old_proerty 
* 删除关系
> MATCH p=()-[r:`属于`]->() delete r
* case条件语句<br>
> MATCH (n:`DS_运维经验`) with n,<br>
> case n.db_type<br>
> when "2101" then "oracle"<br>
> when "2102" then "mysql"<br>
> when "2103" then "dm"<br>
> when "2104" then "postgres/金仓/瀚高"<br>
> when "2105" then   "sqlserver"<br>
> when "2106"  then "GS100"<br>
> when "2108"  then "redis"<br>
> when "2109"  then   "mongodb"<br>
> when "2903"  then  "kafka"<br>
> when "2901"  then  "Patroni"<br>
> when "2501"  then  "tomcat"<br>
> when "2502"  then "weblogic"<br>
> when "2602"  then  "华为存储"<br>
> end as type_db<br>
> set n.type_name=type_db <br>
* load加载文件
> load csv with headers from "file:///pg_index_catalog.csv" as line with *,line.param2 as x where x is not null return line
> MATCH (n:`指标`) ,(m:`运维经验`) where n.指标名称=m.`指标项` and toLower(n.from_id) contains toLower(m.object_type)  return n.指标ID,n.指标名称,m.指标项,m.object_type,n.from_id
## Neo4j函数
* size        获取属性强度
* toUpper     属性值大写
* toLower     属性值小写
* toInteger   字符串转数字
* toString    数值类型转字符串
* date        日期函数
* localtime   当前本地时间

## python连接Neo4j API操作
### run()
执行cql语句
### values()
### data()
返回一个列表字典[{}]
### single()
### peek
### file() 返回文件的绝对路径