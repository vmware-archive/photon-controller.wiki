Understanding the objects that comprise multitenancy and their relationship is
important when deploying Photon Controller.

# Basic Concepts
## What is a tenant?
Photon Controller is a multi-user system that abstracts physical resources and
allocates them across on behalf of users of the platform.

The tenant is allocated a pool of resources that can be consumed by users of
this tenant. This pool is created through [resource
tickets](FAQ#what-is-a-resource-ticket). The process of provisioning resources
to users is as follows:

* Create tenant
* Create resource tickets with a fixed amount of CPU and RAM
* Create projects that allocate resources from the pool of tenant resources

A tenant can have many projects.

## What is a project?
A project is a way to allocate the pool of resources assigned to
a [tenant](FAQ#what-is-a-tenant) through [resource
tickets](FAQ#what-is-a-resource-ticket).

Tenant administrators create projects based on a resource ticket, and can
impose project-specific limits on ticketed resources. A project can be granted
the right to use all or part of a ticket's resources.

Project users can create VMs and disks by paring images with flavors.

## What is a resource ticket?
A resource ticket is the mechanism for allocated specific pools of resource
(ie. CPU, RAM) to [tenants](FAQ#what-is-a-tenant) and
[projects](FAQ#what-is-a-project).

## Tenants, Resources and Resource Tickets
A tenant is a unit of administrative control. A system administrator creates
tenants and tenant administrators, and uses resource tickets to limit
consumption of resources:

* VMs
* VM memory
* VM CPU capacity

Limits for each class of resource are defined as a tuple that includes a key,
a value and a unit.

Key       | Value (type) | Unit  | Description
--------- | ------------ | ----- | -----------
vm        | integer      | COUNT | The number of Virtual Machines that can be created by all projects using this ticket
vm.memory | integer      | GB    | The amount of virtual memory, in gigabytes, that can be consumed by all virtual machines in all projects using this ticket
vm.cpu    | integer      | COUNT | The number of virtual CPU cores that can be consumed by all virtual machines in all projects using this ticket

A resource ticket is scoped to a singe tenant, persists for the life of the
tenant, and is removed when the tenant is deleted.

