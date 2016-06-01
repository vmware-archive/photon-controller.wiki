![Photon](http://storage.googleapis.com/project-photon/vmw-logo-photon.svg
"VMware Photon")
# Photon Controller
Photon Platform is a Cloud Management Platform (CMP) built for large scale
multi tenant deployments. It provides an IaaS-style API to create, manage and
destroy Virtual Machines and related resources. The design favors scale, high
churn and self-healing of the infrastructure over a rich feature set or
compatibility with existing systems.

Photon Controller, colloquially referred to at **Photon Platform**, is built
for *cloud-native* applications. While capable of running other workloads, it
is purposefully architected and designed for modern workloads, including
container-based applications.

# Where do I download Photon Controller?
Take a look at the [download](https://github.com/vmware/photon-controller/releases) page.

# How do I install Photon Controller?
Photon Controller can be installed on your laptop on VMware Fusion /
Workstation, or even in your data center on existing ESXi hosts.

Be certain to read the [installation requirements](installation-requirements)
document before starting. Once you're sure you meet the minimum requirements,
you can begin the installation process on [Fusion](fusion-installation),
[Workstation](workstation-installation) or [ESXi](esxi-installation).  

Also note that the Fusion and Workstation deployments are laptop demo environments
and restrict how you can configure the installation or add hosts.  If you want to 
see what this will look like in a true POC or production environment, use the ESXi 
deployment.

# Is it production ready?
Not quite yet. As with most other open source projects, our current release
(v0.8) indicates our confidence in how "production ready" the code is. When
v1.0 lands, we'll be completely confident in your ability to run Photon
Controller in a production-grade environment.

# How do I give feedback?
We love feedback!

* Visit us on [GitHub](http://vmware.github.io/photon-controller)
  * If you run into problems, feel free to open an
[issue](https://github.com/vmware/photon-controller/issues) on Github
* Join the [Photon Controller
group](http://groups.google.com/group/photon-controller) on Google Groups
* Ask questions using the "photon-controller" tag on [Stack
Overflow](http://stackoverflow.com/)

# Great! Where's the project headed?
In the next few weeks we'll be adding documentation addressing the future of
the project.

# Will Photon Controller always be Open Source?
Photon Controller, in its current form, will always remain open source. Like
any other open source project on GitHub, feel free to fork the repo and tinker
to your heart's content. There may be additional functionality added in the
future, such as hooking into VMware NSX or VSAN, that may not be open source.
