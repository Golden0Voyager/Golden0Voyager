<!--
  于海宁 (Haining Yu) — Creative Technologist / AI 应用与互动体验工程师
  方向: 创意技术 · 互动体验 · AI 工作流与艺术科技
  地点: 上海（接受远程 / 项目制 / 驻场合作）
  公开链接: github.com/Golden0Voyager | x.com/yhn0535 | 在线作品: golden0voyager.github.io/forest-breath
-->

# 于海宁 | Haining Yu

**Creative Technologist｜AI 应用与互动体验工程师**  
*数字艺术 MFA · 8 年+ 美术馆策展与内容统筹 · 把创意概念做成可运行的产品与人机交互体验*

GitHub: [github.com/Golden0Voyager](https://github.com/Golden0Voyager) ｜ X: [@yhn0535](https://x.com/yhn0535)  
地点：上海（接受远程、混合与项目制合作）

## 个人简介

数字艺术 MFA 出身，有 8 年以上美术馆策展与展览管理经验（曾任美术馆执行馆长、展览总监）。2025 年起独立研发，专注**生成艺术与互动网页、AI 策展数据工具、AI 全栈产品与 MCP 工具**：习惯用 agentic coding 工具链与 AI 工作流，把概念在数天内做成可运行、可验证的原型或产品，并为关键项目配置 CI 与测试门禁。

- **审美与叙事**：策展训练让我优先考虑观众动线、注意力与信息层级——这套方法直接用于交互体验设计、Agent 上下文预算与工具边界设计。
- **交付范围**：从实时 WebGL/GLSL 与 Web Audio 互动作品，到带数据库、测试与部署的 AI 全栈应用，再到发布在 PyPI / VS Code Marketplace / MCP Registry 的开发者工具。
- **公开可验证**：30+ 公开仓库；以下精选项目均附 repo 或在线 Demo。

## 精选项目

### 1. auto-fractal《溯源与异化》｜实时生成艺术与 AI 关键帧动画（公开）
[github.com/Golden0Voyager/auto-fractal](https://github.com/Golden0Voyager/auto-fractal)

- **实时渲染**：WebGL / GLSL 实时分形生成。
- **离线高保真**：Numba / CuPy 离线渲染，并与实时结果做一致性测试，兼顾屏幕与印刷/展陈输出。
- **AI 编排**：LLM 生成关键帧动画时间线，把提示词编排接入视觉生成流程。
- **色彩与工程**：ICC 输出级色彩管理（sRGB / Display P3 / AdobeRGB）；前后端测试与 CI。

### 2. Forest Breath 林间静听｜实时音画互动（在线 Demo）
[在线体验](https://golden0voyager.github.io/forest-breath/) ｜ [GitHub](https://github.com/Golden0Voyager/forest-breath)

- Three.js + Web Audio 全程序化生成，无外部音画素材：**5 片森林场景、7 种鸟鸣、3 种呼吸节律**。
- 声音与画面实时耦合：风大时树冠摇摆，鸟鸣时飞鸟掠过，蟋蟀声起时萤火虫闪烁。
- 自研参数自检脚本 + Vite 构建 + GitHub Actions CI + GitHub Pages 部署。

### 3. auto-curation｜面向美术馆 / 双年展的 AI 策展数据管线（公开）
[github.com/Golden0Voyager/auto-curation](https://github.com/Golden0Voyager/auto-curation)

- 持续追踪 **61 家全球美术馆与双年展**（含清迈 MAIIAM 当代艺术博物馆）的展览数据，**6 种采集策略** + 多供应商 LLM 降级链。
- **反幻觉数据治理**：缺失字段留空、不做数据合成；自动生成中英双语策展前言、概念与艺术家简介。
- FastAPI 服务 + ECharts 时间线 / 媒介 / 关系网络可视化；**601 个测试、100% 覆盖率**、GitHub Actions 每日健康检查。

### 4. sugar-bee 蜜蜂健康｜多模态 AI 全栈产品（公开）
[github.com/Golden0Voyager/sugar-bee](https://github.com/Golden0Voyager/sugar-bee)

- 多模态健康记录：文字 / 语音 / 照片 / PDF 化验单 → 结构化校验落库 → 趋势预测。
- 通过只读 / 写入 MCP 服务把健康数据开放给 AI Agent；多 LLM 供应商降级；适老化界面。
- Docker + Nginx 完整部署；**1,973 个测试通过、97% 覆盖率**。

### 更多公开项目

- **[garmin-mcp-lite](https://github.com/Golden0Voyager/garmin-mcp-lite)** — 36 个精选 Garmin 工具（27 个只读）的 MCP 服务；PyPI 发布 + 官方 MCP Registry 收录；100% 覆盖率门禁。
- **[kimi-code-usage](https://github.com/Golden0Voyager/kimi-code-usage)** — CLI + MCP + VS Code 扩展三端一体的 Kimi 套餐用量追踪工具（15★），PyPI 与 VS Code Marketplace 双上架。
- **[smoothie-reader](https://github.com/Golden0Voyager/smoothie-reader)** — 基于 Karpathy 开源 `reader3` 大幅扩展的 AI 辅助 EPUB 阅读器：Edge-TTS、翻译处理、就地划词交互；自研扩展约 7,400 行（服务端 2,022 行 + 前端 5,378 行）。
- **[auto-audiobook](https://github.com/Golden0Voyager/auto-audiobook)** — EPUB / MOBI / PDF → MP3 有声书管线，252 个测试 / 94% 覆盖率。
- **[auto-github](https://github.com/Golden0Voyager/auto-github)** — GitHub Actions 每日开源趋势 AI 策展管线，约 340 个测试。
- **[x-digest](https://github.com/Golden0Voyager/x-digest)** — 233 位科技 KOL → AI 评分 → 中英双语简报自动分发。
- **[auto-html](https://github.com/Golden0Voyager/auto-html)** — Markdown → HTML + AI 配图，76 个测试 / 91% 覆盖率。
- **A-Share Quant Stack（6 仓协同，非全部公开）** — AkShare 数据管线 → 720 万+ 行日线数据中台 → 选股 → LangGraph 多智能体辩论引擎（基于开源 TradingAgents 二次开发）→ React/TS + FastAPI/SSE 实时看板；展示大型数据产品的规划能力。

## 开源贡献

**can1357/oh-my-pi** — 4 个已合入上游 PR（编码 Agent 工具）：

- [#22140](https://github.com/can1357/oh-my-pi/pull/22140)：图片生成 / 编辑传输层支持模型级 `compat.extraBody` 参数，并锁定编辑引用优先的合并顺序。
- [#22533](https://github.com/can1357/oh-my-pi/pull/22533)：模型黑名单 / 禁用模型配置（disabledModels）。
- [#22940](https://github.com/can1357/oh-my-pi/pull/22940)：Xiaomi TTS 接入。
- [#23234](https://github.com/can1357/oh-my-pi/pull/23234)：Xiaomi ASR 接入。

## 工作经历

**独立研发｜Creative Technologist（自驱产品与开源项目）** ｜ 2025.01 – 至今

- **端到端独立交付**：独立完成从需求定义、交互设计、前后端实现到测试与部署的全流程，2025 年以来持续维护 30+ 公开仓库，聚焦生成艺术与互动网页、AI 策展数据工具、AI 全栈产品与 MCP 开发者工具。
- **代表成果（全部可公开验证）**：
  - **开发者工具**：`garmin-mcp-lite` 发布至 PyPI 并收录进官方 MCP Registry（36 个精选工具 / 27 个只读 / 100% 覆盖率）；`kimi-code-usage` 在 PyPI 与 VS Code Marketplace 双端上架（15★）；向 `can1357/oh-my-pi` 上游合入 4 个 PR（模型配置、图像传输、TTS、ASR）。
  - **AI 全栈与数据管线**：`sugar-bee` 多模态健康全栈产品，1,973 个测试通过、97% 覆盖率、Docker 部署；`auto-curation` 追踪 61 家全球美术馆与双年展（含清迈 MAIIAM），601 个测试、100% 覆盖率、每日 Actions 自动巡检。
  - **互动与生成艺术**：`auto-fractal`（WebGL/GLSL 实时分形 + LLM 关键帧 + ICC 输出级色彩）；`Forest Breath` 实时音画互动作品上线 GitHub Pages（5 片森林、全程序化音频合成）。
- **工程方式**：旗舰项目采用 PR 驱动开发与 CI 测试门禁；所有代表成果均可在 GitHub / PyPI / Marketplace / 在线 Demo 直接验证（链接见“精选项目”）。

**新绎美术馆（Xinyi Art Museum），北京｜展览总监** ｜ 2024.02 – 2024.12

- 统筹 14 个展厅的展览排期与内容叙事，定义项目范围，领导 10 人策展与执行团队。
- 主导构建并部署基于本地 RAG 的艺术资料智能检索系统，提升艺术文献整理、学术对比校对与中英双语翻译效率。
- 与国际策展人南条史生协作，落地第一届新绎国际双年展，协调数百位国际艺术家的参展技术指标。

**火栗喜特 Art Studio，上海｜创始人 / 品牌策划总监** ｜ 2022.01 – 2024.01

- 专注高端品牌及博物馆线下空间的物理叙事与数字互动触点规划；代表项目包括德清文旅《预演与复写》人馆 & 莫干山国际设计大展、北京声音艺术博物馆（空间动线与藏品交互内容）、上海保利·世博天悦（空间艺术装置统筹）。
- 担任 ARTiSTORY 艺术顾问总监：基于大英博物馆、卢浮宫等全球艺术 IP，策划沉浸式 Location-Based Entertainment 线下艺术交互体验。

**花样年·知美术馆（ZHI Art Museum），成都 / 上海｜策展人 & 执行馆长** ｜ 2018.01 – 2021.11

- 全面负责美术馆展览规划（每年 3–4 个大型学术展）与运营预算管理，向馆长和集团 CEO 汇报，管理 8 人跨职能团队。
- 独立主导尹秀珍大型跨媒体装置《未知》：打通并管理“外部实时 API 舆情情绪流 → 实时艺术渲染输出 → 每日高精度 3D 打印模型”的交互技术管线。
- 策划《生长》国际生物艺术大展，将前沿实验室生物遥测数据引入数字展演；推动“知·造”艺术衍生品品牌。

**上海瀚源文化，上海｜高级策展经理** ｜ 2016.09 – 2018.01

- 统筹校企合作与大型公共展览项目，主导同济大学 110 周年校庆校史展示馆展览的概念策划、预算管理及多方干系人联络。

**上海源谷文化传媒，上海｜项目经理 / 策展助理** ｜ 2015.09 – 2016.09

- 统筹毕加索、安迪·沃霍尔、埃及文物中国巡展等国际艺术 IP 引进项目的展品国际物流、清关报检及学术大纲编写。
- 组织并指导数字团队，在艺术展览现场研发部署基于三星 Gear VR 的沉浸式艺术虚拟体验空间。

## 教育背景

**美国鲍林格林州立大学（Bowling Green State University），俄亥俄州｜数字艺术 MFA** ｜ 2012.08 – 2014.05

- GPA 3.96/4.00；连续两年全额学费奖学金；2014 年提名美国杰出独立工作室艺术家奖；Golden Key 国际荣誉协会成员。
- 两年研究生助教（Graduate Assistant），负责机房设备维护管理与设计类课程教学。

**山东艺术学院｜数字媒体，文学学士** ｜ 2007.09 – 2011.07

- 2011 年国家奖学金；山东省优秀毕业生；山东艺术学院优秀学生作品展一等奖。

## 个人艺术展览

- **2015**《映像誌·荒城迹忆》于海宁个展，烟台城市美术馆
- **2014**《DILEMMA（限境）》数字媒体艺术个展，Dorothy Uber Bryan Gallery（美国俄亥俄州）

## 技术栈与工具

- **创意编程与互动**：Three.js / WebGL / GLSL、Web Audio、TouchDesigner、Processing、Arduino、HTML / CSS / JavaScript / TypeScript。
- **生成式媒体**：ComfyUI（Flux / SDXL / ControlNet / IP-Adapter 等，API 编程驱动）。
- **AI 与工程**：Python（FastAPI、LangGraph、pytest）、MCP 自定义服务、RAG / 语义检索、SQLite、多供应商 LLM 编排与降级、Docker / Nginx、Git / GitHub Actions CI。
- **Agentic coding 工作流**：Claude Code、Oh My Pi、OpenCode 等；用 rtk（Rust Token Killer）透明代理过滤冗余命令输出，按自测口径可节省约 80–90% 的 Agent 命令输出 Token。
- **语言**：中文（母语）；英文可作工作语言（美国 MFA 全奖，长期国际策展协作）。

## 研究与知识管理

持续维护公开的 ML / AI 论文阅读账本（`papers.csv`，143 篇）。直接影响工程决策的几条：

- DeepSeek-V2 MLA / FlashAttention → 上下文预算意识：工具保持窄、按需返回，长任务拆并行调用；
- DeepSeek-R1 / 树搜索类推理 → Agent 重试、分支与校验步骤的设计；
- CLIP / ViT 等多模态对齐 → 生成管线中的提示词权重与区域控制。
