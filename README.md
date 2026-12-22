<div align="center">

<img src="assets/icon.png" width="112" alt="Keybox" />

# Keybox

**把散落各处的大模型 API Key 和 SSH 服务器收进一个地方，随手复制、随时看余额、一键连终端。**

[![Website](https://img.shields.io/badge/官方网站-Keybox-18181b)](https://isdou.github.io/keybox/)
[![Download](https://img.shields.io/github/v/release/isdou/keybox?label=下载最新版&color=18181b)](https://github.com/isdou/keybox/releases/latest)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-18181b)
![Notarized](https://img.shields.io/badge/Apple-Developer%20ID%20Notarized-18181b)

</div>

---

## 为什么做这个工具？

平时申请的大模型账号和云端服务器一多，大概率都会遇到这几个烦心事：

1. **Key 和服务器密码又长又杂，根本记不住**  
   DeepSeek、Gemini、火山方舟、OpenRouter、OpenAI、Claude 的密钥，加上阿里云、腾讯云、VPS 的 IP、端口、登录密码和私钥，散落在备忘录、终端配置和聊天记录里，既乱又不安全。
2. **用的时候到处翻，特别打断思路**  
   写代码、配环境或要连服务器时，每次都要先切窗口、翻笔记、找命令，再复制粘贴回来。
3. **不知道还剩多少钱，跑着跑着突然欠费报错**  
   充值分散在十来个官网后台，不逐个登录根本不知道哪家快见底了。

**Keybox**（原名 LLM Vault）就是专门解决这些事的 macOS 轻量小工具——不改你电脑里任何其他软件的配置，只把「收凭证、找凭证、看余额、连终端」做到最顺手。

---

## 它能帮你做什么

- **一键扫描电脑里已有的 Key 和服务器（需你明确授权）**  
  不用一条条手动重录。经你勾选同意后，可自动发现环境变量、Shell 配置、常见 AI 工具配置、SSH 配置、终端历史以及你指定项目目录里的 API Key 和服务器，自动去重后让你自由勾选导入。
- **安全收好每一把 Key 和服务器密码**  
  所有 API Key、SSH 密码与私钥只加密保存在你自己的电脑本地，不上传任何服务器；平时自动打码隐藏，支持导出和恢复加密备份，换电脑也能一键迁移。
- **一键隐私打码模式（`⌘ + ⇧ + H`）**  
  主窗口与顶部菜单栏下拉面板均支持一键模糊隐藏名称、余额、IP 与密钥，截图分享或屏幕演示时不怕泄密。
- **把 SSH 服务器像 API Key 一样管起来**  
  统一记录服务器名称、IP/域名、端口、用户名、密码、私钥和跳板机；支持一键测通断和延迟，点击即可自动复制密码并直接在 macOS 终端发起连接。
- **任意软件里 `⌥ + K` 秒搜秒贴**  
  不用切窗口、不用找图标。按下 `⌥ + K` 呼出悬浮快搜框，同时搜 API Key 和服务器：选中 Key 回车直接复制并切回原窗口；选中服务器回车复制连接命令、`⌘ + ↵` 直接打开终端连上去。
- **顶部菜单栏常驻，随时随手取用**  
  关闭主窗口后自动在顶部菜单栏留一个极简小图标，点开就能切「API 密钥 / SSH 服务器」，不抢占当前工作窗口焦点，一键复制 Key、整块导出 `.env`、直达官方充值页或打开终端。
- **余额快见底时提前提醒**  
  给每个账号设好预警线，后台定时自动检查；低于阈值时自动发 macOS 系统通知提醒你去充值。

---

## 支持的平台

- **大模型自动查余额**：DeepSeek、OpenRouter、硅基流动（SiliconFlow）、Moonshot / Kimi、火山引擎（配置只读账单凭证后可查真实余额）、各类兼容中转站
- **大模型测活 + 手动预算管理**：Google Gemini、OpenAI、Anthropic Claude、智谱 GLM
- **SSH 服务器**：阿里云、腾讯云、火山引擎、AWS、Google Cloud、海外 VPS、内网 / NAS 等所有 Linux 服务器

---

## 下载与安装

访问 [**Keybox 官方网站**](https://isdou.github.io/keybox/)，或使用以下任意方式安装（**Universal 通用版，Apple Silicon 与 Intel Mac 均可使用**）：

### 方式一：Homebrew 一行安装（推荐）

```bash
brew install --cask isdou/tap/keybox
```

### 方式二：直接下载官方公证安装包

前往 [**Releases 页面**](https://github.com/isdou/keybox/releases/latest) 下载最新版本：

1. 下载 `Keybox-v1.2.2-macos-universal.dmg`（或 `.zip`）
2. 双击打开，将 **Keybox.app** 拖入「应用程序」文件夹即可直接运行
3. 如果你之前用过旧版 **LLM Vault**，首次打开 **Keybox** 会自动无缝迁移原有数据，无需重新录入

> **已通过 Apple Developer ID 签名与官方公证**  
> 本应用已使用 Apple Developer ID 签名并完成苹果官方公证（Notarized）与离线票据装订，直接拖入「应用程序」即可双击打开，无需额外终端授权。

---

> 本仓库仅用于发布安装包与版本说明，不公开源代码。如有问题或建议，欢迎提交 [Issue](https://github.com/isdou/keybox/issues)。
