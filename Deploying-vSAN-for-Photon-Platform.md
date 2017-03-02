## Setting Up VMware vSAN

Combining VMware [vSAN](http://www.vmware.com/products/virtual-san.html) with Photon Controller, Lightwave, and ESXi creates a powerful platform for cloud-native applications. vSAN establishes a software-defined storage cluster that transforms the local physical resources of ESXi hosts into a virtual pool of storage for Photon Controller. 

After vSAN is installed and connected to Lightwave, Photon Controller can store images and other resources on the virtual storage cluster. And the virtual machines, Kubernetes clusters, and containerized applications running in Photon Controller can be assigned storage resources from the virtual storage cluster.

For instructions, see the [Virtual SAN with Photon Controller Setup Guide](http://www.vmware.com/pdf/vsan-photon-controller-11-setup-guide.pdf). 


