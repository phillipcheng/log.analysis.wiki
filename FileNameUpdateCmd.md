# FileNameUpdateCmd

### Purpose & Brief Description

Create a new file with the yourself  file name

### Input/Output

**Input**

the source file

**Output**

the new file

### Parameters Introduction
**1. incomingFolder**

Source file folder

```
incomingFolder='/data/femtocell/platformfiles/'
```
**2. file.name**

File name modification rule , to make the new file name

```
file.name = 'filename.substring(0\, filename.length()-32)+"_"+headlines[0].substring(headlines[0].indexOf("START_DATE_")+11\,headlines[0].indexOf("START_DATE_")+19)+"_"+filename.substring(filename.length()-31);
filename.substring(0\, filename.length()-32);'
```
**3. headlines**

the first lines number 

```
headlines = 5 
```
**4. taillines**

the last lines number 

```
taillines= 5 
```

### Sample
Read the first 5 lines and the last 5 lines of each file from the folder，and save a new file which file name is the  regular of the arge 'file.name'  
```
1. incomingFolder = /test/filenameupdate/input/
2. file.name = filename.substring(0,10)+"_"+new Date().getTime()
3. headlines = 5
4. taillines = 5
```