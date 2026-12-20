---
aliases:
  - /wok/configuration/
title: Configuration
weight: 2
description: How WOK loads YAML resources, validates them, and applies workstation changes.
---

WOK reads every `.yaml` and `.yml` file below the selected configuration directory, including subdirectories. Files are loaded in lexical path order. Each resource uses `apiVersion: config.wachter.sh/v1alpha1`, a supported `kind`, a valid `metadata.name`, and a `spec`.

```bash
wok --config /path/to/config validate
wok --config /path/to/config plan
wok --config /path/to/config apply
```

`--config` overrides `WOK_CONFIG`, which overrides the legacy `SETUP_CONFIG`. Without any of these, WOK reads `config/` relative to the current directory. Unknown fields and unsupported kinds fail validation.

```mermaid
flowchart LR
    YAML["YAML resources"] --> Load["Load and validate"]
    Load --> Plan["plan: inspect desired state"]
    Plan --> Apply["apply: tools, APT, cron"]
    Load --> Init["shell init bash: generate shell setup"]
    Load --> Vault["vault commands: explicit secret lifecycle"]
    Apply --> State["Ownership state"]
```

## Resource kinds

| Kind | Spec fields | Effect |
|---|---|---|
| [Tools](tools) | `scope`, `items`, `hooks`, `cron` | Uniget tools, ownership, install hooks, and managed upgrade cron |
| [APTPackages](apt-packages) | `packages`, `hooks` | System APT packages and install hooks |
| [Shell](shell) | `fzf`, `zoxide`, `tryDirectory`, `reposDirectory` | Bash integrations and `cdr` |
| [Prompt](prompt) | `type`, `config` | Starship and its TOML configuration |
| [Kubernetes](kubernetes) | `kubeconfigDirectory`, `kuberc`, `editor`, `completion`, `sofkaConfig` | Kubectl environment, completions, and Sofka views |
| [Aliases](aliases) | Alias-to-command mapping | Managed Bash aliases |
| [Vault](vault) | `encryptedDir`, `mountDir`, `unlockOnShellInit`, `passage` | gocryptfs, Passage, recipient policies, and optional shell integration |

At most one resource of each kind is supported, except `Aliases`: multiple named `Aliases` resources are merged. Duplicate kind/name resources and duplicate aliases fail validation. The `metadata.name` identifies a resource; it does not change tool, package, or shell behavior.

## Two execution paths

`plan` and `apply` reconcile **Tools, APTPackages, and the Tools cron**. `apply` does not install shell settings, initialize a vault, or change shell startup files.

`Shell`, `Prompt`, `Kubernetes`, `Aliases`, and Vault shell options take effect when you evaluate the generated setup:

```bash
eval "$(/absolute/path/to/wok --config /absolute/path/to/config shell init bash)"
```

Add that line to `~/.bashrc` to load it in new Bash sessions. Re-evaluate it after changing the resources. WOK prints the script; it never edits `.bashrc` for you.

## Ownership and state

WOK stores tool and APT ownership in `$XDG_STATE_HOME/system-setup/<configuration-id>.json`, normally below `~/.local/state/system-setup/`. The ID derives from the absolute configuration directory. Back up this state with the configuration and preserve the association when moving it.

- Existing declared tools and packages are adopted.
- Removing an adopted tool declaration uninstalls that tool on the next apply.
- Removing an APT declaration only forgets ownership; WOK never removes the package.
- Undeclared, never-adopted tools are not removed.
- WOK uses `sudo -n` for system operations. Authenticate first with `sudo -v`; run WOK as your normal user, not `sudo wok`.

See [Tools](tools) for scope restrictions and [APT packages](apt-packages) for package-specific behavior.
