# Chapter 045 - Manage Compose Configuration and Secrets Safely

## Separate configuration from source

Compose can substitute values from your shell or a project `.env` file. This is useful for non-secret settings such as a local port or image tag:

```yaml
services:
  web:
    image: nginx:${NGINX_TAG:-1.27-alpine}
    ports:
      - "127.0.0.1:${WEB_PORT:-8080}:80"
```

A `.env` file beside the Compose file might define `WEB_PORT=8090`. Add local environment files to `.gitignore` when they may contain private values. Do not assume `.env` files are encrypted or that environment variables are a secure vault.

Compose secrets can provide selected values to services as files, typically mounted under `/run/secrets`. For local development with a file-backed secret:

```yaml
services:
  app:
    image: example/app:1.0
    secrets:
      - database_password
secrets:
  database_password:
    file: ./secrets/database_password.txt
```

Protect the source file, exclude it from version control, and use your deployment platform's managed secret store for production. Compose secret behavior depends on the environment; never commit actual secret values.

## Review configuration

```text
docker compose config
```

This helps catch YAML and interpolation mistakes. Its output may reveal substituted values, so do not paste it into public places if it contains sensitive data.

## Solved exercise

**Question:** Is `APP_SECRET=super-secret` safe to commit in `.env` because it is not in the Compose file?

**Answer:** No. The `.env` file itself contains the secret and must be protected and excluded from source control.

## Coding challenge: default a harmless port

Make the host port default to 8080 but allow a developer to override it.

**Solution:**

```yaml
ports:
  - "127.0.0.1:${WEB_PORT:-8080}:80"
```

## Key takeaways

Use substitution for configurable non-secret values. Protect secret files, avoid logging resolved configuration, and use managed secret handling for deployed systems.

## References

- [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
