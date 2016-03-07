This page includes several YAML templates which can be tweaked to deploy Photon Controller in your environment.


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
      MANAGEMENT_VM_IPS: <mgmt_vm1_ip>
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
  image_datastores:
    - nfs
  auth_enabled: false
  syslog_endpoint: <syslog_server_ip>
  ntp_endpoint: <ntp_server_ip>
  use_image_datastore_for_vms: true
  loadbalancer_enabled: true
```

# Deployment with Authentication
If you enable authentication, please be certain to read the [authentication](authentication) page for information on how to configure Lightwave.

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
As you can see [above](#base-template), the you can specify metadata to be used by the management nodes.

There are other optional metadata parameters, below:

Metadata                              | Description
--------                              | -----------
ALLOWED_DATASTORES                    | Whitelist of permitted datastores
ALLOWED_NETWORKS                      | Whitelist of allowed networks
MANAGEMENT\_VM\_CPU\_COUNT\_OVERWRITE | Number of CPUs for deployed management hosts
MANAGEMENT\_VM\_MEMORY\_GB\_OVERWRITE | Management VM memory **(in MB)**; must be a power of two
MANAGEMENT\_VM\_DISK\_GB\_OVERWRITE   | Management VM disk size

See below for an example of how to use these parameters.

```
hosts:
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


