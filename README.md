<div align="center">

# 🎛️ Awesome Audio Dev & DAW

**Open-source DAWs, DSP effect code, plugin frameworks (JUCE, Web Audio) and audio-programming resources.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-16-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/updated-2026--12--07-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[繁體中文](README.zh-TW.md)

</div>

A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries license and agent-readiness facts, and is refreshed weekly from the GitHub API. Data: [`data/tools.json`](data/tools.json).

> Part of **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)** — the family of awesome lists curated by Gary Hsieh ([@romanticamaj](https://github.com/romanticamaj)), one shared schema and review process: 🎬 [Video & Animation](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI Motion & Design Skills](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [Music Generation](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [Image Generation](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [Voice / TTS / Audio control](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agents & Agent Infra](https://github.com/romanticamaj/awesome-agent-toolkit)

## Contents

- [I want to…](#want)
- [Tools by task](#by-task)
  - [DAWs & editors](#task-daw)
  - [DSP](#task-dsp)
  - [Plugin development](#task-plugin)
  - [Meta](#task-meta)
- [By pipeline stage](#by-stage)
- [Watch & deprecated](#watch)
- [Legend](#legend)
- [For AI agents](#agents)
- [Contributing](#contributing)

<a id="want"></a>
## I want to…

- **DAWs & editors** — [DAWs / trackers](#task-daw-app) (5) · [Audio editors & waveform UIs](#task-daw-editor) (1)
- **DSP** — [Effects (EQ](#task-dsp-effects) (2) · [Synthesis & music theory](#task-dsp-synthesis) (2)
- **Plugin development** — [Plugin frameworks](#task-plugin-framework) (2)
- **Meta** — [Other curated lists](#task-meta-collection) (4)

<a id="by-task"></a>
## Tools by task

<a id="task-daw"></a>
### DAWs & editors

<a id="task-daw-app"></a>
#### DAWs / trackers

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [lmms](https://github.com/LMMS/lmms) | app | 10.8k | ⚪ | — | Cross-platform music production software |
| [soundcraft](https://github.com/storytold/soundcraft) | app | 4.6k | 🟢 | — | SoundCraft: an open-source, clean-room digital audio workstation (DAW) in pure Rust |
| [openDAW](https://github.com/andremichelle/openDAW) | app | 2.5k | 🟡 | — | openDAW is a next-generation web-based Digital Audio Workstation (DAW) |
| [radium](https://github.com/kmatheussen/radium) | app | 1.1k | ⚪ | — | A graphical music editor. A next generation tracker. |
| [Device](https://github.com/devicedaw/device) | app | 335 | 🟡 | — | Free, open-source cross-platform DAW with a real-time C++ audio engine and GPU-accelerated Rust UI. |

<a id="task-daw-editor"></a>
#### Audio editors & waveform UIs

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [waveform-playlist](https://github.com/naomiaro/waveform-playlist) | library | 1.7k | 🟢 | 📚 | Multitrack Web Audio editor and player with canvas waveform preview. Set cues, fades and shift multiple tracks in time. Record audio tracks or provide audio annotations. Export your mix to AudioBuffer |

<a id="task-dsp"></a>
### DSP

<a id="task-dsp-effects"></a>
#### Effects (EQ

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [tuna](https://github.com/Theodeus/tuna) | library | 1.8k | ⚪ | 📚 | An audio effects library for the Web Audio API. |
| [ZL Limiter](https://github.com/ZL-Audio/ZLLimiter) | plugin | 45 | 🟡 | — | Free, open-source cross-platform mastering limiter plugin (Windows, macOS, Linux) by ZL Audio. |

<a id="task-dsp-synthesis"></a>
#### Synthesis & music theory

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Chimera Vocal Synth](https://github.com/jamesondh/chimera-vocal-synth) | app | 4.2k | 🟢 | — | Physical-modeling vocal synthesizer (lungs, vocal folds, vocal tract) written in Rust/WASM for browser and VST3 — no samples or neural audio required. |
| [Walzer](https://github.com/DominikScholz/walzer) | library | 852 | 🟢 | 📚 | Live-coded audio synthesis ("the three.js of audio"): write songs in a few lines of JavaScript and play them in real time via a ~350 KB Rust/WASM engine. |

<a id="task-plugin"></a>
### Plugin development

<a id="task-plugin-framework"></a>
#### Plugin frameworks

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [pamplejuce](https://github.com/sudara/pamplejuce) | template | 783 | 🟢 | — | A JUCE audio plugin template. JUCE 8, Catch2, Pluginval, macOS notarization, Azure Trusted Signing, Github Actions |
| [DSP for Vibecoders](https://github.com/georgi/dsp-for-vibecoders) | list | 150 | 🟢 | — | Open-source 44-page handbook (PDF, LaTeX, Markdown) on engineering production-ready real-time audio software and DSP plugins with AI coding agents. |

<a id="task-meta"></a>
### Meta

<a id="task-meta-collection"></a>
#### Other curated lists

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [awesome-musicdsp](https://github.com/olilarkin/awesome-musicdsp) | list | 3.1k | ⚪ | — | A curated list of my favourite music DSP and audio programming resources |
| [OpenAudio](https://github.com/webprofusion/OpenAudio) | list | 2.8k | ⚪ | — | A list of open source audio software projects (Apps, Plugins and Libraries). Please contribute more links or open source your own plugins. |
| [awesome-audio-dsp](https://github.com/BillyDM/awesome-audio-dsp) | list | 1.5k | ⚪ | — | My curated list of audio DSP and plugin development resources (Github fork) |
| [awesome-juce](https://github.com/sudara/awesome-juce) | list | 1.4k | 🟢 | — | A curated list of JUCE modules, templates, plugins, oh my! |

<a id="by-stage"></a>
## By pipeline stage

| Stage | Tools |
|---|---|

<a id="watch"></a>
## Watch & deprecated

_Nothing here yet._

<a id="legend"></a>
## Legend

- **Agent:** 🤖 ships agent skill(s) · 🔌 MCP server · ⌨️ CLI · 📚 library / API · 🧩 plugin manifest (Claude / Codex / Cursor)
- **License:** 🟢 permissive / public domain · 🟡 copyleft (GPL/AGPL/MPL) · 🟠 custom: source-available, model licence or mixed — read terms · ⚪ not stated · ¹ commercial use conditional
- **Status:** 👀 watch · 💤 no push in 12+ months · 🗄️ archived · ⛔ deprecated (kept for reference)
- **Curator verdict:** 🏛 official (by the tool's authors) · 🎯 differentiated · ⚖️ borderline
- 🏠 made by the list maintainer (Gary Hsieh) · ⭐ GitHub stars, refreshed weekly · 🤗 Hugging Face-hosted

<a id="agents"></a>
## For AI agents

The whole list is one JSON file — point your agent at it instead of scraping this page.

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-audio-dev-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "daw.app") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · Every entry has `tasks`, `interfaces`, `license.class`, `agent` and `usage` fields.

<a id="contributing"></a>
## Contributing

New tool? Open a [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml) in the hub repo (pick list `audio-dev`). A bot queues it and a human approves every addition and removal in the weekly review — see [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) and [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md).

## License

List data and text: [CC0-1.0](LICENSE). Each listed project has its own license — check before use.

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-07. Do not edit by hand.</sub>
