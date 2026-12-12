# Chapter 070 - Follow the Docker Syllabus and Study Plan

## Suggested four-week plan

### Week 1: foundations and daily commands

Study Chapters 001–018. Install a compatible engine, run disposable containers, inspect images, and practice stop/start/remove. Keep a small command notebook in your own words.

### Week 2: build images

Study Chapters 019–029. Write Dockerfiles, use `.dockerignore`, distinguish build-time from runtime settings, and practice a multi-stage build. Rebuild after source changes and retest the resulting container.

### Week 3: data, networks, and Compose

Study Chapters 030–050. Use named volumes for data, bind mounts for source, create networks, write Compose files, inspect health and logs, and set measured resource limits.

### Week 4: security, delivery, and projects

Study Chapters 051–070. Review daemon access, protect secrets, test and scan images, learn deployment concepts, complete the guided projects, and take the quiz.

## Capstone challenge

Build a small web app with a database using Compose. Requirements: two separate services, app-to-database communication by service name, a named database volume, only the web port published to loopback, health checks, no real secrets committed, and a tested backup/restore plan.

## Solved capstone outline

1. Create an app Dockerfile with a maintained runtime base, working directory, dependency install, source copy, non-root user, and foreground start command.
2. Define `app` and `db` services in `compose.yaml`.
3. Set the app database host to `db` and internal port to the database's listening port.
4. Mount a named volume at the database data directory.
5. Publish the app on `127.0.0.1:3000`; do not publish the database port unless a reviewed local need exists.
6. Add a database health check, and keep connection retry logic in the app.
7. Store local secrets outside Git; use deployment-managed secret storage outside the practice environment.
8. Start with `docker compose up --build -d`, inspect health, test a request, then back up and restore test data.
9. Save the app image tag or digest and verify that replacing the app container does not remove the database volume.

## Solved exercise

**Question:** What is the most important thing to preserve when replacing the database container?

**Answer:** The persistent database data in its volume, along with a tested backup. The container itself can be recreated.

## Final checklist

You are ready to continue when you can explain an image/container difference, write a basic Dockerfile, map a port, persist data, connect Compose services, read logs, protect secrets, and safely rebuild an app.

## References

- [Docker getting started](https://docs.docker.com/get-started/)
