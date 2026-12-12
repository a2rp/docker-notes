# Chapter 008 - Run Your First Container

## Start a container

The simplest command is `docker run IMAGE`. Docker creates a container from the named image and starts its default process. For a tiny command-line example:

```text
docker run --rm alpine:3.20 echo "Hello from a container"
```

`alpine:3.20` is the image; `echo ...` replaces the image's default command for this run. The process prints one line, exits, and `--rm` removes the stopped container.

A web server usually runs continuously. Run it detached and publish a port:

```text
docker run -d --name welcome-site -p 8080:80 nginx
```

Open `http://localhost:8080` in your browser. The host receives traffic on 8080 and forwards it to port 80 inside the container. The `-d` option returns control to the terminal while the service runs.

## Observe what happened

```text
docker ps
docker logs welcome-site
docker inspect welcome-site
```

Use `docker ps` to confirm it is running, logs to read its output, and inspect to view detailed configuration. Later chapters explain these commands in depth.

## Names and reruns

Container names must be unique among existing containers. If `welcome-site` already exists, remove it after stopping, or choose a new name such as `welcome-site-2`. Removing a container does not remove the image.

## Solved exercise

**Question:** What does `-p 8080:80` mean?

**Answer:** Map host port 8080 to container port 80. The left side is the host; the right side is inside the container.

## Coding challenge: run a second copy

Start a second Nginx container without a name conflict or host-port conflict.

**Solution:**

```text
docker run -d --name welcome-site-2 -p 8081:80 nginx
```

Now visit `http://localhost:8081`. Both containers can use internal port 80 because they have different host ports.

## Practice question

Why use `--rm` for a one-time `echo` command but not necessarily for a long-running named web service?

**Answer:** The one-time container has no reason to remain after completion. A service is often kept so it can be stopped, inspected, and restarted deliberately.

## Key takeaways

`docker run` creates and starts a container. Use `--rm` for disposable commands, names for manageable services, and port mappings to reach containerized web apps.

## References

- [Run a container](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
