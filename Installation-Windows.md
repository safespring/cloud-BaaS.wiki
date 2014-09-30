# Microsoft Windows

_This document describes how to manually install IBM TSM on Windows Windows (64-bit)._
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
