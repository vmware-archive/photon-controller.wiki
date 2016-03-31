In a production cloud environment, a set of base images that are generally
made available to users. These base images are then used to create VMs by the
end-user of the platform.

Perhaps you're wondering why we need these images. If so, take a look at our
[FAQ](faq#why-do-i-need-base-images).

# Cluster Images
## A Note on Fusion Deployments
These images are autoamtically downloaded for you if you're performing a
[Fusion](fusion-installation) installation via the installation script. If
you're working with Photon Controller in Workstation or on ESXi you'll manually
download the images.

## Downloading Base Images
Base images are available here:

* [Kubernetes](https://bintray.com/artifact/download/photon-controller/public/UserWorkflow/photon-kubernetes-vm-disk1.vmdk)
* [Mesos](https://bintray.com/artifact/download/photon-controller/public/UserWorkflow/photon-mesos-vm-disk1.vmdk)
* [Swarm](https://bintray.com/artifact/download/photon-controller/public/UserWorkflow/photon-swarm-vm-disk1.vmdk)

## Uploading Images to Photon Controller
Once you've download the images you can upload them to Photon Controller, as
described in the [Images and Flavors](images-and-flavors).

The Mesos, Swarm and K8s cluster base images must be uploaded to Photon
Controller as listed below:

```
photon image create <kubernetes_image_filename> -n photon-kubernetes-vm.vmdk -i EAGER
photon image create <mesos_image_filename> -n photon-mesos-vm.vmdk -i EAGER
photon image create <swarm_image_filename> -n photon-swarm-vm.vmdk -i EAGER
```

To save space you may want to only upload the
images for the orchestration framework you're interested in working with.

As expected, this process will take a bit of time and some disk space.

##Enable The Cluster Type for your Uploaded Images

Get the image IDs for your uploaded Cluster Images

```
photon image list
```

Get the Deployment ID
```
Photon Deployment list
```
Enable each Cluster type with the specific Image ID
```
photon deployment enable_cluster_type "deployment_ID" - k KUBERNETES -i "Kubernetes Image ID"
photon deployment enable_cluster_type "deployment_ID" - k MESOS -i "MESOS Image ID"
photon deployment enable_cluster_type "deployment_ID" - k SWARM -i "SWARM Image ID"
```



# Working with Orchestration Frameworks
Once you've uploaded the base images and enabled the Cluster types for your images, you can begin working directly with the cluster framework of your choice. Follow the links below for instructions on how to work with the framework.

* [Kubernetes](deploy-kubernetes)
* [Mesos](deploy-mesos)
* [Docker Swarm](deploy-swarm)

