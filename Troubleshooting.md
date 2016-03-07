This document describes troubleshooting steps you can take if you run into
issues installing Photon Platform in your environment. If you read through
this document and your issue is not resolved, pleae reach out to us!

* You can visit us on [Google Groups](http://groups.google.com/group/photon-controller) and drop us a line
* If you prefer, open a GitHub [issue](https://github.com/vmware/photon-controller/issues)

---

# General Troubleshooting
## Where Do I Find Log Files?
Log files are located in the `/vagrant/log` directory in the Photon Controller
devbox VM. You can ssh into the controller using the `root`/`vmware` default
credentials.

The following logs are the most valuable:

* **deployer.log** - handles the cluster logging commands. If you have an error
in a cluster create, for example, you might start here.
* **management-api.log** - captures the results of API calls and is where you
can look for errors that come back to your CLI client.

## Image Upload Failure
Verify the filepath you entered.

## Reserve_Resorce Error
A Reserve_Resource error may look something like this:


```
2015/11/10 01:08:12 esxcloud: Task '48b474d6-1773-4dca-a5cb-7a45a38e1904' is in error state. Examine task for full details.API Errors: [esxcloud: { HTTP status: '0', code: 'InternalError', message: 'Failed to rollout SwarmEtcd. Error: MultiException[java.lang.IllegalStateException: VmProvisionTaskService failed with error [Task "CREATE_VM": step "RESERVE_RESOURCE" failed with error code "InternalError", message "null"]. /photon/clustermanager/vm-provision-tasks/24537ef5-5757-42ea-81ff-3b63cc5734b6]', data: 'map[]' }]
```

This error signifies that the scheduler was unable to place the VM on your ESXi
host.

There can be several root causes:

* Your ESXi host may be low on resources (usually RAM if installing on Fusion
or Workstation)
* You have no correctly added the host to Photon Controller. Carefully review
the [installation](Install) instructions.
    * Confirm the host is in **READY** state via `photon host list`
* It is also possible one or more critical components in Photon Controller has
stopped. All of the components that comprise the Photon Controller run inside
of Docker containers
    * Log into 192.168.209.29 (`root`/`vmware`)
    * Execute `docker ps`
    * You should see 8 containers with status **up**
    * If one is not running, check Docker logs for further information

## Image Upload Fails
Image uploads can fail if you have previously run the `photon host create`
command and then deployed a new Photon Controller devbox VM without first
removing the agent VIB from the ESXi VM.

The original agent will attempt to register itself with your new Photon
Controller using the old deployment configuration.

You can remove the VIB following [these](FAQ#removing-agent-vib) directions.

## My services aren't registering properly
Upon deployment all control plane services should be registered in Zookeeper.
You can confirm as follows:

`zlookup -z zookeeper-hostIP:2181`

---

# Fusion / Workstation Troubleshooting
## Confirm ESXi Deployed Correctly
You can verify that your ESXi node was deployed properly via
`root@192.168.209.31` with password `VMware1!`.

## Failure in Allocating Resources
You may run into resource contention issues if you're installing on Fusion or
Workstation.

If you attempt to create a cluster and see messages containing a failure in
"Allocate Resources," you may have used all the resources available on your
ESXi VM. You can confirm this by logging in to the Host Client at:

`https://192.168.209.31/ui/`

and sign in via `root`/`VMware1!`.

The host navigator will show you the utilized CPU, memory and storage. Because
many users will install this on their laptop via Fusion or Workstation, the
memory will likely be the point of contention. Because many VMs will allocate
512MB - 1GB of memory it becomes easy to see how memory can become an issue.

Installation to a laptop via Fusion or Workstation will generally support only
a single cluster running at one time. Mesos is particularly problematic
because of the number of required components: Zookeeper, Master node, Marathon
node, and finally worker nodes.

You *may* be able to shrink the instances that comprise the cluster by
changing flavors, as listed in [images and flavors](images-and-flavors).

It's probably best to simply delete clusters if they're not longer being used,
though. See [interacting with clusters](interacting-with-clusters) for more
information.

## SwarmMaster Rollout Failure
A user may occasionally hit a `Failed to rollout SwarmMaster` error, almost
always in a Fusion / Workstation environment.

The symptoms surrounding this error are as follows:

* API call to Photon Controller to create cluster is sent
* System hangs at step 4/5 for more than 10 minutes
* Error is then reported

The cause for this error is networking configuration. If DHCP services are not
enabled on VMNET_8, the Controller cannot finish creating the cluster.

You can enable DHCP in /Library/Preferences/VMware\ Fusion/networking by
setting `VMNET_8_DHCP` to `yes`.

It is also possibel that memory is heavily constrained, which can cause Photon
Controller containers to stop when contention is not alleviated. If you have
enough RAM, increasing beyond the default 3GB on Fusion / Workstation
deployments may help alleviate the problem.

You can also check *Out of Memory* errors via `dmesg`.

## Mesos Cluster Failure
You've more than likely run out of available resources.

In a Fusion / Workstation installation, memory contention can be a real
problem. Mesos clusters will take up more RAM than K8s and Swarm clusters.

There are some additional steps you can take to troubleshoot:

* Verify that you have at least 7GB of RAM available on your ESXi Host VM.
* Verify netwrk configuration for Zookeper nodes:
     * IPs should be assigned in 192.168.209.3 - 127 range
     * Gateway and netmask should be configured properly
     * IP is not already in use (i.e., no address collision)
* Verify that you have uploaded the Mesos image and the name starts with
**photon-mesos-vm**

As mentioned above, you *may* be able to shrink the instances that comprise
the cluster by changing flavors, as listed in [images and
flavors](images-and-flavors).

It's probably best to simply delete clusters if they're not longer being used,
though. See [interacting with clusters](interacting-with-clusters) for more
information.

