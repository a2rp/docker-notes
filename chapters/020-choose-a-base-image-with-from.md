# Chapter 020 - Choose a Base Image with `FROM`

## Start from an image

`FROM` selects the base image for a build stage. It is usually the first Dockerfile instruction:

```dockerfile
FROM nginx:1.27-alpine
```

This starts from an Nginx image with an Alpine-based filesystem. A Node.js service might start from a Node image; a Python service might start from a Python image. Choose an image that provides the runtime your app needs.

Tags can communicate a version or operating-system variant:

```dockerfile
FROM node:22-alpine
FROM python:3.13-slim
```

These are examples, not recommendations for every production environment. Verify compatibility and choose supported versions for your application. Avoid assuming a tag is immutable. For sensitive or highly repeatable builds, organizations may pin a digest and update it through a reviewed process.

## Multiple stages

A Dockerfile can contain more than one `FROM`. Each starts a new build stage. This is useful when one stage compiles an app and a later stage contains only the files needed to run it. Chapter 028 practices multi-stage builds.

## Solved exercise

**Question:** Does `FROM nginx:1.27-alpine` install Nginx on your host computer?

**Answer:** No. It tells the image builder to start the container image from that base. It does not install Nginx as a host application.

## Coding challenge: pick a runtime base

A simple app requires Node.js. Fill in a plausible `FROM` line using the versioned Node Alpine example.

**Solution:**

```dockerfile
FROM node:22-alpine
```

Then add a working directory, copy the app, install dependencies, and define its start command in later instructions.

## More practice

What might happen if you choose an image that does not include the runtime your program needs?

**Answer:** The image may build, but the application can fail to start because the runtime or required libraries are missing.

## Key takeaways

`FROM` provides the starting filesystem and tools. Select a base that matches the application, prefer intentional versions, and keep image maintenance in your update process.

## References

- [Dockerfile FROM](https://docs.docker.com/reference/dockerfile/#from)
