# Authorization Model
The authorization model provides separation between system administrators,
tenant administrators and project users.

## System Administrator
These users have full access to all APIs in the system.

The table below describes APIs that are to be used by System Administrators
and their attributes:

### System Administrators Only - API Calls
Only a system administrator can access these API endpoints.

API Call              | Description
--------------------- | ---------------------
**/datastores**       | List datastores in use by Photon Controller
**/deployments**      | List Photon Controller deployments
**/hosts**            | List hosts currently under control of Photon Controller
**/portgroups**       | List portgroups available
**/status**           | List Photon Controller's system status


### Sysadmin R/W; Others R/O - API Calls
Only a system administrator can write to these API endpoints; all other users
may only read them. By "write", we mean create, modify, and delete ("manage"
in the table below.)

API Call              | Sysadmin Actions      | Actions for others
--------------------- | ------------------------------------------
**/flavors**          | Manage flavors        | List/show flavors
**/images**           | Manage images         | List/show images
**/networks**         | Manage networks       | List/show networks
**/tenants**          | Manage tenants        | List/show tenants
**/resource-tickets** | Manage tickets        | List/show tickets

## Tenant Administrator
Tenant Administrators are assigned on a per-tenant basis and have capabilities
of:

* Creating and deleting projects under the tenant they are assigned
* Managing the security groups associated with tenant
* Fully manipulating any object(s) scoped under the tenant and project

### Tenant Administrator - API Calls
A tenant administrator can manage the the projects within the tenant.

API Call                                   | Description
------------------------------------------ | ---------------------
**/tenants/MY-TENANT/set_security_groups** | Manage security groups for MY-TENANT
**/tenants/MY-TENANT/projects**            | Manage projects for MY-TENANT

## Project Users
Project users can view and modify project resources, including VMs and disks.
After a Photon Controller tenant administrator or system administrator binds
a security group to a project, all members of that group are granted project
user rights.

### Project Users - API Calls
API Call                                     | Description
---------------------------------------------| ---------------------
**/projects/MY-PROJECT/clusters**            | Manage container clusters for MY-TENANT
**/projects/MY-PROJECT/disks**               | Manage disks for MY-TENANT
**/projects/MY-PROJECT/vms**                 | Manage VMs for MY-TENANT
**/projects/MY-PROJECT/set_security_groups** | Manage security groups for MY-TENANT

# Tenants, Resources and Resource Tickets
Understanding tenants and resources is important. See the [Understanding
Multitenancy](understanding multitenancy) page where we discuss this topic in
great detail.

# Configuring Authentication
Once the Photon Controller deployment is complete, you will need to create all
of your groups and users then assign them to the appropriate security groups.

## Administering Lightwave
We'll provide the basic steps needed to integrate Lightwave and Photon
Controller, but this not a substitute for Lightwave's full documentation.
Please take a look at the [Lightwave
repo](https://github.com/vmware/lightwave) for more information.

## Finding Lightwave VM
The Photon Controller deployment will place a Lightwave container on one of
the management hosts. Before we can begin administering Lightwave, let's [find
out](determine-lightwave-host) where the container currently resides.

## Using Lightwave dir-cli Utility
You can use the `dir-cli` tool to administer the Lightwave directory. You'll
rely on this tool to create both System Administrator or other non-admin users
/ groups.

The `dir-cli` tool must be executed from the Lightwave container.  
To enter the Lightwave container, ssh into the management VM

 `ssh esxcloud@IPFromFindOutLinkAbove`   Password is vmware

Open a Bash shell into the Lightwave container

`docker exec -it Lightwave bash`

You are now in the container and can issue `dir-cli` commands.
Navigate to the Lightwave tools directory: `cd /opt/vmware/bin`


# Creating Users and Groups
Once we successfully entered the Lightwave container (and are able to
execute the `dir-cli` tool), we can proceed in creating users and groups.

* First we should [create a System
Administrator](creating-system-administrator)
* Once we've created the System Administrator group we can create
[tenant and project groups](creating-multitenant-objects)
