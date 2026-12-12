# Chapter 042 - Write a Compose File for Multiple Services

## Services are the main building blocks

A Compose file describes services, the containers that implement them, and related settings. Modern Compose files generally do not need a top-level `version` field. Start with a `services` map:

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "127.0.0.1:8080:80"

  worker:
    image: alpine:3.20
    command: ["sh", "-c", "while true; do sleep 60; done"]
```

Indentation is meaningful in YAML. Use spaces, not tabs. The service name becomes useful for commands, logs, and network discovery. Compose can build an image from a Dockerfile or use an existing image.

```yaml
services:
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    ports:
      - "127.0.0.1:3000:3000"
```

Validate and start:

```text
docker compose config
docker compose up -d
docker compose ps
```

`config` renders and validates the merged Compose configuration. Review its output before sharing it; interpolated settings may include values from the environment.

## Solved exercise

**Question:** Where does `build.context: ./api` point when `compose.yaml` is in the project root?

**Answer:** The `api` folder relative to the Compose project directory.

## Coding challenge: two simple services

Define an Nginx web service and an Alpine worker.

**Solution:** Use the `web` and `worker` definitions above, then run `docker compose up -d` and inspect with `docker compose ps`.

## Common mistake

If YAML indentation is wrong, Compose may report a parsing error or interpret values unexpectedly. Keep nested keys aligned and quote port mappings such as `"8080:80"`.

## Key takeaways

A Compose file is configuration, not a shell script. Keep YAML indentation consistent and validate it before starting services.

## References

- [Compose file reference](https://docs.docker.com/reference/compose-file/)
