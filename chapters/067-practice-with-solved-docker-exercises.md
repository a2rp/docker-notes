# Chapter 067 - Practice with Solved Docker Exercises

Try each prompt before reading its answer. Commands use harmless sample images; check the selected context before running them.

## Exercise 1: show all containers

**Question:** Which command includes stopped containers?

**Answer:** `docker ps -a`.

## Exercise 2: map a port

**Question:** Map host port 8095 to Nginx port 80, binding locally.

**Answer:** `docker run -d --name ex-web -p 127.0.0.1:8095:80 nginx:1.27-alpine`.

## Exercise 3: keep a container after exit

**Question:** Run Alpine to print `done` and remove the container automatically.

**Answer:** `docker run --rm alpine:3.20 echo done`.

## Exercise 4: find a container's image

**Question:** Print the configured image for `ex-web`.

**Answer:** `docker inspect --format '{{.Config.Image}}' ex-web`.

## Exercise 5: persist a file

**Question:** Which storage resource should hold data across container replacement?

**Answer:** A named volume or a deliberately managed bind mount. For example: `docker volume create ex-data`.

## Exercise 6: isolate two services

**Question:** Create a network named `ex-net`.

**Answer:** `docker network create ex-net`.

## Exercise 7: check logs

**Question:** Show the last 15 log lines for `ex-web`.

**Answer:** `docker logs --tail 15 ex-web`.

## Exercise 8: explain a build argument

**Question:** Is `ARG BUILD_ID` automatically a runtime environment variable?

**Answer:** No. `ARG` is for build-time configuration. Use `ENV` or runtime configuration for values the app needs after startup, and do not use either for secrets.

## Exercise 9: set limits

**Question:** Run Nginx with a 256 MiB limit and half a CPU.

**Answer:** `docker run -d --memory=256m --cpus=0.5 nginx:1.27-alpine`.

## Exercise 10: protect local-only access

**Question:** Bind host port 8096 only to loopback.

**Answer:** Use `-p 127.0.0.1:8096:80`.

## Coding challenge: build a persistent local service

Create a named volume, a network, and an Nginx container on host port 8097. Keep the service on the network and mount the volume at `/data`.

**Solved solution:**

```text
docker volume create challenge-data
docker network create challenge-net
docker run -d --name challenge-web --network challenge-net -p 127.0.0.1:8097:80 --mount source=challenge-data,target=/data nginx:1.27-alpine
```

Verify with `docker ps`, `docker volume inspect challenge-data`, and `docker network inspect challenge-net`. Remove the container when done, but keep the volume until its contents are no longer needed.

## Key takeaways

Practice the command, explain why each option is present, and verify the resource before cleanup.

## References

- [Docker documentation](https://docs.docker.com/)
