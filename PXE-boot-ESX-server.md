# PXE boot guide

## Overview
This document explains how to PXE boot ESX server inside VMware office, which works for either nested ESX server or regular one.

## Steps

- Step 1: Boot your machine up, and get MAC address of your machine. 
  - nested: start the VM and copy it from `edit setting`
  - bare medal: get it in BIOS
- Step 2: Figure out which version of ESX to install
  - e.g. 6.5u1 is this `mts/builder-pxe/ob/vsphere65ep1/release/clean/4744863/server-visor/7702164`
  - To get the path to ESX server build, you need a dbc account which you can request here: https://buildweb.eng.vmware.com/dbc/ 
  - When you login your dbc machine (ssh agui@pa-dbc1109), you will see the path under root. e.g. `/mts/builder-pxe/ob/vsphere65ep1/release/clean/4744863/server-visor/7702164`.
- Step 3: Figure out which PXE server to use
  - Every location has a PXE server, for example, in Palo Alto team's location, it is called `PromA`.
  - run `ssh pxeuser@suite ./PXEconfig.pl --help` to get the available list of locations.
- Step 3: run PXEConfig
  - ssh pxeuser@suite.eng.vmware.com ./PXEconfig.pl -m [MAC] -f [PATH_TO_IMAGE] -l [LOCATION]
- Step 4: Boot your machine up