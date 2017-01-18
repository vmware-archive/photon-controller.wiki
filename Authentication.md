### Configuring Authentication
After Photon Controller finishes deploying, the next step is to create users and groups---especially a system administrator---and assign them to security groups. 

The process goes like this: 

1. Find the virtual machine running Lightwave so that you can access Lightwave to create users and groups. 
1. Connect to the Docker container running Lightwave to use the directory command-line utility. 
1. Create a system administrator group and user for Photon Controller so that you can log on to Photon Controller and be authenticated with Lightwave. 
1. Log in to Photon Controller as the system administrator.    
1. Optionally create additional users and groups by using the Lightwave directory utility. 


#### Finding the Lightwave VM
The Photon Controller deployment will place a Lightwave container on one of
the management hosts. Before you can begin administering Lightwave, you must find where the container resides. Run the following commands to view information about the deployment so that you can locate the Lightwave container: 

`photon deployment list`

`photon deployment show`

In the Auth section, the endpoint IP address is where the Lightwave container is running.

#### Using the Lightwave dir-cli Utility

The Lightwave directory command-line interface lets you manage the Lightwave directory. With the `dir-cli` utility, you can create a system administrator account for Photon Controller. You can also create other users and groups. The users can be system administrators, tenant administrators, and tenants; for mor information, see [Understanding Multitenancy](https://github.com/vmware/photon-controller/wiki/Understanding-Multitenancy). 

The `dir-cli` tool runs in a Docker container on the Photon Controller management VM dedicated to Lightwave. To use the tool, you must establish an SSH connection the management VM runing Lightwave and then opening a Bash shell in the container. 



First, establish an SSH connection to the Photon Controller management VM running Lightwave. The default username is `esxcloud` and the default password, `vmware`.

	ssh esxcloud@<mgmt_vm_with_lightwave>

Second, attach a shell to the container: 

	docker exec -ti Lightwave /bin/bash

Third, go to the directory that contains the Lightwave `dir-cli` tool: 

	cd /opt/vmware/bin

You can now run `dir-cli` commands to create users and groups, including an administrators group. 


#### Creating an Admin Group

You can create a system administrator by running the following commands:

* Create the System Admin group: `./dir-cli ssogroup create --name "photonControllerAdmins"`
* Create user: `./dir-cli user create --account pc-admin --user-password Passw0rd! --first-name pc --last-name admin`
* Add user to group: `./dir-cli group modify --name photonControllerAdmins --add pc-admin`

Each command prompts you for an admin password: Use the one you provided in the [deployment YAML](https://github.com/vmware/photon-controller/wiki/deployment-template) file as the value of `oauth_password`. 

The `photonControllerAdmins` group is defined in the [deployment.yml](https://github.com/vmware/photon-controller/wiki/deployment-template).

Type `exit` to get out of the container and then `exit` again to get out of the SSH  session.

#### Logging on as an Authenticated User
At this point, Lightwave is configured, and Photon Controller is ready to authenticate users and groups with Lightwave.

You log in to Photon Controller as follows:

`photon target login --username pc-admin@<oauth_tenant> --password YourPassword`

In the command, `oauth_tenant` is the Photon Controller security domain; it should be replaced with `esxcloud` in the command: 

	photon target login --username pc-admin@esxcloud --password 'Your$ecret1!'

You can now use the system administrator account to create [tenants, projects and users](https://github.com/vmware/photon-controller/wiki/creating-tenants-projects-and-users).




### Understanding Groups
Photon Controller uses Lightwave groups as generic collections of user
accounts. The groups themselves have no special properties in Lightwave that
distinguish a Tenant Administrators group form a Project Users group, or even
a System Administrators group.

Thus a Photon Controller administrator must use the **set\_security\_groups**
subcommand of the `photon tenant` or `photon project` command to bind
a Lightwave group to a tenant or project and give group members *tenant administrator* or *project user* rights.

A Lightwave administrator can create or modify groups at any point during the
tenant or project lifecycle.

#### Lightwave and Photon Administrator
You do not need to be a Photon Controller administrator to create groups in
Lightwave. The Lightwave administrator credentials are defined in the Photon
Controller deployment configuration file, so it's not uncommon for different people to administer both systems.

#### Managing Lightwave
Similar to the process of creating a system administrator, we must
[find](https://github.com/vmware/photon-controller/wiki/determine-lightwave-host) our Lightwave container and  access the
[dir-cli tool](https://github.com/vmware/photon-controller/wiki/using-dir-cli-tool) before we can proceed.

### Tenant Admins
The *tenant admin* is assigned per-tenant and is capable of creating and
deleting projects.

#### Create Tenant Admin and User
* Create a tenant admin group: `./dir-cli ssogroup create --name tenant-admins`
* Create a tenant admin user: `./dir-cli user create
--account demo-tenant-admin --user-password Passw0rd! --first-name demo
--last-name tenant`
* Add **demo-tenant-admin** user to the *tenant-admins* group:
`./dir-cli group modify --name tenant-admins --add demo-tenant-admin`

The **demo-tenant-admin** user (and any subsequent user we add to the
*tenant-admins* group can now create projects.

### Project Users and Groups

#### Creating Users and Groups
* Create a group: `./dir-cli ssogroup create --name dev-project-users`
* Create project user: `./dir-cli user
create --account dev-project-user1 --user-password Passw0rd!
--first-name Project --last-name User1`
* Add **dev-project-user1** to *dev-project-users* group: `./dir-cli group
modify --name dev-project-users --add dev-project-user1`

#### Configuring Users and Groups
By default when creating the project it will inherit the security groups from
the tenant the project is under, including the groups the tenant inherited.

**Important:** The command to set security groups replaces existing groups. The groups that you include in the `photon tenant set_security_groups` command replace all the existing security groups---even ones that you have already defined. The only exception is inherited groups, which are retained by default.

To enabled the **dev-project-users** group on an existing project called
*dev-project*, for example, run the following command:

`photon project set_security_groups dev-project -t demo -g
photon\\dev-project-users`

Note that group names are specified as `%domain%\\%group_name%`.

Users in these groups can now fully manipulate all objects scoped under the
project (VMs, disks, clusters, etc.) as well as images (create, delete, list,
show). These users can also perform **GET** (read-only) operations against all
non-admin-only APIs.

 




For more information about Lightwave, see the [Lightwave GitHub repo](https://github.com/vmware/lightwave).

