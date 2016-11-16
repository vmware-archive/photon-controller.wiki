# Datastores

## Image Datastores
An image datastores is an ESXi datastore that is shared between multiple ESXi
hosts. (Technically it does not have to be shared, but it usually is.)

## Image Replication and Datastores
A typical installation is to have a small set of image datastores shared between
hosts (typically one image datastore per host) and one or more local datastores
on each host.

When you create an image in Photon Controller, you specify that it is
ON_DEMAND or EAGER. In either case, it will be transferred to all
image datastores in the system.  If you specify EAGER, it will also be
transferred to all the other datastores in the system. This can result
in faster VM creation, but it uses more storage. If you specify
ON_DEMAND and the ESXi host that was chosen to host the VM has a
datastore in addition to the image datastore, the image will be copied
from the image datastore to that datastore. (If there is more than one
local datastore, a single datastore is chosen.) ON_DEMAND uses less
storage, but it takes longer to create the VM.

When you configure Photon Controller, you can specify the set of
allowed datastores.  If you do not specify the set, Photon Controller
will use all datastores that it find. Images will only be replicated
or copied to the set of allowed datastores. Please note that
datastores attached at runtime (not just when the system is created)
will be found and will be used if they are allowed. 

It is acceptable to have exactly one datastore in your deployment, if it is
shared across all hosts. This is a simple setup because it does not require any
replication, but it does require that your datastore can support the the load
that will be placed on it.