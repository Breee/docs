---
aliases:
  - /wok/vault/
title: Vault and YubiKeys
weight: 3
---

WOK can integrate an existing gocryptfs vault with Passage and age. This feature is optional; omit the `Vault` resource if you only need workstation and shell management.

## Configure safely

Start with the repository's `examples/vault.yaml`, copy it into your private configuration as `vault.yaml`, and review its encrypted and mount directories. The paths must be distinct and non-overlapping. Keep identities, passwords, tokens, and decrypted files out of Git.

```bash
wok --config /path/to/config vault doctor
wok --config /path/to/config vault unlock
wok --config /path/to/config vault list
wok --config /path/to/config vault lock
```

`vault init` interactively creates a fresh vault only in absent or empty directories. It never replaces existing data. Securely save gocryptfs recovery information and back up the encrypted directory. A mount check establishes the filesystem type, not the encrypted source of a pre-existing mount; verify that source independently.

## Passage

With shell integration enabled, the managed `pass`, `passage`, and `p` commands use the unlocked vault's store and identities. No secret environment variables are automatically exported.

```bash
passage insert service
passage show service
p ls
```

The wrapper prevents accidental overwrites and commands that could silently change encryption. Direct Passage executables outside this integration retain their own behavior and default paths.

## YubiKeys

Register an already provisioned device before selecting hardware protection for a new entry:

```bash
wok vault yubikey add
wok vault insert admin --yubikey
passage show admin
```

Registration verifies that the imported identity matches the recipient by decrypting a random challenge. It does not provision a device, overwrite an identity, or prove a particular PIN/touch policy. Use `--slot` or `--serial` when multiple devices are available. New encryption requires age's post-quantum protections; the installed age and YubiKey plugin must support them.

{{% callout type="warning" %}}
Registration and automated tests do not prove every physical key can decrypt an entry. Verify each key using a disposable secret and your own PIN/touch. Never share recovery information, identity contents, or real secrets in issues or logs.
{{% /callout %}}
