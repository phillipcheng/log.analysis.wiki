# CsvSplitCmd

### Purpose & Brief Description

split the each word of the files

### Input/Output

**Input**

the source files

**Output**

the results files

### Parameters Introduction
**1. split.keys** 

Split length range

```
split.keys=5-6
```
**2. split.keys.omit**

whether or not omit, if split.keys.omit=false , then  String.replace('-', '_')

```
split.keys.omit=true/false
```
**3. split.keys.reduce.exp**

reduce Expression

```
split.keys.reduce.exp=keys[0] == 1233 && fields[0] == 'H' ? "A" : "B"
```
**4. input.endwithcomma**

the input.endwithcomma default is true

```
input.endwithcomma=true
```
### sample
if the word length range is between [5-6]

excute the following two steps:

1.make the word excute "replace('-','_')", 
2.make the word  excute the express 'split.keys.reduce.exp'

```
1. split.keys = 5-6
2. split.keys.omit = false
3. split.keys.reduce.exp = keys[0] == 1233 && fields[0] == 'H' ? "A" : "B"
4. input.endwithcomma = true
```