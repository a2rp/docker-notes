# Chapter 040 - Troubleshoot Container Networking

## Check the path in order

When a service cannot connect, separate the possible causes:

1. Is the container running? Use `docker ps -a`.
2. Is the process listening on the expected container port?
3. Are the two containers attached to a shared network?
4. Is the client using the correct service name and internal port?
5. Is the host port published if the client is on the host?
6. Is the app listening on an address reachable from other containers, rather than only its own loopback interface?

Useful inspection commands:

```text
docker inspect api
docker network inspect app_default
docker port web
docker logs api
```

A web process bound only to `127.0.0.1` inside its container may not accept traffic from another container. Many server frameworks must bind to `0.0.0.0` inside the container. Confirm the framework's configuration rather than changing network settings blindly.

## Common mistakes

- Using `localhost` for another service from inside a container.
- Publishing a database's port but forgetting the app and database need a shared network.
- Mapping the wrong container port.
- Testing a name from a container that is not on the same network.
- Assuming a published port means the application itself is healthy.

## Solved exercise

**Question:** A browser reaches `localhost:8088`, but the app container maps `8088:3000` and the app listens on 4000. What is wrong?

**Answer:** The container-side port is incorrect. Map the host port to the actual listening port, for example `-p 8088:4000`.

## Coding challenge: diagnose a database timeout

An `api` container tries to connect to `localhost:5432`; database service is named `db` and shares the Compose network. Fix the host setting.

**Solution:** Use host `db` and port `5432`. If it still fails, verify both services are running and inspect logs and network membership.

## Key takeaways

Trace the connection from client to process. Check network membership, service name, bind address, and both sides of a port mapping.

## References

- [Docker networking overview](https://docs.docker.com/engine/network/)
