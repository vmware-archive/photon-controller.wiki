The basic elements of Photon Controller's multi-tenancy model are tenants,
resource tickets, and projects. We'll discuss how they fit together here.

**Note this page is a stub tracking work in progress**

# Tenants
The top-level tenancy element in Photon Controller is called a tenant. A tenant
has resource tickets and projects. 

A tenant administrator can manage the projects within a tenant. A tenant has a set of
security groups (Lightwave groups) that specifies the set of users that
can act as tenant administrators. 

# Resource Tickets
Resource tickets represent allocations of physical or virtual objects within
a Photon Controller deployment.  They are allocated under a tenant using the
same free-form syntax that you'll find in flavor definitions. You can think of
a resource ticket as being a quota.

Before you create any projects, the tenant must have at least one resource ticket. 

For example, a resource ticket might grant a quota of up to "100 virtual CPUs and 1000 GB of RAM". 
This isn't a guarantee that there are this many resources actually available
(that depends on the deployed hardware), but a limit on how many resources
the tenant may use. 

When you create a resource ticket, it must have at least one limit (e.g. virtual CPUs) and
can specify as many limits as you like. 

There is a strong relationship between flavors and resource tickets. Both of them 
allow you to specify almost arbitrary values that are accounted for. (It is almost arbitrary 
because VM flavors must specify the vm.cpu and vm.memory costs). For example, a resource ticket may 
specify:

* vm.cpu COUNT 100: The user may have up to virtual CPUs
* vm.calories COUNT 3000: The user may use up to 3000 calories (your local accounting metric)

A VM flavor may specify:

* vm.cpu COUNT 2: (This VM will use 2 virtual CPUs)
* vm.memory 2 GB: (This VM will use 2 GB of RAM)
* vm.calories 10 COUNT: (This VM will use 10 calories)

Using this flavor against this resource ticket, a user could create 50 VMs (since each
uses two CPUs). Since the resource ticket does not specify anything about memory, they
have no restrictions on their memory usage. 

# Projects
Projects represent individual users or groups under a tenant. A project is
assigned a subset of the resources from a resource ticket at creation time. 
For instance, if a resource ticket allows 100 virtual CPUs, a project could 
allow anywhere between 0 and 100 CPUs from that resource ticket. This allows
tickets to subdivided amongst multiple projects. 