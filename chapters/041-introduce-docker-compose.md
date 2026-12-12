# Chapter 041 - Introduce Docker Compose

## Manage related services together

Docker Compose describes a multi-container app in a YAML file, usually named `compose.yaml`. Instead of remembering separate run commands, you describe services and run one command for the project.

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "127.0.0.1:8080:80"
```

Save this as `compose.yaml`, then run:

```text
docker compose up -d
docker compose ps
docker compose logs
```

Compose creates the service container and its project network. `docker compose down` stops and removes the project's containers and networks. Named volumes are kept by default; `docker compose down --volumes` removes them and their data, so do not use that option casually.

Run Compose commands from the directory containing the Compose file, or provide the file path explicitly. Compose uses the project directory to group resources; project names can be set deliberately when you need separate copies of the same app.

## Example: web plus database

A real app may define `web` and `db` services. Compose connects them on a shared network. The app should connect to host `db`, not `localhost`, and the database can stay unpublished to the host.

## Solved exercise

**Question:** Which command starts the services defined in `compose.yaml` in the background?

**Answer:** `docker compose up -d`.

## Coding challenge: stop the project

Stop and remove the Nginx Compose service and its project network while preserving named volumes.

**Solution:** Run `docker compose down`. Do not add `--volumes` if you want volume data retained.

## Key takeaways

Compose declares services as a project. `up` creates and starts; `down` removes containers and project networks. Volumes hold data beyond the container lifecycle.

## References

- [Docker Compose](https://docs.docker.com/compose/)
