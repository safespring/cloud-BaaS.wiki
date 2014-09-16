# Tivoli Storage Manager Installation

## Linux x86_64

Download RPMs from the [IBM website](https://www-01.ibm.com/support/docview.wss?uid=swg24038141).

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
