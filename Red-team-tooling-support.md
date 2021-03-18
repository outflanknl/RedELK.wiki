## Supported C2 frameworks
RedELK currently supports:

| C2 framework   | Level of support |
| -------------- |:---------------:| 
| Cobalt Strike  | full support (logs, keystrokes, screenshots, etc) | 
| PSEmpire      | Basic support (logs). Working on keystrokes, screenshots, etc      |
| Covenant | in development      |
| Mythic C2 | in development      |


## Supported redirector proxy
RedELK currently supports:

| reverse proxy   | Level of support |
| -------------- |:---------------:| 
| HAProxy  | full support - required modified default log format |
| Apache  | full support - required modified default log format |
| Nginx  | full support - required modified default log format | 


Important: RedELK requires modified logging of the defaults of your redirector tech in order to get more and relevant info. You can find an example configuration files in the [Redirector installation section](https://github.com/outflanknl/RedELK/wiki/Redirector-installation) and in the [example-data-and-configs folder](https://github.com/outflanknl/RedELK/tree/master/example-data-and-configs)