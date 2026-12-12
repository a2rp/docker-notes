# Chapter 019 - Write Your First Dockerfile

## What a Dockerfile does

A Dockerfile is a text recipe that tells Docker how to build an image. Put it in a project directory and build from that directory, called the build context:

```text
docker build -t greeting-app:1.0 .
```

The final dot means “use the current directory as the build context.” Docker can send files from that context to the builder, so keep it focused and exclude unnecessary or sensitive files with `.dockerignore`.

A minimal static page can be served by Nginx:

```dockerfile
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
```

Put this Dockerfile and an `index.html` next to each other. Build and run it:

```text
docker build -t greeting-page:1.0 .
docker run --rm -p 8084:80 greeting-page:1.0
```

Open `http://localhost:8084`. The foreground run keeps logs visible; press Ctrl+C to stop it. Use a pinned base-image tag for repeatability and review updates regularly.

## Useful instruction order

`FROM` chooses a base image. `WORKDIR` sets the working directory. `COPY` adds project files. `RUN` executes build-time commands. `CMD` supplies the default runtime command. Later chapters explain each instruction and how to keep images small and safe.

## Solved exercise

**Question:** What does the dot in `docker build -t greeting-page:1.0 .` select?

**Answer:** It selects the current folder as the build context.

## Coding challenge: add a custom page

Create a file that shows “Hello Docker”, build it, and run it on host port 8085.

**Solution:** Save `<h1>Hello Docker</h1>` in `index.html`, use the two-line Dockerfile above, then build with `docker build -t greeting-page:1.0 .` and run with `docker run --rm -p 8085:80 greeting-page:1.0`.

## Key takeaways

A Dockerfile is a build recipe. The build context controls which files can be used; use only the files the image needs.

## References

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
