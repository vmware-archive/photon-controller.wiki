The basic elements of Photon Controller's multi-tenancy model are tenants,
resource tickets, and projects. We'll discuss how they fit together here.

**Note this page is a stub tracking work in progress**

# Tenants
The top-level tenancy element in Photon Controller is called, fittingly, a
tenant.

# Resource Tickets
Resource tickets represent allocations of physical or virtual objects within
a Photon Controller deployment. They are allocated under a tenant using the
same free-form syntax that you'll find in flavor definitions.

# Projects
Projects represent individual users or groups under a tenant. A project is
assigned resources from a resource ticket at creation time.