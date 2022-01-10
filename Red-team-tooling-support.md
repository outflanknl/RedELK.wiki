## Supported redirector proxy
RedELK currently supports:

| reverse proxy   | Level of support |
| -------------- |:---------------:| 
| HAProxy  | full support - requires modified default log format |
| Apache  | full support - requires modified default log format |
| Nginx  | full support - requires modified default log format | 
| RedWarden | in development |

Important: RedELK requires modified logging of the defaults of your redirector tech in order to get more and relevant info. You can find an example configuration files in the [Redirector installation section](https://github.com/outflanknl/RedELK/wiki/Redirector-installation) and in the [example-data-and-configs folder](https://github.com/outflanknl/RedELK/tree/master/example-data-and-configs)

## Supported C2 frameworks
RedELK currently supports:

| C2 framework   | Level of support |
| -------------- |:---------------:| 
| Cobalt Strike  | full support (logs, keystrokes, screenshots, etc) | 
| PoshC2      | Basic support (logs). Working on keystrokes, screenshots, etc      |
| Covenant | in development      |
| Mythic C2 | in development      |

Want to add your own C2 framework, or want to help us? See the section on this sectionbelow for guidance.


## Adding support for other C2 frameworks
When adding support for a new C2, you should start with basic support before going for full support. Basic means basic log parsing, basic enhancement, etc. Full support includes also downloading of screenshots, keystrokes, etc.

**Start with basic support**

1. Your C2 needs to generate sufficient logging of most important actions. How much is sufficient? Cobalt Strike is descent example on the amount of info. You can check [here](https://github.com/outflanknl/RedELK/blob/master/example-data-and-configs/RedELKFieldnamesV2.md#Index-rtops) for the list of fields that RedELK understands for c2 logs. The more your C2 supports, the better. Some of these fields can be considered too much for basic support, eg ``creds.*``, ``c2.listener.*`` and ``screenshot.*``
2. On the c2server side we need to make sure the logs are ingested by the RedELK component running on the c2 server. We do this by creating a filebeat config file with correct parameters. You can check [here](https://github.com/outflanknl/RedELK/tree/master/c2servers/filebeat/inputs.d) for a few examples.
3. On the ELK server side the logs need to be parsed. We do this with Logstash. So we need to create logstash filter rules. This is were the field list of step 1 comes into play. See the [Cobalt Strike one](https://github.com/outflanknl/RedELK/blob/master/elkserver/docker/redelk-logstash/redelkinstalldata/redelk-main/conf.d/51-filter-c2-cobaltstrike_logstash.conf) as example.


**Full Support**

4. On c2 server side, a cron job runs that copies some basic log files from the source C2 dir to a dedicated directory. This dedicated dir lateron gets synced back to the RedELK server for easy viewing of the full log files straight from the Kibana interface. See example [here](https://github.com/outflanknl/RedELK/blob/master/c2servers/cron.d/redelk_cobaltstrike).
5. Same as previous step we might need extra scripts to gather other relevant data of your C2. This depends on the C2. Some examples [here[(https://github.com/outflanknl/RedELK/tree/master/c2servers/scripts).
6. On the RedELK server side we want some scripts for Logstash to insert URL paths for the extra fun things like screenshots, keylog transcripts, credentials, etc. Some examples [here](https://github.com/outflanknl/RedELK/tree/master/elkserver/docker/redelk-logstash/redelkinstalldata/redelk-main/scripts).
7. Revisit the fields skipped in step 3 to make sure we get maximum value from the logs.

Now, this isn't too hard if you have some experience with the ELK stack. And the examples can be very valuable. So you might be able to produce this all yourself. If not, please create an issue and the maintainers can help you out..