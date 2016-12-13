![Photon](http://storage.googleapis.com/project-photon/vmw-logo-photon.svg
"VMware Photon")
# Photon Platform
Photon Platform is as a highly scalable multi-tenant control plane designed for cloud-native applications. The platform includes Photon Controller and ESXi.  It provides an IaaS-style API to create and manage virtual machines and container-cluster frameworks like Kubernetes. Photon Platform is also available as a bundle with Pivotal Cloud Foundry.  The design of Photon Platform favors scale, high churn, and self-healing of the infrastructure over a rich feature set for compatibility with existing systems.

Photon Controller is built for *cloud-native* applications. While capable of running other workloads, it
is architected for modern workloads, including container-based applications.

# Download and Install Photon Platform
A complete installation of Photon Platform requires two components: Photon Controller and ESXi.
Both the fully licensed vSphere version of ESXi and the free ESXi hypervisor are supported.

If you do not already have access to licensed ESXi hosts, you can [download](http://www.vmware.com/products/vsphere-hypervisor.html) the free version from VMware. 

Photon Controller is available on its [download page](https://github.com/vmware/photon-controller/releases). Select the Photon Controller installer and the CLI for your type of client machine.
* Photon Controller Installer: installer-vm.ova
* Mac CLI: photon-darwin64 
* Windows CLI: photon-windows.exe
* Linux CLI: photon-linux64

For instructions on how to install Photon Controller for demonstration or trial purposes, see the [Photon Controller Quick Start Guide](https://vmware.github.io/photon-controller/assets/files/Photon_Controller_Getting_Started_Guide_20151116.pdf). Additional requirements for Photon Controller 1.1 in the [release notes](https://github.com/vmware/photon-controller/wiki/Release-Notes).
 

# Is it production ready?
Yes.  Photon Platform has been released as a bundle with Pivotal Cloud Foundry to provide an integrated Platform as a Service solution for cloud-native applications. Photon Platform is also available as a standalone solution. 

# How do I give feedback?
We love feedback. 

* Visit us on [GitHub](http://vmware.github.io/photon-controller)
  * If you run into problems, feel free to open an
[issue](https://github.com/vmware/photon-controller/issues) on Github
* Join the [Photon Controller
group](http://groups.google.com/group/photon-controller) on Google Groups
* Ask questions using the "photon-controller" tag on [Stack
Overflow](http://stackoverflow.com/)

