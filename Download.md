This page has links to the Photon Controller bits and related tools, along
with checksums for validating the integrity of the files.

#v1.1.0 Release
See the [release notes](/vmware/photon-controller/wiki/Release-Notes) for a list of relevant changes.

## Files & Hashes
binary              | hash
------------------- | ----
[install-vm.ova](https://github.com/vmware/photon-controller/releases/download/v1.1.0/installer-vm-1.1.0-5de1cb7.ova) | <ul><li>md5 = e730d3018c57d0ac11a8aea620ed928e</li><li>sha1 = 1231576218be4e486f4651be0da2fb8fbf671392</li></ul>
[os x cli tools](https://github.com/vmware/photon-controller/releases/download/v1.1.0/photon-darwin64-1.1.0-5de1cb7) | <ul><li>md5 = 588d3a0194cb4fafc05240d5c78dfb84</li><li>sha1 = 74e412eb7a24af13e3eeddcf9c626ea1783ea745</li></ul>
[linux cli tools](https://github.com/vmware/photon-controller/releases/download/v1.1.0/photon-linux64-1.1.0-5de1cb7) | <ul><li>md5 = fb3d026bb119064d995e442d4e80bed4</li><li>sha1 = 2626739c769c378fbf3f3a03b5d41d56d8563f5e</li></ul>
[windows cli tools](https://github.com/vmware/photon-controller/releases/download/v1.1.0/photon-windows-1.1.0-5de1cb7.exe) | <ul><li>md5 = 1a089abe92ee503028f4be635136c81e</li><li>sha1 = 602a3e939625e44a47c9cc3e72e7c721c28b9dcf</li></ul>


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
[install-vm.ova](https://s3.amazonaws.com/photon-platform/artifacts/installer/v0.8.0/installer-vm.ova) | <ul><li>md5 = c8686a94fc203aab5850a9b1bb727c9f</li><li>sha1 = 99207f0fed97a0caa48bb09acbf0586f9e83685f</li></ul>
[os x cli tools](https://github.com/vmware/photon-controller-cli/releases/download/v0.8.0/photon-darwinamd64) | <ul><li>md5 = ab557b59bb05552144708bc0c570c03e</li><li>sha1 = f56219e7f20f30cb3160ba98787d8531846f9ccf</li></ul>
[linux cli tools](https://github.com/vmware/photon-controller-cli/releases/download/v0.8.0/photon-linuxamd64) | <ul><li>md5 = 872fc50d6620fdd692d6349699bd402d</li><li>sha1 = 7dd98377238dc5887690c3757ebda29c36e01a89</li></ul>
[windows cli tools](https://github.com/vmware/photon-controller-cli/releases/download/v0.8.0/photon-windows.exe) | <ul><li>md5 = c7eb6bf7194ce77e3ba5f13f73a47559</li><li>sha1 = a17452e40bb673eab161d06e4ffe60fe0068eb52</li></ul>
