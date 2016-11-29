## Setting Up VMware vSAN

Combining VMware [vSAN](http://www.vmware.com/products/virtual-san.html) with Photon Controller, Lightwave, and ESXi creates a powerful platform for cloud-native applications. VMware vSAN integrates with ESXi to extend virtualization to storage. After vSAN is installed and connected to Lightwave, Photon Controller can store images and other resources on the virtual storage area network. 

### Prerequisites

* Before deploying the vSAN OVA, make sure that Lightwave is set up for Photon Controller and that you have created a domain and administrator group on the Lightwave server. See [Setting Up Authentication](https://github.com/vmware/photon-controller/wiki/Authentication#configuring-authentication). 
* The ESXi hosts must have ESXi 6.0 P04 installed.
* OVFTool version 4.0 or later. To download the OVF Tool or to read its guide, see the [OVF Tool documentation](https://www.vmware.com/support/developer/ovf/). 

### Installing the vSAN Management Service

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
	--prop:lw_admingroup=<An Administrator group that is pre-created in Lightwave that has access to lw_domain above. Default:ESXCloudAdmins > \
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







