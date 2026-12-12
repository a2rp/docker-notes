# Chapter 009 - Understand Container Lifecycle and State

## A container has a lifecycle

A container starts when its configured process starts. It runs while that process is alive. When the process exits, the container stops, but its metadata and writable layer remain until you remove it. This lets you inspect why it exited or start it again.

```text
docker run -d --name sample nginx
docker ps
docker stop sample
docker ps -a
docker start sample
docker restart sample
```

`docker ps` only shows running containers. After `stop`, the container is still present and appears in `docker ps -a`. `start` reuses that container; `run` would create a new one.

A container's main process matters. If that process exits, the container stops even if you expected a service to remain. A container is not a tiny virtual machine waiting for someone to log in; it is designed to run a process.

## Exit status and logs

A completed container has an exit code. Code `0` generally means success; a non-zero code signals an error or special result. Read the output with `docker logs NAME` and inspect state with `docker inspect NAME`.

```text
docker run --name success alpine:3.20 sh -c "exit 0"
docker run --name failure alpine:3.20 sh -c "exit 2"
docker ps -a
```

These containers stop immediately because their shell commands finish. Their different exit codes help explain the outcome.

## Solved exercise

**Question:** After `docker stop sample`, does `docker ps` show it?

**Answer:** No. `docker ps -a` shows stopped containers.

## Coding challenge: keep a test container

Run a container that prints `done`, exits successfully, and remains available for inspection.

**Solution:** `docker run --name finished alpine:3.20 echo done`. Do not add `--rm`; after it exits, inspect it with `docker ps -a` and `docker logs finished`.

## Key takeaways

Stopped is not the same as removed. `start` reuses an existing container; `run` creates a new one. The container's main process controls its running state.

## References

- [Docker container commands](https://docs.docker.com/reference/cli/docker/container/)
