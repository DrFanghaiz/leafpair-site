<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/icons/leafpair-dark.svg">
  <img src="./assets/icons/leafpair.svg" alt="LeafPair" width="72">
</picture>

<h1>LeafPair for Overleaf</h1>

<p><em>Review-first AI academic writing, inline LaTeX diffing, and compilation repair inside Overleaf.</em></p>

[![Download v0.3.0](https://img.shields.io/badge/download-v0.3.0-167e69)](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=c1cf72f232f9)
[![Install Guide](https://img.shields.io/badge/install%20guide-web-0f766e)](https://drfanghaiz.github.io/leafpair-site/install.html#en)
![Windows x64](https://img.shields.io/badge/platform-Windows%20x64-52606d)
![Chrome and Edge](https://img.shields.io/badge/browsers-Chrome%20%26%20Edge-52606d)

[简体中文](./README.md) · **English** · [3-Step Install](#3-step-quick-install) · [Features](#features) · [Built-in Skills](#built-in-academic-skills) · [Troubleshooting](#checksum--troubleshooting) · [Issues](https://github.com/DrFanghaiz/leafpair-site/issues)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.png">
  <img src="./assets/readme/hero-light.png" alt="CodeMirror inline edits and LeafPair Jade review sidebar inside Overleaf" width="1100">
</picture>

</div>

---

> **This repository is the official download hub, installation guide, and public issue tracker for LeafPair.**  
> LeafPair is free to use and follows a **BYOK (Bring Your Own Key / Local CLI)** model: there is no middleman relay server, and any API or CLI usage costs depend solely on the provider you choose.

## 3-Step Quick Install (Direct Bundle · Chrome & Edge)

Current release: **v0.3.0 (Windows x64)**  
👉 **[Download `LeafPair-v0.3.0-windows-x64.zip`](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=c1cf72f232f9)** (includes the browser extension, local Host, Windows on-demand launcher, and portable Node.js)

1. **Download and extract**  
   Extract the complete ZIP into a permanent folder such as `D:\Apps\LeafPair` (keep this folder in place for future use and upgrades).
2. **Run `Install.cmd` to install and register**  
   Double-click `Install.cmd` and wait for locked runtime dependencies to install. Press `Y` when prompted to register the launcher, press `Enter` twice to accept the prefilled browser choice (`all`) and fixed Extension ID (`epkplmogifncaiagibkmndmhcaechbca`), then enter `Y` to confirm on-demand startup for both Chrome and Edge.  
   *(Note: The launcher binary in this release is not Authenticode-signed. If Windows SmartScreen prompts you, click **More info → Run anyway** after verifying the SHA-256 checksum below.)*
3. **Load the extension and pair**  
   - Open `edge://extensions` in Edge or `chrome://extensions` in Chrome;
   - Turn on **Developer mode**;
   - Click **Load unpacked** and select the **`extension`** folder inside your extracted LeafPair directory;
   - Open an Overleaf project on `www.overleaf.com` or `cn.overleaf.com`, click **Start & Pair** in the LeafPair sidebar, and confirm the loopback address in the popup window.

Once paired, open **Settings → Model Access** to enable your local **Codex CLI / Claude CLI** or connect directly to **OpenAI, Anthropic, DeepSeek, Gemini, xAI, a custom compatible endpoint, or local Ollama**.

---

## Features

- **Snapshot-Safe Inline Diff Review**  
  Inspect proposed changes right inside Overleaf's CodeMirror 6 editor or hunk-by-hunk in the sidebar. Every proposal is bound to a file snapshot to prevent stale or conflicting overwrites—nothing touches your manuscript until you accept it.
- **Multi-Engine & Local LLM Support**  
  Use your existing **Codex CLI** or **Claude CLI**, connect via API key to **OpenAI, Anthropic, DeepSeek, Gemini, xAI**, or run 100% locally via loopback **Ollama** (`http://127.0.0.1:11434/v1`).
- **One-Click Compile & Repair + Citation Guard**  
  Run **Commands → Compile & Repair** to read the latest Overleaf build log, diagnose LaTeX errors, review suggested fixes, and recompile. Verify citation keys against `.bib` files effortlessly.
- **Account & Project Isolation**  
  Chat history, drafts, and optional project memory are isolated per Overleaf account and project, with cross-project read-only search, archiving, and export.
- **Bilingual UI & Adaptive Themes**  
  Switch seamlessly between **English** and **简体中文**, and adjust light/dark themes and font sizes from the toolbar control center.

### Toolbar Control Center & Model Access

<p align="center">
  <img src="./assets/readme/bento-popup.png" alt="LeafPair toolbar control center" width="760">
</p>

<p align="center">
  <img src="./assets/readme/onboarding-and-models.png" alt="Cross-engine model search, reasoning slider, three-step setup, and model connections" width="1100">
</p>

---

## Built-in Academic Skills (Invoke with `/`)

| Command | Purpose |
| --- | --- |
| `/ml-paper-writing` | Structure, argumentation, and submission checklists for NeurIPS, ICML, ICLR, ACL, AAAI, and COLM |
| `/humanizer` | Polish English and Chinese academic prose naturally while preserving equations, `\cite`, and `\ref` |
| `/citation-management` | Extract metadata, convert DOIs to BibTeX, validate references, and upgrade preprints to published venues |
| `/paper-reviewer` | Generate structured, evidence-anchored peer reviews modeled on top-tier conferences |
| `/venue-compliance` | Check your LaTeX manuscript against target conference or journal formatting rules |
| `/mermaid` | Render flowcharts, sequence diagrams, and architecture diagrams directly in chat |

---

## Checksum & Troubleshooting

### Verify Download (SHA-256)

Run in PowerShell from your download folder:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\LeafPair-v0.3.0-windows-x64.zip'
```

Expected SHA-256 for `v0.3.0` (also available in [LeafPair-v0.3.0-windows-x64.sha256.txt](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.sha256.txt?build=7c5e69ae0edf)):
```text
c1cf72f232f94fb83bf5fdde29d2112149a6f3e97c2c13d928ab5ff6a8750470
```

### Upgrading & Common Fixes

<details>
<summary>Click to expand: In-place upgrades, manual pairing, and logs</summary>

- **Upgrade in place**: Wait for active tasks to finish, run `Stop-LeafPair.cmd`, back up your folder, extract the new ZIP over the **same directory**, rerun `Install.cmd`, then click **Reload** on the extension in Chrome/Edge and refresh Overleaf.
- **Manage auto-start**: Run `Enable-AutoStart.cmd` to re-register browsers, or `Disable-AutoStart.cmd` to remove the launcher registration.
- **Manual startup & pairing**: Run `Start-LeafPair.cmd` to start the Host in a console window, open `http://127.0.0.1:3210/settings` to generate a 5-minute pairing code, and enter it in the Overleaf sidebar.
- **Inspect logs**: Check `logs/host.stdout.log` and `logs/host.stderr.log` inside your installation folder if the Host fails to start.

</details>

---

## Privacy, Support & Acknowledgements

- **Privacy & Local-First Boundary**: The Host listens strictly on loopback (`127.0.0.1`), and API keys stay in `%USERPROFILE%\.leafpair\settings.json` on your PC. When you send an AI request, selected manuscript context is sent directly to the provider you configured. Read the full **[LeafPair Privacy Policy](https://drfanghaiz.github.io/leafpair-site/privacy.html#en)**.
- **Support & Feedback**: Report installation issues, bugs, or feature requests on **[GitHub Issues](https://github.com/DrFanghaiz/leafpair-site/issues)**.
- **Acknowledgements**: LeafPair builds upon [OniReimu/Ageaf](https://github.com/OniReimu/Ageaf) (MIT License). Full third-party open-source notices are included in `THIRD_PARTY_NOTICES.md` inside the release bundle.
