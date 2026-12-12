# Chapter 014 - Start, Stop, Restart, and Remove Containers

## Reuse or recreate?

`docker run` creates a new container. `docker start` starts an existing stopped container. `docker stop` asks the main process to stop gracefully, waiting for a short period before forcing termination. `docker restart` stops and starts the same container.

```text
docker stop web-a
docker start web-a
docker restart web-a
docker rm web-a
```

You normally remove a stopped container. `docker rm -f web-a` forcibly removes a running one, which can interrupt work. Use force only when you understand the effect.

A stopped container keeps its configuration and writable layer. Updating the image does not magically replace the container. A common update process is: pull or build a new image, stop and remove the old container, then create a new container with the desired settings. Keep persistent data in a volume so replacing the container does not erase the data.

## Helpful examples

List all containers, including stopped ones:

```text
docker ps -a
```

Remove a stopped throwaway container:

```text
docker rm old-test
```

Remove several stopped containers by name:

```text
docker rm test-a test-b
```

## Solved exercise

**Question:** You changed the image tag and want the existing container to use the new image. Is `docker restart` enough?

**Answer:** No. Restart reuses the existing container. Recreate it from the updated image and preserve any needed data in external storage.

## Coding challenge: replace a test container

Stop and remove a container called `demo-v1`, then create `demo-v2` from `nginx` on host port 8083.

**Solution:**

```text
docker stop demo-v1
docker rm demo-v1
docker run -d --name demo-v2 -p 127.0.0.1:8083:80 nginx
```

## Key takeaways

Start reuses; run creates. Stop before removing. Recreate containers to adopt image changes and keep important data outside the container layer.

## References

- [Docker container commands](https://docs.docker.com/reference/cli/docker/container/)
