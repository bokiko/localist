<p align="center">
  <img src="assets/logo.png" alt="Localist — local AI, made simple" width="520">
</p>

# Localist

> **Run AI on your own machine.** Pick your hardware, install one tool, chat with a model that fits — this page gets a beginner there in about 15 minutes.

![Last updated](https://img.shields.io/github/last-commit/bokiko/localist?label=updated)
![Stars](https://img.shields.io/github/stars/bokiko/localist)
![Code: MIT](https://img.shields.io/badge/code-MIT-green)
![Content: CC--BY--4.0](https://img.shields.io/badge/content-CC--BY--4.0-blue)

<p align="center">
  <a href="https://medium.com/p/dadded1dda24">Backstory</a> ·
  <a href="https://x.com/bokiko">Follow updates on X</a>
</p>

Localist is a beginner-first guide, not another giant tool list. You start from the
machine you already own, follow one guide, and skip the other 50 options. And it
doesn't rot: a pipeline — not vibes — refreshes the
[Fresh updates](#-fresh-updates) section every morning, and we review and prune
stale recommendations instead of hoarding them.

**Jump to:** [Start here](#-start-here--pick-your-hardware) ·
[The essentials](#-the-essentials) · [Fresh updates](#-fresh-updates) ·
[Glossary](guides/glossary.md) · [Contributing](#-contributing)

**Not sure what hardware you have?** → [Work it out in two questions](guides/start-here.md)
· **Something not working?** → [Troubleshooting](guides/troubleshooting.md)

---

## 🚀 Start here — pick your hardware

Don't read everything. Find your row, follow one guide, and you'll be chatting with a
local model in under 15 minutes.

<p align="center">
  <img src="assets/steps.jpg" alt="Four steps: identify your hardware, install one tool, download one model that fits, start chatting" width="680">
</p>

| I have… | Your guide |
|---|---|
| **An NVIDIA GPU** (any GeForce RTX) | [NVIDIA GPU path](guides/nvidia-gpu.md) |
| **A Mac with Apple Silicon** (M-series) | [Mac path](guides/mac-apple-silicon.md) |
| **An AMD GPU** (Radeon RX) | [AMD GPU path](guides/amd-gpu.md) |
| **Just a laptop / no GPU** | [CPU-only path](guides/cpu-only.md) |
| **A mini PC or home server** | [CPU-only path](guides/cpu-only.md) — or the [NVIDIA path](guides/nvidia-gpu.md) if it has a GPU |
| **No idea what I have** | [Start here](guides/start-here.md) |

Everything here can run locally; many paths work offline after setup, and your
prompts stay on your machine unless you connect a cloud service.

**Stuck partway?** [Troubleshooting](guides/troubleshooting.md) covers the handful of
things that actually go wrong — including *"where do I type this command?"*, how to
stop the chat, and how to start it again tomorrow.

---

## 🧰 The essentials

One opinionated pick per category. Alternatives are inside each entry — but if
you're new, just take the pick and move on.

**Which tool first?** Want clicks? Start with LM Studio. Comfortable with one
command? Start with Ollama. You do not need both.

| Category | Our pick | Why this one |
|---|---|---|
| **Model runner** | [Ollama](https://github.com/ollama/ollama) | One command to install, one to run a model. The de-facto beginner standard. |
| **Desktop app** | [LM Studio](https://lmstudio.ai) | Point-and-click everything: browse, download, and chat with models. No terminal needed. |
| **Web UI** | [Open WebUI](https://github.com/open-webui/open-webui) | ChatGPT-style interface on top of Ollama. Multi-user, chat with your documents, voice. |
| **Chat models** | [Qwen3 family](https://ollama.com/library/qwen3) | Strong at every size, tiny to huge. Which size fits you → [choosing models](guides/choosing-models.md). |
| **Coding models** | [Qwen Coder](https://ollama.com/library/qwen3-coder) | Same idea, meaningfully better at code. Pairs with the coding agent below. |
| **Coding agent** | [OpenCode](https://github.com/anomalyco/opencode) | Most popular open-source coding agent; points at your local models. |
| **Image generation** | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Node-based, runs every major open image model. Steeper curve, unmatched power. |
| **Chat with your docs** | [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Point it at a folder and a local model — done. |
| **Speech-to-text** | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Fast local transcription on any hardware. |
| **Text-to-speech** | [Piper](https://github.com/OHF-Voice/piper1-gpl) | Fast, natural offline voices — runs even on a Raspberry Pi. |

When you outgrow beginner tools, [llama.cpp](https://github.com/ggml-org/llama.cpp)
is the engine worth learning — it's what most of the tools above are built on.

The full curated set (with licenses, hardware fit, and honest caveats) lives in
[`data/curated.yml`](data/curated.yml) — it's the single source of truth these
picks come from.

---

## 🔥 Fresh updates

New projects and tool releases from the past week, refreshed daily by the pipeline.
*Pipeline-surfaced projects are not curated recommendations. Start with the
Essentials table above if you want the trusted beginner picks.*

<!-- NEWS:START -->
*Updated 2026-12-21*

**🆕 New & active projects**
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) — Our Free Model (OFM) 本地 AI 模型网关：接入 DeepSeek、Kimi、GLM、Qwen 等免费与自有账号渠道，提供 DSH 插件、独立服务、Windows/macOS 桌面端、扩展市场与本地工坊，统一 OpenAI 兼容接口、多账号池、智能路由、用量统计和自更新。Local AI gateway for DeepSeek Harness, standalone · ⭐ 99807
- [jesdga95/basalt](https://github.com/jesdga95/basalt) — Local inference engine optimized for NVIDIA Blackwell · ⭐ 8430
- [pibotspace/PiBot](https://github.com/pibotspace/PiBot) — Tell Pi what you need: a local-first AI agent team works on your own computer (macOS, Windows, Linux) and asks before anything risky, even from your phone. Group chats, Claude Code & Codex as Bots, · ⭐ 993
- [saadkamal/opensky](https://github.com/saadkamal/opensky) — The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper. · ⭐ 892
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) — Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Linux — real-time voice, click-through screen annotation, read-only by default, BYOK (Qwen, Gemini Live, OpenAI, Ollama) & · ⭐ 415

**📦 Tool releases**
- [ComfyUI v0.49.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.49.0) — ACE Music V1 Flash Seemless Tiling nodes that work on many modern models to generate seemless textures. Use the "Seemless Tiling" and "Seemless Tiling (VAE)" nodes. Supported model families: Flux,
- [llama.cpp v1.2.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) — Overview llama.cpp v1.2.0 adds clef-2, Cohere Transcribe 2.0, NVIDIA Nemotron 3.5 Decision 8B BF16 and DSpark drafts for Spark 2.5, renames Kolibri to Bienenelfe, and extends the MoE cache with
- [Ollama v0.40.23](https://github.com/ollama/ollama/releases/tag/v0.40.23) — Nemotron 3.5 Decision 8B NVIDIA's [nemotron-3.5-decision]( is now supported locally in Ollama. It is NVIDIA's first open decision model. It takes text and returns choices, yes/no probabilities and
- [Open WebUI v0.14.1](https://github.com/open-webui/open-webui/releases/tag/v0.14.1) — Added **Saved artifacts.** Ask the assistant to build an interactive page, or choose 'Save' on an HTML preview to keep it in Library > Artifacts. You can attach it to another chat or restore an
- [Ollama v0.40.24](https://github.com/ollama/ollama/releases/tag/v0.40.24) — MolmoWeb2 Ai2's [molmoweb2]( is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.
- [Open WebUI v0.14.2](https://github.com/open-webui/open-webui/releases/tag/v0.14.2) — Added **Folders connected to machines.** When you open a folder with a machine and no preset model, you can start typing while Open WebUI looks for coding agents. In a test where that lookup took 2.5
- [Open WebUI v0.14.3](https://github.com/open-webui/open-webui/releases/tag/v0.14.3) — Added **Chat controls.** When the machine and working directory labels don’t fit beside the message box, you can find both controls in the “+” menu. Choosing a setting under Tool Permissions returns
- [Ollama v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25) — mlxrunner: draft the next block behind a lone verification mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import
- [LM Studio 1.2.7](https://lmstudio.ai/changelog/bionic-v1.2.7)
- [KoboldCpp v1.127](https://github.com/LostRuins/koboldcpp/releases/tag/v1.127) — **NEW:** Added support from upstream for various new textgen models, including [Muse Glimmer 1.5 30B]( and [Mistral NemoChonk Nano 95BA7B]( **NEW:** Added optional `.srt` transcription option
<!-- NEWS:END -->

[Full news archive →](news/)

---

## 📚 New to all of this?

Don't know what hardware you have? [Start here](guides/start-here.md) works it out in
two questions, and tells you what a local model will and won't do well before you
spend time on it.

The [glossary](guides/glossary.md) explains every term you'll bump into —
GGUF, quantization, weights, context window, VRAM, tokens/sec — in plain words.
And [choosing models](guides/choosing-models.md) answers the #1 question:
*which model size actually fits my machine?*

When something doesn't work, [troubleshooting](guides/troubleshooting.md) is organised
by what you see on screen — not by what went wrong underneath.

## 🤝 Contributing

Found a great tool? Spotted a dead project? Open an issue —
[suggest a tool](https://github.com/bokiko/localist/issues/new?template=suggest-tool.yml) ·
[report a stale entry](https://github.com/bokiko/localist/issues/new?template=report-stale.yml).
If a link, download, or command looks unsafe or compromised, report it privately
through [SECURITY.md](SECURITY.md) instead of a public issue.
See [CONTRIBUTING.md](CONTRIBUTING.md) for the ground rules.

## 📄 License

- Code and scripts: [MIT](LICENSE)
- Guides and written content: [CC-BY-4.0](LICENSE-CONTENT)
