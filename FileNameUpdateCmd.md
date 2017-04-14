# FileNameUpdateCmd

### Purpose & Brief Description

Rename file name

### Input/Output

**Input**

**Output**

### Parameters Introduction
1. incomingFolder : upload folder
2. file.name : File name modification rule , to make the new file name
3. headlines :  the header lines
4. taillines : the tail lines


### Sample
file.name = filename.substring(0\, filename.length()-32)+"_"+headlines[0].substring(headlines[0].indexOf("START_DATE_")+11\,headlines[0].indexOf("START_DATE_")+19)+"_"+filename.substring(filename.length()-31);
filename.substring(0\, filename.length()-32);
incomingFolder = /test/filenameupdate/input/
headlines = 5
taillines = 5