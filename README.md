<h1 align="center">EpicPanel</h1>

<p align="center">
  A self-hosted control panel for managing Linux hosting.
</p>

<p align="center">
  <a href="https://github.com/girivardhangv/epicpanel-releases/releases/latest">Latest release</a>
  · <a href="https://get.epicutils.app/get/install.sh">Installer</a>
  · <a href="https://github.com/girivardhangv/epicpanel-releases/issues">Get help</a>
</p>

EpicPanel brings common hosting work—servers, websites, domains, certificates, databases, and backups—into one place. You run it on infrastructure you control and choose which Linux servers to manage.

## Install EpicPanel

### Before you begin

- Use a supported Linux server with administrator access. The current installer supports Ubuntu 22.04 or newer, Debian 12 or newer, and Rocky Linux or AlmaLinux 9 or newer. Check the latest release notes before installing.
- For a public HTTPS address, choose a domain you control and point its DNS **A** record to the server. Add an **AAAA** record only if the server is reachable over IPv6.
- Allow inbound TCP ports **80** and **443** through your server and cloud firewalls when using a public domain and Let's Encrypt.

### Install the control panel

Replace `panel.example.com` with your own public DNS name, then run the official installer on the control panel server:

```sh
curl -fsSL https://get.epicutils.app/get/install.sh | sudo bash -s -- \
  --domain panel.example.com \
  --letsencrypt
```

When the installer finishes, open the HTTPS address and complete the browser setup using the one-time setup code shown during installation. Treat that code like a password. Do not post it in an issue, screenshot, or support message.

If you do not have public DNS ready, install without `--letsencrypt`. You can configure trusted HTTPS after your domain points to the server and port 80 is reachable.

### Add a Linux server

In EpicPanel, open **Servers** and choose **Add server**. Follow the instructions shown in the panel on the Linux server you want to manage. Registration codes are private and expire; create a new one in the panel if needed. Never share the generated command or code publicly.

## Common problems

| Problem | What to check |
| --- | --- |
| Installer cannot download a release | Confirm the server has internet access over HTTPS, its clock is correct, and you are using the official installer URL above. Retry later if the release service is temporarily unavailable. |
| Installer reports an unsupported system or a preflight issue | Check the supported Linux versions above, available disk space, and the specific issue named by the installer. If a port is already in use, identify the service before changing or stopping it. |
| The panel does not open | Confirm the domain points to the correct server, inbound HTTPS is allowed, and the address uses `https://`. |
| Let's Encrypt cannot issue a certificate | Check the domain's public DNS **A** and **AAAA** records. For HTTP validation, inbound port **80** must reach the same server. Correct DNS or firewall settings, allow time for DNS changes to propagate, then retry. |
| Browser setup code has expired | Generate a fresh one-time setup code on the control panel server using the documented setup recovery command, then complete setup in the browser. Keep the new code private. |
| A server stays disconnected | Confirm that the managed server can reach the panel over HTTPS. Create a fresh registration code in **Servers** and repeat the panel-provided connection steps. |

## Report an issue safely

When asking for help, include the EpicPanel version, Linux distribution and version, the exact error text, and the step that failed. Remove setup codes, registration codes, passwords, private keys, IP addresses, customer information, and other private details from logs and screenshots.

If you are unsure whether a log is safe to share, remove it and describe the error in your own words instead.

## Downloads

- [Browse all releases](https://github.com/girivardhangv/epicpanel-releases/releases)
- [Download the current installer](https://get.epicutils.app/get/install.sh)
- [Open an issue](https://github.com/girivardhangv/epicpanel-releases/issues)
