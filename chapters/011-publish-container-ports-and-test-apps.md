# Chapter 011 - Publish Container Ports and Test Apps

## Host port and container port

A container can listen on a port without making that port reachable from your computer. The `--publish` option creates a mapping:

```text
docker run -d --name web-a -p 8080:80 nginx
```

The left number, `8080`, is the host port. The right number, `80`, is the port inside the container. Visit `http://localhost:8080`. Two containers can both listen on internal port 80 if their host ports differ:

```text
docker run -d --name web-b -p 8081:80 nginx
```

Now `localhost:8081` reaches the second container.

You can bind the host side to loopback so the service is reachable only from this machine:

```text
docker run -d --name local-only -p 127.0.0.1:8082:80 nginx
```

This is useful for development tools that should not be exposed to the local network. A published port can make a service reachable beyond your machine depending on host firewall and network configuration; publish only what you intend.

## Check mappings

```text
docker ps
docker port web-a
```

If a port is busy, choose another host port. The application's listening port inside the container does not change merely because the host port changes.

## Solved exercise

**Question:** With `-p 9000:3000`, which port should the app listen on inside the container?

**Answer:** The app should listen on port 3000. Host clients connect through port 9000.

## Coding challenge: two services

Run two Nginx containers reachable at ports 8085 and 8086 on localhost.

**Solution:**

```text
docker run -d --name page-one -p 127.0.0.1:8085:80 nginx
docker run -d --name page-two -p 127.0.0.1:8086:80 nginx
```

Check with `docker ps` and open each host address.

## Key takeaways

Port mappings use `HOST:CONTAINER`. Bind to loopback for local-only development and avoid publishing unnecessary services.

## References

- [Publishing and exposing ports](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)
