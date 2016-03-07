As of the v0.8 release, Photon Controller provides a more robust authentication and authorization framework than previously available.

# Authorization Model
The authorization model provides "user type" separation between system administrators, tenant administrators and project users.

## System Administrator
These users have full access to all APIs in the system.

The table below describes APIs that are to be used by System Administrators and their attributes:

### System Administrators Only - API Calls
API Call              | Description
--------------------- | ---------------------
**/datastores**       | List datastores in use by Photon Controller
**/deployments**      | List Photon Controller deployments
**/hosts**            | List hosts currently under control of Photon Controller
**/portgroups**       | List portgroups available
**/status**           | List Photon Controller's system status


### Sysadmin R/W; Others R/O - API Calls
API Call              | Description
--------------------- | ---------------------
**/flavors**          | List flavors
**/networks**         | List networks
**/tenants**          | List tenants
**/resource-tickets** | List resource tickets

## Tenant Administrator
Tenant Administrators are assigned on a per-tenant basis and have capabilities of:

* Creating and deleting projects under the tenant they are assigned
* Create and delete resource tickets 
* Fully manipulating any object(s) scoped under the tenant and project
* **GET**'ing (read only) to the APIs that are not in the *System Administrator Only* list

## Project Users
Project users can view and modify project resources, including VMs, disks, and images. After a Photon Controller tenant administrator or system administrator binds a security group to a project, all members of that group are granted project user rights.

Also capable of **GET**'ing (read only) to the APIs that are not in the *System Administrator Only* list.

# Tenants, Resources and Resource Tickets
Understanding tenants and resources is important. See the [FAQs](faq#tenants-resources-and-resource-tickets) where we discuss this topic in great detail.

# Preparation Steps
Once the Photon Controller deployment is complete, you will need to create all of your groups and users then assign them to the appropriate security groups.

In order to configure **System Admin** users, you should:

* Log into Lightwave
* Create PhotonControllerAdmin group defined in your [deployment yml](deployment-template) file
* Add your user to the group

The Photon Controller deployment does not automate this process for you.

## Administering Lightwave
We'll provide the basic steps needed to integrate Lightwave and Photon Controller, but this not a substitute for Lightwave's full documentation. Please take a look at the [Lightwave repo](https://github.com/vmware/lightwave) for more information.

## Finding Lightwave VM
The Photon Controller deployment will place a Lightwave container on one of the management hosts. Before we can begin administering lightwave, let's [find out](determine-lightwave-host) where the container currently resides.

## Using Lightwave dir-cli Utility
You can use the `dir-cli` tool to administer the Lightwave directory. You'll rely on this tool to create both System Administrator or other non-admin users / groups.

# Configuring Authentication
Once we've successfully reached the Lightwave container (and are able to execute the `dir-cli` tool), we can create users and groups.

* First we should [create a System Administrator](creating-system-administrator)
* Once we've created the System Administrator group we can create [tenant and project groups](creating-tenants-projects-and-users)
