Please ensure you meet the requirements listed in the [installation
requirements](installation-requirements) document before proceeding with the
installation process listed below.

# Overview
Photon Controller was built as a distributed control plane for management of
ESXi hosts, thus it stands to reason that this installation method is the most
production-ready and robust.

Significant work has been done in the area of mangeability, including the
ability to install via the CLI (which makes API calls on your behalf to kick
off the installation), or via the installation UI. The choice is purely
a decision of preference as both methods result in the same outcome.

# Preparing for Install
We need to do two things to prepare for the installation of Photon Controller:

* **Deploy Install Appliance / OVA** - The install virtual appliance
bootstraps the Photon Controller cluster and installs a full-fledged control
plane on your management nodes
* **Install Photon CLI Tools** - Even if you use the installation UI to deploy
the platform, you'll definitely need the CLI tools to interact with the
platform

## Deploy Installation Appliance
The installation appliance will bootstrap a full-blown Photon Controller
cluster. Fortunately deploying an OVA is simple. There are multiple options
here:

* **C# client** - You can then log into the host and deploy the OVA (note: the
C# client is deprecated)
* **ESXi Embedded Host Client** - The web interface has a mechanism by which
you can deploy the virtual appliance
* **ovftool** - You can deploy the virtual appliance using ovftool, freely
available [here](https://www.vmware.com/support/developer/ovf/)

All methods listed above are equal in as long as you deploy the OVA to an ESXi
host, you're good to go.

## CLI Installation
The CLI tools are written in Go and hosted on GitHub
[repository](https://github.com/vmware/photon-controller/releases).

There are three versions of the CLI: 

* **photon-windows.exe ** for Windows

* **photon-darwin64 **for Mac 

* **photon-linux64 **for Linux 

The easiest way to get started using the CLI tools is to download the pre-build
binaries. If, however, you want to manually compile the CLI, give the
[instructions](compile-photon-controller-cli) a go.

# A networking refresher
Take heed of the networking requirements listed
[here](installation-requirements). It bears worth repeating, though, as this
will likely stave off issues you may encouter otherwise.

* **You must have a management network.** This network is where the control
plane — your Photon Controller VMs — will live.
    * You must not have DHCP enabled on the management network. [Here's
why](faq#why-cant-i-use-dhcp-on-my-management-network).
* **You must have tenant networks.** Your VMs, containers, etc. will live on
this network.
* **Your installation appliance can live on any network**, but it must have
access to both the management hypervisors and CLOUD ESXi hosts.

# UI Installation
Installation via the web interface is quick and easy.

Because the appliance has VMware Tools installed, you can glean the IP address
of the installer via the C# or ESXi Embedded Host Client. Armed with this
information, browse to `http://<installer_ip>`.

Once you begin the installation wizard you'll appreciate the simplicity of the
process, summarized below:

* Accept the EULA to proceed
* Configure your **management** hosts
* Configure your **cloud** hosts
* Wrap up by tweaking the **global** settings

More details about the various steps below.

## Management Configuration
The management configuration tab allows you to configure a variety of different
parameters, most of which are required to proceed with the deployment:

Paramter          | Description
----------------- | -----------
**Username**      | The hypervisor username
**Password**      | Password to authenticate to hypervisor
**Network Name**  | Port group name in which management VMs should live
**Subnet Mask**   | Network mask for the management Virtual Machines
**DNS**           | A DNS server for use by your management VMs
**VM IP Address** | The IP address for the management VM

## Cloud Configuration
The cloud configuration tab is more concise. The only information required is a
single (or multiple) hypervisors along with the credentails.

## Global Configuration
The management configuration tab allows you to configure a variety of different
parameters, only some of which are required to proceed with the deployment:

Parameter                 | Description
------------------------- | -----------
**Image Datastore Names** | Names of shared datastore for use by Photon Controller
**Authentication**        | Enable Lightwave authentication
**Other Services**        | IP addresses for critical system services (NTP and syslog)
**Load Balancer**         | Enable the deployment of a load balancer (nginx) in management cluster

## Export Configuration
Once you've completed all of the steps you may export the
[YAML](https://en.wikipedia.org/wiki/YAML) configuration file.

The configuration file can be subsequently used in a CLI deployment later.

## Deploy the system
You can now deploy the platform by clicking the *deploy* button.

# CLI Installation
Deployment via the CLI is a relatively straight-forward process, summaried
below:

* Install CLI tools (see
[above](esxi-installation#preparing-for-install_cli-installation))
* Create a [YAML](https://en.wikipedia.org/wiki/YAML) (.yml) configuration file
(either manually or using the UI and then exporting)
* Use the `photon` CLI tool to deploy the system

## YAML Configuration File
The YAML file we feed into the installer includes information about the
management hosts, cloud hosts, credentails, network configuration(s),
datastores we wish to use, etc.

### Manually create config
A template configuration file can be found [here](deployment-template). Tweak
the configuration file with the proper information before proceeding to the
next step.

### Grab config from UI
Perhaps the easiest method to build your configuration is to use the UI to do
so.

Go through the wizard by browsing to `http://<installer_ip>`, and then export
your configuration. The resulting YAML config can be used for a CLI-based
installation, as well.

## Deploy the system
You can now use the configuration file you created to kick off an installation
of the system.

* Set the target for your CLI client: `photon target set
http://<installer_appliance_ip>`
* Execute system deploy: `photon system deploy config.yml`

The installer will then work its magic. Voilà!

# Confirm Deployment and Resume System Services
Once the deployment has been completed, change the target to the production
system. If you chose to deploy our internal load balancer, the production system IP is the IP of that Load Balancer.
To find the Load Balancer IP:

`photon deployment list`

`photon deployment show <Deployment_ID>`


The URI changes based on whether or not you enabled Authentication in the install.

Authentication enabled, set target as follows:

`photon target set https://<production_system_ip>:443`.

Carefully note the **https://** and explicitly-defined **:443** in the URI.

Authentication Not Enabled, set target as follows:

`photon target set http://<production_system_ip>:28080`.

To Resume System Services (0.9 release and above):

`photon deployment resume <Deployment_ID>`


A simple `photon system status` can be used to ensure everything is up and
running after the deployment:

```
~ % photon system status
Using target 'https://10.15.33.125'
Overall status: READY

Component    Status
HOUSEKEEPER  READY
DEPLOYER     READY
CLOUD_STORE  READY
```

Alternatively you can manually check the control plane containers are running
via a `docker ps` on each management VM.

## Swagger Interface
Once the system is fully operational, you can browse to `http://<mgmt_ip>/api`
to see all of the API endpoints.

# Authentication
If you enabled authentication during the deployment, you may want to read our
[authentication](authentication) wiki page for more information.

# Cluster Orchestration
Spinning up clusters on Photon Controller is a piece of cake. First, run
through these [preparation](preparing-for-cluster-deployments) steps, which
boils down to pushing a base image to Photon Controller. Once that's done you
can spin up a cluster in short order:

* [Kubernetes](deploy-kubernetes)
* [Mesos](deploy-mesos)
* [Docker Swarm](deploy-swarm)

