# Public Release Repository Template (`epicpanel-releases`)

This directory documents the layout expected inside the public `girivardhangv/epicpanel-releases` GitHub repository.
The private `EpicPanel-FPD` repository NEVER pushes source code, private signing keys, or CI secrets here — only signed public release metadata, bootstrap scripts, and immutable GitHub Release binaries.

## GitHub-Only Architecture

- **GitHub Pages custom domain:** `https://get.epicutils.app` (single Pages site serving `/get/` and `/updates/`).
- **Installer hosting:** `https://get.epicutils.app/get/{install,agent,uninstall}.sh` (raw fallback: `https://raw.githubusercontent.com/girivardhangv/epicpanel-releases/main/get/...`).
- **Update manifest hosting:** `https://get.epicutils.app/updates/{keys.json,<channel>/{panel,agent,runtimes}.json}` (raw fallback: `https://raw.githubusercontent.com/girivardhangv/epicpanel-releases/main/updates/...`).
- **Binary hosting:** Immutable GitHub Releases under `https://github.com/girivardhangv/epicpanel-releases/releases/download/<tag>/<asset>` (never committed into Git, no Git LFS, no Cloudflare dependencies).

## Directory Layout in `epicpanel-releases`

```text
epicpanel-releases/
├── .github/
│   └── workflows/
│       └── deploy-pages.yml          # Validates JSON, ShellCheck, Ed25519 signatures, and deploys GitHub Pages
├── .nojekyll
├── CNAME                             # get.epicutils.app
├── get/                              # https://get.epicutils.app/get/*
│   ├── .nojekyll
│   ├── install.sh                    # https://get.epicutils.app/get/install.sh
│   ├── agent.sh                      # https://get.epicutils.app/get/agent.sh
│   └── uninstall.sh                  # https://get.epicutils.app/get/uninstall.sh
└── updates/                          # https://get.epicutils.app/updates/*
    ├── .nojekyll
    ├── keys.json{,.sig}
    ├── stable/
    │   ├── panel.json{,.sig}
    │   ├── agent.json{,.sig}
    │   ├── runtimes.json{,.sig}
    │   └── runtimes/v1/php/...       # Signed per-target runtime JSON metadata + SPDX SBOMs (no binaries)
    ├── beta/
    │   ├── panel.json{,.sig}
    │   ├── agent.json{,.sig}
    │   └── runtimes.json{,.sig}
    └── dev/
        ├── panel.json{,.sig}
        ├── agent.json{,.sig}
        └── runtimes.json{,.sig}
```

## Immutable GitHub Release Tags

- Control Plane & unified releases: `v1.0.0` (assets: `epicpanel-v1.0.0-linux-amd64.tar.gz`, `epicpanel-v1.0.0-linux-arm64.tar.gz`, `epicpanel-agent-v1.0.0-linux-amd64`, `epicpanel-agent-v1.0.0-linux-arm64`, `SHA256SUMS`, `SHA256SUMS.sig`, `panel.json`, `panel.json.sig`, `agent.json`, `agent.json.sig`)
- Independent Node Agent releases: `agent-v1.0.0` (assets: `epicpanel-agent-v1.0.0-linux-amd64`, `epicpanel-agent-v1.0.0-linux-arm64`, `SHA256SUMS`, `SHA256SUMS.sig`, `agent.json`, `agent.json.sig`)
- PHP Runtime releases: `php-runtimes-YYYY.MM.DD-<run>` (assets: `php-<ver>-<target>.tar.zst`, `php-<ver>-<target>.sbom.spdx.json`, `php-<series>-<target>-<build>.runtime.json`, `SHA256SUMS`, `runtimes.json`, `runtimes.json.sig`)

## DNS & HTTPS Custom Domain

See `docs/DNS_AND_ENDPOINTS.md` for full Cloudflare DNS (`get` CNAME to `girivardhangv.github.io`, DNS-only proxy off, domain verification TXT) and GitHub Pages HTTPS enforcement instructions.
