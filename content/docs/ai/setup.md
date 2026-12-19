---
aliases:
  - /ai/setup/
title: Set up the workspace
weight: 1
---

## Install shared configuration

```bash
git clone https://github.com/Breee/ai.git
cd ai
make setup
make install
```

Review the Makefile before installing: setup prepares shared agent configuration, while install connects it to your local tools. Use `make sync` after changing the synchronized source configuration. OpenCode V2 watches its configuration files and reloads them automatically; use `/reload` when a forced reload is needed rather than routinely restarting the application.

`make opencode-uninstall` removes the integration managed by this workspace. It is not a general OpenCode uninstaller; inspect the target before using it.

## Agents and skills

Shared `.agents` instructions establish working, debugging, verification, and safety conventions. Skills provide focused workflows such as local verification, upstream research, Kubernetes triage, observability, and context or token management. Project instructions and explicit user requirements still determine the task's scope.

Keep generated local files and credentials out of commits. When changing shared instructions, consider their effect across all repositories that consume them—not just the current checkout.

## Model configuration

The `opencode` directory is the source for shared provider and model configuration. Synchronize it rather than independently editing generated copies. Provider settings can reference environment variables so API keys are not embedded in configuration.

Use native OpenCode provider configuration for new setups; avoid copying deprecated V1 provider fields from older examples.
