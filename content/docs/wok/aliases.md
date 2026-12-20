---
title: Aliases
weight: 8
description: Declare managed Bash aliases across one or more Aliases resources.
---

An `Aliases` resource maps alias names directly to command strings. Unlike the other kinds, multiple `Aliases` resources are merged, so you can organize them by topic.

```yaml
apiVersion: config.wachter.sh/v1alpha1
kind: Aliases
metadata:
  name: git
spec:
  gs: git status
  ga: git add
  gp: git push
---
apiVersion: config.wachter.sh/v1alpha1
kind: Aliases
metadata:
  name: kubernetes
spec:
  k: kubectl
  kevents: "kubectl get events --sort-by='.metadata.creationTimestamp'"
```

## Spec mapping

Every key below `spec` is an alias name; every value is the command passed to Bash's `alias` builtin. There are no additional fields.

- Names start with an alphanumeric or underscore and may then contain alphanumerics, `_`, and `-`.
- Commands must be nonempty, single-line strings without NUL bytes.
- An alias name may occur only once across all resources.
- Quote YAML values when necessary to preserve shell quotes and special characters. WOK quotes the complete command when emitting the alias.

The example above produces behavior equivalent to `alias gs='git status'`, not a shell function. Arguments are handled by normal Bash alias expansion.

```mermaid
flowchart LR
    Git["Aliases/git"] --> Merge["Merge and validate"]
    Shell["Aliases/shell"] --> Merge
    Kube["Aliases/kubernetes"] --> Merge
    Merge --> Unique{"Duplicate name?"}
    Unique -->|Yes| Error["Validation error"]
    Unique -->|No| Generate["Quote and emit Bash aliases"]
    Generate --> Track["Track managed names"]
    Track --> Reload["Next init removes stale managed aliases"]
```

Reload [shell initialization](shell) after editing aliases. WOK removes aliases tracked from its previous initialization before applying the new set; it does not edit `.bashrc` or remove unrelated aliases.

When the Passage [Vault shell integration](vault#passage-shell-integration) is enabled, managed `pass` and `passage` wrappers replace direct commands. A declared `p: passage` alias consequently follows the mount-checked wrapper too.
