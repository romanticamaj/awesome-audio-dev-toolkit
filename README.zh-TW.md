<div align="center">

# 🎛️ Awesome 音訊開發與 DAW

**開源 DAW、DSP 效果器程式碼、外掛框架（JUCE、Web Audio）與音訊程式設計資源**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-16-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/更新-2026--12--07-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[English](README.md)

</div>

**依任務索引、機器可讀**的開源工具地圖。每筆資料都對照原始來源驗證過，附授權與 agent 支援資訊，並每週從 GitHub API 自動更新。資料檔：[`data/tools.json`](data/tools.json)。

> 屬於 **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)**——Gary Hsieh（[@romanticamaj](https://github.com/romanticamaj)）策展的 awesome 清單系列，共用同一套 schema 與審核流程： 🎬 [影片與動畫](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI 動態與設計 Skill](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [音樂生成](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [影像生成](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [聲音／TTS／語音控制](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agent 與基礎設施](https://github.com/romanticamaj/awesome-agent-toolkit)

## 目錄

- [我想要…](#want)
- [依任務分類](#by-task)
  - [DAW 與音訊編輯器](#task-daw)
  - [數位訊號處理](#task-dsp)
  - [外掛開發](#task-plugin)
  - [其他清單](#task-meta)
- [依製作階段](#by-stage)
- [觀察中與已淘汰](#watch)
- [圖例](#legend)
- [給 AI agent 用](#agents)
- [參與貢獻](#contributing)

<a id="want"></a>
## 我想要…

- **DAW 與音訊編輯器** — [DAW／音軌編曲軟體](#task-daw-app) (5) · [音訊編輯器與波形介面](#task-daw-editor) (1)
- **數位訊號處理** — [效果器（EQ、濾波、動態）](#task-dsp-effects) (2) · [合成器與樂理](#task-dsp-synthesis) (2)
- **外掛開發** — [外掛框架、範本與測試（JUCE、AAP）](#task-plugin-framework) (2)
- **其他清單** — [其他精選清單](#task-meta-collection) (4)

<a id="by-task"></a>
## 依任務分類

<a id="task-daw"></a>
### DAW 與音訊編輯器

<a id="task-daw-app"></a>
#### DAW／音軌編曲軟體

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [lmms](https://github.com/LMMS/lmms) | 應用程式 | 10.8k | ⚪ | — | 跨平台音樂製作軟體 |
| [soundcraft](https://github.com/storytold/soundcraft) | 應用程式 | 4.6k | 🟢 | — | 用純 Rust 從頭寫的開源 DAW |
| [openDAW](https://github.com/andremichelle/openDAW) | 應用程式 | 2.5k | 🟡 | — | 新一代網頁版 DAW |
| [radium](https://github.com/kmatheussen/radium) | 應用程式 | 1.1k | ⚪ | — | 圖形化音樂編輯器，新一代 tracker |
| [Device](https://github.com/devicedaw/device) | 應用程式 | 335 | 🟡 | — | 免費開源跨平台 DAW（Win／Mac／Linux）：即時 C++ 音訊引擎搭配 GPU 繪製的 Rust 介面 |

<a id="task-daw-editor"></a>
#### 音訊編輯器與波形介面

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [waveform-playlist](https://github.com/naomiaro/waveform-playlist) | 函式庫 | 1.7k | 🟢 | 📚 | 多軌 Web Audio 編輯與播放器，有波形預覽、cue、淡入淡出與音軌移動 |

<a id="task-dsp"></a>
### 數位訊號處理

<a id="task-dsp-effects"></a>
#### 效果器（EQ、濾波、動態）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [tuna](https://github.com/Theodeus/tuna) | 函式庫 | 1.8k | ⚪ | 📚 | Web Audio API 的音訊效果函式庫 |
| [ZL Limiter](https://github.com/ZL-Audio/ZLLimiter) | 外掛 | 45 | 🟡 | — | ZL Audio 開源免費跨平台母帶 limiter 外掛（Win／Mac／Linux），同系列另有 ZL Equalizer 與 ZL Compressor |

<a id="task-dsp-synthesis"></a>
#### 合成器與樂理

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Chimera Vocal Synth](https://github.com/jamesondh/chimera-vocal-synth) | 應用程式 | 4.2k | 🟢 | — | 物理建模人聲合成器（模擬肺、聲帶與聲道），Rust／WASM 寫成，可在瀏覽器執行也提供 VST3 外掛，無需取樣或神經網路 |
| [Walzer](https://github.com/DominikScholz/walzer) | 函式庫 | 852 | 🟢 | 📚 | 自稱「音訊界的 three.js」：用幾行 JavaScript 寫歌，透過約 350KB 的 Rust／WASM 引擎在瀏覽器或 app 即時播放 |

<a id="task-plugin"></a>
### 外掛開發

<a id="task-plugin-framework"></a>
#### 外掛框架、範本與測試（JUCE、AAP）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [pamplejuce](https://github.com/sudara/pamplejuce) | 範本 | 783 | 🟢 | — | JUCE 音訊外掛範本：JUCE 8、Catch2、Pluginval、macOS 公證、GitHub Actions |
| [DSP for Vibecoders](https://github.com/georgi/dsp-for-vibecoders) | 清單 | 150 | 🟢 | — | 《DSP for Vibecoders》開源手冊（44 頁 PDF／Markdown）：教你如何用 AI coding agent 寫出能上線的即時音訊軟體與外掛 |

<a id="task-meta"></a>
### 其他清單

<a id="task-meta-collection"></a>
#### 其他精選清單

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [awesome-musicdsp](https://github.com/olilarkin/awesome-musicdsp) | 清單 | 3.1k | ⚪ | — | 音樂 DSP 與音訊程式設計資源精選 |
| [OpenAudio](https://github.com/webprofusion/OpenAudio) | 清單 | 2.8k | ⚪ | — | 開源音訊軟體清單（應用程式、外掛與函式庫） |
| [awesome-audio-dsp](https://github.com/BillyDM/awesome-audio-dsp) | 清單 | 1.5k | ⚪ | — | 音訊 DSP 與外掛開發資源精選 |
| [awesome-juce](https://github.com/sudara/awesome-juce) | 清單 | 1.4k | 🟢 | — | JUCE 模組、範本與外掛精選 |

<a id="by-stage"></a>
## 依製作階段

| 階段 | 工具 |
|---|---|

<a id="watch"></a>
## 觀察中與已淘汰

_目前還沒有。_

<a id="legend"></a>
## 圖例

- **Agent：** 🤖 附 agent skill · 🔌 MCP 伺服器 · ⌨️ 指令列 · 📚 函式庫／API · 🧩 外掛設定檔（Claude／Codex／Cursor）
- **授權：** 🟢 寬鬆授權／公眾領域 · 🟡 Copyleft（GPL／AGPL／MPL） · 🟠 自訂授權：原始碼可見、模型授權或混合，請讀條款 · ⚪ 未標示 · ¹ 商用有條件
- **狀態：** 👀 觀察中 · 💤 超過 12 個月沒更新 · 🗄️ 已封存 · ⛔ 已淘汰（保留參考）
- **策展評語：** 🏛 官方出品 · 🎯 有獨特價值 · ⚖️ 邊緣（與基礎模型能力重疊）
- 🏠 清單維護者 Gary Hsieh 自己做的 · ⭐ GitHub 星數，每週更新 · 🤗 放在 Hugging Face

<a id="agents"></a>
## 給 AI agent 用

整份清單就是一個 JSON 檔，直接給 agent 讀，不用爬這個頁面。

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-audio-dev-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "daw.app") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · 每筆資料的 `tasks`、`interfaces`、`license.class`、`agent`、`usage` 都是固定欄位。

<a id="contributing"></a>
## 參與貢獻

想推薦新工具？到 hub repo 開一個 [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml)（清單選 `audio-dev`）。機器人會排進佇列，每一筆新增與移除都由真人在每週審核時決定，詳見 [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) 與 [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md)。

## 授權

清單資料與文字採 [CC0-1.0](LICENSE)。各專案有自己的授權，使用前請自行確認。

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-07. Do not edit by hand.</sub>
