## Installation ##
Copy and extract elkserver.tgz on your RedELK server as part of your red team infra deployment procedures.

Run: `install-elkserver.sh` (no parameters required)

This script will install logstash, elasticsearch, kibana and dependencies, install required certificates, deploy the logstash configuration and required custom ruby enrichment scripts, deploy GeoIP databases, install Nginx, configure Nginx, create a local user 'redelk' with the earlier generated SSH keys, install the script for rsyncing of remote logs on teamservers, install the script used for creating of thumbnails of screenshots, install the RedELK configuration files, install crontab file for RedELK tasks, install GeoIP elasticsearch plugins and adjust the template, install the python enrichment scripts, and finally install the python blue team detection scripts.

## Configuration ##
You are not done yet. You need to manually enter the details of your teamservers in `/etc/cron.d/redelk`, as well as tune the config files in `/etc/redelk` (see section below). 

On the ELK server in the `/etc/redelk` directory you can find several files that you can use to tune your RedELK instance for better enrichments and better alarms. Some are mandatory while others are nice to have.

**Mandatory to edit**:
- `/etc/redelk/alarm.json.conf`: details required for alarms to work. This includes API keys for online services (Virus Total, IBM X-Force, etc) as well as the SMTP details required for sending alarms via e-mail. Failing to enter your details in this file will result in RedELK unable to use its alarming functionality.


**Recommended to edit**:
- `/etc/redelk/iplist_redteam.conf` : public IP addresses of your red team, one per line. Convenient for identifying testing done by red team members. Including an address here will set a tag for applicable records in the redirhaproxy-\* index.
- `/etc/redelk/iplist_customer.conf` : public IP addresses of your target, one per line. Including an address here will set a tag for applicable records in the redirhaproxy-\* index.
- `/etc/redelk/iplist_unknown.conf` : public IP addresses of gateways that you are not sure about yet, but don't want to be warned about again. One per line.  Including an address here will set a tag for applicable records in the redirhaproxy-\* index.
- `/etc/redelk/rogue_useragents.conf`: User agents that are known bad when they access your C2 backend. We have included a basic list of UAs like curl, python-urllib and some other tools blue teamers like to use. The list also contains a list of UAs of instant messaging tools such as WhatsApp, Skype and Slack. Very useful for when your C2 us shared amongst analysts using IM. Feel free to add UAs to this list.
- `/etc/redelk/known_testsystems.conf` : beacon characteristics of known test systems. You probably want to add info regarding your own test systems. One per line. Including data here here will set a tag for applicable records in the rtops-* index.
- `/etc/redelk/iplist_alarmed.conf` : one IP per line that you don't want to be alarmed about.
- To change the authentication onto Nginx, change `/etc/nginx/htpasswd.users` to include your preferred credentials. Or `./RedELK/elkserver/etc/nginx/htpasswd.users` prior to initial setup.


**Other config files not recommended to edit**:
- `/etc/redelk/abusebotnetc2ip.conf` : auto-updated list of known C2 IP addresses as listed by abuse.ch
- `/etc/redelk/abusesslcert.conf` : auto-updated list of known hashes of C2 TLS certs C2 as listed by abuse.ch
- `/etc/redelk/roguedomains.conf` : auto-updated list of known bad domains, from multiple sources.
- `/etc/redelk/torexitnodes.conf` : auto-updated list of known TOR exit node IP addresses.
- `/etc/redelk/known_sandboxes.conf` : beacon characteristics of known AV sandbox systems. One per line. Including data here here will set a tag for applicable records in the rtops-* index. This is not really relevant anymore as more and more sandboxes have fully random names.
- `/etc/redelk/redteamdomains.conf` : list of domains as used by your offensive infrastructure. As there is no alarm coded yet to check this, there is no need to edit this file.

If you alter these files prior to your initial setup, these changes will be included in the .tgz packages and can be used for future installations. These files can be found in `./RedELK/elkserver/etc/redelk`.

