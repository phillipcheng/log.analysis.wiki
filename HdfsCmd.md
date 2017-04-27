## HdfsCmd

###  Purpose & Brief Description  
User can uses hdfscmd to operate the hdfs directory.  
The current version of the project supports delete, move, Chmod function.  
Special attention: when you use mv.to.exp , FROM_PATH is as a source file directory parameters have been into the program, and you can refer to #simple.
###  Input/Output  
####  Input  
Directory   
####  Output  
null  

###  Parameters for sg-process  
### rm.folders
Delete one or more hdfs directories, separated by ",".

    Example 1:
```
rm.folders='/spc/dumpfile/rawinput/'+WFID,'/spc/dumpfile/truncate/'+WFID
```
    remove two folders for this conf. 
### mkdir.folders
Create one or more hdfs directories, separated by ",".  

    Example 1:
```
mkdir.folders='/abc/' + WFID, '/abcd/' + WFID
```
    mkdir two folders for this conf.     
### mv.from / mv.to
Move the hdfs file from its original location to the specified location.  

    Example 1:
```
mv.from='/abc/abc.txt'  
mv.to='/abcd/abc.txt'  
```
    mv /abc/abc.txt /abcd/abc.txt .  
###  Parameters for mr/spark  
###  hdfs.op
Hdfs operation type.

    Example 1:
```
hdfs.op=rm
```
    the value can be rm/mkdir/mv/chmod. 
### rm.parent
Whether to delete the parent directory.

    Example 1:
```
rm.parent=true
```
    parent directory will be remove.
### chmod.permissions
chmod operation.

    Example 1:
```
chmod.permissions=777
```
    chmod 777 input.
### mv.to.exp
Move the hdfs file expression.

    Example 1:
```
oozie.mv.to.exp='/aaa/' + FROM_PATH.substring(FROM_PATH.indexOf('-r-'))
spark.mv.to.exp='/bbb/' + FROM_PATH.substring(FROM_PATH.indexOf('-part-'))
```
     Move the file to the specified directory, the name of the new directory consists of the previous file path.
### clean.mv.to.folder
Whether to delete the moved file.

    Example 1:
```
clean.mv.to.folder=true
```
     Delete the moved directory file. 


###  Sample
exe.type=mr  
hdfs.op=rm  
rm.parent=true  
chmod.permissions=777  
oozie.mv.to.exp='/aaa/' + FROM_PATH.substring(FROM_PATH.indexOf('-r-')) 
spark.mv.to.exp='/bbb/' + FROM_PATH.substring(FROM_PATH.indexOf('-part-'))   
clean.mv.to.folder=true  
cmd.class=etl.cmd.HdfsCmd  