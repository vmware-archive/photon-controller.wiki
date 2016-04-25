We're assuming you've deployed Photon Controller using the
[installation](../wiki#how-do-i-install-photon-controller) instructions. Now
you're ready to deploy a 2-node Mesos cluster, right?

You're 90% there. First we have to
[prepare](preparing-for-cluster-deployments) for our cluster deployment. This
involve downloading a base Mesos image from our mirrors and pushing the image
to Photon Controller. The rest is cake.

### Note on Sizing / Space
The steps below will create 7 VMs. The sizes will vary based on whether this is an ESXi or Fusion/Workstation deployment.  In the Fusion/Workstation deployments, The master VM will have 512MB of RAM, and
workers will each have 256MB. If you're deploying this in
[Fusion](fusion-installation) or [Workstation](workstation-installation), you
may need to delete other clusters in order for this to function properly.

After you deploy your app on this cluster, you may need to delete it in order
to create additional clusters in this small environment.  When you are ready
to delete it, run the following command: `photon cluster delete
<cluster_uuid>`.


# Creating Mesos Cluster
First let's create a cluster on our Photon Controller:

`photon cluster create -n Mesos2 -k MESOS --dns 192.168.209.2 --gateway
192.168.209.2 --netmask 255.255.255.0 --zookeeper1 192.168.209.51 -s 2`

If you're deploying this in [Fusion](fusion-installation) or
[Workstation](workstation-installation), skip the creation of second zookeper
node due to the size constraints of your environment.

## Validate Cluster Creation
This step is not strictly necessary, but gives you a glimpse of what's going
on "under the hood." Browse to `http://192.168.209.31/ui` and log in as `root`
with `VMware1!` as the password.

# Interacting with Cluster(s)
There are a list of commands available to interact with cluster you've just
created. See [interacting with clusters](interacting-with-clusters) for more
information.

Marathon is the "init system" for Mesos and you'll need to find the Marathon
VM's IP address for a later step in the deployment process. There will be
multiple Master nodes and you can use any of them to communicate with the
cluster.

As mentioned in the [interacting with clusters](interacting-with-clusters)
document, you can use the `cluster show` and `cluster list_vms` to get more
information on the deployment of the cluster.


# Deploy App to Cluster
Now we want to deploy a basic web server application onto the Mesos cluster we
created.

* Connect to the Marathon Server from the browser: `http://marathon_ip:8080`
(you can get this IP using the [custer commands](interacting-with-clusters))
* Click **New App** button
* Enter *photon* in the ID field
* Use defaults for CPU, memory and disk
* Enter "5" for the number of Instances
* In the command section, enter:

```
while [ true ] ; do echo 'w0ot! Photon Controller rocks!' ; sleep 2; done
```

This command will be run in 5 separate containers across the cluster.

* Click create
* You'll see the instances start one at a time in the worker nodes
* Expand the *photon* app to see the running containers

At this point you can try to scale the instances to 7.

We can connect to the master server at `http://master_ip:5050`. The active
tasks can be inspected on the master node.

Because of the NAT topology, the VMs on private netowrks cannot access each
other via DNS. Due to this limitation, you cannot drill into the sandboxes of
these VMs. It's possible to fix this, but beyond the scope of this document.

