# Chapter 038 - Use Container DNS and Service Discovery

## Use the service name, not a changing IP

On a user-defined network, containers can usually locate each other by container name. Compose provides service-name discovery on its project network. This means an API can connect to a database host named `db` instead of hard-coding an IP address that may change when the database container is recreated.

```yaml
services:
  api:
    build: ./api
    environment:
      DB_HOST: db
  db:
    image: postgres:18
```

Inside the `api` container, `db` resolves to the database service on the Compose network. The host computer's `localhost` refers to the host itself from the host shell, but inside a container `localhost` refers to that same container. This is a common source of connection mistakes.

Containers should use the service's internal port, not the host-published port. If `db` listens on 5432, another service on the same network typically connects to `db:5432`.

## Solved exercise

**Question:** From inside `api`, should the database host be `localhost` or `db` in the example above?

**Answer:** `db`, because `localhost` inside `api` would refer to the API container itself.

## Coding challenge: configure a client

A Compose service named `cache` listens internally on port 6379. Fill in the host and port variables for a sibling `api` service.

**Solution:**

```yaml
environment:
  CACHE_HOST: cache
  CACHE_PORT: "6379"
```

## More practice

If a container is recreated and receives a different IP, why can another container still connect by service name?

**Answer:** Docker's network DNS resolves the service name to the current container address.

## Key takeaways

Use service names on shared networks. Remember that `localhost` changes meaning based on which machine or container runs the client.

## References

- [Docker networking overview](https://docs.docker.com/engine/network/)
