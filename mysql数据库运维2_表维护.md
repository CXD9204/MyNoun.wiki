## 执行器explain 
EXPLAIN适用于select delete insert update replace等语句，解释mysql如何处理语句，可以帮助我们看到应该为那些表添加索引，以便加快执行速度
## 分析器analyze(mysql8 弃用)
> analyse检查查询结果并对返回结果进行分析，该分析有助于减少表大小的每列最佳数据类型<br>
> 若要获取查询分析，请追加到select语句末尾：procedure analyse，例如：select* from table_name procedure analyse（）

## 优化器optimize


## [表维护](https://dev.mysql.com/doc/refman/5.7/en/table-maintenance-statements.html)
### 分析表语句
analyze table tyable_name，适用于Innodb和MyISAM
### 检查表
检查一个或多个表是否存在错误，格式：check table table_name1 table_name1
### 校验和表语句
此语句来验证备份 回滚 或旨在将数据放回已知状态的其他操作之前和之后的内容是否相同，需要拥有selset权限，校验期间表会产生读锁<br>
checksum table table_name1
### 优化表语句
优化表重新组织表数据和相关索引数据的物理存储，减少存储空间，提高表的IO访问效率，适用于InnoDB，MyISAM和ARCHIVE表<br>
optimize table 语句会写入到二进制日志中，以便复制到副本<br>
格式：optimize table table_name
