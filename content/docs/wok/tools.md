---
title: Tools
weight: 3
description: Declare Uniget tools, system or user scope, install hooks, and managed upgrade cron entries.
---

A `Tools` resource declares executables managed through [Uniget](https://docs.uniget.dev/). `plan` reads Uniget's installed inventory and compares it with your declarations and WOK's ownership state. `apply` installs missing tools, adopts existing declared tools, and removes previously managed tools that are no longer declared.

```yaml
apiVersion: config.wachter.sh/v1alpha1
kind: Tools
metadata:
  name: workstation
spec:
  scope: user
  items: [fzf, kubectl, starship]
  cron:
    enabled: true
    upgrade: "30 0 * * *"
  hooks:
    example:
      beforeInstall:
        - printf 'preparing example\n'
      afterInstall:
        - printf 'installed example\n'
```

## Fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `scope` | `user` or `system` | Required | Selects Uniget's user or system inventory and the corresponding user or root crontab. |
| `items` | String list | `[]` | Unique Uniget tool names. Names may contain letters, digits, `.`, `_`, `+`, and `-`; the first character must be alphanumeric. |
| `hooks` | Map keyed by declared tool name | `{}` | Optional ordered `beforeInstall` and `afterInstall` Bash command lists. |
| `cron.enabled` | Boolean | `false` | Whether WOK manages its marked cron block. |
| `cron.upgrade` | Five-field cron expression | Required when enabled | Runs `uniget upgrade --auto-update` for the selected scope. |
| `cron.selfUpgrade` | Five-field cron expression | Empty | Optionally runs `uniget self-upgrade`. Use only when the cron user can write the Uniget executable. |

Empty strings and ordinary five-field cron syntax are supported; seconds and `@daily`-style descriptors are not accepted. The `items` list contains names, not version pins.

```mermaid
flowchart TD
    Declared["Declared tool"] --> Installed{"In Uniget inventory?"}
    Installed -->|No| Before["Run beforeInstall hooks"]
    Before --> Install["uniget install"]
    Install --> After["Run afterInstall hooks"]
    After --> Own["Record ownership"]
    Installed -->|Yes| Managed{"Already managed?"}
    Managed -->|No| Adopt["Adopt without hooks"]
    Managed -->|Yes| Keep["Leave installed"]
    Removed["Removed from items"] --> WasManaged{"Managed by WOK?"}
    WasManaged -->|Yes| Uninstall["uniget uninstall"]
    WasManaged -->|No| Ignore["Leave alone"]
```

## Scope and sudo

With `scope: system`, WOK reads system installations and root's crontab through non-interactive sudo. Run `sudo -v` first. User scope uses your user inventory and crontab. You cannot change scope while managed tools remain; remove them first.

Uniget's cron upgrade covers **all installed tools in that scope**, including tools WOK does not manage. Disabling or removing the cron configuration removes only WOK's marked cron block on the next apply.

## Install hooks

Each hook key must match a declared item. Commands run in order using the installer's scope: system hooks run through sudo, user hooks as the user. Hooks run only for a missing item, never for adoption or later upgrades.

A failed hook stops apply without rollback. If installation succeeded but an after-install hook failed, the next apply retries only the remaining installation completion and after-install hooks. Treat hooks as privileged, idempotent code and inspect them in `plan` before applying.
