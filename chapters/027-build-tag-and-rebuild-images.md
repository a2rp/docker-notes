# Chapter 027 - Build, Tag, and Rebuild Images

## Build from a project folder

A build uses a Dockerfile and a context directory:

```text
docker build -t reading-list:1.0 .
```

`-t` names the resulting image; the dot selects the current directory as context. Check the result with `docker image ls reading-list` and test it with `docker run --rm reading-list:1.0`.

When you edit a file, rebuild the image:

```text
docker build -t reading-list:1.1 .
```

Using a new tag preserves the old local version so you can compare or roll back. A stable tag like `dev` can point to the latest local development build, but a release tag should identify a deliberate version.

To build with a Dockerfile in another location while keeping current directory as context:

```text
docker build -f docker/Dockerfile -t reading-list:1.0 .
```

## Recreate containers after rebuilding

An existing container keeps the image it was created from. Building `reading-list:1.1` does not update a container created from `reading-list:1.0`. Stop and remove the old container, then run a new one with the new tag. Persist important data in volumes so recreation does not lose it.

## Solved exercise

**Question:** You edited the Dockerfile and built tag `app:2`. Why does a running container from `app:1` still behave the same?

**Answer:** Containers do not change when another image is built. Recreate the container from `app:2`.

## Coding challenge: build and launch v2

Build `inventory-api:2` from the current folder, then run it with host port 9000 mapped to container port 3000.

**Solution:**

```text
docker build -t inventory-api:2 .
docker run -d --name inventory-v2 -p 127.0.0.1:9000:3000 inventory-api:2
```

## Key takeaways

Build creates or updates an image tag; it does not replace containers. Use meaningful tags and recreate containers after a rebuild.

## References

- [Build Docker images](https://docs.docker.com/build/building/)
