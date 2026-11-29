# 🔥 GitHub Trending Daily · 每日热榜推送

[![daily-trending](https://github.com/OnClickListener2048/github-trending-daily/actions/workflows/daily-trending.yml/badge.svg)](https://github.com/OnClickListener2048/github-trending-daily/actions/workflows/daily-trending.yml)
![GitHub stars](https://img.shields.io/github/stars/OnClickListener2048/github-trending-daily)

每天自动抓取 [github.com/trending](https://github.com/trending) 的热门仓库，**给每一位 Star 过本仓库的人发一封邮件**，正文就是当天榜单 + 每个仓库的一句话简介。

## ✨ 怎么接收

1. **Star 本仓库** ⭐
2. 保持 GitHub 邮件通知开启（默认就是开的，不用动）
3. 完成。每天早上 08:30（北京时间）你会收到一封来自 GitHub 的邮件：🏆 今日精选详解（每个仓库"是什么 + 能干什么"，同一仓库 3 天内不会重复出现）+ 🚀 Show HN 新品 + 🧡 Product Hunt 今日榜 + 🇨🇳 V2EX 独立开发 + 📋 完整榜单，并附精美 HTML 报告链接

> 原理：每天自动创建一个 Issue 并 @ 你的用户名，GitHub 会把提及通知默认发送到你的邮箱。不需要填邮箱、不需要注册，**Star 即订阅**。全程使用 GitHub 官方机制，不收集任何个人信息。

## 🧭 今日榜单

<!-- TRENDING:START -->

# 🔥 GitHub 每日 Trending · 2026-11-29

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:00（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — ⭐ 77,006（今日 +513）

> 由 AI agent 驱动的跨平台搜索技能，汇总 Reddit、X、YouTube、HN 与 Polymarket 上的真实声音。

last30days 是一个可装进 Claude Code、Cursor、Copilot、Gemini CLI 等 50 多个 Agent Skills 宿主的搜索技能。它解决的核心问题是：Google 只聚合编辑和 SEO 内容，而 Reddit 评论、X 帖子、YouTube 逐字稿、TikTok 互动、Polymarket 赔率分散在各自的围墙花园里，没有哪个 AI 原生能同时搜到。你只需带上自己的 API key 或浏览器会话，用一句 /last30days <主题或人名> 就能并行检索十几个平台，按点赞、投票和真金白银的赔率打分，再由 agent 裁判合成一份有据可查的简报。零配置即可用 Reddit、HN、Polymarket、GitHub，跑一次向导 30 秒解锁其余源。

- ✨ 一条命令 /last30days <主题> 并行检索 Reddit、X、YouTube、TikTok、Instagram Reels、Hacker News、Polymarket、GitHub、Digg 等多个平台
- ✨ 按各平台真实互动信号（upvote、likes、播放量、Polymarket 资金赔率）排序打分，而不是按编辑推荐
- ✨ 对搜索对象做人物尽调：近期推文、播客逐字稿、PR 合并速度、高星仓库与发布说明
- ✨ YouTube 长视频逐字稿全文检索，提炼出最值得引用的几句话
- ✨ Polymarket 市场赔率自动附在相关事件下方，并标注赔率变动幅度
- ✨ 零配置开箱可用 Reddit、HN、Polymarket、GitHub、专利申请与招聘页面，向导 30 秒解锁 X、YouTube、TikTok、arXiv、Techmeme
- 👥 适合谁：需要快速摸清某个话题或某个人近 30 天真实动态的开发者、创业者、销售与投资人。

`Python` · Fork 6,892

### 2. [affaan-m/ECC](https://github.com/affaan-m/ECC) — ⭐ 312,626（今日 +700）

> 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。

ECC 是一套面向 AI 编码代理的 harness 优化系统。它要解决的是：代理虽然能用，但每次都得重写提示、丢掉上下文、缺少安全边界。ECC 把技能（Skills）、直觉（Instincts）、记忆（Memory）、安全（Security）和“先调研后开发”的流程做成一层可安装的能力，并同时适配 Claude Code、Codex、Opencode、Cursor 等多种 harness。用法很轻：在 Claude Code 里跑引导式安装，或用原生插件命令装同一个 ecc@ecc 插件（两者别叠加）；另外还有 npm 包 ecc-universal、ecc-agentshield 和面向私有仓库的 GitHub App。项目为 MIT 许可，仓库本身永久免费。

- ✨ Skills 技能层：把常用工作流封装成代理可直接调用的技能，不用每次从零写提示
- ✨ Instincts 直觉机制：让代理在合适场景自动触发既定行为，减少人工干预
- ✨ Memory 记忆能力：在会话之间保留项目上下文，避免反复交代背景
- ✨ Security 安全防护：通过 ecc-agentshield 为代理行为加一层安全检查
- ✨ Research-first 开发流程：强调先调研、再动手的代理工作方式
- ✨ 跨 harness 适配：同一套能力覆盖 Claude Code、Codex、Opencode、Cursor 等，并支持插件、npm 包与 GitHub App 多种安装方式
- 👥 适合谁：使用 Claude Code、Cursor 等 AI 编码代理的个人开发者与团队。

`JavaScript` · Fork 45,913 · 🔗 [官网](https://ecc.tools)

### 3. [github/spec-kit](https://github.com/github/spec-kit) — ⭐ 152,781（今日 +516）

> 为 AI 编程代理提供结构化流程、可复用模板与可记录产出的开源工具包

Spec Kit 是 GitHub 开源的一套工具包，用来给 AI 编码代理补上“流程”这一环：它不再只靠一句提示词就动手写代码，而是按规范推进、留下可追溯的产物。核心是 SDD（规范驱动开发），把一份规范贯穿到规划、实现和收敛阶段；另有修 bug 和评估想法两个扩展流程，也可以只用它的基础能力自行组装流程。安装 specify-cli 后用 specify init 建项目，在项目目录里启动你的编码代理即可开始。

- ✨ 规范驱动开发（SDD）：从一份规范出发，贯穿规划、实现到收敛，产出可追溯
- ✨ Bug 修复流程：定位并评估成因、限定修复范围、记录验证结果
- ✨ 想法评估流程：用证据支撑给出继续投入、先澄清或止损的判断
- ✨ 多代理集成：连接并随时切换不同的 AI 编码代理
- ✨ 扩展机制：新增命令、质量门禁或完整流程，并可挂接到代理生命周期事件与命令前后钩子
- ✨ 预设与项目级覆盖：改造模板、命令、术语和方法论，满足组织或合规要求
- 👥 适合谁：使用 AI 编码代理、希望用规范与流程约束开发过程的个人开发者和团队

`Python` · Fork 13,716 · 🔗 [官网](https://github.github.com/spec-kit/)

### 4. [earendil-works/pi](https://github.com/earendil-works/pi) — ⭐ 124,593（今日 +233）

> 一个极简、可扩展的 TypeScript AI agent 工具箱，覆盖统一 LLM API、agent 运行时、TUI 和编码 CLI。

Pi 是一套可改造的 agent harness：它把多供应商 LLM 调用、agent 循环与状态管理、终端界面、编码 agent CLI 打包成一个 monorepo，你可以按自己的流程定制它，而不是迁就它的默认工作方式。它不自带 sub-agent、plan mode 这类功能，而是通过 extensions、skills、prompt 模板和主题来扩展，并能打成 Pi packages 经 npm 或 git 分享。使用上，用安装脚本或 npm 装上 CLI，在项目目录执行 pi，/login 接入供应商后即可派活；同时支持交互模式、print/JSON 自动化、RPC 控制和 TypeScript SDK 嵌入。

- ✨ 统一多供应商 LLM API，覆盖 OpenAI、Anthropic、Google 等
- ✨ 带工具调用与状态管理的 agent 运行时
- ✨ 差分渲染的终端 UI 库与交互式编码 agent CLI
- ✨ 通过 extensions、skills、prompt 模板、themes 定制，并可打包成 Pi packages 分享
- ✨ 多种使用形态：交互式、print/JSON 模式、RPC、TypeScript SDK
- ✨ 提供容器化/沙箱方案（Gondolin 微虚拟机、Docker、OpenShell）补足权限边界
- 👥 适合谁：想把 AI 编码 agent 改造成自己工作流的开发者、需要嵌入 agent 能力的工具作者与团队。

`TypeScript` · Fork 16,111

### 5. [p-e-w/heretic](https://github.com/p-e-w/heretic) — ⭐ 43,804（今日 +207）

> 无需训练即可改造本地大模型，去掉拒答、减少废话和谄媚。

Heretic 是一个让普通开发者在自己的显卡上直接改造语言模型的工具。过去这类修改（例如去除审查）通常只有算力充足的大公司才能做，而 Heretic 不做昂贵的训练，而是利用一组数学方法，根据对比示例提示和对应的评分器来引导模型行为。安装后执行一条命令（如 heretic Qwen/Qwen3-4B-Instruct-2507）即可运行，默认行为是去除模型的拒绝回答倾向；在 RTX 3090 上处理 Qwen3-4B 大约需要 30-40 分钟，完成后可以选择保存模型、上传到 Hugging Face、直接对话测试或运行基准评测。

- ✨ 去除审查、抑制拒答（默认行为）
- ✨ 通过配置文件切换目标：减少废话、减少幽默、降低谄媚、调整情绪倾向
- ✨ 支持通过插件自定义 scorer，控制优化目标
- ✨ 支持多数稠密模型、多种 MoE 架构、多模态与混合模型
- ✨ 支持 bitsandbytes 4-bit 动态量化，降低显存占用
- ✨ 运行前自动测试硬件以确定最优批大小，完成后可保存、上传、对话测试或跑基准
- 👥 适合谁：想在本地改造开源大模型行为、但缺乏大规模训练算力的开发者与爱好者。

`Python` · Fork 5,894 · 🔗 [官网](https://heretic-project.org)

### 6. [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) — ⭐ 79,104（今日 +170）

> 为 AI 编码代理预建代码知识图谱，减少 token 与工具调用，完全本地运行

CodeGraph 是一个预索引的代码知识图谱工具，专为 Claude Code、Cursor、Codex、Gemini、Copilot 等 AI 编码代理服务。它解决了代理在大型仓库中反复搜索、读取大量文件导致 token 消耗高、工具调用次数多的问题：提前把跨文件的符号、引用、路由关系建成图，代码变更时自动同步，代理通过 MCP 工具直接查询到「精准上下文」，而不是靠一次次 grep。安装只需一条命令，不依赖本机 Node.js，内置运行时，跨 Windows、macOS、Linux，数据 100% 留在本地。

- ✨ 预索引代码知识图谱，跨文件符号与引用关系开箱即查
- ✨ 代码变更自动同步索引，无需手动重建
- ✨ 通过 MCP 工具接入 Claude Code、Cursor、Codex、Gemini、Copilot 等十余种代理
- ✨ 框架感知的路由识别，能追踪 Web 框架的请求路径
- ✨ 支持 iOS、React Native、Expo 混合项目的跨语言桥接分析
- ✨ 完全本地运行，带 CLI（index/status/upgrade）与库调用接口
- 👥 适合谁：使用 AI 编码代理、维护中大型多语言仓库的开发者与团队

`TypeScript` · Fork 5,280 · 🔗 [官网](https://colbymchenry.github.io/codegraph/)

### 7. [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) — ⭐ 6,801（今日 +162）

> Google 多智能体框架，把零散想法和实验日志自动变成投稿级 LaTeX 论文。

PaperOrchestra 是 Google Cloud AI Research 开源的多智能体写作框架，专门解决「研究做完了但论文写不动」的问题。你只需提供非结构化的前期材料（idea、实验日志），它就会像一支分工明确的小团队一样，依次完成大纲生成、文献检索与综述、分节撰写、内容打磨和图表绘制，最终输出符合目标会议模板、可直接投稿的 LaTeX 稿件。使用上先建 Conda 环境并配置 Semantic Scholar、OpenAI 或 Gemini 的 API Key，再通过 bash 脚本或 Python CLI 指定原始材料目录、LaTeX 模板目录和输出目录即可运行，还附带 Streamlit 交互 Demo。

- ✨ 多智能体流水线：大纲、文献综述、分节写作、内容精修、绘图各司其职，端到端产出论文
- ✨ 自动文献综合：通过 Semantic Scholar 搜索、筛选并整合相关文献到正文中
- ✨ 图表生成：可从代码生成实验 plot，并支持插入概念示意图
- ✨ LaTeX 自动化：按 CVPR 等目标会议模板输出投稿级稿件，模板可自行扩展
- ✨ 灵活输入：接受不受约束的 pre-writing 材料，如研究想法与实验日志
- ✨ 可配置模型与交互 Demo：写作/反思智能体可分别指定 LLM，并提供 Streamlit 前端
- 👥 适合谁：需要快速把实验结果整理成论文草稿的 AI 研究者、学生和工业界研究工程师。

`Python` · Fork 865 · 🔗 [官网](https://yiwen-song.github.io/paper_orchestra/)

### 8. [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) — ⭐ 131,991（今日 +130）

> 用 Rust 编写的开源远程桌面，可自托管，是 TeamViewer 的开源替代品

RustDesk 是一个用 Rust 编写的开源远程桌面应用，定位是 TeamViewer 的自托管替代品。它开箱即用、无需配置，安装后即可建立远程连接；同时把数据的控制权完全交给你：你可以使用官方提供的 rendezvous/relay 服务器，也可以按官方文档自建服务器，甚至参照 rustdesk-server-demo 写一个自己的中继服务。官方提供 Windows、macOS、Linux 的安装包与 nightly 构建，Android 可从 F-Droid 获取，Linux 上还有 Flathub 版本；如需进阶功能可选 RustDesk Server Pro。

- ✨ 开箱即用的远程桌面连接，安装后无需额外配置即可使用
- ✨ 支持自建 rendezvous/relay 服务器，数据完全由自己掌控
- ✨ 可选用官方公共服务器，或基于 server-demo 自行实现中继服务端
- ✨ 跨平台：Windows、macOS、Linux 桌面端，Android 可通过 F-Droid 安装，Linux 另有 Flathub 版本
- ✨ 提供正式 release 与 nightly 构建，可直接下载二进制文件
- ✨ 界面与文档支持数十种语言的社区翻译，含中文、日语、法语、德语、西班牙语等
- 👥 适合谁：注重数据隐私、希望自托管远程桌面来替代 TeamViewer 的个人用户、IT 运维与企业团队

`Rust` · Fork 21,389 · 🔗 [官网](https://rustdesk.com)

### 9. [malisper/pgrust](https://github.com/malisper/pgrust) — ⭐ 6,264（今日 +98）

> 用 Rust 重写的 Postgres 兼容数据库，专为加速分析型查询而设计。

pgrust 是 Postgres 的直接替代品（drop-in replacement），在 wire 协议和 SQL 方言上都与 Postgres 18 兼容，现有驱动、ORM、psql 和周边工具都能原样使用。它要解决的是 Postgres 在分析型负载下查询慢，以及单个查询或内存耗尽拖垮整个实例的老问题——查询引擎、并发模型、调度和内存管理都被重新设计。上手很简单：下载自包含的发行包（里面自带 bin/postgres、bin/initdb、bin/psql，不需要预装 PostgreSQL），跑 initdb 建库再启动即可；也可以用 Docker Hub 上的 malisper/pgrust 镜像，或在浏览器里直接试用 WebAssembly 版本。

- ✨ Gravity 查询引擎：向量化、push-based 且带 JIT 编译，专为分析型查询提速
- ✨ 与 Postgres 18 完全 wire 兼容并保持 SQL 方言兼容，现有驱动、ORM 与 psql 可直接复用
- ✨ 基于线程的并发模型，取代 Postgres 的进程模型
- ✨ 内置查询调度器，避免单个查询把整个数据库拖垮
- ✨ 自动内存管理器：一个按机器规格设定的内存预算统一覆盖 buffer pool、列式缓存和运行中的查询，内存紧张时由数据库自己决策，大幅降低被 OS OOM killer 杀掉的风险
- ✨ 分发方式齐全：自包含的 Linux/macOS 压缩包（含针对 Zen 3、Neoverse-V2 的调优构建）、可直接替换官方 postgres 镜像的 Docker 镜像，以及免安装的浏览器 WebAssembly 版
- 👥 适合谁：想在现有 Postgres 数据上跑快速分析、又不愿改驱动和工具的团队与开发者。

`Rust` · Fork 254 · 🔗 [官网](https://pgrust.com)

### 10. [FlashML-org/FreeVideo](https://github.com/FlashML-org/FreeVideo) — ⭐ 5,273（今日 +96）

> 在现有消费级电脑上本地运行 MiniMax H3 视频生成的推理引擎，最低 8 GB 显存、16 GB 内存即可起步。

FreeVideo 是一个面向消费级显卡的 MiniMax H3 本地推理引擎。它基于 OpenVDN 的 8 步 VDN-H3 模型，把显存、内存和磁盘统筹起来，根据你的硬件自动调整权重放置方式、计算精度和注意力算子，从而让普通电脑也能生成视频，而不必租用云端显卡，也不必升级机器。它以 ComfyUI 插件的形式工作，提供 Windows、macOS、Linux 三个平台的启动器：下载后选择一个已有的 ComfyUI 目录或新建一个，点击 Install & launch，浏览器里就会打开 FreeVideo 工作区，直接开始创作；工作区不满意还能切到节点视图精细调整。目前还支持 16 MP 图片生成、超过一分钟的长视频和 AI Agent 自动创作。

- ✨ 硬件自适应执行：根据 GPU 类型自动选择权重格式，GeForce 与 RTX 30 系列使用 int8，工作站与数据中心卡使用 FP8，并自动探测可用的注意力 kernel
- ✨ 低显存推理：通过权重流式加载、异步预取和分块计算压低峰值内存，最低 8 GB 显存加 16 GB 内存即可推理
- ✨ 多模态输入：支持文本提示词、首帧与尾帧，以及图像、视频、音频参考
- ✨ ComfyUI 集成工作区：内置创作界面，支持两遍采样、批量生成和历史记录；切到节点视图可加 LoRA、自定义工作流
- ✨ 一键部署启动器：自动安装 ComfyUI、运行环境和模型，可复用已有模型目录，支持离线安装，Windows 版有代码签名
- ✨ 创作控制与复用：四档画质（Light、Medium、High、Max）可选，可先出半分辨率预览再决定是否完成，视频文件自带 prompt、seed 和设置，拖回 ComfyUI 画布即可还原
- 👥 适合谁：想在本地用消费级显卡生成视频的创作者和 ComfyUI 用户，尤其是显存只有 8-12 GB、不想上云的个人开发者。

`Python` · Fork 741


## 🚀 Show HN 今日新品

[I made a tiny live replica of SFO](https://news.ycombinator.com/item?id=50681616) · ⬆️ 442 · 💬 128

> 我制作了一个 SFO 机场的微型实时复刻版，在 Hacker News 上获 442 分、128 条评论。

[DragDropMath – Learn math by feel](https://news.ycombinator.com/item?id=50669673) · ⬆️ 171 · 💬 48

> DragDropMath 是一个通过拖拽互动让人凭直觉学习数学的新工具，在 HN 上获得 171 分和 48 条评论。


## 🧡 Product Hunt 今日榜

[ro](https://www.producthunt.com/products/ro) · Product Hunt

> Product Hunt 今日发布产品 ro，官方介绍称其不会打扰用户。

[DearDarling](https://www.producthunt.com/products/deardarling) · Product Hunt

> DearDarling 是一款情侣通讯应用，内置双方共同好友 Pip。

[GrayPass](https://www.producthunt.com/products/graypass) · Product Hunt

> GrayPass 在产品发布：可在 AI 代理执行敏感操作前核验实际控制人身份。

[Bento](https://www.producthunt.com/products/bento-11) · Product Hunt

> Bento 发布：把 GitHub 仓库变成可运行的课程和交互式地图。

[RankTheSearch](https://www.producthunt.com/products/rankthesearch) · Product Hunt

> RankTheSearch：帮你制作买家正在TikTok上搜索的帖子。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[写了几个不联网、不抢权限的纯 Python 本地体检 Skill：macOS 与中文 Win10 实测踩坑复盘](https://www.v2ex.com/t/1260711) · 💬 0 回复

> 独立开发者分享了几个不联网、不抢权限的纯 Python 本地体检 Skill，并复盘 macOS 与中文 Win10 实测踩坑。

[给女儿朵朵做了个 3D 互动地球网站，能听各地音乐和双语导览，欢迎大家提建议](https://www.v2ex.com/t/1260709) · 💬 1 回复

> 给女儿朵朵做了个 3D 互动地球网站，能听各地音乐和双语导览，欢迎大家提建议

[写了个浏览器猜词游戏 Middle Word Game，用二分法把答案从 17000 个单词里抓出来](https://www.v2ex.com/t/1260704) · 💬 0 回复

> 开发者做了一个浏览器猜词游戏 Middle Word Game，用二分法从17000个单词中找出答案。

[我也 vibe 了个 Gacha！](https://www.v2ex.com/t/1260703) · 💬 0 回复

> 我也 vibe 了个 Gacha！

[Yi (易)：简易、变易、不易——和 AI 一起从零实现的 Windows x64 原生自举编译器（170KB，字节级不动点）](https://www.v2ex.com/t/1260699) · 💬 3 回复

> 开发者推出 Yi（易）——170KB 的 Windows x64 原生自举编译器，与 AI 从零实现，达到字节级不动点。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 由 AI agent 驱动的跨平台搜索技能，汇总 Reddit、X、YouTube、HN … | `Python` | 77,006 | +513 |
| 2 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。 | `JavaScript` | 312,626 | +700 |
| 3 | [github/spec-kit](https://github.com/github/spec-kit) | 为 AI 编程代理提供结构化流程、可复用模板与可记录产出的开源工具包 | `Python` | 152,781 | +516 |
| 4 | [earendil-works/pi](https://github.com/earendil-works/pi) | 一个极简、可扩展的 TypeScript AI agent 工具箱，覆盖统一 LLM AP… | `TypeScript` | 124,593 | +233 |
| 5 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | 无需训练即可改造本地大模型，去掉拒答、减少废话和谄媚。 | `Python` | 43,804 | +207 |
| 6 | [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) | 为 AI 编码代理预建代码知识图谱，减少 token 与工具调用，完全本地运行 | `TypeScript` | 79,104 | +170 |
| 7 | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) | Google 多智能体框架，把零散想法和实验日志自动变成投稿级 LaTeX 论文。 | `Python` | 6,801 | +162 |
| 8 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 用 Rust 编写的开源远程桌面，可自托管，是 TeamViewer 的开源替代品 | `Rust` | 131,991 | +130 |
| 9 | [malisper/pgrust](https://github.com/malisper/pgrust) | 用 Rust 重写的 Postgres 兼容数据库，专为加速分析型查询而设计。 | `Rust` | 6,264 | +98 |
| 10 | [FlashML-org/FreeVideo](https://github.com/FlashML-org/FreeVideo) | 在现有消费级电脑上本地运行 MiniMax H3 视频生成的推理引擎，最低 8 GB 显存… | `Python` | 5,273 | +96 |

<!-- TRENDING:END -->

## 🎨 HTML 报告

每天同步生成一个卡片式样式的精美报告页（深色模式自适应），托管在 GitHub Pages：

👉 **[打开 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)**

## 📚 历史日报

- 每天的报告存档在 [`data/daily/`](data/daily/)
- 每天的 Issue 都带有 `daily-trending` 标签：[查看全部](https://github.com/OnClickListener2048/github-trending-daily/issues?q=label%3Adaily-trending)

## 🛠 自定义（Fork 后改 `config.json`）

| 配置 | 说明 |
| --- | --- |
| `languages` | 只看某些语言，如 `["python", "go", "rust"]`；`[]` 表示全部语言 |
| `since` | `daily` / `weekly` / `monthly` |
| `limit` | 榜单数量（默认 25） |
| `top_n` | 每天推送的仓库数（默认 10，全部不在最近 `cooldown_days` 天出现过） |
| `cooldown_days` | 冷却天数：一个仓库出现后，N 天内不再重复出现（默认 3，即第 4 天起可再次上榜） |
| `top_n_fill.enabled` | 今日榜单可用仓库不足 `top_n` 时，是否从其他语言的 trending 页补满（默认开） |
| `top_n_fill.languages` | 补充来源：这些语言的 trending 页（默认 python / typescript / javascript / rust / go / c++ / java / c# / php / ruby / swift / kotlin） |
| `posts.enabled` | 是否开启独立创业板块（Show HN / Product Hunt / V2EX 分享创造，默认开） |
| `posts.show_hn.count` / `min_points` | Show HN 展示条数（默认 3）与最低分数过滤（默认 20） |
| `posts.product_hunt.count` | Product Hunt 今日榜条数（默认 5，来自官方 Atom feed） |
| `posts.v2ex.count` | V2EX「分享创造」节点条数（默认 5） |
| `pages_url` | HTML 报告地址（GitHub Pages，邮件和日报里带这个链接） |
| `repo_url` | 仓库地址（HTML 报告页的订阅按钮用） |
| `mentions.enabled` | 是否 @ 提及 stargazer（关闭后改为纯 Issue 模式，需用户 Watch 才能收到通知） |
| `mentions.chunk_size` | 每批 @ 的人数（默认 10）：第一批写进 Issue 正文，超出部分分批发评论 |
| `ai.enabled` | 是否用 AI 逐个仓库生成详细介绍（需在仓库 Secrets 配置对应 Key） |
| `ai.provider` | AI 提供商：`deepseek`（默认）或 `anthropic` |
| `ai.model` | 模型名（DeepSeek 默认 `deepseek-flash`；Anthropic 如 `claude-opus-5-5`） |
| `ai.base_url` | OpenAI 兼容接口地址（仅 deepseek 类 provider 使用，默认 DeepSeek 官方接口） |
| `ai.api_key_env` | 密钥所在环境变量（默认 `DEEPSEEK_API_KEY`；用 Claude 时改成 `ANTHROPIC_API_KEY`） |
| `ai.readme_chars` | 每个仓库喂给 AI 的 README 截断长度（默认 6000 字符） |
| `ai.workers` | 并发分析线程数（默认 5） |

## ❓ 常见问题

**为什么 Star 后就能收到邮件？**
GitHub 不提供 stargazer 的邮箱，本项目每天读取 star 名单并在当天 Issue 正文里 @ 他们；GitHub 的提及通知默认发送到邮箱。无需也不收集用户的邮箱地址。

**为什么每天只收到一封邮件？**
GitHub 每产生一次「Issue 创建 / 评论」事件就发一封邮件。@ 提及直接写进 Issue 正文，创建 Issue 只算一个事件，所以被 @ 的人和 Watch 仓库的人每天合计只收到一封邮件（正文里既有提及也有完整榜单）。

**不想再收怎么办？**
任选其一：取消 Star；把自己的用户名加进 [`data/opt_out.json`](data/opt_out.json) 提个 PR；在 GitHub 通知设置里关闭提及通知。

**人多了会被限流吗？**
@ 提及走的是 GitHub 官方通知机制。本项目已做分批 @（每批 10 人）和限速保护。如果 star 数量很大（数千人）被 GitHub 处置，可关闭 `mentions` 改纯 Issue 模式。

**为什么邮件里没有自定义样式？**
GitHub 通知邮件由 GitHub 统一渲染，无法注入自定义 CSS。所以邮件内容用 GitHub 支持的排版元素（标题、表格、列表）呈现，需要精美样式时点邮件里的链接打开 HTML 报告页即可。

**数据来源可靠吗？**
数据来自 [github.com/trending](https://github.com/trending) 官方页面（GitHub 没有 trending API，本项目解析其页面）。偶发反爬失败时当天会跳过，第二天自动重试。

**AI 介绍是怎么做的？**
每个仓库单独调用一次 AI（不是批量），输入是该仓库的 README 原文（截断 6000 字符）+ 仓库数据，输出"一句话定位 + 详细介绍（100~200 字）+ 核心功能列表 + 适合谁"。默认走 DeepSeek：在仓库 Settings → Secrets and variables → Actions 添加 `DEEPSEEK_API_KEY`（或命令行 `gh secret set DEEPSEEK_API_KEY`），第二天自动生效。想用 Claude：把 `config.json` 的 `ai.provider` 改成 `anthropic`、`ai.api_key_env` 改成 `ANTHROPIC_API_KEY`，并设置对应 Secret。没有 Key 时回退显示仓库原始英文描述。

**同一个仓库会重复出现吗？**
不会在短时间内重复。`data/repos.json`（随仓库提交）记录所有出现过的仓库和最近出现日期，冷却期默认为 3 天：一个仓库上榜后，接下来 3 天内不会再出现在日报里，第 4 天起可以再次上榜。每次运行先从今日 trending 榜单里挑不在冷却期内的仓库；不够 `top_n` 时，再从各语言 trending 页补充同样不在冷却期内的仓库（同样在 trending、但不在今日榜单）。AI 介绍缓存在缓存里，冷却结束后再次上榜可直接复用，不重复消耗。

**除了 Trending 还有哪些内容？**
日报还聚合了三个独立创业/一人公司渠道（`config.json` 的 `posts` 可调）：🚀 Show HN（Hacker News 的新品发布帖，按分数取 Top N）、🧡 Product Hunt 今日榜（官方 Atom feed）、🇨🇳 V2EX「分享创造」节点（中文独立开发者作品）。每条内容同样遵守 3 天冷却期，并用 AI 生成一句话中文摘要（缓存在 `data/posts.json`）；单个渠道抓取失败只跳过该栏目，不影响整封邮件。

## ⚠️ 免责声明

本项目与 GitHub 无关，仅用于学习和技术交流。请勿滥用 @ 提及功能。
