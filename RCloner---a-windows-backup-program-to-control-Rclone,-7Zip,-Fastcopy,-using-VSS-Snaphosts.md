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




