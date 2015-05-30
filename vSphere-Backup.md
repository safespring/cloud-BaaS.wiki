Backup of virtual machines in vSphere can be done in three different ways.  

1. Treat it as a physical machine.  Use the normal TSM BA client.
2. Do a snapshot backup of the virtual machine  (VMDK file).  This can be done with the normal BA client. This method only support the most primitive snapshot backups  (full backup and restore of the VM) 
3. Use TSM for Virtual Environment (TSM4VE).  TSM4VE is an advanced method of backing up vSphere 