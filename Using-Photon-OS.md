### Producing a Photon OS VM in Photon Controller

You can download the OVA for the minimal version of Photon OS from Bintray and deploy it in Photon Controller in a matter of seconds. Here's how: 

On your workstation, download the OVA for the minimal version of Photon OS from the following URL: 

	https://bintray.com/vmware/photon/ova

Now open a web browser and connect to the Photon Controller web interface: 

	http://<ip-address-of-load-balancer>

In the Photon Controller web interface, click `Images`, and then click `Upload` image.

![Upload Image](images/upload-image.png)

Click `Browse`, find the OVA for Photon OS that you downloaded, and then click `OK`. The file name for the Photon OS OVA looks something like this, though the version and build numbers might be different: 

	photon-custom-hw11-1.0-13c08b6.ova

To see the progress of the upload, click the image of the clock---the Activity Stream---in the Photon Controller navigation bar. 

After the image uploads, you can start a VM running on Photon OS by clicking `Tenants` in the navigation bar, selecting a project under a tenant, and then clicking `New Virtual Machine`:

![Upload Image](images/new-vm.png)

Fill out the form to create a new VM. In the drop down for `Image`, select the image for Photon OS. For the flavor, you can leave the default, `cluster-other-vm`. Here's an example: 

![Upload Image](images/new-vm-form.png)


After Photon Controller creates the VM, start it by clicking `Actions` in the list of VMs under the project, and then click `Power On`.

You can now connect to the VM and use it in your clusters or for other purposes. On Photon OS, the default password for the root account is `changeme`, and you must change it when you first login. For security, Photon OS forbids common dictionary words for the root password. 

For information about working with Photon OS, see the [Photon OS Administration Guide](https://github.com/vmware/photon/blob/master/docs/photon-admin-guide.md).


