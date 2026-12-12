# Chapter 013 - Read Container Logs and Run Commands Inside

## Read application output

A container's main process can write standard output and standard error. Docker collects that output so you can inspect it:

```text
docker logs web-a
docker logs --follow web-a
docker logs --tail 20 web-a
```

`--follow` streams new lines until you stop viewing them. `--tail 20` limits output to the newest 20 lines. Logs are useful when an app exits, a port is misconfigured, or a request fails. Docker's log retention depends on the logging driver and configuration; production systems should plan retention and avoid logging secrets.

## Run a second command

`docker exec` runs a command in a running container:

```text
docker exec web-a nginx -t
docker exec -it web-a sh
```

`-i` keeps input open and `-t` allocates a terminal. The shell example works only if the image includes `sh`. Minimal images may have no shell or package manager. Exit the shell to return to your host terminal; that does not stop the container's main process.

`docker attach` connects to the main process's streams. Beginners often prefer `exec` for diagnostics because it starts a separate process and is less likely to interrupt the service.

## Solved exercise

**Question:** A container is running but shows an error on startup. Which command reads its output?

**Answer:** `docker logs CONTAINER_NAME`.

## Coding challenge: inspect and test Nginx

Read the last 10 log lines for `web-a`, then validate its configuration inside the container.

**Solution:**

```text
docker logs --tail 10 web-a
docker exec web-a nginx -t
```

If `exec` reports that the container is not running, check `docker ps -a` and its logs first.

## Key takeaways

Use logs to read the application's output and `exec` to start a separate diagnostic command. Do not assume every image contains a shell.

## References

- [Docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
