![Photon](http://storage.googleapis.com/project-photon/vmw-logo-photon.svg
"VMware Photon")

# Photon Controller and Photon Platform

Photon Controller forms part of VMware Photon Platform, a highly scalable multi-tenant control plane for cloud-native applications. Photon Platform includes VMware ESXi, Lightwave security services, and Photon Controller.

Photon Controller is designed for running modern workloads, such as container-based applications. It furnishes an API, a CLI, and a UI to manage infrastructure as a service (IaaS). You can create virtual machines and Kubernetes clusters to securely run cloud-native applications and containerized workloads at scale. 

Photon Platform forms part of the Pivotal-VMware Cloud-Native Stack, an integrated solution that combines Pivotal Cloud Foundry with Photon Platform to deliver a complete cloud-native software [stack](http://www.vmware.com/solutions/cloudnative/photon-pcf.html). 

# Download and Install Photon Platform

A complete installation of Photon Platform requires two components: Photon Controller and ESXi. Both the fully licensed vSphere version of ESXi and the [free ESXi hypervisor](http://www.vmware.com/products/vsphere-hypervisor.html) are supported. 

* [Download the Photon Controller installer-vm.ova](https://github.com/vmware/photon-controller/releases).
* [Download the command-line utility]((https://github.com/vmware/photon-controller/releases). `photon-linux64` is for a Linux workstation, `photon-darwin64` for a Mac, and `photon-windows.exe` for Windows.
* See the [Photon Controller Quick Start Guide](https://vmware.github.io/photon-controller/assets/files/Photon_Controller_Getting_Started_Guide_20151116.pdf) for instructions on how to get the system up and running. 
* Read the Photon Controller 1.1 [release notes](https://github.com/vmware/photon-controller/wiki/Release-Notes) for information about the latest version. 
 

# Is It Production Ready?
Yes.  Photon Platform has been released as a bundle with Pivotal Cloud Foundry to provide an integrated Platform as a Service (PaaS) solution for cloud-native applications. The architecture of Photon Platform favors scalability, high churn, and self-healing of the infrastructure over a rich feature set for compatibility with existing systems. 


# How Do I Give Feedback? 

* Visit us on [GitHub](http://vmware.github.io/photon-controller). If you run into problems, feel free to open an
[issue](https://github.com/vmware/photon-controller/issues) on Github.
* Join the [Photon Controller group](http://groups.google.com/group/photon-controller) on Google Groups.
* Ask questions using the "photon-controller" tag on [Stack
Overflow](http://stackoverflow.com/).


