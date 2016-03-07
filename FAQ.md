Here we'll cover Frequently Asked Questions (FAQs). For troubleshooting
topics, please see [this](Troubleshooting) wiki page.

# Clustering
## Why do I need base images?
To create clusters in Photon Controller, you must use a base image that's been
designed to support the framework you want to use. These base images bootstrap
the type of cluster that you're aiming to create.

# Networking
## Do I have to change Fusion / Workstation networking?
If using the prebuilt Fusion / Workstation OVA, the NAT network **must** be
addressed as **192.168.209.0/24**. This is because the OVA includes
a prescriptive pre-built install of Photon Controller.

Depending on your version of Fusion or Workstation, you may have the ability
to add a second NAT network (in lieu of tinkering with the existing vmnet8
network).

Please check the VMware Fusion / Workstation documentation for more details.

## Modify Fusion Networking
For your convenience, the following commands *may* work on your version of
Fusion:

```
sudo vmnet-cfgcli vnetcfgadd VNET_7_DHCP yes && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_HOSTONLY_NETMASK 255.255.255.0 && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_HOSTONLY_SUBNET 192.168.209.0 && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_VIRTUAL_ADAPTER yes && \
sudo vmnet-cfgcli vnetcfgadd VNET_7_NAT yes && \
sudo vmnet-cli --configure && \
sudo vmnet-cli --stop && \
sudo vmnet-cli --start
```

## Modify Workstation Networking
You can modify the Workstation networking easily:

* Edit → Virtual Network Editor
* Select vmnet8 → change subnet to **192.168.209.0**

## Network Addressing
The configured **192.168.209.0/24** network is split into two subnets (the
upper and lower half of the /24 network), and used for different purposes:

Type           | CIDR               | Address Range
-------------- | ------------------ | -------------------
Static         | 192.168.209.0/25   | 192.168.209.3 - 127
Dynamic / DHCP | 192.168.209.128/25 | 192.168.209.129 - 254

## Why can't I use DHCP on my Management Network?
Photon Controller uses a highly-distributed key/value store called
[Zookeper](https://zookeeper.apache.org/) to keep track of all nodes in the
management cluster.

For example, if you have two single management nodes (say, Node A and B) and
later add another node (Node C). Node C, when we first bring it online, can
look up the other management nodes in the cluster by quering Zookeper, which
has records indicating the management cluster consists of Nodes {A,B}.

DHCP, by its very nature, is dynamic. Thus if a management node changes
address, Zookeeper's records would be inaccurate. This would likely result in
management cluster failure.

# Uninstallation
## Removing agent VIB
When a host is made available for **CLOUD** VMs via the `photon create host`
command, the Controller will install a VIB on the ESXi host.

The VIB is a Controller Agent and will attempt to register itself to on the IP
and port of the Control plane (in the case of Fusion / Workstation
installations, 192.168.209.29).

If you remove the Controller VM and re-deploy it, you must also remove the
VIB.

Failure to follow this proceedure may present itself through random internal
errors. Follow the steps below to remove the VIB from your ESXi hosts:

* SSH into the host: `ssh root@<esxi_host>`
* Determine if VIB is installed: `esxcli software vib list | grep
photon-controller-agent`
* Remove the VIB: `esxcli software vib remove -n photon-controller-agent`

