# Chapter 002 - Understand Containers, Images, and Registries

## The three building blocks

An **image** contains the files and metadata required to start an application: a base filesystem, installed packages, default command, and optional settings. Images are normally built in layers. A **container** is a running or stopped instance created from an image. A **registry** stores images so people and machines can download or upload them.

A simple analogy: the image is a cookie cutter, a container is one cookie made with it, and a registry is a cupboard where the cutter is stored. The analogy is imperfect: containers are processes and can write temporary changes to their own writable layer.

Container changes in that writable layer disappear when the container is removed. If important data must survive, use a volume or bind mount; later chapters explain both.

## Image names

An image reference can include a registry, namespace, repository, and tag:

```text
registry.example/team/catalog:2.1
```

Here the registry is `registry.example`, namespace is `team`, repository is `catalog`, and tag is `2.1`. A short reference such as `nginx` uses Docker Hub defaults. Tags are labels, not guarantees that content never changes. For repeatable deployments, prefer a deliberate version or digest over relying on a moving tag.

## See the difference in practice

```text
docker pull nginx:1.27
docker image ls
docker run --name site-a -d nginx:1.27
docker run --name site-b -d nginx:1.27
docker ps
```

The first command fetches one image. The next two runs create two separate containers from that image. Each container has its own name and lifecycle.

## Solved exercise

**Question:** If you remove a container, does Docker automatically remove its image?

**Answer:** No. Containers and images are separate resources. Removing a container usually leaves the image available for future containers.

## Coding challenge: map references

For `ghcr.io/acme/notes:3.4`, name each part.

**Solution:** Registry: `ghcr.io`; namespace/owner: `acme`; repository: `notes`; tag: `3.4`.

## Common beginner confusion

`docker ps` lists running containers, not images. Use `docker image ls` to see local images. Use `docker ps -a` to include stopped containers.

## Key takeaways

Images are reusable templates, containers are isolated instances, and registries distribute images. Store persistent data outside a container's writable layer.

## References

- [Docker concepts](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
