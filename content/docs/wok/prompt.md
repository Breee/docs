---
title: Prompt
weight: 6
description: Initialize Starship and select its TOML configuration file from YAML.
---

A `Prompt` resource initializes [Starship](https://starship.rs/) in Bash and optionally selects a TOML configuration file. WOK does not generate or overwrite that file.

```yaml
apiVersion: config.wachter.sh/v1alpha1
kind: Prompt
metadata:
  name: prompt
spec:
  type: starship
  config: starship.toml
```

| Field | Type | Default | Exact effect |
|---|---|---|---|
| `type` | `starship` or empty | Empty | `starship` evaluates `starship init bash` when the executable is available. Empty selects no prompt implementation. Any other value fails validation. |
| `config` | Path | Empty | Exports `STARSHIP_CONFIG` when the file exists. Relative paths resolve beside the `Prompt` YAML file. Absolute and `~/` paths are supported. |

`config` can be set without `type` to select the file for a separately initialized Starship prompt. A missing executable or file produces a diagnostic, not an automatic installation or generated configuration. TOML edits affect subsequent prompts; reload [shell initialization](shell) after changing the YAML path.

```mermaid
flowchart TD
    Prompt["Prompt resource"] --> Type{"type: starship?"}
    Type -->|Yes| Binary{"starship installed?"}
    Binary -->|Yes| Init["Evaluate starship init bash"]
    Binary -->|No| Warn["Print diagnostic"]
    Prompt --> Config{"config set?"}
    Config -->|Yes| Resolve["Resolve beside prompt.yaml or expand ~"]
    Resolve --> Exists{"TOML file exists?"}
    Exists -->|Yes| Export["Export STARSHIP_CONFIG"]
    Exists -->|No| Warn
    Config -->|No| Default["Keep Starship's normal lookup"]
```
