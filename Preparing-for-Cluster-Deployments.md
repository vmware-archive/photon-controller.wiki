In a production cloud environment, a set of base images are 
made available for creating virtual machines. If you're wondering why you need base images, take a look at the
[FAQ](faq#why-do-i-need-base-images).

# Cluster Images
## A Note on Fusion Deployments
The base images are automatically downloaded for you if you're installing Photon Controller on Fusion by using the installation script. If
you're working with Photon Controller in Workstation or on ESXi, you must download the images.

## Downloading Base Images

You can download the base images from the following locations: 

* [Kubernetes](https://s3.amazonaws.com/photon-platform/artifacts/cluster/photon-kubernetes-vm-disk1.vmdk)
* [Mesos](https://s3.amazonaws.com/photon-platform/artifacts/cluster/photon-mesos-vm-disk1.vmdk)
* [Swarm](https://s3.amazonaws.com/photon-platform/artifacts/cluster/photon-swarm-vm-disk1.vmdk)

## Uploading Images to Photon Controller
Once you've download the images, you can upload them to Photon Controller. For more information, see [Images](Images). Here's how to upload the base images for Mesos, Docker Swarm, and Kubernetes clusters: 

```
photon image create <kubernetes_image_filename> -n photon-kubernetes-vm.vmdk -i EAGER
photon image create <mesos_image_filename> -n photon-mesos-vm.vmdk -i EAGER
photon image create <swarm_image_filename> -n photon-swarm-vm.vmdk -i EAGER
```

To save space, upload only the
images for the orchestration framework you're interested in working with.

The upload takes some time, and each image consumes some disk space.

##Enabling The Cluster Type for Your Uploaded Images

Get the image IDs for your uploaded cluster images: 

```
photon image list
```

Get the deployment ID:
```
photon deployment list
```
Enable each cluster type with the its image ID:
```
photon deployment enable-cluster-type "deployment_ID" -k KUBERNETES -i "Kubernetes Image ID"
photon deployment enable-cluster-type "deployment_ID" -k MESOS -i "MESOS Image ID"
photon deployment enable-cluster-type "deployment_ID" -k SWARM -i "SWARM Image ID"
```



# Working with Orchestration Frameworks
Once you've uploaded the base images and enabled the cluster types for your images, you can begin working directly with a cluster framework. See the instructions for working with the framework:

* [Kubernetes](deploy-kubernetes)
* [Mesos](deploy-mesos)
* [Docker Swarm](deploy-swarm)
