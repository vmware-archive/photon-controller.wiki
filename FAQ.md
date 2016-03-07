Here we'll cover Frequently Asked Questions (FAQs). For troubleshooting topics, please see [this](Troubleshooting) wiki page.

# Basic Concepts
## What is a tenant?
Photon Controller is a multi-user system that abstracts physical resources and allocates them across on behalf of users of the platform.

The tenant is allocated a pool of resources that can be consumed by users of this tenant. This pool is created through [resource tickets](FAQ#what-is-a-resource-ticket). The process of provisioning resources to users is as follows:

* Create tenant
* Create resource tickets with a fixed amount of CPU and RAM
* Create projects that allocate resources from the pool of tenant resources

## What is a project?
A project is a way to allocate the pool of resources assigned to a [tenant](FAQ#what-is-a-tenant) through [resource tickets](FAQ#what-is-a-resource-ticket).

Tenant administrators create projects based on a resource ticket, and can impose project-specific limits on ticketed resources. A project can be granted the right to use all or part of a ticket's resources.

A tenant can have many projects.

Project users can create VMs and disks by paring images with flavors.

## What is a resource ticket?
A resource ticket is the mechanism for allocated specific pools of resource (ie. CPU, RAM) to [tenants](FAQ#what-is-a-tenant) and [projects](FAQ#what-is-a-project).

## Tenants, Resources and Resource Tickets
A tenant is a unit of administrative control. A system administrator creates tenants and tenant administrators, and uses resource tickets to limit consumption of resources:
* VMs
* VM memory
* VM CPU capacity

Limits for each class of resource are defined as a tuple that includes a key, a value and a unit.

Key       | Value (type) | Unit  | Description
--------- | ------------ | ----- | -----------
vm        | integer      | COUNT | The number of Virtual Machines that can be created by all projects using this ticket
vm.memory | integer      | GB    | The amount of virtual memory, in gigabytes, that can be consumed by all virtual machines in all projects using this ticket
vm.cpu    | integer      | COUNT | The number of virtual CPU cores that can be consumed by all virtual machines in all projects using this ticket

A resource ticket is scoped to a singe tenant, persists for the life of the tenant, and is removed when the tenant is deleted.

## Images & Flavors
### Images
An image represents a category of virtual machine or disk. You can create an image by uploading an OVA, vmdk, or ISO file to the system's shared image store. You can also create an image by capturing an instance of a powered-off VM or unattached disk. The system administrator typically provisions the system with a variety of images to share across all tenants.

Tenants can also create images of their own that are not shared with other tenants. An image does not include any information about the resources the virtual machine or disk consumes. Before you can use a VM or disk image, a system administrator must create one or more flavors of the appropriate kind.

### Flavors
A flavor is a named collection of settings for a VM or disk image. Flavors are specified with tuples similar to the ones used in creating resource tickets. To create VM or disk, you must specify both an image and a flavor.

## Why do I need base images?
To create clusters in Photon Controller, you must use a base image that's been designed to support the framework you want to use. These base images bootstrap the type of cluster that you're aiming to create.

# Networking
## Do I have to change Fusion / Workstation networking?
If using the pre-build Fusion / Workstation OVA, the NAT network **must** be addressed as **192.168.209.0/24**. This is because the OVA includes a prescriptive pre-built install of Photon Controller.

Depending on your version of Fusion or Workstation, you may have the ability to add a second NAT network (in lieu of tinkering with the existing vmnet8 network).

Please check the VMware Fusion / Workstation documentation for more details.

## Modify Fusion Networking
For your convenience, the following commands *may* work on your version of Fusion:

```
sudo vmnet-cfgcli vnetcfgadd VNET_7_DHCP yes && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_HOSTONLY_NETMASK 255.255.255.0 && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_HOSTONLY_SUBNET 192.168.209.0 && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_VIRTUAL_ADAPTER yes && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_NAT yes && \
sudo vmnet-cli --configure && \
sudo vmnet-cli --stop && \
sudo vmnet-cli --start
```

## Modify Workstation Networking
You can modify the Workstation networking easily:

* Edit → Virtual Network Editor
* Select vmnet8 → change subnet to **192.168.209.0**

## Network Addressing
The configured **192.168.209.0/24** network is split into two subnets (the upper and lower half of the /24 network), and used for different purposes:

Type           | CIDR               | Address Range
-------------- | ------------------ | -------------------
Static         | 192.168.209.0/25   | 192.168.209.3 - 127
Dynamic / DHCP | 192.168.209.128/25 | 192.168.209.129 - 254

## Why can't I use DHCP on my Management Network?
Photon Controller uses a highly-distributed key/value store called [Zookeper](https://zookeeper.apache.org/) to keep track of all nodes in the management cluster.

For example, if you have two single management nodes (say, Node A and B) and later add another node (Node C). Node C, when we first bring it online, can look up the other management nodes in the cluster by quering Zookeper, which has records indicating the management cluster consists of Nodes {A,B}.

DHCP, by its very nature, is dynamic. Thus if a management node changes address, Zookeeper's records would be inaccurate. This would likely result in management cluster failure.

# Uninstallation
## Removing agent VIB
When a host is made available for CLOUD VMs via the `photon create host` command, the Controller will install a VIB on the ESXi host.

The VIB is a Controller Agent and will attempt to register itself to on the IP and port of the Control plane (in the case of Fusion / Workstation installations, 192.168.209.29).

If you remove the Controller VM and re-deploy it, you must also remove the VIB.

Failure to follow this proceedure may present itself through random internal errors. Follow the steps below to remove the VIB from your ESXi hosts:
* `ssh root@<esxi_host>`
* `esxcli software vib list | grep photon-controller-agent` to confirm the VIB is installed
* `esxcli software vib remove -n photon-controller-agent`

# Interacting with System
## Change resources used by clusters with flavors
You can use to change the resources used by your clusters.

You first create a new flavor with a CPU and memory specifications; you then add the flavor to your `cluster create` command.

Below we include an example of how to deploy a 2-worker node Mesos cluster with 2 CPUs and 512MB of RAM on each node. (note that when under 1GB, RAM must be a power of 2)

* Create flavor using CLI: `photon flavor create`
```
Flavor name: small-mesos
Flavor kind (persistent-disk, ephemeral-disk, or vm): vm
Limit 1 (Enter to finish)
Key: vm.cpu
Value: 2.0
Unit: COUNT
Limit 2 (Enter to Finish)
Key: vm.memory
Value: 512
Unit: MB
```

We can then make a slight modifcation to the Mesos cluster command that we used in the [Mesos deployment](deploy-mesos) documentation.

`photon cluster create -n Mesos2 -k MESOS --dns 192.168.209.2 --gateway 192.168.209.2 --netmask 255.255.255.0 --zookeeper1 192.168.209.51  -s 2 --vm_flavor small-mesos`

The original `cluster create` command used 512MB for the Master VM, and 256MB for all other nodes. Using the new flavor created above, however, each of our Mesos VMs will take 512MB of memory.
