# Chapter 031 - Create and Use Named Volumes

## Let Docker manage persistent storage

A named volume is storage managed by Docker and can outlive an individual container. Create one explicitly:

```text
docker volume create app-data
docker volume ls
```

Mount it into a container with `--mount`:

```text
docker run -d --name data-demo --mount source=app-data,target=/data alpine:3.20 sleep 1d
```

Write a file, remove the container, then attach the same volume to another container:

```text
docker exec data-demo sh -c 'echo saved > /data/note.txt'
docker rm -f data-demo
docker run --rm --mount source=app-data,target=/data alpine:3.20 cat /data/note.txt
```

The output is `saved`. Named volumes are useful for databases and application data because Docker tracks them separately from containers. A new container can mount the volume again.

Removing a container does not automatically remove a named volume. `docker volume rm app-data` deletes the volume; make sure you have a backup and no active container depends on it before removal.

## Read-only mounts

Use a read-only mount when the container only needs to consume data:

```text
docker run --rm --mount source=app-data,target=/data,readonly alpine:3.20 ls /data
```

Read-only mode prevents writes through that mount but does not replace other security controls.

## Solved exercise

**Question:** What happens to `app-data` after `docker rm -f data-demo`?

**Answer:** The named volume remains and can be mounted into another container.

## Coding challenge: persist a report

Create a volume called `report-data`, write `complete` to a file, then read it from a disposable container.

**Solution:**

```text
docker volume create report-data
docker run --rm --mount source=report-data,target=/reports alpine:3.20 sh -c 'echo complete > /reports/status.txt'
docker run --rm --mount source=report-data,target=/reports alpine:3.20 cat /reports/status.txt
```

## Key takeaways

Named volumes separate durable data from replaceable containers. Remove volumes only when their data is no longer needed and backed up.

## References

- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
