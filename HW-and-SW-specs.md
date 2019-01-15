Ubuntu 16.04 en 18.04 tested. If you are using a non-APT based Linux system the install script will fail 100% sure.

The footprint on the redirectors as well as the teamservers is insignificant. They only run filebeat, and some local periodic shell scripts.

For the main RedELK server we recommend at least dual core and at least 8GB ram. Also very important: the RedELK server needs to have a TCP port reachable for the redirs and teamservers.
