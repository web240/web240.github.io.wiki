    create table #Data(name varchar(100),row varchar(100),reserved varchar(100),data varchar(100),index_size varchar(100),unused varchar(100)) 
 
    declare @name varchar(100) 
    declare cur cursor  for 
        select name from sysobjects where xtype='u' order by name 
    open cur 
    fetch next from cur into @name 
    while @@fetch_status=0 
    begin 
        insert into #data 
        exec sp_spaceused   @name 
        print @name 
     
        fetch next from cur into @name 
    end 
    close cur 
    deallocate cur 
     
    create table #DataNew(name varchar(100),row int,reserved int,data int,index_size int,unused int) 
     
    insert into #dataNew 
    select name,convert(int,row) as row,convert(int,replace(reserved,'KB','')) as reserved,convert(int,replace(data,'KB','')) as data,    convert(int,replace(index_size,'KB','')) as index_size,convert(int,replace(unused,'KB','')) as unused from #data  
     
    select * from #dataNew order by data desc    
    
    
    
    --主要原理： 
    exec sp_spaceused '表名' --取得表占用空間 
    exec sp_spaceused ''--數據庫所有空間 
    
#还有一个简单的办法
    
    SELECT   a.name, b.rows
    FROM      sysobjects AS a INNER JOIN
                     sysindexes AS b ON a.id = b.id
    WHERE   (a.type = 'u') AND (b.indid IN (0, 1))
    ORDER BY b.rows DESC

#query
    SELECT TOP 100 PERCENT --a.id, 
          CASE WHEN a.colorder = 1 THEN d.name ELSE '' END AS 表名, 
          CASE WHEN a.colorder = 1 THEN isnull(f.value, '') ELSE '' END AS 表说明, 
          a.colorder AS 字段序号, a.name AS 字段名, CASE WHEN COLUMNPROPERTY(a.id, 
          a.name, 'IsIdentity') = 1 THEN '√' ELSE '' END AS 标识, 
          CASE WHEN EXISTS
              (SELECT 1
             FROM dbo.sysindexes si INNER JOIN
                   dbo.sysindexkeys sik ON si.id = sik.id AND si.indid = sik.indid INNER JOIN
                   dbo.syscolumns sc ON sc.id = sik.id AND sc.colid = sik.colid INNER JOIN
                   dbo.sysobjects so ON so.name = si.name AND so.xtype = 'PK'
             WHERE sc.id = a.id AND sc.colid = a.colid) THEN '√' ELSE '' END AS 主键, 
          b.name AS 类型, a.length AS 长度, COLUMNPROPERTY(a.id, a.name, 'PRECISION') 
          AS 精度, ISNULL(COLUMNPROPERTY(a.id, a.name, 'Scale'), 0) AS 小数位数, 
          CASE WHEN a.isnullable = 1 THEN '√' ELSE '' END AS 允许空, ISNULL(e.text, '') 
          AS 默认值, ISNULL(g.[value], '') AS 字段说明, d.crdate AS 创建时间, 
          CASE WHEN a.colorder = 1 THEN d.refdate ELSE NULL END AS 更改时间
    FROM dbo.syscolumns a LEFT OUTER JOIN
          dbo.systypes b ON a.xtype = b.xusertype INNER JOIN
          dbo.sysobjects d ON a.id = d.id AND d.xtype = 'U' AND 
          d.status >= 0 LEFT OUTER JOIN
          dbo.syscomments e ON a.cdefault = e.id LEFT OUTER JOIN
    	  /*sysproperties R2 sys.extended_properties major_id minor_id*/
          sys.extended_properties g ON a.id = g.major_id AND a.colid = g.minor_id AND 
          g.name = 'MS_Description' LEFT OUTER JOIN
          sys.extended_properties f ON d.id = f.major_id AND f.minor_id = 0 AND 
          f.name = 'MS_Description'
    --where d.name = '表名'---查询固定表，如果所有，去掉where条件
    ORDER BY d.name, a.colorder
#解决2005以上版本sysproperties替换成sys.extended_properties的问题
    if exists (select 1 from sysobjects where name = 'sysproperties'and xtype = 'V')
    begin
        DROP VIEW sysproperties
    end
        GO
        CREATE VIEW sysproperties
    AS
     SELECT class AS id,Minor_id AS sMallid,* from sys.extended_properties