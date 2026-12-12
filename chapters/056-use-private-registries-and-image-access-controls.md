# Chapter 056 - Use Private Registries and Image Access Controls

## Store internal images privately

A private registry can store application images that should not be available to everyone. Access usually depends on the registry account, repository permissions, and credentials configured for the Docker client or deployment system.

```text
docker login registry.example
docker build -t registry.example/team/orders:1.0 .
docker push registry.example/team/orders:1.0
docker pull registry.example/team/orders:1.0
```

Authenticate using the registry's supported login flow and a scoped credential. A deployment environment also needs permission to pull the image. Do not copy a developer's credential into a Dockerfile or commit it to the repository.

Check image visibility and permissions before publishing. Use distinct tags for development and release builds, and decide how long old images should be retained. Registry access does not replace authorization inside the application.

## Common problems

- `unauthorized`: login expired or account lacks permission.
- `not found`: image name, registry, namespace, or tag may be wrong; private repositories may conceal that an image exists.
- Pull works on a laptop but fails in deployment: the deployment environment may not have registry credentials.

## Solved exercise

**Question:** Should `docker login` credentials be placed in a Dockerfile so a build can pull a private base?

**Answer:** No. Use a supported credential helper or build secret mechanism and keep credentials out of image layers.

## Coding challenge: tag for a private registry

Tag local image `orders:1.0` for `registry.example/team/orders:1.0` and push it.

**Solution:**

```text
docker image tag orders:1.0 registry.example/team/orders:1.0
docker login registry.example
docker push registry.example/team/orders:1.0
```

Authenticate first and use only an account authorized for the repository.

## Key takeaways

Private registries control image distribution. Use scoped credentials, protect login state, and grant each build or deployment only the access it needs.

## References

- [Docker Hub access and repositories](https://docs.docker.com/docker-hub/repos/)
