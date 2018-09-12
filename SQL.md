SQL可以分为两个部分：数据库操作语言(DML)和数据定义语言（DDL）
DML:
* select:从数据库表中获取数据
* update：更新数据库表中的数据
* delete：从数据库表中删除数据
* insert info：向数据库中插入数据
* DDL:
* create database:创建数据库
* alter database:修改数据库
* create table：创建新表
* alter table：变更数据库表
* drop table：删除表
* create index：创建索引
* drop index：删除索引
### SQL SELECT
语法： SELECT 列表名称 FROM 表名称
SQL distinct 
关键词distinct用于返回唯一不同的值
语法：select distinct 列名称 from 表名称
SQL where
有条件地从表中选取数据，可将where子句添加到select语句
语法：select 列名称 from 表名称 where 列 运算符 值
SQL AND和OR运算符
and 和 or可以在where子语句中把两个或多个条件结合起来
如果第一个条件和第二个条件都成立，则and运算符显示一条记录
如果第一个条件和第二个条件中只要有一个成立，则or运算符显示一条记录。
ORDER BY语句
order by语句用于根据指定的列队结果进行排序
默认按照升序队记录进行排序
INSERT INTO 语句用于向表格中出入新的行
语法：insert into 表名称 values （值1，值2，......）
好臭好长，用的时候再查比较科学