The Photon Controller deployment will place a Lightwave container on one of
the management hosts. Before we can begin administering Lightwave, we need to
determine where the container resides.

# Discovering Lightwave Container
If you do not know the load balancer address, you can query the installer VM
to find the addresses of all the management VMs, including the one that runs
Lightwave.

* Log into each management VM with username `photon` and password `vmware`
* List running Docker containers (`docker ps -a`)

Management of the Lightwave host is described in greater detail in the
[authentication](authentication) wiki page.
