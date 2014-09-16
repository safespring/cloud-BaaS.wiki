# Introduction to TBMR

Required packages:

- tbmr-7.1.2.linux.x86_64.iso

## Install

### 1a. RPM Install

    mkdir -p /mnt/TBMR
    mount -o loop /path/to/tbmr-7.1.2.linux.x86_64.iso /mnt/TBMR
    cd /mnt/TBMR/linux/install/main
    rpm -i tbmr-7.1-2.x86_64.rpm
    cd /
    umount /mnt/TBMR

### 1b. TAR Install

    mkdir -p /mnt/TBMR
    mount -o loop /path/to/tbmr-7.1.2.linux.x86_64.iso /mnt/TBMR
    cd /mnt/TBMR/linux/install/main
    cp tbmr-7.1-2.linux.x86_64.tar.gz /tmp
    cd /tmp
    tar xvzf tbmr-7.1-2.linux.x86_64.tar.gz
    cd tbmr
    ./install
    cd /
    rm -fr /tmp/tbmr
    umount /mnt/TBMR

### 2. Extract Serial

    cd /TBMRCFG
    echo > /TBMRCFG/`licmgr --sig`.sig

_N.B. TBMR will be automatically licensed._


## Backup

Add line to dsm.sys (default: /opt/tivoli/tsm/client/ba/bin/dsm.sys). /dev is not backed up by default, this will create a separate filespace which can be restored:

    echo "virtualmountpoint /dev" >> /opt/tivoli/tsm/client/ba/bin/dsm.sys
    
  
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
2. Boot into the recovery environment using the ISO. X-Windows based linux recovery environment is recommended. Automatic recovery wizard is recommended.
3. Provide the following TSM server information:
     - Server address
     - Port
     - Node name
     - Password
4. Configure network
5. Read configuration data from backup
     - Get configuration
     - Click next to start the recovery process 
     - Confirm partition settings
6. Reboot into recovered OS  
