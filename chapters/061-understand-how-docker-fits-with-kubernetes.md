# Chapter 061 - Understand How Docker Fits with Kubernetes

## Containers and orchestration are separate concepts

Docker is a platform and toolset for building images and running containers. Kubernetes is a container orchestration system that schedules workloads across a cluster and manages desired state. Kubernetes does not require the Docker Engine as its container runtime; it can use runtimes that implement the supported container runtime interface.

Docker-built images can generally be used in Kubernetes when they follow the container image format and the cluster can access the registry. Image building and workload orchestration are separate jobs: Docker or another builder creates an image; Kubernetes runs workloads from that image.

A Kubernetes workload description commonly specifies an image, replicas, ports, and configuration. The cluster's scheduler decides where pods run. A Docker Compose project is not automatically a Kubernetes deployment; translation tools or a manual redesign may be needed, especially for storage, secrets, health checks, and networking.

## Example flow

```text
Source code -> build an OCI-compatible image -> push to registry -> cluster pulls image -> orchestrator runs workload
```

This separation makes it possible to build once and deploy the same image in different environments, provided platform and configuration requirements match.

## Solved exercise

**Question:** Must a Kubernetes cluster use Docker Engine to run an image built by Docker?

**Answer:** No. The cluster needs a compatible runtime and image format; Docker Engine is not required as the runtime.

## Coding challenge: identify the stage

A developer builds `store-api:2.0` and pushes it to a registry. Which part creates the container replicas in a cluster?

**Solution:** The orchestrator, such as Kubernetes, creates and maintains the workload replicas. The image builder only packages the application.

## Key takeaways

Building images and orchestrating workloads are distinct. Docker-built images can flow into Kubernetes, but Compose settings need deliberate mapping to cluster concepts.

## References

- [Kubernetes documentation](https://kubernetes.io/docs/home/)
