<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/icons/leafpair-dark.svg">
  <img src="./assets/icons/leafpair.svg" alt="LeafPair" width="72">
</picture>

<h1>LeafPair for Overleaf</h1>

<p><em>Review-first AI academic writing, inline LaTeX diffing, and compilation repair inside Overleaf.</em></p>

[![Download v0.3.24](https://img.shields.io/badge/download-v0.3.24-167e69)](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.24/LeafPair-v0.3.24-windows-x64-Setup.exe)
[![JihuLab Mirror](https://img.shields.io/badge/mirror-JihuLab_v0.3.24-0f766e)](https://jihulab.com/DrFanghaiz/leafpair-downloads/-/releases/v0.3.24)
![Windows x64](https://img.shields.io/badge/platform-Windows_x64-52606d)
![Chrome and Edge](https://img.shields.io/badge/browsers-Chrome_%26_Edge-52606d)
![Free BYOK](https://img.shields.io/badge/model-Free_·_BYOK-52606d)

[简体中文](./README.md) · **English** · [Capabilities](#capabilities) · [Models](#supported-engines--models) · [Academic Skills](#built-in-academic-skills-type-) · [Quick Start](#quick-start) · [Updating](#updating-leafpair) · [FAQ](#faq) · [Issues](https://github.com/DrFanghaiz/leafpair-site/issues)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.png">
  <img src="./assets/readme/hero-light.png" alt="CodeMirror inline diff review and LeafPair sidebar inside Overleaf" width="1080">
</picture>

</div>

> [!NOTE]
> LeafPair is free and **BYOK (bring your own key or local CLI)** — supporting both `www.overleaf.com` and `cn.overleaf.com` with no proprietary proxy or vendor lock-in.

## Capabilities

- **Review-First Inline Diffs**: Inspect line-level additions and deletions directly inside Overleaf's CodeMirror 6 editor or review per file and per hunk in the sidebar. Every patch is bound to a document snapshot to block stale or conflicting writes, with full accept, reject, and undo control.
- **Context-Aware Editing**: Select any passage in the editor, reference `.tex` or `.bib` files with `@`, and keep conversation histories and drafts isolated per Overleaf account and project.
- **One-Click Compile & Repair + Citation Guard**: Run **Compile & Repair** to read the latest Overleaf build log, locate undefined control sequences or broken LaTeX environments, and apply reviewed fixes; verify citation keys directly against your `.bib` files.
- **Read and search compiled PDFs** by physical page in Codex and cite printed margin line numbers when available. Attach rendered Overleaf preview pages to a message to check layout, figures, and equations.
- **In-chat approvals**. Approve or deny a tool request without leaving the chat. For supported read-only project tools, you can allow that operation for the rest of the conversation.
- **Native Overleaf Fit**: Overleaf-matched dark and light themes, instant English / Simplified Chinese switching, a built-in **offline interactive walkthrough** (try the review flow even before configuring a model), and one-click update checks from the toolbar popup.

## Supported Engines & Models

| Access Mode | Supported Runtimes | Highlights |
| --- | --- | --- |
| **Local CLI** | `Codex CLI`, `Claude CLI`, `Antigravity CLI` | Auto-discovers and reuses your existing local CLI sign-in — no extra API key export needed |
| **Direct Cloud API** | `OpenAI`, `Anthropic`, `DeepSeek`, `Google Gemini`, `xAI`, or any compatible endpoint | Connects directly to your chosen provider with cross-engine model search and an inline reasoning slider |
| **Local Offline** | `Ollama` (loopback `127.0.0.1:11434`) | Keeps manuscript content and inference 100% on your local machine |

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/control-and-models-dark.png">
  <img src="./assets/readme/control-and-models-light.png" alt="LeafPair toolbar control center and model access settings in dark and light themes" width="960">
</picture>

</div>

## Built-in Academic Skills (Type `/`)

| Command | Purpose |
| --- | --- |
| `/ml-paper-writing` | Structure, argument checks, and submission checklists for AI/ML venues (NeurIPS, ICML, ICLR, ACL, AAAI, COLM) |
| `/humanizer` | Polish academic prose to remove robotic phrasing while preserving equations, `\cite`, and `\ref` |
| `/citation-management` | Extract metadata, convert DOIs to BibTeX, validate references, and upgrade preprints to published entries |
| `/paper-reviewer` | Generate structured, evidence-grounded peer reviews aligned with top-tier venue standards |
| `/venue-compliance` | Audit LaTeX manuscripts against target conference or journal formatting guidelines |
| `/mermaid` | Render flowcharts, sequence diagrams, and system architecture diagrams directly in chat |
| `/academic-polish` | Polish, shorten, or translate academic prose while preserving its meaning and LaTeX commands |
| `/latex-layout` | Check oversized tables and equations, floats, notation, and cross-references |
| `/rebuttal` | Organize reviewer comments, verify manuscript edits, and draft point-by-point responses |
| `/revision-audit` | Check changes and cited locations against the response letter and revised manuscript |

## Quick Start

**Current beta `v0.3.24` · Windows x64 · Chrome / Microsoft Edge**  
👉 **[Download Windows Setup.exe (GitHub)](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.24/LeafPair-v0.3.24-windows-x64-Setup.exe)** · **[JihuLab Mirror](https://jihulab.com/-/project/392481/uploads/b63c751bd59c171952125f670408c952/LeafPair-v0.3.24-windows-x64-Setup.exe)** · [Portable ZIP](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.24/LeafPair-v0.3.24-windows-x64.zip) · [Release Notes & Checksums](https://github.com/DrFanghaiz/leafpair-site/releases/tag/v0.3.24) · [Full Setup Guide](https://drfanghaiz.github.io/leafpair-site/install.html#en)

> The installer includes the browser extension, local Host, Windows on-demand launcher, and portable Node.js (no store install, admin rights, or pre-installed Node.js required; first-time setup downloads locked dependencies online).

### Step 1: Run the Windows Setup Wizard (or Portable `Install.cmd`)

Double-click **`LeafPair-v0.3.24-windows-x64-Setup.exe`**, choose your browsers (Edge / Chrome) and any installed local CLIs to connect (Codex / Claude / Antigravity; skip if using direct APIs), and click Install. Setup automatically picks a fast npm registry and registers Chrome & Edge. For the portable ZIP, extract to a permanent folder (such as `D:\Apps\LeafPair`) and double-click **`Install.cmd`** (follows your OS language automatically).

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/install-step1-dark.png">
  <img src="./assets/readme/install-step1-light.png" alt="Step 1: Extract the full bundle to a fixed folder and run Install.cmd" width="880">
</picture>

</div>

### Step 2: Load the `extension` Folder in Edge or Chrome

- **Edge**: Open `edge://extensions` → toggle **Developer mode** (bottom-left) → click **Load unpacked**.
- **Chrome**: Open `chrome://extensions` → toggle **Developer mode** (top-right) → click **Load unpacked**.

In the folder picker, **select the inner `extension` subfolder** inside your extracted directory (not the outer `LeafPair` folder).

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/install-step2-dark.png">
  <img src="./assets/readme/install-step2-light.png" alt="Step 2: Enable Developer mode in Chrome or Edge and load the extension subfolder" width="880">
</picture>

</div>

### Step 3: Open Overleaf, Pair & Connect Your Model

Open any Overleaf project (refresh once if it was already open), click **Start & Pair** in the right-hand LeafPair sidebar, and confirm the connection in place. Then go to **Settings → Model Access** to enable your local Codex / Claude / Antigravity CLI or add an API key / Ollama.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/install-step3-dark.png">
  <img src="./assets/readme/install-step3-light.png" alt="Step 3: Click Start & Pair in the Overleaf sidebar and confirm in place" width="880">
</picture>

</div>

## Updating LeafPair

> The v0.3.24 beta lets you open project files from replies, enlarge images and tables, and adjust sidebar text size. Recovery notices link to the affected suggestions. On 0.3.22 or 0.3.23, check for updates in the toolbar. For earlier versions, run Setup in the existing folder. Reload the original extension and refresh Overleaf after updating.

### Option 1: One-Click Update for Releases with Unchanged Permissions

For routine releases, no manual download is needed: click the **LeafPair icon** in your browser toolbar → click **Check Updates**. When an update is available, review the changes in place and click **Update**. LeafPair verifies the package checksum, updates and restarts the local Host, and reloads the extension automatically — preserving your pairing, settings, chat history, and drafts.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/update-guide-dark.png">
  <img src="./assets/readme/update-guide-light.png" alt="Click Check Updates in the toolbar popup and confirm in place" width="880">
</picture>

</div>

### Option 2: Manual In-Place Update

For offline environments, proxy issues, or releases that add browser permissions (noted in [GitHub Releases](https://github.com/DrFanghaiz/leafpair-site/releases)), update in place without losing local data:

1. Wait for active tasks to finish, then run `Stop-LeafPair.cmd` inside your **existing installation folder**.
2. Download the latest full Windows ZIP, extract it **over the same folder**, and rerun `Install.cmd`.
3. Open `edge://extensions` or `chrome://extensions` and click **Reload** on your **existing LeafPair entry** (do not remove it, so your pairing, chat history, and drafts stay intact), then check that the toolbar footer shows the new version and the local service is online.

## Local-First & Privacy

| Boundary | Behavior |
| --- | --- |
| **Browser ↔ Local Host** | Listens exclusively on loopback `127.0.0.1` with paired credentials; API keys stay in your local Windows user config. |
| **Local Host ↔ Model** | Remote APIs/CLIs receive only the context and logs needed for your prompt; loopback Ollama stays 100% local. |
| **Document Edits** | Every LaTeX patch appears as a snapshot-guarded diff and is never written to Overleaf until you explicitly accept it. |

[Privacy Policy](https://drfanghaiz.github.io/leafpair-site/privacy.html#en) · [Report an Issue](https://github.com/DrFanghaiz/leafpair-site/issues)

## FAQ

<details>
<summary>Is LeafPair free? Do I need to create an account?</summary>

Yes, the extension is free and requires no LeafPair account. It follows a BYOK model — use your existing local Codex CLI / Claude CLI / Antigravity CLI sign-in, your own provider API keys, or local Ollama. Any model usage charges depend solely on the provider you choose.

</details>

<details>
<summary>Does it support macOS, Linux, or Overleaf China?</summary>

Both `www.overleaf.com` and `cn.overleaf.com` are supported. Official bundles currently target **Windows x64** (Chrome and Microsoft Edge); macOS and Linux installers are not yet provided.

</details>

<details>
<summary>Why is there a local Host, and why is the Windows launcher unsigned? How do I verify or update?</summary>

The local Host bridges local CLIs, runs the portable runtime, and keeps API keys on your machine. The Windows installer and launcher are currently Authenticode-unsigned; please verify downloads against the SHA-256 checksums published on the [Release page](https://github.com/DrFanghaiz/leafpair-site/releases/tag/v0.3.24). Routine updates can be checked and applied from **Check Updates** in the toolbar popup; release-specific notes are listed under [GitHub Releases](https://github.com/DrFanghaiz/leafpair-site/releases).

</details>

<details>
<summary>How do I uninstall or troubleshoot setup issues?</summary>

Choose **Uninstall service** in the toolbar popup or run `Uninstall.cmd` from your installation folder to stop the Host and remove auto-start registration (settings, API keys, and pairings are preserved by default), then remove LeafPair from your browser extensions page. For manual pairing and log diagnostics, see the [full setup & troubleshooting guide](https://drfanghaiz.github.io/leafpair-site/install.html#en).

</details>

---

<sub>LeafPair is built upon <a href="https://github.com/OniReimu/Ageaf">OniReimu/Ageaf</a> (MIT License). Third-party license notices are included in <code>THIRD_PARTY_NOTICES.md</code> inside the release bundle.</sub>
