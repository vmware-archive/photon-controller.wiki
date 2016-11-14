## Creating a Virtual Machine from an Image

You create a virtual machine by specifying an image, a name, a flavor, and an ephemeral boot disk. Unlike persistent disks, which must be created before they can be attached to a VM, ephemeral disks are created when the VM is created and discarded when the VM is removed.

When you create a VM, you combine an image and a flavor (CPU and memory resource limits) with an ephemeral boot disk. You can attach other disks to the VM during or after creation. 


To create a VM in interactive mode, use the `photon vm create` command with no options. The command prompts you for the VM name, flavor, and source image ID. Example: 

photon vm create 
VM name: vm-1 VM 
flavor: core-100 
Image id: 5889ea6b-20ca-4706-99e8-f87096d2c274 
Disk 1 (ENTER to finish): 
Name: disk-1 
Flavor: core-100 
Boot disk? [y/n]: y 

Disk 2 (ENTER to finish): 
Name: 
Creating VM: vm-1 (core-100) 
Source image id: 5889ea6b-20ca-4706-99e8-f87096d2c274 
Disks: 1: disk-1, core-100, boot 
Are you sure? y 
VM 'bac117cb-fc32-46e0-abcd-999199c6b6d5' created 

You can also supply all this information when you run the `photon vm create` command in non-interactive mode (`-n`). Example:

	photon vm create -n vm-1 -f core-100 -d "disk-1 core-100 boot=true" 
	-i 5889ea6b-20ca-4706-99e8-87096d2c274
	{:name=>"vm-1"} 
	Creating VM: vm-1 (core-100) 
	Source image id: 5889ea6b-20ca-4706-99e8-f87096d2c274
	Disks: 1: disk-1, core-100, boot


## Get Information about VMs

Get a list of all the VMs in your project: 

	photon vm list

Get information about a VM: 

	photon vm show ID
	photon vm show bac117cb-fc32-46e0-abcd-999199c6b6d5

You can use the `photon vm networks` command to get more information about a VM's network connections:

	photon vm networks 3db6bd84-4fe2-413f-b502-f60f75f74f2d

