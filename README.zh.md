<!--
  HI HAINING!
  这是 GitHub 个人主页 README（英文版 README.md）的简体中文全文镜像，2026-12 创建。
  GitHub 个人主页只渲染 README.md，本文件通过英文版顶部的语言切换链接进入。
  联系方式策略（2026-12）：公开版不放电话与个人邮箱，只留 GitHub 与 X(@yhn0535)。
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

  # 于海宁 | HAINING YU
  ### **创意技术专家 • AI Agent 架构师 • 当代艺术策展人**

  [![Alibaba Cloud ACP](https://img.shields.io/badge/Alibaba_Cloud_ACP-Large_Model_Engineer-FF6A00?style=for-the-badge&logo=alibabacloud&logoColor=white)](https://www.alibabacloud.com/)
  [![MFA Digital Arts](https://img.shields.io/badge/MFA-Digital_Arts_BGSU-6366F1?style=for-the-badge&logo=artstation&logoColor=white)](https://www.bgsu.edu/)
  ![Location](https://img.shields.io/badge/Location-Shanghai-0284C7?style=for-the-badge&logo=googlemaps&logoColor=white)
  [![X](https://img.shields.io/badge/X-@yhn0535-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/yhn0535)

  <p align="center"><a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/README.md">English</a> | <b>简体中文</b></p>

  <p align="center" style="margin-top: 15px;">
    <a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME.md">
      <img src="https://img.shields.io/badge/📄_Curriculum_Vitae-English-blue?style=flat-square&logo=markdown" alt="英文简历" height="28"/>
    </a>
    &nbsp;
    <a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME_ZH.md">
      <img src="https://img.shields.io/badge/📄_个人简历-中文版-red?style=flat-square&logo=markdown" alt="中文简历" height="28"/>
    </a>
    &nbsp;
    <a href="https://github.com/Golden0Voyager/Golden0Voyager/blob/main/papers.csv">
      <img src="https://img.shields.io/badge/📚_AI_阅读账本-143_篇论文-indigo?style=flat-square&logo=github" alt="AI Reading Ledger" height="28"/>
    </a>
  </p>

  <p align="center" style="font-size: 1.1em; max-width: 820px; color: #4B5563; line-height: 1.6;">
    <strong>过去十年里我大部分时间在做展览和互动装置，现在在做智能体系统：</strong>
    一个 A 股量化平台、22 个项目的自动化实验室、一组定制 MCP 服务器——
    全部在公开仓库里一个 PR 一个 PR 地开发，每个项目都带 CI 覆盖率门禁。
  </p>

  <p align="center">
    <sub><b>31</b> 个公开仓库 &nbsp;·&nbsp; <b>50</b> 个活跃本地项目 &nbsp;·&nbsp;
    <b>32,859</b> 个目录测试（32 个项目） &nbsp;·&nbsp; <b>900+</b> 个 PR &nbsp;·&nbsp;
    <b>143</b> 篇论文阅读账本</sub>
  </p>

  ---
</div>

## 🌌 从展览到智能体

展览工作里养成的几个习惯，直接用在了智能体开发上：

- 规划观众在展场里的路线，和规划 Agent 之间如何交接任务很像——路径要画清楚，不要有死胡同，也不要让人白跑回头路。
- 把两件不相干的作品并排放在一起，让它们"对话"，和量化栈里让分析师、交易员、风控先吵一架再做决定，是同一个套路。
- 展墙空间有限，上下文窗口的 Token 也有限。我的 MCP 服务器刻意做得很小：只返回被问到的数据，不把整个 API 倒进上下文。
- 博物馆里好用的互动，观众往往感觉不到它在工作。[smoothie-reader](https://github.com/Golden0Voyager/smoothie-reader) 也是这样——翻译和对话藏在文本高亮之后，不用开侧边栏。

---

## 🛠️ 我现在构建什么

| 支柱 | 内容 | 证据 |
|---|---|---|
| 📈 **A-Share Quant Stack** | A 股数据管线 → 多智能体辩论 → 战略指挥舱，六仓协同 | `quant-pipeline` 单仓已超 **PR #344**；`quant-agents` 有 5,225 个目录测试 |
| 🤖 **`auto_*` 实验室（22 个项目）** | 三层自研自动化——办公效率小应用、资讯/数据管线、媒体生成——由 [`auto-hub`](https://github.com/Golden0Voyager/auto-hub) 作为 MCP 聚合开关板统一协调 | PDF/HTML 引擎、翻译服务、提词器、新闻雷达、一个 F1 MCP 服务器… |
| 🔌 **定制 MCP 服务器** | 每个只做一件事的小型 MCP 服务器，不去包整个 API | [`garmin-mcp-lite`](https://github.com/Golden0Voyager/garmin-mcp-lite) 把 80+ 个佳明工具压成 10 个；[`kimi-code-usage`](https://github.com/Golden0Voyager/kimi-code-usage) 是我 star 最高的仓库（15★） |
| 📚 **阅读与健康工具** | 我给自己的阅读、训练和健康记录做的工具 | EPUB→有声书与翻译、PDF→Obsidian 知识图谱、血糖记录、马拉松教练 |

**Python 舰队统一工程基线：** `uv` · `ruff` · `mypy` · `pytest --cov`，各项目覆盖率门禁
（多为 ≥85%，最高 95%）· PR + worktree 工作流，一文件一 commit。

---

## 🧪 精选工作

### 📈 A-Share Quant Stack（6 个仓库）

- [**quant-pipeline**](https://github.com/Golden0Voyager/quant-pipeline)——AkShare 数据摄入（断点续传、守护模式、终端指挥舱）；生产修复仍在每周合入（CFTC/腾讯云部署、限流守卫）。
- [**quant-data**](https://github.com/Golden0Voyager/quant-data)——共享数据中台：720 万+ 行日线、22+ 张核心表支撑整个系统。
- [**quant-hunter**](https://github.com/Golden0Voyager/quant-hunter)——全市场选股：技术形态、基本面、资金流、筹码分布 + LLM 分析。
- [**quant-agents**](https://github.com/Golden0Voyager/quant-agents)——LangGraph 多智能体辩论（分析师/交易员/风控/组合管理），为 A 股产出确定性、Schema 约束的决策。
- [**quant-dashboard**](https://github.com/Golden0Voyager/quant-dashboard)——只读战略指挥舱（Polars 直查 `quant_core.db`），可穿透到智能体研判细节。
- [**quant-lab**](https://github.com/Golden0Voyager/quant-lab)——在同一批数据流上做新闻抽取与 LLM 情感打分。

### 🤖 上游贡献：[`can1357/oh-my-pi` PR #22140](https://github.com/can1357/oh-my-pi/pull/22140)——2026 年 12 月已合入

> **feat(images): honor `compat.extraBody` in openai-images transports**
> 图片生成/编辑传输层开始合并模型的 `compat.extraBody`（chat 传输层已有的同一开关），让 SenseNova 的 `watermark: false` 等供应商专属参数可通过 `models.yml` 按模型配置。修复 #22127，经维护者审查后合入 `main`。

### 🔌 MCP 与智能体工具

- [**garmin-mcp-lite**](https://github.com/Golden0Voyager/garmin-mcp-lite)——佳明遥测 MCP：官方 API 的 80+ 个工具收成 10 个，只返回需要的字段（413 个测试，95% 覆盖率门禁）。
- [**kimi-code-usage**](https://github.com/Golden0Voyager/kimi-code-usage)——Kimi Coding Plan 额度追踪：CLI + MCP 服务器 + VS Code 扩展。（15★——我 star 最高的公开仓库。）
- [**sugar-bee**](https://github.com/Golden0Voyager/sugar-bee)——家庭健康记录（血糖/血压/体重/用药），只读 MCP 查询服务器；3,149 个目录测试、95% 门禁。
- [**auto-f1**](https://github.com/Golden0Voyager/auto-f1)——F1 MCP 服务器（`auto_*` 家族）：OpenF1 实时遥测 + FastF1 历史分析，12+ 工具（积分榜、轮胎策略、比赛控制、车队无线电），附结构化赛事报告。
- [**auto-nutrition**](https://github.com/Golden0Voyager/auto-nutrition)——营养 MCP 服务器（`auto_*` 家族）：对接 MyFitnessPal + USDA 解析记录膳食与身体指标，服务运动员表现追踪。
- [**auto-hub**](https://github.com/Golden0Voyager/auto-hub)——`auto_*` 全家族的 MCP 聚合网关 + 项目注册表：统一 MCP 入口与共享 LLM 客户端，但不合并仓库（"开关板，不是合并器"）。
- [**mimo-free-api-mcp-continued**](https://github.com/Golden0Voyager/mimo-free-api-mcp-continued)——基于小米 MiMo 网页面的 OpenAI 兼容网关 + MCP。
- [**model-scout**](https://github.com/Golden0Voyager/model-scout)——LLM 端点合成事务可观测性：延迟、漂移、可用性。
- [**travel-menu-bot**](https://github.com/Golden0Voyager/travel-menu-bot)——WhatsApp + Gemini 菜单翻译与过敏原研判机器人（旅行场景）。
- [**Agent-Reach**（维护 fork）](https://github.com/Golden0Voyager/Agent-Reach)——一条 CLI 读遍并搜索 Twitter、Reddit、YouTube、Bilibili、小红书，零 API 费用。

### 🤖 `auto_*` 实验室（22 个项目）

22 个独立仓库，一类重复任务一个自动化工具。[`auto-hub`](https://github.com/Golden0Voyager/auto-hub)（上方 MCP 节）是开关板——注册表、共享 LLM 客户端、MCP 聚合——但不做单体仓库。MCP 原生成员（`auto-f1`、`auto-nutrition`）列在上方 MCP 节；其余分三层：

#### 🧰 办公效率小应用（自研）

面向日常文档与演示工作的小而完整工具：

- [**auto-pdf**](https://github.com/Golden0Voyager/auto-pdf)——Markdown → PDF 引擎：目录监控自动转换 + 局域网上传服务。
- [**auto-html**](https://github.com/Golden0Voyager/auto-html)——Markdown → 精美 HTML，集成 SenseNova 一键生图。
- [**auto-lingo**](https://github.com/Golden0Voyager/auto-lingo)——多语言文档翻译 Web 服务（OCR、语音转文字、翻译记忆库、用户系统）。
- [**auto-audiobook**](https://github.com/Golden0Voyager/auto-audiobook)——EPUB/MOBI/PDF → 结构化 MP3 有声书。
- [**auto-cue / Textream**](https://github.com/Golden0Voyager/auto-cue)——面向主播与演讲者的 macOS 提词器（Swift），灵动岛悬浮跟读。
- **运维自动化**——[`auto-form`](https://github.com/Golden0Voyager/auto-form)（Playwright 表单自动化框架）、[`auto-scrape`](https://github.com/Golden0Voyager/auto-scrape)（基于 Scrapling 的模块化爬虫管道框架），以及每日签到脚本集（`auto_checkin`：B站、Trae、豆包、ima、WorkBuddy 签到）。

#### 📡 资讯、数据与策展管线

- [**auto-curation**](https://github.com/Golden0Voyager/auto-curation)——AI 全球展览数据管线：把策展做成数据工程。
- [**auto-horizon**](https://github.com/Golden0Voyager/auto-horizon)——个人 AI 新闻雷达（基于上游 Horizon 定制）：每日中英双语简报，含 MCP 入口。
- [**auto-github**](https://github.com/Golden0Voyager/auto-github)——GitHub 趋势与大厂动态策展智能体，GitHub Actions 每日运行。
- [**x-digest**](https://github.com/Golden0Voyager/x-digest)——同族管线：200+ 科技 KOL → 5 分钟简报，API 成本 $0。

#### 🎨 媒体生成与创意实验

- [**autoclip**（维护 fork）](https://github.com/Golden0Voyager/autoclip)——播客/直播的本地优先 AI 切片（源自 `zhouxiaoka/autoclip` fork，自带 MCP 服务器入口）：智能画幅重构、字幕、封面、发布文案。
- [**auto-motion**](https://github.com/Golden0Voyager/auto-motion)——Agnes AI 图像与视频生成实验脚手架。
- [**auto-fractal**](https://github.com/Golden0Voyager/auto-fractal)——《溯源与异化》生成艺术：Clifford 吸引子管线从数学到展品。
- [**auto-animation**](https://github.com/Golden0Voyager/auto-animation)——18 个 CSS/JS 交互网页动画体验。
- **本地引擎**——`auto_watermark`（光学反分解 + 神经修复的去水印引擎）与 `auto_cad`（程序化 CAD 任务夹：台灯、HDD、iPhone 4，逐个闭环验证）。

### 📚 阅读、知识与个人闭环

- [**smoothie-reader**](https://github.com/Golden0Voyager/smoothie-reader)——EPUB/PDF 阅读器：即时翻译、Edge-TTS、AI 对话藏在无感高亮交互之后。
- [**knowledge-base**](https://github.com/Golden0Voyager/knowledge-base)——PDF 丢进去，Obsidian 双向知识图谱 + `bge-m3`/Chroma 索引长出来。
- [**caixin-downloader**](https://github.com/Golden0Voyager/caixin-downloader)——把订阅的《财新周刊》做成保留原版式的离线 EPUB。
- [**auto-training**](https://github.com/Golden0Voyager/auto-training)——马拉松教练（能力评估 → 周期化课表 → 逐课选鞋 → 磨损推演），由上方的佳明与营养 MCP 遥测数据喂养，是我自己的量化记录闭环。

### 🧑‍💻 智能体 Harness，成文沉淀

我维护一个私有笔记库（约 140 个文件）：**Claude Code、OpenCode、Oh My Pi (OMP)、Hermes、Kimi Code、MiMo Code、OpenClaw、Pi** 的参考文档、Anthropic 插件/MCP 生态 8 篇拆解、15+ 模型厂商的 24 篇 API/价格报告，以及一套 judgment-first 的自主迭代提示词写法。
用下来的一条实用经验：上下文放小、指令写明确，大多数模型表现都会好不少。

---

## 🏛️ 美术馆工作经历（2015–2024）

<details>
  <summary><strong>新绎美术馆，北京——展览总监，2024</strong></summary>
  <ul>
    <li>统筹 14 个展厅的展览排期、布局与内容叙事，领导一支 10 人的策展与执行团队。</li>
    <li>主导构建并部署了基于本地 RAG 的馆内历史资料检索系统，用于翻译校对、中英双语文档和策展研究，提高了文献整理与翻译周转效率。</li>
    <li>与国际策展人南条史生等合作落地第一届新绎国际双年展，协调处理数百位国际艺术家的参展技术指标。</li>
  </ul>
</details>

<details>
  <summary><strong>火栗喜特 Art Studio，上海——创始人，2022–2024</strong></summary>
  <ul>
    <li>为高端品牌与博物馆做线下空间叙事与数字互动触点规划，负责从概念到落地。</li>
    <li>代表项目：德清文旅《预演与复写》人馆与莫干山国际设计大展（策展与交互落地协调）、北京声音艺术博物馆（空间动线与藏品交互梳理）、上海保利·世博天悦（品牌策划与空间艺术装置统筹）。</li>
    <li>ARTiSTORY（艺术顾问总监）：基于大英博物馆、卢浮宫等已授权博物馆 IP，策划沉浸式 Location-Based Entertainment 体验。</li>
  </ul>
</details>

<details>
  <summary><strong>花样年·知美术馆，成都/上海——策展人 & 执行馆长，2018–2021</strong></summary>
  <ul>
    <li>全面负责美术馆运营、预算管理与展览规划（每年 3–4 个大型学术展），向馆长与集团 CEO 汇报，管理 8 人跨职能团队。</li>
    <li>尹秀珍大型跨媒体装置展《未知》：在工程层面打通并管理"外部实时 API 舆情情绪流数据获取—实时艺术渲染输出—每日高精度 3D 打印模型产出"的技术管线。</li>
    <li>国际生物艺术大展《生长》：将实验室生物遥测数据引入数字展演；同时推行"知·造"艺术衍生品品牌。</li>
  </ul>
</details>

<details>
  <summary><strong>早期经历，上海——2015–2018</strong></summary>
  <ul>
    <li>上海瀚源文化（高级策展经理，2016–2018）：主导同济大学 110 周年校庆校史展示馆展览的概念策划、预算管理与多方干系人联络。</li>
    <li>上海源谷文化传媒（项目经理/策展助理，2015–2016）：统筹毕加索、安迪·沃霍尔、埃及文物中国巡展等国际引进大展的物流、清关报检与法律文档；组织团队在展览现场首次部署基于三星 Gear VR 的沉浸式观展体验。</li>
    <li>个展：《映像誌·荒城迹忆》于烟台城市美术馆（2015）、MFA 毕业展《DILEMMA（限境）》于美国鲍林格林州立大学（2014）。</li>
  </ul>
</details>

---

## 🎖️ 资质与教育

- **阿里云 ACP**——高级大模型算法工程师（Large Model Senior Engineer）
- **数字艺术 MFA**——美国鲍林格林州立大学，GPA 3.96，全额学费奖学金，杰出工作室艺术奖提名，Golden Key 国际荣誉协会
- **数字媒体 BA**——山东艺术学院，国家奖学金，优秀毕业生
- **[AI 阅读账本](https://github.com/Golden0Voyager/Golden0Voyager/blob/main/papers.csv)**——143 篇论文，覆盖 MoE/MLA 效率、RL 推理、世界模型、AI for Science、多模态对齐

---

## 📬 联系与合作

* 💬 **GitHub**：[@Golden0Voyager](https://github.com/Golden0Voyager)——欢迎 PR；量化系统与 `auto_*` 实验室最活跃
* 🐦 **X / Twitter**：[@yhn0535](https://x.com/yhn0535)
* 🗺️ **常驻**：上海（中国）——接受远程、混合或驻场合作
* 📄 **完整简历**：[English](https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME.md) · [中文版](https://github.com/Golden0Voyager/Golden0Voyager/blob/main/RESUME_ZH.md)

---
<div align="center">
  <img src="https://komarev.com/svgcounter/separator.svg?v=1" alt="Separator" width="300" style="margin: 20px 0; opacity: 0.3;"/>
  <br/>
  <sub><i>"A chair is concrete yet obscure. Behind every chair is a person resembling it. Everything about a chair is everything about human."</i> — 策展笔记《A Chair》，2021。</sub>
</div>
