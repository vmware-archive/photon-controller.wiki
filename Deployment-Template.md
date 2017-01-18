This page includes several YAML templates that you can modify to deploy
Photon Controller. Additional templates and explanations of the fields appear in the [Photon Controller Quick Start Guide](https://vmware.github.io/photon-controller/assets/files/Photon_Controller_Getting_Started_Guide_20151116.pdf).


### Base Template
Here is a minimal template to deploy Photon Controller:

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
  - address_ranges: 198.51.100.13-198.51.100.15
    username: <cloud_host_username>
    password: <cloud_host_password>
    usage_tags:
      - CLOUD
deployment:
  resume_system: true
  image_datastores:
    - nfs
  auth_enabled: false
  syslog_endpoint: <syslog_server_ip>
  ntp_endpoint: <ntp_server_ip>
  use_image_datastore_for_vms: true
  loadbalancer_enabled: true
```
Here is a table that describes the parameters that you can define in
the *metadata* leaf:

Metadata                        | Description
------------------------------- | -----------
MANAGEMENT_DATASTORE            | Datastore where your management VMs will be stored
MANAGEMENT_PORTGROUP            | Port group your management VMs should utilize
MANAGEMENT\_NETWORK\_NETMASK    | Netmask on your ESXi network
MANAGEMENT\_NETWORK\_DNS_SERVER | DNS server configured on your ESXi network
MANAGEMENT\_NETWORK\_GATEWAY    | Network gateway for your ESXi network
MANAGEMENT\_VM\_IPS             | IP addresses for the management VMs

### Hosts on Disparate Networks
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

### Deployment with Authentication
If you enable authentication, see the
[authentication](https://github.com/vmware/photon-controller/wiki/Authentication) page for information on how to configure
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

### Host Metadata


There are other optional metadata parameters that you can use for the management nodes:

Metadata                              | Description
--------                              | -----------
ALLOWED_SERVICES                      | Whitelist of the permitted services
ALLOWED_DATASTORES                    | Whitelist of permitted datastores
ALLOWED_NETWORKS                      | Whitelist of allowed networks
MANAGEMENT\_VM\_CPU\_COUNT\_OVERWRITE | Number of CPUs for the management VMs
MANAGEMENT\_VM\_MEMORY\_MB\_OVERWRITE | Memory in MB; must be a power of 2
MANAGEMENT\_VM\_DISK\_GB\_OVERWRITE   | Disk size

See below for an example of how to use these parameters. One difference to note here is that when you enable authentication, you have to specifically add the `ALLOWED_SERVICES` metadata value and set it to `Lightwave` for one of the `mgmt_hypervisors`. This is why you can see there are two sections of hosts in the yml file below: One section with only one `mgmt_hypervisor` on which lightwave will run, and another section with the rest of the `mgmt_hypervisors`, which would run the other Photon Controller services.

The `ALLOWED_SERVICES` parameter can accept the following values: `Lightwave`, `LoadBalancer`, `ManagementUi`, `PhotonControllerCore`.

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