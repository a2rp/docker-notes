# Chapter 001 - Start the Docker Learning Roadmap

## What you will learn

This course teaches Docker by moving from small ideas to useful projects. Docker lets you package an application with the environment it needs, then run that package in an isolated container. You will learn images, containers, Dockerfiles, storage, networking, Compose, safety, troubleshooting, and deployment workflows.

A container is a running process with its own filesystem view and network settings. An image is the reusable template from which containers are created. Think of an image as a recipe and a container as one meal prepared from it. One image can create many containers.

## A learning path

1. Chapters 001-018: learn Docker concepts, the command line, containers, images, and registries.
2. Chapters 019-029: write Dockerfiles and make efficient images.
3. Chapters 030-040: keep data and connect containers safely.
4. Chapters 041-056: work with Compose, monitoring, resource limits, and security.
5. Chapters 057-066: test, build, deploy, and complete projects.
6. Chapters 067-070: practice, review, use the glossary, and plan further study.

Use a small sample app and fictional data. Start each command by reading it. Commands such as `docker system prune` can remove unused resources, so understand their effect before running them.

## Example: the basic lifecycle

```text
docker pull nginx
docker run --name demo-site -d -p 8080:80 nginx
docker ps
docker logs demo-site
docker stop demo-site
docker rm demo-site
```

`pull` downloads an image. `run` creates and starts a container. `-d` runs it in the background; `-p 8080:80` maps host port 8080 to container port 80. `ps` lists running containers. Logs help explain what happened. Stop before removing a running container.

## Solved exercise

**Question:** Can two containers come from the same image?

**Answer:** Yes. The image is a template. For example, two containers can both be created from `nginx`, while having different names and port mappings.

## Coding challenge: explain a run command

Given `docker run --name hello -d -p 9000:80 nginx`, identify the name, mode, host port, container port, and image.

**Solution:** Name: `hello`; detached mode: yes; host port: `9000`; container port: `80`; image: `nginx`.

## Key takeaways

An image is a template; a container is an instance. Learn in order, practice locally, and inspect before cleaning up.

## References

- [Docker getting started](https://docs.docker.com/get-started/)
