# Chapter 022 - Copy and Add Files to an Image

## Put application files in the image

`COPY` transfers files from the build context into the image. Paths are interpreted relative to the build context and the destination may be relative to `WORKDIR`.

```dockerfile
FROM nginx:1.27-alpine
WORKDIR /usr/share/nginx/html
COPY index.html ./index.html
COPY assets/ ./assets/
```

This copies a single page and an asset folder. Files excluded by `.dockerignore` are not available to copy. Keep passwords, local caches, and unrelated projects outside the context or exclude them.

`ADD` can do additional operations such as handling certain local tar archives or remote URLs, but those extra behaviors can be surprising. Prefer `COPY` for ordinary project files and choose `ADD` only when you specifically need its behavior.

## Permissions and paths

The source path must exist in the build context. For example, if you run `docker build -f docker/Dockerfile .`, the context is still `.`; `COPY` paths use that context, not automatically the Dockerfile's folder. An incorrect path causes a build error.

## Solved exercise

**Question:** A Dockerfile says `COPY secrets.env /app/secrets.env`. The file is in `.dockerignore`. Can the build copy it?

**Answer:** No. Ignored files are excluded from the build context and cannot be copied with that instruction.

## Coding challenge: copy static files

Copy `index.html` and folder `images` into the Nginx document root.

**Solution:**

```dockerfile
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
COPY images/ /usr/share/nginx/html/images/
```

Build from the directory that contains both paths and the Dockerfile.

## More practice

Should you use `COPY` or `ADD` to place `config.json` into `/app`?

**Answer:** Use `COPY`; there is no need for `ADD`'s extra behavior.

## Key takeaways

Use `COPY` for normal files. Understand the build context and exclude secrets and unnecessary files before building.

## References

- [Dockerfile COPY and ADD](https://docs.docker.com/reference/dockerfile/#copy)
