Here's how to set up VMware NSX-T to work with Photon Controller. You must set up NSX-T before installing Photon Controller. After NSX-T is installed and configured to work with Photon Controller, you add the information about the NSX network to Photon Controller's YAML deployment file.  

## Prerequisites

* NSX-T 1.0.1. (In this document, _NSX_ refers to  NSX-T version 1.0.1.)
* Have dedicated ESXi hosts for NSX installation. The required version of ESXi is stated in the NSX Installation Guide. You cannot use the same ESXi hosts that you use for NSX for Photon Controller; after NSX is installed, you must install Photon Controller and Lightwave on separate ESXi hosts. Therefore, you will need at least 3 ESXi hosts: one for NSX, one for Photon Controller, and one for the Lightwave security system. NSX itself might require more than 1 ESXi host; see the NSX documentation. 
* Read NSX release notes.
* Read the NSX Installation Guide to understand basic NSX concepts.
* Follow chapter 5 of the NSX Installation Guide to deploy NSX Manager onto an ESXi host.
* Follow chapter 6 of the NSX Installation Guide to deploy NSX Controller onto an ESXi host.
* Follow chapter 7 of the NSX Installation Guide to deploy NSX Edge onto an ESXi host.


## References

* [NSX Release Notes](https://my.vmware.com/group/vmware/details?downloadGroup=NSX-T-101&productId=580&download=true&fileId=7849692e156c3f8c03fe1026fcdf71f0&secureParam=d31f270f22ca35a8e07f57f12f7044ec&uuId=855982f2-4ea7-4528-a9d3-d33e73a36558&downloadType=)

* [NSX Installation Guide](https://my.vmware.com/group/vmware/details?downloadGroup=NSX-T-101&productId=580&download=true&fileId=d33d34596bf407e7a9d38627b5e28bd8&secureParam=80a82a9166945717e3656ef9339dfa97&uuId=839fa748-82fe-466c-bc7a-41ffb6e6c0cf&downloadType=)

* [NSX Manager OVA](https://my.vmware.com/group/vmware/details?downloadGroup=NSX-T-101&productId=580&download=true&fileId=d8020da7874f02cdc9a2050a79e91376&secureParam=3cf13cd314e1d626122fc25b0891932b&uuId=d4138d53-b6cc-4b80-9c85-1ed61ca4ca75&downloadType=)

* [NSX Controller OVA Download](https://my.vmware.com/group/vmware/details?downloadGroup=NSX-T-101&productId=580&download=true&fileId=2a50ae926472df19041d6455caf97f50&secureParam=aefa2b873f24f564c99e2f886ebd2d11&uuId=a4e61f66-ab9f-4d2b-befc-762763df383c&downloadType=)

* [NSX Edge OVA](https://my.vmware.com/group/vmware/details?downloadGroup=NSX-T-101&productId=580&download=true&fileId=e53e7ea88aa17f8c2203669c8a60d057&secureParam=67f2568703075c75c5d3e2c7f95fd217&uuId=e0cc7729-eec2-44ce-85e0-5999eb72d3db&downloadType=)


## Overview

Before diving into the details of NSX and DHCP configuration, you need to understand the relationship between NSX, DHCP, and Photon Controller.

### Fabric Topology
In Photon Controller 1.1, a single overlay transport zone is shared by all Photon Controller cloud hosts as well as a single Edge node. The overlay transport zone provides L2 and L3 connectivity between VMs through a  logical switch and logical router.


A single VLAN transport zone is also created. The purpose of this VLAN transport zone is to provide connectivity between the logical network and the external, physical network. The Edge node joins both the overlay transport zone and VLAN transport zone.



![image](images/nsx-image15.png)



### Virtual Network Topology

A single Tier-0 router is created to provide connectivity with the external network, as well as services like NAT, DHCP Relay, etc. For each virtual network, a Tier-1 router is created to provide L3 connectivity. If the network type is ROUTED, then the Tier-1 router is connected to the Tier-0 router. A logical switch is created for each virtual network as well to provide L2 connectivity. All VMs belonging to the same virtual network are attached to the corresponding logical switch.


A single DHCP server resides in a separate virtual network, which is manually set up. The DHCP server will handle DHCP requests from every virtual network, through the DHCP relay service configured on each Tier-1 router of the corresponding network. The DHCP server needs a private IP address as well as a public IP address.


Below is an example of setup with three virtual networks:
  
![image](images/nsx-image12.png)




A single Tier-0 router is created and sits between the physical network and the virtual networks. For each virtual network created by Photon Controller, a single Tier-1 router and a single logical switch are created, as shown on the left side of the diagram. The Tier-1 router is configured with a private gateway IP address that is facing the VMs. A DHCP relay service is also attached to the gateway port, which points to the public IP address of the DHCP server. 

The user sets up the dedicated DHCP network manually before deploying Photon Controller, which is shown on the right side of the diagram. The DHCP server has a static private IP address, such as 192.168.1.1. This IP address is  accessible only inside the DHCP network, which is gated by the DHCP Tier-1 router. On the DHCP Tier-1 router, the gateway IP address is 192.168.1.253 on the gateway port. NAT rules are configured on the DHCP Tier-1 router to translate the public IP address assigned to the DHCP server to its private IP address.

## NSX Configuration

After installing NSX components, you must configure NSX before deploying Photon Controller. The following steps are required:

* Create VLAN transport zone.
* Create overlay transport zone.
* Create uplink profile.
* Create IP address pool.
* Configure Edge transport node.
* Create Edge cluster.
* Create Tier-0 router.
* Connect Tier-0 router to the external network.



### Create VLAN Transport Zone

Follow Chapter 9 of the NSX Installation Guide to create a VLAN transport zone. The name of the host switch can be arbitrary. The following screenshot provides an example:


![image](images/nsx-image02.png)




### Create Overlay Transport Zone

Follow Chapter 9 of the NSX Installation Guide to create an overlay transport zone. The name of the host switch can be arbitrary. The following screenshot provides an example:

![image](images/nsx-image17.png)

  



### Create Uplink Profile

The default uplink profile created by NSX defines a stand-by uplink, which is not supported by transport zone uplinks. Click Fabric -> Configuration -> Uplink Profiles to create a new uplink profile. For example:
  
![image](images/nsx-image08.png)



### Create IP Address Pool

The IP address pool provides internal IP addresses for NSX tunnel endpoints (i.e., ESXi hosts and Edge node). You will need to choose an internal IP address range that does not conflict with the IP addresses on the physical network.


Follow the NSX Installation Guide [Chapter 9] to create an IP address pool. 



### Configure Edge Transport Node

During NSX installation, an Edge entity automatically appears in the NSX Manager UI once the Edge is joined to the management plain. You can find the Edge entity under Fabric -> Nodes -> Edges.


  



To configure the Edge entity as a transport node, select the Edge entity, and then click Actions -> Configure as Transport Node. 

  

![image](images/nsx-image13.png)


Note that you only need to choose an IP address pool for the overlay host switch. Also note that you need to choose the corresponding vnics for each vnic. Please refer to the NSX Installation Guide on how to choose and set up NSX Edge vnics.



### Create Edge Cluster

To create an Edge cluster, click Fabric -> Configuration -> Edge Clusters. 



Click the Edit button on the right to add the Edge transport node to the cluster.
  





### Create Tier-0 Router

To create a Tier-0 router, click Routing -> Add -> Tier-0 Router. For example:

![image](images/nsx-image14.png)




Connect Tier-0 Router to External Network
To connect the Tier-0 router to the external network, you need to create a VLAN logical switch that connects the Tier-0 router. For example:


![image](images/nsx-image03.png)

  



Create a port on the Tier-0 router that connects the VLAN logical switch:
  
![image](images/nsx-image00.png)


Note that the IP address of the port needs to be an IP address that is accessible on the physical network.

Create a static route for the IP assigned to the port. Click the Tier-0 router, then click Routing -> Static Routes -> Add. Use 0.0.0.0/0 in the network field, and click Insert Row to add the gateway for the next hop.


## DHCP Configuration

To configure the DHCP server, you will need to create a dedicated virtual network in NSX to host the server. This section describes how to set up such a network as well as how to configure the DHCP server.

* Note: The ESXi host that contains your DHCP server cannot be reused as a Photon Controller cloud host.  

### Create DHCP Server Virtual Network

As illustrated in the previous diagram, the DHCP server has its dedicated virtual network. The network is composed of a Tier-1 router and a logical switch.


To create a logical switch, click Switches -> Add. For example:


![image](images/nsx-image07.png)



After creating the logical switch, create a Tier-1 router that connects the switch as well as the Tier-0 router:
  
![image](images/nsx-image09.png)


Create a logical router port that connects the Tier-1 router with the logical switch. Note that we chose 192.168.1.253/24 as the gateway IP address because the default private IP address of the DHCP server is 192.168.1.1. Change the IP address to match your environment.


![image](images/nsx-image18.png)






You will need to enable route advertisement so that other Tier-1 routers can reach the DHCP server. Click Routing -> Route Advertisement -> Edit, and enable all settings.

![image](images/nsx-image16.png)




Finally, create the NAT rules to map the public IP address to the private IP address. You will create a DNAT rule that maps your DHCP server's private IP address (Translated IP) to its public IP address (Destination IP).You will also create a SNAT rule that is the reserve of the DNAT rule (private IP address as Source IP and public IP address as Translated IP). Note that you will need to configure your physical router’s routing table. The routing table needs to route traffic to the public IP address through the VLAN IP address you configured in the previous [Connect Tier-0 Router to External Network] section. 

### Deploy DHCP Server

Download the `dhcp-ova.ova` image file from the Photon Controller GitHub [downloads page](https://github.com/vmware/photon-controller/releases) to deploy the DHCP server. Deploy the OVA file to an ESXi host. VMware recommends that you deploy the DHCP server on a separate host, though you can share the same host on which NSX Manager is installed. Note that during the deployment step for setting up the vnic of the DHCP VM, you should choose the NSX logical switch from the drop-down menu to connect the vnic.


Once deployed, before powering on the DHCP server, you need to add a CD-ROM to the VM and attach the `seed-dhcp-vm.iso` file to the CD-ROM. You can obtain the seed ISO on the Photon Controller [downloads page](https://github.com/vmware/photon-controller/releases). If you did not add a CD-ROM and attach the seed ISO when you deployed the OVA, you can power off the DHCP server, add a CD-ROM drive to the VM, attach the seed ISO to it, and then power on the VM again. 

The seed ISO automatically configures the VM’s network settings and starts the daemon services. By default the private IP address of the DHCP server is set to 192.168.1.1. If you want a different private IP, you can log into the DHCP server VM, modify `/etc/systemd/network/10-static-<interface>.network`, and restart the network interface.

  


## Deploy Photon Controller

You need to supply the NSX metadata to the Photon Controller deployment when virtual network is enabled. The following fields need to be specified under the `deployment` section of Photon Controller's YAML file used for deployment:


	sdn_enabled: true
	network_manager_address: NSX Manager IP address.
	network_manager_username: NSX Manager admin username.
	network_manager_password: NSX Manager admin password.
	network_top_router_id: ID of Tier-0 router.
	network_zone_id: ID of overlay transport zone.
	network_edge_ip_pool_id: ID of the IP address pool.
	network_host_uplink_pnic: Name of the physical NIC on the ESXi host that will be used as the overlay tunnel.
	network_ip_range: The global private IP address range (in CIDR format).
	network_external_ip_range: The global floating IP address range (in start-end format).
	network_dhcp_servers: List of DHCP server IP addresses. Currently a single entry of the DHCP server’s public IP address should be specified.

Here is an example YAML deployment file that includes settings for NSX:

    ---
    deployment:
      resume_system: true
      image_datastores: dc-test-rgb-1
      auth_enabled: false
      use_image_datastore_for_vms: true
      loadbalancer_enabled: true
      sdn_enabled: true
      network_manager_address: 203.0.113.155
      network_manager_username: admin
      network_manager_password: somesecret
      network_top_router_id: 42e77601-f722-6f9b-yyy9-8st2b7b872rw
      network_zone_id: rb18633z-5t92-9jj0-2k42-f3d44bv39g1g
      network_edge_ip_pool_id: a077her2-054k-233f-8027-651v21f8q08w
      network_host_uplink_pnic: vmnic1
      network_ip_range: 192.168.3.0/24
      network_external_ip_range: 198.51.100.129-198.51.100.234
      network_dhcp_servers:
      - 198.51.100.236
    hosts:
    - address_ranges: 203.0.113.55
      username: root
      password: yoursecret
      usage_tags:
      - MGMT
      metadata:
        ALLOWED_DATASTORES: datastore1
        MANAGEMENT_DATASTORE: datastore1
        MANAGEMENT_PORTGROUP: Management VLAN
        MANAGEMENT_NETWORK_NETMASK: 255.255.254.0
        MANAGEMENT_NETWORK_DNS_SERVER: 203.0.113.1
        MANAGEMENT_NETWORK_GATEWAY: 203.0.113.253
        MANAGEMENT_VM_IPS: 203.0.113.120-203.0.113.122
    - address_ranges: 203.0.113.57-203.0.113.58
      username: root
      password: yrsecret2
      usage_tags:
      - CLOUD 

After NSX is installed, see the [NSX Admin Guide](https://my.vmware.com/group/vmware/details?downloadGroup=NSX-T-101&productId=580&download=true&fileId=6bc7faad4d0419fe9523ba2b80080534&secureParam=740747d3f1afc6f1f69b37ba411d5a0b&uuId=7351cb11-70ca-4009-a1db-926fe745caf1&downloadType=) for instructions on how to manage the virtual network. 




