# Chapter 046 - Add Health Checks and Restart Policies

## Running is not the same as healthy

A container can be running while its application is unable to serve requests. A health check runs a command at intervals and records a status such as starting, healthy, or unhealthy.

```yaml
services:
  web:
    image: nginx:1.27-alpine
    healthcheck:
      test: ["CMD", "nginx", "-t"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

Choose a check that meaningfully tests the service. A process-exists check may not prove that the app can reach its database. Some slim images do not include `curl` or `wget`; don't copy a health-check command from another image without verifying the executable exists.

Restart policies control what Docker does when a container exits:

```yaml
services:
  worker:
    image: example/worker:1.0
    restart: unless-stopped
```

`no`, `on-failure`, `always`, and `unless-stopped` have different behavior. A restart policy is not a health monitor and cannot repair bad configuration. Add application retry logic and alert on unhealthy services.

## Solved exercise

**Question:** If a container is `running`, does that prove its HTTP endpoint works?

**Answer:** No. Check app health and logs; a configured health check can provide a more useful signal.

## Coding challenge: check a local web server

Add a health check that invokes `wget` inside an image known to contain it. Explain the limitation.

**Solution:**

```yaml
healthcheck:
  test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1/ || exit 1"]
  interval: 30s
  timeout: 5s
  retries: 3
```

This works only if `wget` exists and the service answers at `/`.

## Key takeaways

Health checks measure an application signal; restart policies react to process exits. Configure both to match the service and verify their behavior.

## References

- [Compose services](https://docs.docker.com/reference/compose-file/services/)
