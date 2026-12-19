---
aliases:
  - /wok/getting-started/
title: Get started
weight: 1
---

## Install

WOK supports Linux. Tool reconciliation requires [Uniget](https://docs.uniget.dev/) and `crontab`. Download `wok_VERSION_linux_amd64.tar.gz` or `wok_VERSION_linux_arm64.tar.gz` and `SHA256SUMS` from the [latest release](https://github.com/Breee/wok/releases/latest), then run:

```bash
grep "wok_VERSION_linux_amd64.tar.gz" SHA256SUMS | sha256sum -c -
tar -xzf wok_VERSION_linux_amd64.tar.gz
sudo install -m 0755 wok /usr/local/bin/wok
wok --version
```

Replace `VERSION` and the architecture consistently. The archive includes example `config/` resources. Copy them to a writable directory and customize them; they are not your machine's configuration automatically.

For a source build, use Go 1.26 or newer:

```bash
git clone https://github.com/Breee/wok.git
cd wok
make build
./wok --config ./config validate
sudo -v
./wok --config ./config plan
```

## Reconcile tools

The bundled `Tools` resource uses system scope. WOK compares declarations with Uniget's **installed** versions, not available versions. `apply` installs missing tools and adopts existing ones; it never silently updates to the latest version.

```bash
wok --config /path/to/config plan
wok --config /path/to/config apply
```

Authenticate with `sudo -v` before system-scope operations. WOK invokes non-interactive sudo; an authentication failure is an error, not an empty inventory. Run WOK as your normal user.

{{% callout type="warning" %}}
Review every plan and install hook before applying. WOK can install or remove managed tools, modify the scoped crontab, and run privileged hook commands.
{{% /callout %}}

## Initialize your shell

Add absolute paths to `~/.bashrc`:

```bash
eval "$(/absolute/path/to/wok --config /absolute/path/to/config shell init bash)"
```

The generated setup enables only the declared aliases, prompt, navigation, Kubernetes integration, and optional vault integration. Re-evaluate it after changing shell resources. Do not load overlapping legacy shell configuration unless that behavior is intentional.

Use `wok status` for a summary or `wok tui` to browse configured resources.
