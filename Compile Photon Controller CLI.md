The easiest way to get started with the Photon Controller CLI client is to simply download the pre-compiled version.

# Should I compile?
There are really a limited number of reasons you'd want to go about compiling the binary:

* You love compiling things from source. No problem, we're like that, too.
* You are a developer that's contributing to Photon Controller and added functionality to the CLI that you want to test. Rock on.
* You've hit a bug and are compiling a newer version with the fix. Cool. Please reach out to us, though. We'd be happy to throw the "fixed" compiled binary up on a CDN so that other users don't have to go through the trouble of compiling this by hand if they don't want to.

Still want to compile? Keep reading.

# Compiling CLI from source
It's best to follow the instructions on the [photon-controller-cli](https://www.github.com/vmware/photon-controller-cli) repo. In fact, any directions on this page strictly take precendence over the instructions here. But here's a quick rundown of how to build the CLI tools:

* Ensure you have Go [installed](https://golang.org/doc/install)
* Create a directory to house the photon-controller-cli repo: `mkdir -p ~/go/src/github.com/vmware/`
* Clone the repo into this new directory: `cd ~/go/src/github.com/vmware/ ; git clone https://github.com/vmware/photon-controller-cli.git)`
* Set up your PATH and GOPATH: `export GOPATH=~/go ; export PATH=$PATH:~/go/bin`
* Pull in base tools needed to generate the binary: `make tools`
* Ensure that the Go dependencies for photon-controller-cli are pulled in: `godep restore`

At this point you should be able to simply `make build` and your `photon` binary will be compiled in the `bin/photon`. Feel free to place this binary in a directory in your path.

Again: if there's a disparity between instructions in the `photon-controller-cli` repository and what's listed above, follow the instructions in the repository.

# Testing Binary
You can test the binary by running it without any parameters:

`% bin/photon`

You should then see the `photon help` output:

```
NAME:
   photon - Command line interface for Photon Controller

USAGE:
   photon [global options] command [command options] [arguments...]
   
VERSION:
   Git commit hash: 7ddc90d <- this will change
   
COMMANDS:
   auth			options for auth
   system		options for system operations
   target		options for target
   tenant		options for tenant
   host			options for host
   deployment		options for deployment
   resource-ticket	options for resource-ticket
   image		options for image
   task			options for task
   flavor		options for flavor
   project		options for project
   disk			options for disk
   vm			options for vm
   network		options for network
   cluster		Options for clusters
   availability-zone	options for availability-zone
   help, h		Shows a list of commands or help for one command
   
GLOBAL OPTIONS:
   --non-interactive, -n	trigger for non-interactive mode (scripting)
   --help, -h			show help
   --version, -v		print the version
```

# Hitting a problem?
Chances are there's something wrong with the way your Go environment was set up. If you're really stuck, [ping us](../wiki#something-broke).
