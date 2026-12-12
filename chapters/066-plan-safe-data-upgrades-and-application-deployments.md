# Chapter 066 - Plan Safe Data Upgrades and Application Deployments

## Replace apps without losing data

A container is replaceable; persistent data needs an explicit plan. Before an upgrade, identify the database volume, take an application-consistent backup, and test restoration in a separate environment. Then build and test the new image, deploy it with an identifiable tag, and monitor health and logs.

A safe high-level sequence:

1. Record the currently deployed image tag or digest.
2. Back up the database and verify the backup can be read.
3. Apply a compatible schema migration using a reviewed process.
4. Deploy the new application image.
5. Check health, logs, and a real read/write path using test data.
6. If necessary, roll back the application image; handle schema rollback only if explicitly designed and tested.

Database migrations can be hard to reverse. Prefer backward-compatible expand-and-contract changes: add a new field first, deploy code that can handle old and new formats, migrate data, and remove old structures only after old code is no longer needed.

Do not use `docker compose down --volumes` as part of routine deployment; it may delete persistent database data. Do not assume a backup is valid until you test restoring it.

## Exercise with answer

**Question:** Should you remove an old database volume simply because the old app container is being replaced?

**Answer:** No. The volume may contain the production data. Keep it and use a tested migration and backup plan.

## Coding challenge: rollback plan

The new app image fails its health check after deployment. Name the first safe response steps.

**Solution:** Stop further rollout, inspect logs and health status, compare with the previous known-good image, and roll back the app image if data changes remain compatible. Preserve the database volume and investigate the migration separately.

## Key takeaways

Plan application and data changes separately. Preserve volumes, verify backups, use compatible migrations, and rehearse rollback before production deployment.

## References

- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
