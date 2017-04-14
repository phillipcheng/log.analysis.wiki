# CsvSplitCmd

### Purpose & Brief Description

split the .cvs file

### Input/Output

**Input**

.csv Files list

**Output**

The result from reduced 

### Parameters Introduction
1. split.keys : the split keys
2. split.keys.omit : whether or not omit (true/false)
3. split.keys.reduce.exp : reduce Expression
4. input.endwithcomma : whether or not end with comma(true,false)

### sample

1. split.keys = 5-6
2. split.keys.omit = false
3. split.keys.reduce.exp = keys[0] == 1233 && fields[0] == 'H' ? "A" : "B"
4. input.endwithcomma = true