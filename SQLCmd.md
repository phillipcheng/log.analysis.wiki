# SQLCmd
### Purpose & Brief Description

Execute SQL script

### Input/Output

**Input**

sql script

**Output**

null

### Parameters Introduction
**1. driver**

the JDBC driver

```
driver='com.vertica.jdbc.Driver'
```
**2. url** 

the JDBC url

```
url=jdbc:vertica://X.X.X.X:XXXX/AAAA
```
**3. user**

the JDBC username

```
user=username
```
**4. password**

the JDBC password 

```
password=password
```
**5. sqls**

the sql script for execute(split with ',' and  end with ';')

```
sqls=create schema if not exists sqlexeccmdtestschema,select * from t....;
```
**6. output.file.prefixs**

the output file name prefixs

```
output.file.prefixs=result1,result2
```
### sample
Connect to the database and execute the statement "select 100 ,200 ,300 from tb_name_" and "select 400,500,600 from tb_name_2". at last get the two result files , both the file name are 'result_1*****' and 'result_2*****'
1. driver = com.vertica.jdbc.Driver
2. url = jdbc:vertica://192.XXX.XXX.XXX:5433/XXXXX
3. user =  XXX
4. password = XXX
5. sqls = select 100 ,200 ,300 from tb_name_1, select 400,500,600 from tb_name_2;
6. output.file.prefixs =  result_1,result_2