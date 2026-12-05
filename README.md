# LeafPair for Overleaf

[English](./README.en.md)

LeafPair 在 Overleaf 里帮你改 LaTeX、查编译错误。建议会标出改了哪些行，你点接受后才写入文件。

**Windows x64 · Chrome / Edge**  
[下载 v0.3.6 完整包](https://github.com/DrFanghaiz/leafpair-site/releases/download/v0.3.6/LeafPair-v0.3.6-windows-x64.zip) · [极狐镜像](https://jihulab.com/DrFanghaiz/leafpair-downloads/-/releases/v0.3.6) · [更新说明与校验文件](https://github.com/DrFanghaiz/leafpair-site/releases/tag/v0.3.6)

## 安装

1. 把完整包解压到一个固定目录，例如 `D:\Apps\LeafPair`，双击 `Install.cmd`。首次安装需要联网。
2. 打开 `chrome://extensions` 或 `edge://extensions`，开启「开发者模式」，选择「加载已解压的扩展程序」，然后选中安装目录里的 `extension` 文件夹。
3. 打开 Overleaf 项目。如果项目已经打开，首次安装后刷新一次。在 LeafPair 侧栏点「启动并配对」，再到「设置 → 模型接入」选择已登录的 Codex CLI、Claude CLI，或添加自己的模型服务。

Windows 启动器尚未签名。运行前请核对下载来源和校验值。[完整安装指南与排障](https://drfanghaiz.github.io/leafpair-site/install.html#zh)

## 从 v0.3.5 升级

等当前任务结束，在旧安装目录运行 `Stop-LeafPair.cmd`。把 **v0.3.6 完整包**覆盖解压到同一目录，再运行 `Install.cmd`。打开浏览器扩展管理页，在原有 LeafPair 条目上点「重新加载」。

原配对、历史和草稿会随原有扩展条目保留。已打开的 Overleaf 项目无需刷新，侧栏会自行恢复。打开工具栏，确认扩展和本机服务都显示 `v0.3.6`。

## 在项目里怎么用

直接描述你想改的地方。可以先选中一段文字，或在输入框用 `@` 引用文件、用 `/` 找命令。编译出错时可以试「编译并修复」，先看建议，再决定要不要接受。

![示例项目里的修改对比与 LeafPair 侧栏](./assets/readme/zh/hero-light.png)

本机服务只监听 `127.0.0.1`，API 密钥保存在本机。使用远程模型时，模型请求可能把项目内容发送给你配置的服务商。[隐私政策](https://drfanghaiz.github.io/leafpair-site/privacy.html#zh) · [反馈问题](https://github.com/DrFanghaiz/leafpair-site/issues)

LeafPair 基于 [OniReimu/Ageaf](https://github.com/OniReimu/Ageaf)（MIT）。第三方许可见安装包内的 `THIRD_PARTY_NOTICES.md`。
