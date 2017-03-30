Here's how you can use the `photon network` command  to work with networks on the ESXi hosts in a Photon Controller cluster. 

With the Photon command-line utility, you can view the options of the `photon network` command like this: 

	photon network --help
	NAME:
	   photon network - options for network
	USAGE:
	   photon network command [command options] [arguments...]
	COMMANDS:
	   create	Create a new network
	   delete	Delete a network
	   list		List networks
	   show		Show specified network
	   set-default	Set default network
	   help, h	Shows a list of commands or help for one command
	OPTIONS:
	   --help, -h	show help

### Networks in the Context of Multitenancy

In Photon Controller, there can be multiple tenants. Each tenant can have multiple projects, and each project can have multiple VMs. A project can have multiple subnets, including a default subnet. A virtual machine can be associated with a subnet when you create the VM; otherwise, the VM is  associated with the default subnet.  


### Checking the Default Network

With a typical installation of Photon Controller, there is one default network, usually `VM Network`. You can check for a default network by running the following command: 

	photon network list
	ID                     Name        State  PortGroups    Descriptions         IsDefault
	f858e2fd5437c42096940  vm-network  READY  [VM Network]  photon network list  true
	Total: 1

And then you can view more information about it by citing its ID: 

	photon network show f858e2fd5437c42096940
	Network ID: f858e2fd5437c42096940
	  Name:        vm-network
	  State:       READY
	  Description: photon network list
	  Port Groups: [VM Network]
	  Is Default: true

### Creating a New Network

Adding a new network and associating it with a Photon Controller project can set aside networking resources for the project's virtual machines and their users.

To create a network in the Photon Platform web interface, on the `Cloud` page, click `Networks` and then click  `New Network`: 

![Adding a Network](images/network-add.png)

You can also add a new network by running the `photon network create` command. It interactively prompts you to enter the name, description, and port groups of the network that you want to create. Photon Controller assigns an ID to the network. 

Here is the usage information for the `photon network create` command: 

	photon network create --help
	NAME:
	   photon network create - Create a new network
	USAGE:
	   photon network create [command options] [arguments...]
	OPTIONS:
	   --name, -n 		    Network name
	   --description, -d 	Description of network
	   --portgroups, -p 	PortGroups associated with network (only for physical network)
	   --routingType, -r 	Routing type for network (only for software-defined network). 
	                        Supported values are: 'ROUTED' and 'ISOLATED'
	   --size, -s 		    Size of the private IP addresses (only for software-defined network)
	   --staticIpSize, -f 	Size of the reserved static IP addresses 
	                        (only for software-defined network)
	   --projectId, -i 	ID of the project that network belongs to 
	                        (only for software-defined network)

### Setting the Default Network

Once a network is created, you can set it as your default by citing its ID; example: 

	photon network set-default f858e2fd5437c42096940
	Are you sure [y/n]? y
	SET_DEFAULT_NETWORK completed for 'subnet' entity f858e2fd5437c42096940




