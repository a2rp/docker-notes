# Chapter 018 - Understand Image Layers and Build Cache

## Images are built in layers

Many Dockerfile instructions create image layers. The image is a stack of filesystem changes and metadata. Docker can reuse a previous build step when its instruction and relevant inputs have not changed. Reusing this work is the **build cache**.

Consider:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["node", "server.js"]
```

If only `server.js` changes, the dependency manifest and `npm ci` step can often remain cached. If package metadata changes, Docker must rerun the install step. That is why dependency files are commonly copied before frequently changing source files.

Layer caching can speed builds but does not replace correctness. A cached step is reused only when Docker considers its inputs unchanged. Use `--no-cache` when you specifically need to test a fresh build, not as the default.

## Inspect and compare

```text
docker image history my-app:dev
docker image ls
```

`history` displays instructions associated with the image. Image size is the total compressed or stored content reported by tools, not a simple count of independent layer sizes because layers may be shared.

## Solved exercise

**Question:** You change only an application source file copied after dependency installation. Which step might still use the cache?

**Answer:** The dependency installation step may remain cached if its instruction and copied manifest inputs are unchanged.

## Coding challenge: improve build order

A Dockerfile copies the entire project, installs packages, then builds. Rewrite the order so source edits do not always invalidate package installation.

**Solution:** Copy the package manifest and lockfile first, install dependencies, then copy the remaining source:

```dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
```

## Key takeaways

Build steps form reusable layers. Put stable dependency inputs before frequently changing source, and use cache deliberately.

## References

- [Docker image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)
