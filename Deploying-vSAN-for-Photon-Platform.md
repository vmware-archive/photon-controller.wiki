## Setting Up VMware vSAN

Combining VMware [vSAN](http://www.vmware.com/products/virtual-san.html) with Photon Controller, Lightwave, and ESXi creates a powerful platform for cloud-native applications. vSAN creates a software-defined storage cluster that transforms the local physical resources of ESXi hosts into a virtual pool of storage for Photon Controller. 

After vSAN is installed and connected to Lightwave, Photon Controller can store images and other resources on the virtual storage cluster. And the virtual machines, Kubernetes clusters, and containerized applications running in Photon Controller can be assigned storage resources from the virtual storage cluster.

To set up vSAN for Photon Controller, you install the vSAN OVF on an ESXi host to create a vSAN management VM and connect it to the Lightwave server. You then connect to the vSAN management VM with SSH and run `rvc` commands to create a virtual storage area network. 

### Prerequisites

* Photon Controller and Lightwave are installed.
* Lightwave is set up for Photon Controller, and you have created a domain and administrator group on the Lightwave server. See [Setting Up Authentication](https://github.com/vmware/photon-controller/wiki/Authentication#configuring-authentication). 
* The ESXi hosts must have Patch 201611001 (ESXi600-201611001), which is available by searching for patches for ESXi 6.0.0 on the [My VMware Product Patches web site](https://my.vmware.com/group/vmware/patch) at [https://my.vmware.com/group/vmware/patch](https://my.vmware.com/group/vmware/patch).
* You are using OVF Tool version 4.0 or later. To download the OVF Tool or to read its guide, see the [OVF Tool documentation](https://www.vmware.com/support/developer/ovf/). 

### Requirements

Before you set up vSAN for Photon Controller, make sure that your environment meets the vSAN requirements. In general, vSAN requires at least three ESXi hosts, all with SSDs. See [vSAN Requirements](vsan reqs: https://pubs.vmware.com/vsphere-60/topic/com.vmware.vsphere.virtualsan.doc/GUID-CE88B700-26F8-420A-87D5-38636EBF1767.html). 

All capacity devices, drivers, and firmware versions in your Virtual SAN configuration must be certified and
listed in the Virtual SAN section of the VMware Compatibility Guide the following URL: 

[http://www.vmware.com/resources/compatibility/search.php?deviceCategory=vsan](http://www.vmware.com/resources/compatibility/search.php?deviceCategory=vsan)

There are also specific requirements for [hardware](https://pubs.vmware.com/vsphere-60/topic/com.vmware.vsphere.virtualsan.doc/GUID-4B738A10-4506-4D70-8339-28D8C8331A15.html) and [networking](https://pubs.vmware.com/vsphere-60/topic/com.vmware.vsphere.virtualsan.doc/GUID-AFF133BC-F4B6-4753-815F-20D3D752D898.html). 

You must also have the right vSAN license for your environment; see [http://www.vmware.com/products/virtual-san.html](http://www.vmware.com/products/virtual-san.html).

For more information about installing and managing vSAN, see the [vSAN documentation](https://pubs.vmware.com/vsphere-60/topic/com.vmware.virtualsan_container.doc/GUID-BA963AF2-5D07-488E-939E-7DEAC01BC4A0.html).


## Installing the vSAN Management Service

To download the vSAN OVA, see [VMware.com](http://www.vmware.com/products/virtual-san.html).

You deploy vSAN by using the OVF Tool to install the vSAN OVA on an ESXi host. From a workstation with the OVF Tool installed, execute the following command, replacing the values between `< . . . >` with the information from your environment and adding single quotes if your information contains spaces or special characters. Before you install vSAN, make sure that you have read the EULA for vSAN on VMware.com. 
 
	ovftool --acceptAllEulas --noSSLVerify --skipManifestCheck \
	--X:injectOvfEnv --overwrite --powerOffTarget --powerOn \
	--diskMode=thin \
	--X:apiVersion=5.5 \
	--net:"NAT"=<network name, e.g. "VM VLAN"> \
	--datastore=<datastore name, e.g. datastore1> \
	--name=VSAN-Management-VM \
	--prop:ip0=<VM IP address, e.g. 198.51.100.200> \
	--prop:netmask0=<netmask, e.g. 255.255.248.0> \
	--prop:gateway=<gateway address, e.g. 198.51.100.253> \
	--prop:hostname=<host name, e.g. vsan-mgmt-srv-vm> \
	--prop:root_password=<password for “root” user, default: "changeme". Change after login)> \
	--prop:lw_hostname=<ip address of the Lightwave server, e.g. 198.51.100.124> \
	--prop:lw_domain=<Lightwave domain to join this VM to> \
	--prop:lw_password=<Lightwave administrator password> \
	--prop:lw_admingroup=<An Administrator group that is pre-created in Lightwave that has \
	access to lw_domain above. Default:ESXCloudAdmins > \
	  <path to OVA>/vsan.ova \
	vi://root:<host password here>@<host ip, e.g. 198.51.100.98>

### Enabling SSL for vSAN
To secure the vSAN Management Service and enable SSL and authentication, you must provide these values:

* hostname
* lw_hostname
* lw_domain
* lw_password
* lw_admingroup


If these parameters are not supplied, the vSAN Management Service will still work but will not use SSL. Using the vSAN Management Service without SSL should be used only for testing purposes.

## Prepare ESXi Hosts for vSAN

Connect to each ESXi host and run the following command to prepare it to be part of the vSAN cluster: 

<!--
Connect to each ESXi host and configure a port group. Add an IP interface to support Virtual SAN.

1
Add a port group on the virtual switch to support Virtual SAN traffic.
esxcli network vswitch standard portgroup add -p VMkernel -v vSwitch0
2
Add an interface to support Virtual SAN traffic.
esxcli network ip interface add -p VMkernel -i vmk1
3
Enable DHCP on the interface.
esxcli network ip interface ipv4 set -t dhcp -i vmk1
4
Tag the interface for Virtual SAN traffic.
esxcli network ip interface tag add -t VSAN -i vmk1
-->

	esxcli vsan network ipv4 add -i vmk0


## Setting Up vSAN for Photon Controller

This section briefly takes you through the steps of setting up vSAN for Photon Controller. With the exception of including the Lightwave user and password in the commands, the commands are not specific to Photon Controller. You might have to alter certain arguments or variables to match your environment. 

For more information about the commands and their options, see the [vSAN documentation](https://pubs.vmware.com/vsphere-60/topic/com.vmware.virtualsan_container.doc/GUID-BA963AF2-5D07-488E-939E-7DEAC01BC4A0.html) and the [VMware Ruby vSphere Console Command Reference for Virtual SAN](https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/products/vsan/vmware-ruby-vsphere-console-command-reference-for-virtual-san.pdf).

To run the commands, connect to the VM on which you deployed the vSAN OVA by using SSH. When you connect, use the OVA root password that you set in the OVF Tool's parameters. 

The following commands use an example Lightwave account, domain, and other information. Replace the examples with your own information. The examples use following values: 

* Lightwave user account: pc-admin
* password: yoursecret
* Lightwave domain: esxcloud
* vSAN service port: 8006
* ESXi HOST IPS=(198.51.100.156 198.51.100.157 198.51.100.158 198.51.100.159 198.51.100.160 198.51.100.90)
HOST_USER on vSAN Management VM=root
HOST_PASSWORD on vSAN Management VM='secretpw$01'
CLUSTER_NAME=vsan-cluster

In the commands, `127.0.0.1` is the local host's IP address. 

### Connect to the vSAN Management VM 

First, connect to the vSAN Management VM that you deployed with the OVA: 

	ssh root@<IP address of vSAN Management VM>

Second, enter the Ruby vSphere Console by using the credentials of your Lightwave administrator's account; example: 

	rvc 'pc-admin@esxcloud':yoursecret@127.0.0.1:8006

### Create a vSAN cluster

In the RVC console, run this command: 

	cluster.create 127.0.0.1/Global/computers/vsan-cluster

### Join the ESXi Hosts to the vSAN Cluster

For each ESXi host that you want to add to the virtual storage network, run the following commands, replacing the user name and password with the user name and password of the ESXi host that you are adding by its IP address.  

	cd 127.0.0.1/Global/computers/
	ls
	cluster.add_host 0 <ip_address-of-esxi-host> -u "root" -p "secretpw$01"

>In the current directory, the `ls` command shows the shortcut name for `vsan-cluster`. In this case, the shortcut name is `0`; you can use it in the `cluster.add_host` command to indicate the cluster to which you want to add a host. The `ls` command is commonly used to reveal the shortcut name for a cluster or a host, depending on the current working directory in which the `ls` command is executed.  

If you have many hosts that you want to include in the virtual SAN, you could use the sshpass utility along with a shell script to add the hosts. Here's an example. The script assumes that the user name and password are the same on every ESXi host that you specify by IP address for the `HOST_IPS`.


	#!/bin/bash -xe
	OVA_USER=root
	OVA_PASSWORD=changeme
	VSAN_SERVICE_PORT=8006
	HOST_IPS=(198.51.100.156 198.51.100.157 198.51.100.158 198.51.100.159 198.51.100.160 198.51.100.90)
	ESXi_HOST_USER=root
	ESXi_HOST_PASSWORD='secretpw01'
	CLUSTER_NAME=vsan-cluster

	for i in ${HOST_IPS[@]};do
	      sshpass -p "$OVA_PASSWORD" ssh -o StrictHostKeyChecking=no \
	      -o UserKnownHostsFile=/dev/null $OVA_USER@$OVA_IP  \
	"rvc '$LW_USER@$LW_DOMAIN':$LW_PASSWORD@127.0.0.1:$VSAN_SERVICE_PORT \
	-c 'cd 127.0.0.1/Global/computers/' \
	 -c 'ls' -c 'cluster.add_host 0 $i -u "$HOST_USER" \
	 -p "$HOST_PASSWORD"' -c 'quit'"
	done


### Enable auto claim disks on a host

	cd 127.0.0.1/Global/computers/
	ls
	vsan.enable_vsan_on_cluster 0

### Auto claim disks on a host

	cd 127.0.0.1/Global/computers/
	ls
	vsan.host_consume_disks 0

### Check the vSAN Cluster


	vsan.cluster_info 0
	vsan.disks_stats vsan-cluster
	vsan.health.health_summary vsan-cluster

## Detecting the vSAN Datastore After Setup

Once vSAN is installed and set up, Photon Controller detects the vSAN datastore after 15 minutes.

## Removing the vSAN Datastore

If you want to permanently remove the vSAN datastore from the ESXi hosts, you must log in to each ESXi host and run the following command: 

	esxcli vsan cluster leave

For more information, see the vSAN documentation. 

## Scripting the Deployment

This article hints that you could create a shell script that when you run it with the sshpass utility, it could install vSAN for you. Here's an example. You would, of course, have to set the some of the values as environmental variables and change other values set in the script to match those of your environment. The script assumes that the user name and password of all the ESXi hosts in the cluster are exactly the same. 


	#!/bin/bash -xe

	if [ -z "$OVA_IP" ]; then
	  echo "OVA_IP needs to be set"
	  exit -1
	fi
	if [ -z "$OVA_USER" ]; then
	  echo "OVA_USER needs to be set"
	  exit -1
	fi
	if [ -z "$OVA_PASSWORD" ]; then
	  echo "OVA_PASSWORD needs to be set"
	  exit -1
	fi
	if [ -z "$LW_USER" ]; then
	  echo "LW_USER needs to be set"
	  exit -1
	fi
	if [ -z "$LW_PASSWORD" ]; then
	  echo "LW_PASSWORD needs to be set"
	  exit -1
	fi
	if [ -z "$LW_DOMAIN" ]; then
	  echo "LW_DOMAIN needs to be set"
	  exit -1
	fi

	VSAN_SERVICE_PORT=8006
	HOST_IPS=(198.51.100.156 198.51.100.157 198.51.100.158 \
		198.51.100.159 198.51.100.160 198.51.100.90)
	HOST_USER=root
	HOST_PASSWORD='changeme'
	CLUSTER_NAME=vsan-cluster

	# Create a VSAN cluster
	sshpass -p "$OVA_PASSWORD" ssh -o StrictHostKeyChecking=no \
	-o UserKnownHostsFile=/dev/null $OVA_USER@$OVA_IP \
	 "echo y | rvc '$LW_USER@$LW_DOMAIN':$LW_PASSWORD@127.0.0.1:$VSAN_SERVICE_PORT \
	 -c 'cluster.create 127.0.0.1/Global/computers/$CLUSTER_NAME' -c 'quit'"

	# Join hosts to VSAN cluster
	for i in ${HOST_IPS[@]};do
	      sshpass -p "$OVA_PASSWORD" ssh -o StrictHostKeyChecking=no \
	      -o UserKnownHostsFile=/dev/null $OVA_USER@$OVA_IP  \
	"rvc '$LW_USER@$LW_DOMAIN':$LW_PASSWORD@127.0.0.1:$VSAN_SERVICE_PORT \
	-c 'cd 127.0.0.1/Global/computers/' \
	 -c 'ls' -c 'cluster.add_host 0 $i -u "$HOST_USER" -p "$HOST_PASSWORD"' -c 'quit'"
	done

<!--
	# Host exits maintenance mode
	sshpass -p "$OVA_PASSWORD" ssh -o StrictHostKeyChecking=no \
	-o UserKnownHostsFile=/dev/null $OVA_USER@$OVA_IP \
	 "rvc '$LW_USER@$LW_DOMAIN':$LW_PASSWORD@127.0.0.1:$VSAN_SERVICE_PORT \
	 -c 'cd 127.0.0.1/Global/computers/' \
	 -c 'ls' -c 'cd 0' -c 'ls' -c 'cd 0' -c 'ls' -c 'host.exit_maintenance_mode 0' \
	 -c 'host.exit_maintenance_mode 1' \
	 -c 'host.exit_maintenance_mode 2' \
	 -c 'host.exit_maintenance_mode 3' \
	 -c 'host.exit_maintenance_mode 4' \
	 -c 'host.exit_maintenance_mode 5' -c 'quit'"
-->

	# Enable auto claim disks
	sshpass -p "$OVA_PASSWORD" ssh -o StrictHostKeyChecking=no \
	-o UserKnownHostsFile=/dev/null $OVA_USER@$OVA_IP  \
	"rvc '$LW_USER@$LW_DOMAIN':$LW_PASSWORD@127.0.0.1:$VSAN_SERVICE_PORT \
	-c 'cd 127.0.0.1/Global/computers/' \
	 -c 'ls' -c 'vsan.enable_vsan_on_cluster 0' -c 'quit'"

	# Auto claim disks
	sshpass -p "$OVA_PASSWORD" ssh -o StrictHostKeyChecking=no \
	-o UserKnownHostsFile=/dev/null $OVA_USER@$OVA_IP  \
	"rvc '$LW_USER@$LW_DOMAIN':$LW_PASSWORD@127.0.0.1:$VSAN_SERVICE_PORT \
	-c 'cd 127.0.0.1/Global/computers/' \
	 -c 'ls' -c 'vsan.host_consume_disks 0' -c 'quit'"
