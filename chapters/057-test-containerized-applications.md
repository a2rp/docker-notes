# Chapter 057 - Test Containerized Applications

## Test the image, not only the source

An app can pass tests on a developer laptop and still fail in its image because of missing files, permissions, environment variables, or an incorrect startup command. Test the built image through the same entry point a user or deployment will use.

A simple test flow:

```text
docker build -t catalog:test .
docker run --rm -p 127.0.0.1:8092:80 --name catalog-test catalog:test
```

In another terminal, open the local endpoint or use an HTTP client, then inspect logs. Stop the foreground process with Ctrl+C. For automated checks, use a test runner to start the container, wait for readiness, run assertions, and clean up even when a test fails.

Use non-production data and disposable volumes. A test that writes into a developer's real database is not safely isolated. Keep tests deterministic by pinning the image versions and controlling configuration.

## Test categories

- Build test: does the Dockerfile build?
- Startup test: does the container stay running?
- Health test: does the health check succeed?
- Integration test: can the app communicate with dependencies?
- Security test: does the image meet policy?

## Solved exercise

**Question:** Why test a container image if unit tests already pass?

**Answer:** Unit tests may not exercise packaging, runtime configuration, startup, filesystem permissions, networking, or image dependencies.

## Coding challenge: image smoke test

Describe a short test for an Nginx-based static page image.

**Solution:** Build the image, run it on a local-only host port, request `/`, assert that the expected page text appears, read logs if the request fails, then stop and remove the container.

Example commands:

```text
docker build -t page:test .
docker run -d --name page-test -p 127.0.0.1:8093:80 page:test
```

Then test with a browser or HTTP client and clean up with `docker rm -f page-test`.

## Key takeaways

Test built images in disposable environments and verify startup, health, network behavior, and cleanup—not just source code.

## References

- [Docker getting started](https://docs.docker.com/get-started/)
