# Installation Requirements
If you've ever gone through the process of installing other distributed
IaaS-like systems, installing Photon Controller should be a pleasurable
experience. Our aim is to make the process as simple as possible.

## Choosing Installation Method
The installation method you choose will be strongly influenced by how much RAM
you have available. Because most laptops currently do not support more than
16GB of RAM you must install on [Fusion](fusion-installation) or
[Workstation](workstation-installation).

Both of these installation methods are prescriptive: in many way it's like
a pre-baked pie that you throw into your oven only a few minutes. You'll still
be able to play with all the features (i.e., enjoy the pie), but it is not
a perfect replica (like granny's apple pie) of what you'd get in
a production-like environment.

If you want a real-world taste of what Photon Controller is capable of you can
install the platform on [ESXi installation](esxi-installation).

## Fusion / Workstation Installations

### Requirements
Installing Photon Controller on your laptop or desktop using our desktop
virtualization products (Fusion or Workstation) requires:

* 16GB RAM (see overcommit note below)
* 50GB available disk space

This bare-minimum requirement will allow you to spin up Photon Controller, but
you may be constrained in how many containers and virtual machines you can
start.

Machines with more than 16GB of RAM (say, a desktop system with 32GB of RAM or
more) can use either the [Fusion](fusion-installation)
/ [Workstation](workstation-installation) installation method *or* the
[ESXi](esxi-installation) installation method.

You can enable [overcommit](#enabling-overcommit-in-workstation) in
Workstation, although this has not been tested thoroughly. If your laptop only
has 8GB of RAM, it's going to be a bumpy ride; caveat emptor!

#### Enabling overcommit in Workstation
Modify `C:\ProgramData\VMware\VMware Workstation\config.ini` and add
`prefvmx.minVmMemPct = 25` to enable overcommit.

## ESXi Installation
The following is a list of requirements for installation of Photon Controller
in an ESXi environment:

### Requirements
* ESXi v5.5u2 (or greater), including v6.0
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
While you can install Photon Controller on one node (see
[requirements](#requirements-1) above), the following is recommended:

* Eight or more hosts, each with:
  * 8 CPU cores
  * 64GB RAM

# Okay, I made my decision
You've picked which installation method you're going to use? Great!

## I'm ready to install in Fusion / Workstation!
To start kicking the tires, head over to the appropriate page:

* I love my Mac; let's install on [Fusion](fusion-installation)
* [Workstation](workstation-installation) is my tool of choice

## I want to install on ESXi; what's next?
You're going to love it. Head over to the [ESXi
installation](esxi-installation) page to peruse the details.
