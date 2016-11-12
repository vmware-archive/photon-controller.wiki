# Configuring Authentication
After Photon Controller finishes deploying, the next step is to create users and groups---especially a system administrator---and assign them to security groups. 

The process goes like this: 

* Find the virtual machine running Lightwave so that you can access Lightwave to create users and groups. 
* Create a system administrator group and user for Photon Controller so that you can log on to Photon Controller and be authenticated with Lightwave. 
* Optionally create additional users and groups.
* Log in to Photon Controller.    




## Finding the Lightwave VM
The Photon Controller deployment will place a Lightwave container on one of
the management hosts. Before you can begin administering Lightwave, you must [find out](determine-lightwave-host) where the container resides.

## Using the Lightwave dir-cli Utility
You can use the `dir-cli` tool to administer the Lightwave directory. You'll
rely on this tool to create both the system administrator account and other non-admin users and groups.

The `dir-cli` tool must be executed from the Lightwave container.  
To enter the Lightwave container, ssh into the management VM:

	ssh esxcloud@IPFromFindOutLinkAbove   

The password is `vmware`. 

Open a Bash shell into the Lightwave container:

`docker exec -it Lightwave bash`

You are now in the container and can issue `dir-cli` commands.
Navigate to the Lightwave tools directory: `cd /opt/vmware/bin`


# Creating Users and Groups
Once you successfully entered the Lightwave container and are able to
execute the `dir-cli` tool, you can create users and groups.


* First, create a System
Administrator
* Then optionally create tenant and project groups



# Creating an Admin Group

After you [locate](determine-lightwave-host) your Lightwave container VM and can access the [dir-cli tool](using-dir-cli-tool), you can create a system administrator by running the following commands:

* Create the System Admin group: `./dir-cli ssogroup create --name "photonControllerAdmins"`
* Create user: `./dir-cli user create --account pc-admin --user-password Passw0rd! --first-name pc --last-name admin`
* Add user to group: `./dir-cli group modify --name photonControllerAdmins --add pc-admin`

For each of the commands above you’ll be prompted for an admin password: use the one you provided in the [deployment yml](deployment-template) file as the value of `oauth_password`. 

The `photonControllerAdmins` group is defined in the [deployment.yml](deployment-template).

Type `exit` to get out of the container and then `exit` again to get out of the ssh session.

# Logging on as an Authenticated User
At this point, Lightwave is configured, and Photon Controller should know how to authenticate users and groups with Lightwave.

You log in to Photon Controller as follows:

`photon target login --username pc-admin@oauth_tenant --password YourPassword`

You can now use the system administrator account to create [tenants, projects and users](creating-tenants-projects-and-users).


The natural progression after creating a system administrator is to create multitenant objects--tenants, projects and users.

# Understanding Groups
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

## Lightwave and Photon Administrator
You do not need to be a Photon Controller administrator to create groups in
Lightwave. The Lightwave administrator credentials are defined in the Photon
Controller deployment configuration file, so it's not uncommon for different people to administer both systems.

## Managing Lightwave
Similar to the process of creating a system administrator, we must
[find](determine-lightwave-host) our Lightwave container and  access the
[dir-cli tool](using-dir-cli-tool) before we can proceed.

# Tenant Admins
The *tenant admin* is assigned per-tenant and is capable of creating and
deleting projects.

## Create Tenant Admin and User
* Create a tenant admin group: `./dir-cli ssogroup create --name tenant-admins`
* Create a tenant admin user: `./dir-cli user create
--account demo-tenant-admin --user-password Passw0rd! --first-name demo
--last-name tenant`
* Add **demo-tenant-admin** user to the *tenant-admins* group:
`./dir-cli group modify --name tenant-admins --add demo-tenant-admin`

The **demo-tenant-admin** user (and any subsequent user we add to the
*tenant-admins* group can now create projects.

# Project Users and Groups
## Creating Users and Groups
* Create a group: `./dir-cli ssogroup create --name dev-project-users`
* Create [project user](authentication#project-users): `./dir-cli user
create --account dev-project-user1 --user-password Passw0rd!
--first-name Project --last-name User1`
* Add **dev-project-user1** to *dev-project-users* group: `./dir-cli group
modify --name dev-project-users --add dev-project-user1`

## Configuring Users and Groups
By default when creating the project it will inherit the security groups from
the tenant the project is under, including the groups the tenant inherited.

To enabled the **dev-project-users** group on an existing project called
*dev-project*, use the following command:

`photon project set_security_groups dev-project -t demo -g
photon\\dev-project-users`

Note that group names are specified as `%domain%\\%group_name%`.

Users in these groups can now fully manipulate all objects scoped under the
project (VMs, disks, clusters, etc.) as well as images (create, delete, list,
show). These users can also perform **GET** (read-only) operations against all
non-admin-only APIs.

# Note on set\_security\_groups
The parameters passed into `photon tenant set_security_groups` are strictly
inclusive. Thus the parameter passed into the command will *replace* all
existing groups already defined. The only exception is inherited groups which,
by default, are retained.




For more information about Lightwave, see the [Lightwave GitHub repo](https://github.com/vmware/lightwave).