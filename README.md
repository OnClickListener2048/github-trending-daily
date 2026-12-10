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

# 🔥 GitHub 每日 Trending · 2026-12-10

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) — ⭐ 1,266（今日 +4）

> Salesforce 官方精选 AI Agent 技能库，让 AI 编程工具直接生成并部署 Salesforce 应用。

sf-skills 是 Salesforce 官方与社区共同维护的技能（skills）与插件库，把构建 Salesforce 应用所需的领域知识封装成 AI 可直接执行的技能包，覆盖 Apex、Flow、SOQL、LWC、Lightning 应用、UI Bundle、自定义对象与字段、权限集等。它解决的是通用 AI 编码助手不懂 Salesforce 平台规范的问题：装上技能后，AI 就能从一句自然语言需求出发，按平台最佳实践生成代码并部署到 org。使用时可按客户端选择入口：Agentforce Vibes 自动安装更新；Claude Code 和 Codex 走 Salesforce Development 插件；Cursor、OpenCode 等工具用 npx skills add 装独立技能。

- ✨ 覆盖 Apex、Flow、SOQL、LWC、Lightning 应用、UI Bundle、对象与字段、权限集等平台开发场景的技能集合
- ✨ builder 插件在技能之外打包 agents、hooks、commands 和 MCP server，让客户端一次加载完整能力
- ✨ 提供官方插件市场清单（marketplace.json），列出可用插件、描述与源码路径
- ✨ 打通从自然语言需求到应用部署的完整工作流，README 附带 30~35 秒的终端实录演示
- ✨ 多客户端支持：Agentforce Vibes 自动安装，Claude Code / Codex 用插件，Cursor 等用 npx skills add 装独立技能
- ✨ samples 目录同步现成示例应用（如 React UI Bundle 模板），可直接参考或改造
- 👥 适合谁：适合 Salesforce 开发者、ISV 和咨询顾问，尤其是已用 Claude Code、Codex、Cursor 等 AI 工具写代码的团队。

`Python` · Fork 425

### 2. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) — ⭐ 269,963（今日 +376）

> 自带学习闭环、能自我进化的 AI agent，可跑在云端，通过 Telegram 等随时对话。

Hermes Agent 是 Nous Research 打造的开源 AI agent，最大特点是有内置的「学习闭环」：完成复杂任务后自动总结出技能，使用中不断自我改进，主动提醒自己沉淀知识，还能检索自己过去的会话记录，并借助 Honcho 建立对你的长期理解。它不绑定在你的笔记本上——可以跑在 5 美元 VPS、GPU 集群或按需唤醒的 serverless 环境里，环境空闲时休眠、几乎不花钱，你则可以从 Telegram 等平台远程指挥它。模型不锁定，用 hermes model 一条命令就能在 Nous Portal、OpenRouter、OpenAI 或自建端点之间切换，无需改代码。

- ✨ 完整 TUI 终端界面：多行编辑、斜杠命令自动补全、会话历史、中断后重定向、流式工具输出
- ✨ 单一网关接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音转写与跨平台会话连续
- ✨ 闭环学习：自主创建技能并在使用中自我改进，FTS5 会话检索配 LLM 摘要实现跨会话记忆，Honcho 用户建模，兼容 agentskills.io 标准
- ✨ 内置 cron 定时任务，用自然语言定义日报、夜间备份、每周审计，结果可推送到任意平台
- ✨ 可派生隔离子 agent 并行处理任务，也可用 Python 脚本通过 RPC 调用工具，把多步流水线压缩成零上下文开销的一轮
- ✨ 六种终端后端（本地、Docker、SSH、Modal、Daytona、Vercel Sandbox）外加插件后端，Daytona 与 Modal 支持空闲休眠、按需唤醒；并提供批量轨迹生成与压缩，方便训练下一代工具调用模型
- 👥 适合谁：想让 AI agent 长期驻留云端、跨 IM 平台随时使唤，并看重记忆与自我进化能力的开发者。

