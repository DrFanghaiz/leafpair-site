<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/icons/leafpair-dark.svg">
  <img src="./assets/icons/leafpair.svg" alt="LeafPair" width="72">
</picture>

<h1>LeafPair for Overleaf</h1>

<p><em>内嵌于 Overleaf 的审阅优先 AI 学术写作、行内补丁对比与 LaTeX 编译排错工作台。</em></p>

[![最新版本 v0.3.0](https://img.shields.io/badge/下载最新版-v0.3.0-167e69)](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=9be129f45b31)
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

修复部分 Windows 电脑双击安装脚本时报命令错误的问题。安装时可选择中文或英文，查看代理环境提示，并在下载依赖时每 5 秒查看耗时和网络活动。

## 三步快速安装（免商店 · 支持 Chrome 与 Edge）

当前版本：**v0.3.0（Windows x64）**  
👉 **[直接下载 `LeafPair-v0.3.0-windows-x64.zip`](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=9be129f45b31)**（含浏览器扩展、本机 Host、Windows 按需启动组件与便携版 Node.js）

1. **解压并安装。** 将完整 ZIP 解压到固定目录，例如 `D:\Apps\LeafPair`，双击 `Install.cmd`。输入 `1` 选择中文或 `2` 选择 English，按回车开始安装。脚本会联网安装锁定的依赖，并自动为 Chrome 和 Edge 登记随包扩展，无需填写扩展 ID。
2. **加载扩展。** 打开 `chrome://extensions` 或 `edge://extensions`，开启**开发者模式**，点击**加载已解压的扩展程序**，选择解压目录中的 `extension` 文件夹。
3. **打开 Overleaf。** 打开或刷新项目，在 LeafPair 侧栏点击**启动并配对**，核对确认窗中的本机地址后确认。

此版本的 Windows 启动器未做 Authenticode 签名。运行前请核对来源和哈希，并遵循所在机构的 Windows 管理策略。

配对完成后，进入 **设置 → 模型接入**，即可直接启用本机已登录的 **Codex CLI / Claude CLI**，或填入 **OpenAI / Anthropic / DeepSeek / Gemini / xAI / 自定义兼容接口 / 本机 Ollama**。

### 卸载 LeafPair

服务运行且已配对时，在扩展的**本地服务**设置中选择**卸载 LeafPair**，并在浏览器中确认移除扩展。也可运行安装目录中的 `Uninstall.cmd` 停止服务并取消 Chrome 和 Edge 的启动登记，再从浏览器移除扩展。两种方式默认保留本机配置、API Key 和配对信息，只有主动选择清除时才删除。完成后可删除安装目录。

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

`v0.3.0` 期望哈希值（也可核对 [Release 校验文件](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.sha256.txt?build=e32f6fb6476f)）：
```text
9be129f45b3149cd4322d2b17b2d4f6efa8a2414ed1b442a19c823d31f31fcfa  LeafPair-v0.3.0-windows-x64.zip
b3d48b50b5e75cbbbe803097dcd48d39193a26942e1fad0e2d60730d38e3175c  LeafPair-v0.3.0-windows-x64-extension.zip
```

### 升级与常见排障

<details>
<summary>点击展开：版本升级、手动配对与日志排查</summary>

- **原目录平滑升级。** 等待任务结束并备份目录，将新版完整包覆盖解压到**同一固定目录**，重跑 `Install.cmd`。如文件被占用，先运行旧版的 `Stop-LeafPair.cmd`。完成后在浏览器扩展页点击**重新加载**并刷新 Overleaf。
- **补登或取消按需自启**：可随时运行 `Enable-AutoStart.cmd` 重新登记浏览器，或运行 `Disable-AutoStart.cmd` 取消按需启动关联。
- **手动启动与配对**：若受系统策略限制未登记自启，可双击 `Start-LeafPair.cmd` 前台启动本机服务，再打开 `http://127.0.0.1:3210/settings` 生成 5 分钟有效的配对码，在 Overleaf 侧栏填入完成配对。
- **查看运行日志**：若 Host 启动异常，可查看安装目录下的 `logs/host.stdout.log` 与 `logs/host.stderr.log`。

</details>

---

## 隐私、支持与致谢

- **数据与隐私边界**：本机 Host 仅监听回环地址 `127.0.0.1`，API Key 仅保存在当前 Windows 用户本机 `%USERPROFILE%\.leafpair\settings.json`。启用远程模型时，所选项目内容会直接发往你配置的模型服务商；详见 **[LeafPair 隐私政策](https://drfanghaiz.github.io/leafpair-site/privacy.html#zh)**。
- **问题反馈与建议**：遇到安装、配对或使用问题，欢迎在 **[GitHub Issues](https://github.com/DrFanghaiz/leafpair-site/issues)** 提交反馈。
- **致谢**：LeafPair 基于开源项目 [OniReimu/Ageaf](https://github.com/OniReimu/Ageaf)（MIT License）演进开发；完整第三方开源许可声明随附于安装包内 `THIRD_PARTY_NOTICES.md`。
