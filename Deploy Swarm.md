We're assuming you've deployed Photon Controller using the [installation](../wiki#how-do-i-install-photon-controller) instructions. Now you're ready to deploy a 2-node Swarm cluster, right?

You're 90% there. First we have to [prepare](preparing-for-cluster-deployments) for our cluster deployment. This involve downloading a base Swarm image from our mirrors and pushing the image to Photon Controller. The rest is cake.

# Creating Swarm Cluster
First let's create a cluster on our Photon Controller:

`photon cluster create -n Swarm2 -k Swarm --dns 192.168.209.2 --gateway 192.168.209.2 --netmask 255.255.255.0 --etcd1 192.168.209.55  -s 2`

If you're deploying this in [Fusion](fusion-installation) or [Workstation](workstation-installation), skip the creation of etcd node 2 due to the size constraints of your environment.

## Validate Cluster Creation
This step is not strictly necessary, but gives you a glimpse of what's going on "under the hood." Browse to `http://192.168.209.31/ui` and log in as `root` with `VMware1!` as the password.

## Environment Size Limitation
After you deploy your app on this cluster, you may need to delete it in order to create additional clusters in this small environment.  When you are ready to delete it, run the following command: `photon cluster delete <cluster_uuid>`.

# Interacting with Cluster(s)
There are a list of commands available to interact with cluster you've just created. See [interacting with clusters](interacting-with-clusters) for more information.

# Deploy App to Cluster
Now we want to deploy a basic application onto the Swarm cluster we created.

* Grab the latest Docker Client [here](https://www.docker.com/docker-toolbox)
* Get the Swarm master VM IP using the [cluster commands](Interacting-with-Clusters)
* Use the Swarm master IP to interact with the cluster:
`export DOCKER_HOST="tcp://<master_vm_ip>:8333`

All of the Docker commands you've come to know and love are available for use via the Docker CLI tool.
