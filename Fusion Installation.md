Please ensure you meet the requirements listed in the [installation requirements](installation-requirements) document before proceeding with the installation process listed below.

# Scripted Install

We'll start by downloading the installation script, found [here](https://bintray.com/artifact/download/photon-controller/public/UserWorkflow/PhotonControllerInstallMac.sh).

Make the script executable and then run it:

`chmod +x PhotonControllerInstallMac.sh; sudo ./PhotonControllerInstallMac.sh`

This installation script will perform the following steps:

* Download and install various bits
    * AppCatalyst
    * ovftool
    * Photon Controller [devbox](https://github.com/vmware/photon-controller/tree/master/devbox-photon) OVA
    * [Nested ESXi Appliance](http://www.virtuallyghetto.com/2015/12/deploying-nested-esxi-is-even-easier-now-with-the-esxi-virtual-appliance.html)
    * Photon CLI tools
    * Kubernetes, Mesos and Swarm base images
* The script will then import both OVAs into your local Appcatalyst hypervisor. You must accept the trial license agreement for ESXi before you can continue.
* Next, the script will automate the configuration of the private NAT network in which VMs will run. 

AppCatalyst will be configured such that the NAT'ed network (192.168.209.0) be translated to your external network. Please see the [FAQs](faq#do-i-have-to-change-fusion--workstation-networking) for more detail on the networking piece.

Please see the [Network Addressing](faq#network-addressing) for more detail on the prescriptive Fusion / Workstation deployment addressing.


## Nested ESXi Deployment
Because the we're grabbing a pre-baked ESXi OVA, the hypervisor's credentials and IP address are hard-coded:

Attribute  | Value
---------- | --------------
IP Address | 192.168.209.31
Username   | `root`
Password   | `vmware`

The ESXi Embedded Host Client was also pre-baked into the Nested ESXi virtual appliance. You can react the host client at `https://192.168.209.31/ui/` and sign in via `root`/`VMware1!`.

## CLI Tools
The Photon Controller CLI executable will be downloaded and installed as part of the script. You will use these tools to interact with Photon Platform.


## Base Images
To bootstrap the creation of your environment, a Kubernetes, Mesos and Swarm base image will be downloaded in the directory where you ran the script so that you have them ready to import into Photon Controller.

# Interacting with Photon Controller
At this point your environment has progressed to the point where you can start interacting directly with Photon.

## Add ESXi Host to Envrionment
Although we have an ESXi host and a Photon Controller deployment, the Controller does not know about the ESXi host. Let's remedy this.

* Set target on your client as follows: `photon target set https://192.168.209.29:443`
* Create a host on Photon Controller:  `photon host create --username root --password VMware1! --tag CLOUD --address 192.168.209.31`
* Hit `<Enter>` when prompted for metadata. This command updates the local cloudstore with the host metadata and installs the Agent VIB on ESXi
* Verify the Host has been added and is in `READY` status: `photon host list`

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
