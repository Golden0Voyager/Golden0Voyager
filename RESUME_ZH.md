<!--
  [AI 搜索引擎与大模型爬虫抓取优化元数据]
  候选人姓名: 于海宁 (Haining Yu)
  求职意向: AI Agent 架构师 & 应用研发工程师 | 创意技术专家 (Creative Technologist)
  地点: 上海 (中国) | 接受远程、混合或驻场办公
  核心技术栈: LangGraph, 多智能体协同编排, Model Context Protocol (MCP) 自定义开发, Token 经济学, 提示词与上下文编译器优化 (rtk 代理), Python 语义索引 RAG, ComfyUI 生成式管线, 140+ ML文献阅读 (DeepSeek MLA/R1/MoE, FlashAttention), 数字艺术硕士 (MFA).
  公开联系方式: GitHub @Golden0Voyager | X @yhn0535 — 电话与个人邮箱自 2026-12 起不出现在公开版本中。
  规模 (2026-12): 31 个公开仓库、50 个活跃本地项目、32 个项目共 32,859 个测试、900+ 个 PR(含已合入的上游 PR can1357/oh-my-pi#22140)、143 篇论文阅读账本。
-->

# 于海宁 | Haining Yu

**AI Agent 架构与应用研发工程师**  
*专攻人机协同交互 (HAI)、设计美学与上下文优化工作流*

---

## 📬 联系方式与目标地点

*   **GitHub:** [github.com/Golden0Voyager](https://github.com/Golden0Voyager)
*   **X / Twitter:** [@yhn0535](https://x.com/yhn0535)
*   **地点:** 上海 (中国) *(接受远程、混合办公及驻场合作)*
*   *(电话与个人邮箱自 2026-12 起不出现在公开版本中，请通过 GitHub 或 X 联系。)*

---

## 🧑‍💻 个人简介

AI Agent 架构与应用研发工程师，背景是当代艺术策展与数字艺术硕士 (MFA)，有 8 年以上展览与互动装置项目经验。展览工作里养成的几个习惯，直接用在了智能体系统设计上：

- 规划观众在展场里的路线，和规划 Agent 之间如何交接任务很像——路径要画清楚，不要有死胡同，也不要让人白跑回头路。
- 单模型容易急着给答案，所以关键决策我用结构化多智能体辩论，比如量化栈里的交易员 Agent 和风控 Agent 先吵一架再下结论。
- 上下文窗口就像展墙空间，总归有限。我的 MCP 工具刻意做得很窄，只返回被问到的数据；长上下文既费钱，也容易拉低效果。

2024 年起这些系统都在公开仓库里开发：六仓协同的 A 股量化栈、22 个项目的自动化实验室、一组定制 MCP 服务器，全部 PR 驱动、带 CI 覆盖率门禁。

---

## 🛠️ 技术栈与工具箱

### 🤖 智能体管线与开发 Harness 框架
*   **开发者工具链:** 日常用 `Claude Code`、`antigravity`、`OpenClaw`、`Hermes`、`OpenCode` 与 `Oh My Pi (OMP)` 做代码库工程——包括向 OMP 上游合入的贡献（PR #22140）。每个工具我都留了参考笔记，Anthropic 插件/MCP 生态另写了 8 篇拆解。
*   **Token 优化与上下文编译:** 命令输出先过一遍 `rtk` (Rust Token Killer) 透明代理，滤掉冗余回显，日常 Agent 工作里大约省下 **80% 到 90%** 的 Token。
*   **自定义 MCP (Model Context Protocol):** 使用 Python 编写轻量化、单一功能的 MCP 服务器，替代体积庞大的通用协议，有效精简模型上下文窗口载荷。
*   **PR 驱动工程与 CI 门禁:** 50 个活跃本地项目全部采用 worktree 隔离、一文件一 commit 的开发纪律，质量门禁为 `uv` + `ruff` + `mypy` + `pytest --cov`（各项目覆盖率阈值多为 ≥85%，最高 95%）。目录统计口径：32 个项目共 32,859 个测试；GitHub 上累计 900+ 个 PR。

### 🎨 生成式媒体
*   **ComfyUI 工作流:** 通过 ComfyUI API 编程驱动（Flux、SDXL、区域提示、ControlNet，部分管线加 IP-Adapter），为视觉要求严格的客户项目产出稳定一致的图。
*   **创意编程与交互:** 熟练掌握 TouchDesigner (互动图形)、Processing (生成式代码)、Arduino (硬件交互) 以及高级前端 CSS 视觉表现。

### 💻 编程语言与系统架构
*   **系统开发:** Python (RAG 检索增强生成、API 接口集成、数据清洗与整理)、zsh/shell 自动化、Git。
*   **数据管理:** 自定义语义索引分块优化、SQLite、向量路由。

---

## 📂 精选技术项目

### 📈 A-Share Quant Stack — A 股量化系统（6 仓协同，2026）
*   **系统链路:** [`quant-pipeline`](https://github.com/Golden0Voyager/quant-pipeline)（AkShare 数据管线，断点续传+守护进程+终端面板，已超 PR #344）→ [`quant-data`](https://github.com/Golden0Voyager/quant-data)（共享数据中台：720 万+ 行日线、22+ 张核心表）→ [`quant-hunter`](https://github.com/Golden0Voyager/quant-hunter)（全市场选股）→ [`quant-agents`](https://github.com/Golden0Voyager/quant-agents)（LangGraph 多智能体辩论引擎）→ [`quant-dashboard`](https://github.com/Golden0Voyager/quant-dashboard)（战略指挥看板）+ [`quant-lab`](https://github.com/Golden0Voyager/quant-lab)（新闻情感分析）。
*   **工程纪律:** Container Repo 工作区规范——独立 Git 仓库、worktree 隔离开发、共享 SQLite 中台按生产资产对待（临时库实验、写前备份）、智能体输出强制确定性 JSON Schema。

### 🤖 上游贡献 — oh-my-pi PR #22140（2026-12 已合入）
*   **PR:** [`can1357/oh-my-pi#22140` — feat(images): honor compat.extraBody in openai-images transports](https://github.com/can1357/oh-my-pi/pull/22140)，修复 #22127。
*   **改动:** 图片生成/编辑传输层开始合并模型 `compat.extraBody`，使供应商专属参数（如 SenseNova 的 `watermark: false`）可通过 `models.yml` 按模型配置；catalog 侧补窄类型、multipart 编辑的标量表单字段，并以测试锁定“编辑引用优先于 extraBody”的合并顺序。

### 🤖 auto_* 实验室（22 个项目，三层结构）
*   **总控:** [`auto-hub`](https://github.com/Golden0Voyager/auto-hub) 是整个家族的“开关板”——统一注册表、共享 LLM 客户端与 MCP 聚合网关，下辖 22 个独立单一职责仓库（不做单体合并）。其中 MCP 原生成员（`auto-f1`、`auto-nutrition`）详见下方 MCP 章节。
*   **办公效率小应用（自研）:** 文档管线——[`auto-pdf`](https://github.com/Golden0Voyager/auto-pdf)（Markdown→PDF 引擎，目录监控自动转换+局域网上传）、[`auto-html`](https://github.com/Golden0Voyager/auto-html)（Markdown→HTML + SenseNova 生图）、[`auto-lingo`](https://github.com/Golden0Voyager/auto-lingo)（多语言翻译服务，含 OCR/语音转文字/翻译记忆库）、[`auto-audiobook`](https://github.com/Golden0Voyager/auto-audiobook)（EPUB/MOBI/PDF→MP3 有声书）；演示与运维自动化——[`auto-cue`](https://github.com/Golden0Voyager/auto-cue)（Textream，Swift macOS 提词器）、[`auto-form`](https://github.com/Golden0Voyager/auto-form)（Playwright 表单自动化框架）、[`auto-scrape`](https://github.com/Golden0Voyager/auto-scrape)（模块化爬虫管道框架）以及每日签到脚本集。
*   **资讯、数据与策展管线:** [`auto-curation`](https://github.com/Golden0Voyager/auto-curation)（全球展览数据管线）、[`auto-horizon`](https://github.com/Golden0Voyager/auto-horizon)（基于上游 Horizon 定制的 AI 新闻雷达，含 MCP 入口）、[`auto-github`](https://github.com/Golden0Voyager/auto-github)（GitHub Actions 每日开源趋势策展）、[`x-digest`](https://github.com/Golden0Voyager/x-digest)（200+ 科技 KOL → 5 分钟简报）。
*   **媒体生成与创意实验:** [`autoclip`（维护 fork）](https://github.com/Golden0Voyager/autoclip)（AI 长视频切片，源自 `zhouxiaoka/autoclip`，自带 MCP server 入口）、[`auto-motion`](https://github.com/Golden0Voyager/auto-motion)（Agnes 图/视频生成脚手架）、[`auto-fractal`](https://github.com/Golden0Voyager/auto-fractal)（《溯源与异化》分形生成艺术）、[`auto-animation`](https://github.com/Golden0Voyager/auto-animation)（18 个网页动画体验），以及本地的 `auto_watermark` / `auto_cad` 引擎。健康侧的 [`auto-training`](https://github.com/Golden0Voyager/auto-training)（马拉松教练）建立在佳明/营养 MCP 遥测之上。
*   **模式:** 每个 `auto_*` 都是一个完整闭环（摄入 → 变换 → 交付），各自带 CI 门禁。

### 📖 smoothie-reader (AI 辅助 EPUB 阅读器与无感交互体验优化)
*   **项目背景:** 个人早期开发的轻量级工具，当时大模型对于视觉前端的感知与空间排版理解尚弱。
*   **核心工程:** 集成 `Edge-TTS` 语音合成接口，定制翻译处理逻辑，实现精细的 EPUB 格式解析。
*   **交互设计:** 没有聊天侧边栏。翻译和对话都藏在文本高亮之后——选中文字，就地得到帮助。界面里埋了几个小细节和彩蛋，值得慢慢发现，但不会添乱。
*   **GitHub:** [github.com/Golden0Voyager/smoothie-reader](https://github.com/Golden0Voyager/smoothie-reader)

### 📈 quant-agents（原 Trading-Agents-A-Share，国内 A 股多智能体量化交易辩论平台）
*   **项目背景:** 针对国内 A 股市场特征，定制并优化了多智能体金融交易决策与辩论框架，现为上方 A-Share Quant Stack 的辩论引擎。
*   **核心工程:** 构建了基于 AkShare 的三引擎财经新闻抓取系统，设计了交易员、风控师和策略师之间的多角色自动辩论逻辑。
*   **性能优化:** 微调系统 prompt payload，强制约束输出确定性的 JSON 结构，并确保多轮对话上下文始终收敛在标准窗口限制内。
*   **GitHub:** [github.com/Golden0Voyager/quant-agents](https://github.com/Golden0Voyager/quant-agents)

### 🔌 自定义微型 MCP 工具 (`garmin-mcp-lite`, `auto-nutrition`, `kimi-code-usage`, `sugar-bee`, `auto-f1`, `auto-hub`)
*   **项目背景:** 针对日常个人健康及开发 Telemetry，编写了专用的极简 Model Context Protocol 服务。
*   **核心工程:** 使用 Python 编写低开销的本地服务，按模型调用需求精准解析特定的运动及膳食遥测数据。[`garmin-mcp-lite`](https://github.com/Golden0Voyager/garmin-mcp-lite) 将 80+ 个佳明 API 工具压缩为 10 个高密度工具；[`kimi-code-usage`](https://github.com/Golden0Voyager/kimi-code-usage)（15★，我 star 最高的仓库）通过 CLI + MCP + VS Code 扩展追踪 Kimi 套餐额度；[`sugar-bee`](https://github.com/Golden0Voyager/sugar-bee) 以只读 MCP 查询对外提供家庭健康记录（血糖/血压/体重/用药）；[`auto-f1`](https://github.com/Golden0Voyager/auto-f1) 以 MCP 形式向智能体提供 F1 实时与历史遥测（OpenF1/FastF1，12+ 工具），[`auto-hub`](https://github.com/Golden0Voyager/auto-hub) 则把 `auto_*` 家族的 MCP 入口聚合为统一网关。
*   **Token 策略:** 舍弃了臃肿的通用第三方集成方案，仅提供高度精简的 schema 载荷，有效消除智能体循环调用中的无用 Token 浪费。

---

## 📖 前沿学术研究与论文沉淀

我长期维持系统化的机器学习与人工智能架构文献阅读习惯，目前积累的 **143 篇学术论文** 阅读谱系主要归纳为以下五个核心维度：

### 1. MoE 架构与系统计算效率 (MLA / 架构优化)
*   *核心研读:* DeepSeek-V2 (Multi-head Latent Attention / KV Cache 潜在投影压缩技术)、DeepSeek-V3 (无辅助损失负载均衡与多 Token 预测目标)、FlashAttention 1 & 2 (基于 IO 感知的注意力机制计算优化)、QLoRA。
*   *对我的实际意义:* KV cache 的硬件限制，正是我刻意保持 Agent 上下文短、把长任务拆成并行调用而不是一个巨型 prompt 的原因。

### 2. 强化学习与推理阶段计算 (Reasoning Models / 对齐算法)
*   *核心研读:* DeepSeek-R1 (无 SFT 前置的大规模强化学习推理涌现)、DeepSeek-Prover-V1.5 (基于 Lean 4 定理证明的 RMaxTS 蒙特卡洛树搜索变体)、DPO (直接偏好优化)、PRO (偏好排序优化)。
*   *对我的实际意义:* 定理证明里的树搜索思路，影响了我让编码 Agent 如何重试、分支和校验步骤，而不是答一次就往下走。

### 3. 世界模型与生成式仿真模拟
*   *核心研读:* World Models (Ha & Schmidhuber 2018 经典世界模型)、GAIA-1 (自动驾驶生成式世界模型)、DriveDreamer4D (四维驾驶场景世界模型数据生成)、SIMA 2 (基于 Gemini 的 3D 虚拟世界交互 Agent)、HY-World 2.0。
*   *对我的实际意义:* 世界模型一类论文解释了生成画面为什么会不符合物理规律——当我需要 3D 一致的生成结果时，这些背景很有用。

### 4. AI for Science 与自动化科学探索
*   *核心研读:* AlphaFold 2 & AlphaFold 3 (精确预测生物大分子交互作用)、Boltz-1、GNoME (大模型驱动晶体与无机材料发现)、GraphCast (中程全球天气预报 GNN 网络)、The AI Scientist-v2 (基于 Agent 树搜索的自动化端到端学术发现)。
*   *对我的实际意义:* AI Scientist 那种提假设、做实验、留好用者的循环，我借来做本地研究自动化和回归测试。

### 5. 多模态对齐与计算机视觉基石
*   *核心研读:* CLIP、ViT (Vision Transformer 分块编码)、Swin Transformer (基于滑动窗口的线性复杂度自注意力)、ViLT (极简无卷积多模态预训练)、Janus-Pro (多模态理解与生成的统一模型与数据缩放)。
*   *对我的实际意义:* CLIP、ViT 一类对齐工作，是我在生成管线里设置提示词权重与区域控制的背景知识。

---

## 💼 工作经历

### 新绎美术馆 (Xinyi Art Museum), 北京  
**展览总监**  
*2024.02 - 2024.12*
*   **项目群组合管理:** 统筹管理馆内 14 个展厅的展览排期与内容叙事，定义项目范围，领导一支 10 人的策展与执行团队。
*   **本地 RAG 系统布设:** 针对高频的国际合作和海量历史学术文献，主导构建并部署了基于本地 RAG 的艺术资料智能检索系统，大幅提升了艺术文献整理、学术对比校对以及中英双语精准翻译的周转效率。
*   **国际化沟通:** 与国际策展人南条史生紧密协作，落地第一届新绎国际双年展，协调处理了数百位国际艺术家的参展技术指标。

### 火栗喜特 Art Studio, 上海  
**创始人 / 品牌策划总监**  
*2022.01 - 2024.01*
*   **互动空间与人机交互策划:** 专注于高端品牌及博物馆线下空间的物理叙事与数字互动触点规划。
*   **代表性项目:**
    *   *德清文旅《预演与复写》人馆 & 莫干山国际设计大展* (策展与交互落地协调)。
    *   *北京声音艺术博物馆* (空间动线设计与藏品交互内容梳理)。
    *   *上海保利·世博天悦* (品牌策划与空间艺术装置统筹)。
    *   *ARTiSTORY (艺术顾问总监)* (基于全球大英博物馆、卢浮宫等艺术 IP，策划沉浸式 Location-Based Entertainment 线下艺术交互体验)。

### 花样年·知美术馆 (ZHI Art Museum), 成都/上海  
**策展人 & 执行馆长**  
*2018.01 - 2021.11*
*   **美术馆运营与学术统筹:** 全面负责美术馆展览规划（每年3-4个大型学术展）及运营预算管理，直接向馆长和集团 CEO 汇报，管理 8 人跨职能团队。
*   **科技与艺术跨界实践:** 独立主导尹秀珍大型跨媒体装置展览《未知》，在工程层面打通并管理“外部实时 API 舆情情绪流数据获取 - 实时艺术渲染输出 - 每日高精度 3D 打印模型产出”的复杂交互技术管线。
*   **生物艺术与数字品牌:** 策划《生长》国际生物艺术大展，将前沿实验室生物遥测数据引入数字展演；成功推行“知·造”艺术衍生品品牌，实现学术标准与商业美学的平衡。

### 上海瀚源文化, 上海  
**高级策展经理**  
*2016.09 - 2018.01*
*   统筹校企合作与大型公共展览项目，主导同济大学 110 周年校庆校史展示馆展览的概念策划、预算管理及多方干系人联络。

### 上海源谷文化传媒, 上海  
**项目经理 / 策展助理**  
*2015.09 - 2016.09*
*   统筹国际知名艺术 IP 引进项目（包括毕加索、安迪·沃霍尔、埃及文物中国巡展）的展品国际物流、清关报检及学术大纲编写。
*   **早期数字技术尝试:** 组织并指导数字团队，在艺术展览现场首次研发并部署了基于三星 Gear VR 硬件的沉浸式艺术虚拟体验空间。

---

## 🎓 教育背景

### 🇺🇸 美国鲍林格林州立大学 (Bowling Green State University), 俄亥俄州  
**数字艺术，MFA 艺术硕士** | *2012.08 - 2014.05*
*   **GPA:** 3.96/4.00
*   **荣誉:** 连续两年全额学费奖学金 | 2014年提名美国杰出独立工作室艺术家奖 | Golden Key 国际荣誉协会成员。
*   **教研资历:** 担任两年研究生助教 (Graduate Assistant)，负责机房设备维护管理与设计类课程教学。

### 🇨🇳 山东艺术学院 (Shandong University of Arts), 中国  
**数字媒体，文学学士** | *2007.09 - 2011.07*
*   **荣誉:** 2011年荣获国家奖学金 | 山东省优秀毕业生 | 山东艺术学院优秀学生作品展一等奖。

---

## 🎨 个人艺术个展与创作经历

*   **个展项目 (2015):** 《映像誌·荒城迹忆》于海宁个展，烟台城市美术馆，中国。
*   **MFA毕业个展 (2014):** 《DILEMMA (限境)》数字媒体艺术个展，Dorothy Uber Bryan Gallery，美国俄亥俄州。
