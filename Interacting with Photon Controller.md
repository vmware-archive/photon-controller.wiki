Once your deployment of Photo Controller we can begin interacting with it.

Be sure to read the [authentication](authentication) wiki page if you've enabled it during your deployment, else you will run into errors when making API calls to the system.

# Set Target
To interact with the platform, set the target so that your CLI client knows how to reach the Controller:

`photon target set https://<ip_address>:443`

If you enabled the load balancer during deployment, the IP address in the `target set` command should be that of the load balancer, not an individual management node.

# Images
## Creating / Uploading Images
Uploading images to the platform is easy:

`photon image upload <file_path> -n <name> -i <type>`

where `<type>` is either:
* **ON_DEMAND**
* **EAGER**

## List Images
The `photon image list` command can be used to get a list of images (and their respective IDs) on the system.

## Deleting Images
You can delete an image with `photon image delete <image_id>`.


# Flavors
The term *flavor* is used when describing the properties of an object in the system, such as a VM or disk.

For example, a user can spin up a VM with 8GB of RAM and 4 CPUs by specifying a *large* flavor, and later spin up another VM with less resources by using a *small* flavor.

You'll note that the system builds two flavors automatically upon deployment:

```
~ % photon flavor list
Using target 'http://10.34.125.43'
ID                                    Name                                    Kind            Cost
60e47139-c874-4f8c-9a6e-500d6b919164  mgmt-vm-ec-mgmt-10-34-124-13f46a5       vm              vm 1 COUNT
                                                                                              vm.flavor.mgmt-vm-ec-mgmt-10-34-124-13f46a5 1 COUNT
                                                                                              vm.cpu 8 COUNT
                                                                                              vm.memory 32756 MB
                                                                                              vm.cost 1 COUNT
90da66fe-788d-4536-a153-b2c8de37e960  mgmt-vm-disk-ec-mgmt-10-34-124-13f46a5  ephemeral-disk  ephemeral-disk 1 COUNT
                                                                                              ephemeral-disk.flavor.mgmt-vm-disk-ec-mgmt-10-34-124-13f46a5 1 COUNT
                                                                                              ephemeral-disk.cost 1 COUNT
Total: 2
```

You'll likely want to create flavors that suit your needs, however. This can be easily accomplished via a `photon flavor create` command:

```
% photon flavor create
Flavor name: medium
Flavor kind (persistent-disk, ephemeral-disk, or vm): vm

Limit 1 (ENTER to finish)
Key: vm.cpu
Value: 3
Unit: COUNT

Limit 2 (ENTER to finish)
Key: vm.memory
Value: 2048
Unit: MB

Limit 3 (ENTER to finish)
Key: 
Creating flavor: 'medium', Kind: 'vm'

Please make sure limits below are correct: 
1: vm.cpu, 3, COUNT
2: vm.memory, 2048, MB
Are you sure [y/n]? y
Using target 'http://10.34.125.43'
Created flavor ID: 81dc09b9-d65f-42c0-90dc-5ee3cc744837
```
