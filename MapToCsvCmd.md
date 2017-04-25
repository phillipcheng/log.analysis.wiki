## Map To Csv Cmd
![Map To Csv Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/maptofile.png)

###  Purpose & Brief Description
This command converts the file in the key-value format to the CSV file. It can change the table structure by adding or deleting fields,It can also change the value format.

###  Input/Output
####  Input
The source file in the key-value format. <br>
For example:    
key1=v1,key2=2<br>
key1=v2,key2=3
####  Output
The destination csv file.<br>
For example:<br>
v1,2<br>
v2,3   

###  Parameters Introduction
    NOTE：This is the source file for all of the following examples
    Table=SPC_TOKENS,EventTimestamp=1489774196219,SPC_MDN=9728375612
    Table=SPC_METOKEN,EventTimestamp=1489774196277,SPC_MDN=9728372321
####  Filter Records
Get the records we need from the source file by adding the following parameters

    Example-1:
```
table.key=Table
tablename.mapping.exp=originTableName+\"_LOG\"
tables=SPC_TOKENS_LOG SPC_IMS_PRIDS_LOG
```
    "table.key" specifies which field to filter,here the field is "Table"
    "tablename.mapping.exp" maps the specified field value to value+\"_LOG\".
    "tables" means only process the selected table.
    It filter the records whose "Table" field value equal "SPC_TOKENS" or "SPC_IMS_PRIDS"
    Accroding to the source file, the result is below:
    Table=SPC_TOKENS,EVENT_TIME=1489774196219,SPC_MDN=9728375612
#### The fields of csv file
Schema file defines the fields of csv file.And we can also define the default value.

    Example-spc.schema and default value:
```
("SPC_TOKENS_LOG" : [ "TABLE_NAME","EVENT_TIME", "SPC_MDN","CONTENT"]) 
default.value=blank
```
    "spc.schema" file defines the fields of csv file: TABLE_NAME,EVENT_TIME,SPC_MDN,CONTENT.
    "default.value" defines that the default vault is "blank" when the the filed value is null. 
    Accroding to the source file, the result is below:
    TABLE_NAME, EVENT_TIME,    SPC_MDN,    CONTENT
    SPC_TOKENS, 1489774196219, 9728375612, blank
#### Chaging the format of value	
Format the value of csv.

    Example-1:
```
SPC_TOKENS_LOG.setWhenExist=SPC_DATE:SPC_MDN:"2012-01-01"
```
    It will set the value of SPC_DATE to "2012-01-01" if the record have the field "SPC_MDN"
    Accroding to the source file, the result is below:
    TABLE_NAME, EVENT_TIME,    SPC_MDN,    CONTENT
    SPC_TOKENS, 1489774196219, 2012-01-01, blank

###  Sample-all configuration  
####  conf.properties
tables=SPC_TOKENS_LOG<br>
table.key=Table<br>
default.value=blank<br>
tablename.mapping.exp=originTableName+\"_LOG\"<br>
SPC_TOKENS_LOG.setWhenExist=SPC_DATE:SPC_MDN:"2012-01-01"<br>
####  spc.schema
("SPC_TOKENS_LOG" : [ "TABLE_NAME","EVENT_TIME", "SPC_MDN","CONTENT"]) 
