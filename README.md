# local-static-site

A static web page served by Nginx in a Docker container.

## What it does
- Packages `index.html` into a custom image based on the official Nginx image
- Runs it as a background container on `http://localhost:8080`
- Restarts automatically unless deliberately stopped

## Files
| File | Purpose |
|---|---|
| `index.html` | The web page |
| `Dockerfile` | Builds the image: Nginx base + the page |

## Dockerfile
- `FROM nginx:1.31.11-alpine`: pinned Nginx version on a small Alpine base
- `COPY index.html /usr/share/nginx/html/`: copies only the page into Nginx's web root (not the whole folder, to avoid exposing files like `.git`)
- `EXPOSE 80`: documents that Nginx listens on port 80

## Build and run
```bash
docker build -t nginx-static-site:1.0 .
docker run -d -p 8080:80 --name static-site --restart unless-stopped nginx-static-site:1.0
curl http://localhost:8080
```

## Stop and clean up
```bash
docker rm -f static-site
docker rmi nginx-static-site:1.0
```

## What I learned
- `FROM` builds on an existing image instead of starting from scratch
- `EXPOSE` only documents a port; `-p host:container` actually publishes it
- Nginx runs with `daemon off;` so it stays as PID 1 and the container stays alive
- `--restart unless-stopped` brings the container back after a crash or reboot
- Pin image versions instead of using `latest`
