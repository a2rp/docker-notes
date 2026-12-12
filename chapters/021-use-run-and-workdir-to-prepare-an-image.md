# Chapter 021 - Use `RUN` and `WORKDIR` to Prepare an Image

## Build time versus run time

`RUN` executes while Docker builds an image. It is commonly used to install packages or compile a program. `WORKDIR` selects the directory for later Dockerfile instructions and the default working directory at runtime.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["node", "server.js"]
```

Here, `npm ci` runs during the build. `node server.js` runs when the resulting container starts. Keep those moments distinct: adding `RUN node server.js` would attempt to start the long-running app while building, which is usually not what you want.

Use a meaningful work directory such as `/app`. Docker creates it if needed. `WORKDIR` applies to following relative paths in `COPY`, `RUN`, and other instructions.

## Chain build commands carefully

```dockerfile
RUN apk add --no-cache curl
```

One `RUN` can execute several shell commands, but combine related work and remove temporary package caches where appropriate. Each `RUN` may create a layer, so avoid many needless layers.

## Solved exercise

**Question:** Does `RUN echo ready` print when you start a container?

**Answer:** It runs during the image build. To print at container startup, define a runtime command such as `CMD ["echo", "ready"]`.

## Coding challenge: create a working image

Create a base image with `/workspace` as the working directory and a build-time marker file.

**Solution:**

```dockerfile
FROM alpine:3.20
WORKDIR /workspace
RUN printf 'built\n' > marker.txt
CMD ["cat", "marker.txt"]
```

Build with `docker build -t marker-demo .` and run with `docker run --rm marker-demo`. It prints `built`.

## Key takeaways

`RUN` changes the image during build; `CMD` runs by default at container start. `WORKDIR` makes file paths predictable.

## References

- [Dockerfile RUN and WORKDIR](https://docs.docker.com/reference/dockerfile/)
