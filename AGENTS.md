# Container execution

Follow the global Container Execution and Workstation Protection policy. Never start or stop a container runtime on the user's workstation, and never run container builds, Compose projects, containerized tests or workloads on it; do not substitute another local runtime or virtualization tool. Containers run in the remote development environments, CI runners, Harness Hub environments and infrastructure this repository's contracts declare. A local client may target such a remote engine once the execution target is verified.

# VS Code Agents Instructions

This file provides instructions for AI coding agents working with the VS Code codebase.

For detailed project overview, architecture, coding guidelines, and validation steps, see the [Copilot Instructions](.github/copilot-instructions.md).
