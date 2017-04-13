## SendLogCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/sendlogcmd.png)

###  Purpose & Brief Description
Send the current job information log to the specified kafka topic.  
Send Log contains current time, workflowName, workflowId and oozie action name.

###  Input/Output
####  Input
null
####  Output
null

###  Parameters Introduction
null

### json Sample

"@class" : "action",  
"name" : "logTraceFilter",  
"cmd.class" : "etl.cmd.SendLogCmd",  
"exe.type" : "java"  
