# Chapter 064 - Build a Containerized Web App with a Database

## Project shape

A web app and database should run as separate services. Compose supplies a shared network and a named volume. The app reaches the database using the service name `db`, not `localhost`.

```yaml
services:
  app:
    build: ./app
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: sample
      DB_USER: sample
    depends_on:
      - db
  db:
    image: postgres:18
    environment:
      POSTGRES_DB: sample
      POSTGRES_USER: sample
      POSTGRES_PASSWORD: local-only-password
    volumes:
      - database-data:/var/lib/postgresql/data
volumes:
  database-data:
```

This is a learning-only configuration. The example password is not suitable for real deployment. Keep real credentials out of source control and use a managed secret mechanism. The app also needs code and a Dockerfile that read these settings and retry database connections until ready.

Start with `docker compose up --build -d`, inspect with `docker compose ps`, and read output with `docker compose logs -f app`. Stop services using `docker compose down`; named volume data remains unless you explicitly request volume removal.

## Exercise with answer

**Question:** What host should the app use to connect to Postgres?

**Answer:** `db`, because that is the Compose service name on the project network.

## Coding challenge: add a health-aware dependency

Make the app wait for a healthy database service.

**Solution:** Add to `db`:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
  interval: 5s
  timeout: 3s
  retries: 10
```

Then change the app's `depends_on` to:

```yaml
depends_on:
  db:
    condition: service_healthy
```

The app should still retry connections because readiness can change after startup.

## Key takeaways

Keep the web app and database separate, use service DNS, persist database files in a volume, and treat tutorial credentials as disposable only.

## References

- [Docker Compose getting started](https://docs.docker.com/compose/gettingstarted/)
