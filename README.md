<div align="center">

# 🤖 Awesome AI Tools

**A meticulously curated, community-driven directory of 300+ AI tools,
models, frameworks, and resources — refreshed December 2026.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![CI](https://github.com/shahedbd/awesome-ai-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/shahedbd/awesome-ai-tools/actions/workflows/ci.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last Updated](https://img.shields.io/badge/Updated-December%202026-blue.svg)](https://github.com/shahedbd/awesome-ai-tools/commits/main)
[![Tools Count](https://img.shields.io/badge/Tools-330%2B-orange.svg)](#contents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/shahedbd/awesome-ai-tools?style=social)](https://github.com/shahedbd/awesome-ai-tools/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/shahedbd/awesome-ai-tools?style=social)](https://github.com/shahedbd/awesome-ai-tools/network/members)

*If this list saves you time, please ⭐ star it — it helps others find it too.*

[**Explore by Category ↓**](#contents) · [**Model Selection Guide**](#-model-selection-guide) · [**Submit a Tool**](CONTRIBUTING.md) · [**Report an Issue**](https://github.com/shahedbd/awesome-ai-tools/issues)

</div>

---

## 🚀 Why This List?

Unlike generic AI directories, every entry here is:

- ✅ **Hand-picked** for quality and real-world usefulness
- ✅ **Actively maintained** — stale tools are removed and logged in [Removed & Renamed](#️-removed--renamed)
- ✅ **Annotated** with pricing, open-source status, and honest descriptions
- ✅ **Organized by use case**, not alphabetically — find what you need fast
- ✅ **Deduplicated** — each tool lives in one primary category, with "See also" cross-links

> **New here?** Start with [⭐ Editor's Picks](#-editors-picks--start-here) for the highest-impact tools, or the [🧭 Model Selection Guide](#-model-selection-guide) to choose an LLM.

---

## 🆕 What's New — December 2026

| Added / Changed | Category |
|---|---|
| **GPT-6.2 Astra & GPT-6.2 Sol** (Nov 17) — new OpenAI frontier + everyday models in ChatGPT, Codex, and API | Foundation Models |
| **Gemini 4 Carbon / Neon / Hydrogen** — Google's new tiered Gemini 4 lineup; Hydrogen built for fast agentic workflows | Foundation Models |
| **Amazon Ergo**, **MiniMax M4**, **GLM-5.4**, **Meta Muse Ember 1.1** | Foundation Models |
| **Qwen4-35B-A3B** — first model of the Qwen4 generation | Open-Weight Models |
| **Nano Banana 3** — Google's most precise image model yet | Image Generation |
| New coding agents: Gemini CLI, Jules, Antigravity, Kiro, Cline, Amp | AI Coding Tools |
| New agent SDKs: OpenAI Agents SDK, Claude Agent SDK, Google ADK, Microsoft Agent Framework, Pydantic AI | AI Agents |
| New section: **Agent Protocols** (MCP, A2A, AGENTS.md) | Developer Infrastructure |
| Benchmarks refreshed — saturated tests replaced; dead Papers with Code links removed | Benchmarks |
| ~20 duplicate entries consolidated; stale tools removed (see [log](#️-removed--renamed)) | Maintenance |

---

## ⭐ Editor's Picks — Start Here

The highest-impact tools across every category, hand-selected for quality.

| Tool | Category | Why It's Essential |
|---|---|---|
| [ChatGPT](https://chatgpt.com) | Chatbot | World's most popular AI assistant — GPT-6.2, agent mode, memory |
| [Claude](https://claude.com) | Chatbot | Best for long-form writing, reasoning, and document analysis |
| [Gemini](https://gemini.google.com) | Chatbot | Deepest integration with Google Workspace, Search, and Android |
| [Cursor](https://cursor.com) | Coding IDE | Best-in-class AI IDE — multi-file edits, codebase understanding |
| [Claude Code](https://code.claude.com/docs) | Coding Agent | Leading terminal-native autonomous coding agent |
| [Midjourney](https://midjourney.com) | Image Gen | Industry standard for artistic, high-quality image generation |
| [ElevenLabs](https://elevenlabs.io) | Voice/TTS | Most realistic voice synthesis and cloning available |
| [Perplexity AI](https://perplexity.ai) | Search | AI search with inline citations — best for research |
| [LangGraph](https://langchain-ai.github.io/langgraph/) | Agent Framework | De facto standard for stateful, production agent workflows |
| [Ollama](https://ollama.com) | Local Inference | Easiest way to run any LLM locally |
| [Suno AI](https://suno.com) | Music Gen | Generate complete songs from a text prompt |
| [n8n](https://n8n.io) | Automation | Open-source workflow automation with AI nodes |

---

## 🗺️ Legend

| Badge | Meaning |
|---|---|
| `#opensource` | 📖 Source code (or model weights) is publicly available |
| `#free` | 🆓 Has a meaningful free tier |
| `#selfhost` | 🖥️ Can be self-hosted on your own infrastructure |
| `#api` | 🔌 Provides a developer API |
| ⭐ Editor's Pick | Hand-selected for exceptional quality and wide recommendation |
| 🔥 Trending | Rapidly growing in popularity or recently launched |

---

## Contents

<details>
<summary>Click to expand full table of contents</summary>

- [🧭 Model Selection Guide](#-model-selection-guide)
- [🧠 Foundation Models & LLMs](#-foundation-models--llms)
- [💬 AI Chatbots & Assistants](#-ai-chatbots--assistants)
- [👩‍💻 AI Coding Tools](#-ai-coding-tools)
- [📝 AI Writing & Content](#-ai-writing--content)
- [🖼️ AI Image Generation](#️-ai-image-generation)
- [📽️ AI Video Generation](#️-ai-video-generation)
- [🎶 AI Audio, Voice & Music](#-ai-audio-voice--music)
- [🤖 AI Agents & Automation](#-ai-agents--automation)
- [🛠️ Developer Infrastructure](#️-developer-infrastructure)
  - [LLM APIs & Inference](#llm-apis--inference)
  - [Vector Databases](#vector-databases)
  - [LLM Frameworks & Orchestration](#llm-frameworks--orchestration)
  - [LLMOps & Observability](#llmops--observability)
  - [Model Deployment & Local Inference](#model-deployment--local-inference)
  - [Evaluation & Testing](#evaluation--testing)
  - [Model Context Protocol (MCP)](#model-context-protocol-mcp)
  - [Agent Protocols & Standards](#agent-protocols--standards)
- [🔍 AI Search & Research](#-ai-search--research)
- [📊 AI Productivity & Workspace](#-ai-productivity--workspace)
- [🎨 AI Design & Creative](#-ai-design--creative)
- [📣 AI Marketing & Sales](#-ai-marketing--sales)
- [🎧 AI Customer Service](#-ai-customer-service)
- [🏥 Domain-Specific AI](#-domain-specific-ai)
- [🛡️ AI Safety, Ethics & Governance](#️-ai-safety-ethics--governance)
- [✍️ Prompt Engineering](#️-prompt-engineering)
- [📚 Learning Resources](#-learning-resources)
- [📈 Benchmarks & Leaderboards](#-benchmarks--leaderboards)
- [🌐 Communities & Newsletters](#-communities--newsletters)
- [📋 Related Awesome Lists](#-related-awesome-lists)
- [🗑️ Removed & Renamed](#️-removed--renamed)
- [⭐ Star History](#-star-history)
- [🤝 Contributing](#-contributing)

</details>

---

## 🧭 Model Selection Guide

Not sure which model to pick? Start here, then validate on your own tasks — benchmarks rarely match real workloads.

| If you need… | Start with | Budget / Open alternative |
|---|---|---|
| Hardest reasoning & research | GPT-6.2 Astra, Claude Fable 5.1, Gemini 4 Carbon | DeepSeek-V4 Pro |
| Everyday coding & writing | GPT-6.2 Sol, Claude Opus 5.5, Gemini 4 Neon | Mistral Large 4, Qwen3 |
| Fast, cheap agent loops | Gemini 4 Hydrogen, GPT-6 Luna | DeepSeek-V4.1 Flash, Qwen4-35B-A3B |
| Very long documents (1M tokens) | Gemini 4 family, Claude Opus 5.5, Amazon Ergo | Llama 4 Scout |
| Local / on-device | — | Gemma 4, Qwen4-35B-A3B, gpt-oss-20b, Phi-4 |
| Real-time social data | Grok 4.7 | — |

---

## 🧠 Foundation Models & LLMs

The core large language models powering the AI ecosystem.

### Proprietary Frontier Models

| Model | Provider | Context Window | Key Strengths |
|---|---|---|---|
| 🔥 [GPT-6.2 Astra](https://openai.com/index/introducing-gpt-6-2-astra-sol/) | OpenAI | 1M+ | New flagship (Nov 2026) for the hardest projects — frontier reasoning, coding, multimodal |
| 🔥 [GPT-6.2 Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/) | OpenAI | 1M+ | Efficient, versatile model for everyday coding and writing |
| [GPT-6 Luna](https://developers.openai.com/api/docs/models) | OpenAI | 1.05M | Low-cost tier tuned for high-volume workloads |
| [Claude Opus 5.5](https://www.anthropic.com/claude/opus) | Anthropic | 1M | Frontier capability at 40% lower cost than Opus 5 (Sep 2026) |
| [Claude Fable 5.1](https://claude.com/product/overview) | Anthropic | 1M | Premium frontier line (Mythos family); Anthropic's capability ceiling |
| 🔥 [Gemini 4 Carbon](https://aistudio.google.com/docs/whats-new-gemini-4-neon) | Google | 1M | Top Gemini 4 tier for the hardest architecture, debugging, science, and security problems |
| 🔥 [Gemini 4 Neon](https://aistudio.google.com/docs/whats-new-gemini-4-neon) | Google | 1M | Balanced mid-tier between Hydrogen and Carbon (Nov 2026) |
| 🔥 [Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) | Google | 1M | Fast, cost-efficient, built for reliable agentic workflows |
| [Gemini 4 Argon](https://deepmind.google/technologies/gemini/) | Google | 1M | Long-context specialist with 1M-token output |
| 🔥 [Amazon Ergo](https://openrouter.ai/amazon/ergo-1.0) | Amazon | 1M | Amazon's new frontier model (Dec 2026), available via Bedrock and OpenRouter |
| [Grok 4.7](https://docs.x.ai/docs/models) | xAI | 500K | Most capable Grok yet; real-time X data, strong coding |
| [DeepSeek-V4.1 Flash / V4 Pro](https://api-docs.deepseek.com/) | DeepSeek | 1M | Frontier-class at a fraction of the price; vision support on Flash |
| [Muse Ember 1.1](https://ai.meta.com) | Meta | — | Latest model in Meta's Muse family, powering Meta AI (Dec 2026) |

### Rising Challengers

Fast-moving labs shipping competitive models at aggressive prices. Check each model card for license terms.

| Model | Provider | Released | Highlights |
|---|---|---|---|
| 🔥 [MiniMax M4](https://www.minimax.io) | MiniMax | Dec 2026 | Strong agentic and coding performance at low cost |
| 🔥 [GLM-5.4](https://z.ai) | Z.ai (Zhipu) | Nov 2026 | Competitive general model; GLM-5.3 Flash Cybersecurity variant also available |
| [Kimi K2](https://www.kimi.com) | Moonshot AI | 2025 | Trillion-parameter MoE with strong agentic tool use `#opensource` |

### Open-Weight Models

Publicly available weights — enabling local deployment, fine-tuning, and research.

| Model | Parameters | License | Highlights |
|---|---|---|---|
| 🔥 [Qwen4-35B-A3B](https://qwenlm.github.io/) | 35B (MoE, ~3B active) | See model card | First Qwen4-generation model (Dec 2026); laptop-friendly MoE `#opensource` |
| [Qwen3](https://qwenlm.github.io/) | 0.6B–235B | Apache 2.0 | Strong multilingual & coding `#opensource` |
| [Mistral Large 4](https://docs.mistral.ai/models/mistral-large-4-0) | 1.05T (MoE) | Open weights | European flagship, open weights since Oct 2026, 1M context `#opensource` |
| [Gemma 4](https://deepmind.google/models/gemma) | E2B–31B | Gemma ToS | Multimodal, mobile-friendly QAT variants `#opensource` 🔥 |
| [gpt-oss](https://openai.com/open-models/) | 20B / 120B | Apache 2.0 | OpenAI's open-weight reasoning models; 20B runs on consumer GPUs `#opensource` |
| [Llama 4 Scout / Maverick](https://llama.meta.com/) | 17B active, up to 400B+ total | Llama 4 Community | MoE, multimodal, up to 10M context (Scout) `#opensource` |
| [Mistral Small 4](https://mistral.ai/) | Mid-size | Apache 2.0 | Hybrid instruct / reasoning / coding in one efficient model `#opensource` |
| [Phi-4](https://azure.microsoft.com/en-us/products/phi) | 14B | MIT | Small but highly capable `#opensource` |

---

## 💬 AI Chatbots & Assistants

Consumer-facing AI assistants for everyday tasks, research, and conversation.

- ⭐ [ChatGPT](https://chatgpt.com) — The world's most popular AI assistant. Powered by GPT-6.2 with multimodal input, web browsing, agent mode, code execution, image generation, and persistent memory. `#free`
- ⭐ [Claude](https://claude.com) — Anthropic's assistant, praised for thoughtful long-form writing, nuanced reasoning, and safety. Excellent for document analysis and coding. `#free`
- ⭐ [Gemini](https://gemini.google.com) — Google's multimodal assistant with deep integration into Workspace, YouTube, and Search, powered by the Gemini 4 family. `#free`
- [Microsoft Copilot](https://copilot.microsoft.com) — Integrated across Windows, Microsoft 365, Bing, and Edge. `#free`
- [Grok](https://grok.com) — xAI's assistant with real-time X data access and strong STEM capabilities. `#free`
- [Meta AI](https://ai.meta.com) — Available across WhatsApp, Instagram, Facebook, and Messenger. Powered by the Muse model family. `#free`
- [Perplexity AI](https://www.perplexity.ai) — Search-first AI that cites sources inline. *See [AI Search](#-ai-search--research).* `#free`
- [Poe](https://poe.com) — Quora's multi-model platform: GPT, Claude, Gemini, Grok, and more in one interface. `#free`
- [HuggingChat](https://huggingface.co/chat) — Open-source chatbot powered by community models. `#opensource` `#free`
- [DeepSeek Chat](https://chat.deepseek.com) — DeepSeek's assistant, exceptional for coding and math. `#free`
- [Le Chat](https://chat.mistral.ai) — Mistral's fast, European-hosted assistant. `#free`
- [Kagi Assistant](https://kagi.com/assistant) — Privacy-first, ad-free AI assistant integrated with Kagi search.
- [Character.AI](https://character.ai) — Create and chat with custom AI personas. Popular for entertainment and roleplay. `#free`
- [Auferet](https://auferet.com) — AI game master for solo text adventures and tabletop RPGs that remembers your story and reads your own uploaded lore. `#free`
- [Pi](https://pi.ai) — Inflection AI's empathetic conversational assistant. `#free`

---

## 👩‍💻 AI Coding Tools

### AI-Powered IDEs & Editors

- ⭐ [Cursor](https://cursor.com) — AI-first fork of VS Code with best-in-class autocomplete, multi-file edits, background agents, and deep codebase understanding. `#free`
- ⭐ [Windsurf](https://windsurf.com) — Agentic IDE with the "Cascade" flow; now part of Cognition. `#free`
- [GitHub Copilot](https://github.com/features/copilot) — The most widely adopted AI coding assistant, now with an autonomous coding agent that opens PRs from issues. `#free`
- 🔥 [Google Antigravity](https://antigravity.google) — Google's agent-first IDE where multiple agents plan, code, and verify in parallel. `#free`
- 🔥 [Kiro](https://kiro.dev) — AWS's spec-driven agentic IDE that turns requirements into designs, tasks, and code. `#free`
- [JetBrains AI Assistant](https://www.jetbrains.com/ai/) — Native AI and the Junie agent across all JetBrains IDEs.
- [Zed](https://zed.dev) — High-performance editor with built-in AI and agent features. `#opensource` `#free`
- [Replit Agent](https://replit.com/ai) — Build and deploy full-stack apps from natural language in the browser. `#free`
- [Amazon Q Developer](https://aws.amazon.com/q/developer/) — AWS's AI coding assistant with deep AWS service integration. `#free`
- [Althar](https://github.com/AltharIDE/althar) — Desktop ADE that assigns requests to coding agents and routes their changes to another model for review. `#opensource`

### IDE Extensions

- [Cline](https://cline.bot) — Open-source autonomous coding agent for VS Code with plan/act modes and MCP support. `#opensource` `#free`
- [Roo Code](https://roocode.com) — Open-source VS Code agent with customizable modes. `#opensource` `#free`
- [Kilo Code](https://kilocode.ai) — Open-source agentic extension for VS Code and JetBrains. `#opensource` `#free`
- [Continue](https://continue.dev) — Open-source, model-agnostic assistant and CI agents for any IDE. `#opensource` `#free`

### Autonomous Coding Agents

- ⭐ [Claude Code](https://code.claude.com/docs) — Anthropic's terminal-based agentic coding tool. Highly configurable with hooks, subagents, and MCP; runs autonomously on complex tasks.
- ⭐ [Codex (OpenAI)](https://github.com/openai/codex) — OpenAI's agentic coding agent: an open-source terminal CLI plus a cloud agent in ChatGPT, now running GPT-6.2. `#opensource` `#free`
- ⭐ [OpenCode](https://github.com/anomalyco/opencode) — Open-source, model-agnostic coding agent for the terminal. Works with any LLM provider, local or cloud. `#opensource` `#free`
- 🔥 [Gemini CLI](https://github.com/google-gemini/gemini-cli) — Google's open-source terminal agent with a generous free tier. `#opensource` `#free`
- [Jules](https://jules.google) — Google's asynchronous coding agent that works on your GitHub repos in the cloud. `#free`
- [Amp](https://ampcode.com) — Sourcegraph's agentic coding tool for terminal and editor.
- [Devin](https://cognition.ai/devin) — Cognition's "AI software engineer" for end-to-end engineering tasks.
- [OpenHands](https://github.com/OpenHands/OpenHands) — Open-source platform for autonomous software agents. `#opensource` `#free` `#selfhost`
- [Aider](https://aider.chat) — Terminal-based AI pair programmer that edits code in your local git repo. `#opensource` `#free`
- [SWE-agent](https://swe-agent.com) — Princeton/Stanford's open-source agent that autonomously solves GitHub issues. `#opensource` `#free`
- [Plandex](https://plandex.ai) — Open-source terminal AI engine for complex, multi-file coding tasks. `#opensource` `#free`

### AI App Builders (Vibe Coding)

- ⭐ [v0](https://v0.dev) — Vercel's AI that generates production-ready React/Next.js apps from plain text. `#free`
- ⭐ [Bolt.new](https://bolt.new) — StackBlitz's full-stack AI builder that generates, runs, and deploys apps in the browser. `#free`
- [Lovable](https://lovable.dev) — Build full-stack web apps from a description. Integrates with Supabase and GitHub. `#free`
- [Google AI Studio Build](https://aistudio.google.com) — Prompt-to-app builder powered by Gemini. `#free`
- [Tempo Labs](https://tempolabs.ai) — AI-powered React app builder with visual editing and live preview.
- [Webcrumbs Frontend AI](https://webcrumbs.org) — Generate React components from screenshots or text descriptions. `#free`
- [Kleap](https://kleap.co/ai-website-generator) — AI website generator that builds a complete, editable website or app from a plain-language description. `#free`

### Code Review & Quality

- [CodeRabbit](https://coderabbit.ai) — AI-powered PR reviews with line-by-line feedback, summaries, and security checks. `#free`
- [Greptile](https://greptile.com) — AI code reviewer with full-codebase context.
- [PR-Agent](https://github.com/qodo-ai/pr-agent) — Open-source automated PR analysis and review tool. `#opensource` `#free`
- [Qodo](https://qodo.ai) — Generates meaningful tests and reviews code logic (formerly CodiumAI). `#free`
- [Sourcery](https://sourcery.ai) — Automated code review and refactoring. `#free`
- [Gito](https://gito.dev) — AI code reviewer for GitHub Actions, compatible with any LLM. `#free`

### Code Documentation

- [Mintlify](https://mintlify.com) — AI-powered documentation writer and hosting platform. `#free`
- [Swimm](https://swimm.io) — Keeps code documentation automatically in sync with your codebase.
- [DeepWiki](https://deepwiki.com) — Auto-generated, chat-enabled wikis for any public GitHub repo. `#free`

---

## 📝 AI Writing & Content

### General Writing Assistants

- ⭐ [Grammarly](https://grammarly.com) — Grammar, tone, clarity, and plagiarism checking across 500K+ apps and sites. `#free`
- [DeepL Write](https://www.deepl.com/write) — AI writing tool focused on clarity and natural style. `#free`
- [Wordtune](https://wordtune.com) — Rewrite and rephrase sentences with deep context awareness. `#free`
- [QuillBot](https://quillbot.com) — Paraphrasing, summarization, grammar checking, and citation tools. `#free`
- [Rytr](https://rytr.me) — Affordable AI writer with 20+ tones and 40+ use cases. `#free`
- [Writesonic](https://writesonic.com) — Long-form articles and landing pages with built-in SEO. `#free`

> *Marketing copy tools (Jasper, Copy.ai, Anyword) live in [AI Marketing & Sales](#-ai-marketing--sales).*

### SEO & Long-Form Content

- [Frase](https://frase.io) — Research, write, and optimize SEO content in one workflow.
- [Clearscope](https://clearscope.io) — Content optimization graded against top-ranking pages.
- [Screpy](https://screpy.com/) — AI-assisted SEO platform for technical audits, keyword tracking, Core Web Vitals, and editable article drafts.

> *See also: Surfer SEO, MarketMuse, and Semrush in [SEO & Content Strategy](#seo--content-strategy).*

### Summarization & Document AI

- ⭐ [NotebookLM](https://notebooklm.google.com) — Google's AI for chatting with your documents, with audio and video overviews. `#free`
- [Recall](https://www.getrecall.ai) — Summarize anything you read online and build a connected personal knowledge base. `#free`
- [ChatPDF](https://www.chatpdf.com) — Upload any PDF and ask questions about its content. `#free`
- [Gist AI](https://www.gistai.tech) — Summarize websites, YouTube videos, and PDFs. `#free`
- [SummarizAI](https://summarizai.ink) — Chrome extension that adds an AI summary, chapters, chat, and study flashcards to YouTube watch pages. `#free`

> *For scientific papers, see SciSpace in [AI Search & Research](#-ai-search--research).*

### Email Writing

- [Lavender](https://lavender.ai) — AI email coach that analyzes and improves reply rates for sales teams.

> *See also: Superhuman and Shortwave in [Email & Calendar](#email--calendar).*

---

## 🖼️ AI Image Generation

### Text-to-Image Models

- ⭐ [Midjourney](https://midjourney.com) — Industry standard for artistic, high-quality images. V8 delivers photorealism and style consistency.
- ⭐ 🔥 [Nano Banana 3 (Gemini Image)](https://gemini.google.com) — Google's newest and most precise image generation and editing model (Dec 2026), available in Gemini and via API. `#free` `#api`
- ⭐ [GPT-Image](https://platform.openai.com/docs/guides/images) — OpenAI's image model family (GPT-Image-2.5) in ChatGPT and the API. Excellent prompt adherence and text rendering. `#api`
- [Flux (Black Forest Labs)](https://bfl.ai) — State-of-the-art image generation and editing, with open-weight Dev variants. `#opensource` 🔥
- [Stable Diffusion 3.5](https://stability.ai) — Stability AI's open-weight model family. Run locally or via API. `#opensource`
- [Adobe Firefly](https://firefly.adobe.com) — Commercially safe generation trained on licensed content. `#free`
- [Ideogram](https://ideogram.ai) — Best-in-class text rendering within generated images. `#free`
- [Reve Image](https://reve.art) — Strong prompt adherence and photorealism. `#free`
- [Leonardo AI](https://leonardo.ai) — Fine-tuned models for game assets, concept art, and consistent characters. `#free`
- [Krea AI](https://krea.ai) — Real-time generation, multi-model access, and enhancement tools. `#free`
- [Playground AI](https://playground.ai) — AI image creator with multiple models and styles. `#free`
- [Seedream AI Studio](https://seedream4.video) — Independent third-party platform offering ByteDance's Seedream models with multi-reference image support. Not affiliated with ByteDance. `#free`

### Image Editing & Enhancement

- [Adobe Photoshop (AI)](https://adobe.com/photoshop) — Generative Fill, Remove, and Expand powered by Firefly and partner models.
- [ClipDrop](https://clipdrop.co) — Remove backgrounds, upscale, relight, and generate images. `#free`
- [Remove.bg](https://remove.bg) — Instant, accurate background removal. `#free`
- [Photoroom](https://photoroom.com) — Professional product photos from your phone. `#free`
- [Magnific AI](https://magnific.ai) — AI upscaling and creative enhancement.
- [ClearCrowds](https://www.clearcrowds.com) — AI photo cleanup for removing crowds, objects, shadows, glare, and product-photo distractions.
- [PhotoRestore.ai](https://photorestore.ai) — Restores old and damaged photos; repairs scratches and colorizes B&W images.
- [HairWow](https://www.gohairwow.com) — AI hairstyle, hair color, and beard try-on from one photo. `#free`
- [AI Clothes Changer](https://aiclotheschanger.net) — Browser-based virtual try-on that changes outfits on a photo. `#free`
- [Lensa](https://prisma-ai.com/lensa) — AI avatar and portrait enhancement app.

> *See also: Canva AI in [Graphic Design & Branding](#graphic-design--branding).*

### Specialized Image Tools

- [Headshot Pro](https://headshotpro.com) — Professional AI headshots from casual photos.
- [Narkis.ai](https://narkis.ai) — Trains a personal model on your selfies to produce professional headshots and dating-profile photos.
- [PhotoOmni](https://photoomni.com/en) — Passport and visa photos with country-specific checks for dimensions, background, and positioning.
- [EmptyRoom AI](https://emptyroomai.com) — AI virtual staging for real estate photos.
- [StockPhotoAI](https://stockphotoai.net) — Generate royalty-free stock photos on demand.
- [VectorArt.ai](https://vectorart.ai) — Create clean, scalable vector images with AI.
- [Civitai](https://civitai.com) — Community hub for sharing open image models and LoRAs. `#free`
- [OpenArt](https://openart.ai) — Search millions of AI images and prompts for inspiration. `#free`

---

## 📽️ AI Video Generation

### Text-to-Video & Video Generation

- ⭐ [Runway Gen-4.5](https://runway.com) — Professional-grade video generation and editing with state-of-the-art motion and prompt adherence.
- ⭐ [Google Veo 3.1](https://deepmind.google/technologies/veo/) — High-fidelity video with native audio, 1080p/4K output, and strong physics.
- 🔥 [Google Flow](https://labs.google/fx/tools/flow) — Google's AI filmmaking studio built on Veo, Imagen, and Gemini, with scene-level narrative control. `#free`
- 🔥 [Higgsfield](https://higgsfield.ai) — Cinematic video generation focused on character consistency and controllable camera movement.
- [Kling AI](https://klingai.com) — Kuaishou's video model with excellent motion quality and longer clips. `#free`
- [Hailuo AI (MiniMax)](https://hailuoai.video) — Strong motion consistency and character animation. `#free`
- [Luma Dream Machine](https://lumalabs.ai/dream-machine) — Fast, high-quality video from text or image inputs. `#free`
- [Pika](https://pika.art) — Quick, accessible video generation with style controls. `#free`
- [Pixverse](https://pixverse.ai) — Versatile video generation with effects and transitions. `#free`
- [Magic Hour](https://magichour.ai/products/image-to-video) — Animate a still image in the browser with an optional motion prompt. `#api`
- [ImagineClip](https://imagineclip.com) — Avatar clips, stylized scenes, and social-ready videos from prompts and images. `#free`
- [Seedance Now](https://seedancenow.com) — Independent multi-model video studio (Seedance, Kling, Wan); not affiliated with ByteDance. `#free`
- [Ideoy](https://ideoy.ai) — Remake viral meme videos from one selfie (image-to-video, 9:16). `#free`

### AI Video Editing & Production

- [Descript](https://descript.com) — Edit video by editing the transcript, with AI voices and captions. `#free`
- [CapCut](https://capcut.com) — AI video editor with auto-captions, effects, and templates. `#free`
- [Opus Clip](https://opus.pro) — Repurpose long videos into short clips automatically. `#free`
- [InVideo AI](https://invideo.io) — Turn scripts into polished videos with AI voiceovers and stock footage. `#free`
- [Captions](https://captions.ai) — AI video creator with auto-captions, eye-contact correction, and translation.
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) — Local-first CLI and MCP toolkit for agent-driven video production with editable `plan.json` timelines. `#opensource` `#free`

### AI Avatars & Presenters

- [HeyGen](https://heygen.com) — AI avatar videos with realistic lip-sync in 175+ languages.
- [Synthesia](https://synthesia.io) — Corporate training and explainer videos with AI presenters.
- [D-ID](https://d-id.com) — Animate photos and create talking avatar videos.

---

## 🎶 AI Audio, Voice & Music

### Text-to-Speech & Voice Cloning

- ⭐ [ElevenLabs](https://elevenlabs.io) — Ultra-realistic voice synthesis, cloning, and conversational voice agents in 70+ languages. `#free` `#api`
- [Cartesia](https://cartesia.ai) — Ultra-low-latency TTS for real-time conversational apps. `#api`
- [Murf AI](https://murf.ai) — Professional voiceover platform with 120+ AI voices. `#free`
- [Play.ht](https://play.ht) — Realistic text-to-speech with custom voice cloning. `#free`
- [Resemble AI](https://resemble.ai) — Real-time synthesis and enterprise voice cloning with deepfake detection.
- [Microsoft Azure Neural TTS](https://azure.microsoft.com/en-us/products/ai-services/text-to-speech) — Enterprise-grade, 400+ voices, 140+ languages.
- [LMNT](https://lmnt.com) — Fast, expressive voice synthesis API for developers.
- [Kokoro](https://github.com/hexgrad/kokoro) — Lightweight, high-quality open-source TTS model. `#opensource` `#free`

### Speech-to-Text & Transcription

- [Whisper](https://github.com/openai/whisper) — OpenAI's open-source speech recognition model. `#opensource` `#free`
- [AssemblyAI](https://assemblyai.com) — Transcription API with diarization, sentiment, and summarization.
- [Deepgram](https://deepgram.com) — Real-time and batch transcription with very low latency.
- [Rev AI](https://rev.ai) — Automated and human-verified transcription.

> *Meeting transcription (Otter, Fireflies, Fathom) lives in [Meeting Assistants](#meeting-assistants).*

### AI Music Generation

- ⭐ [Suno AI](https://suno.com) — Complete songs with vocals and full instrumentation from a text prompt. `#free`
- ⭐ [Udio](https://udio.com) — High-quality music generation with fine-grained style control. `#free`
- [Stable Audio 3.0](https://stability.ai/stable-audio) — Stability AI's open-weight music and SFX family, trained on licensed data. `#free`
- [AIVA](https://aiva.ai) — AI composer for classical, cinematic, and custom music. `#free`
- [Soundraw](https://soundraw.io) — Royalty-free music customized by mood, genre, and length. `#free`
- [Beatoven.ai](https://beatoven.ai) — Music tailored for video and podcast content. `#free`
- [Mubert](https://mubert.com) — Real-time generative music streams. `#free`
- [MusicGen](https://audiocraft.metademolab.com/) — Meta's open-source music generation model. `#opensource` `#free`

### Audio Enhancement

- [Adobe Podcast Enhance](https://podcast.adobe.com/enhance) — Remove background noise and enhance voice quality. `#free`
- [Krisp](https://krisp.ai) — Real-time noise cancellation for calls and recordings. `#free`
- [Auphonic](https://auphonic.com) — Automated audio post-production for podcasts. `#free`
- [QuietTake Noise Remover](https://noiseremover.site/) — Browser-local RNNoise speech cleanup with WAV export; no upload or signup (≤50 MB, ≤5 min). `#free`

---

## 🤖 AI Agents & Automation

### Agent Frameworks & SDKs

- ⭐ [LangGraph](https://langchain-ai.github.io/langgraph/) — Build stateful, multi-actor agent workflows as graphs, with durable execution and human-in-the-loop. `#opensource` `#free`
- ⭐ [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — Lightweight framework for multi-agent workflows with handoffs, guardrails, and tracing. `#opensource` `#free`
- ⭐ [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview) — The harness behind Claude Code, packaged for building your own agents. `#opensource` `#free`
- [Google ADK](https://google.github.io/adk-docs/) — Google's Agent Development Kit for multi-agent systems, with native A2A support. `#opensource` `#free`
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) — Successor that unifies AutoGen and Semantic Kernel for .NET and Python. `#opensource` `#free`
- [CrewAI](https://crewai.com) — Role-based multi-agent collaboration with task delegation. `#opensource` `#free`
- [Pydantic AI](https://ai.pydantic.dev) — Type-safe Python agent framework from the Pydantic team. `#opensource` `#free`
- [Agno](https://agno.com) — High-performance multimodal agents with memory and knowledge (formerly Phidata). `#opensource` `#free`
- [smolagents](https://github.com/huggingface/smolagents) — Hugging Face's minimal library for code-writing agents. `#opensource` `#free`
- [Mastra](https://mastra.ai) — TypeScript-native agent framework with workflows, memory, and integrations. `#opensource` `#free` 🔥
- [VoltAgent](https://voltagent.dev) — TypeScript framework for agents with tools, memory, and observability. `#opensource` `#free`

> *General LLM frameworks (LangChain, LlamaIndex, Haystack, DSPy) live in [LLM Frameworks & Orchestration](#llm-frameworks--orchestration).*

### Agent Memory

- [Mem0](https://mem0.ai) — Universal memory layer that gives agents persistent, personalized memory. `#opensource` `#free`
- [Letta](https://letta.com) — Stateful agents with self-editing long-term memory (formerly MemGPT). `#opensource` `#selfhost`
- [Zep](https://getzep.com) — Temporal knowledge-graph memory for agents. `#opensource`

### No-Code Agent Builders

- [Dify](https://dify.ai) — Open-source LLM app platform with a visual workflow builder. `#opensource` `#free` `#selfhost`
- [Flowise](https://flowiseai.com) — Drag-and-drop builder for LLM apps and agents. `#opensource` `#free` `#selfhost`
- [Langflow](https://langflow.org) — Visual framework for multi-agent and RAG applications. `#opensource` `#free`
- [OpenAI AgentKit](https://openai.com/index/introducing-agentkit/) — Visual Agent Builder plus ChatKit for embedding agents in products.
- [Botpress](https://botpress.com) — Enterprise chatbot and agent builder. `#free`
- [Voiceflow](https://voiceflow.com) — Design and deploy conversational agents without code. `#free`
- [Stack AI](https://stack-ai.com) — No-code AI workflow builder for enterprise. `#free`

### Workflow Automation

- ⭐ [n8n](https://n8n.io) — Open-source workflow automation with AI agent nodes and self-hosting. `#opensource` `#free` `#selfhost`
- ⭐ [Zapier](https://zapier.com) — Connect 8,000+ apps with AI-powered automation and agents. `#free`
- [Make](https://make.com) — Visual automation with advanced data transformation and AI agents. `#free`
- [Lindy](https://lindy.ai) — AI-native automation for multi-step business workflows. `#free`
- [Gumloop](https://gumloop.com) — Drag-and-drop AI workflow builder. `#free`
- [Relay.app](https://relay.app) — Human-in-the-loop automation with AI steps. `#free`

### Computer Use & Browser Agents

- ⭐ [ChatGPT Agent](https://chatgpt.com) — OpenAI's agent mode with its own virtual computer for web tasks (replaced Operator).
- 🔥 [ChatGPT Atlas](https://chatgpt.com/atlas) — OpenAI's AI-native browser with built-in agent mode.
- 🔥 [Perplexity Comet](https://www.perplexity.ai/comet) — AI browser that can research and act across tabs. `#free`
- [Claude Computer Use](https://docs.claude.com/en/docs/agents-and-tools/tool-use/computer-use-tool) — Anthropic's API tool for controlling a desktop with Claude. `#api`
- [Browser Use](https://github.com/browser-use/browser-use) — Open-source library for AI browser automation. `#opensource` `#free`
- [Stagehand](https://github.com/browserbase/stagehand) — Browserbase's AI browser automation framework mixing code and natural language. `#opensource`
- [Browserbase](https://browserbase.com) — Headless browser infrastructure for agents.
- [Hyperbrowser](https://hyperbrowser.ai) — Browser infrastructure for agents with proxy and session management.
- [Notte](https://notte.cc) — Fast, reliable browser agent framework. `#opensource`
- [AgentQL](https://agentql.com) — Query language for agents to interact with web elements. `#free`

---

## 🛠️ Developer Infrastructure

### LLM APIs & Inference

| Provider | Models Available | Key Feature |
|---|---|---|
| [OpenAI API](https://platform.openai.com) | GPT-6.2 Astra/Sol, GPT-6 Luna, GPT-Image, Realtime | Industry standard, richest ecosystem |
| [Anthropic API](https://www.anthropic.com/api) | Claude Opus 5.5, Fable 5.1 | Best for coding, agents & safety-critical apps |
| [Google AI Studio / Vertex AI](https://ai.google.dev) | Gemini 4 Carbon/Neon/Hydrogen, Nano Banana 3 | 1M context, multimodal, Google Cloud |
| [Amazon Bedrock](https://aws.amazon.com/bedrock/) | Amazon Ergo, Claude, Llama, Mistral & more | Multi-vendor models inside AWS |
| [OpenRouter](https://openrouter.ai) | 400+ models | One API key for nearly every model, with price routing `#free` |
| [Groq](https://groq.com) | Llama, Qwen, gpt-oss & more | Ultra-fast inference via LPU hardware `#free` |
| [Cerebras](https://cerebras.ai) | Open-weight models | Wafer-scale ultra-fast inference `#free` |
| [Together AI](https://together.ai) | 100+ open models | Fast inference and fine-tuning for open models |
| [Fireworks AI](https://fireworks.ai) | Llama, Qwen, DeepSeek | Low-latency open model hosting |
| [Replicate](https://replicate.com) | 1000s of models | Run any model with a single API call `#free` |
| [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers) | Hub models | Serverless access to models across many providers `#free` |
| [Mistral API](https://mistral.ai/api) | Mistral Large 4, Devstral 2 | European provider, strong multilingual |
| [Cohere API](https://cohere.com) | Command A+, Embed, Rerank | RAG-optimized, enterprise focus |
| [Perplexity API](https://docs.perplexity.ai) | Sonar models | Web-grounded, real-time responses |
| [AI/ML API](https://aimlapi.com) | 100+ models | Unified API for many models `#free` |
| [CoderPlan](https://coderplan.ai) | Claude, GPT, Gemini, DeepSeek | OpenAI-compatible gateway for AI coding tools `#free` |

### Vector Databases

Essential for RAG, semantic search, and long-term AI memory.

| Database | Type | Best For |
|---|---|---|
| [Pinecone](https://pinecone.io) | Managed | Production RAG, serverless scaling `#free` |
| [Qdrant](https://qdrant.tech) | Open-source | High performance, Rust-based `#opensource` `#selfhost` |
| [Weaviate](https://weaviate.io) | Open-source | Hybrid search, built-in vectorizers `#opensource` `#selfhost` |
| [Milvus](https://milvus.io) | Open-source | Billion-scale vector search `#opensource` `#selfhost` |
| [Chroma](https://trychroma.com) | Open-source | Developer-friendly local setup `#opensource` `#selfhost` |
| [pgvector](https://github.com/pgvector/pgvector) | PostgreSQL ext. | Drop-in for existing Postgres users `#opensource` |
| [LanceDB](https://lancedb.com) | Open-source | Multimodal, embedded, serverless `#opensource` `#selfhost` |
| [Turbopuffer](https://turbopuffer.com) | Managed | Fast, cost-efficient at scale on object storage |

### LLM Frameworks & Orchestration

- ⭐ [LangChain](https://langchain.com) — Chains, tools, memory, and RAG integrations; the most widely adopted LLM framework. `#opensource` `#free`
- ⭐ [LlamaIndex](https://llamaindex.ai) — Data ingestion, indexing, document parsing, and agentic retrieval. `#opensource` `#free`
- [Haystack](https://haystack.deepset.ai) — Modular pipelines for RAG and production agents. `#opensource` `#free`
- [DSPy](https://dspy.ai) — Stanford's framework for *programming*, not prompting, language models. `#opensource` `#free`
- [Vercel AI SDK](https://ai-sdk.dev) — TypeScript toolkit for streaming AI apps and agents. `#opensource` `#free`
- [Instructor](https://python.useinstructor.com) — Structured LLM outputs with Pydantic validation. `#opensource`
- [Outlines](https://github.com/dottxt-ai/outlines) — Guaranteed JSON/regex structured generation. `#opensource`
- [Guidance](https://github.com/guidance-ai/guidance) — Constrain LLM output with templates. `#opensource`
- [LiteLLM](https://github.com/BerriAI/litellm) — Call 100+ LLM APIs in the OpenAI format; proxy with budgets and fallbacks. `#opensource` `#selfhost`

### LLMOps & Observability

Monitor, debug, and improve your LLM applications in production.

| Tool | Key Feature | Open Source |
|---|---|---|
| [Langfuse](https://langfuse.com) | LLM tracing, prompt management, evals | Yes |
| [LangSmith](https://smith.langchain.com) | Native LangChain/LangGraph tracing & evaluation | No |
| [Braintrust](https://braintrust.dev) | Evals, prompts, and dataset management | No |
| [Weights & Biases Weave](https://wandb.ai/site/weave) | Tracing and evals for LLM apps | Partial |
| [Arize AI](https://arize.com) | Production ML & LLM monitoring | No |
| [Phoenix (Arize)](https://phoenix.arize.com) | Open-source LLM tracing & evaluation | Yes |
| [Helicone](https://helicone.ai) | LLM proxy with logging & caching | Yes |
| [Portkey](https://portkey.ai) | LLM gateway with fallbacks & routing | Yes (gateway) |
| [Bifrost](https://github.com/maximhq/bifrost) | AI gateway with multi-provider routing, failover, caching, and MCP support | Yes |
| [Opik](https://comet.com/opik) | Open-source LLM evaluation & tracing | Yes |
| [Maxim AI](https://getmaxim.ai) | End-to-end LLM evaluation platform | No |

### Model Deployment & Local Inference

- ⭐ [Ollama](https://ollama.com) — The easiest way to run LLMs locally. One command to download and run a model. `#opensource` `#free`
- ⭐ [vLLM](https://vllm.ai) — High-throughput LLM serving with PagedAttention. `#opensource` `#free`
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — Run LLMs on CPU and GPU with minimal dependencies. `#opensource` `#free`
- [SGLang](https://github.com/sgl-project/sglang) — Fast serving framework for LLMs and VLMs. `#opensource` `#free`
- [LM Studio](https://lmstudio.ai) — Desktop app to discover, download, and run local LLMs. `#free`
- [Jan](https://jan.ai) — Open-source ChatGPT alternative that runs offline. `#opensource` `#free`
- [MLX](https://github.com/ml-explore/mlx) — Apple's array framework for efficient models on Apple silicon. `#opensource` `#free`
- [GPT4All](https://gpt4all.io) — Run LLMs locally on consumer hardware. `#opensource` `#free`
- [Text Generation WebUI](https://github.com/oobabooga/text-generation-webui) — Gradio-based UI for local LLMs. `#opensource` `#free`
- [TGI](https://github.com/huggingface/text-generation-inference) — Hugging Face's production inference server. `#opensource`
- [BentoML](https://bentoml.com) — Build and deploy ML services in Python. `#opensource`
- [TensorZero](https://tensorzero.com) — Open-source stack for production LLM apps with built-in optimization. `#opensource`

### Evaluation & Testing

- [Promptfoo](https://promptfoo.dev) — Test LLM prompts and agents with automated red-teaming. `#opensource` `#free`
- [DeepEval](https://deepeval.com) — LLM evaluation framework with 14+ metrics. `#opensource` `#free`
- [RAGAS](https://ragas.io) — RAG evaluation: faithfulness, relevance, and context recall. `#opensource` `#free`
- [Inspect AI](https://inspect.aisi.org.uk) — The UK AI Security Institute's framework for LLM and agent evaluations. `#opensource` `#free`
- [Evals (OpenAI)](https://github.com/openai/evals) — OpenAI's framework for evaluating LLM outputs. `#opensource` `#free`
- [Giskard](https://giskard.ai) — AI quality testing and vulnerability scanning. `#opensource` `#free`
- [PromptBench](https://github.com/microsoft/promptbench) — Microsoft's adversarial robustness suite. `#opensource` `#free`
- [Agent QA](https://github.com/vostride/agent-qa) — Source-available natural-language web and mobile app testing with CLI, dashboard, and MCP server. `#selfhost`

### Model Context Protocol (MCP)

MCP is an open standard, created by Anthropic, for connecting AI models to external tools and data. It's supported by OpenAI, Google, Microsoft, and most agent frameworks.

- [MCP Specification](https://modelcontextprotocol.io) — Official documentation and specification. `#opensource`
- [MCP Registry](https://registry.modelcontextprotocol.io) — Official community registry of public MCP servers. `#free`
- [MCP Servers (Reference)](https://github.com/modelcontextprotocol/servers) — Reference server implementations. `#opensource`
- [Smithery](https://smithery.ai) — MCP server registry and hosting marketplace. `#free`
- [ToolHive](https://toolhive.io) — Find and deploy MCP servers securely. `#free`
- [mcp-use](https://github.com/mcp-use/mcp-use) — Connect any LLM to MCP servers. `#opensource`
- [Xquik](https://github.com/Xquik-dev/x-twitter-scraper) — MCP server, API, and SDKs for X/Twitter data workflows. `#opensource` `#api`
- [npmscan](https://github.com/salemalem/npmscan-mcp-plugin) — Remote MCP server that checks npm packages for vulnerabilities, malware, and typosquats before an agent installs them. `#free` `#api`
- [AutoCat MCP](https://github.com/ij8055563-wq/Autocat-mec) — Zero-dependency MIT MCP server over stdio that lets an agent read public Solana data for any token: price, market cap, liquidity, mint and freeze authority, the RugCheck risk score, and plain-English explanations of 50 Solana errors, read-only with no API key and no wallet. `#opensource` `#free`

### Agent Protocols & Standards

Emerging open standards that let agents interoperate.

- [A2A (Agent2Agent) Protocol](https://a2a-protocol.org) — Open protocol, now under the Linux Foundation, for agents from different vendors to communicate and delegate tasks. `#opensource`
- [AGENTS.md](https://agents.md) — Simple open format for giving coding agents project instructions, supported by Codex, Cursor, Jules, and more. `#opensource`
- [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) — Folder-based format for packaging reusable instructions and scripts that agents load on demand. `#opensource`

---

## 🔍 AI Search & Research

- ⭐ [Perplexity AI](https://perplexity.ai) — AI search with inline citations and Deep Research. Best for research and fact-checking. `#free`
- [ChatGPT Deep Research](https://chatgpt.com) — Multi-step agentic research reports with citations.
- [Gemini Deep Research](https://gemini.google.com) — Google's research agent that browses hundreds of sources. `#free`
- [You.com](https://you.com) — AI search and research agents with multiple models. `#free`
- [Kagi](https://kagi.com) — Ad-free premium search with AI summaries.
- [Exa](https://exa.ai) — Semantic search API built for AI agents. `#free` `#api`
- [Tavily](https://tavily.com) — Search API optimized for LLM agents and RAG. `#free` `#api`
- [Phind](https://phind.com) — AI search engine for developers. `#free`
- [Elicit](https://elicit.com) — AI research assistant for literature reviews. `#free`
- [Consensus](https://consensus.app) — Answers extracted from scientific research. `#free`
- [SciSpace](https://typeset.io) — AI chat for scientific papers that explains math, tables, and figures. `#free`
- [Semantic Scholar](https://semanticscholar.org) — AI-powered academic search by Ai2. `#free`
- [Connected Papers](https://connectedpapers.com) — Visualize citation networks. `#free`
- [Sourcely](https://sourcely.net) — AI academic citation finder. `#free`
- [MemFree](https://memfree.me) — Open-source hybrid AI search for the web, bookmarks, and docs. `#opensource` `#free`
- [JournalCompass](https://journalcompass.com) — Bilingual search across 43K+ SCI/SSCI journals with quartiles, impact factors, and AI journal matching. `#free`

> *See also: NotebookLM in [Summarization & Document AI](#summarization--document-ai).*

---

## 📊 AI Productivity & Workspace

### Note-Taking & Knowledge Management

- ⭐ [Notion AI](https://notion.so/ai) — AI writing, Q&A, agents, and enterprise search inside Notion. `#free`
- [Obsidian + AI Plugins](https://obsidian.md) — Local-first notes with AI plugins (Smart Connections, Copilot). `#free`
- [Mem](https://mem.ai) — AI workspace that organizes notes by context.
- [Reflect](https://reflect.app) — AI note-taking with networked thought connections.
- [Screenpipe](https://screenpipe.com/) — Searchable local screen and audio history with API and MCP access for AI assistants. Source-available under a commercial license. `#api`
- [ReadGZH](https://readgzh.site) — Turns WeChat Official Account article URLs into pages AIs can read, with API/MCP. `#free` `#api`

> *See also: Recall in [Summarization & Document AI](#summarization--document-ai).*

### Meeting Assistants

- ⭐ [Otter.ai](https://otter.ai) — Real-time transcription, summaries, and action items. `#free`
- [Granola](https://granola.ai) — Bot-free AI notepad that enhances your own meeting notes.
- [Fireflies.ai](https://fireflies.ai) — AI notetaker for Zoom, Teams, and Meet. `#free`
- [Fathom](https://fathom.video) — Free AI meeting recorder with CRM sync. `#free`
- [tl;dv](https://tldv.io) — Record, transcribe, and summarize meetings. `#free`
- [MeetGeek](https://meetgeek.ai) — Meeting assistant with CRM integration. `#free`
- [Cogram](https://cogram.com) — Automatic meeting notes for architecture and construction teams.

### Email & Calendar

- [Superhuman](https://superhuman.com) — Fast email client with AI triage and reply drafting.
- [Shortwave](https://shortwave.com) — AI email assistant that summarizes threads and drafts replies. `#free`
- [SaneBox](https://sanebox.com) — AI email filtering and prioritization.
- [Reclaim AI](https://reclaim.ai) — AI calendar that protects focus time and auto-schedules. `#free`
- [Motion](https://usemotion.com) — AI planner that auto-schedules tasks and projects.

### Task & Project Management

- [Linear](https://linear.app) — Project management with AI triage and coding-agent integrations.
- [ClickUp AI](https://clickup.com/ai) — AI writing, agents, and automation in ClickUp. `#free`
- [Asana AI](https://asana.com/ai) — AI project management with AI Studio workflows.
- [Taskade](https://taskade.com) — Task management with autonomous agents. `#free`
- [Orkas](https://github.com/Orkas-AI/Orkas) — Open-source, local-first desktop AI workforce coordinated through one chat. `#opensource`

### Presentation & Slides

- [Gamma](https://gamma.app) — Presentations, documents, and sites from one prompt. `#free`
- [Beautiful.ai](https://beautiful.ai) — Smart slides with AI design and auto-layout.
- [SlidesAI](https://slidesai.io) — Generate Google Slides from text. `#free`

---

## 🎨 AI Design & Creative

### UI/UX Design

- ⭐ [Figma AI](https://figma.com/ai) — AI design generation, Figma Make prompt-to-app, and content tools.
- 🔥 [Google Stitch](https://stitch.withgoogle.com) — Google Labs' "vibe design" tool that generates multi-screen UI designs and prototypes from prompts or sketches; exports to Figma or code. `#free`
- [Uizard](https://uizard.io) — Turn sketches and screenshots into editable UI designs. `#free`
- [Framer AI](https://framer.com) — Build and publish websites with AI. `#free`
- [Locofy](https://locofy.ai) — Convert Figma designs to production React/Next.js code. `#free`
- [Roblox GUI Maker](https://robloxguimaker.dev) — Plan Roblox Studio ScreenGui layouts, HUDs, and Lua UI starter code with AI. `#free`

> *See also: v0 in [AI App Builders](#ai-app-builders-vibe-coding).*

### Graphic Design & Branding

- ⭐ [Canva AI](https://canva.com) — Magic Studio, AI image generation, and editing in the most popular design tool. `#free`
- [Adobe Express](https://express.adobe.com) — Quick design with Firefly AI. `#free`
- [Microsoft Designer](https://designer.microsoft.com) — AI graphic design with GPT-Image integration. `#free`
- [Napkin](https://napkin.ai) — Turn text into diagrams and infographics. `#free`
- [Looka](https://looka.com) — AI logo and brand identity generator.
- [Brandmark](https://brandmark.io) — AI logo design with brand kits.
- [Nor Canvas](https://norcanvas.com/) — Infinite-canvas workbench for combining AI images, text, and short videos.

### 3D Generation

- [Meshy AI](https://meshy.ai) — Text/image to game-ready 3D models. `#free`
- [Tripo3D](https://tripo3d.ai) — Fast, high-quality 3D generation. `#free`
- [Rodin (Hyper3D)](https://hyper3d.ai) — High-fidelity 3D generation for game pipelines.
- [Spline AI](https://spline.design) — 3D design with AI and web publishing. `#free`
- [Luma Genie](https://lumalabs.ai/genie) — 3D object generation from text. `#free`

---

## 📣 AI Marketing & Sales

### Content & Copywriting

- [Jasper](https://jasper.ai) — Enterprise content platform with brand voice controls, templates, and marketing agents.
- [Copy.ai](https://copy.ai) — GTM workflows, ad copy, and email sequences at scale. `#free`
- [Anyword](https://anyword.com) — Predictive performance scoring for marketing copy.
- [Phrasee (Jacquard)](https://phrasee.co) — AI-optimized email subject lines and brand copy for enterprises.
- [AdCreative.ai](https://adcreative.ai) — Conversion-optimized ad creatives at scale. `#free`
- [CreatorSkills](https://creatorskills.co) — Downloadable AI skills for content creators (YouTube scripting, sponsorship analysis) for Claude and ChatGPT.

### SEO & Content Strategy

- [Surfer SEO](https://surferseo.com) — Content optimization with real-time SERP analysis.
- [Semrush AI](https://semrush.com) — AI SEO, AI-search visibility tracking, and competitive research.
- [MarketMuse](https://marketmuse.com) — AI content strategy and topic authority.
- [NotFair](https://github.com/nowork-studio/NotFair) — Open-source Claude Code skills for SEO, Google Ads, and Meta Ads, connected to live data via Ads, Search Console, and GA4 MCPs. `#opensource`

### Social Media

- [Buffer AI](https://buffer.com) — AI-assisted social scheduling and content creation. `#free`
- [FeedHive](https://feedhive.io) — Social media management with performance prediction. `#free`
- [Taplio](https://taplio.com) — AI LinkedIn content creation and analytics.
- [Postwise](https://postwise.ai) — AI writer for X and LinkedIn posts.
- [SocialEcho](https://www.socialecho.cn/) — Cross-platform publishing, unified inbox with AI replies, listening, and analytics across 10 platforms. `#free`

### CRM & Sales Automation

- [HubSpot AI (Breeze)](https://hubspot.com/ai) — AI agents and data enrichment (formerly Clearbit) across HubSpot's hubs.
- [Salesforce Agentforce](https://salesforce.com/agentforce) — Autonomous AI agents across the Salesforce platform.
- [Clay](https://clay.com) — AI prospecting, enrichment, and personalized outreach.
- [Apollo](https://apollo.io) — Sales intelligence and engagement with AI workflows.

---

## 🎧 AI Customer Service

- ⭐ [Intercom Fin](https://fin.ai) — AI support agent that resolves a majority of queries across chat, email, and voice.
- [Sierra](https://sierra.ai) — Enterprise conversational AI agents for customer experience.
- [Decagon](https://decagon.ai) — AI customer support agents for enterprise.
- [Zendesk AI](https://zendesk.com/ai) — AI agents, ticket triage, and agent copilot.
- [Freshdesk (Freddy AI)](https://freshdesk.com) — Automated support, copilot, and analytics.
- [Ada](https://ada.cx) — AI customer service automation for enterprises.
- [Kustomer](https://kustomer.com) — AI-first CRM for customer service.
- [Tidio](https://tidio.com) — AI chatbot (Lyro) for e-commerce. `#free`
- [Crisp](https://crisp.chat) — Shared inbox with AI chatbot for small teams. `#free`
- [Helpshift](https://helpshift.com) — AI mobile and in-game support.
- [IrisAgent](https://irisagent.com) — AI support agent for Zendesk, Salesforce, Intercom, and Freshworks.
- [Manychat](https://manychat.com) — AI automation for Instagram DMs, WhatsApp, Messenger, and SMS. `#free`
- [Instant Reply](https://www.instantreply.co/) — AI inbox for Instagram, Messenger, and WhatsApp that answers from approved business details and hands off complex chats. `#free`

---

## 🏥 Domain-Specific AI

### Healthcare

- [Abridge](https://abridge.com) — Ambient AI documentation used by large health systems.
- [Nabla](https://nabla.com) — Ambient AI scribe for clinical notes.
- [Suki AI](https://suki.ai) — Voice-powered clinical documentation assistant.
- [DeepScribe](https://deepscribe.ai) — AI medical scribe.
- [OpenEvidence](https://openevidence.com) — AI medical search grounded in peer-reviewed literature, for clinicians. `#free`
- [Doximity GPT](https://doximity.com) — AI for physicians: notes, letters, and research. `#free`
- [Viz.ai](https://viz.ai) — AI care coordination for stroke and cardiovascular disease.
- [Ada Health](https://ada.com) — AI symptom checker. `#free`

> ⚠️ *Consumer health tools are not a substitute for professional medical advice.*

### Legal

- [Harvey AI](https://harvey.ai) — AI legal research and drafting for law firms.
- [CoCounsel (Thomson Reuters)](https://www.thomsonreuters.com/en/cocounsel) — AI legal assistant (formerly Casetext).
- [Lexis+ AI](https://lexisnexis.com) — LexisNexis's AI for legal research.
- [Spellbook](https://spellbook.legal) — AI contract drafting and review in Microsoft Word.
- [Ironclad AI](https://ironcladapp.com) — AI contract lifecycle management.
- [Darrow](https://darrow.ai) — AI for finding high-value litigation opportunities.

### Finance

- [Kensho (S&P Global)](https://kensho.com) — AI analytics for financial markets.
- [Hebbia](https://hebbia.com) — AI document analysis for finance and legal teams.
- [DataSnipper](https://datasnipper.com) — AI audit and financial analysis in Excel.
- [Fiscal.ai](https://fiscal.ai) — AI analysis of public company financials (formerly FinChat). `#free`
- [Ramp](https://ramp.com) — Corporate cards and AI expense management.
- [Trullion](https://trullion.com) — AI accounting and reporting automation.
- [DisconfirmAI](https://disconfirmai.com/en) — Investment research tool that looks for evidence *against* your thesis, with earnings research and alerts. `#free`

### Education

- ⭐ [Khanmigo](https://www.khanmigo.ai) — Khan Academy's AI tutor and teaching assistant, built around the Socratic method. `#free` for teachers
- [ChatGPT Study Mode](https://chatgpt.com) / [Gemini Guided Learning](https://gemini.google.com) — Step-by-step tutoring modes in mainstream assistants. `#free`
- [Duolingo Max](https://duolingo.com/max) — AI roleplay and explanations for language learning.
- [MagicSchool AI](https://magicschool.ai) — AI tools for teachers: lesson plans, rubrics, differentiation. `#free`
- [Quizlet AI](https://quizlet.com) — AI flashcards and adaptive study guides. `#free`
- [Coursera Coach](https://coursera.org) — AI learning assistance and recommendations.
- [Synthesis](https://synthesis.com) — AI math tutoring for kids.
- [MathGPT](https://mathssolvergpt.com/en) — Step-by-step AI math solver. `#free`

### Cybersecurity

- [CrowdStrike Falcon (Charlotte AI)](https://crowdstrike.com) — AI endpoint detection and agentic security analyst.
- [Darktrace](https://darktrace.com) — Self-learning AI for network threat detection.
- [SentinelOne Purple AI](https://sentinelone.com) — AI-driven endpoint protection and SOC analyst.
- [Snyk](https://snyk.io) — AI code security scanning and remediation. `#free`
- [GitHub Advanced Security](https://github.com/features/security) — CodeQL scanning with Copilot Autofix. `#free` for public repos
- [Protect AI](https://protectai.com) — AI/ML supply chain and model security.

---

## 🛡️ AI Safety, Ethics & Governance

### Safety Research Organizations

- [Anthropic Research](https://www.anthropic.com/research) — Constitutional AI, interpretability, and alignment research.
- [OpenAI Safety](https://openai.com/safety) — Alignment, red-teaming, and preparedness research.
- [Google DeepMind Safety](https://deepmind.google/about/responsibility-safety/) — Technical AI safety and frontier safety framework.
- [UK AI Security Institute](https://www.aisi.gov.uk) — Government-led frontier AI evaluation (formerly AI Safety Institute).
- [METR](https://metr.org) — Independent evaluations of autonomous AI capabilities.
- [Center for AI Safety](https://safe.ai) — Research and policy for AI risk reduction.
- [Alignment Forum](https://alignmentforum.org) — Hub for AI alignment research. `#free`

### Governance & Compliance Tools

- [Credo AI](https://credo.ai) — AI governance and regulatory compliance, including the EU AI Act.
- [Holistic AI](https://holisticai.com) — AI risk management and auditing.
- [Arthur AI](https://arthur.ai) — Monitoring, guardrails, and fairness for ML and LLMs.
- [Fiddler AI](https://fiddler.ai) — Explainable AI and model monitoring.

### Responsible AI Resources

- [AI Fairness 360 (IBM)](https://github.com/Trusted-AI/AIF360) — Toolkit for detecting and mitigating bias. `#opensource` `#free`
- [What-If Tool (Google)](https://pair-code.github.io/what-if-tool/) — Visualize ML model behavior without code. `#opensource` `#free`
- [SHAP](https://shap.readthedocs.io) — Game-theoretic explanations of model outputs. `#opensource` `#free`
- [LIME](https://github.com/marcotcr/lime) — Explain any classifier's predictions. `#opensource` `#free`

---

## ✍️ Prompt Engineering

### Tools & Platforms

- [PromptHub](https://prompthub.us) — Version control and collaboration for prompts. `#free`
- [Vellum](https://vellum.ai) — Prompt engineering, testing, and deployment for teams. `#free`
- [PromptBase](https://promptbase.com) — Marketplace for buying and selling prompts.
- [FlowGPT](https://flowgpt.com) — Community for sharing prompts. `#free`
- [PicGens](https://www.picgens.com) — Gallery of AI image prompts with results, models, and creator sources. `#free`

> *See also: Promptfoo in [Evaluation & Testing](#evaluation--testing), LangSmith and Langfuse in [LLMOps](#llmops--observability).*

### Guides & Resources

- [Prompt Engineering Guide](https://promptingguide.ai) — Covers all the major prompting and context engineering techniques. `#free`
- [Anthropic Prompt Engineering Docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) — Official guidance and prompt library for Claude. `#free`
- [OpenAI Cookbook](https://cookbook.openai.com) — Practical examples for the OpenAI API. `#free`
- [Google Prompting Guide](https://ai.google.dev/gemini-api/docs/prompting-strategies) — Prompting strategies for Gemini. `#free`
- [Learn Prompting](https://learnprompting.org) — Free, open-source prompt engineering course. `#opensource` `#free`

---

## 📚 Learning Resources

### Courses & Certifications

| Course | Provider | Level | Cost |
|---|---|---|---|
| [Practical Deep Learning](https://course.fast.ai) | Fast.ai | Intermediate | Free |
| [Machine Learning Specialization](https://deeplearning.ai/courses/machine-learning-specialization/) | Stanford / DeepLearning.AI | Beginner | Paid |
| [Deep Learning Specialization](https://deeplearning.ai/courses/deep-learning-specialization/) | DeepLearning.AI | Beginner–Advanced | Paid |
| [Short Courses (Agents, RAG, MCP)](https://deeplearning.ai/short-courses/) | DeepLearning.AI | Beginner | Free |
| [Hugging Face Courses (LLM, Agents, MCP)](https://huggingface.co/learn) | Hugging Face | Intermediate | Free |
| [Anthropic Academy](https://www.anthropic.com/learn) | Anthropic | Beginner–Intermediate | Free |
| [CS224N: NLP with Deep Learning](https://web.stanford.edu/class/cs224n/) | Stanford | Advanced | Free |
| [MIT 6.S191: Deep Learning](https://introtodeeplearning.com) | MIT | Intermediate | Free |
| [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) | Google | Beginner | Free |

### Books

- [Build a Large Language Model (From Scratch)](https://www.manning.com/books/build-a-large-language-model-from-scratch) — Sebastian Raschka. Step-by-step LLM construction.
- [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) — Chip Huyen. Building applications on foundation models.
- [Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow](https://www.oreilly.com/library/view/hands-on-machine-learning/9781492032632/) — Aurélien Géron. The definitive practical ML textbook.
- [Deep Learning](https://www.deeplearningbook.org) — Goodfellow, Bengio & Courville. Free online. `#free`
- [Natural Language Processing with Transformers](https://www.oreilly.com/library/view/natural-language-processing/9781098136789/) — Tunstall et al.
- [The Alignment Problem](https://brianchristian.org/the-alignment-problem/) — Brian Christian. AI safety for general audiences.

### YouTube Channels

- [Andrej Karpathy](https://youtube.com/@AndrejKarpathy) — Deep dives into neural networks and LLMs.
- [3Blue1Brown](https://youtube.com/@3blue1brown) — Visual explanations of neural networks and math.
- [Two Minute Papers](https://youtube.com/@TwoMinutePapers) — Accessible summaries of AI research.
- [Yannic Kilcher](https://youtube.com/@YannicKilcher) — Technical ML paper reviews.
- [AI Explained](https://youtube.com/@aiexplained-official) — Clear, balanced AI news and research.

---

## 📈 Benchmarks & Leaderboards

Track the state of the art. Older tests such as MMLU and HumanEval are now saturated, so treat them as historical baselines.

| Benchmark | What It Measures |
|---|---|
| [LMArena](https://lmarena.ai/leaderboard) | Human preference rankings via blind A/B tests (text, vision, web dev) |
| [Artificial Analysis](https://artificialanalysis.ai/models) | Quality, speed, and price across 100+ models |
| [Humanity's Last Exam](https://lastexam.ai) | Expert-level questions at the frontier of human knowledge |
| [ARC-AGI](https://arcprize.org/leaderboard) | Abstract reasoning and skill-acquisition efficiency |
| [GPQA Diamond](https://github.com/idavidrein/gpqa) | Graduate-level, "Google-proof" science questions |
| [SWE-bench](https://www.swebench.com) | Real-world GitHub issue resolution |
| [Terminal-Bench](https://www.tbench.ai) | Agents completing real tasks in a terminal |
| [LiveBench](https://livebench.ai) | Contamination-resistant, regularly refreshed questions |
| [METR Time Horizons](https://metr.org) | Length of tasks agents can complete autonomously |
| [Epoch AI Benchmarks](https://epoch.ai/benchmarks) | Independent tracking of frontier model capabilities |
| [HELM](https://crfm.stanford.edu/helm/) | Holistic evaluation across many scenarios |
| [LLM-Stats](https://llm-stats.com) | 300+ models ranked by intelligence, speed, and price |

---

## 🌐 Communities & Newsletters

### Online Communities

- [r/LocalLLaMA](https://reddit.com/r/LocalLLaMA) — Local LLMs, open-weight models, and hardware tips.
- [r/MachineLearning](https://reddit.com/r/MachineLearning) — Research papers, news, and discussion.
- [r/artificial](https://reddit.com/r/artificial) — General AI news and discussion.
- [Hugging Face Community](https://huggingface.co/community) — Models, datasets, Spaces, and forums.
- [Latent Space Discord](https://discord.gg/latent-space) — Active community of AI engineers.
- [LessWrong](https://lesswrong.com) — Rationality and AI risk discussion.

> *AI Alignment Forum is listed in [Safety Research Organizations](#safety-research-organizations).*

### Newsletters & Blogs

| Newsletter | Focus | Frequency |
|---|---|---|
| [Latent Space](https://www.latent.space) | AI engineering podcast & essays | Weekly |
| [The Batch](https://deeplearning.ai/the-batch/) | AI research & industry news | Weekly |
| [Import AI](https://jack-clark.net) | Technical AI research & policy | Weekly |
| [Interconnects](https://www.interconnects.ai) | Open models, RL, and post-training | Weekly |
| [Simon Willison's Weblog](https://simonwillison.net) | Hands-on LLM tooling and analysis | Daily |
| [AI Weekly](https://aiweekly.co/) | Models, agents, research & policy | 3x weekly |
| [The Rundown AI](https://therundown.ai) | Daily AI news digest | Daily |
| [TLDR AI](https://tldr.tech/ai) | Curated AI news in 5 minutes | Daily |
| [AI Breakfast](https://aibreakfast.beehiiv.com) | Morning AI news roundup | Daily |
| [Ahead of AI](https://magazine.sebastianraschka.com) | Deep dives into LLM research | Monthly |
| [The Gradient](https://thegradient.pub) | Long-form research analysis | Irregular |
| [AnyMessages (听说了吗)](https://anymesgs.com) | AI news from first-hand sources; ZH/EN/JA | Daily |

---

## 📋 Related Awesome Lists

- [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) — Papers, tools, and resources for LLMs.
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) — Autonomous agents and frameworks.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) — Community-curated MCP servers.
- [Awesome LLMOps](https://github.com/tensorchord/Awesome-LLMOps) — LLMOps tools and practices.
- [Awesome AI DevTools](https://github.com/jamesmurdza/awesome-ai-devtools) — AI developer tools.
- [Awesome Vibe Coding](https://github.com/filipecalegario/awesome-vibe-coding) — AI-assisted coding tools and workflows.
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) — Prompting resources and papers.
- [Awesome Generative AI](https://github.com/steven2358/awesome-generative-ai) — Generative AI tools and resources.
- [Awesome Open Source AI](https://github.com/alvinreal/awesome-opensource-ai) — Notable open-source AI projects.
- [Awesome Vector Search](https://github.com/currentslab/awesome-vector-search) — Vector search libraries and databases.
- [Awesome MLOps](https://github.com/visenger/awesome-mlops) — MLOps tools and platforms.

---

## 🗑️ Removed & Renamed

Transparency log so readers know entries are actively maintained.

| Entry | Status | Replacement |
|---|---|---|
| Sora app | Shut down by OpenAI (Apr 2026) | Veo 3.1, Runway Gen-4.5 |
| Gemini 3.1 Pro | Superseded | Gemini 4 Carbon / Neon / Hydrogen |
| GPT-6 Astra / GPT-6.1 Sol | Superseded | GPT-6.2 Astra / Sol |
| OpenAI Operator | Merged into ChatGPT | ChatGPT Agent |
| Rewind AI | Discontinued | Screenpipe |
| Galileo AI | Acquired by Google | Google Stitch |
| Tome (slides) | Pivoted away from presentations | Gamma |
| Rephrase.ai | Acquired by Adobe | HeyGen, Synthesia |
| Drift | Merged into Salesloft | Intercom Fin |
| BloombergGPT | Not publicly available | Kensho, Hebbia |
| Socratic (Google) | Folded into Google Lens / Gemini | Gemini Guided Learning |
| Stenography, Moonbeam | Inactive | DeepWiki, Mintlify |
| Open LLM Leaderboard | Retired by Hugging Face | LiveBench, Artificial Analysis |
| Papers with Code links | Site sunset | Direct benchmark sites |
| Phidata | Renamed | Agno |
| AutoGen / Semantic Kernel | Unified | Microsoft Agent Framework |
| Casetext | Rebranded | CoCounsel |
| FinChat | Rebranded | Fiscal.ai |
| UK AI Safety Institute | Renamed | UK AI Security Institute |

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=shahedbd/awesome-ai-tools&type=Date)](https://star-history.com/#shahedbd/awesome-ai-tools&Date)

---

## 🤝 Contributing

Contributions are what make this list great — and they're always welcome!

**Please read the full [Contributing Guide](CONTRIBUTING.md) before submitting.** The short version:

- [ ] The tool is **actively maintained** and provides **genuine value** — not a thin API wrapper
- [ ] Your entry follows the format: ``[Tool Name](https://url.com) — Brief description. `#tag` ``
- [ ] The tool is placed in the **most appropriate category**, with **no duplicates** (use a "See also" note instead)
- [ ] Descriptions are **in English**, factual, and free of marketing copy, pricing claims, or UTM/tracking links
- [ ] Third-party wrappers of another company's model must say **"independent / not affiliated"**
- [ ] The ⭐ Editor's Pick badge is applied by maintainers only — please don't self-assign it

```bash
# 1. Fork the repository
# 2. Create your feature branch
git checkout -b add/tool-name

# 3. Add your tool in the correct category
# 4. Commit your changes
git commit -m "Add [Tool Name] to [Category]"

# 5. Push and open a Pull Request
git push origin add/tool-name
```

---

<div align="center">

Released under the [MIT License](LICENSE) · Maintained by [@shahedbd](https://github.com/shahedbd) and contributors

</div>
