**CURRENTLY ONLY SUPPORT FOR HAPORXY SERVERS**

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

frontend www-https
  option http-buffer-request
  declare capture request len 40000
  http-request capture req.body id 0
  capture request header User-Agent len 512
  log /dev/log local2 debug
  bind :::443 v4v6 ssl crt /etc/letsencrypt/live/haproxy.pem 
  reqadd X-Forwarded-Proto:\ https
  acl path_cs path -m beg /dpixel
  acl path_cs path -m beg /submit.php
  acl path_cs path_reg  ^/[0-z][0-z][0-z][0-z]$ 
  use_backend cobaltstrike-https if path_cs
  default_backend www-decoy
  timeout client 1m

frontend www-http
  mode http
  option http-buffer-request
  declare capture request len 40000
  http-request capture req.body id 0
  capture request header User-Agent len 512
  log /dev/log local2 debug
  bind :::80 v4v6
  reqadd X-Forwarded-Proto:\ http
  acl path_cs path -m beg /dpixel
  acl path_cs path -m beg /submit.php
  acl path_cs path_reg  ^/[0-z][0-z][0-z][0-z]$ 
  use_backend cobaltstrike-http if path_cs
  default_backend www-decoy
  timeout client 1m

backend www-decoy
  mode http
  http-request set-header Host localhost
  server localhost localhost:80

backend cobaltstrike-https
  option forwardfor
  server teamserver ${FQDNteamserver}:443 check ssl verify none

backend cobaltstrike-http
  option forwardfor
  server teamserver ${FQDNteamserver}:80
```