# Chapter 004 - Understand Docker Architecture and Components

## Client, daemon, images, containers

The Docker command line is a **client**. It sends requests to a Docker **daemon** (often called `dockerd`). The daemon builds images, creates containers, manages networks and volumes, and communicates with registries. The Docker Engine API is the interface used for those requests.

A useful flow is:

```text
You -> Docker CLI -> Docker daemon -> image/container/network/volume
                                  -> registry (when pulling or pushing)
```

For example, when you run `docker run nginx`, the CLI asks the daemon to find the image locally. If it is missing, Docker can pull it from a registry, then create and start a container.

Docker Desktop provides the engine and desktop integration for supported desktop operating systems. On Linux, Docker Engine commonly runs as a system service. The details differ by operating system, but the idea of a client talking to an engine remains.

## Contexts choose an engine

A Docker context stores connection settings for an engine. The default context points at the local engine. A context can also target a remote engine. Check before switching contexts, because commands then affect the selected engine.

```text
docker context ls
docker context show
docker version
docker info
```

`docker version` shows client and server information. If server details are missing, the client may not be able to reach an engine. `docker info` provides engine-level details.

## Example: a request lifecycle

`docker image pull alpine:3.20` asks the daemon to retrieve that image. `docker run --rm alpine:3.20 echo hello` asks it to create a temporary container, run `echo hello`, then remove the container after it exits. The CLI displays the process output.

## Solved exercise

**Question:** Which part actually creates a container: the CLI or the daemon?

**Answer:** The CLI sends the request; the Docker daemon performs the engine operation.

## Coding challenge: diagnose a missing engine

You run `docker version` and see client information but no server information. Give one next check.

**Solution:** Check whether Docker Desktop or the Docker Engine service is running, then retry `docker version`. Also check `docker context show` to ensure the CLI points at the expected engine.

## Key takeaways

The CLI is a client, the daemon performs the work, and contexts select which engine receives commands. Verify your target engine before running destructive operations.

## References

- [Docker architecture](https://docs.docker.com/get-started/docker-overview/)
