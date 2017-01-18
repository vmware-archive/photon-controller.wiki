There are multiple steps involved in tying Photon Controller into Lightwave authentication. For more information, see [Authentication](https://github.com/vmware/photon-controller/wiki/authentication).

Here's how to create a system administrator, which is the precursor to creating [tenants, projects and users](https://github.com/vmware/photon-controller/wiki/Creating-Multi-Tenant-Objects).

# Creating an Admin Group
After you [locate](https://github.com/vmware/photon-controller/wiki/determine-lightwave-host) your Lightwave container VM and can access the [dir-cli tool](https://github.com/vmware/photon-controller/wiki/using-dir-cli-tool), you can create a [system administrator](https://github.com/vmware/photon-controller/wiki/authentication#system-administrator) by running the following commands:

* Create the System Admin group: `./dir-cli ssogroup create --name "photonControllerAdmins"`
* Create user: `./dir-cli user create --account pc-admin --user-password Passw0rd! --first-name pc --last-name admin`
* Add user to group: `./dir-cli group modify --name photonControllerAdmins --add pc-admin`

Each command prompts you for an admin password: Use the one you provided in the [deployment YAML](https://github.com/vmware/photon-controller/wiki/deployment-template) file as the value of `oauth_password`. 

The `photonControllerAdmins` group is defined in the [deployment.yml](https://github.com/vmware/photon-controller/wiki/deployment-template).

Type `exit` to get out of the container and then `exit` again to get out of the ssh session.

# Logging on as an Authenticated User
At this point, Lightwave is configured, and Photon Controller is ready to authenticate users and groups with Lightwave.

You log in to Photon Controller as follows:

`photon target login --username pc-admin@<oauth_tenant> --password YourPassword`

In the command, `oauth_tenant` is the Photon Controller security domain; it must be replaced with `esxcloud` in the command: 

	photon target login --username pc-admin@esxcloud --password 'Your$ecret1!'

You can now use the system administrator account to create [tenants, projects and users](https://github.com/vmware/photon-controller/wiki/creating-tenants-projects-and-users).
