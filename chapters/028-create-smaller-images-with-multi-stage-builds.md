# Chapter 028 - Create Smaller Images with Multi-Stage Builds

## Build in one stage, run in another

A multi-stage Dockerfile uses more than one `FROM`. The first stage can contain compilers and development dependencies. A later stage copies only the finished application artifacts. This can reduce the final image and keep build tools out of runtime.

```dockerfile
FROM golang:1.26 AS build
WORKDIR /src
COPY . .
RUN go build -o /out/hello ./cmd/hello

FROM alpine:3.20 AS runtime
COPY --from=build /out/hello /usr/local/bin/hello
ENTRYPOINT ["/usr/local/bin/hello"]
```

The `build` stage compiles the program. The final stage contains the binary and a small base filesystem. The example is illustrative; a real binary may need certificates or shared libraries, so test it in the final stage.

You can also build a frontend in one stage and serve its static output from Nginx in another. Use `COPY --from=stage-name` to transfer only what runtime needs.

## Why stages help

- Fewer tools and files in the deployed image.
- Smaller transfer and storage costs in many cases.
- Cleaner separation between build environment and runtime.

A small image is not automatically secure or correct. Keep base images maintained and test the app.

## Solved exercise

**Question:** Should a compiler be present in the final image if it is needed only to produce a binary?

**Answer:** Usually no. Put it in a build stage and copy the compiled output into the runtime stage.

## Coding challenge: static site build

A build tool writes files to `/app/dist`. Serve them with Nginx in a second stage.

**Solution:**

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine AS runtime
COPY --from=build /app/dist/ /usr/share/nginx/html/
```

## Key takeaways

Each `FROM` starts a stage. Build with full tools, then copy only required outputs into the final runtime stage.

## References

- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
