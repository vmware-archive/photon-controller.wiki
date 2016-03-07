Please ensure you meet the requirements listed in the [installation requirements](installation-requirements) document before proceeding with the installation process listed below.

You'll note that this installation is currently more complex than the [Fusion](fusion-installation) process. There was quite a bit of automation work done around automatin the Photon Controller on Fusion process. We hope to have similar automation available at some point in the future for Workstation.

# Workstation Network Configuration
Our Photon Controller deployment will assume you are using the default VMware Workstation private network. This network will be used for your VM's private network.

Please see the [FAQs](faq#do-i-have-to-change-fusion--workstation-networking) for more detail on the networking piece.

## Addressing
Please see the [Network Addressing](faq#network-addressing) for more detail on the prescriptive Fusion / Workstation deployment addressing.

# ESXi 6.0 Installation
We'll now create a nested ESXi v6.0 virtual machine that lives inside of Workstation.

You can download an evaluation of ESXi v6 [here](https://my.vmware.com/web/vmware/info/slug/datacenter_cloud_infrastructure/vmware_vsphere_hypervisor_esxi/6_0).

Create a new virtual machine in workstation using the freshly minted ESXi v6 ISO, with the following settings:

* VM Memory should be set to **8192MB**
* Ensure that "Store virtual disk as single file" is enabled

You can then proceed to install ESXi. The default options are acceptable.

## ESXi Configuration
### Network Configuration
Once ESXi has been installed, proceed to modify the network settings so that the nested ESXi instance lives inside of the vmnet8 network range. Use the following network parameters:

Paramter | Value
-------- | --------------
IP       | 192.168.209.31
Gateway  | 192.168.209.2
DNS      | 192.168.209.2
Mask     | 255.255.255.0

### Datastore Configuration
The **ESXi datastore** should be named `datastore01`.

### Enabling Access to Hypervisor
You must enable access to ESXi via SSH. This can be done via the deprecated C# client or, more easily, via the DCUI (ESXi console):

* Select "Troubleshooting Options"
* Enable SSH

### ESXi Host Client (optional)
The ESXi is a web-based management UI for ESXi. While you don't have to install this, it makes easy to see how Photon Controller is interacting with your ESXi instance.

First, download the [ESXi Host Client](https://labs.vmware.com/flings/esxi-embedded-host-client) bits. Be certain to follow instructions located on the page, but in general the user installation flow is relatively simple:

* scp the file to the ESXi node (`scp <filename>.vib root@192.168.209.31:/tmp`)
* SSH into the host and install the VIB: `ssh root@192.168.209.31 esxcli software vib install -v /tmp/<filename>.vib --force`

You should not be able to acccess the UI at [http://192.168.209.31/ui](http://192.168.209.31/ui). You can use the credentials you defined during the installation process of ESXi.

# Photon Controller Installation

## Install CLI Tools
The CLI tools provide a method by which you can interact with Photon Controller via the command line. You can grab them [here](https://bintray.com/artifact/download/photon-controller/public/UserWorkflow/photon.exe).

You may want to modify the `PATH` so that you can execute a `photon <...>` from any directory. This can be done in the system preferences by editing your `PATH` variable as follows: `PATH=%PATH%;<photon_cli_path>`

## Deploy Photon Controller OVA
We can finally download the Photon Controller OVA [here](https://bintray.com/artifact/download/photon-controller/public/UserWorkflow/PhotonControllerDevbox-11-12-15.ova).

Once the file has been downloaded, you can import the bits into Workstation:

* Click *Open New Virtual Machine* in workstation
* In the popup window, give the path of the OVA file
* Workstation will create a VM
* Once the VM is powered on, ensure you can reach the API endpoint at [http://192.168.209.29:443/api](http://192.168.209.29:443).

The root password for the Photon Controller VM is `vmware`.

# Photon Controller + ESXi Integration
We'll now add the ESXi host to Photon Controller.

In our current state, Photon Controller does not know about the ESXi host. We need to point the Controller to the host so that it can be used for **CLOUD** resources.

Think of a **CLOUD** host as a place for tenants, user VMs, disks and clusters on which to live.

Adding our ESXi host to the Controller is simple:

* Set the target: `photon target set https://192.168.209.29:443`
* Set the host: `photon host create --username root --password YourESXiVmPassword --tag CLOUD --address 192.168.209.31`
    * You can hit `<Enter>` when promoted for metadata. This command will update the local cloudstore with your host metadata and installs the Photon Controller Agent VIB on your ESXi host
* Verify Host has been added is in listed as **READY**: `photon host list`

## Tenants, Resource Tickets and Projects
We have pre-created a [tenant](faq#what-is-a-tenant), [resource ticket](faq#what-is-a-resource-ticket), [project](faq#what-is-a-project) and defined a set of VM and disk flavors. Let's point our client to our pre-defined tenant and project.
         
* Set the tenant: `photon tenant set demo`
* And now the project: `photon project set dev-project`

You can create other resource tickets, tenants and projects as needed.

# Cluster Orchestration
Spinning up clusters on Photon Controller is a piece of cake. First, run through these [preparation](preparing-for-cluster-deployments) steps, which boils down to pushing a base image to Photon Controller. Once that's done you can spin up a cluster in short order:

* [Kubernetes](deploy-kubernetes)
* [Mesos](deploy-mesos)
* [Docker Swarm](deploy-swarm)
