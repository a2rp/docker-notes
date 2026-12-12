# Chapter 058 - Use Docker in Continuous Integration

## Repeat the build automatically

A CI pipeline can build an image whenever code changes, run tests, and publish a versioned image after checks pass. The basic order is:

1. Check out source code.
2. Build the image with a unique tag tied to a commit or release.
3. Run tests against that image.
4. Authenticate to the registry only when publishing is authorized.
5. Push the image and record its tag or digest.

Illustrative shell steps:

```text
docker build -t registry.example/team/catalog:${COMMIT_ID} .
docker run --rm registry.example/team/catalog:${COMMIT_ID} npm test
docker push registry.example/team/catalog:${COMMIT_ID}
```

The sample assumes a Node test command exists in the image. Some apps need a separate test target or Compose test service. Protect registry credentials with the CI platform's secret store, scope them narrowly, and avoid printing them in logs. Build permissions should be limited to trusted branches or release workflows.

Use immutable identifiers for deployment, not a mutable tag that can be silently moved. Keep a separate human-readable release tag when useful, and trace the published artifact back to its source commit.

## Solved exercise

**Question:** Why should a release image tag identify a specific build?

**Answer:** It lets a team deploy, review, and roll back a known artifact instead of guessing which image a moving tag currently points to.

## Coding challenge: add a test step

Create a two-step pipeline shell script that builds `app:test` and runs its test command.

**Solution:**

```sh
docker build -t app:test .
docker run --rm app:test npm test
```

Use a script appropriate to the actual application and do not publish until tests pass.

## Key takeaways

CI makes builds repeatable. Protect credentials, test the exact image to be released, and keep artifact identity traceable.

## References

- [Docker build in CI](https://docs.docker.com/build/ci/)
