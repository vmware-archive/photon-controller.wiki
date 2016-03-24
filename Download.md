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
* **Multi-image Datastore** - Shared datastore is no longer required for
functionality; Photon Controller will automatically handle image replication
amongst the nodes
* **Statistics** - Built-in statistics / metrics using Graphite / Grafana

## Files & Hashes
binary              | hash
------------------- | ----
[install-vm.ova](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/9/installer-vm.ova) | <ul><li>md5 = 806ba302ad18424366db5c66edf96d3f</li><li>sha1 = 179e37adeb2d25c44166a4ebcc498ec6151aefaf</li></ul>
[os x cli tools](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/33.manual/cli/bin/darwinamd64/photon) | <ul><li>md5 = ef12eebbf6886d99b7de45d1bc4e86b7</li><li>sha1 = 0ef2ee45cff9f84801f10c937edcc495c5b25e7a</li></ul>
[linux cli tools](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/33.manual/cli/bin/linuxamd64/photon) | <ul><li>md5 = c670c7da8e3482d1916805f23a46ac3f</li><li>sha1 = 6e1e2bc44bb3f4622946febdb1af9ac6f90b635d</li></ul>
[windows cli tools](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/33.manual/cli/bin/windowsamd64/photon.exe) | <ul><li>md5 = 3cb6c160bd4171863a88ec075bce1727</li><li>sha1 = 88077678e87d86de82450a87f0971c8c1dc1d065</li></ul>

