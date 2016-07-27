# Datastores

## Image Datastores
An image datastores is an ESXi datastore that is shared between multiple ESXi
hosts. (Technically it does not have to be shared, but it usually is.)

## Image Replication & Datastores
A typical installation is to have a small set of image datastores shared between
hosts (typically one image datastore per host) and one or more local datastores
on each host.

When you configure Photon Controller, you can specify the set of allowed datastores.
If you do not specify the set, Photon Controller will use all datastores that it
finds (and it will find them if they are attached at runtime.) Images will only
be replicated to the set of allowed datastores.

When you create an image in Photon Controller, you specify that it is ON_DEMAND
or EAGER. In either case, it will be transferred to all image datastores in the system.
If you specify EAGER, it will also be transferred to all the other datastores
in the system. This can result in faster VM creation, but it uses more storage.

It is acceptable to have exactly one datastore in your deployment, if it is
shared across all hosts. This is a simple setup because it does not require any
replication, but it does require that your datastore can support the the load
that will be placed on it.

THINGS I DON'T UNDERSTAND:

1. If we have exactly one datastore, nothing is replicated--correct?
2. If we have one image datastore and one other datastore on an ESXi host:
  a. If an image is EAGER, we'll always replicate it?
  b. If an image is EAGER and we make a VM based on it, we'll always use the image on the local datastore?
  c. If an image is ON_DEMAND, will we always replicate it to the local datastore when we make the VM?
  d. I understand that we make the VM as a linked-clone. Do we always do that? For both ON_DEMAND and EAGER?
3. If we have two local datastores on an ESXi host, how do we decide which one to use for the image?
