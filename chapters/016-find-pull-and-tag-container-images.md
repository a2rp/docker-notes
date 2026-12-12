# Chapter 016 - Find, Pull, and Tag Container Images

## Pull an image intentionally

`docker pull` downloads an image from a registry to the engine selected by your current Docker context:

```text
docker pull nginx:1.27
docker image ls
```

A tag such as `1.27` helps identify a release line. The tag `latest` is just a tag name; it does not mean Docker automatically finds the newest secure build each time. For repeatable work, choose a version deliberately and update it intentionally.

## Tag means add another name

A tag does not copy or change the image contents. It adds a reference that helps you name the same image for another purpose:

```text
docker image tag nginx:1.27 local-demo/web:1.0
docker image ls
```

Here `local-demo/web:1.0` points to the pulled image content. If you plan to publish a project image, its name must include the registry and namespace expected by that registry.

## Remove local references

```text
docker image rm local-demo/web:1.0
```

This removes that local tag. Docker can retain the underlying image layers if another tag or container still references them.

## Solved exercise

**Question:** Does tagging an image as `web:2` rebuild it?

**Answer:** No. Tagging assigns another name to existing image content. Build again to create different content.

## Coding challenge: create a practice tag

Pull `alpine:3.20`, then tag it as `practice/alpine:lesson1`.

**Solution:**

```text
docker pull alpine:3.20
docker image tag alpine:3.20 practice/alpine:lesson1
docker image ls practice/alpine
```

## Key takeaways

Pull retrieves an image, tag assigns a convenient reference, and remove deletes a local reference. Select versions consciously instead of assuming `latest` is fixed.

## References

- [Docker images](https://docs.docker.com/reference/cli/docker/image/)
