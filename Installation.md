# TSM Installation

## Download

Download TSM client software from the following repos. IPnett mirrors the software for better download speeds:
- IBM Tivoli Storage Manager (TSM) Client (release) - [\[IBM Software\]](https://www3.software.ibm.com/storage/tivoli-storage-management/maintenance/client/) - [\[IPnett mirror, Stockholm\]](https://api.cloud.ipnett.se/dist/tsm/mirror/maintenance/storage/tivoli-storage-management/maintenance/client/)
- IBM Tivoli Storage Manager (TSM) Client (patches) - [\[IBM Software\]](https://www3.software.ibm.com/storage/tivoli-storage-management/patches/client/) - [\[IPnett mirror, Stockholm\]](https://api.cloud.ipnett.se/dist/tsm/mirror/patches/storage/tivoli-storage-management/patches/client/)

## Windows 
(Tested on Windows 2008 64-bit R2 SP1)

Required files:
 - [TSM_CLIENT_7.1.1_WIN_ML.exe](https://api.cloud.ipnett.se/dist/tsm/mirror/maintenance/storage/tivoli-storage-management/maintenance/client/v7r1/Windows/x64/v711/TSM_CLIENT_7.1.1_WIN_ML.exe)
 - [IPnett BaaS Root CA](https://api.cloud.ipnett.se/dist/pki/IPnett-Cloud-Root-CA.pem)
 - [Install script](https://github.com/IPnett/cloud-BaaS/raw/master/windows/bac-install-windows.bat) (Right click and 'Save as...')
 - Configuration from BaaS API:
   1. If acquired 

## RedHat Linux x86_64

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
