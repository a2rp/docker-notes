# Chapter 062 - Troubleshoot Common Dockerfile and Container Errors

## Read the first useful error

When a build fails, look for the first failed instruction and its complete message. When a container exits, inspect its state and logs:

```text
docker build -t sample:debug .
docker ps -a
docker logs sample
```

Common build problems:

- `COPY failed`: source is missing, misspelled, or excluded from the context.
- Package install fails: check the package name, network, base OS, and repository availability.
- `exec format error`: binary architecture may not match the image platform.
- Container exits immediately: its main process completed or failed; read logs and exit status.
- Port does not respond: check the app's bind address, container port, host mapping, and health.
- Permission denied: inspect file ownership, `USER`, and mount permissions.

Change one thing at a time. Rebuild and retest after correcting the actual cause. Avoid using `--privileged` or mounting the whole host as a generic fix for permission problems.

## Solved exercise

**Question:** `docker build` says it cannot find `index.html`, but the file exists outside the folder used as build context. What should you check?

**Answer:** The file must be inside the build context and not excluded by `.dockerignore`. Fix the context or place the file in the intended project folder.

## Coding challenge: diagnose an immediate exit

A container is stopped after `docker run -d`. Give a three-step investigation.

**Solution:** Run `docker ps -a` to see its status and exit code, `docker logs NAME` to read application output, then inspect its command and configuration with `docker inspect NAME`.

## More practice

A service listens on port 5000 but `-p 8080:80` was used. What is the correction?

**Answer:** Map host port 8080 to container port 5000: `-p 8080:5000`.

## Key takeaways

Use build output, container state, logs, and inspect data to find the cause. Prefer narrow, evidence-based fixes.

## References

- [Docker troubleshooting](https://docs.docker.com/engine/)
