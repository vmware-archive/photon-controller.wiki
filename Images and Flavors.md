Images and flavors are basic buliding blocks for how users interact with
Photon Platform. Here we'll cover some of the basic ideas around flavors and
images.

# Images
An image represents a category of virtual machine or disk. You can create an
image by uploading an OVA, vmdk, or ISO file to the system's shared image
store. You can also create an image by capturing an instance of a powered-off
VM or unattached disk. The system administrator typically provisions the
system with a variety of images to share across all tenants.

Tenants can also create images of their own that are not shared with other
tenants. An image does not include any information about the resources the
virtual machine or disk consumes. Before you can use a VM or disk image,
a system administrator must create one or more flavors of the appropriate
kind.

## Creating Images
As described in the [preparing for cluster
deployments](preparing-for-cluster-deployments), creating an image is very
simple:

`photon image create <image_filename> -n <image_name> -i <image_type>`

## Verifying Upload
You can verify the image was uploaded properly by examining the output of
`photon image list`.

# Flavors
A flavor is a named collection of settings for a VM or disk image. Flavors are
specified with tuples similar to the ones used in creating resource tickets.
To create VM or disk, you must specify both an image and a flavor.

## Creating Flavors
Creating flavors can be performed via a `photon flavor create`. You'll be
prompted for a few details and then the flavor will be created, as seen below.

```
~ % photon flavor create
Flavor name: tiny
Flavor kind (persistent-disk, ephemeral-disk, or vm): vm

Limit 1 (ENTER to finish)
Key: vm.cpu
Value: 1
Unit: COUNT

Limit 2 (ENTER to finish)
Key: vm.memory
Value: 512
Unit: MB

Limit 3 (ENTER to finish)
Key: 
Creating flavor: 'tiny', Kind: 'vm'

Please make sure limits below are correct: 
1: vm.cpu, 1, COUNT
2: vm.memory, 512, MB
Are you sure [y/n]? y
Using target 'https://10.18.155.101:443'
Created flavor ID: d168da40-71d2-4ccf-ac94-eda8fa3b081c 
```

## List All Flavors
We can list all flavors configured on the system, as follows:

```
<snip>
~ % photon flavor list
Using target 'https://10.18.155.101:443'
ID                                    Name                                    Kind            Cost
d168da40-71d2-4ccf-ac94-eda8fa3b081c  tiny                                    vm              vm.cpu 1 COUNT
                                                                                              vm.memory 512 MB
Total: 6
<snip>
```

We removed several results for brevity.

## Show Flavor Details
To see details about the flavor, we can use a `photon flavor show <id>` command:

```
~ % photon flavor show d168da40-71d2-4ccf-ac94-eda8fa3b081c
Using target 'https://10.18.155.101:443'
Flavor ID: d168da40-71d2-4ccf-ac94-eda8fa3b081c
  Name:  tiny
  Kind:  vm
  Cost:  [vm.cpu 1 COUNT vm.memory 512 MB]
  State: READY
```

## Create Cluster with New Flavor
Let's say you wish to shrink the instances that comprise your Mesos cluster.
After going through the process of [creating](#creating-flavors) your new
flavor, re-create the cluster utilizing the new sizing.

`photon cluster create -n Mesos2 -k MESOS <...> --vm_flavor tiny`

