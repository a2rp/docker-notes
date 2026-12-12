# Chapter 029 - Choose Base Images and Reduce Image Size

## Choose deliberately

A base image should include the runtime and system libraries your app needs, while remaining maintainable. An Alpine image is often small but uses a different C library from many Debian-based images, so some prebuilt packages may not work with it. A `slim` image may be a useful middle ground. Test the actual application rather than choosing by size alone.

Ways to reduce an image:

1. Use a suitable maintained base image.
2. Exclude local dependencies and unused files with `.dockerignore`.
3. Copy only runtime artifacts from build stages.
4. Avoid installing build tools in the final stage.
5. Combine package installation and cleanup in one build step where appropriate.

Do not remove diagnostics or security updates solely to shrink an image. Pin versions deliberately and rebuild regularly to receive fixes.

## Compare what you built

```text
docker image ls
docker image history my-app:1.0
```

Compare two tags after a change. Image size can be influenced by shared layers, architecture, compression, and registry representation, so treat the displayed value as a useful clue, not the whole performance story.

## Solved exercise

**Question:** Is Alpine always the best base because it is smaller?

**Answer:** No. Compatibility, security updates, available libraries, team experience, and the app's needs matter too.

## Coding challenge: improve a development-only image

A final image contains `gcc`, source files, test fixtures, and a compiled binary. What should you change?

**Solution:** Compile in a build stage, then copy only the binary and required runtime files into a maintained runtime base. Exclude tests and unrelated source from the runtime image.

## More practice

If the image is large because `node_modules` from your laptop is copied, what two remedies help?

**Answer:** Add `node_modules` to `.dockerignore`, then install dependencies in the container build using the lockfile.

## Key takeaways

Optimize for compatibility and maintenance as well as size. Multi-stage builds and a focused context are practical first improvements.

## References

- [Docker build best practices](https://docs.docker.com/build/building/best-practices/)
