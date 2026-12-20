---
title: Shell
weight: 5
description: Configure fzf, zoxide, try, and cdr in generated Bash initialization.
---

A `Shell` resource controls general Bash integrations. WOK generates the setup from YAML when `shell init bash` runs; `apply` does not change your shell.

```yaml
apiVersion: config.wachter.sh/v1alpha1
kind: Shell
metadata:
  name: bash
spec:
  fzf: true
  zoxide: true
  tryDirectory: ~/src/tries
  reposDirectory: ~/repos
```

Load the generated setup from `~/.bashrc` using absolute paths:

```bash
eval "$(/absolute/path/to/wok --config /absolute/path/to/config shell init bash)"
```

Re-evaluate that command after changing settings. Reloading removes aliases and functions managed by the previous initialization before generating the new setup.

## Settings

| Field | Type | Default | Exact effect |
|---|---|---|---|
| `fzf` | Boolean | `false` | If `fzf` is on `PATH`, evaluates `fzf --bash`. No installation or error is generated when it is absent. |
| `zoxide` | Boolean | `false` | If `zoxide` is on `PATH`, evaluates `zoxide init bash`. No installation or error is generated when it is absent. |
| `tryDirectory` | Absolute or `~/` path | Empty | Enables `try init <directory>` for `jtnovellis/try`. Finds `try` on `PATH`, then `~/.local/bin/try`. |
| `reposDirectory` | Absolute or `~/` path | Empty | Defines the `cdr GIT_URL` function and chooses its repository root. |

Empty strings or `false` disable the corresponding integration on the next reload. WOK does not install these programs or create their directories.

```mermaid
flowchart LR
    Shell["Shell resource"] --> Init["wok shell init bash"]
    Aliases["Aliases resources"] --> Init
    Prompt["Prompt resource"] --> Init
    Kubernetes["Kubernetes resource"] --> Init
    Vault["Vault shell options"] --> Init
    Init --> Eval["eval in Bash"]
    Eval --> Integrations["fzf, zoxide, try, cdr"]
    Eval --> Environment["Prompt, Kubernetes, aliases, vault wrappers"]
```

## Experiment navigation with try

`tryDirectory` enables the installed [jtnovellis/try](https://github.com/jtnovellis/try) picker and dated experiment directories. WOK emits its initialization directly; do not add a second `try init` line. If the executable is missing or initialization fails, Bash prints a diagnostic. WOK does not create the experiment directory.

## Repository navigation with cdr

With `reposDirectory: ~/repos`:

```bash
cdr https://github.com/owner/project
cdr git@github.com:owner/project
```

Both enter `~/repos/github.com/owner/project`. Missing repositories are cloned using the original URL; existing directories are entered without invoking Git. A failed clone leaves your current directory unchanged. HTTPS, SCP-style SSH (`git@host:owner/repo`), and `ssh://git@host/...` URLs are accepted; fragments, query strings, and a trailing `.git` are removed from the destination path.

The function rejects empty, absolute, hidden, whitespace-containing, or otherwise unsafe destination path components. Removing `reposDirectory` and reloading removes `cdr` from the managed shell setup.

## Kubectl plugins

Uniget supplies the standalone `krew` executable. Bootstrap its kubectl integration once, then install plugins:

```bash
krew install krew
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
kubectl krew install virt
```

Persist the export in your shell startup file. Krew's plugins live in `~/.krew`, separate from WOK's Uniget inventory and upgrade cron. Removing `krew` from `Tools` does not remove installed Krew plugins.
