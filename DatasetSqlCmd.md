## DatasetSqlCmd

I will throw a typical (a bit complex) sample here to start explaining.

example 1.1   
    
    file.table.map=filename.substring(0\,filename.indexOf('.do'))
    schema.file = /etltest/aggr/cfg/multipleTableSchemas.txt

    idx.a=MyCore_.7-
    idx.b=MyCore1_.5;7-
    idx.c=MyCore_.1-4
    idx.d=MyCore1_.1-4

    sqls=select date_format(MyCore_.endTime\,'HH')\, date_format(MyCore_.endTime\,'yyyy-MM-dd')\, $c\, sum($b)\, sum($a)    
      from MyCore_\ full outer join MyCore1_ on date_format(MyCore1_.endTime\,'HH')==date_format(MyCore_.endTime\,'HH')     
      and date_format(MyCore1_.endTime\,'yyyy-MM-dd') == date_format(MyCore_.endTime\,'yyyy-MM-dd')     
      and MyCore_.duration=MyCore1_.duration and MyCore_.SubNetwork=MyCore1_.SubNetwork     
      and MyCore_.ManagedElement=MyCore1_.ManagedElement and MyCore_.Machine=MyCore1_.Machine     
      group by date_format(MyCore_.endTime\,'HH')\, date_format(MyCore_.endTime\,'yyyy-MM-dd')\, $c
    new.table=MyCoreMerge_

this command evolves from the CsvAggregateCmd, providing full sql capacity with following exceptions:   
1. the table name and field name (from logic schema) should be legal sql table and field name identifier, which make some char illegal, like '.'   
2. does not support udf which returns a list. this is supported by CsvAggregateCmd, like splitTimeRange example.   
3. beyond regular sql syntax, this is enhanced by idx expression, user can define the named index expression and later used in the sql, this command will expand it before executions, this simplifies the configuration and becomes mandatory when the schema is dynamic.(see the above example 1.1)   