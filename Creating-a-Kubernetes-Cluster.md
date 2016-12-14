To demonstrate the power of Photon Controller, this article takes you on a tour of system commands that culminates in running an application in a container on Kubernetes. 

Deploying a Kubernetes cluster involves two main steps:  creating resources for a tenant and spinning them up into a cluster with the `photon cluster create` command. In Photon Controller, the following primitives are the building blocks of clusters: 

* Images
* Virtual machines
* Disks
* Resource tickets

## Requirements

Creating a Kubernetes cluster carries the following requirements: 

* A static IP address to assign as the master IP address of the cluster.
* A static IP address for an etcd node in the cluster.
* The [Kubernetes image](https://github.com/vmware/photon-controller/releases) for Photon Controller.

The instructions assume that you are using a Linux workstation connected to a deployment of Photon Controller on ESXi. You can also use a Mac or Windows workstation, but you will have to adapt some of the commands to your operating system and environment.

For information about photon commands, subcommands, and options, see the help for the Photon CLi on your Linux workstation; examples: 

	photon --help
	photon resource-ticket create --help
	photon cluster create -h

## Obtaining, Uploading, and Enabling the Kubernetes Image

Download the Kubernetes image for Photon Controller from the following URL to the workstation on which you are running the Photon Controller command-line utility: 

[https://github.com/vmware/photon-controller/releases](https://github.com/vmware/photon-controller/releases)

The Kubernetes image is packaged as an OVA; it has a file name that looks like this, though the version and build numbers might be different: 

    kubernetes-1.4.3-pc-1.1.0-5de1cb7.ova

Upload the the Kubernetes image to Photon Controller by running the following commands, replacing the variables with the IP address of the load balancer for the Photon Controller management plane:   

	photon target set http://<mgt-ip-address>:9000
	photon image create kubernetes-1.4.3-pc-1.1.0-5de1cb7.ova -n kube1 -i EAGER

The upload takes a few minutes. When it finishes, enable the image by obtaining its ID with the `photon image list` command and using it to replace the variable in the `enable-cluster-type` command:

	photon image list
	photon deployment enable-cluster-type -k KUBERNETES -i <Kubernetes_image_ID>

## Creating a Tenant and a Project

A tenant is a unit of administrative control allocated a pool of resources for projects, such as a Kubernetes cluster. The following sequence of commands creates a tenant, gives it a pool of resources, and creates a project with a ticket to use all the resources in the pool.

	photon tenant create plato
	photon resource-ticket create --tenant "plato" --name "plato-resources" --limits "vm.memory 100 GB, vm.cpu 100 COUNT, vm 100 COUNT, persistent-disk 100 COUNT, persistent-disk.capacity 200 GB" 
	photon project create --tenant "plato" --name "plato-prjt" --resource-ticket "plato-resources" --limits "vm.memory 100 GB, vm.cpu 100 COUNT, vm 100 COUNT, persistent-disk 100 COUNT, persistent-disk.capacity 200 GB" 
	photon tenant set "plato"
	photon project set "plato-prjt"

## Creating Resources for Use in the Cluster

The following sequence of commands provisions some resources for the cluster. For more information, see [Flavors](https://github.com/vmware/photon-controller/wiki/Flavors).

	photon -n flavor create --name "vm-basic" --kind "vm" --cost "vm 1 COUNT, vm.cpu 2 COUNT, vm.memory 2 GB" 
	photon -n flavor create --name "disk-eph" --kind "ephemeral-disk" --cost "ephemeral-disk 1 COUNT"
	photon -n flavor create --name "disk-persist" --kind "persistent-disk" --cost "persistent-disk 1 COUNT"

The following command creates a small VM that you'll use when you create the Kubernetes cluster. If you are setting up a Kubernetes cluster for production purposes in an environment without memory constraints, you can omit this command. 

    photon flavor create --name cluster-small -k vm --cost "vm 1 COUNT, vm.cpu 1 COUNT, vm.memory 2 GB"

<!-- THESE are there by default, but if you somehow deleted them ...
photon -n flavor create --name "cluster-master-vm" --kind "vm" --cost "vm 1 COUNT, vm.cpu 4 COUNT, vm.memory 4 GB"
photon -n flavor create --name "cluster-other-vm" --kind "vm" --cost "vm 1 COUNT, vm.cpu 1 COUNT, vm.memory 2 GB"
photon -n flavor create --name "cluster-vm-disk" --kind "ephemeral-disk" --cost "ephemeral-disk 1 COUNT"
-->

## Setting Up a Network for Use with the Cluster

	photon network create --name "vm-network" -portgroups "VM Network" 

From the output of the `photon network create` command, note the network ID and then use it to set the default network in the following command:

	photon network set-default <network_ID>


## Creating the Kubernetes Cluster

You are now ready to create a Kubernetes cluster by running the following command. Replace the example IP addresses with those from your ESXi and network environments. The IP address for the `master-ip` option should contain the static IP address that you want to assign to the Kubernetes cluster. The `etcd` option should also contain a static IP address.

    photon cluster create -n kube-socrates -k KUBERNETES --master-ip 203.0.113.208 --etcd1 203.0.113.209 --container-network 10.2.0.0/16 --dns 203.0.113.1 --gateway 203.0.113.253 --netmask 255.255.0.0 -c 1 --vm_flavor cluster-small 


The `photon cluster create --help` command shows descriptions of the options' values. Here's an truncated sample of its output: 

	   --name, -n 			Cluster name
	   --type, -k 			Cluster type (accepted values are KUBERNETES, MESOS, or SWARM)
	   --dns 			VM network DNS server IP address
	   --gateway 			VM network gateway IP address
	   --netmask 			VM network netmask
	   --master-ip 			Kubernetes master IP address (required for Kubernetes clusters)
	   --container-network 		CIDR representation of the container network, e.g. '10.2.0.0/16' (required for Kubernetes clusters)
	   --etcd1 			Static IP address with which to create etcd node 1 (required for Kubernetes and Swarm clusters)

## Checking the Cluster's Resources and Status

After provisioning the cluster and its resources, you can log in to the Photon Controller web interface to check them out: 

    http://<ip-address-of-load-balancer-or-mgt->

You can move through the web UI to examine the tenant who owns the project running Kubernetes: 

![A Tenant in Photon Platform](images/tenant-plato.png)

In the list of projects, you can click the tenant's project to view information about it: 

![A Project in Photon Platform](images/project-plato.png)

And once you've reached the project, you can click `Clusters` and then click the name of a cluster to view its settings: 

![A Kubernetes Cluster](images/kube1-cluster.png)




## Opening the Kubernetes Dashboard

To open the Kubernetes web interface in a browser, go to the  following URL:

	http://<ip-address-of-kubernetes-master>:8080

Now you're ready to load and run an application in your Kubernetes cluster. See [deploying an application](https://github.com/vmware/photon-controller/wiki/Deploy-Kubernetes#deploy-app-to-cluster) on the Kubernetes cluster.

