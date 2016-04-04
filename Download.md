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
[os x cli tools](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/38/cli/bin/darwinamd64/photon) | <ul><li>md5 = 1a74513e4851bbc9447088a9bd220ae3</li><li>sha1 = b42c816d49f7255abba192a2d26a3a2cc9f70bf2</li></ul>
[linux cli tools](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/38/cli/bin/linuxamd64/photon) | <ul><li>md5 = 5e6c144474263e28cc8bc433b5e3d63c</li><li>sha1 = 753f4855b5daea57fad7b68c305703cb2584b541</li></ul>
[windows cli tools](https://bintray.com/artifact/download/photon-controller/esxcloud-archives/v0.8.0/38/cli/bin/windowsamd64/photon.exe) | <ul><li>md5 = fbb808f603f8de01814808cba2e735d2</li><li>sha1 = 7f676eb4542127f312b39d1342b7cf4ced93112f</li></ul>

