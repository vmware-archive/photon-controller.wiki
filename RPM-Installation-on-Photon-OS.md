Photon Controller core services can be installed using RPMs on Photon OS. To pull latest RPMs and install using TDNF command line tool on Photon OS, you need to create a file `/etc/yum.repos.d/photon-controller.repo` and add following content into it.

```
[photon-controller]
name=VMware Photon Controller Core Services
baseurl=https://dl.bintray.com/vmware/photon-controller/photonos1.0/v1.0.0
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY
gpgcheck=0
enabled=1
skip_if_unavailable=True
```

After above file is created, run following command to refresh the tdnf repo cache.

`tdnf makecache`

And now you can install Photon Controller core services using following command.

`tdnf install photon-controller`

**Trying bleeding edge development bits**

If you want to try out latest code from develop branch then you need to replace baseurl in above repo file with either one of the following.

**Stable develop branch** `baseurl=https://dl.bintray.com/vmware/photon-controller/photonos1.0/stable`

**Unstable/Latest develop branch** `baseurl=https://dl.bintray.com/vmware/photon-controller/photonos1.0/develop`
