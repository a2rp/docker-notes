# Chapter 024 - Use `ARG` and `ENV` for Build and Runtime Settings

## Two different lifetimes

`ARG` defines a build argument. It can customize a build instruction, but it is not automatically available when the container runs. `ENV` defines an environment variable in the image and is available to the running process unless overridden.

```dockerfile
FROM alpine:3.20
ARG APP_LABEL=sample
ENV APP_MODE=production
RUN echo "building $APP_LABEL" > /build-info.txt
CMD ["sh", "-c", "echo mode=$APP_MODE; cat /build-info.txt"]
```

Override the build argument with `docker build --build-arg APP_LABEL=training -t settings-demo .`. Override the runtime variable with `docker run --rm -e APP_MODE=development settings-demo`.

Do not put passwords, private keys, or tokens in `ARG` or `ENV`. Build metadata and image configuration may expose values. Use dedicated secret mechanisms for build-time secrets and runtime secrets appropriate to your platform.

## Scope matters

An `ARG` declared before the first `FROM` can parameterize the base image, but it must be redeclared inside a stage if that stage needs to use it. Keep build arguments for non-secret choices such as a version or build mode. Keep runtime configuration outside the image where possible.

## Solved exercise

**Question:** Which setting should change for each container start: a greeting mode or the application’s compile-time version?

**Answer:** Use an environment variable for runtime greeting mode; use a build argument for a non-secret build-time version value.

## Coding challenge: separate build and runtime values

Add a build ID and default runtime mode to an Alpine Dockerfile.

**Solution:**

```dockerfile
FROM alpine:3.20
ARG BUILD_ID=local
ENV APP_MODE=production
RUN echo "$BUILD_ID" > /build-id
CMD ["sh", "-c", "echo $APP_MODE; cat /build-id"]
```

Build with `--build-arg BUILD_ID=42`; run with `-e APP_MODE=test`.

## Key takeaways

`ARG` is for build configuration; `ENV` persists into runtime. Neither is a safe place for secrets.

## References

- [Dockerfile ARG and ENV](https://docs.docker.com/reference/dockerfile/#arg)
