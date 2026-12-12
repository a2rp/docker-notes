# Chapter 015 - Clean Up Unused Containers, Images, and Resources

## Inspect before cleanup

Docker resources include containers, images, networks, and volumes. Remove only what you understand. First inspect what exists:

```text
docker ps -a
docker image ls
docker volume ls
docker network ls
```

Remove one stopped container with `docker rm NAME`. Remove one image with `docker image rm IMAGE`. Docker may refuse to remove an image still used by a container; remove or replace the container first.

## Prune carefully

`docker container prune` removes stopped containers after confirmation. `docker image prune` removes dangling images; adding `-a` can remove every image not used by a container. `docker system prune` removes several categories of unused resources, and options can broaden its effect. Do not add `--volumes` casually: volumes may contain important database files.

```text
docker container prune
docker image prune
docker system df
```

`docker system df` reports disk use. Reading this before pruning helps you decide whether cleanup is needed. Avoid `docker system prune -a --volumes -f` as a routine command; it suppresses prompts and can delete data you intended to keep.

## Solved exercise

**Question:** Can a stopped database container's volume contain data you still need?

**Answer:** Yes. The container and the volume are separate. Removing the container does not automatically mean the volume is disposable.

## Coding challenge: safe cleanup plan

You have one stopped test container called `trial`, an image used by another running service, and an unknown volume. What can you safely remove first?

**Solution:** Inspect the resources, then remove only `trial` with `docker rm trial`. Keep the in-use image and unknown volume until you identify their owners and confirm they are not needed.

## Key takeaways

Prune is a deletion operation. Inspect first, protect volumes, and use targeted removal when you know exactly what should go.

## References

- [Prune unused Docker objects](https://docs.docker.com/engine/manage-resources/pruning/)
