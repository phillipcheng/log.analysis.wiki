## LoadDataCmd
![LoadDataCmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/loaddatacmd.png)

## Purpose & Brief Description
load the csv files from dfs to database.

This cmd is used to load csv data to a predefined database.

Vertica/Hive are supported.

## Input/Output
### Input
the csv files which need to be loaded on HDFS.

path: 
hdfs.webhdfs.root + csv.file
### Output
data will load into database tables.

## Parameters Introduction
1. hdfs.webhdfs.root

    hdfs root directory.

2. csv.file

    input csv file relative path. it is only for single thread process.

3. load.sql

    load sql script or function to generate sql script.

4. table.names

    database tables name, it may be multiple table and split with comma.
5. delimiter.exp

    the delimiter will be appended to COPY SQL script, will split different field by it.
    default value is comma.
    
    Example:
    
    delimiter.exp="|"

### table
Example1:

    table.names=MyCore_

    if you want to process multiple tables, you can set value and split by comma. as below:

    table.names=MyCore_,MyCore1_

### SQL Function Script
Example2:

    load.sql= var dbutilclass = Java.type(\"etl.util.DBUtil\"); dbutilclass.genCopyHdfsSql(null\, logicSchema.getAttrNames(tableName)\, tableName\, dbPrefix\, rootWebHdfs\, csvFileName\, userName\, dbType)

load.sql will load data from rootwebHdfs path into database.


## Sample 1

    hdfs.webhdfs.root=http://xx.xx.xx.xx:50070/webhdfs/v1
    csv.folder=/pde/fixcsv1/
    csv.file='/test/loadcsv/input/' + tableName + '.csv'
    schema.file=/test/loadcsv/schema/test1_schemas.txt
    db.prefix=sgsiwf
    db.type=vertica
    db.driver=com.vertica.jdbc.Driver
    db.url=jdbc:vertica://xx.xx.xx.xx:5433/dbname
    db.user=username
    db.password=password
    db.loginTimeout=35