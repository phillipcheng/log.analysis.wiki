## Xml To Csv Cmd
![Map To Csv Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/maptofile.png)

###  Purpose & Brief Description
这个命令根据配置会从xml文件生成多个csv文件
This command generates multiple csv files from the xml file according to the configuration

###  Input/Output
####  Input
Xml files. 
```
For example:    
<?xml version="1.0" encoding="UTF-8"?>
<MALSTransLog version="16.5.1.003">
	<Trans>
		<TransId>LE1F1470226235128038</TransId>
		<BeginTime>2017-02-26T23:51:28.995Z</BeginTime>
		<LRR time="2017-02-26T23:51:29.003Z" dir="uplink">
			<version>1</version>
			<flags>192</flags>
			<code>8388621</code>
			<UserNameAvp>311480183377679</UserNameAvp>
			<MSISDNAvp>16173590725</MSISDNAvp>
			<IMEIAvp>35438506976626</IMEIAvp>
			<ECGIAvp>13018402A56403</ECGIAvp>
		</LRR>
		<Misc>
			<ACA>IGNORE</ACA>
			<SuplPush>
				<IPAddress addrType="ipv6">2600:1005:101:5b74:d:c7f3:b454:d231</IPAddress>
			</SuplPush>
		</Misc>
		.......
		<EndTime>2017-02-26T23:51:52.039Z</EndTime>
	</Trans>
</MALSTransLog>
```
####  Output
The destination csv file.
```
For example:
TransId,               BeginTime,               code,    MSISDNAvp,	  addrType<br>
LE1F1470226235128038, 2017-02-26T23:51:28.995Z, 8388621, 16173590725, ipv6
```
###  Extract data by xpath and parameters Introduction
    We can configure multiple or single output files, and we can configure the field range of each file through xpath
####  The name of csv file Configuration
```
1. tables    
the definition of Csv file name  
```
```
Example:    
```
```
tables=LRR,Misc 
```
```
Set the out csv files are LRR,Misc .  
```

#### The fields of csv file Configuration
```
1.common.node.associate
set the public fields of multiple tables
2.tablename.node.associate
set the particular fields of a table
```
```
Example:    
```
```
common.node.associate=/MALSTransLog/Trans/TransId
common.node.associate=/MALSTransLog/Trans/BeginTime
LRR.node.associate=/MALSTransLog/Trans/LRR/code
LRR.node.associate=/MALSTransLog/Trans/LRR/MSISDNAvp
Misc.node.associate=/MALSTransLog/Trans/Misc/SuplPush/ACA
Misc.node.associate=/MALSTransLog/Trans/Misc/SuplPush/SuplPush/IPAddress/@addrType
```
```
Set the LRR and Misc public fields xpath are "/MALSTransLog/Trans/TransId" and "/MALSTransLog/Trans/BeginTime"
Set the LRR particular fields xpath are "/MALSTransLog/Trans/LRR/code" and "/MALSTransLog/Trans/LRR/MSISDNAvp"
Set the Misc particular fields xpath
```
#### Chaging the format of value	
Format the value of csv.

    Example-1:
```
SPC_TOKENS_LOG.setWhenExist=SPC_DATE:SPC_MDN:"2012-01-01"
```
    It will set the value of SPC_DATE to "2012-01-01" if the record have the field "SPC_MDN"
    Accroding to the source file, the result is below:
    TABLE_NAME, EVENT_TIME,    SPC_MDN,    CONTENT
    SPC_TOKENS, 1489774196219, 2012-01-01, blank

###  Sample-all configuration  
####  conf.properties
tables=SPC_TOKENS_LOG<br>
table.key=Table<br>
default.value=blank<br>
tablename.mapping.exp=originTableName+\"_LOG\"<br>
SPC_TOKENS_LOG.setWhenExist=SPC_DATE:SPC_MDN:"2012-01-01"<br>
####  spc.schema
("SPC_TOKENS_LOG" : [ "TABLE_NAME","EVENT_TIME", "SPC_MDN","CONTENT"]) 
