# Chapter 063 - Build a Containerized Static Website

## Project goal

Package a static HTML page and serve it with Nginx. The project needs only two files:

```text
static-site/
  Dockerfile
  index.html
```

Create `index.html`:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Container Demo</title>
</head>
<body>
  <h1>My first containerized website</h1>
  <p>This page is served by an Nginx container.</p>
</body>
</html>
```

Create `Dockerfile`:

```dockerfile
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Build and run locally:

```text
docker build -t static-site:1.0 .
docker run -d --name static-site -p 127.0.0.1:8094:80 static-site:1.0
```

Open `http://localhost:8094`. Check `docker logs static-site`. Remove it with `docker rm -f static-site` when done. `EXPOSE` documents port 80; the `-p` option makes it reachable from your host.

## Exercise with answer

**Question:** You change `index.html`. What must you do for the running container to show the updated packaged page?

**Answer:** Rebuild the image and recreate the container. The existing container still uses its original image.

## Coding challenge: add an image

Put `logo.png` in the project and serve it from `/logo.png`.

**Solution:** Add this line to the Dockerfile:

```dockerfile
COPY logo.png /usr/share/nginx/html/logo.png
```

Rebuild with a new tag such as `static-site:1.1`, stop and remove the old container, then run the new tag.

## Key takeaways

A static site can be packaged with a tiny Dockerfile. Rebuild after source changes and publish only to the host address needed for your practice.

## References

- [Docker Compose getting started](https://docs.docker.com/compose/gettingstarted/)
