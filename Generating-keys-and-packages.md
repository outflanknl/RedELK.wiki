This step generates TLS key pairs. This is used for encrypting the filebeat traffic between redirectors/teamservers and the RedELK server.

It can be run on any unix based system. But it makes sense completely sense to run this from your dedicated RedELK system.

# In short
1. modify `./certs/config.cnf`
2. run `initial-setup.sh ./certs/config.cnf`
3. copy `teamservers.tgz`, `redirs.tgz` and `elkserver.tgz` to relevant systems

# In detail



Adjust `./certs/config.cnf` to include the right details for the TLS certificates. **Its really important to have the right IP (IP.1) or DNS (DNS.1) name listed in that file!** These need to point to either the IP or the DNS of your RedELK server. Otherwise your TLS setup will not function and Logstash will fail and crash miserably with cryptic errors in its log.

Once done, run: `initial-setup.sh ./certs/config.cnf` This will create a CA, generate necessary certificates for secure communication between redirs, teamserver and elkserver and generates a SSH keypair for secure rsync authentication of the elkserver to the teamserver. 

It also generates `teamservers.tgz`, `redirs.tgz` and `elkserver.tgz` that contain the installation packages for each component. You need to copy these tgz files to the relevant systems (teamservers, redirs en the system you will be using as the central RedELK node).

Rerunning this initial setup is only required if you want new TLS keys to be used. If such is the case, delete the `./certs/redelkCA.*` and `./certs/elkserver.*` files and rerun `initial-setup.sh ./certs/config.cnf`.