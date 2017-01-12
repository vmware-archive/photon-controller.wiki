There are numerous helpful commands that can be used to interact with clusters
created on Photon Controller.

* List cluster: `photon cluster list`
* View cluster details: `photon cluster show <cluster_uuid>`
* Show cluster VMs: `photon cluster list_vms <cluster_uuid>`
* Deleting cluster: `photon cluster delete <cluster_uuid>`

For additional commands and more information, run the following command: 

	photon cluster --help

You can also view the help for the subcommands; example: 

	photon cluster show -h

Here's the output of `photon cluster --help`: 

	photon cluster --help
	NAME:
	   photon cluster - Options for clusters
	USAGE:
	   photon cluster command [command options] [arguments...]
	COMMANDS:
	   create		Create a new cluster
	   show			Show information about a cluster. 
	   list			List clusters
	   list_vms		List the VMs associated with a cluster
	   resize		Resize a cluster
	   delete		Delete a cluster
	   trigger-maintenance	Start a background process 
	                       to recreate failed VMs in a cluster
	   cert-to-file	Save the CA Certificate to a file with the 
	                       specified path if the certificate exists
	   help, h		Shows a list of commands or help for one command
	OPTIONS:
	   --help, -h	show help

