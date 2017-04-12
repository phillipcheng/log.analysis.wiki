## HdfsCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/hdfscmd.png)

###  Purpose & Brief Description  
User can uses hdfscmd to operate the hdfs directory.  

###  Input/Output  
####  Input  
null  
####  Output  
null  

###  Parameters Introduction  

####  Parameters for sg-process
rm.folders  
#Delete one or more hdfs directories, separated by ","    
mkdir.folders     
#Create one or more hdfs directories, separated by ","    
mv.from  
mv.to  
#Move the hdfs file from its original location to the specified location   

####  Parameters for mr/spark
hdfs.op  
#Hdfs operation type  
rm.parent  
#Whether to delete the parent directory   
chmod.permissions  
#chmod operation  
mv.to.exp  
#Move the hdfs file expression  
clean.mv.to.folder  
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


