---
aliases:
  - /ai/contexts/
title: Contexts and models
weight: 2
---

A context describes a LiteLLM endpoint and its associated credentials. `aictx` manages those contexts separately from OpenCode; the `lite` CLI handles endpoint authentication.

## Select and authenticate

```bash
aictx status
aictx switch CONTEXT
aictx login CONTEXT
make sync CONTEXT=CONTEXT
```

For example, use your configured context name in place of `CONTEXT`. Authentication is interactive when a device or browser sign-in is required. Selecting a context should refresh its token rather than trusting a stale cached credential.

Tokens are stored under `~/.passage/aictx`, not in Git. Do not paste them into model configuration, logs, or issues. If a token becomes invalid, log in again and inspect status before troubleshooting models.

## Choose models in OpenCode

Use `/models` to inspect and select available models. OpenCode can use native GitHub Copilot authentication through `/connect` independently of LiteLLM; a LiteLLM context is not required for Copilot models.

Provider availability and model names come from the actual endpoint and account. Do not assume that a model present in another context is available or authorized in the current one.
