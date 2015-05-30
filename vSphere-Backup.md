Backup of virtual machines in vSphere can be done in three different ways.  

1. Treat it as a physical machine.  Use the normal TSM BA client.
2. Do a snapshot backup of the virtual machine  (VMDK file).  This can be done with the normal BA client. This method only support the most primitive snapshot backups  (full backup and restore of the VM) 
3. Use TSM for Virtual Environment (TSM4VE).  TSM4VE is an advanced method of backing up vSphere 

In order to use method 2 you have to do some extra steps to configure the client.

*  The machine that runs the BA-client should **not** be the server that is to be backed up. Install the BA-client on another server.  This server can be a virtual machine, or a physical server.  The recomendation is to use a virtual machine.
* The server that runs the BA-client has to be able to communicate with both the ESX-server(s) and the vCenter machine.  It doesn't have to talk to the server (VM) that is backed up.
* The BA-client has to have some optional software installed.  When installing the TSM BA-client use the "custom install" and add "VMware vStorage API runtime files"
* Use the normal BaaS dsm.opt  (from portal/API) and start the BA-client.
* Click "Edit" - "Client preferences" and choose "VM backup". 
* Insert the vCenter host name and the userid and password for vSpehere.  
* click OK

* Now you can backup any VM within your cluster (not the vCenter or the machine that you are running the BA-client on).  In the GUI there is meny on the top  "Actions" - "Backup VM".  The command line way is "dsmc backup vm {VMNAME}"

In order to use method 3 the setup is more complex. Please contact us for assistance. 

