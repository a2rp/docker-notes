# Chapter 006 - Install Docker and Verify the Setup

## Confirm that the engine is ready

After installing the Docker product appropriate for your operating system, open a fresh terminal. First check the client, Compose plugin, and engine separately:

```text
docker --version
docker compose version
docker version
```

The first command confirms that the CLI can start. The second confirms Compose is available. The third contacts the engine; a healthy result contains both **Client** and **Server** sections. If only the client appears, start Docker Desktop or the Docker Engine service and check the active context with `docker context show`.

Try a harmless test container:

```text
docker run --rm hello-world
```

Docker downloads the image if needed, creates a short-lived container, prints a message, then removes the container because of `--rm`. Running it again may use the cached image.

## Common setup checks

- `docker version` cannot reach the daemon: start the engine and check the current context.
- Permission error on Linux: check the installation instructions for your distribution. Do not casually grant broad access to the daemon socket; Docker access is powerful.
- Port conflict: choose another free host port, for example `-p 8090:80`.
- Image pull fails: verify network access, registry name, and spelling.

A successful `hello-world` run verifies a basic path: CLI to daemon, daemon to image source, and container to output.

## Solved exercise

**Question:** `docker --version` works, but `docker run hello-world` says it cannot connect to the daemon. What is the likely issue?

**Answer:** The CLI is installed, but the engine may be stopped or the CLI may target the wrong context. Start the engine and check `docker context show`.

## Coding challenge: a setup checklist

Write four commands to check CLI, Compose, selected context, and engine connectivity.

**Solution:**

```text
docker --version
docker compose version
docker context show
docker version
```

## Key takeaways

A working CLI does not prove the engine is running. Confirm each component and use a disposable test container before starting a project.

## References

- [Install Docker Engine](https://docs.docker.com/engine/install/)
