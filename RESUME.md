<!--
  Haining Yu — Creative Technologist | AI Applications & Interactive Experiences
  Focus: creative technology, interactive experiences, AI workflows, art & technology
  Location: Shanghai, China (UTC+8) — open to remote, hybrid, and project-based work
  Public links: github.com/Golden0Voyager | x.com/yhn0535 | live demo: golden0voyager.github.io/forest-breath
-->

# Haining Yu | 于海宁

**Creative Technologist | AI Applications & Interactive Experiences**  
*MFA in Digital Arts · 8+ years in museum curation & exhibition leadership · Turning creative concepts into working products and human-centered interactive experiences*

GitHub: [github.com/Golden0Voyager](https://github.com/Golden0Voyager) ｜ X: [@yhn0535](https://x.com/yhn0535)  
Based in Shanghai, China (UTC+8) · Open to remote, hybrid, and project-based work

## Profile

Digital artist (MFA) with 8+ years of museum curatorial and exhibition leadership experience, including Museum Executive Director and Exhibition Director roles. Since 2025, I have been working independently at the intersection of **generative art and interactive web, AI-powered curatorial data tools, full-stack AI products, and MCP developer tools**: I use agentic coding workflows to take ideas from concept to working, tested, and deployed prototypes or products within days, with CI and test gates on flagship projects.

- **Aesthetics & narrative**: Curatorial training taught me to design around visitor flows, attention, and information hierarchy — a lens I now apply to interaction design, agent context budgeting, and tool boundaries.
- **What I deliver**: from real-time WebGL/GLSL and Web Audio experiences to AI full-stack applications with databases, tests, and deployment, to developer tools published on PyPI, the VS Code Marketplace, and the official MCP Registry.
- **Publicly verifiable**: 30+ public repositories; every featured project below links to a live repository or demo.

## Selected Projects

### 1. auto-fractal — Real-time Generative Art & LLM-driven Keyframe Animation (Public)
[github.com/Golden0Voyager/auto-fractal](https://github.com/Golden0Voyager/auto-fractal)

- **Real-time rendering**: WebGL / GLSL generative fractal visuals.
- **Offline fidelity**: Numba / CuPy offline rendering with consistency tests against the real-time path, covering both screen and print/exhibition output.
- **AI choreography**: LLM-generated keyframe animation timelines, integrating prompt orchestration into the visual pipeline.
- **Color & engineering**: ICC output-grade color management (sRGB / Display P3 / AdobeRGB); frontend/backend tests and CI.

### 2. Forest Breath — Real-time Audiovisual Meditation (Live Demo)
[Live demo](https://golden0voyager.github.io/forest-breath/) ｜ [GitHub](https://github.com/Golden0Voyager/forest-breath)

- Fully procedural Three.js + Web Audio experience with no external audio or visual assets: **5 forest scenes, 7 bird calls, 3 breathing rhythms**.
- Sound and imagery are coupled in real time: canopies sway with the wind, birds fly across when they sing, fireflies glow with crickets.
- Custom parameter self-check script + Vite build + GitHub Actions CI + GitHub Pages deployment.

### 3. auto-curation — AI Exhibition Data Pipeline for Museums & Biennales (Public)
[github.com/Golden0Voyager/auto-curation](https://github.com/Golden0Voyager/auto-curation)

- Tracks exhibitions from **61 museums and biennales worldwide** (including MAIIAM Contemporary Art Museum, Chiang Mai); **6 collection strategies** + multi-provider LLM fallback chain.
- **Anti-hallucination data governance**: missing fields stay empty, no synthetic data; generates bilingual curatorial statements, concepts, and artist biographies.
- FastAPI service + ECharts timeline / medium / network visualizations; **601 tests, 100% coverage**, daily GitHub Actions health checks.

### 4. sugar-bee — Multimodal AI Full-stack Health Product (Public)
[github.com/Golden0Voyager/sugar-bee](https://github.com/Golden0Voyager/sugar-bee)

- Multimodal health logging: text / voice / photo / PDF lab reports → structured validation into a database → trend forecasting.
- Exposes data to AI agents via read-only / write MCP servers; multi-LLM provider fallback; elder-friendly UI.
- Docker + Nginx deployment; **1,973 tests passing, 97% coverage**.

### More Public Projects

- **[garmin-mcp-lite](https://github.com/Golden0Voyager/garmin-mcp-lite)** — MCP server with 36 curated Garmin tools (27 read-only); published on PyPI and listed in the official MCP Registry; 100% coverage gate.
- **[kimi-code-usage](https://github.com/Golden0Voyager/kimi-code-usage)** — Kimi plan & usage tracker across CLI + MCP + VS Code extension (15★); published on PyPI and the VS Code Marketplace.
- **[smoothie-reader](https://github.com/Golden0Voyager/smoothie-reader)** — AI-assisted EPUB reader heavily extending Karpathy's open-source `reader3`: Edge-TTS, translation pipeline, in-place selection interactions; ~7,400 lines of original extensions (2,022 server + 5,378 frontend).
- **[auto-audiobook](https://github.com/Golden0Voyager/auto-audiobook)** — EPUB / MOBI / PDF → MP3 audiobook pipeline; 252 tests / 94% coverage.
- **[auto-github](https://github.com/Golden0Voyager/auto-github)** — Daily open-source trend curation pipeline on GitHub Actions; ~340 tests.
- **[x-digest](https://github.com/Golden0Voyager/x-digest)** — 233 tech KOLs → AI scoring → bilingual briefing auto-distribution.
- **[auto-html](https://github.com/Golden0Voyager/auto-html)** — Markdown → HTML + AI-generated imagery; 76 tests / 91% coverage.
- **A-Share Quant Stack (6 cooperating repos, partially public)** — AkShare data pipeline → 7.2M+ daily bars data hub → market screening → LangGraph multi-agent debate engine (built on the open-source TradingAgents) → React/TS + FastAPI/SSE live dashboard; demonstrates planning and delivery of larger data products.

## Open Source Contributions

**can1357/oh-my-pi** — 4 merged upstream PRs (coding agent tooling):

- [#22140](https://github.com/can1357/oh-my-pi/pull/22140): support model-level `compat.extraBody` in image generation/edit transports and lock in edit-reference precedence.
- [#22533](https://github.com/can1357/oh-my-pi/pull/22533): model blocklist / disabled models configuration (disabledModels).
- [#22940](https://github.com/can1357/oh-my-pi/pull/22940): Xiaomi TTS integration.
- [#23234](https://github.com/can1357/oh-my-pi/pull/23234): Xiaomi ASR integration.

## Experience

**Independent R&D — Creative Technologist (Self-directed Products & Open Source)** | Jan 2025 – Present

- **End-to-end independent delivery**: own the full cycle from problem definition and interaction design to frontend/backend implementation, testing, and deployment; maintained 30+ public repositories since 2025 across generative art and interactive web, AI curatorial data tools, full-stack AI products, and MCP developer tools.
- **Selected outcomes (all publicly verifiable)**:
  - **Developer tools**: `garmin-mcp-lite` published on PyPI and listed in the official MCP Registry (36 curated tools / 27 read-only / 100% coverage); `kimi-code-usage` published on both PyPI and the VS Code Marketplace (15★); 4 PRs merged upstream into `can1357/oh-my-pi` (model config, image transports, TTS, ASR).
  - **AI full-stack & data pipelines**: `sugar-bee` multimodal health product — 1,973 tests passing, 97% coverage, Docker-deployed; `auto-curation` tracking 61 museums and biennales worldwide (incl. MAIIAM, Chiang Mai) — 601 tests, 100% coverage, daily GitHub Actions health checks.
  - **Interactive & generative art**: `auto-fractal` (WebGL/GLSL real-time fractals + LLM keyframes + ICC output-grade color); `Forest Breath` live audiovisual meditation on GitHub Pages (5 forest scenes, fully procedural audio).
- **Engineering practice**: flagship projects follow PR-driven development with CI test gates; every outcome above can be verified directly on GitHub / PyPI / Marketplace / live demos (links in Selected Projects).

**Xinyi Art Museum, Beijing — Exhibition Director** | Feb 2024 – Dec 2024

- Directed exhibition scheduling and narrative across 14 galleries; defined project scope and led a 10-person curatorial and execution team.
- Led the design and deployment of a local RAG-based intelligent search system for art research materials, improving literature organization, comparative scholarship, and Chinese–English translation workflows.
- Worked closely with international curator Fumio Nanjo to deliver the inaugural Xinyi International Biennale, coordinating technical requirements for hundreds of international artists.

**Huolixite Art Studio (火栗喜特), Shanghai — Founder & Brand Strategy Director** | Jan 2022 – Jan 2024

- Focused on physical storytelling and digital interaction touchpoints for premium brand and museum spaces; representative projects include "Rehearsal and Rewrite" Pavilion for Deqing Cultural Tourism & Moganshan International Design Exhibition, Beijing Sound Art Museum (spatial circulation and collection interaction content), and Poly Expo Tianyue, Shanghai (spatial art installation coordination).
- Served as Art Consultant Director at ARTiSTORY: conceived immersive Location-Based Entertainment experiences based on global art IP including the British Museum and the Louvre.

**ZHI Art Museum (Fantasia Holdings), Chengdu / Shanghai — Curator & Executive Director** | Jan 2018 – Nov 2021

- Oversaw museum exhibition planning (3–4 major academic exhibitions per year) and operational budgets; reported to the museum director and group CEO; managed an 8-person cross-functional team.
- Independently led Yin Xiuzhen's large-scale mixed-media installation *Unknown*: built and managed the interaction pipeline from live external API sentiment streams → real-time artistic rendering → daily high-precision 3D-printed models.
- Curated *Growth*, an international BioArt exhibition bringing cutting-edge laboratory bio-telemetry data into digital presentation; launched the "ZHI·ZAO" art lifestyle brand.

**Shanghai Hanyuan Culture, Shanghai — Senior Curatorial Manager** | Sep 2016 – Jan 2018

- Coordinated university–industry partnerships and large public exhibitions; led concept development, budget management, and multi-stakeholder liaison for Tongji University's 110th Anniversary History Museum exhibition.

**Shanghai Yuangu Culture Media, Shanghai — Project Manager / Curatorial Assistant** | Sep 2015 – Sep 2016

- Managed international touring exhibitions including Picasso, Andy Warhol, and Egyptian Antiquities: international art logistics, customs clearance and inspection, and academic outline writing.
- Organized and guided a digital team to develop and deploy an immersive art VR experience built on Samsung Gear VR at the exhibition venue.

## Education

**Bowling Green State University, Ohio, USA — MFA in Digital Arts** | Aug 2012 – May 2014

- GPA 3.96/4.00; full tuition scholarship for two consecutive years; 2014 nominee, Outstanding Independent Studio Artist Award; member of Golden Key International Honour Society.
- Graduate Assistant for two years: computer lab equipment management and design course teaching.

**Shandong University of Arts, China — BA in Digital Media** | Sep 2007 – Jul 2011

- 2011 National Scholarship; Outstanding Graduate of Shandong Province; First Prize, Shandong University of Arts Outstanding Student Works Exhibition.

## Solo Exhibitions

- **2015** — *映像誌·荒城迹忆* (solo exhibition), Yantai City Art Museum, Yantai, China
- **2014** — *DILEMMA (限境)*, Digital Media Art Solo Exhibition, Dorothy Uber Bryan Gallery, Ohio, USA

## Skills & Tools

- **Creative coding & interaction**: Three.js / WebGL / GLSL, Web Audio, TouchDesigner, Processing, Arduino, HTML / CSS / JavaScript / TypeScript.
- **Generative media**: ComfyUI (Flux / SDXL / ControlNet / IP-Adapter, API-driven).
- **AI & engineering**: Python (FastAPI, LangGraph, pytest), custom MCP servers, RAG / semantic search, SQLite, multi-provider LLM orchestration & fallback, Docker / Nginx, Git / GitHub Actions CI.
- **Agentic coding workflow**: Claude Code, Oh My Pi, OpenCode, etc.; rtk (Rust Token Killer) transparent proxy to filter redundant command output — ~80–90% fewer command-output tokens in my own measurements.
- **Languages**: Mandarin Chinese (native); English (working proficiency — full-scholarship MFA in the U.S., long-term international curatorial collaborations).

## Research & Knowledge Management

I maintain a public ML / AI reading ledger (`papers.csv`, 143 papers). Notes that directly shape my engineering decisions:

- DeepSeek-V2 MLA / FlashAttention → context-budget thinking: keep tools narrow, return data on demand, split long tasks into parallel calls.
- DeepSeek-R1 / tree-search reasoning → designing agent retries, branching, and verification steps.
- CLIP / ViT multimodal alignment → prompt weighting and regional control in generative pipelines.
