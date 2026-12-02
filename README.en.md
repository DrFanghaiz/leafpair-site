<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/icons/leafpair-dark.svg">
  <img src="./assets/icons/leafpair.svg" alt="LeafPair" width="72">
</picture>

<h1>LeafPair for Overleaf</h1>

<p><em>Review-first AI academic writing, inline LaTeX diffing, and compilation repair inside Overleaf.</em></p>

[![Download v0.3.0](https://img.shields.io/badge/download-v0.3.0-167e69)](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=9be129f45b31)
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

Fixed a command error when opening the installer on some Windows PCs. Choose Chinese or English at startup. During dependency installation, the installer reports proxy settings from the environment and shows elapsed time and activity every five seconds.

## 3-Step Quick Install (Direct Bundle · Chrome & Edge)

Current release: **v0.3.0 (Windows x64)**  
👉 **[Download `LeafPair-v0.3.0-windows-x64.zip`](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.zip?build=9be129f45b31)** (includes the browser extension, local Host, Windows on-demand launcher, and portable Node.js)

1. **Extract and install.** Extract the full ZIP to a permanent folder such as `D:\Apps\LeafPair` and double-click `Install.cmd`. Enter `1` for 中文 or `2` for English, then press Enter. The script installs locked dependencies online and automatically registers the bundled extension for Chrome and Edge. You do not need to enter an extension ID.
2. **Load the extension.** Open `chrome://extensions` or `edge://extensions`, turn on **Developer mode**, choose **Load unpacked**, and select the `extension` folder inside the extracted bundle.
3. **Open Overleaf.** Open or refresh an Overleaf project, select **Start & Pair** in the LeafPair sidebar, and check the local address before confirming.

The Windows launcher in this release is Authenticode unsigned. Verify the download source and checksum and follow your organization’s Windows policies.

Once paired, open **Settings → Model Access** to enable your local **Codex CLI / Claude CLI** or connect directly to **OpenAI, Anthropic, DeepSeek, Gemini, xAI, a custom compatible endpoint, or local Ollama**.

### Uninstall LeafPair

With the service running and paired, choose **Uninstall LeafPair** in the extension’s **Local Service** settings and confirm removal in the browser. You can also run `Uninstall.cmd` from the installation folder to stop the service and remove its Chrome and Edge startup registration, then remove the extension from your browser. Both methods keep local settings, API keys, and pairing data unless you choose to clear them. You can delete the installation folder when you are done.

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

Expected SHA-256 for `v0.3.0` (also available in [LeafPair-v0.3.0-windows-x64.sha256.txt](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.0/LeafPair-v0.3.0-windows-x64.sha256.txt?build=e32f6fb6476f)):
```text
9be129f45b3149cd4322d2b17b2d4f6efa8a2414ed1b442a19c823d31f31fcfa  LeafPair-v0.3.0-windows-x64.zip
b3d48b50b5e75cbbbe803097dcd48d39193a26942e1fad0e2d60730d38e3175c  LeafPair-v0.3.0-windows-x64-extension.zip
```

### Upgrading & Common Fixes

<details>
<summary>Click to expand: In-place upgrades, manual pairing, and logs</summary>

- **Upgrade in place.** Wait for jobs to finish, back up the installation folder, then extract the new bundle over it and run `Install.cmd`. If Windows blocks file replacement, run the old `Stop-LeafPair.cmd` first. When installation is complete, **Reload** the extension in Chrome or Edge and refresh Overleaf.
- **Manage auto-start**: Run `Enable-AutoStart.cmd` to re-register browsers, or `Disable-AutoStart.cmd` to remove the launcher registration.
- **Manual startup & pairing**: Run `Start-LeafPair.cmd` to start the Host in a console window, open `http://127.0.0.1:3210/settings` to generate a 5-minute pairing code, and enter it in the Overleaf sidebar.
- **Inspect logs**: Check `logs/host.stdout.log` and `logs/host.stderr.log` inside your installation folder if the Host fails to start.

</details>

---

## Privacy, Support & Acknowledgements

- **Privacy & Local-First Boundary**: The Host listens strictly on loopback (`127.0.0.1`), and API keys stay in `%USERPROFILE%\.leafpair\settings.json` on your PC. When you send an AI request, selected manuscript context is sent directly to the provider you configured. Read the full **[LeafPair Privacy Policy](https://drfanghaiz.github.io/leafpair-site/privacy.html#en)**.
- **Support & Feedback**: Report installation issues, bugs, or feature requests on **[GitHub Issues](https://github.com/DrFanghaiz/leafpair-site/issues)**.
- **Acknowledgements**: LeafPair builds upon [OniReimu/Ageaf](https://github.com/OniReimu/Ageaf) (MIT License). Full third-party open-source notices are included in `THIRD_PARTY_NOTICES.md` inside the release bundle.
