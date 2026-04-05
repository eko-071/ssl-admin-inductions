# Task 8

## Docker Fundamentals and Personal Website Deployment


### Installing Docker

1. Install Docker:

```bash
sudo apt install docker.io
```

2. Enable Docker to start on boot:

```bash
sudo systemctl enable docker
```

3. Verify it's running:

```bash
sudo systemctl status docker
```

4. Added user to the docker group for non-root access:

```bash
sudo usermod -aG docker eko_071
```

> Note: I had to log out and back in for this to take effect.

5. Test Docker installation:

```bash
sudo docker run hello-world
```

Saw a 'Hello from Docker!' message, so it's working now.

### Creating the Portfolio Website

1. Create a directory for the website:

```bash
mkdir portfolio
```

2. Create the HTML file:

```bash
cd portfolio
vim index.html
```

Added the following:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Portfolio</title>
</head>
<body>
    <h1>Hello, I'm Fahad/eko.</h1>
    <p>This is my portfolio website.</p>
</body>
</html>
```

### Containerizing with Docker

1. Create a Dockerfile:

```bash
vim /home/eko_071/portfolio/Dockerfile
```

Add the following:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

- `FROM nginx:alpine` — uses the official Nginx image based on Alpine Linux
- `COPY` — copies the HTML file into the container where Nginx serves files from

2. Build the image:

```bash
sudo docker build -t portfolio /home/eko_071/portfolio
```

3. Run the container:

```bash
sudo docker run -d --name portfolio --restart always -p 8080:80 -v /home/eko_071/portfolio:/usr/share/nginx/html portfolio
```

- `-d` — Runs in background. This is the detached daemon thing.
- `--name portfolio` — Names the container;
- `--restart always` — Restarts automatically on crash or system boot.
- `-p 8080:80` — Maps port 8080 on host to port 80 in container.
- `-v` — Mounts portfolio directory as a volume for easy content updates.

4. Verify the container is running:

```bash
sudo docker ps
```

### Nginx Reverse Proxy

1. Add portfolio route to Nginx config:

```bash
sudo vim /etc/nginx/sites-available/fizzwump
```

Added this inside the `listen 443 ssl` server block:

```nginx
location /portfolio/ {
    proxy_pass http://127.0.0.1:8080/;
}
```

2. Test and reload Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```