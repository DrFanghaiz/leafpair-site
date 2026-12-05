# LeafPair for Overleaf

[简体中文](./README.md)

LeafPair helps you edit LaTeX and fix compile errors in Overleaf. You can review each suggested change before it goes into your file.

**Windows x64 · Chrome / Edge**  
[Download the full v0.3.6 bundle](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.6/LeafPair-v0.3.6-windows-x64.zip) · [JihuLab mirror](https://jihulab.com/DrFanghaiz/leafpair-downloads/-/releases/v0.3.6) · [Release notes and checksums](https://github.com/DrFanghaiz/leafpair-site/releases/tag/v0.3.6)

## Install

1. Extract the full ZIP to a folder you plan to keep, such as `D:\Apps\LeafPair`, and run `Install.cmd`. The first install needs an internet connection.
2. Open `chrome://extensions` or `edge://extensions`, turn on **Developer mode**, and choose **Load unpacked**. Select the `extension` folder from the extracted bundle.
3. Open an Overleaf project. If it was already open during setup, refresh it once. Choose **Start & Pair** in the LeafPair sidebar, then go to **Settings → Model Access** to use your existing Codex or Claude CLI sign-in or add a model provider.

The Windows launcher is unsigned. Check the download source and checksum before running it. [Full installation guide and troubleshooting](https://drfanghaiz.github.io/leafpair-site/install.html#en)

## Upgrade from v0.3.5

Wait for active tasks to finish and run `Stop-LeafPair.cmd` from your old installation folder. Extract the **full v0.3.6 ZIP** over that same folder, then run `Install.cmd`. On the browser extensions page, choose **Reload** on your existing LeafPair entry.

Keeping the same entry preserves pairing, chat history, and drafts. LeafPair returns to your open Overleaf project without a page refresh. Open the toolbar popup to check that the extension and local service both say `v0.3.6`.

## Use it in a project

Describe the change you want. You can select a passage first, type `@` to reference a file, or type `/` to find commands. If LaTeX fails to build, try **Compile & Repair** and review the suggestions before accepting them.

![Suggested edits in a sample project, with the LeafPair sidebar](./assets/readme/hero-light.png)

The local service only listens on `127.0.0.1`, and API keys are stored on your computer. When you use a remote model, your request may send project content to the provider you configured. [Privacy policy](https://drfanghaiz.github.io/leafpair-site/privacy.html#en) · [Report a problem](https://github.com/DrFanghaiz/leafpair-site/issues)

LeafPair is based on [OniReimu/Ageaf](https://github.com/OniReimu/Ageaf) (MIT). Third-party notices are in `THIRD_PARTY_NOTICES.md` in the release bundle.