`Python` · Fork 61,641 · 🔗 [官网](https://hermesagent.com)

### 3. [zed-industries/gpui](https://github.com/zed-industries/gpui) — ⭐ 4,176（今日 +918）

> Zed 团队出品的 GPU 加速 Rust UI 框架，融合即时与保留模式，原生跨平台还能跑进浏览器。

GPUI 是 Zed 和 Delta 的创造者开源的 Rust UI 框架，Apache-2.0 免费使用。它想解决的是「用 Rust 写出既有原生性能、又不牺牲开发体验的界面」这件事：直接调用各平台图形接口（Metal、DirectX 11、wgpu、WebAssembly）以 120fps 绘制，布局用 Flexbox，样式写成读起来像 Tailwind 的 Rust 方法链（间距、颜色、边框、hover 状态）。视图是声明式的但状态是显式的——更新一个普通 Rust 结构体、调用 cx.notify()，GPUI 就画下一帧，没有虚拟 DOM 也没有 hooks。它已在 Zed 和 Delta 的桌面与 Web 版本中逐毫秒验证。需要注意的是项目仍处于 1.0 之前，API 会随 Zed 和 Delta 一起演进，可能出现破坏性变更；也不承诺 MSRV，跟踪最新 stable。上手可从 gpui.rs 的 Get Started 开始，或直接 cargo run -p gpui --example hello_world 跑官方示例。

- ✨ GPU 加速直绘：对接 Metal、DirectX 11、wgpu 与 WebAssembly，目标 120fps
- ✨ Flexbox 布局 + 类 Tailwind 的 Rust 方法链样式，支持间距、颜色、边框和 hover 状态
- ✨ 声明式视图配显式状态：改普通 Rust 结构体后 cx.notify() 即触发重绘，无虚拟 DOM、无 hooks
- ✨ 一份代码跑 macOS、Windows、Linux，也可通过 WebAssembly 在浏览器运行，iOS 支持为实验性
- ✨ 经过生产验证：Zed 与 Delta 的桌面和 Web 版本日常依赖它
- ✨ 官方可运行示例覆盖布局、文本输入、虚拟化列表、自定义着色器、菜单和 AccessKit 无障碍
- 👥 适合谁：想用 Rust 打造高性能桌面或 Web 界面的开发者，尤其是做编辑器、IDE 这类复杂交互应用的团队。

`Rust` · Fork 101 · 🔗 [官网](https://gpui.rs/)

### 4. [koala73/worldmonitor](https://github.com/koala73/worldmonitor) — ⭐ 92,071（今日 +104）

> 开源实时全球情报仪表盘，聚合地缘政治、冲突、航运、市场与国别风险。

World Monitor 是一个开源的实时全球情报平台，把 AI 驱动的新闻聚合、地缘政治监控和基础设施追踪整合进同一个态势感知界面，帮你在信息过载时快速看清世界上正在发生什么。它以多种形态交付：直接打开 worldmonitor.app 网页版（另有 tech、finance、commodity、energy、happy 等主题变体），下载 Windows/macOS/Linux 桌面客户端，或在终端里跑 npx worldmonitor 看实时面板；同时也提供 REST API 与 MCP server，方便把情报数据接入自己的应用或 AI 工作流。开发者可以用 npm、pip、gem、go get 安装对应语言的 SDK，把全球事件与风险数据当成结构化数据源来用。

- ✨ 实时全球情报仪表盘，统一呈现新闻、地缘政治与基础设施动态
- ✨ AI 驱动的新闻聚合，从海量信源中提炼关键事件
- ✨ 地缘政治与冲突监控，跟踪热点地区局势变化
- ✨ 航运咽喉要道（chokepoints）追踪，关注全球物流关键节点
- ✨ 金融市场与大宗商品行情监控，含 finance、commodity、energy 等主题变体
- ✨ 国别风险评估，按国家维度查看风险状况
- 👥 适合谁：关注地缘政治与全球市场的分析师、研究人员、交易员，以及需要把实时全球情报接入自有系统或 AI 工作流的开发者。

`TypeScript` · Fork 14,418 · 🔗 [官网](https://www.worldmonitor.app)

### 5. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) — ⭐ 2,844（今日 +200）

> 开源 agentic 编程 harness 与本地运行时，终端 TUI、CLI、SDK、ACP 多面可用

MiniMax Code（mcode，v0.8.5）把交互式终端编程智能体和一套进程内 agentic runtime 打包在一起，是一个开源智能体编程 harness 与本地运行时。它主要解决成本与注意力问题；技术报告称在 230 个任务的对比中，它以比 Claude Code 少 57% 的 token 达到同级质量。你可以用 MiniMax 账号 / Token Plan，也可以自带 OpenAI、Anthropic、Gemini 的 API key，然后在交互终端、CI 流水线、Node.js / Python 应用或 ACP 编辑器里使用同一套运行时。

- ✨ Bunny 协调器（预览）：常驻的“AI 主管”主对话，由 SQLite 工作状态账本支撑，支持分段压缩、并行 Spaces（/space）、委派 Assignments 和交付物浏览器（/library）
- ✨ 默认开启的 PTC 工具编排（run_code）：智能体在嵌入式 QuickJS WebAssembly worker 里写沙箱 JavaScript，批量并行 read / grep / glob / web_fetch，并在本地过滤大输出，只把紧凑结果送回模型上下文；支持会话级 store / load 与可复用脚本，可用 --no-ptc 退回逐次直调
- ✨ 缓存友好的上下文工程：按 token 预算自动压缩，支持 compactionTriggerAt、独立 compaction.model 与 BYOK prompt-cache 前缀复用，压缩后仍保留可直接复制的命令和被排除的死路；配合 /context、/compact、/fork、/rewind 随时查看和重塑历史
- ✨ 同一运行时多面暴露：交互式终端 TUI（mcode）、无头 CI 运行器（mcode exec 与 exec review）、官方 TypeScript 与 Python SDK、ACP 编辑器服务器
- ✨ 模型与扩展开放：MiniMax Token Plan 或 4 协议 BYOK（OpenAI、Anthropic、Gemini）、多模态媒体预算、远程 MCP OAuth 与 tool_search、Plugin V1 + Hooks
- ✨ 长任务可靠性与隔离：统一重试预算会遵循 Retry-After 与限流重置头，可恢复中断的流、检测重复循环，并提供 OS 级沙箱与无头 Chrome 的 run_script
- 👥 适合谁：需要在终端、CI 或自有应用中运行编程智能体的开发者，以及对 token 成本敏感的团队。

`TypeScript` · Fork 355 · 🔗 [官网](https://code.minimax.cn/about)

### 6. [stablyai/orca](https://github.com/stablyai/orca) — ⭐ 171,881（今日 +3,020）

> Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Codex 等编码代理。

Orca 是一个 AI 编排器：把 Claude Code、Codex 等编码代理组织成一支“代理舰队”，每个代理跑在各自独立的 git worktree 里，互不干扰。它要解决的是代理能写代码、但没人管理它们的问题：任务怎么拆、多个代理怎么并行、结果怎么回收、人不在电脑前怎么办。你可以把大任务交给一个协调者代理，由它拆解并启动 worker 代理；同一段对话能在 Chat 界面和原生终端之间来回切换而不丢上下文；worktree 还能跑在 SSH 主机或云端 VM 上，合上笔记本代理照样干活。桌面端支持 macOS/Windows/Linux，另有 iOS 与 Android 移动端。

- ✨ Chat 与终端双形态：同一个代理会话可在 Chat UI 和原生 CLI 之间自由切换，上下文不丢失
- ✨ 代理编排：把大任务交给协调者代理，它自动拆分、在各自 workspace 启动 worker 代理并汇总结果
- ✨ 并行 worktree：任务快速拆进互相隔离的环境，多个代理同时推进互不踩脚
- ✨ 任意环境运行：配对 Remote Orca Server、在任意 SSH 主机上工作，或给单个 worktree 分配云 VM，笔记本休眠也不中断
- ✨ 移动端伴随：iOS/Android App 在代理需要你时推送通知，直接在聊天里回复，人不在工位也能推动任务（比如让它开 PR）
- ✨ 审查与 Git 集成：查看 diff、在具体改动行上留批注回传给代理，还能用 diff 起草 commit 与 PR，并把失败的检查或 PR 评论回抛给代理修
- 👥 适合谁：同时推进多个 AI 编码任务的独立开发者与小团队，尤其是重度使用 Claude Code、Codex 的人。

`TypeScript` · Fork 11,034 · 🔗 [官网](https://orca.dev)

### 7. [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — ⭐ 95,456（今日 +1,243）

> T3 Code 是 agent 控制台，可用手机、网页或桌面端远程操控本机上的编码智能体。

T3 Code 是一个「agent harness 控制面」：它自己不训练模型，而是接管你电脑上已经装好并登录的编码智能体，让你在 iOS、Android、网页和 Electron 桌面端统一查看和控制它们运行。它解决的是 agent 只能在单机终端里跑、离开工位就断线的问题，并沿用你已有的 Claude Code、Codex、Cursor 等订阅，不必另买 API key。装一行 curl 脚本或 npx t3@latest 即可试用；运行 t3 会启动服务并打开本地 Web 应用，t3 service install 能让它常驻后台，再从手机远程接入。

- ✨ 一个界面统管本机多个编码智能体：Claude Code、Codex、Cursor、Grok Build、OpenCode、Antigravity、fx
- ✨ iOS、Android、Web、Electron 桌面四端覆盖，支持从手机或另一台机器远程访问
- ✨ 复用你已有的订阅和 CLI 登录状态，前提是这些工具已在本机安装并认证
- ✨ 安装轻量：一行 curl / PowerShell 脚本，或 npx t3@latest 免安装试用，t3 update 升级
- ✨ 可注册为后台服务常驻运行，并支持通过 MCP 让外部 agent 接入
- ✨ 提供权限模式、键盘快捷键、项目设置、外观偏好和多账号切换等细粒度控制
- 👥 适合谁：已经在用 Claude Code、Codex 等命令行 agent 写代码，并希望多端或远程操控它们的开发者。

`TypeScript` · Fork 16,276 · 🔗 [官网](https://t3.codes)

### 8. [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) — ⭐ 159,372（今日 +464）

> 用 /graphify 把代码库和多源文档变成可查询的知识图谱

Graphify 是一个面向 AI 编程助手的 /graphify 技能，支持 Claude Code、Cursor、Codex 和 Gemini CLI。输入 /graphify 后，它会把项目的代码、文档、SQL schema、配置、PDF 和图片解析成一张知识图谱，让你用查询代替用 grep 翻文件。代码部分完全在本地运行，用 tree-sitter 做确定性 AST 解析，不调用 LLM，源码也不会离开本机；文档、PDF 才走模型做语义补全。每条边都标注 EXTRACTED 或 INFERRED，区分源码中明写的连接和推断出的连接；不用向量库，直接遍历真实图来找出路径、解释概念。

- ✨ 用一条 /graphify 命令，把代码、文档、SQL schema、配置、PDF、图片和视频统一映射成一张知识图谱
- ✨ 代码解析完全在本地完成：用 tree-sitter AST 做确定性解析，不调用 LLM，源码不出本机
- ✨ 每条边都带来源标注：EXTRACTED 表示源码中明写，INFERRED 表示由 graphify 推断，可以判断可信度
- ✨ 不使用 embedding 和向量库，而是遍历真实图来回答问题、追踪两点间路径、解释单个概念
- ✨ 以技能形式接入 Claude Code、Cursor、Codex、Gemini CLI，直接装进现有 AI 编程助手的对话流程
- ✨ 图谱作为可复用上下文跨会话保留，让 agent 和人类共享同一份代码库理解
- 👥 适合谁：需要在大型代码库里追踪依赖、给 AI 助手提供长期上下文的开发者和团队

`Python` · Fork 15,360 · 🔗 [官网](graphify.com)

### 9. [nightly-labs/openbot](https://github.com/nightly-labs/openbot) — ⭐ 15,954（今日 +390）

> 本地优先的桌面工作台，让多个 AI 编程代理各占一个工作区长期协作。

OpenBot 是一个本地优先的桌面应用，把 Codex、Claude、Grok 等主流 AI 编程代理集中到同一个工作台里。每个代理拥有独立的工作区和会话上下文，可以长时间持续干活，而不是一次性对话。它解决的是多代理并行协作混乱、上下文丢失、任务排队难管理的问题：内置 FIFO 任务队列、文件传输、内嵌浏览器和代理之间的消息往来，还支持共享频道里一个任务负责人带明确委派的协作模式。安装方式是直接下载 macOS、Windows 或 Linux 安装包，首次启动确认权限后即可使用。

- ✨ 多代理持久会话：每个代理都有独立工作区和长期上下文，可同时运行 Codex、Claude、Grok、Gemini、Copilot 等多种代理
- ✨ FIFO 消息队列：支持暂停、恢复和取消，并且崩溃后仍然安全保留
- ✨ 代理间协作：代理之间可以发消息、回复、表情回应、传图片和文件，也支持共享频道里一个任务负责人带明确委派的协作
- ✨ 内嵌持久浏览器：代理可以打开、检查并控制页面
- ✨ 上下文监控与自动压缩：长对话超出模型窗口前自动压缩
- ✨ 自定义模型接入：支持 OpenAI 兼容端点、自定义 ACP 代理，并自动检测 Ollama、LM Studio 等本地模型服务
- 👥 适合谁：需要同时调度多个 AI 编程代理、希望数据留在本地的开发者与团队。

`TypeScript` · Fork 1,555 · 🔗 [官网](https://openbot.run/)

### 10. [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) — ⭐ 46,661（今日 +289）

> 一键开启多智能体互动课堂，让 AI 教师团把课程内容变成沉浸式学习体验。

OpenMAIC 是清华 MAIC 团队开源的「多智能体互动课堂」。它要解决的问题很具体：在线课程往往只有视频和文档，缺少老师答疑、同学讨论和动手环节。OpenMAIC 把一门课拆成课程页面、讲解视频、AI 教师与学习者角色，让多个智能体在同一个课堂里讲课、答疑、带项目；你只需一键就能进入沉浸式学习。项目自带在线 Demo，也支持本地部署：克隆后用 Next.js 启动，接入自己的模型 Key 即可；课堂可直接使用，也可编辑成自己的课程。相关成果已发表于 JCST'26，采用 MIT 协议。

- ✨ 多智能体课堂：多位 AI 角色在同一课堂中分别承担讲授、答疑、讨论等职责，形成可交互的沉浸式上课体验，而不是单向播放视频
- ✨ 课堂工作台：首页即工作台，课程内容与对话并排展示，支持全屏课堂模式用于学习和编辑，并适配手机端
- ✨ PBL v3 项目式学习：AI 导师带学习者按里程碑一步步做出可运行的项目，并配有项目讲解板和引导式导师陪伴
- ✨ 课程级撤销：手动编辑和 Agent 运行结果都能整体回退，方便反复调整课程内容
- ✨ 视频导出：支持将课程渲染导出为视频，可选择开启 PostgreSQL 持久化导出队列（RENDER_DURABLE_QUEUE）来避免任务丢失
- ✨ 语音能力：工作台支持语音听写，内置 MiniMax 语音管理，并可接入 FunASR 做本地语音识别
- 👥 适合谁：想把课程做成 AI 互动课堂的教师和课程创作者，以及需要自建教学 Agent 平台的开发者。

`TypeScript` · Fork 7,143


## 🚀 Show HN 今日新品

[Low-Poly Version of Helsinki](https://news.ycombinator.com/item?id=50792969) · ⬆️ 154 · 💬 49

> Low-Poly Version of Helsinki

[A map of where your savings would last a lifetime](https://news.ycombinator.com/item?id=50798894) · ⬆️ 127 · 💬 101

> Show HN 新品：一张地图显示你的存款在全球哪些地方能支撑一辈子，获127分、101条评论。


## 🧡 Product Hunt 今日榜

[Recap](https://www.producthunt.com/products/recap-10) · Product Hunt

> Recap 发布开源会话回放工具，可直接运行在你自己的 Supabase 上。

[Tavus PAL Portal](https://www.producthunt.com/products/tavus) · Product Hunt

> Tavus PAL Portal 是一款能对话、倾听并点单的现场 AI 自助终端。

[Nawtara](https://www.producthunt.com/products/nawtara) · Product Hunt

> Nawtara 是一款支持四分音的音符扫描工具，可识别乐谱。

[AI Search Console by Writesonic](https://www.producthunt.com/products/writesonic-2) · Product Hunt

> Writesonic 推出 AI Search Console，追踪 ChatGPT 中的提及到转化。

[Ownfeed 2.0](https://www.producthunt.com/products/ownfeed) · Product Hunt

> Ownfeed 2.0 推出聚合信息流，汇集 Reddit 与 X 上需要你产品的帖子。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了个澳门全境 0.25m 八向绘本立体地图，支持 45° 旋转和 22 处地标漫游](https://www.v2ex.com/t/1263736) · 💬 0 回复

> 做了个澳门全境 0.25m 八向绘本立体地图，支持 45° 旋转和 22 处地标漫游

[做了两个免安装的免费网页小工具 + 开源 6 大行业评论区问价词库（小红书 / 抖音运营避坑）](https://www.v2ex.com/t/1263730) · 💬 0 回复

> 做了两个免安装的免费网页小工具 + 开源 6 大行业评论区问价词库（小红书 / 抖音运营避坑）

[分享我自己制作的舒压小游戏，适合摸鱼的时候玩](https://www.v2ex.com/t/1263727) · 💬 0 回复

> 独立开发者在 V2EX 分享自制舒压小游戏，适合摸鱼时玩。

[根据 banana 3.0 的特性做了一个编辑器](https://www.v2ex.com/t/1263723) · 💬 0 回复

> 开发者根据 banana 3.0 的特性制作了一款编辑器，并在 V2EX 发帖分享。

[自己写代码老被各家 AI 套餐价格绕晕，干脆做了个实时查价站 + 零 Key MCP（LLMWorth）](https://www.v2ex.com/t/1263722) · 💬 0 回复

> 开发者嫌各家 AI 套餐价格太绕，做了实时查价站 LLMWorth，并附零 Key MCP。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) | Salesforce 官方精选 AI Agent 技能库，让 AI 编程工具直接生成并部署… | `Python` | 1,266 | +4 |
| 2 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 自带学习闭环、能自我进化的 AI agent，可跑在云端，通过 Telegram 等随时对… | `Python` | 269,963 | +376 |
| 3 | [zed-industries/gpui](https://github.com/zed-industries/gpui) | Zed 团队出品的 GPU 加速 Rust UI 框架，融合即时与保留模式，原生跨平台还能… | `Rust` | 4,176 | +918 |
| 4 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 开源实时全球情报仪表盘，聚合地缘政治、冲突、航运、市场与国别风险。 | `TypeScript` | 92,071 | +104 |
| 5 | [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) | 开源 agentic 编程 harness 与本地运行时，终端 TUI、CLI、SDK、A… | `TypeScript` | 2,844 | +200 |
| 6 | [stablyai/orca](https://github.com/stablyai/orca) | Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Code… | `TypeScript` | 171,881 | +3,020 |
| 7 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | T3 Code 是 agent 控制台，可用手机、网页或桌面端远程操控本机上的编码智能体。 | `TypeScript` | 95,456 | +1,243 |
| 8 | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 用 /graphify 把代码库和多源文档变成可查询的知识图谱 | `Python` | 159,372 | +464 |
| 9 | [nightly-labs/openbot](https://github.com/nightly-labs/openbot) | 本地优先的桌面工作台，让多个 AI 编程代理各占一个工作区长期协作。 | `TypeScript` | 15,954 | +390 |
| 10 | [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) | 一键开启多智能体互动课堂，让 AI 教师团把课程内容变成沉浸式学习体验。 | `TypeScript` | 46,661 | +289 |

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

**为什么历史 Issue 都还开着？**
每天的 Issue 是当天的投递记录，也是 @ 提醒的载体。关闭历史 Issue 会给被提及过的订阅者再发一条「Issue 已关闭」通知，破坏「每天只收一封邮件」的承诺，所以本项目不自动关闭它们。历史内容可以直接翻 [`data/daily/`](data/daily/)，或按 [`daily-trending` 标签](https://github.com/OnClickListener2048/github-trending-daily/issues?q=label%3Adaily-trending)筛选查看。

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
