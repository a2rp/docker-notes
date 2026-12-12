# Chapter 053 - Apply Least Privilege and Rootless Docker

## Run only with required permissions

The principle of least privilege means giving a process only the access it needs. For a containerized app, run as a non-root user when the image supports it, avoid `--privileged`, and mount only necessary directories. Set read-only mounts where practical.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

Test file permissions and the app's write paths before switching users. If the app needs a writable upload directory, mount only that directory rather than granting broad host access.

Rootless Docker runs the daemon and containers without a root daemon, using user namespaces. It can reduce some risks, but it has prerequisites and operational tradeoffs. Follow the install procedure for your Linux distribution and verify networking, storage, and port behavior in your setup. Rootless mode does not make untrusted code automatically safe.

## Avoid unsafe shortcuts

`--privileged` greatly expands container capabilities. Mapping `/` from the host or exposing the Docker socket can undermine isolation. If a tutorial suggests these options, understand why and look for a narrower approach.

## Solved exercise

**Question:** A web process only needs to read app files and write `/app/uploads`. Should it run as root with the entire host mounted?

**Answer:** No. Run with a non-root user where possible and mount only the upload path it needs.

## Coding challenge: reduce a broad mount

Replace a host-root mount at `/host` with access only to `./uploads` at `/app/uploads`, read-write.

**Solution:**

```yaml
volumes:
  - type: bind
    source: ./uploads
    target: /app/uploads
```

If the app only reads files, add `read_only: true` to the mount definition.

## Key takeaways

Use non-root users, narrow mounts, and minimal capabilities. Rootless mode is another layer of risk reduction, not a substitute for careful app design.

## References

- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
