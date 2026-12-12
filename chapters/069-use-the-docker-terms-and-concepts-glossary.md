# Chapter 069 - Use the Docker Terms and Concepts Glossary

- **Bind mount:** A chosen host path made available inside a container. Example: mount `./site` read-only at `/usr/share/nginx/html`.
- **Build context:** Files Docker can access during a build. The final path in `docker build -t app .` is the context.
- **Build cache:** Reusable results from earlier build steps when inputs have not changed.
- **Container:** An isolated process created from an image. Example: a running Nginx server.
- **Container daemon:** The engine service that builds images and manages containers, networks, and volumes.
- **Container registry:** A service that stores and distributes images.
- **Docker CLI:** The command-line client that sends requests to a Docker engine.
- **Docker Compose:** A tool for describing and managing related services from a YAML file.
- **Docker context:** A named connection configuration that selects a Docker engine.
- **Dockerfile:** A text recipe for building an image.
- **Entrypoint:** The executable configured as the main process for a container.
- **Environment variable:** A named runtime value such as `APP_MODE=development`; avoid storing secrets this way.
- **Image:** A reusable template used to create containers. Example: `nginx:1.27-alpine`.
- **Layer:** A filesystem or metadata part used to construct an image.
- **Multi-stage build:** A Dockerfile with multiple `FROM` stages that can copy selected outputs to a final image.
- **Named volume:** Docker-managed persistent storage, such as `database-data`.
- **Network:** A connection path between containers. User-defined bridges support service discovery by name.
- **Port mapping:** A forwarding rule such as `127.0.0.1:8080:80`, connecting host and container ports.
- **Registry tag:** A label such as `team/app:1.0` used to identify an image reference.
- **Rootless mode:** An engine configuration where the daemon and containers run without a root daemon, subject to platform requirements.
- **Service:** A named application component in a Compose project, such as `api` or `db`.
- **Tmpfs mount:** Temporary memory-backed storage that is not intended to persist after the container stops.
- **Volume:** Storage separated from a container's writable layer.
- **Writable layer:** Temporary container-specific filesystem changes above the image layers.

## Solved exercise

**Question:** Which term describes the host path `./uploads` mounted at `/app/uploads`?

**Answer:** A bind mount, because a specific host folder is shared with a path inside the container.

## Coding challenge: use the terms

Explain `docker run -d --name site -p 127.0.0.1:8080:80 nginx:1.27-alpine` using four glossary terms.

**Solution:** It creates a **container** from an **image**, gives it a **name**, and uses a **port mapping** bound to host loopback.

## Key takeaways

Use the glossary to connect Docker words to actions. When unsure, inspect the command and identify the resource it changes.

## References

- [Docker glossary](https://docs.docker.com/glossary/)
