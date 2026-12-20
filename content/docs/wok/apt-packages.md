---
title: APT packages
weight: 4
description: Declare system APT packages without allowing WOK to remove packages or update every package.
---

An `APTPackages` resource declares system package names. WOK inspects installed packages with `dpkg-query`, then uses `apt-get install` for missing packages. System package operations require `sudo -v` first.

```yaml
apiVersion: config.wachter.sh/v1alpha1
kind: APTPackages
metadata:
  name: system
spec:
  packages: [nano, tree, vim]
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
| `packages` | String list | `[]` | Unique APT package names using the same name syntax as `Tools.items`. |
| `hooks` | Map keyed by declared package name | `{}` | Ordered `beforeInstall` and `afterInstall` Bash command lists. |

APT hooks always run with system scope. Their command, failure, and recovery behavior matches [tool install hooks](tools#install-hooks). A hook cannot reference an undeclared package.

```mermaid
flowchart TD
    Packages["spec.packages"] --> Inventory["Read dpkg inventory"]
    Inventory --> Decision{"Package state"}
    Decision -->|Missing| Hooks["beforeInstall → apt-get install → afterInstall"]
    Decision -->|Installed and unmanaged| Adopt["Record ownership"]
    Decision -->|Installed and managed| Keep["No change"]
    Removed["Declaration removed"] --> Forget["Forget ownership only"]
    Forget --> Installed["Package remains installed"]
```

## Deliberate limits

- WOK uses the existing APT indexes; it does **not** run `apt-get update` for ordinary package reconciliation.
- It does not upgrade every package or remove dependencies.
- Removing a declaration never uninstalls the package. Remove it manually with `apt` if wanted.
- Removing an entire `APTPackages` resource likewise forgets managed package declarations on apply.
- Hooks may contain explicit privileged commands such as `apt-get update`; those are your code, not implicit WOK behavior.
