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
At present, it is no custom parameters.

## Sample
schema.file=/etltest/csvnorm/schema

file.table.map=filename.substring(0\,filename.indexOf('-r-'))

 