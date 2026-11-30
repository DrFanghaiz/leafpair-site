<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/icons/leafpair-dark.svg">
  <img src="./assets/icons/leafpair.svg" alt="LeafPair" width="72">
</picture>

<h1>LeafPair for Overleaf</h1>

<p><em>内嵌于 Overleaf 的审阅优先 AI 学术写作、行内补丁对比与 LaTeX 编译排错工作台。</em></p>

[![最新版本 v0.3.0](https://img.shields.io/badge/下载最新版-v0.3.0-167e69)](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=4be9c1d7ea60)
[![在线安装指南](https://img.shields.io/badge/安装指南-网页版-0f766e)](https://drfanghaiz.github.io/leafpair-site/install.html)
![Windows x64](https://img.shields.io/badge/平台-Windows%20x64-52606d)
![Chrome 与 Edge](https://img.shields.io/badge/浏览器-Chrome%20%26%20Edge-52606d)

**简体中文** · [English](./README.en.md) · [三步安装](#三步快速安装) · [核心功能](#核心功能) · [内置技能](#内置学术技能) · [常见问题](#升级与常见排障) · [问题反馈](https://github.com/DrFanghaiz/leafpair-site/issues)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh/hero-dark.png">
  <img src="./assets/readme/zh/hero-light.png" alt="Overleaf 中的 CodeMirror 行内修改对比与 LeafPair 审阅侧栏" width="1100">
</picture>

</div>

---

> **本仓库是 LeafPair 的官方下载、安装文档与公开问题反馈中心。**  
> 扩展完全免费，采用 **BYOK（自带密钥 / 自带本地 CLI）** 模式：不绑定专有中转平台，模型或 CLI 费用完全由你自行选用的服务方决定。

## 三步快速安装（免商店 · 支持 Chrome 与 Edge）

当前版本：**v0.3.0（Windows x64）**  
👉 **[直接下载 `LeafPair-v0.3.0-windows-x64.zip`](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=4be9c1d7ea60)**（含浏览器扩展、本机 Host、Windows 按需启动组件与便携版 Node.js）

1. **下载并解压**  
   将完整 ZIP 解压到一个长期保留的固定目录，例如 `D:\Apps\LeafPair`（后续不要随意移动或删除该目录）。
2. **双击 `Install.cmd` 一键安装与登记**  
   等待脚本自动安装锁定的运行依赖；按提示输入 `Y` 进入启动登记，在浏览器选择（默认 `all`）和固定扩展 ID（`epkplmogifncaiagibkmndmhcaechbca`）两处**直接按回车**，最后输入 `Y` 确认，即可同时为 Chrome 和 Edge 完成按需自启登记。  
   *(注：本版本 Windows 启动器未做付费 Authenticode 签名，若遇到 Windows SmartScreen 提示，点击「更多信息 → 仍要运行」即可。)*
3. **在浏览器加载扩展并配对**  
   - Edge 打开 `edge://extensions`，或 Chrome 打开 `chrome://extensions`；
   - 开启右上角/左下角的 **开发者模式（Developer mode）**；
   - 点击 **加载已解压的扩展程序（Load unpacked）**，选中解压目录里的 **`extension`** 文件夹；
   - 打开任意 `www.overleaf.com` 或 `cn.overleaf.com` 项目页，在右侧 LeafPair 侧栏点击 **启动并配对**，在弹出的确认小窗核对本机地址后确认即可。

配对完成后，进入 **设置 → 模型接入**，即可直接启用本机已登录的 **Codex CLI / Claude CLI**，或填入 **OpenAI / Anthropic / DeepSeek / Gemini / xAI / 自定义兼容接口 / 本机 Ollama**。

---

## 核心功能

- **快照级行内修改审阅（Review-First）**  
  在 Overleaf 的 CodeMirror 6 编辑器内原位展示增删对比，也可在侧栏按文件、按修改块逐条接受或拒绝。每条建议均绑定源文件快照，自动拦截过期或冲突修改，支持撤销/重做，绝不静默篡改论文。
- **多引擎与本地模型自由切换**  
  同时支持本机 **Codex CLI**、**Claude CLI**，以及直连 **OpenAI**、**Anthropic**、**DeepSeek**、**Gemini**、**xAI**、任意 OpenAI/Anthropic 兼容端点和本机回环 **Ollama**（`http://127.0.0.1:11434/v1`，免密本地推理）。
- **一键编译排错与引用核验**  
  通过 **命令 → 编译并修复** 自动读取当次 Overleaf 编译日志，定位未定义控制序列、括号/环境不匹配等报错并生成补丁，接受后一键复编验证；支持对照 `.bib` 文件核查引用键。
- **按账号与项目隔离历史**  
  对话历史、未发草稿与可选项目记忆按 Overleaf 账号与项目隔离，支持跨项目只读检索、归档与导出。
- **中英双语与深浅色主题**  
  界面支持 **简体中文 / English** 实时切换，深色/浅色主题与字号可通过工具栏控制中心随时调节。

### 工具栏控制中心与模型接入预览

<p align="center">
  <img src="./assets/readme/zh/bento-popup.png" alt="LeafPair 工具栏控制中心" width="760">
</p>

<p align="center">
  <img src="./assets/readme/zh/onboarding-and-models.png" alt="跨引擎模型搜索、推理档位、三步引导与模型接入" width="1100">
</p>

---

## 内置学术技能（输入 `/` 调用）

| 命令 | 用途 |
| --- | --- |
| `/ml-paper-writing` | AI/ML 顶会（NeurIPS、ICML、ICLR、ACL、AAAI、COLM）论文结构、论证与投稿自查清单 |
| `/humanizer` | 中英文学术润色，消除生硬模板腔与冗余过渡词，完整保留公式、`\cite` 与 `\ref` |
| `/citation-management` | 引文元数据提取、DOI 转 BibTeX、参考文献格式校验与预印本升级正式发表版 |
| `/paper-reviewer` | 按顶会审稿标准生成基于原文证据的结构化模拟审稿意见 |
| `/venue-compliance` | 检查当前 LaTeX 稿件是否符合目标会议/期刊的版式与投稿规范 |
| `/mermaid` | 在对话中直接渲染流程图、时序图与系统架构图 |

---

## 下载校验与升级排障

### SHA-256 完整性校验

在下载目录打开 PowerShell 运行：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\LeafPair-v0.3.0-windows-x64.zip'
```

`v0.3.0` 期望哈希值（也可核对 [Release 校验文件](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.sha256.txt?build=a77f4f7ff525)）：
```text
4be9c1d7ea60176188f85d22bec29ff524e0d3862153861b5cd02857535e0404
```

### 升级与常见排障

<details>
<summary>点击展开：版本升级、手动配对与日志排查</summary>

- **原目录平滑升级**：等待任务结束后运行 `Stop-LeafPair.cmd`，备份目录并将新版完整包覆盖解压到**同一固定目录**，重跑 `Install.cmd`，随后在浏览器扩展页点击 **重新加载（Reload）** 并刷新 Overleaf。
- **补登或取消按需自启**：可随时运行 `Enable-AutoStart.cmd` 重新登记浏览器，或运行 `Disable-AutoStart.cmd` 取消按需启动关联。
- **手动启动与配对**：若受系统策略限制未登记自启，可双击 `Start-LeafPair.cmd` 前台启动本机服务，再打开 `http://127.0.0.1:3210/settings` 生成 5 分钟有效的配对码，在 Overleaf 侧栏填入完成配对。
- **查看运行日志**：若 Host 启动异常，可查看安装目录下的 `logs/host.stdout.log` 与 `logs/host.stderr.log`。

</details>

---

## 隐私、支持与致谢

- **数据与隐私边界**：本机 Host 仅监听回环地址 `127.0.0.1`，API Key 仅保存在当前 Windows 用户本机 `%USERPROFILE%\.leafpair\settings.json`。启用远程模型时，所选项目内容会直接发往你配置的模型服务商；详见 **[LeafPair 隐私政策](https://drfanghaiz.github.io/leafpair-site/privacy.html#zh)**。
- **问题反馈与建议**：遇到安装、配对或使用问题，欢迎在 **[GitHub Issues](https://github.com/DrFanghaiz/leafpair-site/issues)** 提交反馈。
- **致谢**：LeafPair 基于开源项目 [OniReimu/Ageaf](https://github.com/OniReimu/Ageaf)（MIT License）演进开发；完整第三方开源许可声明随附于安装包内 `THIRD_PARTY_NOTICES.md`。
