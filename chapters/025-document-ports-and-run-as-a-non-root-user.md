# Chapter 025 - Document Ports and Run as a Non-Root User

## `EXPOSE` is documentation

`EXPOSE` records which port an image's application is expected to use:

```dockerfile
FROM nginx:1.27-alpine
EXPOSE 80
```

It does not publish the port to your host. To reach the service, still use `docker run -p 8080:80 image`. This difference is important: image metadata describes intent, while `-p` creates a host mapping.

## Reduce process privileges

A process should use only the permissions it needs. If the base image provides an unprivileged account, switch to it with `USER`:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

The app must be able to read its files and write only to locations it needs. Some services need low-numbered ports or privileged setup; use a supported pattern for the image rather than blindly switching to root. Do not run a container as root just to avoid fixing file ownership.

## Solved exercise

**Question:** Does `EXPOSE 8080` make a container reachable at `localhost:8080`?

**Answer:** No. It documents a port. Publish it with `-p 8080:8080` and ensure the app listens on that container port.

## Coding challenge: secure a simple Node image

Write a Dockerfile that uses Node, sets `/app`, copies files owned by the `node` account, switches to that account, and starts `server.js`.

**Solution:**

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Run with `-p 127.0.0.1:3000:3000` for local-only access.

## Key takeaways

`EXPOSE` documents; `-p` publishes. Run application processes with the least privilege that still lets them work.

## References

- [Dockerfile USER and EXPOSE](https://docs.docker.com/reference/dockerfile/)
