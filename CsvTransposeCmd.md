## CSV Transpose Cmd
![Csv Transpose Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/csvtranspose.png)

###  Purpose & Brief Description

According to the configuration of csvtransposecmd, the input data file transpose column processing.  
CsvTransposeCmd main features are as follows:    
1.Set the parameters column.name.fields  & column.name.fields, appear in pair to indicate which column's value need to transfer to column name and which column's value need to be filled into the new column.    

###  Input/Output

####  Input

Requires transpose column to process the data file.  
``` 
For example:   
filename is f1,data are as follows:   
lcp-1,1,A  
lcp-1,2,B   
lcp-1,3,C     
```
The configuration is column.name.fields "2",column.value.fields "1",group.fields "0".           
####  Output
CsvTransposeCmd processed files.  
```  
For example:   
output filename f1_transpose:   
lcp-1,1,2,3        
The fields of the file: server, A ,B ,C     
```
###  Parameters Introduction
####  Field Configuration
```
1.group.fields    
Group of columns output.After transposition,according to group.fields to do groupby.
2. column.name.fields & column.value.fields   
column.name.fields  & column.name.fields appear in pair to indicate which column's value need to transfer to column name and which column's value need to be filled into the new column. 
```
```
Example:    
```
```
group.fields=0-2;4
column.name.fields=3
column.value.fields=5
```
```
group.fields=0-2;4       columns 1-3 and column 5 as group fields,    
column.name.fields=3     column 4 as transfer column name      
column.value.fields=5    column 6 as transfer column value      
The data is transposed according to the above configuration.
```
####  Table  Configuration
```
1. table.name.mapping.exp    
According to the contents of the expression, to get the schema table name.   
2. field.name.mapping.exp   
According to the contents of the expression, to get the schema field name. 
```
```
Example:    
```
```
table.name.mapping.exp="STAT_GROUP_"+originTableName
field.name.mapping.exp=fieldName.split("_")[1]
```
```
Set the table name mapping expression is "STAT_GROUP_"+originTableName.String "STAT_GROUP_" + originTableName is the schema table name.    
Set the field name mapping expression is fieldName.split("_")[1].And  it is the schema field name.    
```
####  split.table.fields
```
split.table.fields    
Use specified fields as table name, it must be subset of group.fields. 
```
```
Example:    
```
```
split.table.fields=2
```
```
Set split.table.fields is the third field,the field as table name.
```
####  table.field.transpose.start.index
```
table.field.transpose.start.index   
To indicate since where position of the table to start the transpose work. 
```
```
Example:    
```
```
table.field.transpose.start.index=3 
```
```
Set table.field.transpose.start.index is the fourth field,the fourth field of the table to start the transpose work.
```
####  output.filename.exp
```
output.filename.exp  
used to output the result into different files, if not configuration, all expose into single file. 
```
```
Example:    
```
```
output.filename.exp=originTableName+"_"+filename.substring(filename.lastIndexOf("_")+1\)
```
```
Set output filename expression is originTableName+"_"+filename.substring(filename.lastIndexOf("_")+1\).
```

###  Sample
```
schema.file=/pde-VVERSIONN/statfile/lib/stat.schema     
skip.header=true     
with.trailing.delimiter=false     
group.fields=0-2;4     
column.name.fields=3     
column.value.fields=5     
split.table.fields=2     
table.name.mapping.exp="STAT_GROUP_"+originTableName     
field.name.mapping.exp=fieldName.split("_")[1]     
table.field.transpose.start.index=3     
output.filename.exp=originTableName+"_"+filename.substring(filename.lastIndexOf("_")+1\)     
output.type=multiple  
```
```
The function of this configuration is   
group.fields=0-2;4       columns 1-3 and 5 as group fields,    
column.name.fields=3     column 4 as transfer column name      
column.value.fields=5    column 6 as transfer column value      
The data is transposed according to the above configuration.                    
```
