Once your deployment of Photo Controller we can begin interacting with it.

Be sure to read the [authentication](authentication) wiki page if you've
enabled it during your deployment, else you will run into errors when making
API calls to the system.

# Set Target
To interact with the platform, set the target so that your CLI client knows how
to reach the Controller:

`photon target set https://<ip_address>:443`

If you enabled the load balancer during deployment, the IP address in the
`target set` command should be that of the load balancer, not an individual
management node.

# Images
## Creating / Uploading Images
Uploading images to the platform is easy:

`photon image upload <file_path> -n <name> -i <type>`

where `<type>` is either:

* **ON_DEMAND**
* **EAGER**

## List Images
The `photon image list` command can be used to get a list of images (and their
respective IDs) on the system.

## Deleting Images
You can delete an image with `photon image delete <image_id>`.

# Flavors
More information on flavors can be found in the [Images and
Flavors](images-and-flavors) page.

