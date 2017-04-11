## SftpCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/sftpcmd.png)

###  Purpose & Brief Description
User can set the sftp host, user name, password and other configurations to get files from different hosts.

###  Input/Output
####  Input
Source files from different hosts.
####  Output
Files transfer to HDFS incoming folder path.

###  Parameters Introduction
incoming.folder                                  //Upload to HDFS path    
sftp.host                                        //sftp host ip     
sftp.port                                        //sftp host port  defaultValue="22"    
sftp.user                                        //sftp user name    
sftp.pass                                        //sftp password   
sftp.folder                                      //Source data file directory   
sftp.folder.recursive                            //  
file.filter                                      //  
sftp.getRetryTimes                               //defaultValue="3"    
sftp.getRetryWait                                //defaultValue="10000"    
sftp.connectRetryTimes                           //defaultValue="3"  
sftp.connectRetryWait                            //defaultValue="15000"  
sftp.clean                                       //     
delete.only                                      //    
file.limit                                       //    
sftp.names.only                                  //    
output.key                                       //defaultValue="default"
from.local                                       //defaultValue="false"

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
