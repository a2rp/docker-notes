# Chapter 044 - Connect Compose Services to Networks and Volumes

## Keep data and traffic intentional

Compose creates a default project network, so services can normally find each other by service name. You can declare networks explicitly for readability or separation. Named volumes keep data when containers are recreated.

```yaml
services:
  api:
    image: nginx:1.27-alpine
    networks:
      - frontend
      - backend
  db:
    image: postgres:18
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend

networks:
  frontend:
  backend:

volumes:
  db-data:
```

Here `api` can connect to `db` on `backend`, but `db` is not on `frontend`. The database data directory is backed by a named volume. There is no `ports` entry for the database, so it is not published to the host by this file.

For live source editing, a bind mount may be more suitable than a named volume:

```yaml
services:
  api:
    volumes:
      - type: bind
        source: ./api
        target: /app
```

A bind mount can hide files that were built into `/app`; make sure the mounted directory contains what the app needs.

## Solved exercise

**Question:** If a named volume is defined at the bottom, does `docker compose down` normally delete its contents?

**Answer:** No. Named volumes are normally preserved unless `--volumes` is requested or the volume is explicitly removed.

## Coding challenge: persistent database

Add a named volume called `orders-data` to a database service at `/var/lib/postgresql/data`.

**Solution:**

```yaml
services:
  db:
    image: postgres:18
    volumes:
      - orders-data:/var/lib/postgresql/data
volumes:
  orders-data:
```

Provide the database's required configuration separately.

## Key takeaways

Use service networks for communication and named volumes for durable data. Publish only needed ports and know whether each mount is managed storage or a host path.

## References

- [Compose networks and volumes](https://docs.docker.com/reference/compose-file/)
