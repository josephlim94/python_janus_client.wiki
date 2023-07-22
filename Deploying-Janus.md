## Natively on GCP Debian 11 Compute Engine

```bash
sudo apt-get update
sudo apt-get install janus janus-demos
```
This will install janus v1.1.2-1 and it's corresponding demo files.

Install nginx to act as reverse proxy to janus.

On GCP, allow HTTP and HTTPS traffic to your VM instance.

![image](https://github.com/josephlim94/janus_gst_client_py/assets/5723232/57d8692a-505c-4dfd-943f-4dec6f8537ec)

Configure nginx to serve janus demo files.
```shell
sudo vim /etc/nginx/sites-enabled/default
# Configure to set root to /usr/share/janus/demos
# Configure proxy for janus
```

![image](https://github.com/josephlim94/janus_gst_client_py/assets/5723232/b0f1db1d-048f-45c9-bc86-ea94cee9b228)

Get public IP from GCP and access it from browser. Should be able to open Janus demos page.

### Running Janus Echotest Demo

Configure settings.js at `/usr/share/janus/demos/settings.js`.

Set the server variable according to how nginx was configured.

`token` and `apisecret` is not required unless you've configured janus for it in `/etc/janus/janus.jcfg`, but should still set it to null as the variable name will be referenced in demo js code.

Configure ice server.

```js
var server = null;
if(window.location.protocol === 'http:')
        server = "http://" + window.location.hostname + "/janusbase/janus";
else
        server = "https://" + window.location.hostname + "/janusbase/janus";

var token = null;
var apisecret = null;

var iceServers = [];
// iceServers = [{ urls: "stun:stun.l.google.com:19302" }];
```

Setup HTTPS to your nginx server as secure context is required to use `MediaDevices`.

## Using Docker.

Based on canyan/janus-gateway

https://hub.docker.com/r/canyan/janus-gateway

Janus config files in /usr/local/etc/janus/

User `docker cp` to copy out the files in it, then use docker mount on that directory, after editing the config files.

Run container in background.

Deploy nginx... I give up :(