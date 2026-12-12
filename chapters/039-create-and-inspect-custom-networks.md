# Chapter 039 - Create and Inspect Custom Networks

## Manage networks explicitly

Create a user-defined network for a group of related services:

```text
docker network create billing-net
docker network ls
docker network inspect billing-net
```

The inspect result shows connected containers, configuration, and network details. It is structured output and can be long, so first use it to answer a concrete question such as “Which containers are attached?”

Attach a running container:

```text
docker network connect billing-net billing-api
docker network inspect billing-net
docker network disconnect billing-net billing-api
```

Removing a network requires that it no longer be in use. Stop or disconnect attached containers first. Networks created by Compose are usually named with a project prefix; use `docker network ls` to find the actual name.

Custom networks can separate service groups. For example, a frontend proxy may share one network with the web service, while the web service shares another with the database. Network separation reduces accidental connectivity, but it is not a substitute for application authentication or host security.

## Solved exercise

**Question:** Why might `docker network rm billing-net` fail?

**Answer:** One or more containers are still connected to it. Inspect the network and disconnect or remove those containers before deleting it.

## Coding challenge: inspect a service network

Create `team-net`, attach a container named `worker`, and display the network configuration.

**Solution:**

```text
docker network create team-net
docker run -d --name worker --network team-net alpine:3.20 sleep 1d
docker network inspect team-net
```

## Key takeaways

Create networks around communication needs, inspect membership before changing them, and remove only networks that are no longer in use.

## References

- [Docker networks](https://docs.docker.com/reference/cli/docker/network/)
