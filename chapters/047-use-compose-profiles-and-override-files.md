# Chapter 047 - Use Compose Profiles and Override Files

## Optional services with profiles

Profiles let one Compose project include optional services only for a specific task, such as a debug dashboard or test tool.

```yaml
services:
  web:
    image: nginx:1.27-alpine
  inspector:
    image: alpine:3.20
    command: ["sh", "-c", "sleep 1d"]
    profiles: ["debug"]
```

The ordinary `web` service starts by default. Start the debug profile with `docker compose --profile debug up -d`. You can also target a profiled service explicitly in a command. A dependency that belongs only to an inactive profile can cause a configuration error, so keep profile relationships clear.

Compose can merge multiple files. A common pattern is a base `compose.yaml` plus an override for local development:

```text
docker compose -f compose.yaml -f compose.dev.yaml config
docker compose -f compose.yaml -f compose.dev.yaml up -d
```

The later file can add or replace settings. Inspect the merged result with `config`, and avoid accidentally checking private local settings into a shared repository.

## Solved exercise

**Question:** How do you start the `debug` profile?

**Answer:** Use `docker compose --profile debug up -d`.

## Coding challenge: add an optional admin tool

Put an `adminer` service behind a `tools` profile and leave your app active by default.

**Solution:**

```yaml
services:
  app:
    image: nginx:1.27-alpine
  adminer:
    image: adminer:4
    profiles: ["tools"]
```

Start it with `docker compose --profile tools up -d`. For real database access, configure credentials and network rules carefully.

## Key takeaways

Profiles keep optional services out of ordinary runs. Override files are merged configuration; validate the final result before starting it.

## References

- [Compose profiles](https://docs.docker.com/compose/how-tos/profiles/)
