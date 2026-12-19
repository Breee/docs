---
aliases:
  - /ai/observability/
title: Local observability
weight: 3
---

The workspace provides a local Docker Compose stack with Traefik, Langfuse, ClickHouse, PostgreSQL, Redis, MinIO, OpenTelemetry, and Ollama components.

It expects an external Docker network named `proxy`, supplied by the [Stack](/docs/docs/stack/) workspace or an equivalent local ingress setup.

```bash
make up
make status
make down
```

Use the workspace README and Compose configuration for local URLs, credentials, storage, and service-specific checks. Keep observability credentials and sensitive trace contents private.

## Debug with evidence

Start with read-only checks: service status, relevant logs, and a reproducible request. Compare prompt-cache reads and writes when investigating cost or latency, and distinguish token usage by model and context. Avoid broad log dumps or sharing prompts, credentials, and private file contents.

A running Langfuse interface does not prove that the current OpenCode context is sending traces. Verify endpoint configuration and a known request before concluding that instrumentation is broken.
