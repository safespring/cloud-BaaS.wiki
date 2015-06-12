# Introduction to TBMR

Fetch installation packages from [IPnett](https://api.cloud.ipnett.se/dist/tbmr/).

## Install Redhat Linux

### 1. Install

    rpm -Uvh tbmr-7.1-2.x86_64.rpm

### 2. Extract Serial

    cd /TBMRCFG
    echo > /TBMRCFG/`licmgr --sig`.sig

_N.B. TBMR will be automatically licensed._

## Backup
  
Run tbmrcfg (see also the tbmrcfg man page):

    tbmrcfg -- help 

Either run tbmrcfg without parameters to save system configuration (default)

    tbmrcfg

...or save system configuration information for system using grub installed on /dev/sda:

    tbmrcfg -b grub -d /dev/sda

Verify the file /TBMRCFG/disrec.ini

    ls -l /TBMRCFG/disrec.ini
    less /TBMRCFG/disrec.ini

Run an incremental backup using IBM TSM backup-archive client

    dsmc i
  
Schedule a run of tbmrcfg to ensure that the system can recover to the latest
version. Always run tbmrcfg and incremental backup after system changes.
   
## Restore

1. Make a bootable USB or DVD with tbmr-7.1.2.linux.x86_64.iso
2. Boot into the recovery environment using the ISO. X11 based linux recovery environment is recommended. Automatic recovery wizard is recommended.
3. Provide the following TSM server information:
     - Server address
     - Port
     - Node name
     - Password (You will probably have to rekey the node beforehand, since the client rotates passwords)
4. Configure network
5. Read configuration data from backup
     - Get configuration
     - Click next to start the recovery process 
     - Confirm partition settings
6. Reboot into recovered OS  
