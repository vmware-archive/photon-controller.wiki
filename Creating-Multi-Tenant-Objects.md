### Understanding Groups

The natural progression after creating a system administrator is to create multitenant objects
— tenants, projects and users.



Photon Controller uses Lightwave groups as generic collections of user
accounts. The groups themselves have no special properties in Lightwave that
distinguish a Tenant Administrators group form a Project Users group, or even
a System Administrators group.

Thus a Photon Controller administrator must use the **set\_security\_groups**
subcommand of the `photon tenant` or `photon project` command to bind
a Lightwave group to a tenant or project and give group members *tenant
administrator* or *project user* rights.

A Lightwave administrator can create or modify groups at any point during the
tenant or project lifecycle.

### Prerequisites

#### Lightwave and Photon Administrator
You do not need to be a Photon Controller administrator to create groups in
Lightwave. The Lightwave administrator credentials are defined in the Photon
Controller deployment configuration file, so it's not uncommon for different people to administer both systems.

#### Managing Lightwave
Similar to the process of creating a system administrator, we must
[find](https://github.com/vmware/photon-controller/wiki/determine-lightwave-host) our Lightwave container and  access the
[dir-cli tool](https://github.com/vmware/photon-controller/wiki/using-dir-cli-tool) before we can proceed.


### Tenant Admins
As described in the [tenant admin](https://github.com/vmware/photon-controller/wiki/Authentication) page,
the *tenant admin* is assigned per-tenant and is capable of creating and
deleting projects.

#### Create Tenant Admin and User

Create a tenant admin group: 

	./dir-cli ssogroup create --name tenant-admins`

Create a tenant admin user: 

	./dir-cli user create
	--account demo-tenant-admin --user-password Passw0rd! --first-name demo
	--last-name tenant

Add a **demo-tenant-admin** user to the *tenant-admins* group:

	./dir-cli group modify --name tenant-admins --add demo-tenant-admin

The **demo-tenant-admin** user and any subsequent user you add to the
*tenant-admins* group can now create projects.

### Project Users and Groups

#### Creating Users and Groups

Create a group: 

	./dir-cli ssogroup create --name dev-project-users

Create a project user: 

	./dir-cli user create --account dev-project-user1
	--user-password Passw0rd!
	--first-name Project --last-name User1

Add **dev-project-user1** to *dev-project-users* group:

	./dir-cli group modify 
	--name dev-project-users 
	--add dev-project-user1



#### Configuring Users and Groups
By default when creating the project it will inherit the security groups from
the tenant the project is under, including the groups the tenant inherited.

**Important:** The command to set security groups replaces existing groups. The groups that you include in the `photon tenant set_security_groups` command replace all the existing security groups---even ones that you have already defined. The only exception is inherited groups, which are retained by default.

To enabled the **dev-project-users** group on an existing project called
*dev-project*, use the following command:

`photon project set_security_groups dev-project -t demo -g
photon\\dev-project-users`

Note that group names are specified as `%domain%\\%group_name%`.

Users in these groups can now fully manipulate all objects scoped under the
project (VMs, disks, clusters, etc.) as well as images (create, delete, list,
show). These users can also perform **GET** (read-only) operations against all
non-admin-only APIs.


