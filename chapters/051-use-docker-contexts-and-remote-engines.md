# Chapter 051 - Use Docker Contexts and Remote Engines

## A context selects a Docker endpoint

A Docker context stores connection settings for an engine. The default context usually targets the local engine. A remote context can target another machine, so changing context changes where later commands run.

```text
docker context ls
docker context show
docker context inspect default
```

Before running a command that creates, removes, or deploys resources, check the selected context. A simple label such as `production` should make you pause and verify the target.

A remote connection can use SSH or a properly configured TLS endpoint. An illustrative SSH context:

```text
docker context create training-remote --docker host=ssh://docker-user@training-host
docker context use training-remote
docker context show
```

The remote account must be authorized to access that engine. Protect its SSH key and limit access. Switch back when finished:

```text
docker context use default
```

Do not expose a Docker daemon on an unauthenticated network port. Remote control of an engine can amount to control of the host.

## Solved exercise

**Question:** If `docker context show` prints `prod`, where might `docker rm` act?

**Answer:** On the engine selected by the `prod` context, not necessarily the local machine. Confirm before executing.

## Coding challenge: safe remote session

Write a short sequence that checks the current context, switches to `default`, verifies it, and lists containers.

**Solution:**

```text
docker context show
docker context use default
docker context show
docker ps
```

## Key takeaways

Contexts direct Docker commands to engines. Check the target before changes, secure remote credentials, and avoid unauthenticated daemon endpoints.

## References

- [Docker contexts](https://docs.docker.com/engine/manage-resources/contexts/)
