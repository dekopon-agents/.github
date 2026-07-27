# Dekopon

`dekopon-agents` hosts **Dekopon**, an open-source, capability-oriented control plane for self-hosted AI agents.

The project is at an early, pre-production stage. Today, [`dekopon`](https://github.com/dekopon-agents/dekopon) provides a strict declarative local agent catalog and a Rust operator CLI. A separately deployed agent runtime, authorization broker, policy engine, and sandboxed capability providers are roadmap work—not shipped features.

Our foundational security distinction is:

> A model may propose an invocation, but only the broker may turn it into an authorized invocation.

- [Source, documentation, and roadmap](https://github.com/dekopon-agents/dekopon)
- [Security policy and private reporting](https://github.com/dekopon-agents/dekopon/security/policy)
- [Contributing guide](https://github.com/dekopon-agents/dekopon/blob/main/CONTRIBUTING.md)
