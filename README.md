# Public Release Repository Template (`epicpanel-releases`)

This directory documents the layout expected inside the public `girivardhangv/epicpanel-releases` GitHub repository.
The private `EpicPanel` repository NEVER pushes source code, private signing keys, or CI secrets here — only signed public release metadata, bootstrap scripts, allowlisted redirect maps, and immutable GitHub Release binaries.

## Directory Layout in `epicpanel-releases`

```text
epicpanel-releases/
├── .nojekyll
├── keys.json                         # Public Ed25519 release-keys.json
├── keys.json.sig                     # Detached Ed25519 signature
├── get/                              # Published via GitHub Pages / Cloudflare Pages to get.epicutils.app
│   ├── .nojekyll
│   ├── install.sh                    # https://get.epicutils.app/install.sh
│   ├── agent.sh                      # https://get.epicutils.app/agent.sh
│   └── uninstall.sh                  # https://get.epicutils.app/uninstall.sh
├── updates/                          # Published via GitHub Pages / Cloudflare Pages to updates.epicutils.app
│   ├── .nojekyll
│   ├── keys.json{,.sig}
│   ├── stable/
│   │   ├── panel.json{,.sig}
│   │   ├── agent.json{,.sig}
│   │   └── runtimes.json{,.sig}
│   ├── beta/
│   │   ├── panel.json{,.sig}
│   │   ├── agent.json{,.sig}
│   │   └── runtimes.json{,.sig}
│   └── dev/
│       ├── panel.json{,.sig}
│       ├── agent.json{,.sig}
│       └── runtimes.json{,.sig}
└── downloads/
    └── redirects.json                # Allowlist map consumed by downloads.epicutils.app Cloudflare Worker
```

## Immutable GitHub Release Tags

- Control Plane releases: `v1.0.0` (assets: `epicpanel-v1.0.0-linux-amd64.tar.gz`, `epicpanel-v1.0.0-linux-arm64.tar.gz`, `SHA256SUMS`, `SHA256SUMS.sig`, `panel.json`, `panel.json.sig`)
- Node Agent releases (independent versioning): `agent-v1.0.0` (assets: `epicpanel-agent-v1.0.0-linux-amd64`, `epicpanel-agent-v1.0.0-linux-arm64`, `SHA256SUMS`, `SHA256SUMS.sig`, `agent.json`, `agent.json.sig`)
- PHP Runtime releases: `php-8.4-8.4.15-YYYYMMDD.N` (assets: `php-8.4.15-linux-x86_64-glibc234.tar.zst`, `php-8.4.15-linux-aarch64-glibc234.tar.zst`, manifests, SPDX SBOMs)

## Hosting Custom Domains

See `docs/DNS_AND_ENDPOINTS.md` for full DNS (`CNAME` / Worker route), HTTPS TLS enforcement, and GitHub Pages vs Cloudflare Pages multi-subdomain setup instructions.
