For a properly working RedELK setup it is required to pay attention to the following requirements.

|  Name  |  Description  |  Specifics to pay attention to  |
| --- | --- | --- |
| Redirector frontend | Name given in the config of the redirector application (Apache, HAProxxy, etc) for the frontend where the traffic was received. | Better not use spaces in the name. |
| Redirector backend | Name given in the config of the redirector application (Apache, HAProxxy, etc) for the backend. <br><br>Use a descriptive name starting with either decoy or c2, e.g. decoy-phishrun1 or c2-https. | **Important to adhere to naming standard; name must start with `c2` or `decoy`** <br><br>Stock Kibana views and dashboards expect the naming standard. Some alarms are hardcoded triggered for these `c2`\* names
| attackscenario | Name of the attack scenario this infra component belongs to. | **An infra component can only belong to a single attackscenario.** <br><br>In case of TIBER this will likely be something like scenario1, scenario2 and scenarioX. Could also be more descriptive, e.g. ransomware, fingain, or your internally used code name.<br><br> Name needs to be the same for all other components in the same scenario; it is an important way for filtering within the Kibana interface. <br><br>The name is given during running the `install-redir.sh` or `install-teamserver.sh` scripts. If entered incorrectly during installation, you can change it in the `/etc/filebeat/filebeat.yml` config file on the specific host. |
| FilebeatID | Name given to the host by Filebeat.<br><br> Not really important, but should make sense in combination with scenario name and name of frontend or backend name. Depending on your setup a name like ‘longhaulc2’ could work for you, but redir23 might as well. | The name is given during running the `install-redir.sh` or `install-teamserver.sh` scripts, as well as in `/etc/cron.d/redelk` on the redelk server. **The name given in the `/etc/cron.d/redelk`file should match the name name used as parameter for the `install-teamserver.sh` script!** <br><br>If entered incorrectly during installation, you can change it in the /etc/filebeat/filebeat.yml config file on the specific host and in /etc/cron.d/redelk |
| Hostname of systems | Actual hostname as defined in `/etc/hostname` | Not important. Use whatever works for your infra deployment. |



