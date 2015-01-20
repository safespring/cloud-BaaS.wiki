# RedHat Linux (64-bit)

_This document describes how to manually install IBM TSM on RedHat Enterprise Linux (64-bit)._


## 1. Fetch TSM installation files:

In this example, files are fetched from the IPnett TSM mirror.

    wget https://api.cloud.ipnett.se/dist/tsm/mirror/maintenance/storage/tivoli-storage-management/maintenance/client/v7r1/Linux/LinuxX86/BA/v711/7.1.1.0-TIV-TSMBAC-LinuxX86.tar

## 2. Unpack installation files

    tar xf *-TIV-TSMBAC-LinuxX86.tar

## 3. Install IBM GSKIT and TSM

    rpm -Uvh gsk*.linux.x86_64.rpm
    rpm -Uvh TIVsm-API64.x86_64.rpm
    rpm -Uvh TIVsm-BA.x86_64.rpm

## 4. Add the IPnett BaaS CA to the TSM Trust database

    wget https://raw.githubusercontent.com/IPnett/cloud-BaaS/master/pki/IPnett-Cloud-Root-CA.sh
    wget https://raw.githubusercontent.com/IPnett/cloud-BaaS/master/pki/IPnett-Cloud-Root-CA.pem
    wget https://raw.githubusercontent.com/IPnett/cloud-BaaS/master/pki/IPnett-Cloud-Legacy-CA.pem
    sh ./IPnett-Cloud-Root-CA.sh

## 5. Install TSM configuration files

The TSM configuration files are unique to each node, and can be generated via the BaaS API.
Place the two files at this location:

- /opt/tivoli/tsm/client/ba/bin/dsm.sys
- /opt/tivoli/tsm/client/ba/bin/dsm.opt

## 6. Initialize TSM

When you start the TSM client for the first time, you will be prompted for your password. If you get asked for the nodename, accept the default which is configured in dsm.sys already (see previous step).

    dsmc query session

## 7. Enable TSM autostart

    chkconfig --add dsmcad