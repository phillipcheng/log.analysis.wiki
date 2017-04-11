## UnpackCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/unpackcmd.png)

###  Purpose & Brief Description
User can uses UnpackCmd to decompress the package.

###  Input/Output
####  Input
Zip, jar, gz and other compressed files.
####  Output
Compress all the files in the file, if the seq conf set, then output seq file.

###  Parameters Introduction  
input.file.filter  
#input the file filter configuration  
output.file.filter    
#output the file filter configuration  
output.file.format  
#Output file seq format output  

###  Sample
input.file.filter='*.zip *.jar *.tar.gz'  
output.file.filter='*.csv *.txt'   
output.file.format=sequence  
