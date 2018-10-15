## SQL语句的功能如下:
-----------------------------------------------------------------------------------
数据定义             数据查询           数据操纵                数据控制
-----------------------------------------------------------------------------------
create                                   insert
drop                                     delete                  revoke
alter                 select             update                  grant 


操作对象             操作方式
-----------------------------------------------------------------------------------
                     创建                    删除                修改索引
-----------------------------------------------------------------------------------					 
模式                 create schema         drop schema           
表                   create table          drop table            alter table
视图                 create view           drop view 
索引                 create index          drop index            alter index





### 登录数据库
mysql -u root -p


### 创建数据库
create database student;

### 删除数据库
drop database student;


			创建表
			create table information_base
			(
				name varchar(100),
				id text,
				
			);

			删除表

			修改表


### 选择数据库
use database student;

### 数据查询操作

			单表查询
			select id from information_base on student;
			连接查询（多表查询）

			嵌套查询
			select id from information_base


### 数据更新操作

			插入
			insert
			删除
			delete
			更新操作
			update 
			
### 数据控制操作			
			

### 视图
			创建视图
			create view xxx_view
			删除视图
			delete view xxx_view
			修改视图
			alter view xxx_view

### 索引			
			创建索引
			create index xxx_index
			删除索引
			delete index xxx_index
			修改索引
			alter index xxx_index


### 事务的定义，一组SQL语句序列
									一致性
									持久性
									隔离性
									原子性



