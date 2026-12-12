# Chapter 026 - Exclude Files with `.dockerignore`

## Keep the build context small

When you run `docker build`, Docker sends the build context to the builder. A `.dockerignore` file excludes files that are not needed. Place it at the root of the build context.

```text
.git
node_modules
.env
*.log
coverage
```

This example prevents Git history, installed local Node packages, environment files, logs, and coverage output from entering the context. Do not copy secrets into an image and then try to delete them in a later layer; the earlier layer may still contain them. Exclude them before they reach the builder.

The build context is determined by the final path argument. With `docker build -f docker/Dockerfile .`, the context is the current directory, so `.dockerignore` belongs in that directory. A Dockerfile in a subfolder does not automatically change the context root.

## Check what the app needs

Do not exclude a source file that the Dockerfile must copy. If `.dockerignore` contains `src/` but the Dockerfile says `COPY src/ ./src/`, the build may fail because the path is absent from the context.

## Solved exercise

**Question:** Should `.env` containing credentials be copied into a production image and deleted by a later `RUN rm`?

**Answer:** No. Exclude it from the context and inject runtime configuration through an appropriate secure mechanism.

## Coding challenge: create a Node ignore file

Write a `.dockerignore` for a Node app that omits Git data, dependencies installed on the host, local environment settings, and logs.

**Solution:**

```text
.git
node_modules
.env
.env.*
*.log
```

If a particular environment file is intentionally safe and required in a build, make that choice explicitly and avoid secrets.

## Key takeaways

`.dockerignore` reduces context size and helps keep accidental files and secrets out of builds. Keep its rules aligned with the files the image actually needs.

## References

- [Docker build context and .dockerignore](https://docs.docker.com/build/concepts/context/#dockerignore-files)
