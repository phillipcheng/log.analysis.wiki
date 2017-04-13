## HdfsCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/hdfscmd.png)

###  Purpose & Brief Description  
User can uses hdfscmd to operate the hdfs directory.  
The current version of the project supports delete, move, Chmod function.  
Special attention: when you use mv.to.exp , FROM_PATH is as a source file directory parameters have been into the program, and you can refer to #simple.
###  Input/Output  
####  Input  
null  
####  Output  
null  

###  Parameters Introduction  

####  Parameters for sg-process
1. rm.folders  
#Delete one or more hdfs directories, separated by ","    
2. mkdir.folders     
#Create one or more hdfs directories, separated by ","    
3. mv.from  
4. mv.to  
#Move the hdfs file from its original location to the specified location   

####  Parameters for mr/spark
1. hdfs.op  
#Hdfs operation type  
2. rm.parent  
#Whether to delete the parent directory   
3. chmod.permissions  
#chmod operation  
4. mv.to.exp  
#Move the hdfs file expression  
5. clean.mv.to.folder  
#Whether to delete the moved file  

###  Sample
"exe.type" : "mr",  
"hdfs.op":"rm",  
"rm.parent":"true",  
"chmod.permissions" : "777",  
"oozie.mv.to.exp" : "'/aaa/' + FROM_PATH.substring(FROM_PATH.indexOf('-r-'))",  
"spark.mv.to.exp" : "'/bbb/' + FROM_PATH.substring(FROM_PATH.indexOf('-part-'))",  
"clean.mv.to.folder" : "true",  
"cmd.class" : "etl.cmd.HdfsCmd"  


