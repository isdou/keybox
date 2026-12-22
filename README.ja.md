<div align="center">

<img src="assets/icon.png" width="108" alt="Keybox" />

# Keybox

**macOS メニューバー常駐・LLM APIキー残高監視 & SSHサーバー管理ツール（ローカル暗号化・Apple公証済み）**

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![Website](https://img.shields.io/badge/公式サイト-keybox.isdou.app-18181b)](https://keybox.isdou.app/ja/)
[![Release](https://img.shields.io/github/v/release/isdou/keybox?label=最新版&color=18181b)](https://github.com/isdou/keybox/releases/latest)

</div>

---

## 主な機能

- **グローバル `⌥K` クイック検索**：エディタやブラウザ上のどこからでも APIキーと SSHサーバーを横断検索して即コピー。
- **マルチプロバイダー残高監視**：DeepSeek、OpenRouter、Volcengine Ark、SiliconFlow、Moonshot、互換リレーの残高を自動監視し、残高低下時に macOS 通知。Gemini / OpenAI / Claude / Zhipu GLM の疎通確認と手動予算にも対応。
- **SSH サーバー管理**：ホスト・パスワード・秘密鍵・ProxyJump を一括暗号化保管し、ワンクリックで Terminal 接続（パスワード自動コピー）。
- **ユーザー許可制ローカル自動スキャン**：許可した範囲のみ（シェル設定、`~/.claude`、`~/.codex`、`~/.gemini`、`~/.ssh/config`、指定 `.env`）を読み取り専用でスキャン。
- **ワンクリック・プライバシーぼかし（`⌘⇧H`）**：画面共有やスクリーンショット用に名前・残高・キー・IP を瞬時にぼかし処理。
- **100% ローカル AES-256-GCM 暗号化**：クラウド送信なし・テレメトリなし。

## インストール（Apple Silicon & Intel 対応）

公式サイト **[keybox.isdou.app/ja/](https://keybox.isdou.app/ja/)** または Homebrew から導入できます：

```bash
brew install --cask isdou/tap/keybox
```
