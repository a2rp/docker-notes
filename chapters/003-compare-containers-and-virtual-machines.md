# Chapter 003 - Compare Containers and Virtual Machines

## What is different?

A virtual machine (VM) runs a guest operating system on virtual hardware. A hypervisor manages those virtual machines. A container packages an application and its dependencies while sharing the host operating system kernel. Docker adds tools for building images, starting containers, connecting networks, and managing storage.

Because containers share the host kernel, they often start quickly and use fewer resources than a full VM for the same simple service. A VM provides a separate guest operating system and can be useful when workloads need a different kernel or a stronger machine-level boundary. These are different tools; one is not a universal replacement for the other.

On Windows and macOS, Docker Desktop may use a lightweight Linux virtual machine to run Linux containers. The fact that Docker uses a VM internally does not mean each container is itself a full VM.

## Comparison by use case

| Need | Container | VM |
| --- | --- | --- |
| Package one web app consistently | Often convenient | Works, but includes a full guest OS |
| Run a different operating system kernel | Not by itself | Often suitable |
| Start many small services quickly | Often efficient | More overhead per guest |
| Isolate an entire operating system | Shares host kernel | Separate guest OS |

Isolation depends on configuration. Containers are not magic sandboxes: avoid privileged mode and do not expose sensitive host paths without a reason.

## Example: app and database

A web app and database can run in two containers on a private Docker network. They share neither one process nor one filesystem, but can communicate by service name. A VM could also host the pair, but then you manage the guest operating system in addition to containers or packages.

```text
Browser -> web container -> database container
```

## Solved exercise

**Question:** Does a Linux container normally contain its own booted Linux kernel?

**Answer:** No. It uses the host's Linux kernel while receiving an isolated process and filesystem view.

## Coding challenge: choose a tool

A team wants identical test environments for a Node.js app on different developer laptops. Choose a likely starting point and explain.

**Solution:** A container image is a useful starting point because it packages the app runtime and dependencies. If the test needs a different kernel or a full OS boundary, consider a VM instead.

## Key takeaways

Containers share a kernel; VMs run guest operating systems. Choose based on portability, isolation, operating-system needs, and operational cost.

## References

- [Docker concepts](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
