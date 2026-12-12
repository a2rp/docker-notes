# Chapter 034 - Back Up and Restore Volume Data

## A volume is not a backup

Volumes keep data when containers are replaced, but they can still be deleted or corrupted. A backup is a separate copy that can be restored. For important services, test the restore process instead of assuming the archive is valid.

A simple archive example uses a short-lived container with the source volume mounted read-only and a host backup folder mounted at `/backup`:

```text
docker run --rm --mount source=app-data,target=/data,readonly --mount type=bind,source=./backup,target=/backup alpine:3.20 tar czf /backup/app-data.tgz -C /data .
```

The backup folder must exist on the host. The archive contains the volume files. For a database, prefer a database-aware dump or a consistent snapshot; copying files while writes are occurring can produce an unusable backup.

To restore into a new volume:

```text
docker volume create app-data-restored
docker run --rm --mount source=app-data-restored,target=/data --mount type=bind,source=./backup,target=/backup,readonly alpine:3.20 tar xzf /backup/app-data.tgz -C /data
```

Verify the restored files and application behavior before switching traffic.

## Solved exercise

**Question:** If the volume survives container removal, do you still need backups?

**Answer:** Yes. A volume is operational storage, not an independent recovery copy.

## Coding challenge: recovery check

After restoring a volume, name two checks before relying on it.

**Solution:** Confirm expected files and permissions exist; start the app against the restored volume and verify it can read the expected data. For a database, run integrity checks and a test query.

## Important safety note

The archive command writes into a host directory. Use a dedicated backup folder and avoid overwriting an existing archive until the new one has been validated.

## Key takeaways

Back up persistent data separately, use application-aware methods where needed, and practice a restore before an incident.

## References

- [Back up, restore, or migrate data volumes](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)
