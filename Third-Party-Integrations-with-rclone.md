# Third Party Integrations with rclone

This page documents projects which use rclone for some purpose. If you have a project using rclone then please feel free to add a section on it here. This should include a URL and a paragraph of description.

- [Ultra Explorer](#Ultra-Explorer)
- [Kopia](#kopia)
- [HashBackup](#hashbackup)
- [rhttpserve](#rhttpserve)
- [RcloneBrowser](#rclonebrowser)
- [Rclone Explorer](#rclone-explorer)
- [rclone_jobber](#rclonejobber)
- [GDrive Tiger Backup](#gdrive-tiger-backup)
- [Unified Cloud Storage](#unified-cloud-storage)
- [Doomsday Machine](#doomsday-machine)
- [rclonesync V2](#rclonesync-v2)
- [RcloneOSX](#rcloneosx)
- [rclone4pi - Easy Install onto a Raspberry Pi](#rclone4pi---easy-install-onto-a-raspberry-pi)
- [UpBack](#upback)
- [Rclone Explorer](#rclone-explorer)
- [RCX - Rclone for Android](#rcx---rclone-for-android)
- [vim-netranger (beta)](#vim-netranger-beta)
- [Polo File Manager](#polo-file-manager)
- [python-rclone](#python-rclone)
- [Sprinkle](#sprinkle)
- [PyFiSync](#pyfisync)
- [rsinc](#rsinc)
- [Docker images](#docker-images)
- [restic](#restic)
- [Motuz](#motuz)
- [rclone-rc-web-gui](#rclone-rc-web-gui)
- [PyClone](#pyclone)
- [syncrclone](#syncrclone)
- [rclone-nfs-server](#rclone-nfs-server)
- [Rclone Director UI](#rclone-director-ui)
- [JRDrive](#jrdrive)
- [OpenCfDrive](#opencfdrive)
- [hbkit](#hbkit)
- [Bisync Hub](#bisync-hub)
- [Rclone Desk](#rclone-desk)


## Ultra Explorer

https://ultra-explorer.app

A file manager for all your clouds. Ultra Explorer is a desktop app (macOS, Windows,
Linux) and a self-hostable web app (Docker) built on rclone. It lets you browse,
transfer, synchronize, search and analyze files across cloud and local storage,
with no intermediary service. Connections go directly from your device to your
providers, there is no telemetry, and credentials stay on your machine.

- **40+ storages in one place**: Google Drive, OneDrive, S3, Nextcloud and many more,
  set up through a connection wizard instead of config files. Import an existing
  `rclone.conf` with a preview first, and export AES-256 encrypted backups.
- **Dual-pane explorer**: drag and drop transfers between panes, tabbed browsing with
  saved paths and filters, context menu actions, and recursive folder sizes. It
  never overwrites silently: overwrite, skip or keep both, every time.
- **Synchronization with a safety net**: a step-by-step wizard, update or exact
  mirror modes, custom rules, a preview before anything runs, a deletion threshold,
  and manual, interval, daily or weekly schedules.
- **Disk space analyzer**: map your storage in four interactive views (Sunburst,
  Treemap, Circle Pack, Dendrogram) and jump straight to any folder.
- **Search everywhere at once**: scan multiple storages in parallel with per-storage
  progress and presets for PDFs, videos, photos, archives or custom patterns.
- **Transfer queue**: live throughput, a transfer inspector, and a persistent history
  that survives restarts.
- **Dashboard**: quotas and free space for all your drives in one view.
- **Self-host it, put it on your phone**: one Compose file for a home server or NAS
  (Synology, Unraid, TrueNAS), installable as a mobile web app.
- **10 languages**: English, French, German, Spanish, Italian, Portuguese, Chinese,
  Japanese, Korean and Russian.

Available for macOS, Windows, Linux (Snap) and Docker. Downloads at
https://ultra-explorer.app

## Kopia

[https://kopia.io](https://kopia.io)

Kopia is a simple, cross-platform tool for managing encrypted backups in the cloud. It provides fast, incremental backups, secure, client-side end-to-end encryption, compression and data deduplication.

Unlike other cloud backup solutions, the user is in full control of the backup storage and responsible for purchasing one of the cloud storage products (such as Google Cloud Storage), which offer great durability and availability for the data.

Features: scales to huge backups, multiple versions of files, file retention, combining small files into larger arc files, splitting huge files, variable-block dedup, local encryption, mountable backups (fuse), backup verification, and support for many storage systems: local disks, Amazon S3, Google Storage, Backblaze B2, Rackspace Cloud Files, WebDAV, ftp, rsync, ssh, and imap/email. Backups are sent to one or more destinations as the backup occurs and new destinations are automatically populated with earlier backup data. Rclone can be used as a transport protocol for storage systems not natively supported by HashBackup.

## HashBackup

[http://www.hashbackup.com](http://www.hashbackup.com)

HashBackup is an efficient multi-threaded command-line backup system for Linux, FreeBSD, and OSX. 

Features: scales to huge backups, multiple versions of files, file retention, combining small files into larger arc files, splitting huge files, variable-block dedup, local encryption, mountable backups (fuse), backup verification, and support for many storage systems: local disks, Amazon S3, Google Storage, Backblaze B2, Rackspace Cloud Files, WebDAV, ftp, rsync, ssh, and imap/email. Backups are sent to one or more destinations as the backup occurs and new destinations are automatically populated with earlier backup data. Rclone can be used as a transport protocol for storage systems not natively supported by HashBackup.

## rhttpserve

[https://github.com/brandur/rhttpserve](https://github.com/brandur/rhttpserve)

A tiny HTTP server that can serve files out of any rclone remote. Includes a command line utility to generate time expiring Ed25519-based signed URLs (similar to a signed S3 URL) that will be verified by the server before it agrees to send a file.

This one is sort of "meware" in that it's largely created to be personally useful, but could potentially be interesting to someone else.

## RcloneBrowser

A simple cross-platform GUI for rclone: [https://mmozeiko.github.io/RcloneBrowser/](https://mmozeiko.github.io/RcloneBrowser/)
Works on Windows, macOS and GNU/Linux.

NOTE: while Martin Mozeiko seems that has not abandoned the code, he showed also he is not actually maintaining it.

DR,TL: go directly to [https://github.com/kapitainsky/RcloneBrowser/releases](https://github.com/kapitainsky/RcloneBrowser/releases)

If you enjoy reading:
There have been some clones/forks, and have kept more or less alive the browser.
Last fork, quite improved, available on 20191004, here https://github.com/kapitainsky/RcloneBrowser/releases (based on DinCahill fork)
https://github.com/DinCahill/RcloneBrowser (based on AndyIbanez fork)
https://github.com/AndyIbanez/RcloneBrowser (fork of MMozeiko founding code)

There is a "Docker container including RClone Browser with GUI interface" - https://hub.docker.com/r/romancin/rclonebrowser/ - it is based in noabody fork.
noabody fork is not there anymore ... https://github.com/noabody/RcloneBrowser (based on DinCahill fork)

## Rclone Explorer

[Rclone Explorer](https://github.com/Jackpison/RcloneExplorer) ([website](https://jackpison.github.io/RcloneExplorer/)) is an improved fork of [RcloneBrowser](#rclonebrowser): a desktop GUI for rclone on Windows 10/11 and 64-bit Linux, built with Qt 6. It uses your existing `rclone.conf` (encrypted configs included) and runs rclone for all the actual work. Settings and saved tasks from RcloneBrowser are picked up automatically.

- **Browse** any remote with tabs, an address bar, Icons and Details views, folder sizes, search by file name, and a details pane with photo previews, checksums and how full the remote is.
- **Add remotes** by picking the service and signing in with the browser, through a private `rclone rcd` on localhost. `rclone config` is still offered for everything else.
- **Transfers** with progress, pause and resume, a speed limit, drag and drop from the file manager, and saved tasks with schedules.
- **Mirror**: keep a folder identical on several remotes or the local PC, with a dry-run check before anything changes, by hand or on a schedule.
- **Mount** remotes as drive letters (WinFsp) or folders (FUSE), mounted again at start; stream media to a player.
- Runs in the system tray, starts at login, light and dark themes, and updates itself and rclone with checksum-verified downloads. No account or telemetry.

Windows installer or portable zip, Linux AppImage, and Scoop. MIT License.

## rclone_jobber

[rclone_jobber.sh](https://github.com/wolfv6/rclone_jobber) is a backup script.
A [backup script tutorial](https://github.com/wolfv6/rclone_jobber/blob/master/rclone_jobber_tutorial.org) includes backup-job and restore-job examples for a home computer.

Features:
Options to archive old backup files in their original hierarchy,
Abort if job is already running (maybe previous run didn't finish),
Pop-up for error conditions,
Logging,
Free.

## GDrive Tiger Backup

[GDrive Tiger Backup](https://github.com/AlexanderSmyslowski/gdrive-tiger-backup) is an open-source macOS helper for creating local Google Drive backups with rclone. It supports external disks via launchd `StartOnMount`, NAS/network destinations, scheduled backups, Google Docs/Sheets/Slides export, and a small multilingual Mac OS X Tiger-style setup/status UI. It uses `rclone copy`, so it does not delete or modify files in Google Drive.

## Unified Cloud Storage (Not update since July 2017)

An Android App to manage data on different cloud storage providers. It uses rclone in the background to connect to different cloud drives.
[https://play.google.com/store/apps/details?id=ch.ethz.idsc.unifiedcloudstorage](https://play.google.com/store/apps/details?id=ch.ethz.idsc.unifiedcloudstorage)

## Doomsday Machine

[Doomsday Machine](https://github.com/johnjones4/Doomsday-Machine) is a tool for backing up many cloud services to a local machine including IMAP email, Evernote, Google Contacts, Todoist, GitHub projects, LastPass data, and others. It uses RClone as one of the many tools that perform a nightly backup of services to a Docker container and then archives the backup for long term storage.

## rclonesync V2

[rclonesync.py](https://github.com/cjnaz/rclonesync-V2) provides bi-directional sync capability utilizing delta checks (new, newer, deleted) on the Remote and Local filesystems. Several safety checks are implemented to protect against accidental data loss, including filesystem access health checks and `--max-deletes` limits. rclonesync works with both Python 2.7 and 3.x. I run it periodically as a cron job to sync the cloud services with a local drive which is Samba-served on my LAN. Note that the official Dropbox and Drive services generally do not play well with network shared filesystems, and rclonesync solves this problem.

## RcloneOSX

[RcloneOSX](https://github.com/rsyncOSX/rcloneosx) is a macOS GUI utilizing rclone. It is compiled with support for macOS 10.11 - 10.14 (Mojave). RcloneOSX executes rclone tasks as single tasks, as batch tasks and by schedule.

## rclone4pi - Easy Install onto a Raspberry Pi

[rclone4pi](https://github.com/pageauc/rclone4pi) includes an automated bash install script that can be run from a [curl command](https://github.com/pageauc/rclone4pi/wiki#quick-install) or [manually](https://github.com/pageauc/rclone4pi/wiki#manual-install). [Wiki](https://github.com/pageauc/rclone4pi/wiki) instructions are provided that includes setting up a [Cloud Storage Service](https://github.com/pageauc/rclone4pi/wiki#how-to-configure-a-remote-storage-service). A demo [***rclone-sync.sh***](https://github.com/pageauc/rclone4pi/blob/master/rclone-sync.sh) script is provided. It can be run manually or added as a [crontab](https://github.com/pageauc/rclone4pi/wiki#how-to-automate-rclone) and prevents multiple instances of rclone from running. This avoids running multiple instances of the same sync job.

## UpBack

[UpBack](https://github.com/DavideRossi/upback) is a two way synchronization utility based on rclone. It assumes a star topology for your backup, that means a remote storage that is synchronized with multiple clients (your workstation, laptop, HTPC, ...).

## Rclone Explorer

_No development activity since November 2018. Of the various forks [RCX](#rcx---rclone-for-android) is the only one currently being maintained._

[Rclone Explorer](https://github.com/kaczmarkiewiczp/rcloneExplorer) is an Android application for rclone. It's capable of displaying remote content, uploading and downloading files, opening and streaming files, file editing (move, rename, delete), as well as serving remotes over HTTP.

## RCX - Rclone for Android

[RCX](https://github.com/x0b/rcx) is the continuation of rcloneExplorer. It includes support for newer Android versions, external storage devices, bug and security fixes and is available on Google Play. 

## vim-netranger (beta)

[vim-netranger](https://github.com/ipod825/vim-netranger) is a [ranger](https://github.com/ranger/ranger)-like system/cloud tui file browser for Vim/Neovim. It supports basic file operations (cp, mv, rename, delete) for both local files and any remote file supported by rclone.

## Polo File Manager

[Polo File Manager](https://teejee2008.github.io/polo/) is an advanced file manager for Linux written in Vala. It supports multiple panes (single, dual, quad) with multiple tabs in each pane, archive creation, extraction and browsing, cloud storage access via rclone, running and managing KVM images, modifying PDF documents and image files, booting ISO files in KVM, and writing ISO files to USB drives.

## python-rclone

[python-rclone](https://github.com/ddragosd/python-rclone) is a python client library for rclone.

## Sprinkle
[Sprinkle](https://mmontuori.github.io/sprinkle/) is a volume clustering utility. It presents all the RClone available volumes as a single clustered volume. It supports 1-way sync mainly for
backup and recovery. Sprinkle uses the excellent [RClone](https://rclone.org) software for cloud volume access.
Features:
* Consolidate multiple cloud drives into a single virtual drive
* Sprinkle your backup across multiple cloud drives
* Minimize cost by stacking multiple free cloud drives into single one
* Run as Unix daemon with custom schedules for seamless backups of important files
* Developed in Python for extreme multi-platform flexibility

## PyFiSync

[PyFiSync](https://github.com/Jwink3101/PyFiSync) is a Python-based utility to provide robust bi-directional sync on macOS/Unix/Linux platforms. As of version `20190509.0`, PyFiSync can support rclone-based remotes as long as they support ModTime. (It can also support rsync-based remotes for improved transfer efficiency when not used with rclone). rclone (or rsync) is used as a file transfer while sync logic occurs in Python.

Features:

* Robust file tracking including moves and deletes
* All files to be deleted or overwritten are backed up *before* any destructive operations occur
* While sync is not atomic, interruptions or failures result in a recoverable state (see the [FAQs](https://github.com/Jwink3101/PyFiSync/blob/master/FAQs.md) for an enumeration of situations)
* *Extensive* test suite including a huge number of edge cases and odd situations
* Tested on Python 2.7.16 and 3.6.8
* No dependancies besides rclone

**Note**: Check out [syncrclone](https://github.com/Jwink3101/syncrclone) by the same author for a tool designed around rclone from the ground up.

## rsinc

_A tiny, hackable, two-way cloud synchronisation client for Linux_

[Rsinc](https://github.com/ConorWilliams/rsinc) extends rclone to two-way / bi-directional synchronisation. Rsinc tracks file moves and saves bandwidth. Rsinc uses only file hashes and sizes to track files thus avoiding unreliable time stamps. 

Features:

* Two-way syncing 
* Tracks file moves and performs compound move/updates
* **Selective** syncing for improved speed
* Multiprocess' uploads/downloads/moves/deletes in parallel
* Recovery mode
* Dry-run mode 
* Crash detection and recovery
* Automatic first run detection and resolution
* Git-like `.rignore` system supporting regular expressions for ignoring files
* Uses file hashes to track changes
* Case checking for clouds (OneDrive) that are case insensitive
* Colourful CLI

## Docker images

See https://github.com/rclone/rclone/wiki/Docker-images

## restic

https://restic.net/

restic is a program that does backups right - the design goals are to make backups easy, fast, verifiable, secure, efficient and secure.

rclone is featured as a [restic backend](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html#other-services-via-rclone). Backing up rclone remotes [is in the idea phase](https://github.com/restic/restic/issues/2529).

## Motuz

[Motuz](https://github.com/FredHutch/motuz) is not only a fully functional web interface for rclone but a multi-user infrastructure for large scale data movements between on premise and cloud or between different storage systems on premise. You can trigger a multi TB copy job, logout and then wait for an email notification when the copy job is done. Many scientists need to verify the file checksums after copying data and Motuz provides an easy to use interface for that use case. Please checkout these [animated gifs](https://github.com/FredHutch/motuz) to see how it works. Motuz also provides a REST api. AWS has written a [blog post about Motuz](https://aws.amazon.com/blogs/publicsector/how-fred-hutch-unlocks-siloed-data-open-source-software/)

## rclone-rc-web-gui

<https://github.com/retifrav/rclone-rc-web-gui>

A web-based GUI for [rclone rc](https://rclone.org/rc/). Minimalistic design based on a two-panel file-manager layout. Supports copy/move/delete operations and creating new folders. Has a basic queue functionality.

[Supports](https://github.com/retifrav/rclone-rc-web-gui#with---rc-web-gui) launching with `--rc-web-gui` and `--rc-web-fetch-url`, for example:

``` sh
$ rclone rcd --transfers 1 --rc-allow-origin http://localhost:5572 \
    --rc-web-gui \
    --rc-web-fetch-url https://api.github.com/repos/retifrav/rclone-rc-web-gui/releases/latest
```

## PyClone

PyClone is a Python package that wraps rclone and provides a threaded interface for an installation at the host or container level.

You can install this in your projects with, `pip install PyClone`

* [Package](https://pypi.org/project/pyclone/)
* [Documentation](https://ltgiv.gitlab.io/pyclone/)
* [Source](https://gitlab.com/ltgiv/pyclone)
* [Tracker](https://gitlab.com/ltgiv/pyclone/issues)

An example for processing output from rclone that's stored as a dictionary:

```python
#!/usr/bin/env python

import pyclone
import time

rclone    =    pyclone.PyClone()

rclone.sync( source='/mnt/familyPhotos', remote='googleDrive', path='/backups/familyPhotos' )

while rclone.tailing():

    if rclone.readline():
        print( rclone.line )

    time.sleep( 0.5 )

rclone.stop()
```
## syncrclone

[syncrclone](https://github.com/Jwink3101/syncrclone), developed by the same author of [PyFiSync](https://github.com/Jwink3101/PyFiSync) can do bona-fide two-way synchronization between any two rclone remotes. It has a lot of the same features as PyFiSync but was designed from the ground up to use rclone. This means the algorithm is simpler since it doesn't need to try to track moved *and* modified files.

* Fully non-interactive actions
* Backups before anything destructive
* *Extensive* test suite including a huge number of edge cases and odd situations
* Lots of conflict resolution options
* Can work with remotes that do not support modtime (though it is more robust with it)
* Can use past sync state to accelerate checksum computation on any remote

## rclone-nfs-server

[rclone-nfs-server](https://gitlab.com/encircle360-oss/rclone-nfs-server), developed by [encircle360 GmbH](https://encircle360.com) gives you the possibility to expose any Rclone remote via NFS (also cached). 

It's packed as docker image so you can run it as container in mostly every environment. Directly on linux or also in Kubernetes clusters. This is also perfect if you want to use the official NFS CSI driver to mount Rclone remotes via NFS within your Kubernetes as volume to use the storage or data for some application. Since you can have a single replica container you also might avoid blockings of some cloud providers and also have one single cache for all NFS clients and volumes. This saves space and concurrency update problems you would normally have in case of mounting Rclone remotes on each kubernetes cluster node.

## RClone Director UI

[RClone Director UI (part of Infinity Tools)](https://speedbits.io/cloud-connections-with-rclone-director/)

[Community edition is available here](https://github.com/SpeedbitsInfinityTools/rclone-ui-community)

A Dockerised web UI for Rclone included in Infinity Tools. Introduces a Director/Client architecture for centralised management of Rclone operations across multiple servers — no SSH required. Features include a visual remote configuration wizard with OAuth support for 40+ cloud providers, cross-server file browsing and transfers, mount management, sync job scheduling with real-time progress monitoring, and template deployment to multiple servers simultaneously. The Director acts as a central command center while Clients execute operations locally and report back over encrypted WebSocket connections.

## JRDrive

[JRDrive](https://jrdrive.app/) is a native rclone file manager for Android (phone, tablet and Android TV) and iPhone/iPad, developed by Jay Pathak. rclone runs inside the app as a library, so remotes behave as they do on the desktop. Add remotes with built-in forms (SFTP, SMB, S3, WebDAV, NFS, crypt, alias, union and more) or import the `rclone.conf` you already use.

On top of rclone it adds browsing with thumbnails and search, video and audio streaming straight from any remote, one-way and two-way (bisync) sync jobs on a schedule or when on Wi-Fi/charging, crypt remotes, offline copies and, on Android, access to remotes from the system Files app. Free to start, with a Premium upgrade.

[Google Play](https://play.google.com/store/apps/details?id=com.jrdrive.android) · [App Store](https://apps.apple.com/us/app/jrdrive-rclone-file-manager/id6757320638)

## OpenCfDrive

[OpenCfDrive](https://github.com/dkgs2000/OpenCfDrive) is a Windows app that shows any rclone remote as a cloud drive in Explorer, with files on demand the way OneDrive does it. It uses the Windows Cloud Files API, so there's no drive letter, WinFsp or other driver. Files download when they're opened and can be freed up or kept on the device from the right-click menu. Edits, renames, moves and deletes sync both ways, downloaded files work offline, and conflicting edits keep both versions. It drives rclone through the remote control API (`rclone rcd`), either its own rclone or one you run, and lists folders only when they're opened. MIT License.

## hbkit

[hbkit](https://github.com/YordiLorenzo/hbkit) reads Synology Hyper Backup (.hbk) archives without a NAS, on macOS or Linux. `hbk mount <remote:bucket> <dir>` mounts the bucket that holds an archive with rclone, with the flags hbkit needs (`--no-modtime`, a long directory cache, range reads or whole-file reads), then walks the index folders once so browsing starts quickly. On a 3 TB archive in Cloudflare R2 that cut the time to open it from 9 min 21 s to 1.8 s. It has also been used on a Backblaze B2 archive. MIT licensed.

## Bisync Hub

[https://github.com/slemmercs/rclone-bisync](https://github.com/slemmercs/rclone-bisync)

Bisync Hub is an automated orchestration daemon, multi-profile fleet manager, and modern web cockpit for bidirectional synchronization built on top of official `rclone bisync` and the Rclone Remote Control (RC) API. Distributed as a 100% self-contained static binary with zero external language runtimes or daemon dependencies, it wraps Rclone's native sync engine in enterprise-grade safety layers and an embedded Vue 3 SPA.

- **Multi-Layered Safety Barriers**: Built-in path containment jails (`filepath.Rel`), canary protection probes (`RCLONE_TEST`), deletion thresholds (`TOO_MANY_DELETES`), service-layer `--resync` baseline dry-run verification gates, and atomic WAL-resilient conflict and mass-deletion review drawers.
- **Deep Parity & Integrity Verification**: Automated background post-sync deep integrity checks (`operations/check` and `cryptcheck`) with tamper-evident cryptographic audit ledger events (`INTEGRITY_VERIFIED` / `INTEGRITY_DRIFT_DETECTED`).
- **Interactive Rule Simulator**: Pure-Go Rclone glob-to-regex evaluator allowing operators to simulate filter and exclude patterns against live directory listings before triggering sync runs.
- **Single-Binary Web Cockpit**: Fast, responsive Single-Page Application (Vue 3 / Vite) embedded directly in the binary, featuring dual-pane directory explorer comparison, text and image previews, contextual log audit dock with jump-to-path navigation, remote deduplication workspace, and configuration snapshot rollbacks.
- **Multi-Profile Fleet Management & MCP Integration**: Independent cron scheduling per sync profile, POSIX advisory file locking, and a Model Context Protocol (MCP) server enabling AI agent inspection and operator confirmations.

## Rclone Desk

[Rclone Desk](https://github.com/Joey-Magnus/rclone-desk) is a Linux desktop app (Qt 6, at home on KDE Plasma) for syncing Google Drive and other rclone remotes. It drives a private `rclone rcd` through the remote control API and shares `rclone.conf` with the rclone command line.

Sync folders pair a local folder with a cloud folder: two-way (`bisync`), mirror either way, or backup that never deletes, each on its own schedule, with a dry-run preview, a delete safety brake, and an archive of replaced and deleted files that can be put back. It also sets up remotes (Drive, OneDrive, Dropbox, WebDAV, SFTP, S3, B2, crypt, union, chunker, compress), browses files including Drive's trash and "Shared with me", mounts remotes, copies between remotes, and serves a folder on the local network (`rclone serve`). It runs in the system tray and updates itself from GitHub releases.

Packaged as a `.deb` for Ubuntu 24.04+ and Debian 13+. It bundles rclone built from source with a small set of fixes that are proposed upstream (PRs [#10552](https://github.com/rclone/rclone/pull/10552), [#10553](https://github.com/rclone/rclone/pull/10553), [#10554](https://github.com/rclone/rclone/pull/10554)); the patch is in the repository. MIT License.
