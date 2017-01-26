### Tips and Tricks

Here are some tips and tricks for working with Photon Controller. 

#### Having trouble installing Photon Controller 1.1.0?

* Are you sure that your ESXi version is 6.0p4? You can find it at https://my.vmware.com:
   * Release name "ESXi600-201611001"
   * Release date "11/22/2016"
   * Build Number "4600944"
   * [Knowledge Base Article](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2146984)
* Photon Controller's authentication requires Lightwave. During installation, Photon Controller configures your ESXi host with an extra DNS server that points to Lightwave. ESXi can have only three DNS servers: Make sure that you have no more than two configured before you start the installation, or the installation will fail. If there are three DNS entries, you can delete one of them by running the following commands with the ESXi command-line interface. First, list the DNS entries: `esxcli network ip dns server list`. Second, remove one of them: `esxcli network ip dns server remove --server <IP-address>`.

### Gotchas

Here are some gotchas to avoid as you work with Photon Controller. 









