Once you've [found](determine-lightwave-host) your Lightwave container, you
must enter the container so that you can administer the Lightwave instance via
the `dir-cli` tool.

# Using Lightwave dir-cli Utility
The `dir-cli` tool gives you access to create users, tenants and groups,
discussed in other wiki pages in details. Here's how to gain access to the
tool:

* SSH into your management VM running Lightwave: `ssh
root@<mgmt_vm_with_lightwave>`
    * the username is esxcloud, password is `vmware`
* Attach a shell to your container: `docker exec -ti Lightwave /bin/bash`
* Navigate to the Lightwave tools directory: `cd /opt/vmware/bin`

You'll be able to access the `dir-cli` tool in the `/opt/vmware/bin` directory
in the subsequent steps below.
