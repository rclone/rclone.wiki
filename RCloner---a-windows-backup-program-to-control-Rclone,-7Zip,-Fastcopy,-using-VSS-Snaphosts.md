RCloner, is a python script for Windows computers.

Main Features
Uses a simple .ini for configuration.

For a given source folder, one or more options per backup job
* Create VSS snapshot
* 7Zip - Create .7z on local or NAS SMB Sahre
* FastCopy - Sync files to local or NAS SMB Share
* RCLone
* * copy/sync/move source files to cloud, option to `--backup-dir` with archive folder using date.time stamps.
* * copy .7Z to cloud
* * check/cryptcheck the copies files and/or the .7z 

Over half the code
* Validates the source and dest
* Validates the command and flags combinations.
* Scans the log files for VSS, 7Zip, FastCopy, RClone for expected text and for missing text using RegEx expersions.


To make this happen, RCloner imposes a folder/file strcutre for all copy operations, which will be discussed later on.

the most basic example of backing up a local source

```
[kdbx_1]
SourceDir=c:\data\keepass\database
DestDirRclone=remote:
DoRcloneSyncFiles=true
RcloneArchiveDir=true
RcloneLog=--log-level=DEBUG
```

To run the backup, `RCloner.exe --backup-name=kdbx`
RCloner would create and run the following command
`C:\data\rclone\scripts\rclone.exe sync "c:\data\keepass\database" "remote:kdbx/rclone/backup" --backup-dir=remote:kdbx/rclone/archive/20210606.140719   --log-level=DEBUG --log-file=C:\data\rclone\logs\kdbx_1\20210606.140719\rclone.log`

and the remote would look like

![image](https://user-images.githubusercontent.com/42986211/120935733-27513f80-c6d2-11eb-8514-c2560ecb4e1d.png)


------------------

Here is another example.

There is a [default] section added
The VSS snapshot is created and used as the source for the commands

```
[DEFAULT]
ZipPassword={%obfYuH"8h@si)E
VSSMountPoint=b:\mount\rcloner
RcloneConfigFile=rclone.conf
RclonePassword=+oy%"An2EBKc3Gb@
RcloneLog=--log-level=DEBUG

[kdbx_2]
SourceDir=c:\data\keepass\database
DestDirRclone=remote:
DestDirZipFC=C:\Users\user01\AppData\Local\Temp
DoVShadow=true
DoZip=true
DoRcloneCopyZip=--stats=0 --fast-list
DoRcloneCryptCheckZip=true
DoDeleteZip=true
DoProcessLogs=true
DoSendEmailLogs=true
RcloneArchiveDir=true
RcloneConfigFile=wasabi.conf
```

and these are the command that are run.
this time, notice the source is using the b: drive, that is the VSS mountpoint




