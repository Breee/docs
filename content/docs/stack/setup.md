---
aliases:
  - /stack/setup/
title: Set up the platform
weight: 1
---

## Prerequisites

Install Docker, kind, kubectl, Helm, yq, uv, OpenSSL, and mkcert. Virtual machines additionally require KVM and the Krew `virt` plugin:

```bash
krew install krew
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
kubectl krew install virt
```

Allow at least 1024 inotify instances for the local cluster. Use the repository README for the distribution-specific prerequisite setup.

## Bootstrap

```bash
git clone https://github.com/Breee/stack.git
cd stack
make setup
```

Setup is designed to be rerun. It creates the `stack` kind cluster, stores generated credentials in `~/.config/stack/secrets.env` with mode `0600`, creates local mkcert certificates outside Git, installs Argo CD, and applies the root application. It also prepares the Pocket ID clients used by platform services.

The setup does not put private credentials in the repository. Do not copy its generated secrets into documentation, GitOps values, or issues.

## Local certificate trust

To trust the local certificate authority on your workstation:

```bash
make trust
```

This uses sudo and changes host trust settings. Run it only after reviewing what the target does.

## Lifecycle

| Command | Behavior |
|---|---|
| `make setup` | Create or reconcile the local platform |
| `make recreate` | Recreate the cluster after stopping databases and creating an etcd snapshot for the initial migration |
| `make destroy` | Remove the cluster while retaining host files |
| `make status` | Inspect platform status |

Do not use recreation as a routine restart. Read the current migration and backup notes in the source repository before deleting or recreating stateful services.
