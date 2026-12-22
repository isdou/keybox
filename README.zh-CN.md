<div align="center">

<img src="assets/icon.png" width="108" alt="Keybox" />

# Keybox

**把散落各处的大模型 API Key 和 SSH 服务器收进一个地方，随手复制、随时看余额、一键连终端。**

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![官网](https://img.shields.io/badge/官方网站-keybox.isdou.app-18181b)](https://keybox.isdou.app/zh/)
[![下载最新版](https://img.shields.io/github/v/release/isdou/keybox?label=下载最新版&color=18181b)](https://github.com/isdou/keybox/releases/latest)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-18181b)
![Notarized](https://img.shields.io/badge/Apple-Developer%20ID%20Notarized-18181b)

</div>

---

## 核心功能

- **全局 `⌥K` 悬浮快搜**：在任意软件中呼出，同时搜 API Key 与 SSH 服务器，回车复制并自动切回原窗口。
- **多厂实时余额监控与低额预警**：DeepSeek、OpenRouter、火山方舟、硅基流动、Moonshot、中转站自动查余额，低余额发 macOS 通知；Gemini / OpenAI / Claude / 智谱支持连通性测活与手动预算。
- **SSH 服务器统一管理**：记录 IP、端口、用户名、密码、私钥与跳板机，一键测延迟并在 macOS 终端发起连接（自动复制密码）。
- **经你授权的本机一键扫描**：仅在勾选同意的范围内扫描环境变量、Shell 配置、Claude/Codex/Gemini 配置、`~/.ssh/config` 或指定 `.env` 目录，去重导入。
- **一键隐私打码（`⌘⇧H`）**：主窗口和菜单栏下拉框一键毛玻璃模糊敏感信息，截图分享不怕泄密。
- **100% 本地 AES-256-GCM 加密**：无账号、不上云、App 本体零埋点，支持 `.keybox` 加密备份迁移。

## 安装方式（macOS 11+，Apple Silicon & Intel 通用版）

访问 **[keybox.isdou.app/zh/](https://keybox.isdou.app/zh/)**，或终端一行安装：

```bash
brew install --cask isdou/tap/keybox
```

也可前往 **[Releases 页面](https://github.com/isdou/keybox/releases/latest)** 直接下载已通过 Apple 官方公证的 `.dmg` 安装包，拖入「应用程序」即可双击打开。
