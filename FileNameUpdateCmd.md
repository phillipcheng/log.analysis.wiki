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
<br/>
Source file folder
```
incomingFolder='/data/femtocell/platformfiles/'
```
2. file.name : File name modification rule , to make the new file name
3. headlines :  the header lines
4. taillines : the tail lines


### Sample
1. incomingFolder = /test/filenameupdate/input/
2. file.name = filename.substring(0,10)+...
3. headlines = 5
4. taillines = 5