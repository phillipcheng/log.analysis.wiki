## SftpCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/sftpcmd.png)

###  Purpose & Brief Description
User can set the sftp host, user name, password and other configurations to get files from different hosts.   
Sftpcmd main features are as follows:
1. Filter unwanted files according to the configured filter rules.
2. According to the configuration of the "output.key", you can distinguish between different types of documents.
3. According to the configuration of "sftp.clean", whether the need for clean files.

###  Input/Output
####  Input
Source files from different hosts.    
```
For example:    
sftp.host=192.168.0.1, sftp.user=abc, sftp.pass=123, sftp.folder=/data/stat/pde/  (inputdir)     file1 
sftp.host=192.168.0.2, sftp.user=abc, sftp.pass=123, sftp.folder=/data/stat/pde/  (inputdir)     file2
```
####  Output
Files transfer to HDFS incoming folder path.   
```
For example:    
HDFS:/pde/stat/rawinput/(incoming.folder='/pde/stat/rawinput/' + WFID + '/')    file1,file2    
sftpout(path)  /pde/stat/rawinput/'WFID'/file1,file2    
```
###  Parameters Introduction
####  Sftp common configuration  
```
1. incoming.folder      
   #Upload to HDFS path  
2. sftp.host    
   #sftp host ip    
3. sftp.port   
   #sftp host port  defaultValue="22"  
4. sftp.user   
   #sftp user name    
5. sftp.pass   
   #sftp password   
6. sftp.folder   
   #sftp source data file directory   
7. sftp.getRetryTimes                                
   #sftp retry time  defaultValue="3".        
8. sftp.getRetryWait                                 
   #sftp retry wait  defaultValue="10000".        
9. sftp.connectRetryTimes                            
   #sftp connect retry time  defaultValue="3".      
10. sftp.connectRetryWait                             
   #sftp connect retry wait  defaultValue="15000". 
```
```
Example:    
```
```
incoming.folder='/pde/rawinput/' + WFID + '/'   
sftp.host=192.168.0.1  
sftp.user=abc   
sftp.port=22  
sftp.pass=123     
sftp.folder=/data/pde/raw/aj2/,/data/pde/raw/bbg/,/data/pde/raw/ch2/,/data/pde/raw/slk/
sftp.getRetryTimes=2   
sftp.connectRetryTimes=2     
sftp.getRetryWait=1000     
sftp.connectRetryWait=1000    
```
```
Configure sftp host ip,user name, password, port information.
Upload to HDFS path is /pde/rawinput/' + WFID + '/ (WFID is the workflow ID).
sftp source data file directory is /data/pde/raw/aj2/,/data/pde/raw/bbg/,/data/pde/raw/ch2/,/data/pde/raw/slk/
Set the sftp parameter ：getRetryTimes=2,connectRetryTimes=2,getRetryWait=1000,connectRetryWait=1000
```
####  sftp.folder.recursive
```
sftp.folder.recursive    
   #Whether to recursively find sftp source data file directory, defaultValue=false.
```
```
Example:    
```
```
sftp.folder.recursive=true
```
```
The configuration is equal to true recursion to the subdirectory to find the source data directory.
```
####  file.filter
```  
file.filter      
   #Set up file filtering rules.   
```
```
Example:    
```
```
file.filter='*'
```
```
Configure the sftp filtering rule is '*', all files.
```
####  sftp.clean
```     
sftp.clean                                        
   #Whether to clean the source directory,if it is true,clean after sftp end.   
```
```
Example:    
```
```
sftp.clean=true
```
```
When configured as true, the source file is cleared after the source file is upload.
```    
####  file.limit  
```                                      
   #sftp file limit  defaultValue is 0.  
```
```
Example:    
```
```
file.limit=1
```
```
Sftp only takes one file.
```        
####  delete.only   
```                                    
   #delete source files without tranfer them.         
```
```
Example:    
```
```
delete.only=true
```
```
If set delete.only is true,delete source files without tranfer them.
``` 

####  sftp.names.only  
```                                 
   #when only return name, then the file can't be cleaned since someone is going to get this later and remove it by himself.        
```
```
Example:    
```
```
sftp.names.only=true
```
```
If set sftp.names.only is true,the file can't be cleaned since someone is going to get this later and remove it by himself.
``` 
####  output.key 
```                                       
   #the group name/output key of the files. Set the sftp input key value to distinguish between different data sources,  defaultValue="default".    
```
```
Example:    
```
```
output.key=cpu
```
```
Set the output key value is cpu,used to distinguish between other files.
``` 
####  from.local   
```                                     
   #copy to hdfs from local folder, for windows based testing, hard to setup sftp server, defaultValue="false".   
```
```
Example:    
```
```
from.local=true
```
```
If set from.local is true,copy files to hdfs from local folder.
``` 
####  merge.mode   
```                                     
   #If the configuration is concat, go to merge small files, defaultValue="none".   
```
```
Example:    
```
```
merge.mode=concat
```
```
If the configuration is concat, go to merge small files.
``` 
###  Sample 1   
```
incoming.folder='/pde/rawinput/' + WFID + '/'   
sftp.host=192.168.0.1  
sftp.user=abc  
sftp.port=22  
sftp.pass=123  
sftp.folder=/data/pde/raw/aj2/,/data/pde/raw/bbg/,/data/pde/raw/ch2/,/data/pde/raw/slk/  
sftp.getRetryTimes=2  
sftp.connectRetryTimes=2  
sftp.getRetryWait=1000  
sftp.connectRetryWait=1000  
```  
```  
The function of this configuration is from the remote host four different files inside the directory(/data/pde/raw/aj2/,/data/pde/raw/bbg/,/data/pde/raw/ch2/,/data/pde/raw/slk/) to take the data file to the server HDFS path ('/pde/rawinput/' + WFID + '/')      
```

###  Sample 2  
```
sftp.host=192.168.0.1, sftp.user=abc, sftp.pass=123,incoming.folder='/spc/metrics/cpurawinput/' + WFID + '/',sftp.folder=/data/spc/metricsfile/cpu_metrics/, output.key=cpu    
sftp.host=192.168.0.1, sftp.user=abc, sftp.pass=123,incoming.folder='/spc/metrics/diskrawinput/' + WFID + '/',sftp.folder=/data/spc/metricsfile/disk_device_metrics/, output.key=disk   
sftp.host=192.168.0.1, sftp.user=abc, sftp.pass=123,incoming.folder='/spc/metrics/memoryrawinput/' + WFID + '/',sftp.folder=/data/spc/metricsfile/memory_metrics/, output.key=memory   
sftp.host=192.168.0.1, sftp.user=abc, sftp.pass=123,incoming.folder='/spc/metrics/processrawinput/' + WFID + '/',sftp.folder=/data/spc/metricsfile/process_metrics/, output.key=process   
sftp.host=192.168.0.1, sftp.user=abc, sftp.pass=123,incoming.folder='/spc/metrics/networkrawinput/' + WFID + '/',sftp.folder=/data/spc/metricsfile/network_metrics/, output.key=network   
```
Set output.key to a different value for distinguishing between different data sources
```
output.key=cpu  
output.key=disk  
output.key=memory   
output.key=process    
output.key=network      
```
```
The function of this configuration is according to the configuration of the output.key, 5 different file classification storage. 
```  
