A project carves out a set of resources for a tenant. A project requires a resource ticket, and the project can consume all or part of the resources defined by its resource ticket. For each resource limit defined by the ticket, you specify a limit for that resource when creating the project. 

To create a project, you must be logged in as a tenant administrator or a project user.

### Project Commands

You can use the `photon project` command to create and manage projects: 

	photon project -h
	NAME:
	   photon project - options for project
	USAGE:
	   photon project command [command options] [arguments...]
	COMMANDS:
	   create		Create a new project
	   delete		Delete project with specified id
	   show			Show project info with specified id
	   get			Get project in config file
	   set			Set project in config file
	   list			List all projects
	   tasks		List all tasks related to the project
	   set_security_groups	Set security groups for a project
	   help, h		Shows a list of commands or help for one command

The `photon project create` command includes the following options: 

	photon project create -h
	NAME:
	   photon project create - Create a new project
	USAGE:
	   photon project create [command options] [arguments...]
	OPTIONS:
	   --name, -n 			Project name
	   --limits, -l 		Project limits(key,value,unit)
	   --percent, -p "0"		Project limits(percentage of resource-ticket)
	   --tenant, -t 		Tenant name for project
	   --resource-ticket, -r 	Resource-ticket name for project
	   --security-groups, -g 	Security Groups for project  


### Example of How To Create a Tenant and a Project

A project is tied to a tenant. A tenant is a unit of administrative control allocated a pool of resources for projects, such as a Kubernetes cluster. The following sequence of commands creates a tenant, gives it a pool of resources, and creates a project with a ticket to use all the resources in the pool.

	photon tenant create plato
	photon resource-ticket create --tenant "plato" --name "plato-resources" 
	   --limits "vm.memory 100 GB, vm.cpu 100 COUNT, vm 100 COUNT, 
	   persistent-disk 100 COUNT, persistent-disk.capacity 200 GB" 
	photon project create --tenant "plato" --name "plato-prjt" 
	   --resource-ticket "plato-resources" 
	   --limits "vm.memory 100 GB, vm.cpu 100 COUNT, vm 100 COUNT, 
	   persistent-disk 100 COUNT, persistent-disk.capacity 200 GB"

Many `photon` subcommands take place in the context of a tenant or a project. To simplify commands for working with a tenant or a project, you can set each to persist as your default. Here's an example: 

	photon tenant set "plato"
	photon project set "plato-prjt"

Photon saves the values that you supply for the `set` command in the file named `.photon` in your home directory. To change your default project or tenant, run the `set` command again with a new tenant or project name.

