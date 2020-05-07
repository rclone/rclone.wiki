**The goal of this wiki to show you how easy it is to enable VSS for rclone or any windows app.**

***
**Background**

As per [Wikipedia](https://en.wikipedia.org/wiki/Shadow_Copy):
> Volume Snapshot Service or VSS is a technology included in Microsoft Windows that can create backup copies or snapshots of computer files or volumes, even when they are in use. A snapshot is a read-only point-in-time copy of the volume. Snapshots allow the creation of consistent backups of a volume, ensuring that the contents do not change and are not locked while the backup is being made.

***
**Use case**

I use rclone to copy very large files created by Veeam Backup and Replication which can take 24+ hours, depending on the size of the files and internet speeds. 

If Veeam backup software would run again while rclone is still uploading, Veeam would modify the set of files that rclone is still uploading, resulting in a corrupted and uselss set of backup files. Or if I wanted rclone to check a set of large sized files, Veeam might run again and modify the local files while rclone is still checking and generate errors in the log files.

So I create a VSS read-only point-in-time snapshot and have rclone use that as the source.
Now rclone can takes its time, upload, sync, check or whatever and not be concerned that the data will be modified:
- The snapshot's files are never in-use. rclone will not get an error about in-use files.
- The snapshot's files are never locked. rclone will not get an error about locked files.

***
**How to**

Let's say that we want to sync `c:\data\` to the cloud. Using rclone you would normally execute `rclone sync c:\data dest:data`. To make this command read source files from a snapshot, you can do the following:

1 - Create a file named `vs.cmd`, with the following content:

    vshadow.exe -nw -script="%~dp0setvars.cmd" -exec="%~dp0exec.cmd" c:

2 - Create a file named `exec.cmd`, with the following content:

    rem Load the the variables created by vshadow.exe
    call "%~dp0setvars.cmd" || exit /b 1

    rem Create the symbolic link to the snapshot (the backslash after shadow_device_1 is important!)
    mklink /d c:\snapshot\ %shadow_device_1%\ || exit /b 1

    rem Execute rclone with the source as c:\snapshot\data\, not c:\data\
    rclone sync c:\snapshot\data\ dest:data

    rem Delete the symbolic link
    rmdir c:\snapshot\

That is all it takes to be able to sync from a volume shadow snapshot!

Now you can just execute the `vs.cmd` (1) script, and it will:
1. Execute `vshadow.exe`, which will:
   1. Create the snapshot
   2. Create a file named `setvars.cmd` with some variables identifying the snapshot created
   3. Execute `exec.cmd`, which will:
      1. Load variables from `setvars.cmd`
      2. Mount (symbolic link) the snapshot identified by the loaded variables
      3. Execute the rclone command to sync from the snapshot
      4. Unmount the snapshot (delete the symbolic link)
   4. Delete the snapshot

***
**Notes**

Clarifications:
- The `vs.cmd` must be run with administrator privileges (because `vshadow.exe` demands it).
- The shadow copy (snapshot) is read-only, due to the command line argument `-nw` ("no writers") specified to `vshadow.exe`.
- The path `c:\snapshot\` is a temporary symbolic link only accessible while exec.cmd is running, you will see it in Windows Explorer until the sync is completed (but it is read-only).
- The contents of `c:\snapshot\` that rclone sees, is a mirror image of `c:\`, meaning there will be a directory `c:\snapshot\Program Files` mirroring `c:\Program Files` etc. If this is confusing, read about improvements below.
- Upon successful return vshadow will print message "Snapshot creation done.". This just means everything went well: It created the snapshot AND executed our script AND the snapshot was automatically deleted. Upon failure it will print message "Aborting the backup..." but this does not mean anything, because there is no backup to abort (in read-only/no writers mode) so it is not skipping anything that it would else do on a successful run (see [source1](https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/util.h#L692-L697), [source2](https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/shadow.cpp#L881-L910) and [source3](https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/create.cpp#L154-L157) for proof).

Error handling and robustness
- Wherever the batch scripts are referenced, we prefix their names with `%~dp0` to make absolute paths assuming they are in the same directory as the script they are referenced from, and surrounding with double quotes in case there are spaces in the path. This will prevent any surprises when running from different working directories, e.g. "Run as administrator" is notorious for always setting working directory to `C:\Windows\System32`.
- The mklink command returns error when the link path (`c:\snapshot\`) already exists, and this is important to handle. If we let the script just continue, rclone will try to sync a subfolder named data (`c:\snapshot\data`). If this does not exist then rclone will just abort with error, so that is ok. Worse if this path does exists, then rclone will actually sync it. What is normally expected in `c:\snapshot\data` is a snapshot of `c:\data`. In worst case this has previously been successfully synced to `dest:data`, and after the last sync this new folder `c:\snapshot\data` has been created with content that is not at all similar to what is in `c:\data`. The result is that the current sync will end up deleting everything from `dest:data` and upload whatever is in `c:\snapshot\data`. A lot of "ifs" here, perhaps a bit paranoid to expect it, but unless the link path is very carefully chosen it could happen.
- The mklink command does not verify the link target, so even if the variable %shadow_device_1% contains an invalid value or for some reason is empty, the mklink command will succeed. The following rclone sync command using the link as source will then simply fail (`Failed to sync: directory not found`), so this so ok.

***
**Improvements**

It may be confusing that `c:\snapshot\` is a mirror image of `c:\`, and when referring `c:\snapshot\data` it is a mirror of `c:\data`. When writing more complex scripts this confusion may easily lead to bugs. You may find it less confusing if you create an alias `t:` that you can use when referrring to the snapshot. This can easily be done using the built-in `SUBST`command: Add `subst t: c:\` (error handling discussed later) before the `rclone sync` command and `subst t: /d` after, and change the sync command to use `t:` instead of `c:`: `rclone sync t:\snapshot\data\ dest:data`.

Instead of just making `t:` an alias to the entire `c:` drive, you can make it an alias directly into the snapshot image at `c:\snapshot\`. Then the paths on `c:` you would normally use with rclone directly without vss, now becomes identical when used on the snapshot `t:`. This may be even less confusing: `t:` is now the image of `c:`.  This has the additional benefit of not increasing the path lengths of the source paths that rclone gets to work with, in case that could hit some limit.

Proper error handling is still recommended, early abort when any of the commands fail. In addition to the original example we now have an additional `subst` command that we must consider. It is the same situation with `subst` as with the `mklink` command, as discussed above: If we let the script just continue if the drive already is in use, rclone will sync whatever is on it with potential destructive effect on existing data at the destination. We now perform the same mklink command as before and then subst, but if subst fail we should not just abort but first delete the link created by mklink. This makes the script code a bit more complex.

Another improvements is to return a proper exit code (`ERRORLEVEL`). The `vsshadow.exe` utility will check the exit code from the `-exec` script it executes, and if the script returns nonzero then `vsshadow.exe` will also return a non-zero exit code (but not the one returned by the script, see below), whch you then can check from the top level script (if it is a bit more complex than our `vs.cmd`).

The resulting version of `exec.cmd` can be something like this:

```
setlocal enabledelayedexpansion
call "%~dp0setvars.cmd" || set exit_code=!errorlevel!&&goto end
mklink /d c:\snapshot\ %shadow_device_1%\ || set exit_code=!errorlevel!&&goto end
subst t:\ c:\snapshot\ || set exit_code=!errorlevel!&&goto remove_link
rclone sync t:\data\ dest:data
set exit_code=%errorlevel%
subst t: /d
:remove_link
rmdir c:\snapshot\
:end
exit /b %exit_code%
```

If everything goes fine until the rclone command, then the exit code from rclone is what will be returned. If the removal of virtual drive (`subst t: /d`) and directory symbolic link (`rmdir c:\snapshot\`) fails it is just ignored. This will lead to the drive/directory being left accessible after the script has completed, and if you run the script again it will abort with error because the path/drive is already in use. You could add a check of the result from these two commands too. For example just write an additional warning (append `||ECHO WARNING: Manual cleanup required`), or also set the exit code if any of these fails (append ` || set exit_code=!errorlevel!&&ECHO WARNING: Manual cleanup required`), depending if you see this as something that should be reported as an error or since the rclone command passed you consider it more of a success.


***
**Other variants**

An alternative to using the SUBST command to create an alias, is to create a network share that you access via localhost. This can be done by replacing the `rclone sync c:\snapshot\data\ dest:data` line with something like this (could be extended with similar error handling as above):

```
net share snapshot=c:\snapshot
rclone sync \\localhost\snapshot\data\ dest:data
net share snapshot /delete
```

Another alternative is to crate a dedicated volume/partition/drive. This is kind of an "intrusive" approach, but it is probably the most reliable and least code needed. With a dedicated drive just for mounting, there is for example little risk the mount path is in use by somethin else. You can create a dedicated partition on your hard drive to use only for mounting. It can be of a small symbolic size of just 1MB. If there is no room for a new partition on your disk (e.g. c: drive), then shrink it by just the 1MB. Create a new partition, and assign it a permanent drive letter, `b:` for example. Now change the content of `exec.cmd` to:

```
call "%~dp0setvars.cmd" || exit /b 1
mklink /d b:\snapshot\ %shadow_device_1%\ || exit /b 1
rclone sync b:\snapshot\data\ dest:data
rmdir b:\snapshot\
```

***
**Exit codes**

Exit codes from vshadow.exe:
* 0 - Success
* 1 - Object not found
* 2 - Runtime Error 
* 3 - Memory allocation error

(https://github.com/microsoft/Windows-classic-samples/blob/master/Samples/VShadowVolumeShadowCopy/cpp/shadow.cpp#L28-L34)

Exit codes from rclone.exe:
* 0 - success
* 1 - Syntax or usage error
* 2 - Error not otherwise categorised
* 3 - Directory not found
* 4 - File not found
* 5 - Temporary error (one that more retries might fix) (Retry errors)
* 6 - Less serious errors (like 461 errors from dropbox) (NoRetry errors)
* 7 - Fatal error (one that more retries won’t fix, like account suspended) (Fatal errors)
* 8 - Transfer exceeded - limit set by --max-transfer reached

(https://rclone.org/docs/#list-of-exit-codes)


***
**Details**

Now for the boring details.

Vshadow.exe is part of the Window SDK which can be download free from Micro$oft at https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk. You will have to install the SDK and search for vshadow.exe. Tho the SDK is for windows 10, it runs fine on Windows Server 2019, including the free Windows Server Hyper-V edition, which I love!
The tool is actually open source, with source code available on https://github.com/microsoft/Windows-classic-samples/tree/master/Samples/VShadowVolumeShadowCopy that you can easily build if you have Visual Studio.

As for more detail as to what vshadow.exe is doing, check out https://docs.microsoft.com/en-us/windows/win32/vss/vshadow-tool-examples
