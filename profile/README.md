<div align="center">

<img src="assets/logo-96.png" width="72" alt="Modu logo">

# Modu 默讀

**讀時無聲，寫時無擾。**<br>
極簡 Markdown 閱讀器與編輯器，雙擊就開，像記事本一樣快。

[**⬇ 下載 Windows 版（約 10 MB）**](https://github.com/ModuMD/modu-release/releases/latest/download/Modu_x64-setup.exe)
&nbsp;·&nbsp;
[官網](https://modumd.github.io/)
&nbsp;·&nbsp;
[回報問題](https://github.com/ModuMD/modu-release/issues)
&nbsp;·&nbsp;
[**English**](https://github.com/ModuMD/.github/blob/main/profile/README.en.md)

<sub>Windows 10／11 · 免費 · <a href="https://github.com/ModuMD/modu-release/releases">所有版本</a></sub>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/shot-zh-dark-1280.webp">
  <img src="assets/shot-zh-light-1280.webp" width="760" alt="Modu 默讀的主視窗：左側檔案樹，右側渲染後的 Markdown 文件">
</picture>

</div>

## 實際操作

**雙擊速啟，就像開記事本**：在檔案總管雙擊 `README.md`，約 0.12 秒就看到內容。

<img src="assets/startup-zh.webp" width="760" alt="在檔案總管雙擊 README.md，Modu 立即開啟並顯示渲染後的文件">

**截圖之後，Ctrl+V 就好**：剪貼簿圖片自動存進資料夾，並在游標處插入圖片語法。

<img src="assets/paste-zh.webp" width="760" alt="截圖後在 Modu 按 Ctrl+V，圖片存檔並插入文件">

## 為什麼是 Modu

| 特色 | 說明 |
|---|---|
| ⚡ **秒開** | 雙擊 `.md` 約 0.12 秒就看到內容；執行檔約 10 MB，不自帶瀏覽器核心 |
| ✍️ **四種模式** | 檢視、即時編輯、原始碼、左右分割（捲動同步） |
| 🧮 **該有的都有** | Mermaid 圖表、KaTeX 數學、程式碼高亮、表格、任務清單、腳註 |
| 📂 **資料夾也行** | 側欄檔案樹、全文搜尋；移動檔案時自動更新連結 |
| 🈶 **尊重原檔** | 保留原本的編碼（含 Big5）和換行格式 |
| 🌏 **8 種介面語言** | 繁中、简中、English、日本語、한국어、Deutsch、Français、Español |

**平台：** Windows 10／11 · macOS 版開發中

## Repositories

| Repo | 內容 |
|---|---|
| [modu-release](https://github.com/ModuMD/modu-release) | 安裝程式與版本發佈、問題回報 |
| [ModuMD.github.io](https://github.com/ModuMD/ModuMD.github.io) | 官網 [modumd.github.io](https://modumd.github.io/) 的原始碼 |

<sub>Modu 以 [Tauri 2](https://tauri.app/) 打造，使用系統 WebView 顯示，Markdown 由 Rust 後端渲染。</sub>
