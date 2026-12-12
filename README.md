<div align="center">

<img src="assets/icon.png" width="112" alt="LLM Vault" />

# LLM Vault

**把散落各处的大模型 API Key 收进一个地方，随手复制、随时看余额。**

[![Download](https://img.shields.io/github/v/release/isdou/llm-vault?label=下载最新版&color=18181b)](https://github.com/isdou/llm-vault/releases/latest)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-18181b)

</div>

---

## 为什么做这个工具？

申请过好几家大模型平台的人，大概率都遇到过这三个烦心事：

1. **Key 又长又杂，根本记不住**  
   DeepSeek、Gemini、火山方舟、OpenRouter、OpenAI、Claude……每家一套 Key，有的还要区分个人号和工作号，贴在备忘录里既乱又不安全。
2. **用的时候到处翻，特别打断思路**  
   写脚本、配项目、填工具设置时，每次都得先切窗口、翻文档、找变量名，再复制粘贴回来。
3. **不知道还剩多少钱，跑着跑着突然欠费报错**  
   充值分散在十来个官网后台，不逐个登录根本不知道哪家快见底了。

**LLM Vault** 就是专门解决这三件事的 macOS 轻量小工具——不改你电脑里任何其他软件的配置，只把「存 Key、找 Key、看余额」做到最顺手。

---

## 它能帮你做什么

- **安全收好每一把 Key**  
  所有密钥只加密保存在你自己的电脑本地，不上传任何服务器；平时自动打码隐藏，查看明文后自动重新遮盖，支持导出/恢复本地加密备份。
- **任意软件里 `⌥ + K` 秒搜秒贴**  
  不用切窗口、不用找图标。按下 `⌥ + K` 呼出悬浮快搜框，输入名字或厂商，回车直接复制 Key 并自动切回刚才的窗口，顺手 `⌘ + V` 就能粘贴（也支持直接复制环境变量或 `.env` 格式）。
- **顶部菜单栏常驻，一眼看清余额**  
  关闭主窗口后自动驻留在 macOS 顶部菜单栏，实时显示人民币与美元余额汇总；点开即可一键复制 Key、整块复制所有 `.env`、单独刷新余额或直达官网充值页。
- **余额快见底时提前提醒**  
  给每个账号设好预警线，后台定时自动检查；低于阈值时自动发 macOS 系统通知提醒你去充值。

---

## 支持的大模型平台

- **自动查询实时余额**：DeepSeek、OpenRouter、硅基流动（SiliconFlow）、Moonshot / Kimi、火山引擎（配置只读账单凭证后可查真实余额）、各类兼容中转站
- **自动检查可用状态 + 手动预算管理**：Google Gemini、OpenAI、Anthropic Claude、智谱 GLM

---

## 下载与安装

前往 [**Releases 页面**](https://github.com/isdou/llm-vault/releases/latest) 下载最新版本（目前提供 Apple Silicon `M1 / M2 / M3 / M4` 版本）：

1. 下载 `LLM-Vault-v1.0.0-macos-arm64.dmg`（或 `.zip`）
2. 双击打开，将 **LLM Vault.app** 拖入「应用程序」文件夹即可使用

> **首次打开提示「无法验证开发者」或「已损坏」？**  
> 本应用目前未购买苹果开发者签名，首次打开可在终端运行下面一行命令解除系统隔离提示，之后即可正常打开：
>
> ```bash
> xattr -cr "/Applications/LLM Vault.app"
> ```

---

> 本仓库仅用于发布安装包与版本说明，不公开源代码。如有问题或建议，欢迎提交 [Issue](https://github.com/isdou/llm-vault/issues)。
