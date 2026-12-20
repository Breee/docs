---
aliases:
  - /wok/vault/
title: Vault
weight: 9
description: Configure gocryptfs, Passage, recipient policies, and YubiKey-backed secret protection.
---

A `Vault` resource integrates an existing or newly initialized gocryptfs vault with Passage and age. It is optional; omit it if you only need workstation and shell management. WOK never automatically exports secret environment variables, and `wok apply` never initializes, unlocks, or deletes a vault.

```yaml
apiVersion: config.wachter.sh/v1alpha1
kind: Vault
metadata:
  name: secrets
spec:
  encryptedDir: ~/.wok-vault-enc
  mountDir: ~/.wok-vault
  unlockOnShellInit: false
  passage:
    shellIntegration: true
    recipients:
      ".":
        - age1exampleReplaceWithYourRecipient
    yubikeyRecipients: []
```

Start with the repository's `examples/vault.yaml`. Keep private identities, passwords, tokens, and decrypted files out of Git.

## Fields

| Field | Type | Default | Exact effect |
|---|---|---|---|
| `encryptedDir` | Absolute or `~/` path | Required | Directory containing gocryptfs encrypted data and `gocryptfs.conf`. |
| `mountDir` | Absolute or `~/` path | Required | Empty mount directory where decrypted files appear. |
| `unlockOnShellInit` | Boolean | `false` | Interactive terminals run `vault ensure`; an unlocked vault is reused, a locked vault prompts for its gocryptfs password. |
| `passage` | Object | Absent | Enables Passage policy and optional managed shell integration. |
| `passage.shellIntegration` | Boolean | `false` | Routes `pass` and `passage` through WOK's mount-checked wrapper in generated Bash setup. |
| `passage.recipients` | Map of collection path to recipient lists | `{}` | Declares `.age-recipients` policy files for future writes in the corresponding Passage collections. |
| `passage.yubikeyRecipients` | String list | `[]` | Declares hybrid post-quantum YubiKey recipients; each must have the `age1tagpq1` prefix. |

The encrypted and mount paths must be distinct and non-overlapping, including after resolving existing symlinks. A collection named `"."` targets the store root; other collection names must be clean relative paths without symlinks. Each configured collection needs at least one valid recipient.

```mermaid
flowchart TD
    Encrypted["encryptedDir: encrypted vault"] --> Unlock["wok vault unlock"]
    Unlock --> Mount["mountDir: decrypted filesystem"]
    Mount --> Store["Passage store + identities"]
    Policies["passage.recipients"] --> Plan["vault policy plan"]
    Plan --> Apply["vault policy apply"]
    Apply --> Future["Recipient policies for future writes"]
    Store --> Wrapper["Mount-checked pass / passage wrapper"]
    Shell["unlockOnShellInit"] --> Ensure["Interactive vault ensure"]
    Ensure --> Unlock
```

## Mount lifecycle

```bash
wok --config /path/to/config vault doctor
wok --config /path/to/config vault status
wok --config /path/to/config vault unlock
wok --config /path/to/config vault list
wok --config /path/to/config vault lock
```

`vault init` interactively creates a fresh vault only in absent or empty directories. It never replaces existing data and refuses to replace an already configured default recipient. Securely save gocryptfs recovery information and back up the encrypted directory.

Unlock requires an existing `gocryptfs.conf` and refuses to cover a nonempty directory. Operations are serialized to prevent competing terminal prompts. Non-interactive shells never trigger automatic unlock. A mount check establishes the filesystem type, not the encrypted source of a pre-existing mount; verify that source independently.

## Passage shell integration

With `passage.shellIntegration: true`, reload [shell initialization](shell). The managed `pass`, `passage`, and declared `p: passage` alias use the unlocked vault's `store` and `identities` paths:

```bash
passage insert service
passage show service
p ls
```

The wrapper requires an unlocked mount, pins the installed age executable, and removes inherited recipient overrides that could bypass collection policies. It prevents accidental overwrites and encryption-changing commands (`edit`, `generate`, `mv`, `cp`, and `init`). Ordinary inserts, showing, listing, and removal remain Passage operations. Direct executables outside this integration retain their own environment and default paths.

Use `wok vault passage insert service` when shell integration is not loaded. Passage must already be installed; WOK does not install it on demand.

## Recipient policies

`wok vault policy plan` previews `.age-recipients` files; `apply` creates missing policies for future writes. It never re-encrypts existing entries. A differing existing policy or a collection that already contains encrypted entries requires explicit migration rather than automatic replacement.

## YubiKeys

Register an already provisioned device before selecting hardware protection for a new entry:

```bash
wok vault yubikey add
wok vault insert admin --yubikey
passage show admin
```

Registration verifies that the imported identity matches its recipient by decrypting a random challenge. It does not provision a device, overwrite an identity, or prove a particular PIN/touch policy. Use `--slot` or `--serial` when multiple devices are available. Hardware insert refuses existing names.

New encryption enforces age's post-quantum requirement. Legacy decryption remains possible, but it cannot enable new legacy encryption. Hybrid YubiKey post-quantum protection is not native post-quantum hardware: a quantum attacker with the device and PIN could bypass touch to extract the post-quantum component.

{{% callout type="warning" %}}
Registration and automated tests do not prove every physical key can decrypt an entry. Verify each key using a disposable secret and your own PIN/touch. Never share recovery information, identity contents, or real secrets in issues or logs.
{{% /callout %}}

## Read-only diagnostics

`wok vault doctor` checks executables, gocryptfs configuration, mount state, and declared policies. With an unlocked mount it checks store metadata and identity-file permissions, never identity contents. Device presence, PIN/touch configuration, recipient validity, and actual decryption are not fully proven by doctor.
