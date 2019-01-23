## HW and SW specs
The main RedELK component needs to be installed on a dedicated system. Ubuntu 16.04 and 18.04 were tested for this. If you are using a non-APT based Linux system the install script will fail 100% sure.

For the main RedELK server we recommend at least dual core and at least 8GB ram. Also very important: the RedELK server needs to have a TCP port reachable for the redirs and teamservers.

Besides the installation on the central RedELK system, you also need to run installers on your teamservers and on your redirectors. The footprint on the redirectors as well as the teamservers is insignificant. They only run filebeat to monitor the relevant logs and forward them to your RedELK system, and some local periodic shell scripts.


## Supported red team tools

RedELK currently supports:
- Cobalt Strike teamservers
- HAProxy for HTTP(S) redirector only at this moment. We are working on support for Apache and Nginx.

You can find an example HAProxy config in the [Redirector installation section](https://github.com/outflanknl/RedELK/wiki/Redirector-installation)