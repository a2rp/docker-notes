# Chapter 043 - Configure Compose Services and Dependencies

## Describe how services relate

Compose starts a set of services, but starting order is not the same as application readiness. A simple dependency can be declared with `depends_on`:

```yaml
services:
  api:
    build: ./api
    depends_on:
      - db
  db:
    image: postgres:18
```

This expresses a relationship and affects startup order, but a process in `db` may still be initializing when `api` starts. The application should retry database connections. For health-aware ordering, define a database health check and use the long `depends_on` condition:

```yaml
services:
  api:
    build: ./api
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:18
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER"]
      interval: 5s
      timeout: 3s
      retries: 10
```

The database still needs credentials and database settings for a real app. `$$` prevents Compose from interpolating the variable before it reaches the container.

## Configure commands and environment

`command` overrides the default command for one service. `entrypoint` can override the executable. Use these only when you understand the image's startup behavior.

## Solved exercise

**Question:** Does a short `depends_on: [db]` guarantee that the database accepts queries before the API starts?

**Answer:** No. It coordinates service start order but does not by itself guarantee application readiness. Add health checks and make the app retry.

## Coding challenge: wait for a healthy service

Make `web` depend on `cache` being healthy. Define a basic health check that tests a command in the cache image.

**Solution:** The pattern is:

```yaml
services:
  web:
    image: nginx:1.27-alpine
    depends_on:
      cache:
        condition: service_healthy
  cache:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

## Key takeaways

Dependencies help express startup relationships. Readiness requires health checks or resilient application retry logic.

## References

- [Compose services](https://docs.docker.com/reference/compose-file/services/)
