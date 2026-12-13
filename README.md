<p align="center">
  <a href="https://anclav.sh"><img src=".github/banner.png" alt="anclav" width="100%" /></a>
</p>

<p align="center">
  <strong>Private Linux microVMs for AI coding agents on Apple Silicon macOS.</strong><br />
  Fail-closed networking, RAM-only API keys, and 3 built-in presets on one Rust microVM core.
</p>

<p align="center">
  <a href="https://github.com/anclav-dev/anclav">Repository</a> · <a href="https://anclav.sh">Website</a> · <a href="https://anclav.sh/privacy/">Private Browser</a> · <a href="https://docs.anclav.sh">Docs</a> · <a href="https://github.com/anclav-dev/anclav/releases">Releases</a>
</p>

```bash
# Desktop app + CLI (macOS Apple Silicon)
brew install --cask anclav --no-quarantine
# CLI + microVM engine only
brew install anclav
```

macOS 15+ (Apple Silicon) today · Linux x86_64 & arm64 (.deb, .rpm, AUR, AppImage via KVM) coming next.

### 3 built-in presets on one core

- **AI Agent** ([anclav-dev/anclav](https://github.com/anclav-dev/anclav), [anclav.sh](https://anclav.sh)): Isolated Debian 13 microVMs for 15 editors and AI managers with `0 B` host keys on disk, BLAKE3 sync review, and fail-closed exits.
- **Private Browser** ([anclav.sh/privacy/](https://anclav.sh/privacy/)): Open-source Camoufox inside its own microVM with `MIDR_EL1` device identity, per-profile WireGuard/SOCKS5/HTTP/Tor exits, and Local Vault + TOTP.
- **Clean Linux** ([anclav.sh/privacy/](https://anclav.sh/privacy/)): Minimal `~0.5 s` Debian 13 microVM offline by default (`--exit none`) with zero browser and zero AI tools.
