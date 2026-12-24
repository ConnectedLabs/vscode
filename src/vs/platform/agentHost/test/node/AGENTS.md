# Container execution

Follow the global Container Execution and Workstation Protection policy. Never start or stop a container runtime on the user's workstation, and never run container builds, Compose projects, containerized tests or workloads on it; do not substitute another local runtime or virtualization tool. Containers run in the remote development environments, CI runners, Harness Hub environments and infrastructure this repository's contracts declare. A local client may target such a remote engine once the execution target is verified.

# Agent host unit tests

For tests in this area that touch the SessionDatabase, they MUST use an in-memory database, not a real database file on disk. Use `SessionDatabase.open(':memory:')` and see the examples from existing tests.
