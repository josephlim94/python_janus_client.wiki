## Run unit tests

`python -m unittest discover test`

## Enable WebSockets

## Enable admin in both HTTP and WebSockets transport

## Note

- There is no need to enable HTTPS and WSS in Janus when using Nginx as reverse proxy. Nginx front is already secured using SSL after applying certbot, Nginx then communicates with Janus on localhost so no need SSL for that.