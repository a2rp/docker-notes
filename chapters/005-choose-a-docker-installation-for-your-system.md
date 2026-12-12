# Chapter 005 - Choose a Docker Installation for Your System

## Choose the right path

Docker setup depends on the operating system. Docker Desktop is commonly used on Windows and macOS and includes a Docker Engine environment plus desktop integration. On Linux, learners often install Docker Engine using the package instructions for their distribution. Exact installation steps and system requirements can change, so use the installer intended for your operating system and check compatibility before changing system settings.

On Windows, Linux containers commonly run through a WSL 2 or virtualization-backed environment managed by Docker Desktop. A Windows container uses Windows container support and has different requirements. Most beginner web-app lessons use Linux containers.

## Before installation

- Confirm your operating system version and processor architecture.
- Check that virtualization features required by your setup are enabled.
- Use an administrator account only for installation steps that need it.
- Avoid downloading installers from unfamiliar mirrors.
- Do not expose the Docker daemon on a network just to make a local tutorial work.

## What to install

Install the Docker product that provides a running engine and the `docker` CLI. Compose is available as the `docker compose` subcommand in current Docker Desktop and Docker CLI plugin setups. Check your installed version with:

```text
docker --version
docker compose version
docker version
```

The first two check the client tools. The third also attempts to contact the engine. A CLI can be installed even while the engine is stopped.

## Example: choose by platform

**Windows laptop, beginner web projects:** Docker Desktop with a Linux-container backend is a common choice.

**macOS laptop:** Docker Desktop or another compatible engine environment can provide the local engine.

**Linux development workstation:** Docker Engine plus CLI and Compose plugin may fit the system's package workflow.

## Solved exercise

**Question:** Is installing the Docker CLI alone enough to run containers?

**Answer:** No. The CLI needs a reachable Docker Engine to create and run containers.

## Coding challenge: verify after setup

Write three commands to check CLI, Compose, and Engine availability.

**Solution:** `docker --version`, `docker compose version`, then `docker version`. The last should show both client and server sections when the engine is reachable.

## Key takeaways

Choose an installation for your OS, install from a trusted source, and distinguish the CLI from the engine it controls.

## References

- [Docker installation](https://docs.docker.com/get-started/get-docker/)
