# Chapter 017 - Push Images to a Container Registry

## Name an image for its destination

Registries store images under names that identify where they belong. A typical reference is `registry/owner/repository:tag`. For Docker Hub, a personal image often looks like `account/project:version`.

Build or tag an image with the destination name:

```text
docker build -t myaccount/hello-app:1.0 .
docker image ls myaccount/hello-app
```

Authenticate with the registry's supported login flow, then push:

```text
docker login
docker push myaccount/hello-app:1.0
```

Do not place passwords or access tokens directly in commands, files, screenshots, or shell history. Prefer a credential helper or a short-lived token with only the permissions needed. A registry may reject the push if the repository name is wrong or your account lacks permission.

## Pull the published image

On a machine with access, run:

```text
docker pull myaccount/hello-app:1.0
docker run --rm myaccount/hello-app:1.0
```

Public images may be downloadable by anyone. Private images require registry access. Verify visibility and access rules before publishing work data.

## Solved exercise

**Question:** Why can `docker push hello-app:1.0` fail even though the image exists locally?

**Answer:** The name may not identify a registry namespace you can write to, or you may not be authenticated with sufficient permission.

## Coding challenge: retag for your namespace

An image is named `hello-app:1.0`. Your registry namespace is `learner42`.

**Solution:**

```text
docker image tag hello-app:1.0 learner42/hello-app:1.0
docker push learner42/hello-app:1.0
```

Authenticate first, and ensure the registry repository allows your account to publish.

## Key takeaways

Tag for the registry destination, authenticate safely, and treat public visibility as a deliberate choice.

## References

- [Push images to Docker Hub](https://docs.docker.com/docker-hub/repos/manage/hub-images/push/)
