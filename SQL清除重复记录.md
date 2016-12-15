有两个意义上的重复记录，一是完全重复的记录，也即所有字段均重复的记录，二是部分关键字段重复的记录，比如Name字段重复，而其他字段不一定重复或都重复可以忽略。
1、对于第一种重复，比较容易解决，使用
select distinct * from tableName
就可以得到无重复记录的结果集。
如果该表需要删除重复的记录（重复记录保留1条），可以按以下方法删除
select distinct * into #Tmp from tableName
drop table tableName
select * into tableName from #Tmp
drop table #Tmp
发生这种重复的原因是表设计不周产生的，增加唯一索引列即可解决。
2、这类重复问题通常要求保留重复记录中的第一条记录，操作方法如下
假设有重复的字段为Name,Address，要求得到这两个字段唯一的结果集
select identity(int,1,1) as autoID, * into #Tmp from tableName
select min(autoID) as autoID into #Tmp2 from #Tmp group by Name,autoID
select * from #Tmp where autoID in(select autoID from #tmp2)
最后一个select即得到了Name，Address不重复的结果集（但多了一个autoID字段，实际写时可以写在select子句中省去此列）
3、部分关键字段重复，且记录中有ID.
第一种方法可一次删除所有重复的..(只保留重复中ID最小的记录)。
delete from table where id not in ( select min(id) from table group by name)
第二种方法每次只删除重复中ID最大的一条记录。
delete from table where id in ( select max(id) from table group by name having count(*)&gt;1)
4、SQL程序删除
declare @max integer,@id integer
declare cur_rows cursor local for select 主字段,count(*) from 表名 group by 主字段 having count(*) > 1
open cur_rows
fetch cur_rows into @id,@max
while @@fetch_status=0
begin
select @max = @max -1
set rowcount @max
delete from 表名 where 主字段 = @id
fetch cur_rows into @id,@max
end
close cur_rows
set rowcount 0

自己还得出的办法：
select   *   from   user1     where   [id]   not   in   (select   top   1   [id]   from   user1   a   where   name=user1.name)   
  --删就这样写   
  delete   from   user1     where   [id]   not   in   (select   top   1   [id]   from   user1   a   where   name=user1.name)
或 delete from user where id not in ( select max(id) from user where name=user.name) 
delete [user] where id not in (select max(id) from [user] group by name having count(*) > 1)
max 或 min看具体情况而论。

其他方法：
----A:保留id最大的行,删除其它行   
  --方法1   
  delete   [user]   from   [user]   t     
  inner   join(select   name,max(id)   as   id   from   [user]   group   by   name)   a   
  on   t.name   =   a.name   and   t.id   <>   a.id   
  --方法2   
  delete   [user]   from   [user]   t   
  where     exists(select   *   from   [user]   where   name   =   t.name   and   id   >   t.id)   
    
  ----B:保留id最小的行,删除其它行   
  --方法1   
  delete   [user]   from   [user]   t     
  inner   join(select   name,min(id)   as   id   from   [user]   group   by   name)   a   
  on   t.name   =   a.name   and   t.id   <>   a.id   
  --方法2   
  delete   [user]   from   [user]   t   
  where     exists(select   *   from   [user]   where   name   =   t.name   and   id   <   t.id)   
    
  ----C:删除所有重复的name行,一行也不留   
  delete   [user]   from   [user]   t     
  inner   join     
  (select   id   from   [user]   a   where   exists(select   *   from   [user]   where   name   =   a.name   group   by   name   having   count(*)   >   1))   as   b   
  on   t.id   =   b.id

--------------------
方法一 
复制代码 代码如下:

declare @max integer,@id integer 
declare cur_rows cursor local for select 主字段,count(*) from 表名 group by 主字段 having count(*) > 1 
open cur_rows 
fetch cur_rows into @id,@max 
while @@fetch_status=0 
begin 
select @max = @max -1 
set rowcount @max 
delete from 表名 where 主字段 = @id 
fetch cur_rows into @id,@max 
end 
close cur_rows 
set rowcount 0 

方法二 
有两个意义上的重复记录，一是完全重复的记录，也即所有字段均重复的记录，二是部分关键字段重复的记录，比如Name字段重复，而其他字段不一定重复或都重复可以忽略。 
1、对于第一种重复，比较容易解决，使用 
复制代码 代码如下:

