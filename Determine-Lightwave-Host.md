The Photon Controller deployment will place a Lightwave container on one of
the management hosts. Before we can begin administering Lightwave, we need to
determine where the container resides.

Detailed deployment information is available through execution of the following commands:

``

photon deployment list

photon deployment show

``
Under the Auth section, the endpoint IP address is where the Lightwave container is running.

Management of the Lightwave host is described in greater detail in the
[authentication](authentication) wiki page.
