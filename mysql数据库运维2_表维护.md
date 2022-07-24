## 执行器explain 
EXPLAIN适用于select delete insert update replace等语句，解释mysql如何处理语句，可以帮助我们看到应该为那些表添加索引，以便加快执行速度
## 分析器analyze(mysql8 弃用)
> analyse检查查询结果并对返回结果进行分析，该分析有助于减少表大小的每列最佳数据类型<br>
> 若要获取查询分析，请追加到select语句末尾：procedure analyse，例如：select* from table_name procedure analyse（）

## 优化器optimize

## 表维护
### 分析表语句
analyze table tyable_name，适用于Innodb和MyISAM
### 检查表
### 校验和表语句
### 优化表
### 修复表