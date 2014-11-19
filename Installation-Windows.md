# Microsoft Windows (64-bit)

_This document describes how to **manually** install IBM TSM on Windows Windows (64-bit)._
(Tested on Windows 2008 64-bit R2 SP1)

Required files - (Right click and 'Save as...'):
 - [7.1.1.0-TIV-TSMBAC-WinX64.exe](https://api.cloud.ipnett.se/dist/tsm/mirror/maintenance/storage/tivoli-storage-management/maintenance/client/v7r1/Windows/x64/v711/7.1.1.0-TIV-TSMBAC-WinX64.exe)
 - [IPnett Root CA installer](https://raw.githubusercontent.com/IPnett/cloud-BaaS/master/pki/IPnett-Cloud-Root-CA-win64.bat)

### Procedure

1. Download the required files according to above into a temporary folder

2. Run 7.1.1.0-TIV-TSMBAC-WinX64.exe to install the program and *hold* at the following point: 
![Tivoli Storage Manager Client - InstallShield Wizard](http://cloud.ipnett.se/static/png/TSMBAC_ISWizard.png)

    2a. The installation process will by default require a reboot, due to the installation of a couple of VC redistributables.

    2b. If a reboot is unpleasant, at the above decision point, jump to the _"Circumvent reboot during install"_ section below.

    2c. Resume the installation, choose Typical installation and accept the UAC pop-up that comes up, "IBM manager".
    2d. After installation, answer 'No' to the reboot question.

3. In a command prompt with elevated privileges, execute the "IPnett Root CA installer", `IPnett-Cloud-Root-CA-win64.bat`, to install the IPnett BaaS CA into the GSK (IBM crypto kit) trust database.

4. Create a backup client node via the BaaS API, and save the node password for future reference. `perl ipnett-baas.pl create node <fqdn> <costcenter> <flags>`

5. Retrieve client node configuration and password from the BaaS API, and unpack the `dsm.opt` file into `C:\Program Files\Tivoli\TSM\baclient\`. `perl ipnett-baas.pl get node <nodename> config`

6. Set the client's password.  In `C:\Program Files\Tivoli\TSM\baclient`, enter `dsmc set password <PASSWORD> <PASSWORD> <PASSWORD>`

7. E.g invoke client: `dsmc`.  Then to do full incremental on entire system: `i` for incremental.

8. Setup scheduling: _To be written_.

### Circumventing reboot during install

On Windows x64, *all* of the below packages are required to install.

    :: Start command prompt
    :: To avoid UAC questions, run the prompt as administrator.
    c:
    cd C:\tsm_images\TSM_BA_Client\ISSetupPrerequisites
    :: vcredist-x86 C++ 2010 v 10.0.40219.1
    "{270b0954-35ca-4324-bbc6-ba5db9072dae}\vcredist_x86.exe" /q /c:"msiexec /i vcredist.msi /qn"
    :: if command prompt wasn't run as administrator, accept the UAC question that pops up
    :: vcredist-x86 C++ 2012 v 11.0.51106
    "{270b0954-35ca-4324-bbc6-ba5db9072dae}\vcredist_x86.exe" /q /c:"msiexec /i vcredist.msi /qn"
    :: if command prompt wasn't run as administrator, accept the UAC question that pops up
    :: vcredist_x64 C++ 2012 v 11.0.51106
    {7f66a156-bc3b-479d-9703-65db354235cd}\vcredist_x64.exe /q /c:"msiexec /i vcredist.msi /qn"
    :: if command prompt wasn't run as administrator, accept the UAC question that pops up
    :: close the command prompt and return to the installation procedure above
