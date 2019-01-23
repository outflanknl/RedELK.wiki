Copy and extract redirs.tgz on your redirector as part of your red team infra deployment procedures.
Run: `install-redir.sh $FilebeatID $ScenarioName $IP/DNS:PORT`

 - $FilebeatID is the identifier of this redirector within filebeat.
 - $ScenarioName is the name of the attack scenario this redirector is
   used for.
 - $IP/DNS:PORT is the IP or DNS name and port where filebeat
   logs are shipped to, this would be the IP/DNS of your RedELK server. Even if you use the default port (TCP/5044) you need to provide this as a parameter.

This script will set the timezone (default Europe/Amsterdam but you can change this inside the script), install filebeat and dependencies, install required certificates, adjust the filebeat configuration and start filebeat.

# HAProxy specifics #
RedELK requires a modification to the default haproxy configuration in order to log more details.

In the 'defaults' section:
```
log-format frontend:%f/%H/%fi:%fp\ backend:%b\ client:%ci:%cp\ GMT:%T\ useragent:%[capture.req.hdr(1)]\ body:%[capture.req.hdr(0)]\ request:%r
```
At 'frontend' section:
```
declare capture request len 40000
http-request capture req.body id 0
capture request header User-Agent len 512
```

## Example HAProxy config file ##
The config below is a working example for HAProxy. This works with the default Cobalt Strike profile.

```global
  log 127.0.0.1 local2 debug
  maxconn 2000
  user haproxy
  group haproxy

defaults
  log     global
  mode    http
  option  httplog
  option  dontlognull
  retries 3
  option redispatch
  timeout connect  5000
  timeout client  10000
  timeout server  10000
  log-format frontend:%f/%H/%fi:%fp\ backend:%b\ client:%ci:%cp\ GMT:%T\ useragent:%[capture.req.hdr(1)]\ body:%[capture.req.hdr(0)]\ request:%r
```