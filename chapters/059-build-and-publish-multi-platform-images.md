# Chapter 059 - Build and Publish Multi-Platform Images

## CPU architectures differ

A laptop may use ARM64 while a server uses AMD64. A container image must include a compatible executable and base layers. Multi-platform image publishing can package variants for more than one architecture under a single image reference; the engine selects a matching variant when pulling.

Modern Docker build workflows commonly use Buildx for multi-platform builds. A simplified example:

```text
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example/team/app:1.0 --push .
```

This asks the builder to build for two Linux architectures and publish the result. The builder and registry must support the workflow. Some builds need emulation or a native builder for each architecture. Compilation tools, native dependencies, and downloaded binaries must match the target platform.

Do not assume a successful AMD64 build will work on ARM64. Test the resulting image on each target architecture or use reliable emulation for tests.

## Solved exercise

**Question:** Why might an image built on an ARM laptop fail on an AMD64 server?

**Answer:** It may contain architecture-specific binaries or base layers that do not match the server.

## Coding challenge: inspect platform choice

Build an image for `linux/amd64` from the current folder with tag `demo:amd64`.

**Solution:**

```text
docker buildx build --platform linux/amd64 -t demo:amd64 .
```

To push a manifest that can serve multiple architectures, specify multiple platforms and publish to a registry.

## Key takeaways

Architecture is part of image compatibility. Use multi-platform builds when needed and test every target platform.

## References

- [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
