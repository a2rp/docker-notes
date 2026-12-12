# Chapter 060 - Understand Docker Swarm and Container Orchestration

## What orchestration adds

Running one container with `docker run` is straightforward. A multi-machine application adds scheduling, service discovery, replica management, rolling updates, and recovery. An orchestrator coordinates these tasks across a cluster.

Docker Swarm is Docker's native cluster orchestration mode. It organizes machines into a swarm and schedules services as tasks. A service can request multiple replicas, and the swarm manager attempts to maintain the desired count. Cluster setup involves membership, manager security, networking, and persistent storage planning; do not experiment on a production cluster.

Compose and Swarm solve different deployment scopes. Compose is commonly used to define and run multi-container apps on a local Docker host. Swarm is a cluster orchestration option. A Compose file does not automatically make an application highly available; the runtime and storage must support that design.

## Desired state idea

If a service requests three replicas, the scheduler tries to keep three tasks running. If one task fails, the platform can create a replacement. This helps with process failures but does not fix application bugs or guarantee data consistency.

## Solved exercise

**Question:** Does restarting a local Compose project on one laptop provide multi-host scheduling?

**Answer:** No. Compose organizes services; cluster scheduling requires an orchestrator and a cluster configuration.

## Coding challenge: reason about replicas

A service is configured with three replicas, but one container exits. What should an orchestrator attempt?

**Solution:** It should try to restore the desired count by scheduling a replacement task, subject to available resources and service health. The application still needs safe state and data management.

## Key takeaways

Orchestration manages desired service state across machines. Understand cluster security, storage, and failure behavior before deploying real workloads.

## References

- [Docker Swarm mode](https://docs.docker.com/engine/swarm/)
