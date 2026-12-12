# Chapter 050 - Set Container CPU and Memory Limits

## Avoid unbounded resource use

Containers share host resources. A runaway process can affect other workloads. Docker run options can apply limits:

```text
docker run -d --name limited-app --memory=256m --cpus=0.5 nginx:1.27-alpine
```

This sets a memory limit of 256 MiB and a CPU quota equivalent to about half a CPU under the engine's scheduling controls. These values are examples; choose limits after measuring application needs. Too-low limits can cause slow responses or out-of-memory termination.

Inspect current use with `docker stats`. A configured limit is not a capacity plan: account for startup spikes, concurrency, caches, and the resources used by the engine and other services. Memory limits may be enforced differently across environments; test on the target engine.

Compose supports resource-related service settings, but exact behavior can depend on the Compose implementation and deployment mode. Validate with `docker compose config` and test actual enforcement on the target environment rather than assuming a field behaves identically everywhere.

## Solved exercise

**Question:** Is `--memory=256m` a promise that the app will always perform well?

**Answer:** No. It caps memory use; the app may still need more. Measure normal and peak workloads.

## Coding challenge: limit a worker

Run a disposable worker with a memory limit of 128 MiB and a quarter CPU.

**Solution:**

```text
docker run -d --name small-worker --memory=128m --cpus=0.25 alpine:3.20 sh -c 'while true; do sleep 60; done'
```

Check it with `docker stats --no-stream small-worker`, then clean it up after testing.

## Key takeaways

Set limits to protect shared hosts, measure before choosing values, and test enforcement in the environment where the container will run.

## References

- [Docker resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
