# Chapter 010 - Name, Inspect, and Explore Containers

## Give containers useful names

Readable names make commands easier than copying long IDs:

```text
docker run -d --name reports-web nginx
docker ps --filter name=reports-web
docker inspect reports-web
```

Names must be unique among containers on the same engine. A good name hints at the app and role, such as `inventory-api` or `test-database`.

## Inspect selected details

`docker inspect` returns structured JSON with image, state, network, mounts, and configuration. The full result can be long. Use a format expression to print one value:

```text
docker inspect --format '{{.State.Status}}' reports-web
docker inspect --format '{{.Config.Image}}' reports-web
```

The exact output fields depend on the object and Docker version. You can also use `docker container ls --format` to choose columns:

```text
docker container ls --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"
```

## Explore a container carefully

`docker exec` runs a new process inside a running container. It does not replace the main process.

```text
docker exec reports-web nginx -t
```

A shell may not exist in a minimal image, so `docker exec -it reports-web sh` can fail. Avoid installing debugging tools inside a production container just to inspect it; use logs, inspect output, and purpose-built debug images where appropriate.

## Solved exercise

**Question:** What is the difference between `docker exec` and `docker run`?

**Answer:** `run` creates and starts a new container; `exec` runs another command inside an already-running container.

## Coding challenge: show name and status

Display container names and statuses in a readable table.

**Solution:**

```text
docker container ls -a --format "table {{.Names}}\t{{.Status}}"
```

The `-a` includes stopped containers as well.

## Key takeaways

Name resources clearly, inspect only the details you need, and remember that a container may not include a shell.

## References

- [Docker inspect](https://docs.docker.com/reference/cli/docker/container/inspect/)
