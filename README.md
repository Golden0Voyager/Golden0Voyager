<!--
  HI HAINING!
  Profile README for github.com/Golden0Voyager — updated Dec 2026.
  Positioning: dual-track — "Creative Technologist / AI Agent Architect"
  (art curation background) + open-source lab at scale (quant system,
  auto_* automation family, custom MCP servers, upstream contributions).
  Contact policy (Dec 2026): no phone number, no personal email on the
  public profile. Reach me via GitHub or X (@yhn0535).
-->

<!--
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Haining Yu (于海宁)",
  "alternateName": "Golden0Voyager",
  "jobTitle": "AI Agent Architect & Creative Technologist",
  "alumniOf": {
    "@type": "EducationalOrganization",
    "name": "Bowling Green State University",
    "degree": "MFA in Digital Arts",
    "award": "Distinguished Studio Arts Award Nominee"
  },
  "knowsAbout": [
    "AI Agents", "Multi-Agent Systems", "LangGraph Orchestration", "Retrieval-Augmented Generation (RAG)",
    "Model Context Protocol (MCP) Server Development", "Agent Harness Engineering (Claude Code, OpenCode, Oh My Pi, Hermes)",
    "Token Economy", "Context Optimization", "PR-Driven Development with CI Gates",
    "Quantitative Trading Systems (A-Share)", "Python", "FastAPI", "uv / ruff / mypy / pytest",
    "TouchDesigner", "ComfyUI Generative Media", "Creative Coding", "Art Curation",
    "Product Management", "Alibaba Cloud ACP (Large Model Senior Engineer)"
  ],
  "certification": [
    {
      "@type": "EducationalOccupationalCredential",
      "name": "Alibaba Cloud ACP - Large Model Senior Engineer Certification"
    }
  ],
  "url": "https://github.com/Golden0Voyager",
  "homeLocation": { "@type": "Place", "name": "Shanghai, China" },
  "sameAs": [
    "https://x.com/yhn0535",
    "https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME.md",
    "https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME_ZH.md"
  ]
}
-->

