# Breee documentation

Central user documentation for:

- **[WOK](https://github.com/Breee/wok):** declarative workstation tools, shell integration, and hardware-protected secrets.
- **[stack](https://github.com/Breee/stack):** a local kind cluster managed through Argo CD, with SSO, local TLS, and disposable KubeVirt VMs.
- **[ai](https://github.com/Breee/ai):** OpenCode configuration, shared agents and skills, LiteLLM contexts, and local observability.

The site uses [Hugo](https://gohugo.io/) and [Hextra](https://imfing.github.io/hextra/). Pushes to `main` build and deploy through GitHub Actions to **https://breee.github.io/docs/**.

## Edit

Content lives in `content/wok`, `content/stack`, and `content/ai`. The source repositories remain authoritative for their implementation; this site explains their supported workflows and important safety boundaries.

```bash
hugo server
```

The module version is pinned in `go.mod`. Run `hugo --minify --panicOnWarning` before pushing. Do not commit generated `public/`, Hugo caches, credentials, tokens, private keys, or machine-only configuration.
