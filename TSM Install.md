# TSM Installation

## Download

- [IBM Tivoli Storage Manager (TSM) Client version 7.1.1](https://www-01.ibm.com/support/docview.wss?uid=swg24038141)

IPnett recommends authenticated (TLS) download from:

- [IBM Tivoli Storage Manager (TSM) Client (release)]
(https://www3.software.ibm.com/storage/tivoli-storage-management/maintenance/client/v7r1/Linux/LinuxX86/BA/v711/)
- [IBM Tivoli Storage Manager (TSM) Client (patches)](https://www3.software.ibm.com/storage/tivoli-storage-management/patches/client/)

## Linux x86_64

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
