# Chapter 007 - Use the Docker Command Line

## Command shape

Most Docker commands follow this pattern:

```text
docker <object> <action> [options] [arguments]
```

For example, `docker container ls -a` lists every container. The shorter `docker ps -a` is an alias for a common container-listing command. `docker image ls` lists downloaded or built images. Prefer explicit words while learning because they make the object clear.

Get help without guessing:

```text
docker --help
docker run --help
docker compose --help
```

The command help explains options accepted by your installed version. Docker Desktop and Engine versions can differ, so local help is useful when an option behaves unexpectedly.

## Options and arguments

An option changes behavior; an argument identifies the object. In `docker run --name demo nginx`, `--name` is an option, `demo` is its value, and `nginx` is the image argument. A short option may combine with another short option, but clarity matters more than saving keystrokes.

```text
docker run --detach --name site --publish 8080:80 nginx
```

`--detach` runs in the background; `--publish` maps a host port to a container port.

## Read command output

`docker ps` shows running containers. `docker ps -a` includes stopped containers. `docker image ls` shows images. `docker volume ls` shows volumes. `docker network ls` shows networks. These resource lists answer different questions.

## Solved exercise

**Question:** Which command lists stopped containers too?

**Answer:** `docker container ls -a` or its shorthand `docker ps -a`.

## Coding challenge: describe a command

Explain `docker run --rm --name check alpine:3.20 echo ready`.

**Solution:** Docker starts a container named `check` from `alpine:3.20`, runs `echo ready`, prints `ready`, then removes the container when it exits because of `--rm`.

## More practice

Use `docker image --help` to find image subcommands, then run `docker image ls`. Compare that with `docker ps -a` and say what each list contains.

**Answer:** The first lists local images; the second lists containers.

## Key takeaways

Identify the resource, action, options, and arguments. Use command help and inspect output before changing or deleting resources.

## References

- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
