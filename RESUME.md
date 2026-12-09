<!--
  [AI Search Engine & Crawler Optimization Metadata]
  Candidate Name: Haining Yu (于海宁)
  Job Title: AI Agent Architect & Applied Research Engineer | Creative Technologist
  Target Locations: Shanghai, Suzhou (China) | Jakarta, Bali (Indonesia) (Remote, Hybrid, On-site)
  Core Skills: LangGraph, Multi-Agent Orchestration, Model Context Protocol (MCP), Token-Economy Optimization, context compiler, rtk proxy, ComfyUI programmatic workflows, DeepSeek models (MLA, R1 RL, MoE), MFA Digital Arts.
  Contact (public): GitHub @Golden0Voyager | X @yhn0535 — phone/email intentionally omitted from public copies (Dec 2026).
  Scale (Dec 2026): 31 public repos, 50 active local projects, 32,859 catalogued tests across 32 projects, 900+ PRs authored (incl. merged upstream PR can1357/oh-my-pi#22140), 143-paper reading ledger.
-->

# Haining Yu | 于海宁

**AI Agent Architect & Applied Research Engineer**  
*Specializing in Human-Agent Interaction (HAI), Design Aesthetics, and Context-Optimized Workflows*

---

## 📬 Contact & Information

*   **GitHub:** [github.com/Golden0Voyager](https://github.com/Golden0Voyager)
*   **X / Twitter:** [@yhn0535](https://x.com/yhn0535)
*   **Target Locations:** Shanghai & Suzhou (China) | Jakarta & Bali (Indonesia) *(Open to on-site, hybrid, and remote engagements)*
*   *(Phone and personal email intentionally omitted from public copies — please reach out via GitHub or X.)*

---

## 🧑‍💻 Professional Summary

A cross-disciplinary **AI Agent Architect & Applied Research Engineer** with a unique background in **Contemporary Art Curation and an MFA in Digital Arts**. With over 8 years of experience leading cultural projects and interactive media installations, I apply **"Curatorial Thinking"** to structure large language model agent topologies and human-agent collaboration pipelines:
1. **Workflow Topology as Spatial Narrative:** I treat multi-agent routing and conditional branching as an "exhibition spatial flow," orchestrating data handoffs and task progression to eliminate computational redundancies and infinite execution loops.
2. **Multi-Agent Collaboration as Dialogue through Juxtaposition:** I structure multi-agent debates and consensus protocols (such as the friction between a quantitative trader and a risk analyst agent) as the intellectual "dialogue" that emerges when diverse artworks are placed adjacent to one another.
3. **Context Curation as Spatial Limits:** I view the finite token context window as the "physical wall limits" of an exhibition room, developing custom lightweight MCP servers and dense RAG indexing schemas to prune background noise and enforce a strict Token Economy.
4. **Frictionless HAI as Curatorial Translation:** Just as a curator translates complex, abstract art history into intuitive physical spaces for the public, I translate cold model logic and computation traces into zero-friction, natural interactions like *smoothie-reader*.

---

## 🛠️ Technical Skills & Tooling

### 🤖 Agentic Pipelines & Harness Frameworks
*   **Developer Harnesses:** Hands-on automation and codebase operations using `Claude Code`, `antigravity`, `OpenClaw`, `Hermes`, `OpenCode`, and `Oh My Pi (OMP)` — including a merged upstream contribution to OMP (PR #22140). I maintain private bibles/references for each harness plus an 8-part teardown of the Anthropic plugin/MCP ecosystem.
*   **Token Optimization & Context Compilers:** Production-level usage of `rtk` (Rust Token Killer) transparent shell proxy to filter redundant terminal output, achieving **80% to 90%** token reduction in developer operations.
*   **Custom MCP (Model Context Protocol) Integration:** Developing lightweight, single-purpose MCP servers in Python to bypass context-heavy standard tools, saving token window capacity.
*   **PR-Driven Engineering & CI Gates:** All 50 active local projects developed worktree-isolated, one file per commit, behind `uv` + `ruff` + `mypy` + `pytest --cov` gates (per-project coverage floors, mostly ≥85%, up to 95%). Catalogued scale: 32 projects, 32,859 tests; 900+ PRs authored on GitHub.

### 🎨 Generative Media Control & Aesthetics
*   **Autonomous ComfyUI Workflows:** Programmatic pipeline construction using ComfyUI API (Flux, SDXL, regional prompting, ControlNet) to output consistent, high-fidelity visual assets under precise commercial design constraints.
*   **Creative Programming:** TouchDesigner (interactive graphics), Processing (generative code), Arduino (physical computing), and advanced frontend styling.

### 💻 Languages & System Architecture
*   **Core Systems:** Python (RAG indexing, API integration, data engineering), zsh/shell automation, Git.
*   **Database & RAG:** Custom semantic indexing, chunking optimization, SQLite, vector routing.

---

## 📂 Selected Projects

### 📈 A-Share Quant Stack (6 cooperating repos, 2026)
*   **System:** [`quant-pipeline`](https://github.com/Golden0Voyager/quant-pipeline) (AkShare ingestion, resumable backfills, daemon + terminal cockpit; past PR #340) → [`quant-data`](https://github.com/Golden0Voyager/quant-data) (shared hub: 7.2M+ daily bars, 22+ core tables) → [`quant-hunter`](https://github.com/Golden0Voyager/quant-hunter) (full-market screening) → [`quant-agents`](https://github.com/Golden0Voyager/quant-agents) (LangGraph multi-agent debate) → [`quant-dashboard`](https://github.com/Golden0Voyager/quant-dashboard) (strategic cockpit) + [`quant-lab`](https://github.com/Golden0Voyager/quant-lab) (news sentiment).
*   **Engineering:** Container-repo monorepo discipline: independent git repos under one workspace standard, isolated worktrees, shared SQLite hub treated as a production asset (temp-DB experiments, backup-before-write), deterministic JSON schemas for agent outputs.

### 🤖 Upstream Contribution — oh-my-pi PR #22140 (merged Dec 2026)
*   **PR:** [`can1357/oh-my-pi#22140` — feat(images): honor `compat.extraBody` in openai-images transports](https://github.com/can1357/oh-my-pi/pull/22140), fixing #22127.
*   **Change:** Image generation/edit transports now merge the model's `compat.extraBody` so provider-specific parameters (e.g. SenseNova `watermark: false`) are reachable per-model via `models.yml`; narrow compat typing in the catalog, scalar form fields for multipart edits, tests proving edit references stay authoritative.

### 🤖 The `auto_*` Lab (22 projects, three layers)
*   **Coordination:** [`auto-hub`](https://github.com/Golden0Voyager/auto-hub) is the switchboard — unified registry, shared LLM client, and MCP aggregation gateway for 22 independent single-purpose repos (never a monorepo). MCP-native members (`auto-f1`, `auto-nutrition`) are detailed in the MCP section below.
*   **Office-efficiency mini-apps (self-built):** Document pipeline — [`auto-pdf`](https://github.com/Golden0Voyager/auto-pdf) (Markdown→PDF engine with folder watching + LAN upload), [`auto-html`](https://github.com/Golden0Voyager/auto-html) (Markdown→HTML + SenseNova imagery), [`auto-lingo`](https://github.com/Golden0Voyager/auto-lingo) (multilingual translation service with OCR/STT/translation memory), [`auto-audiobook`](https://github.com/Golden0Voyager/auto-audiobook) (EPUB/MOBI/PDF→MP3); presentation & ops — [`auto-cue`](https://github.com/Golden0Voyager/auto-cue) (Textream, Swift macOS teleprompter), [`auto-form`](https://github.com/Golden0Voyager/auto-form) (Playwright form automation), [`auto-scrape`](https://github.com/Golden0Voyager/auto-scrape) (modular scraping framework), plus a daily check-in script collection.
*   **News, data & curation pipelines:** [`auto-curation`](https://github.com/Golden0Voyager/auto-curation) (global exhibition data pipeline), [`auto-horizon`](https://github.com/Golden0Voyager/auto-horizon) (AI news radar customized from upstream Horizon, with MCP entry point), [`auto-github`](https://github.com/Golden0Voyager/auto-github) (GitHub trend curation via Actions), [`x-digest`](https://github.com/Golden0Voyager/x-digest) (200+ KOLs → 5-minute brief).
*   **Media generation & creative experiments:** [`autoclip` (maintained fork)](https://github.com/Golden0Voyager/autoclip) (AI video clipping, fork of `zhouxiaoka/autoclip`, MCP server entry), [`auto-motion`](https://github.com/Golden0Voyager/auto-motion) (Agnes image/video scaffold), [`auto-fractal`](https://github.com/Golden0Voyager/auto-fractal) (《溯源与异化》 generative art), [`auto-animation`](https://github.com/Golden0Voyager/auto-animation) (18 web-animation experiences), plus local `auto_watermark` / `auto_cad` engines. Health side: [`auto-training`](https://github.com/Golden0Voyager/auto-training) (marathon coach) rides on Garmin/nutrition MCP telemetry.
*   **Pattern:** Each `auto_*` tool is a complete loop (ingest → transform → deliver) with its own CI gate — the same curatorial frame applied to everyday automation.

### 📖 smoothie-reader (AI-Assisted EPUB Reader & Zero-Friction UX)
*   **Context:** One of my earliest personal tools, built when LLMs had weak spatial awareness and high latency.
*   **Core Engineering:** Integrated `Edge-TTS` for natural audio synthesis, customized translation pipelines, and clean epub formatting.
*   **HCI Innovation:** Instead of cluttering the UI with heavy sidebar chats, I hid the AI logic behind frictionless, context-aware highlights. Designed hidden micro-interactions and interactive Easter eggs to offset cognitive load, proving that the most effective AI assistant is one whose complexity remains invisible.
*   **GitHub:** [github.com/Golden0Voyager/smoothie-reader](https://github.com/Golden0Voyager/smoothie-reader)

### 📈 quant-agents (formerly Trading-Agents-A-Share — Domestic A-Share Multi-Agent Quantitative Platform)
*   **Context:** Forked and customized multi-agent trading debate frameworks for the specific nuances of the Chinese A-share market; now the debate engine inside the A-Share Quant Stack above.
*   **Core Engineering:** Structured three-engine financial news scrapers (AkShare integrations) and designed automated debate protocols between multiple LLM personas (Trader, Risk Analyst, Strategist).
*   **Optimization:** Tailored system prompts to output deterministic JSON schemas, keeping prompt payloads strictly within standard context limits.
*   **GitHub:** [github.com/Golden0Voyager/quant-agents](https://github.com/Golden0Voyager/quant-agents)

### 🔌 Custom Micro MCPs (`garmin-mcp-lite`, `auto-nutrition`, `kimi-code-usage`, `sugar-bee`, `auto-f1`, `auto-hub`)
*   **Context:** Designed custom Model Context Protocol tools for personal life-logging and telemetry without the overhead of heavy commercial API schemas.
*   **Core Engineering:** Wrote highly compact Python servers that parse specific telemetry data structures and feed them into the model context only when requested. [`garmin-mcp-lite`](https://github.com/Golden0Voyager/garmin-mcp-lite) compresses 80+ Garmin API tools into 10 high-density ones; [`kimi-code-usage`](https://github.com/Golden0Voyager/kimi-code-usage) (15★, my most-starred repo) tracks Kimi plan quota via CLI + MCP + VS Code extension; [`sugar-bee`](https://github.com/Golden0Voyager/sugar-bee) exposes family health records (glucose/BP/weight/meds) as read-only MCP queries; [`auto-f1`](https://github.com/Golden0Voyager/auto-f1) serves Formula 1 live+historical telemetry (OpenF1/FastF1, 12+ tools) to agents, and [`auto-hub`](https://github.com/Golden0Voyager/auto-hub) aggregates the `auto_*` family's MCP entry points behind one gateway.
*   **Token Strategy:** Replaced bulky standard integrations with minimal payload tools, reducing context usage and eliminating token waste during continuous agent loops.

---

## 📖 Academic Literature & Research Ledger

I maintain a structured study of Machine Learning and AI architecture research. My current reading ledger comprises **143 academic papers** across five core pillars:

### 1. MoE Architecture & System Efficiency (MLA / Model Optimization)
*   *Key Readings:* DeepSeek-V2 (Multi-head Latent Attention / KV Cache compression), DeepSeek-V3 (Auxiliary-loss-free load balancing), FlashAttention 1 & 2 (IO-aware exact attention), QLoRA.
*   *Practical Value:* Understanding the mathematical limitations of attention KV cache allows me to design deterministic routing pipelines that prevent memory bottlenecking in long-running agent contexts.

### 2. Reinforcement Learning & Test-Time Compute (Reasoning Models)
*   *Key Readings:* DeepSeek-R1 (Incentivizing reasoning behaviors via RL without SFT), DeepSeek-Prover-V1.5 (Theorem proving in Lean 4 via RMaxTS MCTS variant), DPO (Direct Preference Optimization), PRO.
*   *Practical Value:* Designing agent state machines that mirror tree-search mechanisms for code verification and complex decision processes.

### 3. World Models & Generative Simulation
*   *Key Readings:* World Models (Ha & Schmidhuber 2018), GAIA-1 (Generative World Model for Autonomous Driving), DriveDreamer4D (4D Driving Scene Representation), SIMA 2 (Gemini-powered AI Agent for 3D Virtual Worlds), HY-World 2.0.
*   *Practical Value:* Analyzing how neural networks simulate physical laws, applying these spatial concepts to improve 3D visual coherence in generative pipelines.

### 4. AI for Science & Automated Scientific Discovery
*   *Key Readings:* AlphaFold 2 & AlphaFold 3 (Biomolecular structure prediction), Boltz-1, GNoME (Scaling deep learning for materials discovery), GraphCast (GNN weather forecasting), The AI Scientist-v2 (Agentic tree search for automated paper writing).
*   *Practical Value:* Adapting automated research loops and tool-use topologies to standard software debugging pipelines.

### 5. Multimodal Alignment & Computer Vision Baselines
*   *Key Readings:* CLIP (Radford et al.), ViT (Dosovitskiy et al.), Swin Transformer (Shifted windows), ViLT (Minimal multimodal VLP), Janus-Pro (Unified multimodal understanding and generation).
*   *Practical Value:* Fine-grained prompt weight design and guidance control in ComfyUI visual asset generation.

---

## 💼 Professional Experience

### 新绎美术馆 (Xinyi Art Museum), Beijing  
**Exhibition Director (展览总监)**  
*2024.02 - 2024.12*
*   **Portfolio Management:** Directed the scheduling, layout, and narrative strategies across 14 distinct exhibition galleries. Managed an on-site execution team of 10 people.
*   **AI Workflow Integration:** Initiated and deployed a local RAG (Retrieval-Augmented Generation) indexing system over internal historical databases to accelerate translation verification, cross-cultural documentation, and curatorial research, reducing administrative document turnaround.
*   **International Coordination:** Collaborated with international curators (including Fumio Nanjo) for the 1st Xinyi International Biennale, handling coordinate frameworks for hundreds of artists globally.

### 火栗喜特 Art Studio, Shanghai  
**Founder & Brand/Planning Director**  
*2022.01 - 2024.01*
*   **Interactive Spatial Design:** Designed physical space narratives and digital interactive touchpoints for premium brands.
*   **Key Projects:**
    *   *Deqing Tourism Geography & Humanities Pavillion* (Curation & interactive design).
    *   *Beijing Sound Art Museum* (Exhibition spatial planning & collection structure design).
    *   *Poly Real Estate (Expo Mansion)* (Brand strategy & programmatic spatial curation).
    *   *ARTiSTORY (Art Director)* (Conceptualized Location-Based Entertainment experiences leveraging globally licensed museum IP).

### 花样年·知美术馆 (ZHI Art Museum), Chengdu/Shanghai  
**Curator & Executive Director (策展人 & 执行馆长)**  
*2018.01 - 2021.11*
*   **Operations & Academic Curation:** Directed museum operations, budget modeling, and exhibition schedules (3-4 major exhibits annually) under the academic board. Managed a multidisciplinary team of 8.
*   **Art & Technology Exploration:** Curated Yin Xiuzhen’s large-scale installation exhibition *Unknown (未知)*, coordinating the pipeline of real-time API sentiment capture, real-time data visualizers, and daily high-precision 3D printing outputs.
*   **Bio-Art & Digital Exhibits:** Directed the international bio-art exhibition *Growth (生长)*, blending digital media with laboratory telemetry. Established the museum's "ZHI-MADE" design branding.

### 上海瀚源文化 (Shanghai Hanyuan Culture), Shanghai  
**Senior Curation Manager**  
*2016.09 - 2018.01*
*   Coordinated university calibration projects, including the Tongji University 110th Anniversary Exhibition. Managed institutional stakeholders, budgets, and public relations.

### 上海源谷文化传媒 (Shanghai Yuangu Culture Media), Shanghai  
**Project Manager / Curator Assistant**  
*2015.09 - 2016.09*
*   Managed logistics, customs clearance, and legal documentation for international blockbuster exhibitions (Picasso, Andy Warhol, and Egyptian antiquities).
*   **Digital Innovation:** Coordinated the engineering team to design and deploy early VR interactive viewing setups (Samsung Gear VR integration) for exhibition spaces.

---

## 🎓 Education

### 🇺🇸 Bowling Green State University, Ohio, USA  
**MFA in Digital Arts** | *2012.08 - 2014.05*
*   **GPA:** 3.96/4.00
*   **Honors:** Two-year full tuition scholarship | Nominated for the 2014 Distinguished Studio Arts Award | Member of the Golden Key International Honour Society.
*   **Assistantship:** Two years of Graduate Assistant teaching and lab operations.

### 🇨🇳 山东艺术学院 (Shandong University of Arts), China  
**BA in Digital & Multimedia** | *2007.09 - 2011.07*
*   **Honors:** 2011 National Scholarship Recipient | Shandong Provincial Outstanding Graduate | Winner of the Excellence Art Exhibition Award.

---

## 🎨 Creative Portfolios & Solo Exhibitions

*   **Solo Exhibition (2015):** *Imagery Records-The Memorial City (映像誌·荒城迹忆)*, Yantai Urban Art Museum, China.
*   **Solo MFA Exhibition (2014):** *DILEMMA (限境)*, Dorothy Uber Bryan Gallery, Ohio, USA.
