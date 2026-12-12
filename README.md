<p align="center">
  <a href="https://onclave.sh">
    <img src=".github/banner.png" alt="onclave: A private Linux machine for every task." width="100%" />
  </a>
</p>

<h3 align="center">onclave</h3>

<p align="center">
  A private Linux microVM environment for every task.<br />
  Clean Debian 13 machines by default, extended with 3 plug-in modules.
</p>

<p align="center">
  <a href="https://onclave.sh">Website</a> ·
  <a href="https://docs.onclave.sh">Documentation</a> ·
  <a href="https://github.com/onclave-dev/onclave-app/discussions">Discussions</a> ·
  <a href="https://onclave.sh/download/">Download</a>
</p>

---

### Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| **[onclave-core](https://github.com/onclave-dev/onclave-core)** | Minimal open-source microVM engine and CLI. Clean isolated Debian 13 environments (~0.5 s boot, 16 KiB live RAM reclaim, fail-closed networking, vsock SSH, BLAKE3 sync) with nothing extra. | `AGPL-3.0` |
| **[onclave-app](https://github.com/onclave-dev/onclave-app)** | Full desktop application built on `onclave-core`. Adds the native UI, redacted request journal, and 3 first-party plug-in modules: AI agents & providers, anti-detect browser, and spoofed device identity. | `AGPL-3.0` + Commercial |

### Core architecture

- **Fast and lightweight:** ~0.5 s cold boot, 16 KiB live RAM reclaim, sparse auto-trim disk, and automatic sleep for idle environments.
- **Fail-closed network per VM:** WireGuard, SOCKS5, HTTP, system, or fully offline exits with LAN and IPv6 blocked by default. If a tunnel drops, traffic stops with zero fallback to the host IP.
- **Local vsock SSH:** Automatic `~/.ssh/config` registration for Orca, herdr, T3 Code, VS Code, or any terminal client, plus two-way BLAKE3 project sync.
- **3 optional plug-in modules (`onclave-app`):**
  - **AI agents & providers:** Claude Code, Codex, OpenCode, Cursor, Copilot, Kimi, and custom APIs with RAM-only vault keys (`0 B` on guest disk) and a redacted request journal.
  - **Anti-detect browser:** Isolated per-VM browser with consistent macOS, Linux, or Windows personas, separate cookies, and dedicated exit IPs.
  - **Spoofed device identity:** Separate CPU model (`ARM Neoverse-N1`), hostname, MAC address, and hardware UUIDs per VM with real host hardware hidden.
