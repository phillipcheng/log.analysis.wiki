## CSV Aggregate Cmd
![Csv Aggregate Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/csvaggregate.png)

###  Purpose & Brief Description
According to the cmd configuration, divided into three cases to deal with data:     
1.if use aggr op like count, sum, avg, max, min, at least it will generate one row.    
2.if the aggr op as above is not used, and there is no records also, it will generte zero row.     
3.if the aggr op is used, and "keep" aggr op also used, it will generate same number of rows as input csvRecords with each same fill same same aggred value.     

###  Input/Output

####  Input

Various data files that need to be processed.    
For example:   
filename is f1,data are as follows:    
lcp-1,0,5,5,0   
lcp-1,0,5,5,0  
lcp-2,0,5,5,0   
The configuration is aggr.op "sum|1-",groupby.key "0", old.table "f1", new.table "f1_aggr"   
####  Output
CsvAggregateCmd  processed files.  
For example:  
output filename  f1_aggr:    
lcp-1,0,10,10,0    
lcp-2,0,5,5,0  

###  Parameters Introduction
1. input.endwithcomma   
defaultvalue=false  If the end of the data is "," as the end, you need to set it to true.      
2. aggr.op      
Set the fields that require aggregate operations.      
3. aggr.groupkey       
Set the “group by” key field.     
4. aggr.groupkey.exp       
Set the “group by” key expression.     
5. aggr.groupkey.exp.type        
Set the “group by” key expression type.    
6. old.table      
the old table name before aggregate.    
7. new.table     
the new table name after aggregate.    
8. join.type      
Set the join type.  
9. groupkey.output.flag    
set the “group by” key output flag.  


###  Sample
vars=ftmap     
ftmap = var groupFunClass = Java.type('etl.util.GroupFun'); groupFunClass.getMap('smsc_file_table_mapping.properties'\,'filename'\,'tablename')     
old.table=MMDS_SMS_Gen_Op;MMDS_Msg_Delvrd_Hist;MMDS_IS41_Stats;MMDS_GSM_IMS_Stats;MMDS_Data_Stats;MMDS_MSGQ_Ins_and_Read;MMDS_MSGQ_Update_Del;MMDS_SMS_Prepaid_Status;MMDS_Prepaid_Failures;MMDS_PPD_Diam_Failures;MMDS_MME_Stats;SDRS_MO_Status_DPP;SDRS_GSM_Received;SDRS_Validate_Msg_Status;SDRS_Filter_List_Status;SDRS_SMS_Prepaid_Status;SDRS_Prepaid_Failures;SDRS_PPD_Diam_Failures;SDRS_SMS_Gen_Op;SDRS_IMS_MO;SDRS_Msg_Delvrd_Hist;SDRS_Msg_Not_Delvrd_Hist;SDRS_External_Database;SDRS_SDRS_Misc;SDRS_MME_Received;PORT_T_Comm_Status;PORT_Octel_Comm_Status;PORT_SMPP_Msg_Status;PORT_SMPPQ_Stats;STAR_SMPP_Msg_Status;MCNT_MCNT_Stats;MCNT_DupDB_Stats;MCNT_FinalDispDB_Stats     
new.table=SPA_merge     
aggr.groupkey.exp.type=int,date     
aggr.groupkey.exp.name=schedTimeHour,schedTimeDay     
aggr.groupkey.exp=var groupFunUtil = Java.type('etl.util.GroupFun'); groupFunUtil.hourEpoch(fields[1])     
aggr.groupkey.exp=var groupFunUtil = Java.type('etl.util.GroupFun'); groupFunUtil.dayEpoch(fields[1])     
aggr.groupkey=0;4     
aggr.op=sum|5-     
schema.file = /mtccore-VVERSIONN/smsc/lib/smsc.schema     
db.prefix=SMSC     
create.sql='/mtccore/schemahistory/smsc.createtables.' + WFID     
file.table.map= filename.substring(0\,filename.indexOf('-r-'))   
