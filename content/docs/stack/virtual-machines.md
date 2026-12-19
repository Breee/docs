---
aliases:
  - /stack/virtual-machines/
title: Disposable virtual machines
weight: 3
---

Stack includes KubeVirt helpers for short-lived development VMs. KVM must be available on the host and the Krew `virt` plugin must be installed.

```bash
scripts/vm create NAME
scripts/vm list
scripts/vm ssh NAME
scripts/vm console NAME
scripts/vm delete NAME
```

Defaults provide 2 CPUs and 4 GiB of memory. Use the helper's options and the source README for current image and access configuration.

{{% callout type="warning" %}}
VM disks and generated SSH keys are ephemeral. These machines are for experiments, not persistent workloads or the only copy of your work.
{{% /callout %}}

Before deleting a VM, copy anything you need elsewhere. Keep cluster changes in the GitOps source rather than treating a temporary VM as platform state.
