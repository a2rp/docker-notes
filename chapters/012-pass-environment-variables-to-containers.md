# Chapter 012 - Pass Environment Variables to Containers

## Configure a process at runtime

Environment variables are named values available to a process. They are often used for non-secret settings such as a mode, a port, or a feature flag.

```text
docker run --rm -e APP_MODE=development alpine:3.20 sh -c 'echo $APP_MODE'
```

The output is `development`. Use `-e NAME=value` to set a value for one container. You can also pass through a variable already set in your shell using `-e APP_MODE`, though shell syntax for setting variables differs between PowerShell, Command Prompt, and Unix shells.

An env file can hold several settings:

```text
APP_MODE=development
LOG_LEVEL=debug
```

Then run `docker run --env-file ./app.env IMAGE`. Keep env files containing secrets out of version control. Environment variables are convenient configuration, but they are not a secure secret vault: values can appear in process metadata, inspection output, logs, or diagnostic tooling.

## Set a default in an image

A Dockerfile can use `ENV` to provide a default:

```dockerfile
ENV APP_MODE=production
```

A runtime `-e APP_MODE=development` overrides that default for the container. Use `ARG` for build-time settings and `ENV` for settings available when the container runs; later chapters compare them.

## Solved exercise

**Question:** Does `-e APP_MODE=test` change the image for all future containers?

**Answer:** No. It sets a variable for that container run. The image remains unchanged.

## Coding challenge: configure two values

Run Alpine and print both `APP_MODE` and `LOG_LEVEL` from an env file.

**Solution:** Create `app.env` with the two example lines above, then run:

```text
docker run --rm --env-file ./app.env alpine:3.20 sh -c 'echo "$APP_MODE / $LOG_LEVEL"'
```

Expected output: `development / debug`.

## Key takeaways

Runtime variables configure a container process. Keep secrets out of source control and do not treat ordinary environment variables as encrypted storage.

## References

- [Set environment variables](https://docs.docker.com/reference/cli/docker/container/run/)
