## SftpCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/Sftpcmd.png)

###  Purpose & Brief Description
User can set the sftp host, user name, password and other configurations to get files from different hosts.

###  Input/Output
####  Input
Source files from different hosts.
####  Output
Files transfer to HDFS incoming folder path.

###  Parameters Introduction
1. incoming.folder                                   
      Upload to HDFS path        
2. sftp.host                                         
      sftp host ip         
3.sftp.port                                          
      sftp host port  defaultValue="22"        
4.sftp.user                                         
      sftp user name        
5.sftp.pass                                         
      sftp password       
6.sftp.folder                                       
#sftp source data file directory       
sftp.folder.recursive                             
#Whether to recursively find sftp source data file directory, defaultValue=false     
file.filter                                       
#Set up file filtering rules      
sftp.getRetryTimes                                
#sftp retry time  defaultValue="3"        
sftp.getRetryWait                                 
#sftp retry wait  defaultValue="10000"        
sftp.connectRetryTimes                            
#sftp connect retry time  defaultValue="3"      
sftp.connectRetryWait                             
#sftp connect retry wait  defaultValue="15000"      
sftp.clean                                        
#Whether to clean the source directory,if it is true,clean after sftp end       
file.limit                                        
#sftp file limit  defaultValue is 0          
delete.only                                       
#delete source files without tranfer them         
sftp.names.only                                   
#when only return name, then the file can't be cleaned since someone is going to get this later and remove it by himself        
output.key                                        
#the group name/output key of the files. Set the sftp input key value to distinguish between different data sources  defaultValue="default"    
from.local                                        
#copy to hdfs from local folder, for windows based testing, hard to setup sftp server   defaultValue="false"   

###  Sample
incoming.folder='/pde/rawinput/' + WFID + '/'   
sftp.host=192.85.247.104  
sftp.user=dbadmin  
sftp.port=22  
sftp.pass=password  
sftp.folder=/data/pde/raw/aj2/,/data/pde/raw/bbg/,/data/pde/raw/ch2/,/data/pde/raw/slk/  
sftp.getRetryTimes=2  
sftp.connectRetryTimes=2  
sftp.getRetryWait=1000  
sftp.connectRetryWait=1000  
sftp.names.only=true  
