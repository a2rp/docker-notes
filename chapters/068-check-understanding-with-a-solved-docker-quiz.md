# Chapter 068 - Check Understanding with a Solved Docker Quiz

Answer each question, then compare with the explanation.

1. **What is an image?** A reusable template containing application files and metadata.
2. **What is a container?** An isolated instance created from an image that runs a process.
3. **What does `docker ps` show?** Running containers; use `docker ps -a` for stopped ones too.
4. **What does `-p 8080:80` mean?** Host port 8080 forwards to container port 80.
5. **Does `EXPOSE 80` publish the port?** No. Use a port mapping such as `-p` to publish it.
6. **What does `--rm` do?** Removes the container after its process exits.
7. **Where should durable database files go?** In persistent storage such as a volume, with backups.
8. **What does `COPY` do?** Copies files from the build context into an image.
9. **What is `.dockerignore` for?** Excluding unnecessary or sensitive files from the build context.
10. **What is the difference between `RUN` and `CMD`?** `RUN` executes during build; `CMD` supplies a default runtime command.
11. **What is `ARG` for?** Build-time configuration; it is not automatically a runtime setting.
12. **What is `ENV` for?** A default environment value available at runtime, but not secure secret storage.
13. **How do Compose services find each other?** Usually by service name on a shared project network.
14. **What does `depends_on` alone guarantee?** It can order startup, but not that a dependency is ready to serve requests.
15. **What does a health check report?** A configured command's health result; it does not guarantee the whole system is correct.
16. **Why avoid mounting the Docker socket into a normal app?** It grants powerful control over the host Docker daemon.
17. **What does a named volume survive?** It normally remains when its container is removed.
18. **Does `docker compose down --volumes` preserve named volume data?** No. It removes project volumes too.
19. **Why use multi-stage builds?** To keep build-only tools out of the final runtime image.
20. **Does a clean image scan prove zero risk?** No. Scanners detect known findings and cannot prove safety.

## Solved coding challenge

Run two disposable Alpine commands that print `first` and `second`, without leaving containers.

**Solution:**

```text
docker run --rm alpine:3.20 echo first
docker run --rm alpine:3.20 echo second
```

Both containers are removed automatically after their commands finish.

## Self-check

If several answers were uncertain, revisit the matching chapter and try its example. Understanding why a command is safe matters more than memorizing its flags.

## References

- [Docker documentation](https://docs.docker.com/)
