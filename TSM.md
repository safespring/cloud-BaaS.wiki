# Introduction to TSM

_This page will (soon) cover the following topics:_

* Installing TSM
* Adding trust to the IPnett PKI
* Requesting TSM node credentials
* Configuring TSM autostart
* Basic TSM configuration (initial backup)
* Start/stop WebUI (Unix only)
* Recovering files


## Install TSM on Linux x86_64

Required packages:

- gskcrypt64-8.x.x.x.linux.x86_64.rpm
- gskssl64-8.x.x.x.linux.x86_64.rpm
- TIVsm-API64.x86_64.rpm
- TIVsm-BA.x86_64.rpm

Install 64-bit GSkit

    rpm -Uvh gskcrypt64-8.x.x.x.linux.x86_64.rpm \
             gskssl64-8.x.x.x.linux.x86_64.rpm

Install 64-bit TSM API:

    rpm -Uvh TIVsm-API64.x86_64.rpm

Install TSM backup-archive client components:

    rpm -Uvh TIVsm-BA.x86_64.rpm


## Backup

### Scheduled Backup

Scheduled backup requires the TSM client acceptor daemon service (dsmcad),
managed using the dsmcad init script:

    /etc/init.d/dsmcad {start|stop|restart|status}

### Manual Backup

Incremental backup, backup changed files, file path/filesystem optional
parameter:

    cd /opt/tivoli/tsm/client/ba/bin
    dsmc
    tsm> incremental [/path/to/backup]

Selective backup (always backup, including non-changed files):

    cd /opt/tivoli/tsm/client/ba/bin
    dsmc 
    tsm> selective </path/to/backup> [option]

## Restore

Restore a file examples (dsmc help restore):

    cd /opt/tivoli/tsm/client/ba/bin
    dsmc

Restore the most recent version of a deleted file:

    tsm> restore /path/to/file.txt -latest 
    
List all versions of a file, pick one to restore:

    tsm> restore /path/to/file.txt -pick -inactive 

Restore file1 to new name and location:

    tsm> restore /path/to/file1.txt /path/to/new/dir/file2.txt 
   
Restore file structure to original location including subdirectories:

    tsm> restore /home/ -subdirs=yes  

Restore many files to new location, trailing / is important if "projects" is a dir, use " " for paths with wildcards:

    tsm> restore "/home/john/Documents/*" /home/glenn/projects/ 
