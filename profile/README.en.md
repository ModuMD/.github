<div align="center">

<img src="assets/logo-96.png" width="72" alt="Modu logo">

# Modu 默讀

**Silent as you read, undisturbed as you write.**<br>
The minimal Markdown viewer &amp; editor. Double-click and it's open, as fast as Notepad.

[**⬇ Download for Windows (~10 MB)**](https://github.com/ModuMD/modu-release/releases/latest/download/Modu_x64-setup.exe)
&nbsp;·&nbsp;
[Website](https://modumd.github.io/en/)
&nbsp;·&nbsp;
[Report an issue](https://github.com/ModuMD/modu-release/issues)
&nbsp;·&nbsp;
[**中文**](https://github.com/ModuMD)

<sub>Windows 10 / 11 · Free · <a href="https://github.com/ModuMD/modu-release/releases">All releases</a></sub>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/shot-en-dark.webp">
  <img src="assets/shot-en-light.webp" width="760" alt="Modu main window: file tree on the left, rendered Markdown on the right">
</picture>

</div>

## See it in action

- **Opens as fast as Notepad** (left): double-click `README.md` in Explorer and the rendered page appears in about 0.12 s.
- **Take a screenshot, press Ctrl+V** (right): the clipboard image is saved into the folder and linked at the cursor.

<img src="assets/startup-en.webp" width="380" alt="Double-clicking README.md in Explorer opens Modu instantly"><img src="assets/paste-en.webp" width="380" alt="Pressing Ctrl+V in Modu saves the screenshot and inserts it into the document">

## Why Modu

| Feature | Details |
|---|---|
| ⚡ **Instant** | A `.md` file is on screen about 0.12 s after a double-click; the app is ~10 MB, with no bundled browser engine |
| ✍️ **Four modes** | Preview, live edit, source, and split view (scroll-synced) |
| 🧮 **Everything you need** | Mermaid diagrams, KaTeX math, syntax highlighting, tables, task lists, footnotes |
| 📂 **Folders too** | Sidebar file tree and full-text search; links update when files move |
| 🈶 **Respects your files** | Keeps the original encoding (Big5 included) and line endings |
| 🌏 **8 interface languages** | 繁中, 简中, English, 日本語, 한국어, Deutsch, Français, Español |

**Platforms:** Windows 10 / 11 · macOS version in development

## Repositories

| Repo | What's inside |
|---|---|
| [modu-release](https://github.com/ModuMD/modu-release) | Installers, releases, and issue tracking |
| [ModuMD.github.io](https://github.com/ModuMD/ModuMD.github.io) | Source of the website [modumd.github.io](https://modumd.github.io/en/) |

<sub>Modu is built with [Tauri 2](https://tauri.app/), shown in the system WebView, with Markdown rendered by a Rust backend.</sub>
