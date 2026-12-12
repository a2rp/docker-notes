# Chapter 030 - Understand Container Filesystems and Persistence

## Writable layer is temporary storage

An image provides read-only filesystem layers. A container adds a writable layer on top. When the container is removed, changes in that layer are removed with it. This is fine for temporary files but risky for important uploads or database data.

For example, a database may write its data directory inside the container. If you remove that container, its writable layer disappears. A replacement container starts from the image again and may appear to have lost the database. The data should have been stored in a volume or bind mount.

```text
image layers (read-only)
container writable layer (temporary changes)
volume or bind mount (persistent data location)
```

The diagram is conceptual. A mount placed over a directory can hide files that were already in that image path while the mount is active. Understand the mount target before using it.

## Example: ephemeral scratch file

A short-lived conversion process can write a temporary file and exit. If that file is only an intermediate result, keeping it after container removal may not be necessary. User-uploaded documents, database files, and generated reports generally need deliberate storage.

## Solved exercise

**Question:** Where should a database store files that must survive container replacement?

**Answer:** In a Docker volume or an intentionally managed bind mount, not only in the container writable layer.

## Coding challenge: identify the persistence risk

You run `docker run --name db postgres`, write records, then remove `db` and create another container. Why might the records disappear?

**Solution:** The database data may have been written only to the removed container layer. Define and mount persistent storage at the database's data directory, then back it up.

## More practice

Should a cache that can be recreated always use persistent storage?

**Answer:** Not always. If it is disposable and safe to regenerate, temporary storage may be appropriate; choose based on the data's value and recovery cost.

## Key takeaways

Containers are replaceable. Separate important data from the writable layer and plan backup and recovery for persistent storage.

## References

- [Docker storage](https://docs.docker.com/engine/storage/)
