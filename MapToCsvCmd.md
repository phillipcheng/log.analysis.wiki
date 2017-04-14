## Map To Csv Cmd
![Map To Csv Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/maptofile.png)

###  Purpose & Brief Description
This command converts the file in the key-value format to the CSV file. It can change the table schema by adding or deleting fields,It can also change the value format.

###  Input/Output
####  Input
the source file in the key-value format. <br>
For example:    
key1=test1,key2=2<br>
key1=test2,key2=3
####  Output
the destination csv file.<br>
For example:<br>
test1,2<br>
test2,3   

###  Parameters Introduction
1. tables      
   #A set of table structure names 
2. table.key    
   #a key to get table name  
3. set  
   #An expression that all fields need to perform 
4. setWhenExist  
   #An expression performed in some cases   
5. default.value   
   #the default value when no matched field 
6. tablename.mapping.exp   
   #An expression to get map table name  

###  Sample 1   
tables=SPC_TOKENS_LOG
table.key=Table
default.value=blank
table.wildcard=_LOG
tablename.mapping.exp=originTableName+\"_LOG\"
table.common.setWhenExist=EVENT_TIMESTAMP:EventTimestamp:groupfun.convertTimeStampToString(record.EventTimestamp\,'YYYY-MM-dd HH:mm:ss'\,'GMT')
table.common.setWhenExist=EVENT_DATE:EventTimestamp:groupfun.convertTimeStampToString(record.EventTimestamp\,'YYYY-MM-dd'\,'GMT')
table.common.setWhenExist=EVENT_TIME:EventTimestamp:groupfun.convertTimeStampToString(record.EventTimestamp\,'HH:mm:ss'\,'GMT')
table.common.setWhenExist=TABLE_NAME:Table:record.Table
table.common.setWhenExist=OPERATION:Operation:record.Operation
SPC_TOKENS_LOG.setWhenExist=SPC_FULLAUTHTIMESTAMP:SPC_FULLAUTHTIMESTAMP:groupfun.convertTimeStampToString(record.SPC_FULLAUTHTIMESTAMP\,'YYYY-MM-dd HH:mm:ss'\,'GMT')

The function of this configuration is generation a csv file. The file's schema is SPC_TOKENS_LOG and some fields format are as below:<br>
EVENT_TIMESTAMP           		'YYYY-MM-dd HH:mm:ss'<br>
EVENT_DATE       			'YYYY-MM-dd' <br>
EVENT_TIME       			'HH:mm:ss'<br>
SPC_FULLAUTHTIMESTAMP        	        'YYYY-MM-dd HH:mm:ss'