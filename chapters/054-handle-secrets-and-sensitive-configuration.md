# Chapter 054 - Handle Secrets and Sensitive Configuration

## Keep secrets out of images and source control

Passwords, API keys, private certificates, and database credentials are secrets. Do not hard-code them in a Dockerfile, source code, public Compose file, or shell command that may enter history. Do not use Docker build arguments or image environment defaults as secret storage.

For local Compose development, a file-backed secret can be mounted into a service:

```yaml
services:
  app:
    image: example/app:1.0
    secrets:
      - db_password
secrets:
  db_password:
    file: ./local-secrets/db_password.txt
```

The application can read a file under `/run/secrets` when the runtime supports this Compose secret behavior. Protect the source file and add the directory to `.gitignore`. For deployment, use the environment's managed secret store and define who may read or rotate each secret.

Build-time credentials need build-system secret mounts rather than `ARG` or `ENV`. Never print secret values in logs. Rotate a credential if it was accidentally committed or exposed; deleting the line in a later commit does not erase it from Git history.

## Solved exercise

**Question:** If you delete a committed API key from the latest version, is it safe again?

**Answer:** No. The key may remain in repository history. Revoke or rotate it and remove the exposure through the proper history cleanup process.

## Coding challenge: safer local configuration

Move `DB_PASSWORD=change-me` out of a Compose environment block and define a local file-backed secret named `db_password`.

**Solution:** Use the Compose `secrets` mapping above and remove the password value from the committed YAML. Put the local secret file in an ignored directory; use a proper secret manager for deployment.

## Key takeaways

Keep secrets out of images, commits, logs, and shell history. Use supported secret mounts and rotate credentials after exposure.

## References

- [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
