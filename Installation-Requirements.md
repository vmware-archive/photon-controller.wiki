# Installation Requirements
If you've ever gone through the process of installing other distributed
IaaS-like systems, installing Photon Controller should be similar.

For instructions on how to install Photon Controller for demonstration or trial purposes, see the [Photon Controller Quick Start Guide](https://vmware.github.io/photon-controller/assets/files/Photon_Controller_Getting_Started_Guide_20151116.pdf). The quick start guide focuses on a minimal configuration to set up Photon Controller with authentication in a controlled environment.

## Installation on ESXi
The following is a general list of requirements for installation of Photon Controller
in an ESXi environment.

>See additional requirements for Photon Controller 1.1 in the [release notes](https://github.com/vmware/photon-controller/releases/download/untagged-98cbf8bf14742f795d8f/release-notes-for-pc-1.1.pdf).


### Requirements
* ESXi v6.0
* 1+ ESXi host
    * 4 CPU Cores
    * 8GB of RAM
* SSH must be enabled on ESXi hosts
* Two VLANs
    * **Management VLAN** with eight (8) available **static** IPs for Photon
Controller management VMs. *Note: DHCP must be disabled on the management
network.* You can find more information on why
[here](faq#why-cant-i-use-dhcp-on-my-management-network).
        * Mesos and Kubernetes clusters will require additional static IPs
    * **Tenant VLAN** with DHCP pool large enough for all resources you spin up
* NTP synchronizations on all ESXi hosts

### Recommended
While you can install Photon Controller on one node, the following is recommended:

* Eight or more hosts, each with:
  * 8 CPU cores
  * 64GB RAM

## I want to install on ESXi; what's next?
 Head over to the [ESXi installation](esxi-installation) page or see the [Photon Controller Quick Start Guide](https://vmware.github.io/photon-controller/assets/files/Photon_Controller_Getting_Started_Guide_20151116.pdf).
