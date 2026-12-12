# Chapter 065 - Build a Multi-Service Compose Project

## Project goal

This project combines a web frontend, an API, and a cache. Each service has one role. The frontend is reachable from the host; the API and cache remain internal unless they need host access.

```yaml
services:
  frontend:
    image: nginx:1.27-alpine
    ports:
      - "127.0.0.1:8080:80"
    depends_on:
      - api
    networks: [edge]
  api:
    image: alpine:3.20
    command: ["sh", "-c", "while true; do sleep 60; done"]
    environment:
      CACHE_HOST: cache
      CACHE_PORT: "6379"
    networks: [edge, private]
  cache:
    image: redis:7-alpine
    networks: [private]

networks:
  edge:
  private:
```

The API and cache can discover each other on `private`. The frontend and API share `edge`. This configuration demonstrates network structure; the Alpine API placeholder does not implement HTTP. Replace it with a real app image that serves requests and reads the cache settings.

Start with `docker compose up -d`, inspect `docker compose ps`, and follow API logs with `docker compose logs -f api`. Use `docker compose down` to remove containers and project networks.

## Exercise with answer

**Question:** Why is `cache` not published to the host?

**Answer:** Only services that host users need should be published. The API can reach cache internally on the private network.

## Coding challenge: add a worker

Add a worker that can reach cache but not frontend directly.

**Solution:**

```yaml
worker:
  image: alpine:3.20
  command: ["sh", "-c", "while true; do sleep 60; done"]
  environment:
    CACHE_HOST: cache
  networks: [private]
```

## Key takeaways

Give each service a clear role, expose only necessary ports, and use networks to express which services need to communicate.

## References

- [Compose file reference](https://docs.docker.com/reference/compose-file/)
