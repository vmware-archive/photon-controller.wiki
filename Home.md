![Photon](http://storage.googleapis.com/project-photon/vmw-logo-photon.svg
"VMware Photon")
# Photon Platform
Photon Platform has been architected as a highly scalable multi-tenant control plane designed for cloud native applications. The platform includes the Photon Controller and ESXi.  It provides an IaaS-style API to create, manage and destroy virtual machines and container cluster frameworks like Kubernetes. Photon Platform is also available as a bundle with Pivotal Cloud Foundry.  The design favors scale, high churn and self-healing of the infrastructure over a rich feature set for compatibility with existing systems.

Photon Controller is built for *cloud-native* applications. While capable of running other workloads, it
is purposefully architected and designed for modern workloads, including container-based applications.

# Download and Install Photon Platform
A complete installation of Photon Platform requires two components - Photon Controller and ESXi.
Both the fully licensed vSphere version and the free ESXi hypervisor are supported.

If you do not already have access to licensed ESXi hosts, you can download and install the free version with the link in [Download](http://www.vmware.com/products/vsphere-hypervisor.html). 

Photon Controller is available at [Download](https://github.com/vmware/photon-controller/releases) .  Select the Photon Controller installer and the CLI for your specific client machine.
* Photon Controller Installer: installer-vm.ova
* Mac CLI: photon-darwin64 
* Windows CLI: photon-windows.exe
* Linux CLI: photon-linux64

Be certain to read the [installation requirements](installation-requirements)
document before starting. Once you're sure you meet the minimum requirements,
you can begin the [Installation](esxi-installation) process on your ESXi hosts.  

# Is it production ready?
Yes.  Photon Platform has been released as a bundle with Pivotal Cloud Foundry to provide an integrated Platform as a Service solution for Cloud Native applications.  Photon Platform as a standalone solution will be available in Q4 2016.

# How do I give feedback?
We love feedback!

* Visit us on [GitHub](http://vmware.github.io/photon-controller)
  * If you run into problems, feel free to open an
[issue](https://github.com/vmware/photon-controller/issues) on Github
* Join the [Photon Controller
group](http://groups.google.com/group/photon-controller) on Google Groups
* Ask questions using the "photon-controller" tag on [Stack
Overflow](http://stackoverflow.com/)
