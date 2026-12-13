<p align="center">
  <a href="https://anclav.sh">
    <img src=".github/banner.png" alt="anclav: A private Linux machine for every task." width="100%" />
  </a>
</p>

<h3 align="center">anclav</h3>

<p align="center">
  A private Linux microVM environment for every task.<br />
  Clean Debian 13 arm64 machines by default, extended with 3 optional modules.
</p>

<p align="center">
  <a href="https://anclav.sh">Website</a> ·
  <a href="https://docs.anclav.sh">Documentation</a> ·
  <a href="https://github.com/anclav-dev/anclav">Repository</a> ·
  <a href="https://github.com/anclav-dev/anclav/discussions">Discussions</a> ·
  <a href="https://anclav.sh/download/">Download</a>
</p>

---

### Repository

Everything lives in one unified repository: **[anclav-dev/anclav](https://github.com/anclav-dev/anclav)**.

| Distribution | Included | License |
| :--- | :--- | :--- |
| **anclav CLI** | Terminal and scripts: minimal Rust microVM engine and `anclav` CLI (~0.5 s cold boot, 16 KiB live RAM reclaim, fail-closed networking, vsock SSH, BLAKE3 sync). | `AGPL-3.0` + Commercial |
| **anclav Desktop** | Native macOS app + CLI: full GUI, redacted passive TLS request journal, and 3 optional per-profile modules. | `AGPL-3.0` + Commercial |

### Install (macOS 15+, Apple Silicon)

```bash
# Full desktop app + CLI (current builds are not Apple-notarized yet)
brew install --cask anclav --no-quarantine

# CLI + microVM engine only
brew install anclav
```

### Quickstart

```bash
anclav new dev
anclav set dev --exit socks5://user@proxy.example:1080
anclav start dev
anclav probe dev
anclav ssh dev
```

To stop running VMs and remove local state cleanly, run `anclav uninstall`.

### Core architecture

- **Fast and lightweight:** ~0.5 s cold boot, 16 KiB live RAM reclaim, sparse auto-trim disk, and automatic sleep for idle environments.
- **Fail-closed network per VM:** WireGuard, SOCKS5, HTTP, system, or fully offline (`--exit none` default) exits with LAN and IPv6 blocked by default. If a tunnel drops, traffic stops with zero fallback to the host IP.
- **Local vsock SSH:** Private Unix domain socket SSH (`anclav ssh`) with optional `~/.ssh/config` integration for Orca, herdr, T3 Code, VS Code, or any terminal client, plus two-way BLAKE3 project sync.
- **3 optional modules:**
  - **AI agents & providers:** Claude Code, Codex, OpenCode, Cursor, Copilot, Kimi, and custom APIs with RAM-only vault keys (`0 B` on guest disk) and a redacted TLS request journal.
  - **Anti-detect browser:** Isolated per-VM browser with consistent macOS, Linux, or Windows personas, separate cookies, and dedicated exit IPs.
  - **Spoofed device identity:** Separate CPU model (`ARM Neoverse-N1` baseline plus selectable ARM64 models), hostname, MAC address, and hardware UUIDs per VM with host hardware hidden.
