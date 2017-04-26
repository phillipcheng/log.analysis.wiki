## Csv Normalize Cmd

![Csv Normalize Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/csvnormalize.png)

## Purpose & Brief Description
the cmd will normalize input data, and make the data satisfy the column's count by schema table.it will append the missing columns with default values and splitting by comma.it should have the schema file defined. as it extends SchemaETLCmd.

## Input/Output
### Input
Various data files that need to be processed.
### Output
CsvNormalizeCmd processed files.

## Parameters Introduction
At present, it is no custom itself parameters .
### schema file path
`Example1: `

`schema.file=/etltest/csvnorm/schema`

`schema config file path`

### data file and table
`Example2`

`file.table.map=filename.substring(0\,filename.indexOf('-r-'))`

`find table name by data file name`

## Sample

below the sample will show how to find table schema define by data file name, then normalize data by table schema.
### properties file 
`schema.file=/etltest/csvnorm/schema`

`file.table.map=filename.substring(0\,filename.indexOf('-r-'))`

### schema-index.schema file

`{
  "tableIdNameMap" : {
    "MyCore_" : "MyCore_"
  },
  "attrIdNameMap" : { },
  "attrNameMap" : { },
  "attrTypeMap" : { },
  "index" : true
}`

### define table field

`"attrNameMap" : {
    "MyCore_" : [ "endTime", "duration", "SubNetwork", "ManagedElement", "Machine", "MyCore", "UUID", "VS.avePerCoreCpuUsage", "VS.peakPerCoreCpuUsage", "VS.xPerCoreCpuUsage", "VS.yPerCoreCpuUsage" ]
  }`

map table name and attribute name

### table field type

`"attrTypeMap" : {
    "MyCore_" : [ {
      "type" : "TIMESTAMP",
      "size" : 0,
      "precision" : 0,
      "scale" : 0,
      "aggrType" : "NONE"
    },  {
      "type" : "STRING",
      "size" : 10,
      "precision" : 0,
      "scale" : 0,
      "aggrType" : "NONE"
    }, ......`

define table field data type as above

 