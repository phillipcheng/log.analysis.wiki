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
**2. file.name **

File name modification rule , to make the new file name

```
file.name = 'filename.substring(0\, filename.length()-32)+"_"+headlines[0].substring(headlines[0].indexOf("START_DATE_")+11\,headlines[0].indexOf("START_DATE_")+19)+"_"+filename.substring(filename.length()-31);
filename.substring(0\, filename.length()-32);'
```

**3. headlines **

the lines number from begin

```
headlines = 5 
```
**4. taillines**

the lines number to end

```
taillines= 5 
```

### Sample
1. incomingFolder = /test/filenameupdate/input/
2. file.name = filename.substring(0,10)+...
3. headlines = 5
4. taillines = 5