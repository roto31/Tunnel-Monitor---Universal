# Legacy releases (bash macOS)

> **Universal product releases:** [../RELEASES.md](../RELEASES.md) (uvpn tags `uvpn-v*`).

Download macOS builds from the GitHub **Releases** tab:

**https://github.com/roto31/Tunnel-Monitor---Universal/releases**

## Current Mac package: public 1.x (Latest)

GitHub **Latest** on this repo is the sanitized public Mac line (mirrors [UniFi-Tunnel-Monitor](https://github.com/roto31/UniFi-Tunnel-Monitor)). Universal core **v2.0.0** is historical and is **not** Latest.

| Tag | Package | Notes |
|-----|---------|--------|
| [tunnel-monitor-v1.7.0](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/tunnel-monitor-v1.7.0) | `Tunnel-Monitor-1.7.0.pkg` | **Current.** WAN file, route advisory, VPN speed, spoke policy card. Developer ID signed, notarized, stapled. SHA-256 `06709b9b143560db33bc10beae205411a17a991f185327d31b438ee84b903a78` |
| [tunnel-monitor-v1.5.0](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/tunnel-monitor-v1.5.0) | `Tunnel-Monitor-1.5.0.pkg` | Spoke policy-route card and **Install Checker** |
| [tunnel-monitor-v1.3.1](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/tunnel-monitor-v1.3.1) | `Tunnel-Monitor-1.3.1.pkg` | Earlier notarized public package |

Public release notes: [v1.7.0](https://github.com/roto31/UniFi-Tunnel-Monitor/blob/v1.7.0/docs/release-notes/v1.7.0.md). Same text as `legacy/Public` mirror docs.

### Install (public 1.x pkg)

1. Download `Tunnel-Monitor-1.7.0.pkg` (Latest).
2. Open the pkg and enter an administrator password.
3. Edit `/opt/tunnel-monitor/config.env` — replace every `REPLACE_WITH_*` placeholder.
4. Open **Tunnel Monitor** from Applications (menu bar).
5. Verify: `tunnel-check`, `sudo tunnel-check --check-now`, `tunnel-check --test-email`.

### Verify checksum

```bash
shasum -a 256 -c CHECKSUMS.sha256
# or:
shasum -a 256 Tunnel-Monitor-1.7.0.pkg
# expect: 06709b9b143560db33bc10beae205411a17a991f185327d31b438ee84b903a78
```

---

## Historical Universal core: v2.0.x (not Latest)

These packages ship **tunnel-monitor-core v2** and the Universal GUI. They are **not** the current Mac download.

| Tag | Package | Notes |
|-----|---------|--------|
| [v2.0.0](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/v2.0.0) | `Tunnel-Monitor-2.0.0.pkg` | First Universal v2 distribution |

### What was in Universal v2 GUI

| Feature | Description |
|---------|-------------|
| **Technical detail** | Expandable runbook per diagnosis code |
| **Suggested steps** | Numbered operator actions |
| **Stale banner** | Warns when `state.json` is older than ~12 minutes |
| **Explain / Preflight** | Terminal → `tunnel-check --explain` / `--preflight` |

Docs: [`Public/docs/v2/gui-operator-features.md`](Public/docs/v2/gui-operator-features.md)

---

## Version matrix

| Tag | Line | Role |
|-----|------|------|
| [tunnel-monitor-v1.7.0](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/tunnel-monitor-v1.7.0) | Public 1.x | **Latest** Mac pkg |
| [tunnel-monitor-v1.5.0](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/tunnel-monitor-v1.5.0) | Public 1.x | Prior public pkg |
| [v2.0.0](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/v2.0.0) | Universal core | Historical (not Latest) |

Full history: [`CHANGELOG.md`](CHANGELOG.md) / [`CHANGELOG-legacy.md`](CHANGELOG-legacy.md).

## Building from source

See [`RELEASING.md`](RELEASING.md).
