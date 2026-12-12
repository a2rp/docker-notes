# Chapter 048 - Build a Local Development Workflow with Compose

## Make local setup repeatable

A development Compose file can build an app from source, map a local-only port, mount source files, and connect a database. A simplified example:

```yaml
services:
  app:
    build: .
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - type: bind
        source: .
        target: /app
    environment:
      APP_MODE: development
      DB_HOST: db
    depends_on:
      - db
  db:
    image: postgres:18
    environment:
      POSTGRES_DB: sample
      POSTGRES_USER: sample
      POSTGRES_PASSWORD: local-only
    volumes:
      - db-data:/var/lib/postgresql/data
volumes:
  db-data:
```

This is a teaching example, not a production credential pattern. Use a local-only test password, protect environment files, and never reuse it outside a disposable development environment. The app's bind mount can hide files installed during image build; a real Node workflow may need a separate dependency volume or a dev command appropriate to the project.

Common commands:

```text
docker compose up --build
docker compose logs -f app
docker compose exec app sh
docker compose down
```

## Solved exercise

**Question:** Why set `DB_HOST=db` rather than `DB_HOST=localhost`?

**Answer:** Compose services communicate by service name. Inside the app container, localhost would refer to the app container itself.

## Coding challenge: add a database port safely

Should you publish the database port in this local file if only the app needs database access?

**Solution:** No. Keep it on the Compose network. If a developer needs a local database client, bind it to loopback, for example `127.0.0.1:5433:5432`, and use a controlled local credential.

## Key takeaways

Compose can give a team one repeatable local workflow. Keep data in named volumes, secrets out of commits, and dev-only ports bound narrowly.

## References

- [Compose getting started](https://docs.docker.com/compose/gettingstarted/)
