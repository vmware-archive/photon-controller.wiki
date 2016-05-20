This page has links to the Photon Controller bits and related tools, along
with checksums for validating the integrity of the files.

#v0.8 Release
This release includes major changes to the platform:

* **Support for Real-World Deployments** – The Photon Controller installer
supports real-world deployments on ESXi hosts
* **User Interface** – A management and installation UI are included in the
installer-vm.ova release (below)
* **Upgrade** - The v0.8 release includes support for upgrades to future
releases. We also support upgrading from beta1 and beta1-refresh
* **Scalability** - Photon Controller has been scale tested to to thousands of
* hosts and hundreds of thousands of objects
* **Multi-image Datastore** - Singled shared datastore available on all hosts
is no longer required for functionality; Photon Controller will automatically
handle image replication amongst the nodes
* **Statistics** - Built-in statistics / metrics using Graphite / Grafana

## Files & Hashes
binary              | hash
------------------- | ----
[install-vm.ova](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/38/installer-vm.ova) | <ul><li>md5 = c8686a94fc203aab5850a9b1bb727c9f</li><li>sha1 = 99207f0fed97a0caa48bb09acbf0586f9e83685f</li></ul>
[os x cli tools](https://github.com/vmware/photon-controller-cli/releases/download/v0.8.0/photon-darwinamd64) | <ul><li>md5 = ab557b59bb05552144708bc0c570c03e</li><li>sha1 = f56219e7f20f30cb3160ba98787d8531846f9ccf</li></ul>
[linux cli tools](https://github.com/vmware/photon-controller-cli/releases/download/v0.8.0/photon-linuxamd64) | <ul><li>md5 = 872fc50d6620fdd692d6349699bd402d</li><li>sha1 = 7dd98377238dc5887690c3757ebda29c36e01a89</li></ul>
[windows cli tools](https://github.com/vmware/photon-controller-cli/releases/download/v0.8.0/photon-windows.exe) | <ul><li>md5 = c7eb6bf7194ce77e3ba5f13f73a47559</li><li>sha1 = a17452e40bb673eab161d06e4ffe60fe0068eb52</li></ul>

