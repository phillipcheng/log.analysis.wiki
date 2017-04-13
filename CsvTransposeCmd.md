## CSV Transpose Cmd
![Csv Transpose Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/csvtranspose.png)

###  Purpose & Brief Description

According to the configuration of csvtransposecmd, the input data file transpose column processing.

###  Input/Output

####  Input

Requires transpose column to process the data file.   
For example:   
filename is f1,data are as follows:   
lcp-1,0,5,5,0   
lcp-1,0,5,5,0  
lcp-2,0,5,5,0    
The configuration is aggr.op "sum|1-",groupby.key "0", old.table "f1", new.table "f1_aggr"       
####  Output

CsvTransposeCmd processed files.    
For example:   
output filename f1_aggr:   
lcp-1,0,10,10,0   
lcp-2,0,5,5,0    

###  Parameters Introduction
1. originTableName    
Store the origin configured table name or splited table name.  
2. fieldName   
the table.field's name in logic schema.   
3. group.fields    
Group of columns output.       
4. column.name.fields && column.value.fields   
column.name.fields  & column.name.fields appear in pair to indicate which column's value need to transfer to column name and which column's value need to be filled into the new column.     
5. table.name    
Used only when split.table.fields is not used, to specify the output result table schema.  
6. split.table.fields    
Use specified fields as table name, it must be subset of group.fields.  
7. table.name.mapping.exp    
according to it, mapping schema table name, to table.name.  
8. field.name.mapping.exp   
according to it, mapping schema field name, to column.name.  
9. table.field.transpose.start.index    
To indicate since where position of the table to start the transpose work. E.g.   
10. output.filename.exp     
used to output the result into different files, if not configuration, all expose into single file.  

###  Sample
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
