# Microsoft Windows

_This document describes how to **manually** install IBM TSM on Windows Windows (64-bit)._
(Tested on Windows 2008 64-bit R2 SP1)

Required files - (Right click and 'Save as...'):
 - [7.1.1.0-TIV-TSMBAC-WinX64.exe](https://api.cloud.ipnett.se/dist/tsm/mirror/maintenance/storage/tivoli-storage-management/maintenance/client/v7r1/Windows/x64/v711/7.1.1.0-TIV-TSMBAC-WinX64.exe)
 - [IPnett Root CA installer](https://raw.githubusercontent.com/IPnett/cloud-BaaS/master/pki/IPnett-Cloud-Root-CA-win64.bat)

### Procedure

1. Download the required files according to above into a temporary folder
2. Run 7.1.1.0-TIV-TSMBAC-WinX64.exe to install the program.

    2a. It requires a couple of VC redistributables to be installed, and if installing those now, it will require a reboot before resuming. 
    2b. This is circumventable if unpleasant, see below.

3. Bring up a command prompt, and install the PEM-file into the GSK database [completeme]
4. Create a backup client node via the BaaS API, and note down the node password.
5. Retrieve client node configuration and password from the BaaS API, and unpack the `dsm.opt` file into `C:\Program Files\Tivoli\TSM\baclient\`
6. [last steps, completeme]

### Circumventing reboot during install

    foo
    # Start command prompt
    c:
    cd C:\tsm_images\TSM_BA_Client\ISSetupPrerequisites
    # vcredist-x86 C++ 2012 v 11.0.51106
    {270b0954-35ca-4324-bbc6-ba5db9072dae}\vcredist_x86.exe
    # vcredist_x64 C++ 2012 v 11.0.51106
    {7f66a156-bc3b-479d-9703-65db354235cd}\vcredist_x64.exe
   

