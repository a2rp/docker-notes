# Chapter 035 - Understand Container Networking Basics

## How containers communicate

Docker networks connect containers and can isolate groups of services. A container attached to a user-defined network can usually reach another container on the same network by its container or service name. Containers in separate networks do not automatically share the same communication path.

```text
browser on host -> published web port -> web container -> private network -> database container
```

The browser reaches the web app through a published host port. The web app reaches the database over the internal Docker network, often using a service name such as `db`. The database generally does not need a published host port for this app-to-database communication.

Inspect current networks with:

```text
docker network ls
docker network inspect bridge
```

The default bridge has different name-resolution behavior from user-defined bridge networks. For multi-container apps, create a user-defined network or use Compose, which creates one for the project by default.

## Network basics in commands

```text
docker network create practice-net
docker run -d --name web-practice --network practice-net nginx
```

Attach another compatible service to `practice-net` so it can communicate. Do not publish every container port; publish only what host clients need.

## Solved exercise

**Question:** Does a database need a host-published port for a web container on the same Docker network to connect to it?

**Answer:** Usually no. The containers can communicate on the Docker network using the database service name and internal port.

## Coding challenge: private pair

Create a network called `lesson-net` and start an Nginx container on it without publishing a host port.

**Solution:**

```text
docker network create lesson-net
docker run -d --name private-web --network lesson-net nginx
```

## Key takeaways

Networks define communication paths. Use private networks for service-to-service traffic and publish only ports that host users need.

## References

- [Docker networking overview](https://docs.docker.com/engine/network/)