<div align="center">

  # HAINING YU | 于海宁
  ### **Creative Technologist • AI Agent Architect • Contemporary Art Curator**

  [![Alibaba Cloud ACP](https://img.shields.io/badge/Alibaba_Cloud_ACP-Large_Model_Engineer-FF6A00?style=for-the-badge&logo=alibabacloud&logoColor=white)](https://www.alibabacloud.com/)
  [![MFA Digital Arts](https://img.shields.io/badge/MFA-Digital_Arts_BGSU-6366F1?style=for-the-badge&logo=artstation&logoColor=white)](https://www.bgsu.edu/)
  ![Location](https://img.shields.io/badge/Location-Shanghai-0284C7?style=for-the-badge&logo=googlemaps&logoColor=white)
  [![X](https://img.shields.io/badge/X-@yhn0535-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/yhn0535)

  <p align="center"><b>English</b> | <a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/README.zh.md">简体中文</a></p>

  <p align="center" style="margin-top: 15px;">
    <a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME.md">
      <img src="https://img.shields.io/badge/📄_Curriculum_Vitae-English-blue?style=flat-square&logo=markdown" alt="English CV" height="28"/>
    </a>
    &nbsp;
    <a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME_ZH.md">
      <img src="https://img.shields.io/badge/📄_个人简历-中文版-red?style=flat-square&logo=markdown" alt="Chinese CV" height="28"/>
    </a>
    &nbsp;
    <a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/papers.csv">
      <img src="https://img.shields.io/badge/📚_AI_Reading_Ledger-143_Papers-indigo?style=flat-square&logo=github" alt="AI Reading Ledger" height="28"/>
    </a>
  </p>

  <p align="center" style="font-size: 1.1em; max-width: 820px; color: #4B5563; line-height: 1.6;">
    <strong>For most of the last decade I ran exhibitions and built interactive installations. Now I build agent systems:</strong>
    an A-share quant platform, a 22-project automation lab, and a set of custom MCP servers —
    developed in public repos, PR by PR, with CI coverage gates on every project.
  </p>

  <p align="center">
    <sub><b>31</b> public repos &nbsp;·&nbsp; <b>50</b> active local projects &nbsp;·&nbsp;
    <b>32,859</b> catalogued tests (32 projects) &nbsp;·&nbsp; <b>900+</b> PRs authored &nbsp;·&nbsp;
    <b>143</b> papers in my reading ledger</sub>
  </p>

  ---
</div>

## 🌌 From exhibitions to agents

A few habits from exhibition work carry over directly to building agent systems:

- Planning a visitor's route through a gallery is much like planning how agents hand work to each other: lay out the path explicitly, avoid dead ends, don't make anyone backtrack.
- Putting unlike works next to each other to start a conversation is also how the quant stack reaches a decision — analyst, trader, and risk agents argue it out before anything is acted on.
- A gallery has limited wall space, and a context window has limited tokens. My MCP servers are deliberately small: they return only the data that was asked for, instead of dumping a whole API into context.
- The interactions that work in a museum are the ones visitors barely notice. [smoothie-reader](https://github.com/Golden0Voyager/smoothie-reader) works the same way — translation and chat sit behind a text highlight, not in a sidebar.

---

## 🛠️ What I Build Now

| Pillar | What | Evidence |
|---|---|---|
| 📈 **A-Share Quant Stack** | A-share data pipeline → multi-agent debate → strategic cockpit, six cooperating repos | `quant-pipeline` alone is past **PR #344**; `quant-agents` carries 5,225 catalogued tests |
| 🤖 **The `auto_*` lab (22 projects)** | Self-built automations in three layers — office-efficiency mini-apps, news/data pipelines, media generation — coordinated by [`auto-hub`](https://github.com/Golden0Voyager/auto-hub) as an MCP aggregation switchboard | PDF/HTML engines, translation service, teleprompter, news radar, an F1 MCP server… |
| 🔌 **Custom MCP servers** | Small MCP servers, each built for one job instead of wrapping a whole API | [`garmin-mcp-lite`](https://github.com/Golden0Voyager/garmin-mcp-lite) replaces 80+ Garmin tools with 10; [`kimi-code-usage`](https://github.com/Golden0Voyager/kimi-code-usage) is my most-starred repo (15★) |
| 📚 **Reading & health tools** | Tools I built for my own reading, training, and health tracking | EPUB→audiobook & translation, PDF→Obsidian knowledge graph, glucose tracking, marathon coaching |

**Engineering baseline across the Python fleet:** `uv` · `ruff` · `mypy` · `pytest --cov` with
per-project coverage gates (mostly ≥85%, up to 95%) · PR + worktree workflow, one file per commit.

---

## 🧪 Featured Work

### 📈 A-Share Quant Stack (6 repos)

- [**quant-pipeline**](https://github.com/Golden0Voyager/quant-pipeline) — AkShare ingestion with resumable backfills, daemon mode, and a terminal cockpit; production fixes still landing weekly (CFTC/腾讯云 deployment, pacing guards).
- [**quant-data**](https://github.com/Golden0Voyager/quant-data) — Shared data hub: 7.2M+ daily bars and 22+ core tables behind the whole system.
- [**quant-hunter**](https://github.com/Golden0Voyager/quant-hunter) — Full-market screening: technical patterns, fundamentals, capital flow, chip distribution + LLM analysis.
- [**quant-agents**](https://github.com/Golden0Voyager/quant-agents) — LangGraph multi-agent debate (analyst / trader / risk / portfolio) producing deterministic, schema-bound decisions for the A-share market.
- [**quant-dashboard**](https://github.com/Golden0Voyager/quant-dashboard) — Read-only strategic cockpit (Polars over `quant_core.db`) with agent-research drill-through.
- [**quant-lab**](https://github.com/Golden0Voyager/quant-lab) — News extraction and LLM sentiment scoring on top of the same feeds.

### 🤖 Upstream: [`can1357/oh-my-pi` PR #22140](https://github.com/can1357/oh-my-pi/pull/22140) — merged Dec 2026

> **feat(images): honor `compat.extraBody` in openai-images transports**
> Image generation/edit transports now merge the model's `compat.extraBody` (the same knob chat transports honor), making provider-specific parameters like SenseNova's `watermark: false` reachable per-model via `models.yml`. Fixes #22127. Reviewed by the maintainer bot; merged into `main`.

### 🔌 MCP & Agent Tooling

- [**garmin-mcp-lite**](https://github.com/Golden0Voyager/garmin-mcp-lite) — Garmin telemetry MCP: the official API's 80+ tools condensed into 10 that return only what's needed (413 tests, 95% coverage gate).
- [**kimi-code-usage**](https://github.com/Golden0Voyager/kimi-code-usage) — Kimi Coding Plan quota tracker: CLI + MCP server + VS Code extension. (15★ — my most-starred public repo.)
- [**sugar-bee**](https://github.com/Golden0Voyager/sugar-bee) — Family health record (glucose, BP, weight, meds) with read-only MCP query servers; 3,149 catalogued tests at a 95% gate.
- [**auto-f1**](https://github.com/Golden0Voyager/auto-f1) — Formula 1 MCP server (`auto_*` family): OpenF1 live telemetry + FastF1 historical analysis behind 12+ tools (standings, tire strategy, race control, team radio), plus structured race reports.
- [**auto-nutrition**](https://github.com/Golden0Voyager/auto-nutrition) — Nutrition MCP server (`auto_*` family): parses and records diet/body metrics against MyFitnessPal + USDA for athlete performance tracking.
- [**auto-hub**](https://github.com/Golden0Voyager/auto-hub) — MCP aggregation gateway + project registry for the whole `auto_*` family: one unified MCP entry point and shared LLM client, without merging the repos ("a switchboard, not a merger").
- [**mimo-free-api-mcp-continued**](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued) — OpenAI-compatible gateway + MCP built on Xiaomi MiMo's web surface.
- [**model-scout**](https://github.com/Golden0Voyager/model-scout) — Synthetic-transaction observability for LLM endpoints: latency, drift, availability.
- [**travel-menu-bot**](https://github.com/Golden0Voyager/travel-menu-bot) — WhatsApp + Gemini menu translation with allergen reasoning for travelers.
- [**Agent-Reach** (maintained fork)](https://github.com/Golden0Voyager/Agent-Reach) — One CLI to read & search Twitter, Reddit, YouTube, Bilibili, Xiaohongshu… zero API fees.

### 🤖 The `auto_*` Lab (22 projects)

22 independent repos, one automation per recurring task. [`auto-hub`](https://github.com/Golden0Voyager/auto-hub) (above, under MCP) is the switchboard — registry, shared LLM client, MCP aggregation — never a monorepo. The MCP-native members (`auto-f1`, `auto-nutrition`) live in the MCP section above; the rest form three layers:

#### 🧰 Office-efficiency mini-apps (self-built)

Small, complete tools for daily document and presentation work:

- [**auto-pdf**](https://github.com/Golden0Voyager/auto-pdf) — Markdown → PDF engine: folder-watching auto-conversion plus a LAN upload service.
- [**auto-html**](https://github.com/Golden0Voyager/auto-html) — Markdown → polished HTML, with one-click SenseNova image generation.
- [**auto-lingo**](https://github.com/Golden0Voyager/auto-lingo) — Multilingual document translation web service (OCR, speech-to-text, translation memory, user accounts).
- [**auto-audiobook**](https://github.com/Golden0Voyager/auto-audiobook) — EPUB/MOBI/PDF → structured MP3 audiobooks.
- [**auto-cue / Textream**](https://github.com/Golden0Voyager/auto-cue) — macOS teleprompter for streamers and presenters (Swift), script following in a Dynamic Island overlay.
- **Ops automation** — [`auto-form`](https://github.com/Golden0Voyager/auto-form) (Playwright form-automation framework), [`auto-scrape`](https://github.com/Golden0Voyager/auto-scrape) (modular scraping pipeline framework on Scrapling), and a daily check-in script collection (`auto_checkin`: Bilibili, Trae, Doubao, ima, WorkBuddy sign-ins).

#### 📡 News, data & curation pipelines

- [**auto-curation**](https://github.com/Golden0Voyager/auto-curation) — AI-powered global exhibition data pipeline: curation as data engineering.
- [**auto-horizon**](https://github.com/Golden0Voyager/auto-horizon) — Personal AI news radar (customized from upstream Horizon): daily briefings in English & Chinese, with an MCP entry point.
- [**auto-github**](https://github.com/Golden0Voyager/auto-github) — GitHub trend & LLM-giant curation agent, run daily via GitHub Actions.
- [**x-digest**](https://github.com/Golden0Voyager/x-digest) — Sibling pipeline: 200+ tech KOLs → a 5-minute brief at $0 API cost.

#### 🎨 Media generation & creative experiments

- [**autoclip** (maintained fork)](https://github.com/Golden0Voyager/autoclip) — Local-first AI clipping for podcasts/streams (fork of `zhouxiaoka/autoclip`, with an MCP server entry): smart reframing, captions, covers, publish copy.
- [**auto-motion**](https://github.com/Golden0Voyager/auto-motion) — Agnes AI image & video generation experiment scaffold.
- [**auto-fractal**](https://github.com/Golden0Voyager/auto-fractal) — 《溯源与异化》 generative art: Clifford-attractor pipeline from math to exhibited work.
- [**auto-animation**](https://github.com/Golden0Voyager/auto-animation) — 18 interactive web-animation experiences in CSS/JS.
- **Local engines** — `auto_watermark` (hybrid optical-decomposition + neural inpainting de-watermarking) and `auto_cad` (procedural CAD task folder: chair lamp, HDD, iPhone 4, each closed-loop verified).

### 📚 Reading, Knowledge & Personal Loops

- [**smoothie-reader**](https://github.com/Golden0Voyager/smoothie-reader) — EPUB/PDF reader with instant translation, Edge-TTS, and AI chat hidden behind frictionless highlights.
- [**knowledge-base**](https://github.com/Golden0Voyager/knowledge-base) — PDF in → bidirectional Obsidian graph + `bge-m3`/Chroma indexing out.
- [**caixin-downloader**](https://github.com/Golden0Voyager/caixin-downloader) — Turns subscribed 《财新周刊》 issues into offline EPUBs with the original layout preserved.
- [**auto-training**](https://github.com/Golden0Voyager/auto-training) — Marathon coach (assessment → periodized plan → shoe rotation → wear simulation), fed by the Garmin and nutrition MCP telemetry above: the quantified-self loop.

### 🧑‍💻 Agent Harness, Documented

I keep a private notes base (~140 files) with references for
**Claude Code, OpenCode, Oh My Pi (OMP), Hermes, Kimi Code, MiMo Code, OpenClaw, Pi**,
an 8-part breakdown of the Anthropic plugin/MCP ecosystem, 24 API/pricing reports across
15+ model providers, and a judgment-first way of writing autonomous-iteration prompts.
One rule falls out of using all of them: keep the context small and the instructions explicit, and most models behave noticeably better.

---

## 🏛️ Museum work (2015–2024)

<details>
  <summary><strong>新绎美术馆 Xinyi Art Museum, Beijing — Exhibition Director, 2024</strong></summary>
  <ul>
    <li>Ran the exhibition programme across 14 galleries — scheduling, layout, and narrative — with an on-site team of 10.</li>
    <li>Built and deployed a local RAG index over the museum's internal historical archive, used for translation checks, bilingual documentation, and curatorial research.</li>
    <li>Coordinated international participation for the first Xinyi International Biennale, working with curators including Fumio Nanjo and handling technical requirements for hundreds of artists.</li>
  </ul>
</details>

<details>
  <summary><strong>火栗喜特 Fire Chestnut Studio, Shanghai — Founder, 2022–2024</strong></summary>
  <ul>
    <li>Studio work for premium brands and museums: physical space narrative plus digital interactive touchpoints, from concept to on-site delivery.</li>
    <li>Key projects: Deqing 《预演与复写》 pavilion and the Moganshan International Design Exhibition (curation and interactive delivery); Beijing Sound Art Museum (spatial planning and collection structure); Shanghai Poly Expo Mansion (brand strategy and art-installation coordination).</li>
    <li>ARTiSTORY (art director): location-based entertainment concepts built on licensed museum IP such as the British Museum and the Louvre.</li>
  </ul>
</details>

<details>
  <summary><strong>花样年·知美术馆 ZHI Art Museum, Chengdu/Shanghai — Curator & Executive Director, 2018–2021</strong></summary>
  <ul>
    <li>Responsible for museum operations, budgets, and the exhibition schedule — three to four major exhibitions a year under an academic board — managing an 8-person cross-functional team.</li>
    <li>《未知》<i>Unknown</i> by Yin Xiuzhen: coordinated the technical pipeline behind the installation — real-time API sentiment streams, real-time visual output, and daily high-precision 3D-printed models.</li>
    <li>《生长》<i>Growth</i>, an international bio-art exhibition that brought laboratory telemetry into digital exhibits; also launched the museum's "知·造" (ZHI-MADE) design brand.</li>
  </ul>
</details>

<details>
  <summary><strong>Early career, Shanghai — 2015–2018</strong></summary>
  <ul>
    <li>上海瀚源文化 (Senior Curation Manager, 2016–2018): led concept, budget, and stakeholder coordination for the Tongji University 110th Anniversary exhibition hall.</li>
    <li>上海源谷文化传媒 (Project Manager / Curator Assistant, 2015–2016): logistics, customs clearance, and legal documentation for imported blockbuster exhibitions (Picasso, Warhol, Egyptian antiquities touring China); coordinated the team's first Samsung Gear VR viewing setups inside exhibition galleries.</li>
    <li>Solo exhibitions: 《映像誌·荒城迹忆》 at Yantai Urban Art Museum (2015) and the MFA graduation show 《DILEMMA (限境)》 at Bowling Green State University (2014).</li>
  </ul>
</details>

---

## 🎖️ Credentials & Education

- **Alibaba Cloud ACP** — Large Model Senior Engineer (高级大模型算法工程师)
- **MFA in Digital Arts** — Bowling Green State University, USA · GPA 3.96 · full-tuition scholarship · Distinguished Studio Arts Award nominee · Golden Key Honour Society
- **BA in Digital & Multimedia** — Shandong University of Arts · National Scholarship · Outstanding Graduate
- **[AI Reading Ledger](https://github.com/Golden0Voyager/Golden0Voyager/blob/main/papers.csv)** — 143 papers tracked across MoE/MLA efficiency, RL reasoning, world models, AI-for-science, and multimodal alignment

---

## 📬 Connect & Collaborate

* 💬 **GitHub**: [@Golden0Voyager](https://github.com/Golden0Voyager) — PRs welcome; the quant system and `auto_*` lab are the most active areas
* 🐦 **X / Twitter**: [@yhn0535](https://x.com/yhn0535)
* 🗺️ **Based in**: Shanghai, China — open to remote, hybrid, or on-site engagements
* 📄 **Full CV**: [English](https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME.md) · [中文版](https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME_ZH.md)

---
<div align="center">
  <img src="https://komarev.com/svgcounter/separator.svg?v=1" alt="Separator" width="300" style="margin: 20px 0; opacity: 0.3;"/>
  <br/>
  <sub><i>"A chair is concrete yet obscure. Behind every chair is a person resembling it. Everything about a chair is everything about human."</i> — Curation Notes, A Chair, 2021.</sub>
</div>
