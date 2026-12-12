# Chapter 037 - Publish Ports and Control Network Access

## Publish only the service users need

A host client cannot normally reach a container's private port until you publish a mapping:

```text
docker run -d --name public-demo -p 127.0.0.1:8090:80 nginx
```

This maps host loopback port 8090 to container port 80. Because the host address is `127.0.0.1`, the service is intended for local access. Omitting the host IP often binds on all available host interfaces, subject to operating-system and firewall rules.

Containers on the same Docker network usually connect directly to each other's internal ports; they do not need a published host port for that traffic. For a web-and-database app, publish the web service and keep the database internal unless a separate, deliberate admin access method is needed.

## Check what is exposed

```text
docker port public-demo
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Review port mappings before sharing a machine or deploying an app. Published ports can expose development endpoints or databases if you map them carelessly.

## Solved exercise

**Question:** An API and database share a Docker network. Which should normally have a host port published for a browser-based user?

**Answer:** The API or web service. The database usually remains reachable only on the internal Docker network.

## Coding challenge: local-only service

Start Nginx on host port 8091 so it is available from your own computer but intended to be bound to loopback.

**Solution:**

```text
docker run -d --name loopback-web -p 127.0.0.1:8091:80 nginx:1.27-alpine
```

Verify with `docker port loopback-web`.

## Key takeaways

A port mapping is an access path. Publish the minimum needed, bind local tools to loopback, and keep internal service ports private.

## References

- [Port publishing](https://docs.docker.com/engine/network/port-publishing/)
