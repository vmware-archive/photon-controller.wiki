# Hosts

## Host Maintenance
If you want to do maintenance on a host, you should do the following steps.
Examples are shown with the photon command-line interface.

1. Suspend the host. For example:

  ```
  photon host suspend 40778c18-570b-479e-a92e-5801395376b9
  SUSPEND_HOST completed for 'host' entity 40778c18-570b-479e-a92e-5801395376b9
  ```

1.  Remove all the VMs from the host.

  ```
  photon host list-vms 40778c18-570b-479e-a92e-5801395376b9
  ID                                    Name  State
  4f2fe2d3-7c2a-4f35-b70a-a1d6fec90600  vm-1  READY

  photon vm delete 4f2fe2d3-7c2a-4f35-b70a-a1d6fec90600
  DELETE_VM completed for 'vm' entity 4f2fe2d3-7c2a-4f35-b70a-a1d6fec90600  
  ```

1.  Enter maintenance mode for the host. This can’t be done if there are VMs on it.

  ```
  photon host enter-maintenance 40778c18-570b-479e-a92e-5801395376b9
  ENTER_MAINTENANCE_MODE completed for 'host' entity 40778c18-570b-479e-a92e-5801395376b9
  ```

1.  Perform your maintenance. There are two options here.
  1. If you’re doing maintenance that could affect the version of software,
  it’s best to delete the host from the system first. (`photon host delete ...`)
  When you add the host back, it will reinstall the Photon Controller agent on
  the host.
  1. If you’re doing smaller maintenance, perform the maintenance then exit maintenance mode:

    ```
    photon host exit-maintenance 40778c18-570b-479e-a92e-5801395376b9
    EXIT_MAINTENANCE_MODE completed for 'host' entity 40778c18-570b-479e-a92e-5801395376b9
    ```

Please note that you can only suspend a host if it's in the READY
state, and you can enter maintenance mode for a host if it's in the
suspended state and there are no VMs on the host. 

## Host States
1. ```CREATING``` Host is being created
2. ```NOT_PROVISIONED``` Host added, but no agent installed yet
3. ```READY``` Host is ready
4. ```MAINTENANCE``` Host is in maintenance. No VM is running on the host.
5. ```SUSPENDED``` Host suspended. Existing VMs are still running but won't allow to add new VMs.
6. ```ERROR``` Host Error states. Such as provisioning failed, etc.
7. ```DELETED``` Infrastructure use only