<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/icons/leafpair-dark.svg">
  <img src="./assets/icons/leafpair.svg" alt="LeafPair" width="72">
</picture>

<h1>LeafPair for Overleaf</h1>

<p><em>内嵌于 Overleaf 的审阅优先 AI 学术写作、行内补丁对比与 LaTeX 编译排错工作台。</em></p>

[![下载 v0.3.23](https://img.shields.io/badge/下载最新版-v0.3.23-167e69)](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.23/LeafPair-v0.3.23-windows-x64-Setup.exe)
[![极狐镜像](https://img.shields.io/badge/国内镜像-极狐_v0.3.23-0f766e)](https://jihulab.com/DrFanghaiz/leafpair-downloads/-/releases/v0.3.23)
![Windows x64](https://img.shields.io/badge/平台-Windows_x64-52606d)
![Chrome 与 Edge](https://img.shields.io/badge/浏览器-Chrome_%26_Edge-52606d)
![免费 BYOK](https://img.shields.io/badge/模式-免费_·_BYOK-52606d)

**简体中文** · [English](./README.en.md) · [核心能力](#核心能力) · [模型接入](#支持的引擎与模型) · [学术技能](#内置学术技能输入--调用) · [快速开始](#三步快速开始) · [更新指南](#更新指南) · [常见问题](#常见问题) · [问题反馈](https://github.com/DrFanghaiz/leafpair-site/issues)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh/hero-dark.png">
  <img src="./assets/readme/zh/hero-light.png" alt="Overleaf 中的 CodeMirror 行内修改对比与 LeafPair 审阅侧栏" width="1080">
</picture>

</div>

> [!NOTE]
> LeafPair 扩展完全免费，采用 **BYOK（自带密钥 / 本地 CLI）** 模式，同时支持国际版 `www.overleaf.com` 与国内版 `cn.overleaf.com`，不绑定任何专有中转平台。

## 核心能力

- **行内审阅，绝不盲改**：直接在 Overleaf 的 CodeMirror 6 编辑器内原位高亮增删，支持按文件或按修改块接受、拒绝与撤销；每条建议绑定源文档快照，自动拦截过期或冲突修改。
- **选中即改，上下文精准**：可在编辑器中直接选中段落、用 `@` 引用 `.tex` / `.bib` 项目文件；对话历史与草稿按 Overleaf 账号与项目独立隔离。
- **一键编译排错与引用核验**：通过**编译并修复**自动读取当次 Overleaf 编译日志，定位未定义控制序列、环境不匹配等报错并生成可审阅补丁；支持对照 `.bib` 核查引用键。
- 用 Codex **读取和搜索编译 PDF**，可按实际页码定位，并引用文档中印出的边栏行号。也可把 Overleaf 预览中已渲染的页面附到消息中，用于检查排版、图表和公式。
- **对话内审批**。直接批准或拒绝工具请求。对支持的项目只读操作，可以在当前对话里按类型授权。
- **原生融入 Overleaf**：深浅色主题对齐 Overleaf 界面，中英双语实时切换；内置**离线沉浸式使用指南**，未配置模型也能先体验完整审阅流程，并支持在工具栏一键检查更新。

## 支持的引擎与模型

| 接入方式 | 支持范围 | 特点 |
| --- | --- | --- |
| **本地 CLI** | `Codex CLI`、`Claude CLI`、`Antigravity CLI` | 自动发现并复用本机已有登录态，无需额外导出 API Key |
| **云端 API 直连** | `OpenAI`、`Anthropic`、`DeepSeek`、`Google Gemini`、`xAI` 及自定义兼容接口 | 直连服务商端点；支持跨引擎检索模型与原地滑轨调节推理强度 |
| **本地离线推理** | `Ollama`（回环地址 `127.0.0.1:11434`） | 论文内容与推理全程留在本机，零外部网络传输 |

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh/control-and-models-dark.png">
  <img src="./assets/readme/zh/control-and-models-light.png" alt="LeafPair 工具栏控制中心与模型接入设置（深浅色自适应）" width="960">
</picture>

</div>

## 内置学术技能（输入 `/` 调用）

| 命令 | 用途 |
| --- | --- |
| `/ml-paper-writing` | AI/ML 顶会（NeurIPS、ICML、ICLR、ACL、AAAI、COLM）论文结构、论证与投稿自查 |
| `/humanizer` | 中英文学术润色，消除模板腔与冗余过渡词，完整保留公式、`\cite` 与 `\ref` |
| `/citation-management` | 引文元数据提取、DOI 转 BibTeX、参考文献格式校验与预印本升级正式发表版 |
| `/paper-reviewer` | 按顶会审稿标准生成基于原文证据的结构化模拟审稿意见 |
| `/venue-compliance` | 检查当前 LaTeX 稿件是否符合目标会议或期刊的版式与投稿规范 |
| `/mermaid` | 在对话中直接渲染流程图、时序图与系统架构图 |
| `/academic-polish` | 润色、精简或将中文草稿转写为学术英文，保留原意与 LaTeX 命令 |
| `/latex-layout` | 检查超宽表格和公式、浮动体、符号及交叉引用 |
| `/rebuttal` | 梳理审稿意见，核对实际修改并起草逐条回复 |
| `/revision-audit` | 核对回复信与修订稿中可证实的改动和位置 |

## 三步快速开始

**当前内测版 `v0.3.23` · Windows x64 · Chrome / Microsoft Edge**  
👉 **[下载 Windows 安装程序 Setup.exe（GitHub）](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.23/LeafPair-v0.3.23-windows-x64-Setup.exe)** · **[极狐镜像下载（国内推荐）](https://jihulab.com/-/project/392481/uploads/345776c3b8c76fc19a56272eded013ce/LeafPair-v0.3.23-windows-x64-Setup.exe)** · [便携完整 ZIP](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.23/LeafPair-v0.3.23-windows-x64.zip) · [更新日志与校验文件](https://github.com/DrFanghaiz/leafpair-site/releases/tag/v0.3.23) · [完整安装文档](https://drfanghaiz.github.io/leafpair-site/install.html#zh)

> 安装包已内置浏览器扩展、本机服务、Windows 按需启动组件与便携版 Node.js（免商店、免管理员权限，无需预先安装 Node.js；首次安装会联网拉取锁定的运行依赖）。

### 第 1 步：运行 Windows 安装向导（或便携版 `Install.cmd`）

双击 **`LeafPair-v0.3.23-windows-x64-Setup.exe`**，在向导中选择需要关联的浏览器（Edge / Chrome）以及本机已安装的 CLI（Codex / Claude / Antigravity，如使用 API 直连可不开启），点击安装即可自动测速选源并完成登记。如使用便携 ZIP，完整解压到固定目录（如 `D:\Apps\LeafPair`）后双击 **`Install.cmd`**（自动跟随系统语言）。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh/install-step1-dark.png">
  <img src="./assets/readme/zh/install-step1-light.png" alt="第 1 步：解压完整包到固定目录并双击运行 Install.cmd" width="880">
</picture>

</div>

### 第 2 步：在 Edge / Chrome 中加载 `extension` 文件夹

- **Edge**：地址栏输入 `edge://extensions` → 左下角开启**开发人员模式** → 点击**加载解压缩的扩展**。
- **Chrome**：地址栏输入 `chrome://extensions` → 右上角开启**开发者模式** → 点击**加载未打包的扩展程序**。

在弹出的目录选择框中，**务必选中解压目录里的 `extension` 子文件夹**（不要选外层目录）。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh/install-step2-dark.png">
  <img src="./assets/readme/zh/install-step2-light.png" alt="第 2 步：在浏览器开启开发者模式并加载 extension 子文件夹" width="880">
</picture>

</div>

### 第 3 步：打开 Overleaf 一键配对并接入模型

打开任意 Overleaf 项目（如安装前已打开请先刷新一次），点击右侧 LeafPair 侧栏中的**启动并配对**，在当前界面点击**确认连接**完成免码配对；随后进入**设置 → 模型接入**启用本机已登录的 Codex / Claude / Antigravity CLI，或添加 API Key / Ollama 即可开始使用。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh/install-step3-dark.png">
  <img src="./assets/readme/zh/install-step3-light.png" alt="第 3 步：在 Overleaf 侧栏点击启动并配对，并在当前界面确认连接" width="880">
</picture>

</div>

## 更新指南

> v0.3.23 内测版改进了多人协作时的批量修改预览、冲突提示和撤销。启用本机历史库后，可在「管理存储」中更改存储位置。使用 0.3.22 可在工具栏检查更新。使用 0.3.21 或更早版本，请运行安装包覆盖原目录。升级后请重新加载原扩展，再刷新 Overleaf。

### 方式一：工具栏一键更新（适用于权限未变的版本）

日常版本升级无需重新下载压缩包：点击浏览器工具栏的 **LeafPair 图标** → 点击**检查更新**；发现新版本后，在当前界面核对更新内容并点击**确认更新**。LeafPair 会自动完成下载校验、重启本机服务并重载扩展，原有的配对、模型设置、对话历史与草稿均会保留。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh/update-guide-dark.png">
  <img src="./assets/readme/zh/update-guide-light.png" alt="在工具栏弹窗点击检查更新并在当前界面点击确认更新" width="880">
</picture>

</div>

### 方式二：手动原目录覆盖更新

若遇到网络受限、离线更新或涉及扩展权限变更的版本（详见 [GitHub Releases](https://github.com/DrFanghaiz/leafpair-site/releases) 说明），按以下三步原地更新即可：

1. 等待当前对话任务结束，在**原安装目录**双击运行 `Stop-LeafPair.cmd`。
2. 下载最新完整 ZIP 并**覆盖解压到同一安装目录**，重新运行 `Install.cmd`。
3. 打开 `edge://extensions` 或 `chrome://extensions`，对**原有的 LeafPair 条目**点击**重新加载**（无需删除重装，以保留原有配对、历史记录与草稿），最后打开工具栏，确认底部显示新版版本号，并确认本机服务在线。

## 本地优先与隐私边界

| 环节 | 边界说明 |
| --- | --- |
| **浏览器 ↔ 本机** | 仅监听本机回环地址 `127.0.0.1`，通过扩展配对凭证通信；API Key 仅保存在本机用户配置中。 |
| **本机 ↔ 模型端** | 使用远程 API 或 CLI 时，仅将当前请求所需的内容与日志发往你配置的服务商；使用本机 Ollama 则全程留在本机。 |
| **正文修改控制** | 所有 LaTeX 修改均以快照级 diff 呈现，未经你点击接受不会写入 Overleaf 文档。 |

[隐私政策](https://drfanghaiz.github.io/leafpair-site/privacy.html#zh) · [提交建议或 Bug](https://github.com/DrFanghaiz/leafpair-site/issues)

## 常见问题

<details>
<summary>LeafPair 免费吗？需要注册账号吗？</summary>

扩展完全免费，也无需注册 LeafPair 账号。采用 BYOK 模式，你可以直接复用本机已登录的 Codex CLI / Claude CLI / Antigravity CLI，或使用自己的模型服务商 API Key / 本机 Ollama，模型费用完全由你所选用的服务方决定。

</details>

<details>
<summary>支持 macOS、Linux 或国内版 Overleaf 吗？</summary>

支持国际版 `www.overleaf.com` 与国内版 `cn.overleaf.com`。当前官方发行包面向 **Windows x64**（Chrome 与 Microsoft Edge），暂未提供 macOS / Linux 安装包。

</details>

<details>
<summary>为什么需要本机服务，且 Windows 启动器未签名？如何校验与更新？</summary>

本机服务用于桥接本地 CLI、托管便携运行时并将 API Key 留在本地。当前 Windows 安装程序与启动器尚未做 Authenticode 代码签名，下载后可对照 [Release 校验文件](https://github.com/DrFanghaiz/leafpair-site/releases/tag/v0.3.23) 核验 SHA-256。安装完成后，常规更新可直接在工具栏点击**检查更新**完成；涉及权限变更的版本说明见 [GitHub Releases](https://github.com/DrFanghaiz/leafpair-site/releases)。

</details>

<details>
<summary>如何卸载或查看排障文档？</summary>

在工具栏点击**卸载服务**，或运行安装目录下的 `Uninstall.cmd` 即可停止本机服务并撤销自启动登记（默认保留配置、API Key 与配对记录），最后在浏览器扩展页移除 LeafPair 即可。手动配对与日志排查见[完整安装与排障指南](https://drfanghaiz.github.io/leafpair-site/install.html#zh)。

</details>

---

<sub>LeafPair 基于 <a href="https://github.com/OniReimu/Ageaf">OniReimu/Ageaf</a>（MIT License）演进开发；第三方开源许可声明随附于安装包内 <code>THIRD_PARTY_NOTICES.md</code>。</sub>