select distinct * from tableName 

就可以得到无重复记录的结果集。 
如果该表需要删除重复的记录（重复记录保留1条），可以按以下方法删除
复制代码 代码如下:

select distinct * into #Tmp from tableName 
drop table tableName 
select * into tableName from #Tmp 
drop table #Tmp 

发生这种重复的原因是表设计不周产生的，增加唯一索引列即可解决。 
2、这类重复问题通常要求保留重复记录中的第一条记录，操作方法如下 
假设有重复的字段为Name，Address，要求得到这两个字段唯一的结果集 
复制代码 代码如下:

select identity(int,1,1) as autoID, * into #Tmp from tableName 
select min(autoID) as autoID into #Tmp2 from #Tmp group by Name,autoID 
select * from #Tmp where autoID in(select autoID from #tmp2) 

最后一个select即得到了Name，Address不重复的结果集（但多了一个autoID字段，实际写时可以写在select子句中省去此列） 

前段时间写的如何删除sql数据库中重复记录是针对sql数据库的，最近发现有人需求access数据库删除重复记录的语句，发上来与大家分享。 
复制代码 代码如下:

delete from 表名 where 重复字段名 in (select 重复字段名 from 表名 group by 重复字段名 having count(重复字段名) > 1) and id not in (select min(id) from 表名 group by 重复字段名 having count(重复字段名 )>1) 

--------------
1.如果有ID字段，就是具有唯一性的字段  

delect   table   where   id   not   in   (     
 
select   max(id)   from   table   group   by   col1,col2,col3...     
)     
group   by   子句后跟的字段就是你用来判断重复的条件，如只有col1，那么只要col1字段内容相同即表示记录相同。  

2. 如果是判断所有字段也可以这样  

select   *   into   #aa   from   table   group   by   id1,id2,....     
delete   table       
insert   into   table       
select   *   from   #aa    
3. 没有ID的情况  

select   identity(int,1,1)   as   id,*   into   #temp   from   tabel     
delect   #   where   id   not   in   (     
select   max(id)   from   #   group   by   col1,col2,col3...)     
delect   table     
inset   into   table(...)     
select   .....   from   #temp    
4. col1+','+col2+','...col5 联合主键  

select   *   from     table   where   col1+','+col2+','...col5   in   (     
select   max(col1+','+col2+','...col5)   from   table       
where   having   count(*)>1     
group   by   col1,col2,col3,col4       
)    
group   by   子句后跟的字段就是你用来判断重复的条件，如只有col1，那么只要col1字段内容相同即表示记录相同。  

5. 

select   identity(int,1,1)   as   id,*   into   #temp   from   tabel     
select   *   from     #temp   where   id   in   (     
select   max(id)   from   #emp   where   having   count(*)>1   group   by   col1,col2,col3...)    
6.

select   distinct   *   into   #temp   from   tablename       
delete   tablename       
go     
insert   tablename   select   *   from   #temp   Sqlclub   
go     
drop   table   #temp  

-----------------------------------
1、使用GROUP BY...HAVING查询重复数据

--找出字段1重复的行
复制
SELECT  * FROM  表名 WHERE  字段1 IN (SELECT  字段1  FROM  表名  GROUP BY 字段1 
HAVING  COUNT(*) > 1)
--找出字段1,字段2均重复的行
SELECT  a.* FROM 表名 AS a LEFT OUTER JOIN
 (SELECT 字段1,字段2 FROM 表名 GROUP BY 字段1,字段2
HAVING (COUNT(*) > 1)) AS b ON a.字段1= b.字段1
WHERE (a.字段2 = b.字段2)
2、根据字段id(唯一)删除重复的行，只保留最大id或最小id行，下面示例只保留id最小行 

 

复制
DELETE FROM 表名 WHERE 

(id IN (SELECT a.id FROM 表名 a LEFT OUTER JOIN (SELECT 字段1, 字段2 FROM 表名  GROUP BY 字段1, 字段2 HAVING (COUNT(*) > 1)) AS b ON a.字段1= b.字段1 WHERE (a.字段2= b.字段2))) 
AND 
(id NOT IN(SELECT min(id) FROM 表名 GROUP BY 字段1, 字段2 HAVING (COUNT(*) > 1)))