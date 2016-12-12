This page includes several YAML templates that you can modify to deploy
Photon Controller in your environment. Additional templates and explanations of the fields appear in the [Photon Controller Quick Start Guide](https://vmware.github.io/photon-controller/assets/files/Photon_Controller_Getting_Started_Guide_20151116.pdf).


# Base Template
This is a minimal template for deployment of Photon Controller.

```
hosts:
  - metadata:
      MANAGEMENT_DATASTORE: mgmt_datastore
      MANAGEMENT_PORTGROUP: mgmt_network
      MANAGEMENT_NETWORK_NETMASK: <mgmt_netmask>
      MANAGEMENT_NETWORK_DNS_SERVER: <mgmt_dns_server>
      MANAGEMENT_NETWORK_GATEWAY: <mgmt_gateway>
      MANAGEMENT_VM_IPS: <mgmt_vm_ip>
    address_ranges: <mgmt_hypervisor_range>
    username: <mgmt_hypervisor1_username>
    password: <mgmt_hypervisor1_password>
    usage_tags:
      - MGMT
  - address_ranges: 10.34.126.13-10.34.126.15
    username: <cloud_host_username>
    password: <cloud_host_password>
    usage_tags:
      - CLOUD
deployment:
  resume_system: false
  image_datastores:
    - nfs
  auth_enabled: false
  syslog_endpoint: <syslog_server_ip>
  ntp_endpoint: <ntp_server_ip>
  use_image_datastore_for_vms: true
  loadbalancer_enabled: true
```
**Important**: If you are using the deployment config for a brand new standalone deployment (i.e. not doing an upgrade)
set the **"resume_system"** parameter above to **"true"**.

If you forgot then the same can be achieved by executing the following CLI command:

```
photon deployment resume_system {id}
```

Below is a table that describes the various parameters that you can define in
the *metadata* leaf:

Metadata                        | Description
------------------------------- | -----------
MANAGEMENT_DATASTORE            | Datastore where your management VMs will be stored
MANAGEMENT_PORTGROUP            | Port group your management VMs should utilize
MANAGEMENT\_NETWORK\_NETMASK    | Netmask on your ESXi network
MANAGEMENT\_NETWORK\_DNS_SERVER | DNS server configured on your ESXi network
MANAGEMENT\_NETWORK\_GATEWAY    | Network gateway for your ESXi network
MANAGEMENT\_VM\_IPS             | IP addresses for the management VMs

# Hosts on Disparate Networks
If your management VMs are located on different networks, you must create
multiple host entries in your deployment yml file. An example is provided
below.

```
  - metadata:
      MANAGEMENT_DATASTORE: mgmt_datastore
      MANAGEMENT_PORTGROUP: mgmt_network1
      MANAGEMENT_NETWORK_NETMASK: <mgmt_netmas1k>
      MANAGEMENT_NETWORK_DNS_SERVER: <mgmt_dns_server>
      MANAGEMENT_NETWORK_GATEWAY: <mgmt_gateway1>
      MANAGEMENT_VM_IPS: <mgmt_vm1_ip>
    address_ranges: <mgmt_hypervisor_range>
    username: <mgmt_hypervisor1_username>
    password: <mgmt_hypervisor1_password>
    usage_tags:
      - MGMT
   - metadata:
      MANAGEMENT_DATASTORE: mgmt_datastore
      MANAGEMENT_PORTGROUP: mgmt_network2
      MANAGEMENT_NETWORK_NETMASK: <mgmt_netmask2>
      MANAGEMENT_NETWORK_DNS_SERVER: <mgmt_dns_server>
      MANAGEMENT_NETWORK_GATEWAY: <mgmt_gateway2>
      MANAGEMENT_VM_IPS: <mgmt_vm2_ip>
    address_ranges: <mgmt_hypervisor_range>
    username: <mgmt_hypervisor2_username>
    password: <mgmt_hypervisor2_password>
    usage_tags:
      - MGMT
```

# Deployment with Authentication
If you enable authentication, please be certain to read the
[authentication](authentication) page for information on how to configure
Lightwave.

You can **add** the following directives to your `deployment` tree:

```
deployment:
  auth_enabled: true
  oauth_endpoint: 0.0.0.0
  oauth_port: 443
  oauth_tenant: <tenant>
  oauth_username: <user>
  oauth_password: <password>
  oauth_security_groups:
    - "oauth_tenant\\<admin_group_name>"
```

# Host Metadata
As you can see [above](#base-template), the you can specify metadata to be
used by the management nodes.

There are other optional metadata parameters, below:

Metadata                              | Description
--------                              | -----------
ALLOWED_SERVICES                      | Whitelist of the permitted services on that particular management VM and hypervisor (Lightwave, LoadBalancer, ManagementUi, PhotonControllerCore)
ALLOWED_DATASTORES                    | Whitelist of permitted datastores
ALLOWED_NETWORKS                      | Whitelist of allowed networks
MANAGEMENT\_VM\_CPU\_COUNT\_OVERWRITE | Number of CPUs for deployed management hosts
MANAGEMENT\_VM\_MEMORY\_MB\_OVERWRITE | Management VM memory **(in MB)**; must be a power of two
MANAGEMENT\_VM\_DISK\_GB\_OVERWRITE   | Management VM disk size

See below for an example of how to use these parameters. One difference to note here is that when you enable authentication, you have to specifically add the ALLOWED_SERVICES metadata value and set it to 'Lightwave' for one of the mgmt_hypervisors. This is why you can see there are two sections of hosts in the yml file below. One section with only one mgmt_hypervisor on which lightwave will run and the other section with the rest of the mgmt_hypervisors which would run the other Photon Controller services.

```
hosts:
  - metadata:
      ALLOWED_SERVICES: Lightwave
      ALLOWED_DATASTORES: "datastore1,datastore2"
      ALLOWED_NETWORKS: "Network1,Network2"
      MANAGEMENT_VM_CPU_COUNT_OVERWRITE:
      MANAGEMENT_VM_MEMORY_GB_OVERWRITE:
      MANAGEMENT_VM_DISK_GB_OVERWRITE:
      MANAGEMENT_DATASTORE: mgmt_datastore
      MANAGEMENT_PORTGROUP: mgmt_network
      MANAGEMENT_NETWORK_NETMASK: <mgmt_netmask>
      MANAGEMENT_NETWORK_DNS_SERVER: <mgmt_dns_server>
      MANAGEMENT_NETWORK_GATEWAY: <mgmt_gateway>
      MANAGEMENT_VM_IPS: <mgmt_vm1_ip>
    address_ranges: <one_of_the_mgmt_hypervisor_ips>
    username: <mgmt_hypervisor1_username>
    password: <mgmt_hypervisor1_password>
    usage_tags:
      - MGMT
  - metadata:
      ALLOWED_DATASTORES: "datastore1,datastore2"
      ALLOWED_NETWORKS: "Network1,Network2"
      MANAGEMENT_VM_CPU_COUNT_OVERWRITE:
      MANAGEMENT_VM_MEMORY_GB_OVERWRITE:
      MANAGEMENT_VM_DISK_GB_OVERWRITE:
      MANAGEMENT_DATASTORE: mgmt_datastore
      MANAGEMENT_PORTGROUP: mgmt_network
      MANAGEMENT_NETWORK_NETMASK: <mgmt_netmask>
      MANAGEMENT_NETWORK_DNS_SERVER: <mgmt_dns_server>
      MANAGEMENT_NETWORK_GATEWAY: <mgmt_gateway>
      MANAGEMENT_VM_IPS: <mgmt_vm1_ip>
    address_ranges: <mgmt_hypervisor_range>
    username: <mgmt_hypervisor1_username>
    password: <mgmt_hypervisor1_password>
    usage_tags:
      - MGMT
```
Here are example values for the overwrite fields; you must use all three overwrite parameters for the values to be applied:

```
    MANAGEMENT_VM_CPU_COUNT_OVERWRITE: 4
    MANAGEMENT_VM_MEMORY_MB_OVERWRITE: 6144
    MANAGEMENT_VM_DISK_GB_OVERWRITE: 80
```