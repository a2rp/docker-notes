# Chapter 033 - Use `tmpfs` Mounts for Temporary Data

## Temporary, memory-backed storage

A `tmpfs` mount stores temporary files in memory on supported Linux container setups. Its contents do not persist when the container stops, and it does not create an ordinary named volume on disk.

```text
docker run --rm --mount type=tmpfs,target=/tmp alpine:3.20 sh -c 'echo scratch > /tmp/work.txt; cat /tmp/work.txt'
```

Use tmpfs for temporary scratch data that can be recreated and should not remain as a persistent volume. Do not assume it is unlimited: memory is finite, and platform behavior or availability can vary. On Docker Desktop, Linux containers run in a managed Linux environment, so consider that environment's resources.

For a size limit on Linux engines, an option such as `--tmpfs /tmp:rw,size=64m` can limit the mount. Verify the syntax supported by your installed engine. The example is not a place for irreplaceable data.

## Pick the right storage

- Named volume: durable application data managed by Docker.
- Bind mount: a specific host path shared with a container.
- tmpfs: temporary memory-backed files.
- Container layer: temporary changes tied to a container.

## Solved exercise

**Question:** Should a database's only copy of important records live in tmpfs?

**Answer:** No. tmpfs is temporary and may disappear when the container stops. Use persistent storage and backups.

## Coding challenge: choose a mount

A build step creates intermediate cache files that are safe to regenerate. Which storage may be suitable?

**Solution:** A tmpfs mount can suit temporary scratch data if memory usage is acceptable. If cache reuse across restarts matters, use a managed persistent cache instead.

## Key takeaways

Tmpfs is for temporary data. Select storage based on the required lifetime, access pattern, host exposure, and backup needs.

## References

- [Docker tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/)
