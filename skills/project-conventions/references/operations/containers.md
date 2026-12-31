# Containers

Read when creating or changing container images, Dockerfiles, Compose configuration, or container runtime settings.

- Follow existing build and deployment conventions. Use multi-stage builds where they meaningfully reduce image size or keep build tools out of runtime images.
- Run as a non-root user where practical, minimize installed packages and capabilities, and avoid embedding secrets in image layers, build arguments, or labels.
- Choose named volumes, bind mounts, or managed storage based on persistence, portability, backup, and operator needs. Document what survives container replacement.
- Bind services to loopback when only a local proxy or tunnel should reach them. Document exposed ports and TLS termination boundaries.
- Build for architectures users and deployment platforms require; test each published architecture.
- Add health checks when the orchestrator uses them. Distinguish process liveness from readiness when relevant.
- Document supported configuration, defaults, and precedence in existing docs or schemas. Use clear environment-variable names and placeholders in examples.
- Provide Compose and sample environment files when they improve local setup. Use safe defaults, nonfunctional secrets, and explicit persistent-data locations.
- Document filesystem permissions for supported platforms rather than assuming one host UID/GID behavior.
