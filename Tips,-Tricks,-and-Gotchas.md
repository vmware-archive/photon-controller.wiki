### Tips and Tricks

Here are some tips and tricks for working with Photon Controller. 

#### Having trouble installing Photon Controller 1.1?

* Are you sure that your ESXi version is 6.0p4? You can find it at https://my.vmware.com:
   * Release name "ESXi600-201611001"
   * Release date "11/22/2016"
   * Build Number "4600944"
   * [Knowledge Base Article](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2146984)
* Photon Controller's authentication requires Lightwave. During installation, Photon Controller configures your ESXi host with an extra DNS server that points to Lightwave. ESXi can have only three DNS servers; make sure there are no more than two configured before you start the installation, or the installation will fail. If there are three DNS entries, you can delete one of them by running the following commands with the ESXi command-line interface. First, list the DNS entries: `esxcli network ip dns server list`. Second, remove one of them: `esxcli network ip dns server remove --server <IP-address>`.

#### Permitting Root Login During Installation

The Photon Platform installation guide explains how to modify the SSH configuration file to permit root login over SSH so that you can connect to the Lightwave VM to manage the system's security. 

For VMs other than Lightwave, however, there's a shortcut: In the YAML deployment template, you can specify that a VM being deployed by the Photon Platform installer allow root login. The trick is to add the `enable-ssh-root-login` key and set it to `true`. Here's an example for a controller VM named `pc-1`: 

```
controllers:
    pc-1:
      appliance:
        hostref: "esxi-3"
        datastore: "datastore1"
        memoryMb: 8192
        cpus: 4
        enable-ssh-root-login: true
        credential:
          username: "root"
          password: "MySecret1!"
          ...
```

When you add the `enable-ssh-root-login` key and set it to `true`, the installer configures the VM to permit root login over SSH. 

The `enable-ssh-root-login` setting works for all the VMs that you specify in the YAML deployment file except for Lightwave VMs. For each Lightwave VM, you must access its console through ESXi and manually modify the SSH configuration file to permit root login; see the installation guide for instructions. 


### Gotchas

Here are some gotchas to avoid as you work with Photon Controller. 









