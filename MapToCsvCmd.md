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
###  Filter Records
Get the records we need from the source file by adding the following parameters
```
  table.key=Table<br>
  tablename.mapping.exp=originTableName+\"_LOG\"<br>
  tables=SPC_TOKENS_LOG SPC_IMS_PRIDS_LOG<br>
```
"table.key" specifies which field to filter, we get the value of "Table" field as originTableName<br>
"tablename.mapping.exp" maps the value "originTableName" to a new name. Here originTableName is mapped to originTableName+\"_LOG\"<br>
"tables" shows the filter condition to filter the records we need. Here it filters the records meeting the the condition the value of "Table" equals SPC_TOKENS SPC_IMS_PRIDS.<br>
#### Schema file
a file defined the fields of csv file.

    Example 1:
```
part of the spc.schema: ("SPC_TOKENS_LOG" : [ "TABLE_NAME","EVENT_TIME", "SPC_MDN"]) 
```
    it defines the fields of csv file: TABLE_NAME,EVENT_TIME,SPC_MDN.
#### define the default value 
define the default value when the field value is null.

    Example 1:
```
default.value=blank
```
    it will be "default" when the the filed value is null. 
#### chaging the format of value	
format the value of csv.

    Example 1:
```
SPC_TOKENS_LOG.setWhenExist=SPC_DATE:SPC_TIMESTAMP:"2012-01-01"
```
    it will set the value of SPC_DATE to "2012-01-01" if the record meets the condition: "table.equals(SPC_TOKENS)"
###  Sample 1   
tables=SPC_TOKENS_LOG
table.key=Table
default.value=blank
table.wildcard=_LOG
tablename.mapping.exp=originTableName+\"_LOG\"
table.common.setWhenExist=EVENT_TIMESTAMP:EventTimestamp:groupfun.convertTimeStampToString(record.EventTimestamp\,'YYYY-MM-dd HH:mm:ss'\,'GMT')

this converts the SPC_TOKENS records to csv file. it's default value is blank and it formats the EVENT_TIMESTAMP.