## ShellCmd
![Shell Cmd](https://raw.githubusercontent.com/phillipcheng/log.analysis/master/bdap-engine/pic/shellcmd.png)

## Purpose & Brief Description
the ShellCmd can invoke shell script, it support window/MC/linux OS. 

## Input/Output
### Input
In generally, it is configuration file to provide parameter values for command.

**Example 1**

    sftp.host=192.85.247.104,sftp.user=dbadmin,src.file=/data/pde/raw/ch2/PJ281803_CH2.bin,

then the file will be read by line or else, the value will fill command parameters as following,

    "command" : "$pde.home/bin/invoke_tracefilter.sh $pde.home/tmp $name.node/pde $src.file csv fix ses $WFID $sftp.host $sftp.user"

### Output
it depends on shell script. 

## Parameters Introduction
1. key

    the special key name for mapreduce mode, each key is a line of input

2. command

    invoke the command to process logic.


## Sample 
### UNIX OS
    srcfolder:/tmp/original

    destfolder:/tmp/backupfolder

    command=bash /tmp/copyfile.sh $srcfolder $destfolder $key

  invoke the shell commnad via MapReduce.
  This cmd will replace the attributes and execute the cmd.

### Window OS

    srcfolder:C:\\TestShell\\original

    destfolder:C:\\TestShell\\backupfolder

    #responsibility of the mr.command: process the input file from [rawinput.folder]

    command=C:\\Users\\copyFile.bat $srcfolder $destfolder $key

### Remote Sftp

    sftp.host=192.85.247.104,sftp.user=dbadmin,src.file=/data/test/sftp/recieved/RTDB_ACCESS.monday,

    sftp.host=192.85.247.104,sftp.user=dbadmin,src.file=/data/test/sftp/recieved/RTDB_ACCESS.friday,
    

    srcfolder:C:\\TestShell\\original

     destfolder:C:\\TestShell\\backupfolder

     command=C:\\Users\\copyFile.bat $srcfolder $destfolder $sftp.host $sftp.user $src.file
    