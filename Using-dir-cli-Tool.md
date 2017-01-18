Once you've [found](https://github.com/vmware/photon-controller/wiki/determine-lightwave-host) your Lightwave container, you
must enter the container so that you can administer the Lightwave instance by using
the `dir-cli` tool.

The `dir-cli` tool lets you create users, tenants and groups. Here's how to gain access to the
tool:

First, establish an SSH connection to the Photon Controller management VM running Lightwave. The default username is `esxcloud` and the default password, `vmware`.

	ssh esxcloud@<mgmt_vm_with_lightwave>

Second, attach a shell to the container: 

	docker exec -ti Lightwave /bin/bash

Third, go to the directory that contains the Lightwave `dir-cli` tool: 

	cd /opt/vmware/bin

You can now run `dir-cli` commands; see [Authentication](https://github.com/vmware/photon-controller/wiki/Authentication#configuring-authentication).
