## Xml To Csv Cmd
![Map To Csv Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/xml2csvcmd.png)

###  Purpose & Brief Description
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
###  Parameters Introduction of extraction data by xpath
    We can configure multiple or single output files, and we can configure 
	the field range of each file through xpath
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
#### Changing the format of value	
```
tableName.setWhenExist
Format the value of csv file having the tableName.
```
```
Example:    
```
```
LRR.setWhenExist=BeginTime:BeginTime:groupFun.dtStandardize(record.BeginTime\,"yyyy-MM-dd\'T\'HH:mm:ss.SSS\'Z\'");
Misc.setWhenExist=BeginTime:BeginTime:groupFun.dtStandardize(record.BeginTime\,"yyyy-MM-dd\'T\'HH:mm:ss.SSS\'Z\'");
```
```
Set the timestamp format of the BeginTime of LRR file.
Set the timestamp format of the BeginTime of Misc file.
```
#### Adding a new field	
```
tableName.set
Add a field for the csv having the tableName.
```
```
Example:    
```
```
LRR.set=Site_Id:groupFun.getSubString(filename\,"[\s\S]+?([\d]+)\.[\s\S]*");
```
```
Add a new field "Site_Id" to the LRR file
```
#### Root xpath configuration
```
node.root.path
set the root xpath then other xpath configuration should use relative path 
```
```
Example:    
```
```
node.root.path=/MALSTransLog/Trans
```
```
Set the root xpath is /MALSTransLog/Trans
```

###  Parameters Introduction of recursive extraction
    We can also extract the csv data by recursive method. We can configue the start node ,end node, leaf node. Then it will process the node one by one.
####  recursive node Configuration
```
1. node.start   
set the start node for the recursive method
2.node.skip
set the end node for the recursive method,these nodes will be skiped and discarded. 
3.node.leafs
set the leaf node, The entire structure of such a node consists of its child nodes will be transformed into a string
```
```
Example:    
```
```
LRR.node.start=/MALSTransLog/Trans/LRR
LRR.node.skip=/MALSTransLog/Trans/LRR/version
LRR.node.skip=/MALSTransLog/Trans/LRR/flags
Misc.node.start=/MALSTransLog/Trans/Misc
Misc.node.leafs=/MALSTransLog/Trans/Misc/SuplPush
```
```
Set the LRR start node is /MALSTransLog/Trans/LRR. Recursive method will start from this node.
Set the LRR skip node is /MALSTransLog/Trans/version.  This node will be discarded.
Set the LRR skip node is /MALSTransLog/Trans/flags.   This node will be discarded.
Set the Misc start node.
Set the Misc leaf node is MALSTransLog/Trans/Misc/SuplPush.   The "SuplPush" node and its child will be transformed into a string.
```	
  
###  Sample1
```
node.root.path=/MALSTransLog/Trans
tables=Trans,LCSAP

common.node.associate=TransId
common.node.associate=BeginTime

Trans.node.associate=Messages/MLP/EME_LIA/svc_result/eme_lia/eme_pos/msid
Trans.node.associate=Messages/MLP/EME_LIR/@time
Trans.node.associate=Messages/MLP/EME_LIA/@time
Trans.node.associate=Messages/MLP/EME_LIA/svc_result/eme_lia/eme_pos/@pos_method
Trans.node.associate=Messages/MLP/EME_LIA/svc_result/eme_lia/eme_pos/@result_type
Trans.node.associate=Messages/MLP/EME_LIA/svc_result/eme_lia/eme_pos/pd/shape/CircularArea/coord/X
Trans.node.associate=Messages/MLP/EME_LIA/svc_result/eme_lia/eme_pos/pd/shape/CircularArea/coord/Y
Trans.node.associate=Messages/MLP/EME_LIA/svc_result/eme_lia/eme_pos/pd/shape/CircularArea/radius
Trans.node.associate=Messages/MLP/EME_LIA/svc_result/eme_lia/NSN_CellIdentity/NSN_utran-cell-id-3gpp
LCSAP.node.associate=Messages/LCSAP/LocationRequest/IMSI
LCSAP.node.associate=Messages/LCSAP[@dir='uplink' and LocationRequest[LCSClientType[text()='EmergencyServices']]/MessageType/TypeOfMessage[text()='InitiatingMessage']]/@time
LCSAP.node.associate=Messages/LCSAP[LocationResponse/MessageType/TypeOfMessage[text()='SuccessfulOutcome']]/@time
LCSAP.node.associate=Positioning/CandidatePosition/PositionResult/PosMethod
LCSAP.node.associate=Messages/LCSAP/LocationResponse/MessageType/TypeOfMessage
LCSAP.node.associate=Messages/LCSAP/LocationResponse/LocationEstimate/EllipsoidPointWithAltitudeAndUncertaintyEllipsoid/GeographicalCoordinates/DegreesOfLatitude
LCSAP.node.associate=Messages/LCSAP/LocationResponse/LocationEstimate/EllipsoidPointWithAltitudeAndUncertaintyEllipsoid/GeographicalCoordinates/DegreesOfLongitude
LCSAP.node.associate=Messages/LCSAP/LocationRequest/LCSClientType 
```
```
The function of this configuration is extract data from xml file and generate Trans and LCSAP csv files
```