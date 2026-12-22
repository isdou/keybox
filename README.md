<div align="center">

<img src="assets/icon.png" width="108" alt="Keybox" />

# Keybox

**Local-first macOS menu bar vault for LLM API keys, live multi-provider balances, and SSH servers.**

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![Website](https://img.shields.io/badge/Website-keybox.isdou.app-18181b)](https://keybox.isdou.app/)
[![Download](https://img.shields.io/github/v/release/isdou/keybox?label=Latest%20Release&color=18181b)](https://github.com/isdou/keybox/releases/latest)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-18181b)
![Notarized](https://img.shields.io/badge/Apple-Developer%20ID%20Notarized-18181b)

</div>

---

## Why Keybox?

If you work with multiple LLM APIs and Linux servers on macOS, you run into the same daily friction:

1. **API keys and server passwords are scattered everywhere** — DeepSeek, OpenRouter, Gemini, OpenAI, Claude, Volcengine Ark, plus cloud VPS SSH credentials spread across notes, `.env` files, and shell history.
2. **Context switching breaks focus** — digging up a key or SSH command every time you configure a project or log into a server.
3. **Silent out-of-credit failures** — balances are split across ten separate billing dashboards with no unified alert before credits run dry.

**Keybox** brings all of them into a quiet, local-first macOS menu bar app with zero cloud accounts and zero in-app telemetry.

---

## Core Capabilities

- **Global `⌥K` Quick Search**: Summon Keybox from any editor, browser, or terminal to search API keys and SSH servers together; press Enter to copy and automatically return focus.
- **Live Multi-Provider Balance Monitoring & Alerts**: Automatically tracks real-time balances and sends native macOS notifications when credits drop below your threshold.
- **Unified SSH Server Manager**: Store hosts, ports, passwords, private keys, and ProxyJump bastions; probe TCP + OpenSSH banner reachability and launch macOS Terminal in one click (auto-copying passwords).
- **Opt-In Local Credential Scanner**: With explicit user consent, scan shell profiles, `~/.claude`, `~/.codex`, `~/.gemini`, `~/.ssh/config`, or chosen `.env` folders with automatic deduplication.
- **One-Click Screenshot Privacy Blur (`⌘⇧H`)**: Instantly blur names, balances, keys, and server IPs in both the main window and menu bar dropdown before sharing screenshots or demos.
- **100% Local AES-256-GCM Vault**: No cloud servers, no user accounts, no in-app tracking. Supports passphrase-encrypted `.keybox` backup export & restore.

---

## Supported Platforms

- **Live Balance API**: DeepSeek, OpenRouter, Volcengine Ark (V4 Billing), SiliconFlow, Moonshot / Kimi, One-API / New-API custom relays
- **Connectivity Probe + Manual Budget**: Google Gemini, OpenAI, Anthropic Claude, Zhipu GLM
- **SSH Servers**: AWS, GCP, Alibaba Cloud, Tencent Cloud, Volcengine, VPS, Homelab / NAS (any OpenSSH Linux host)

---

## Install on macOS

Visit **[keybox.isdou.app](https://keybox.isdou.app/)** or install directly:

### Option 1: Homebrew Cask (Recommended)

```bash
brew install --cask isdou/tap/keybox
```

### Option 2: Direct Notarized Download

Download the latest Apple-notarized Universal `.dmg` (Apple Silicon & Intel) from **[GitHub Releases](https://github.com/isdou/keybox/releases/latest)** and drag **Keybox.app** into Applications.

> Official releases are signed with an Apple Developer ID certificate and notarized + stapled by Apple—no Gatekeeper workarounds needed.

---

> This repository hosts official release binaries, documentation, and issue tracking (source code is private). Questions or feature requests? Open an [Issue](https://github.com/isdou/keybox/issues).
