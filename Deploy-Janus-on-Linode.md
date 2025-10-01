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

Install nginx to act as reverse proxy to Janus.

