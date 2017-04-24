## Map To Csv Cmd
![Map To Csv Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/maptofile.png)

###  Purpose & Brief Description
This command converts the file in the key-value format to the CSV file. It can change the table structure by adding or deleting fields,It can also change the value format.

###  Input/Output
####  Input
the source file in the key-value format. <br>
For example:    
key1=v1,key2=2<br>
key1=v2,key2=3
####  Output
the destination csv file.<br>
For example:<br>
v1,2<br>
v2,3   

###  Parameters Introduction
#### table name mapping
User can map table name to a new name.

    Example 1:
```
tablename.mapping.exp=originTableName+\"_LOG\"
```
    map the table name to originName_LOG
#### mapping table name array 
define a array of mapping table name.

    Example 1:
```
tables=SPC_TOKENS_LOG SPC_IMS_PRIDS_LOG
```
    there are tow new talbe names:SPC_TOKENS_LOG(from SPC_TOKENS),SPC_IMS_PRIDS_LOG(SPC_IMS_PRIDS)
### getting table name from source file 
to get table name from source file according the key.

    Example 1:
```
table.key=Table
and source recored like this: Table=SPC_TOKENS,EventTimestamp=1489774196219,....
```
    it will get the table name: SPC_TOKENS
### schema file
a file defined the fields of csv file.

    Example 1:
```
this is part of the spc.schema: ("SPC_TOKENS_LOG" : [ "TABLE_NAME","EVENT_TIME", "SPC_MDN"]) 
```
    it shows that the the fields are TABLE_NAME,EVENT_TIME,SPC_MDN.
### define the default value 
define the default value when the field value is null.

    Example 1:
```
default.value=blank
```
    it will be "default" when the some file value is null. 
### chaging the format of value	
define the default value when the field value is null.

    Example 1:
```
SPC_TOKENS_LOG.setWhenExist=SPC_DATE:SPC_TIMESTAMP:"2012-01-01"
```
    it will set the value of SPC_DATE to "2012-01-01" and it should meet the condition: "table.equals(SPC_TOKENS)"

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