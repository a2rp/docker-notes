# Chapter 036 - Connect Containers with Bridge Networks

## Create an isolated network

A user-defined bridge network connects containers on one Docker host and provides name-based discovery. Create one and start two containers on it:

```text
docker network create lesson-net
docker run -d --name lesson-web --network lesson-net nginx
docker run -d --name lesson-tools --network lesson-net alpine:3.20 sleep 1d
```

The containers can reach each other using names such as `lesson-web`, provided a client is available in the image. The Alpine example does not include every diagnostic utility; minimal images keep their contents small. You can test HTTP from an image that has a suitable client or use a purpose-built debug container.

A container can join more than one network. This can help a proxy connect to a public-facing network and a private app network while the database remains on the private side.

```text
docker network connect another-net lesson-web
docker network disconnect another-net lesson-web
```

Check attachment before disconnecting a service from a network that other containers need.

## User-defined versus default bridge

The default bridge is created automatically. User-defined bridges are generally easier for multi-container applications because containers can discover each other by name and the network can be managed as a unit.

## Solved exercise

**Question:** Can a database container on `lesson-net` be found by its name by another container on that same network?

**Answer:** Yes, Docker's user-defined bridge network provides container-name DNS discovery.

## Coding challenge: create an app network

Create `shop-net` and start an API and database container on it.

**Solution:**

```text
docker network create shop-net
docker run -d --name shop-api --network shop-net nginx
docker run -d --name shop-db --network shop-net postgres:18
```

The database needs configuration for a real app; this command only demonstrates network membership.

## Key takeaways

Use user-defined bridge networks to connect related containers on one host. Name resolution works within the network; separate networks provide useful boundaries.

## References

- [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
