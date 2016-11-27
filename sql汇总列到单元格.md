select 编号,
       名称=(select ''+名称 from tb where 编号=a.编号 for xml path(''))
from tb a group by 编号
  
USE TEMPDB
GO
IF OBJECT_ID('TB') IS NOT NULL DROP TABLE TB
GO
CREATE TABLE TB(
ID INT 
,VAL VARCHAR(50)
)
INSERT INTO TB
SELECT 111,'我们大家' UNION ALL
SELECT 111,'今天在这里' UNION ALL
SELECT 111,'开会了' UNION ALL
SELECT 222,'首先向' UNION ALL
SELECT 222,'来宾问好'
GO
SELECT 
ID
,(SELECT ''+VAL FROM TB T2 WHERE T2.ID=T1.ID FOR XML PATH(''))
FROM TB T1
GROUP BY ID
/*
111	我们大家今天在这里开会了
222	首先向来宾问好
*/
  
合并列值 
--*******************************************************************************************
表结构，数据如下： 
id    value 
----- ------ 
1    aa 
1    bb 
2    aaa 
2    bbb 
2    ccc 需要得到结果： 
id    values 
------ ----------- 
1      aa,bb 
2      aaa,bbb,ccc 
即：group by id, 求 value 的和（字符串相加） 1. 旧的解决方法(在sql server 2000中只能用函数解决。) 
--=============================================================================
create table tb(id int, value varchar(10)) 
insert into tb values(1, 'aa') 
insert into tb values(1, 'bb') 
insert into tb values(2, 'aaa') 
insert into tb values(2, 'bbb') 
insert into tb values(2, 'ccc') 
go 
--1. 创建处理函数 
CREATE FUNCTION dbo.f_strUnite(@id int) 
RETURNS varchar(8000) 
AS 
BEGIN 
    DECLARE @str varchar(8000) 
    SET @str = '' 
    SELECT @str = @str + ',' + value FROM tb WHERE id=@id 
    RETURN STUFF(@str, 1, 1, '') 
END 
GO 
-- 调用函数 
SELECt id, value = dbo.f_strUnite(id) FROM tb GROUP BY id 
drop table tb 
drop function dbo.f_strUnite 
go
/* 
id          value      
----------- ----------- 
1          aa,bb 
2          aaa,bbb,ccc 
（所影响的行数为 2 行） 
*/ 
--===================================================================================
2. 新的解决方法(在sql server 2005中用OUTER APPLY等解决。) 
create table tb(id int, value varchar(10)) 
insert into tb values(1, 'aa') 
insert into tb values(1, 'bb') 
insert into tb values(2, 'aaa') 
insert into tb values(2, 'bbb') 
insert into tb values(2, 'ccc') 
go 
-- 查询处理 
SELECT * FROM(SELECT DISTINCT id FROM tb)A OUTER APPLY( 
        SELECT [values]= STUFF(REPLACE(REPLACE( 
            ( 
                SELECT value FROM tb N 
                WHERE id = A.id 
                FOR XML AUTO 
            ), ' <N value="', ','), '"/>', ''), 1, 1, '') 
)N 
drop table tb /* 
id          values 
----------- ----------- 
1          aa,bb 
2          aaa,bbb,ccc (2 行受影响) 
*/ --SQL2005中的方法2 
create table tb(id int, value varchar(10)) 
insert into tb values(1, 'aa') 
insert into tb values(1, 'bb') 
insert into tb values(2, 'aaa') 
insert into tb values(2, 'bbb') 
insert into tb values(2, 'ccc') 
go select id, [values]=stuff((select ','+[value] from tb t where id=tb.id for xml path('')), 1, 1, '') 
from tb 
group by id /* 
id          values 
----------- -------------------- 
1          aa,bb 
2          aaa,bbb,ccc (2 row(s) affected) */ drop table tb 
  

if object_id('tb') is not null
   drop table tb
go
create table tb
(
 编号 varchar(10),
 名称  varchar(20)
)
go
insert into tb
select '111','我们大家' union all
select '111','今天在这里' union all
select '111','开会了' union all
select '222','首先向' union all
select '222','来宾问好'
go
select 编号,(select ''+名称 from tb where 编号=a.编号 for xml path('')) from tb a group by 编号
/*
编号         
---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
111        我们大家今天在这里开会了
222        首先向来宾问好(2 行受影响)*/
  