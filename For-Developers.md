## Create Virtual Environment

This project uses `poetry` to manage it's virtual environment. Install it here: https://python-poetry.org/ .

## Run unit tests

Enable API secret.

![image](https://github.com/josephlim94/python_janus_client/assets/5723232/32d41a99-0dba-45e7-93dc-4de25c8526c7)

Run all tests: `python -m unittest discover test`

> **_NOTE:_**  The unit tests depend on some media files which is not committed into the repo, and I only have them locally. I'm still looking for a solution for this problem.

## Enable WebSockets

- Assuming Nginx is used
- Assuming cert-bot is setup for the Nginx reverse proxy

![image](https://github.com/josephlim94/python_janus_client/assets/5723232/9f3227bf-dd0d-4069-8157-64c1c394f728)

A block will be created by cert-bot to setup the server in `/etc/nginx/sites-enabled/default`. Run `sudo vim /etc/nginx/sites-enabled/default` then edit the `server` block as above, adding the `location /janusbasews/` block.

## Enable admin in both HTTP and WebSockets transport

Admin API is located on a different port, so instead of exposing another port and worry about firewall, I map a different URL path to the port for Admin API.

Before that, first enable the Admin API.

In Janus HTTP transport config: `sudo vim /etc/janus/janus.transport.http.jcfg`

![image](https://github.com/josephlim94/python_janus_client/assets/5723232/563bfd8b-67b9-4f5b-bb33-3c3cce6fce9c)

In Janus WebSockets transport config: `sudo vim /etc/janus/janus.transport.websockets.jcfg`

![image](https://github.com/josephlim94/python_janus_client/assets/5723232/c763360d-9daf-4786-8824-a91d660ae09c)

Then in Nginx server config: `sudo vim /etc/nginx/sites-enabled/default`

![image](https://github.com/josephlim94/python_janus_client/assets/5723232/ffdd3439-472b-4de0-9efc-4123cf1b1a9d)

For Admin API unit test purposes, enable `token_auth`: `sudo vim /etc/janus/janus.jcfg`

![image](https://github.com/josephlim94/python_janus_client/assets/5723232/c8050882-0c8b-4b32-83e6-eb8c21bf2344)

## Note

- There is no need to enable HTTPS and WSS in Janus when using Nginx as reverse proxy. Nginx front is already secured using SSL after applying certbot, Nginx then communicates with Janus on localhost so no need SSL for that.