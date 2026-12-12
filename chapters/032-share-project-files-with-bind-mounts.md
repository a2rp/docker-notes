# Chapter 032 - Share Project Files with Bind Mounts

## Use a host directory in a container

A bind mount connects a specific host path to a path inside the container. This is useful during development because edits on the host can be visible to the app without rebuilding the image.

```text
docker run --rm --mount type=bind,source=.,target=/app,readonly alpine:3.20 ls /app
```

The current host directory is mounted at `/app`, read-only. Use an absolute path when the shell or Docker environment does not interpret `.` as you expect. On PowerShell, quote paths containing spaces.

A development app might mount source read-write:

```text
docker run --rm -p 127.0.0.1:3000:3000 --mount type=bind,source=.,target=/app node:22-alpine
```

The app must still be configured to run from `/app`. Host and container file ownership or line endings may differ; test the workflow on each supported operating system.

## Bind mounts can expose host files

A mount gives a container access to the selected host path. Avoid mounting sensitive folders such as your whole home directory or system root. Use a narrow source directory, and use `readonly` when the container does not need to modify files.

## Solved exercise

**Question:** Which is usually better for live source editing: a bind mount or a named volume?

**Answer:** A bind mount, because it connects the project folder on the host to the container.

## Coding challenge: mount only static assets

Mount a local `site` directory at Nginx's document root without allowing writes.

**Solution:**

```text
docker run --rm -p 127.0.0.1:8087:80 --mount type=bind,source=./site,target=/usr/share/nginx/html,readonly nginx:1.27-alpine
```

Ensure `site` exists and contains an `index.html` file.

## Key takeaways

Bind mounts expose chosen host paths. Keep them narrow, prefer read-only access when possible, and use them for workflows that need host files.

## References

- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
