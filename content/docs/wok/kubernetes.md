---
title: Kubernetes
weight: 7
description: Generate kubectl environment, kuberc, completions, and Sofka configuration in Bash.
---

A `Kubernetes` resource generates Kubernetes-related Bash settings. It never fetches, edits, or merges kubeconfig contents.

```yaml
apiVersion: config.wachter.sh/v1alpha1
kind: Kubernetes
metadata:
  name: kubectl
spec:
  kubeconfigDirectory: ~/.kube
  kuberc: ../kuberc
  editor: nano
  completion: true
  sofkaConfig: sofka/config.toml
```

## Settings

| Field | Type | Default | Exact effect |
|---|---|---|---|
| `kubeconfigDirectory` | Absolute or `~/` path | Empty | Builds `KUBECONFIG` from non-hidden regular files in that directory, excluding `*.aes`, in shell filename order. |
| `kuberc` | Path | Empty | If the file exists, exports `KUBERC` and `KUBECTL_KUBERC=true`. Relative paths resolve beside the Kubernetes YAML. |
| `editor` | String | Empty | Exports `KUBE_EDITOR` exactly as declared, for example `nano`. |
| `completion` | Boolean | `false` | In interactive Bash, loads kubectl completion and completion for the `k` alias. If `ks: kubeswitch` is declared, also loads kubeswitch completion. |
| `sofkaConfig` | Path | Empty | If the file exists, exports `SOFKA_CONFIG_DIR` as its parent directory. Relative paths resolve beside the Kubernetes YAML. |

Missing configured files, missing executables, or failed completion initialization produce diagnostics. WOK does not install kubectl, kubeswitch, or Sofka through this resource.

```mermaid
flowchart TD
    Directory["kubeconfigDirectory"] --> Files["Enumerate visible regular files"]
    Files --> Filter["Exclude *.aes and paths containing :"]
    Filter --> Join["Join in filename order"]
    Join --> Export["Export KUBECONFIG"]
    Kube["Kubernetes resource"] --> Kuberc["Optional KUBERC + KUBECTL_KUBERC"]
    Kube --> Editor["Optional KUBE_EDITOR"]
    Kube --> Completion["Optional interactive completions"]
    Kube --> Sofka["Optional SOFKA_CONFIG_DIR"]
```

## Kubeconfig behavior

A missing or empty directory leaves an existing `KUBECONFIG` unchanged and prints a diagnostic. Paths containing `:` are skipped because colon separates entries in `KUBECONFIG`. Filename order affects precedence when multiple files define the same context; review that order before using kubectl. Reload shell initialization after adding or removing files.

`kuberc` can define kubectl user preferences and aliases. WOK only points kubectl at the file; the file itself controls behavior.

## Sofka views

`sofkaConfig` selects a Sofka `config.toml`; WOK exports the containing directory as `SOFKA_CONFIG_DIR`. Bookmarks and output layouts in that file provide troubleshooting views. They do not change the current Kubernetes context or grant write permissions. Consult the file and Sofka documentation for its keys and controls.
