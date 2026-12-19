---
aliases:
  - /wok/configuration/
title: Configuration
weight: 2
---

WOK reads YAML resources from `--config`, `WOK_CONFIG`, or the default `config/` directory. All resources use `apiVersion: config.wachter.sh/v1alpha1`. Validate edits before planning:

```bash
wok --config /path/to/config validate
```

## Resources

| Kind | Purpose |
|---|---|
| `Tools` | Uniget tools, system/user scope, install hooks, and upgrade cron |
| `APTPackages` | Declared system APT packages and optional install hooks |
| `Shell` | Starship, fzf, zoxide, `try`, `cdr`, Sofka, and Kubernetes shell integration |
| `Aliases` | Named shell aliases |
| `Vault` | Optional gocryptfs, Passage, and YubiKey integration |

## Ownership and removal

Installed declared tools are adopted into WOK's local state. Removing a previously managed tool declaration uninstalls it on the next apply. Tools never declared or adopted by WOK are left alone. State lives under `$XDG_STATE_HOME/system-setup`, normally `~/.local/state/system-setup`, and is specific to the absolute configuration directory. Back it up with your configuration and preserve it when moving that directory.

APT behavior is intentionally different: missing declared packages are installed, while removing a declaration only forgets ownership. WOK never removes APT packages, upgrades every package, or refreshes package indexes on its own.

## Install hooks

Each tool or APT package can declare ordered `beforeInstall` and `afterInstall` Bash commands. They run only for missing items, not adoption or later upgrades. A failure stops apply without rollback; after an installation whose after-hook failed, the next apply resumes those hooks.

Treat hooks as privileged code. The bundled Docker and `uidmap` hooks modify system groups, service links, and setuid bits.

## Kubectl plugins

Uniget supplies the standalone `krew` executable. Bootstrap the kubectl integration once, then install plugins:

```bash
krew install krew
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
kubectl krew install virt
```

Persist the export in your shell startup file. Krew's plugins live in `~/.krew` and are separate from WOK's Uniget inventory and upgrade cron.

## Kubernetes shell integration

The `Shell` resource can build `KUBECONFIG` from non-hidden regular files in `~/.kube`, excluding `.aes` files, in filename order. It configures a declared `kuberc`, editor, and completions when available. It does not fetch or rewrite kubeconfig contents. Review duplicate-context precedence before using kubectl.
