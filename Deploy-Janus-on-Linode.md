## Install

On Ubuntu 24.04

```bash
sudo apt-get update
sudo apt-get install janus janus-demos
```

This will install janus v1.1.2-1build5 and it's corresponding demo files. Send a POST request to check that it is running:

```bash
curl -X POST -H "Content-Type: application/json" -d '{"janus":"info", "transaction": ""}' localhost:8088/janus
```

Expected results:
<img width="1194" height="274" alt="image" src="https://github.com/user-attachments/assets/6a1fd77d-ae6f-40da-88ac-3992dd06d736" />

Useful Info:
- Configuration files in `/etc/janus`
- Demo files in `/usr/share/janus/demos`

## Serve Janus to public

Directly serve it on public IP. Edit `/etc/janus/janus.jcfg` and set `interface = "0.0.0.0"`:

<img width="739" height="138" alt="image" src="https://github.com/user-attachments/assets/15a5c05a-85bb-4e02-9972-d99642c08b6d" />

Configure firewall to open port for Janus.

<img width="1243" height="42" alt="image" src="https://github.com/user-attachments/assets/a1bbe5be-4f92-4180-9265-4e154ef87fd2" />

## Serve Janus demos

Install nginx to serve static files for janus demos.

```bash
sudo apt-get install nginx
curl 0.0.0.0  # This should return some html

sudo vim /etc/nginx/sites-enabled/default
# Configure to set root to /usr/share/janus/demos
# Finally restart nginx
sudo systemctl restart nginx
curl 0.0.0.0  # This should return some longer html with the title "About Janus"
```
<img width="373" height="104" alt="image" src="https://github.com/user-attachments/assets/869abebc-1cd0-4c15-85f8-020af3dda7c5" />

Use Certbot to setup SSL.

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```