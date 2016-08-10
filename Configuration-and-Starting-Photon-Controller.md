To start a cluster of Photon Controller core services, you first need to configure `photon-controller-core.yml` file located at `/etc/esxcloud`. The two main things to configure are peer nodes and authentication parameters. If you do not change anything in this config file then Photon Controller will start alone without any authentication enabled.

After you have configured, you can start the service using following command.

`systemctl start photon-controller`

or on systems without systemd, you can run following command to start the Photon Controller core services.

`run.sh`

You can make the service auto start at boot by enabling the its service file.

`systemctl enable photon-controller`