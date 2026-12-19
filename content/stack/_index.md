---
title: Stack
weight: 2
sidebar:
  open: true
---

Stack is a local GitOps platform: a kind cluster bootstrapped with Argo CD, local TLS and ingress, passkey-based SSO, model routing, and disposable virtual machines.

{{< cards >}}
  {{< card link="setup" title="Set up the platform" subtitle="Create the cluster, local secrets, TLS, and Argo CD application tree." >}}
  {{< card link="services" title="Services and GitOps" subtitle="Understand the local endpoints and application source of truth." >}}
  {{< card link="virtual-machines" title="Disposable VMs" subtitle="Create and access short-lived KubeVirt virtual machines." >}}
{{< /cards >}}

[Source code and complete command reference](https://github.com/Breee/stack)
