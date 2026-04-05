# Task 5

## Web Server Deployment and Secure Configuration

### Installing Nginx

1. Install Nginx:

```bash
sudo apt install nginx
```

2. Verify it's running:

```bash
sudo systemctl status nginx
```

### Creating a Non-Privileged User

1. Created appuser to run the apps:

```bash
sudo useradd -m appuser
```

### Setting Up App1

> Note: We'll be doing all of this stuff as `appuser`, which is why `sudo -u appuser` is used to run most of the commands.

1. Download app1:

```bash
sudo -u appuser wget https://do.edvinbasil.com/ssl/app -O /home/appuser/app1
```

2. Download the SHA256 signature:

```bash
sudo -u appuser wget https://do.edvinbasil.com/ssl/app.sha256.sig -O /home/appuser/app1.sha256.sig
```

3. Verify integrity by comparing the hash of app1 with the contents of the .sig file:

```bash
sha256sum /home/appuser/app1
sudo cat /home/appuser/app1.sha256.sig
```

Since both outputs match, verification is successful.

4. Make it executable:

```bash
sudo chmod +x /home/appuser/app1
```

### Setting Up App2

1. Install git:

```bash
sudo apt install git
```

2. Clone the repository:

```bash
sudo -u appuser git clone https://gitlab.com/tellmeY/issslopen /home/appuser/app2
```

3. Install unzip (required for Bun):

```bash
sudo apt install unzip -y
```

4. Install Bun as appuser:

```bash
sudo -u appuser curl -fsSL https://bun.sh/install | bash
```

5. Moved Bun to system-wide location so it's accessible via sudo:

```bash
sudo mv /home/eko_071/.bun/bin/bun /usr/local/bin/bun
```

- There were a lot of weird issues here because when I ran it as `sudo`, the `bun` command would be missing. And if I ran `bun` normally, some other permission error happened. I ended up just making this a system-wide thing.

6. Copy env file:

```bash
sudo -u appuser cp /home/appuser/app2/.env.example /home/appuser/app2/.env
```

7. Install dependencies:

```bash
sudo -u appuser bun install --cwd /home/appuser/app2
```

### Running the Apps

1. Install tmux:

```bash
sudo apt install tmux
```

2. Start a tmux session:

```bash
tmux new -s apps
```

3. Run app1 in first pane:

```bash
sudo -u appuser /home/appuser/app1
```

4. Split pane with `Ctrl+b` then `"`, then run app2:

```bash
sudo -u appuser bash -c 'cd /home/appuser/app2 && bun run index.ts'
```

5. Detach from tmux with `Ctrl+b` then `d`

6. Verify both apps are running:

```bash
ss -tlnp | grep -E '8008|3000'
```

Output:
```
LISTEN 0      4096               *:8008            *:*
LISTEN 0      512                *:3000            *:*
```

### SSL Certificate

1. Install Certbot:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

2. Get SSL certificate:

```bash
sudo certbot --nginx -d fizzwump.sslnitc.site --register-unsafely-without-email
```

- Certificate is saved at `/etc/letsencrypt/live/fizzwump.sslnitc.site/`

### Nginx Configuration

1. Removed default Nginx config to avoid conflicts:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

2. Created config file for my domain:

```bash
sudo vim /etc/nginx/sites-available/fizzwump
```

Added this to the config file:
```nginx
server {
    listen 443 ssl;
    server_name fizzwump.sslnitc.site;

    ssl_certificate /etc/letsencrypt/live/fizzwump.sslnitc.site/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fizzwump.sslnitc.site/privkey.pem;

    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' https://images.ctfassets.net; object-src 'none';" always;

    location /server1/ {
        proxy_pass http://127.0.0.1:8008;
    }

    location /server2/ {
        proxy_pass http://127.0.0.1:8008/;
    }

    location /sslopen {
        proxy_pass http://127.0.0.1:3000;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name fizzwump.sslnitc.site;
    return 301 https://$host$request_uri;
}
```

- When I enabled CSP, the GitLab logo in the IsSSLOpen? app broke, so I had to add it to the header.

3. Enable the config:

```bash
sudo ln -s /etc/nginx/sites-available/fizzwump /etc/nginx/sites-enabled/
```

4. Test for errors:

```bash
sudo nginx -t
```

5. Reload Nginx:

```bash
sudo systemctl reload nginx
```

Now everything worked without any issues.