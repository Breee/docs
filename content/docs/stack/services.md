---
aliases:
  - /stack/services/
title: Services and GitOps
weight: 2
---

The local dashboard is [services.localhost](https://services.localhost). Traefik provides ingress using locally trusted TLS certificates.

## Core services

| Service | Role |
|---|---|
| Argo CD | Reconciles the app-of-apps platform tree |
| Homepage | Local service dashboard |
| Pocket ID | OIDC provider with passkeys and YubiKeys |
| LiteLLM | Model gateway for local platform consumers |
| KubeVirt | Disposable virtual-machine workloads |

Use the current repository documentation for individual service URLs and sign-in workflows. Never publish generated client secrets or session tokens.

## Declarative sources of truth

Application chart versions are declared in `k8s/apps/<app>.yaml`; chart configuration belongs in `k8s/<app>/values.yaml`. Versions are pinned and updated through Renovate. Change these files rather than making unmanaged changes in the cluster.

Argo CD applies the committed configuration through its root application. Inspect a failed sync before retrying or changing manifests, and distinguish intentional local overrides from the Git source of truth. A successful application sync does not by itself prove that a dependent service's authentication or database is healthy.

## Local-first boundary

This platform is intended for a developer workstation, not public production hosting. Local DNS, TLS trust, OIDC clients, credentials, and persistent data all have host-side state. Back up data you care about and preserve access to recovery credentials before destructive lifecycle operations.
