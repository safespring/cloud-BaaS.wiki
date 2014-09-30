# TSM Installation

## Download

Download TSM client software from the following repos. IPnett mirrors the software for better download speeds:
- IBM Tivoli Storage Manager (TSM) Client (release) - [\[IBM Software\]](https://www3.software.ibm.com/storage/tivoli-storage-management/maintenance/client/) - [\[IPnett mirror, Stockholm\]](https://api.cloud.ipnett.se/dist/tsm/mirror/maintenance/storage/tivoli-storage-management/maintenance/client/)
- IBM Tivoli Storage Manager (TSM) Client (patches) - [\[IBM Software\]](https://www3.software.ibm.com/storage/tivoli-storage-management/patches/client/) - [\[IPnett mirror, Stockholm\]](https://api.cloud.ipnett.se/dist/tsm/mirror/patches/storage/tivoli-storage-management/patches/client/)

## Windows 
(Tested on Windows 2008 64-bit R2 SP1)

Required files - (Right click and 'Save as...'):
 - [7.1.1.0-TIV-TSMBAC-WinX64.exe](https://api.cloud.ipnett.se/dist/tsm/mirror/maintenance/storage/tivoli-storage-management/maintenance/client/v7r1/Windows/x64/v711/7.1.1.0-TIV-TSMBAC-WinX64.exe)
 - [Install script](https://github.com/IPnett/cloud-BaaS/raw/master/windows/bac-install-windows.bat) 
 - Configuration from BaaS API:
   1. If acquired 
   2. 

### Procedure

1. Download the required files according to above into a temporary folder
2. Run the 7.1.1.0-TIV-TSMBAC-WinX64.exe file to extract files to C:\tsm_images
3. Create a backup client node via the BaaS API, and note down the node password.
4. Retrieve client node configuration and password from the BaaS API.
5. Start a command prompt as administrator (i.e. right-click on "Command Prompt" in the start menu).
6. Move yourself to the download folder from step 1.
7. Run [TBC]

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