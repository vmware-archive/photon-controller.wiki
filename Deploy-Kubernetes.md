We're assuming you've deployed Photon Controller using the
[installation](../wiki#how-do-i-install-photon-controller) instructions. Now
you're ready to deploy a 2-node Kubernetes cluster with a Guestbook app,
right?

You're 90% there. First we have to
[prepare](preparing-for-cluster-deployments) for our cluster deployment. This
involve downloading a base Kubernetes image from our mirrors and pushing the
image to Photon Controller. The rest is cake.


# Creating Kubernetes Cluster
First let's create a cluster on our Photon Controller:

`photon cluster create -n Kube2 -k KUBERNETES --dns 192.168.209.2
--gateway 192.168.209.2 --netmask 255.255.255.0 --master-ip 192.168.209.35
--container-network  10.2.0.0/16 --etcd1 192.168.209.36  -s 2`

The container network should be in CIDR format (e.g., 10.2.0.0/16).

If you're deploying this in [Fusion](fusion-installation) or
[Workstation](workstation-installation), skip the creation of etcd node 2 due
to the size constraints of your environment.

We can create these clusters with tiny VMs allowing us to create either larger
clusters, or a cluster with a great number of nodes. See the Best Practices
and Troubleshooting page for details.

## Validate Cluster Creation
This step is not strictly necessary, but gives you a glimpse of what's going
on "under the hood." Browse to `http://192.168.209.31/ui` and log in as `root`
with `VMware1!` as the password.

Note the VMs on the host.

## Environment Size Limitation
After you deploy your app on this cluster, you may need to delete it in order
to create additional clusters in this small environment.  When you are ready
to delete it, run the following command: `photon cluster delete
<cluster_uuid>`.

# Interacting with Cluster(s)
There are a list of commands available to interact with cluster you've just
created. See [interacting with clusters](interacting-with-clusters) for more
information.

# Deploy App to Cluster
Now we want to deploy a basic web server application onto the K8s cluster we
created.

## *nix / Mac Users
* Download the `kubectl` utility for Mac from Google
[here](https://storage.googleapis.com/kubernetes-release/release/v1.0.1/bin/darwin/amd64/kubectl)
* Download the `kubectl` utility for Linux from Google
[here](https://storage.googleapis.com/kubernetes-release/release/v1.0.1/bin/linux/amd64/kubectl)
* Ensure the utilitiy is executable: `chmod u+x kubectl`
* Put `kubectl` in your path (optional for Mac users):
`mv kubectl /usr/local/bin`

## Windows Users
* Download the `kubectl` utility for Windows from Google
[here](https://github.com/kubernetes/kubernetes/releases/tag/v1.0.1)
* Unzip and untar the downloaded zip and use `kubectl.exe` from the source
tree `platforms/windows/amd64/kubectl.exe`

## Download Replication Controller and Service Files
Grab the files below:

* Apache Tomcat [Replication Controller
yml](https://s3.amazonaws.com/photon-platform/artifacts/user-workflow/photon-Controller-Tomcat-rc.yml)
* Apache Tomcat [Service
yml](https://s3.amazonaws.com/photon-platform/artifacts/user-workflow/photon-Controller-Tomcat-service.yml)

Now we can create an application by deploying a replication controller and the
corresponding service. There may be a several minute delay when the image
downloads on the first deployment.

* `kubectl -s 192.168.209.35:8080 create -f <path_to_rc>.yml`
* `kubectl -s 192.168.209.35:8080 create -f <path_to_service>.yml`

The pods should now be running. Confirm via `kubectl -s 192.168.209.35:8080
get pods`. You should see "Running" on the pods you've created.

Congrats: we now have an Apache Tomcat Server running on our Kubernetes
cluster.

## Check Out our Application!
We can view our Tomcat application at
[http://192.168.209.35:30001](http://192.168.209.35:30001).

# Scaling with Kubernetes
We can scale out to multiple Replication Controllers quite easeily using
`kubectl`:

`kubectl -s 192.168.209.35:8080 scale --replicas=2 rc tomcat-server`

After scaling, use `kubectl` to make sure you have two copies of the Tomcat
Server pod.

`kubectl -s 192.168.209.35:8080 get pods`
