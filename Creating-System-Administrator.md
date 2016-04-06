There are multiple steps involved in tying Photon Controller into Lightwave authentication. Please see [this](authentication) page for more details.

Here we'll discuss the process of creating a System Administrator, which is the precursor to creating [tenants, projects and users](creating-tenants-projects-and-users).

# Creating Admin Group
Once you've [found](determine-lightwave-host) your Lightwave container VM and can access the [dir-cli tool](using-dir-cli-tool), you can proceed.

Let's create our [System Administrator](authentication#system-administrator):

* Create the System Admin group: `./dir-cli ssogroup create --name "photonControllerAdmins"`
* Create user: `./dir-cli user create --account pc-admin --user-password Passw0rd! --first-name pc --last-name admin`
* Add user to group: `./dir-cli group modify --name photonControllerAdmins --add pc-admin --password YourPassword`

For each of the commands above you’ll be prompted for an admin password: use the one you provided in the [deployment yml](deployment-template) file (specifically `oauth_password`).

Note that the `photonControllerAdmins` group is defined in the [deployment.yml](deployment-template).

Type `exit` to get out of the container and then `exit` again to get out of the ssh session.

# Authenticate with Photon Controller
At this point Lightwave is configured and Photon Controller should know how to authenticate against Lightwave.

You may then authenticate against Photon Controller as follows:

`photon target login --username pc-admin@oauth_tenant`

You can now use this System Administrator to create [tenants, projects and users](creating-tenants-projects-and-users).
