# Tivoli Storage Manager Installation

## Download

- [IBM Tivoli Storage Manager (TSM) Client TLS download (all versions)](https://www3.software.ibm.com/storage/tivoli-storage-management/patches/client/)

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
