# SQLCmd
### Purpose & Brief Description

Execute SQL script

### Input/Output

**Input**

null

**Output**

null

### Parameters Introduction
1. driver : JDBC driver
2. url :  JDBC url
3. user : JDBC user
4. password : JDBC password
5. sqls : sql script
6. output.file.prefixs : the output file name prefixs

### sample

1. driver = com.vertica.jdbc.Driver
2. url = jdbc:vertica://192.XXX.XXX.XXX:5433/XXXXX
3. user =  XXX
4. password = XXX
5. sqls = select 100 ,200 ,300 from tb_name_1, select 400,500,600 from tb_name_2
6. output.file.prefixs =  result_1,result_2