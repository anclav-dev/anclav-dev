<p align="center">
  <a href="https://anclav.sh">
    <img src=".github/banner.png" alt="anclav: Private Linux workspaces for AI agents on Mac." width="100%" />
  </a>
</p>

<h3 align="center">anclav</h3>

<p align="center">
  Private Linux microVM workspaces for AI agents on Mac.<br />
  One modular core powering 3 built-in presets: AI Agent, Private Browser, and Clean Linux.
</p>

<p align="center">
  <a href="https://anclav.sh">Website</a> ·
  <a href="https://anclav.sh/privacy/">Private Browser &amp; Linux</a> ·
  <a href="https://docs.anclav.sh">Documentation</a> ·
  <a href="https://github.com/anclav-dev/anclav">Repository</a> ·
  <a href="https://anclav.sh/download/">Download</a>
</p>

---

### Repository

Everything lives in one unified repository: **[anclav-dev/anclav](https://github.com/anclav-dev/anclav)**.

| Distribution | Included | License |
| :--- | :--- | :--- |
| **anclav CLI** | Terminal and scripts: minimal Rust microVM engine and `anclav` CLI (~0.5 s cold boot, 16 KiB live RAM reclaim, fail-closed networking, vsock SSH, BLAKE3 sync). | `AGPL-3.0` + Commercial |
| **anclav Desktop** | Native macOS app + CLI: full GUI, redacted passive TLS request journal, and 3 built-in presets (`AI Agent`, `Private Browser`, `Clean Linux`). | `AGPL-3.0` + Commercial |

### Install (macOS 15+, Apple Silicon)

```bash
# Full desktop app + CLI (current builds are not Apple-notarized yet)
brew install --cask anclav --no-quarantine

# CLI + microVM engine only
brew install anclav
```

### Quickstart

```bash
anclav new dev --encrypted
anclav set dev --exit socks5://user@proxy.example:1080 --exit-pin country
anclav start dev
anclav probe dev
anclav ssh dev
```

To stop running VMs and remove local state cleanly, run `anclav uninstall`.

### Three built-in presets on one core

- **AI Agent:** Run Claude Code, Codex, Cursor, OpenCode, Kimi, Copilot, and custom APIs in isolated Debian 13 microVMs with RAM-only vault keys (`0 B` on guest disk), redacted TLS request journal, 2-way sync review, and built-in isolated browser for OAuth login.
- **Private Browser ([anclav.sh/privacy/](https://anclav.sh/privacy/)):** Open-source Camoufox inside its own Linux microVM with consistent hardware/OS identity (`MIDR_EL1`, ISO font packs, WebGL, TZ, locale), per-VM WireGuard/SOCKS5/HTTP/Tor exits, and local encrypted vault with TOTP.
- **Clean Linux ([anclav.sh/privacy/](https://anclav.sh/privacy/)):** Minimal offline Debian 13 arm64 microVM (`--exit none`) with zero browser and zero AI tools for audits, testing, and compartmentalized work.
