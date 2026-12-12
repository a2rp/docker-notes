# Chapter 023 - Configure `CMD` and `ENTRYPOINT`

## Default command and fixed executable

`CMD` provides the default command or default arguments for a container. `ENTRYPOINT` defines the main executable. The exec form uses a JSON array and is usually preferred for application processes:

```dockerfile
FROM alpine:3.20
CMD ["echo", "hello"]
```

Running `docker run greeting` prints `hello`. Supplying another command replaces `CMD`:

```text
docker run --rm greeting echo welcome
```

With an `ENTRYPOINT`, runtime arguments are appended to the executable:

```dockerfile
FROM alpine:3.20
ENTRYPOINT ["echo"]
CMD ["hello"]
```

`docker run greeting` prints `hello`; `docker run greeting welcome` prints `welcome`. This pattern is useful for small command-line tools. A service image usually has an entrypoint or command that starts the app in the foreground.

Shell form such as `CMD echo hello` is interpreted through a shell and can affect signal handling. The exec form runs the process directly and is clearer for most application commands.

## Solved exercise

**Question:** In an image with `ENTRYPOINT ["echo"]` and `CMD ["hello"]`, what does `docker run image world` print?

**Answer:** `world`, because the supplied argument replaces the default `CMD` arguments and is passed to `echo`.

## Coding challenge: configurable greeting

Make an image default to `echo hello`, but allow a runtime word to replace `hello`.

**Solution:**

```dockerfile
FROM alpine:3.20
ENTRYPOINT ["echo"]
CMD ["hello"]
```

Build it as `greet`, then run `docker run --rm greet learner`. Output: `learner`.

## Key takeaways

`CMD` supplies defaults. `ENTRYPOINT` makes an executable the container's main process. Prefer exec-form arrays for predictable process and signal behavior.

## References

- [Dockerfile CMD and ENTRYPOINT](https://docs.docker.com/reference/dockerfile/#cmd)
