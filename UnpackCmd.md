## UnpackCmd
![](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/unpackcmd.png)

###  Purpose & Brief Description
User can uses UnpackCmd to decompress the package.   
Provide input and output files.  
Supports sequence file format output. 

###  Input/Output
####  Input
Zip, jar, gz and other compressed files.
####  Output
Compress all the files in the file, if the seq conf set, then output seq file.

###  Parameters Introduction  
1. input.file.filter  
#input the file filter configuration  
2. output.file.filter    
#output the file filter configuration  
3. output.file.format  
#Output file seq format output  

###  Sample
input.file.filter='*.zip *.jar *.tar.gz'  
output.file.filter='*.csv *.txt'   
output.file.format=sequence  

### Sample test
<table border="1">
<tr>
<td>properties config</td>
<td>input.file.filter='*.zip *.jar *.tar.gz' <br/>
output.file.filter='*.csv *.txt' </td>
<td>input.file.filter='*.zip *.jar *.tar.gz' <br/>  
output.file.filter='*.csv *.txt'  <br/> 
output.file.format=sequence  </td>
</tr>
<tr>
<td>input file </td>
<td>output file</td>
<td>output file</td>
</tr>
<tr>
<td>20160409_BB1.zip 
Included files: <br/>
test.txt <br/> 
1.csv <br/> 
1.sh <br/> 
1.dat</td> <br/> 
<td>test.txt <br/> 
1.csv</td>
<td>20160409_BB1.seq</td>
</tr>
</table>