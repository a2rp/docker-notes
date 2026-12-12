# Chapter 049 - Monitor Containers with Logs, Events, and Stats

## Three useful views

Logs show application output. Events show engine changes such as container creation, start, stop, or network activity. Stats show live resource usage.

```text
docker logs --tail 50 api
docker events --since 10m
docker stats --no-stream
```

Use `docker stats` without `--no-stream` for a live display. It can show CPU, memory, network, and block I/O figures. Interpret them in context: a short spike during startup may be normal; steady memory growth or CPU saturation may need investigation.

Compose can scope commands to a project or service:

```text
docker compose logs --tail 100 -f api
docker compose ps
```

Do not put passwords, access tokens, or private user data in logs. Log retention is determined by the configured logging driver and environment; a local CLI view does not guarantee centralized retention or alerts.

## A simple troubleshooting loop

1. Check whether the service is running and healthy.
2. Read recent logs around the failure time.
3. Check events for restarts or exits.
4. Compare resource use with expected behavior.
5. Inspect the relevant configuration and reproduce with safe sample data.

## Solved exercise

**Question:** Which command gives a one-time view of container resource use?

**Answer:** `docker stats --no-stream`.

## Coding challenge: collect a quick snapshot

Show running containers and the last 25 lines of `api` logs, then take a stats snapshot.

**Solution:**

```text
docker ps
docker logs --tail 25 api
docker stats --no-stream
```

## Key takeaways

Logs, events, and resource statistics answer different questions. Use them together and avoid recording sensitive values.

## References

- [Docker container stats](https://docs.docker.com/reference/cli/docker/container/stats/)
