The Photon Controller deployment will place a Lightwave container on one of the management hosts. Before we can begin administering lightwave, we need to determine where the container resides.

# Photon Auth Command
If you know the load balancer address, you can use the photon auth show command to get the IP address of the VM running the Lightwave container.

```
photon@photon-ubuntu:~$ photon auth show
Using target 'http://10.146.65.12:8080'
Enabled:  true
Endpoint: 10.146.65.11
Port:     -
```

You do not need to log in to the system to run this command.

# Manually Discovering Containers
If you do not know the load balancer address, you can query the installer VM to find the addresses of all the management VMs, including the one that runs Lightwave.

* Log in to the management client VM
* Log in as user `photon` with password `vmware`
* Retrieve the deployment ID via `photon -t http://<installer_ip:9000 deployment list`
* Using the deployment ID and the installer IP, execute a `deployment show`, as seen below:

```
photon@photon-ubuntu:~$ photon -t http://InstallerIP:9000 deployment show 706c3e69-4411-448b-9a4a-11c985255f61
Deployment 706c3e69-4411-448b-9a4a-11c985255f61:

  State:                        READY

  Image Datastore:              ds-example-22
  Use image datastore for vms:  true

  Auth Enabled:                 true
  Auth Endpoint:                10.146.65.11
  Auth Port:                    -
  Auth Tenant:                  photon
  Auth Security Groups:         ["photon\\photonControllerAdmins"]

  Syslog Endpoint:              10.20.144.10
  Ntp Endpoint:                 10.20.144.1

  Loadbalancer Enabled:         true

+-----------------+---------------------------------------------+------------------+
| Job             | VM IP(s)                                    | Ports            |
+-----------------+---------------------------------------------+------------------+
| Chairman        | 10.144.121.10, 10.144.121.11, 10.144.121.12 | 13000            |
| Deployer        | 10.144.121.10, 10.144.121.11, 10.144.121.12 | 18000, 18001     |
| Housekeeper     | 10.144.121.10, 10.144.121.11, 10.144.121.12 | 16000, 16001     |
| Lightwave       | 10.144.121.11                               | 443              |
| LoadBalancer    | 10.144.121.12                               | 443, 8080        |
| ManagementApi   | 10.144.121.10, 10.144.121.11, 10.144.121.12 | 9000, 9001       |
| ManagementApiDb | 10.144.121.10                               | 5432             |
| RootScheduler   | 10.144.121.10, 10.144.121.11, 10.144.121.12 | 13010            |
| Zookeeper       | 10.144.121.10, 10.144.121.11, 10.144.121.12 | 2181, 2888, 3888 |
+-----------------+---------------------------------------------+------------------+
...
```

You can see in the example above that the Lightwave container lives in **10.144.121.11**.
