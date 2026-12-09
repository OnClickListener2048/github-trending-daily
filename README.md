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

# 🔥 GitHub 每日 Trending · 2026-12-09

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) — ⭐ 62,568（今日 +577）

> 把 Chrome DevTools 的调试与性能分析能力接入 AI 编程助手，让 agent 能操控真实浏览器。

chrome-devtools-mcp 是 Google 官方推出的 MCP 服务器兼 CLI 工具，让你的编码 agent（Claude、Cursor、Copilot、Antigravity 等）直接控制和检查一个正在运行的 Chrome。它解决的是 AI 写前端代码时“看不见浏览器里发生了什么”的问题：agent 可以录制性能 trace、分析网络请求、截图、读取带 source map 的 console 报错，并借助 puppeteer 可靠地执行操作、自动等待结果。接入只需在 MCP 客户端配置里加一行 npx 启动命令，无需 MCP 时也能用 chrome-devtools CLI 在终端里导航页面、截图。

- ✨ 录制性能 trace 并提取可执行的性能优化建议
- ✨ 深入调试：分析网络请求、截图、查看带 source map 堆栈的 console 消息
- ✨ 基于 puppeteer 的可靠自动化，自动等待操作结果
- ✨ 同时提供 MCP 服务器与 chrome-devtools 命令行两种使用方式
- ✨ 内置多个技能包，覆盖可访问性审计、Cookie/会话调试、LCP 优化、内存泄漏排查等场景
- ✨ 性能数据可结合 CrUX 真实用户数据，可用 --no-performance-crux 关闭
- 👥 适合谁：使用 Claude、Cursor、Copilot 等 AI 编码工具的前端与 Web 性能开发者。

`TypeScript` · Fork 5,275 · 🔗 [官网](https://developer.chrome.com/docs/devtools/agents)

### 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — ⭐ 9,490（今日 +602）

> 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直接开打。

Decepticon 是一个开源的自主红队 Agent：它把攻击性安全作业从“跑个 nmap 再写份报告”推进到可持续编排的自动化流程。它要解决的核心问题是，红队工具链太零散、环境搭建太重、上下文中断后无法继续。安装只需执行一条 curl 脚本（Windows 用 PowerShell 或 WSL2），随后用 decepticon onboard 向导选好模型供应商、填入 API Key 与模型配置，就能进入终端 CLI 开始作业。默认启动会拉起核心管理平面，专家级工作负载（BloodHound CE、Sliver C2、REA/Ghidra 等）由编排器按需调起。CLI 里用 / 浏览命令、Tab 补全，支持 Red 与 Blue 模式切换、Plan 模式、会话保存与恢复；不想自建也可以用官方云端版。

- ✨ 一键安装与引导：curl 脚本安装，onboard 交互向导配置供应商、API Key 和模型档案，默认拉起核心管理平面后直接进入 CLI
- ✨ 按需编排专家工作负载：BloodHound CE、Sliver C2、REA/Ghidra 等专用环境不常驻，由编排器按需调起
- ✨ 交互式终端 CLI：斜杠命令浏览、Tab 补全、Ctrl+R 搜索输入历史、/model 与 /status 查看模型与会话连接
- ✨ Red/Blue 双模式：随时在攻击作业与 Blue 调查分析之间切换
- ✨ Plan 模式：先用 /plan 进入规划态，把思路理清再交给 Agent 执行
- ✨ 会话持久化：/sessions、/resume、/new 保留历史对话与终端滚动缓冲，中断后能接着干，且不会新建交战范围或改变目标授权
- 👥 适合谁：红队成员、渗透测试人员与安全研究员，以及需要在隔离环境中演练攻防的安全团队。

`Python` · Fork 1,858 · 🔗 [官网](https://decepticon.red)

### 3. [hindsightai/hindsight](https://github.com/hindsightai/hindsight) — ⭐ 66,933（今日 +1,563）

> Hindsight：不只记住对话、还能持续学习的 Agent 长期记忆系统，MIT 开源。

Hindsight 是一个面向 Agent 的记忆系统，目标是让智能体具备长期记忆，并在此基础上不断学习，而不是仅能回放聊天历史。README 指出，它规避了 RAG 和知识图谱在长期记忆任务上的短板，并在 LongMemEval 基准上达到 SOTA；相关成绩由弗吉尼亚理工 Sanghani 人工智能与数据分析中心和《华盛顿邮报》独立复现。接入方式灵活：你可以通过 Docker 一键启动服务（数据存入本地卷，也可对接外部 PostgreSQL 或 Oracle），也可以使用 Python 内嵌模式，无需单独起服务；客户端覆盖 Python 与 NPM，还提供两行代码即可套用的 LLM Wrapper、各类框架集成、编码 Agent 技能包和 MCP Server。它支持 25+ LLM 提供商，包括本地 Ollama、LM Studio，以及直接用 ChatGPT Plus、Claude Pro、Cursor、GitHub Copilot 订阅而无需 API Key。

- ✨ 以 retain / recall / reflect 三个核心操作组织记忆读写与反思
- ✨ 区分多种记忆类型，并支持 observations 观察沉淀
- ✨ 提供 mental models & pages 与 decision models，让记忆结构化为可复用认知
- ✨ memory banks 记忆库隔离，适配多用户、多 Agent 场景
- ✨ LongMemEval 长期记忆基准 SOTA，成绩经第三方独立复现
- ✨ Docker 一键部署或 Python 内嵌免服务运行，25+ LLM 提供商与 MCP/编码 Agent 集成
- 👥 适合谁：需要为 Agent 构建长期记忆与学习能力的 AI 开发者、初创团队及企业工程团队。

`Python` · Fork 7,885 · 🔗 [官网](https://hindsight.ai/oss)

### 4. [mksglu/context-mode](https://github.com/mksglu/context-mode) — ⭐ 35,211（今日 +117）

> 把工具输出挡在上下文窗口之外的免费本地插件，支持 11 种编码代理

编码代理读文件、跑命令、抓网页时，所有原始输出都会被放进上下文窗口，很快就会占满。Context Mode 是一个免费、本地运行的插件，它把这些操作放进本地沙箱执行，完整输出留在你机器上的 SQLite 索引里，只把代理真正需要的那部分返回给它。安装时选择你使用的代理（Claude Code、Codex、Gemini CLI、Copilot CLI 等 11 种），装好后就能像平时一样工作。插件零遥测，数据都在 ~/.context-mode 下按项目分库，装完即可离线使用。README 给出的基准显示，在 36 条原始输出超过 10KB 的记录上，回复体积中位数比原始输出小 99.4%。

- ✨ 本地沙箱执行工具调用，完整输出保存在本机 SQLite 索引中，不进入上下文窗口
- ✨ SQLite FTS5 全文检索，代理按需检索并取回所需片段，而不是整段读入
- ✨ Code Mode：代理写一小段脚本处理数据，只有脚本打印的内容才进入上下文
- ✨ 一次完整调试会话从 281,261 字节压缩到 3,266 字节，约 70K token 降到约 817 token
- ✨ 压缩后恢复：44 万字节的会话记录可压缩成约 2KB 的块继续接力
- ✨ 零遥测、数据全部留在本机，装完可离线运行，覆盖 11 种编码代理和 9 个 MCP 工具
- 👥 适合谁：日常用 Claude Code、Codex、Gemini CLI 等代理做开发，常被长输出占满上下文的工程师

`JavaScript` · Fork 2,429 · 🔗 [官网](https://contextmode.ai)

### 5. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) — ⭐ 5,737（今日 +463）

> 一个免费开源的桌面本地 AI 工作室，把聊天、图像、视频和编程智能体打包进一个应用。

Locally Uncensored 是面向桌面的本地 AI 一体化应用：聊天、图像生成、视频生成和一个能读写代码的编程智能体都在同一个窗口里完成。它解决的是本地跑模型门槛太高的问题——不用 Docker、不用命令行、不用手写配置文件，装好安装包、选个模型就能用。本地模式下数据全在自己机器上，无需账号。Windows 10/11 有签名自动更新通道，Linux 提供 AppImage、deb、rpm，macOS 与 Android 处于 Beta。显卡不够用时可以打开 Cloud 开关，把大模型放到托管 GPU 上跑，本地模式始终免费。

- ✨ 一体化工作台：聊天、图像、视频生成和编程智能体在同一个应用、同一个窗口内切换，不用在多个工具间来回倒腾
- ✨ 对话里直接出图：在聊天窗口中生成图片，创作页面统一管理图像与视频结果，带画廊视图
- ✨ 编程智能体先给 diff：修改代码前先展示差异供你审阅，确认后再落地，避免它闷头改文件
- ✨ Agent 模式自动干活：把多步任务交给智能体执行，减少手动串联操作
- ✨ 零运维的本地部署：无需 Docker、终端或配置文件，安装包双击即用，Windows 走签名的自动更新通道
- ✨ 可选云端兜底：显卡带不动大模型时用 Cloud 开关把任务交给托管 GPU，按信用包或月订阅计费，本地模式保持免费
- 👥 适合谁：想在自己电脑上跑 AI、但不想碰命令行和 Docker 的普通用户与开发者，从尝鲜到日常使用都合适。

`TypeScript` · Fork 904 · 🔗 [官网](https://locallyuncensored.com)

### 6. [langbot-app/LangBot](https://github.com/langbot-app/LangBot) — ⭐ 20,265（今日 +282）

> 开源生产级平台，把大模型接入主流 IM，可视化编排 Agent、知识库与插件。

LangBot 是一个开源的生产级平台，用来构建接入即时通讯的 AI 机器人。它解决的核心问题是：模型能力再强，也得落到团队每天在用的聊天工具里，而各家 IM 的接口、鉴权、限流、运维方式都不同。LangBot 用一套代码抹平这些差异，覆盖 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉、KOOK，并内置知识库、插件体系与可视化工作流。部署方式包括一行安装脚本、Docker Compose、Zeabur/Railway 一键上云和官方托管云，装完打开 localhost:5300，在 Web 面板里配好模型和机器人就能跑，不需要手写 YAML。

- ✨ AI 对话与 Agent 能力：支持多轮对话、工具调用、多模态输入和流式输出，内置 RAG 知识库，并深度对接 Dify、Coze、n8n、Langflow、Deerflow 等外部编排平台。
- ✨ 工作流（Beta）：在可视化画布上编排固定步骤，可由消息、命令、定时任务、平台事件或 webhook 触发，串起分类、模型/Agent/API 调用、数据存储与回复；用一句话描述需求，Workspace 助手即可自动生成、测试并启用。
- ✨ 全平台 IM 覆盖：Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉、KOOK 共用一套代码。
- ✨ 生产级治理能力：访问控制、速率限制、敏感词过滤、完整监控与异常处理，可直接承载企业场景。
- ✨ 插件生态与扩展性：数百个插件、事件驱动架构、组件扩展，支持 MCP 协议，并提供插件市场。
- ✨ Web 管理面板与多流水线：在浏览器里完成配置、管理与监控，无需编辑 YAML；不同业务场景可并行运行多条流水线。
- 👥 适合谁：想把大模型快速落地到 IM 场景的开发者、创业团队与企业 IT/运维团队。

`Python` · Fork 1,922 · 🔗 [官网](https://space.langbot.app/cloud)

### 7. [XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook) — ⭐ 9,306（今日 +217）

> 一份把AI副业赚钱思路、案例与工具整理成册的开源手册，从选题到变现都有参考路径。

它不是一门课，而是一个持续收录AI副业方案的“博物馆”：告诉你如何用AI做内容、卖工具、接服务、做SaaS，也给出已验证的套壳站、API聚合、发卡站等玩法。README先讲四条稳妥原则和一条自媒体流量策略，再按技术、自媒体、图片、文案、音频、直播分类列出可执行方向，并附资源清单和程序员的副业案例文章，方便你按兴趣顺藤摸瓜。

- ✨ AI副业方案合集：按技术、自媒体、图片、文案、音频、直播等方向分类整理可执行思路
- ✨ 稳健起步方法论：给出“做内容搞流量、卖铲子、花时间试错、做资产”四条建议和一条自媒体流量策略
- ✨ 已验证的技术赚钱方案：套壳站、API聚合、发卡站、模型训练、行业垂直SaaS等具体玩法
- ✨ 自媒体变现玩法：AI脚本视频、视频变幻、视频翻译搬运，以及AI图片、文案、音频、直播等细分副业
- ✨ 资源与案例索引：跨境出海技术栈、独立开发者项目、AI导航站点数据集、Qwen提示语大全等外部资源
- ✨ 系列文章汇总：程序员副业赚钱宝典和0-1岁初创公司合伙人系列，提供从案例到创业基础知识的延伸阅读
- 👥 适合谁：想用AI做副业赚外快的程序员、独立开发者和内容创作者，以及找方向的初创成员。

`CSS` · Fork 864 · 🔗 [官网](https://mp.jobleap4u.com/)

### 8. [affaan-m/ECC](https://github.com/affaan-m/ECC) — ⭐ 319,856（今日 +1,192）

> 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。

ECC 是一套面向 AI 编码代理的 harness 优化系统。它要解决的是：代理虽然能用，但每次都得重写提示、丢掉上下文、缺少安全边界。ECC 把技能（Skills）、直觉（Instincts）、记忆（Memory）、安全（Security）和“先调研后开发”的流程做成一层可安装的能力，并同时适配 Claude Code、Codex、Opencode、Cursor 等多种 harness。用法很轻：在 Claude Code 里跑引导式安装，或用原生插件命令装同一个 ecc@ecc 插件（两者别叠加）；另外还有 npm 包 ecc-universal、ecc-agentshield 和面向私有仓库的 GitHub App。项目为 MIT 许可，仓库本身永久免费。

- ✨ Skills 技能层：把常用工作流封装成代理可直接调用的技能，不用每次从零写提示
- ✨ Instincts 直觉机制：让代理在合适场景自动触发既定行为，减少人工干预
- ✨ Memory 记忆能力：在会话之间保留项目上下文，避免反复交代背景
- ✨ Security 安全防护：通过 ecc-agentshield 为代理行为加一层安全检查
- ✨ Research-first 开发流程：强调先调研、再动手的代理工作方式
- ✨ 跨 harness 适配：同一套能力覆盖 Claude Code、Codex、Opencode、Cursor 等，并支持插件、npm 包与 GitHub App 多种安装方式
- 👥 适合谁：使用 Claude Code、Cursor 等 AI 编码代理的个人开发者与团队。

`JavaScript` · Fork 46,845 · 🔗 [官网](https://ecc.tools)

### 9. [tt-a1i/archify](https://github.com/tt-a1i/archify) — ⭐ 106,573（今日 +1,148）

> 把任意想法、计划或代码库变成可交互可视化图表的 AI Agent 技能

Archify 是一个开源的 Agent Skill，可以安装在 Claude Code、Codex CLI、Cursor、OpenCode 等 AI 编程助手中使用。它解决的问题是：想法、系统架构和代码库通常只用文字说明，既不直观也不方便分享。安装后，你只要用自然语言向 AI Agent 描述需求，例如“画一个 Web 请求流程：浏览器调用 API，API 查 Redis，缓存未命中则查 PostgreSQL 并回填缓存”，Archify 就会生成可在浏览器中探索、修改和分享的交互式 HTML。你也可以让它直接阅读仓库代码，生成有源码依据的架构图；或者把一个开放性问题做成结论先行的单页问答。生成的图表支持继续对话式修改，例如添加认证、高亮某条路径、切换主题。

- ✨ 10 种图表类型，覆盖流程、架构、思维导图等多种表达需求
- ✨ 单页问答（Explainer）：结论先行，每问一屏，混排表格、步骤、图表、代码和校验过的示意图
- ✨ 架构诊断（Architecture Diagnosis）：读取仓库并给出有源码依据的架构分析与问题发现
- ✨ Story 故事化讲解，可导出 1080p 视频
- ✨ PR/MR 走查：对真实 Pull Request 生成可交互的讲解页面
- ✨ 对话式迭代：用自然语言继续增删节点、高亮路径、切换明暗主题
- 👥 适合谁：适合用 AI Agent 写代码的开发者、需要讲清系统架构的技术负责人，以及要分享 PR 变更和方案思路的工程团队

`JavaScript` · Fork 7,386 · 🔗 [官网](https://archify.si)

### 10. [flectar/mail](https://github.com/flectar/mail) — ⭐ 3,658（今日 +825）

> 用 Rust 从零构建的原生邮件客户端，启动瞬间完成，空闲时私有内存约 20 MB。

Flectar Mail 是一个用 Rust 原生实现、不靠浏览器内核包装的邮件客户端，把邮件、日历和联系人整合在一处。它要解决的是常见 Web 邮件客户端启动慢、常驻内存高的问题：本地优先的数据存储让收件箱瞬间打开，断网也能查看已同步的邮件和日程；邮件 HTML 不在 WebView 里打开，而是由 Rust 原生管线渲染，因此不会执行邮件里的脚本。它支持 Gmail、Outlook/Microsoft 365 以及标准 IMAP、POP3、SMTP、JMAP、CalDAV、CardDAV 账户，覆盖 Windows、macOS、Linux、Android 和 iOS，以 AGPLv3 开源发布。

- ✨ 原生 Rust 界面，启动即入收件箱，空闲私有内存约 20 MB（含代码与库约 105 MB）
- ✨ 邮件、日历、联系人统一管理，无需在多个应用间切换
- ✨ 本地优先存储，离线也能阅读已同步的邮件和日程
- ✨ 兼容 Gmail、Outlook/Microsoft 365 及 IMAP、POP3、SMTP、JMAP、CalDAV、CardDAV
- ✨ 隐私默认设置：远程图片默认拦截，防止追踪像素回传阅读状态
- ✨ 安全架构：邮件不在 WebView 中打开，由 Rust 原生管线渲染 HTML/CSS 且不执行脚本
- 👥 适合谁：适合在意启动速度与内存占用的开发者、长期挂着客户端的重度邮件用户，以及喜欢开源原生工具的人。

`Rust` · Fork 332 · 🔗 [官网](http://flectar.com/mail/)


## 🚀 Show HN 今日新品

[Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://news.ycombinator.com/item?id=50762625) · ⬆️ 351 · 💬 174

> Weavon 用 9.3 MB Rust 实现 99.93% Pandoc 兼容，速度快 15–50 倍且无需 TeX 生成 PDF

[Gaussian Splat of a Blue Morpho Didius](https://news.ycombinator.com/item?id=50807506) · ⬆️ 180 · 💬 31

> Hacker News 热帖展示用高斯泼溅技术重建的 Blue Morpho Didius 蝴蝶，获 180 分、31 条评论。

[German Enigma Machine Walkthrough](https://news.ycombinator.com/item?id=50788058) · ⬆️ 173 · 💬 19

> Hacker News 热帖《德国恩尼格玛密码机完整操作指南》获 173 分、19 条评论。


## 🧡 Product Hunt 今日榜

[Mina 2.0](https://www.producthunt.com/products/mina-meeting-assistant) · Product Hunt

> Mina 2.0 是一款 AI 销售队友，能在销售代表通话全过程中实时协作。

[Switch for Claude](https://www.producthunt.com/products/switch-for-claude) · Product Hunt

> Product Hunt 今日发布 Switch for Claude，可同时打开多个 Claude 账号并实时查看用量限额。

[Player Roots](https://www.producthunt.com/products/player-roots) · Product Hunt

> Player Roots 在 3D 地球上展示足球运动员的出生地和家族根源。

[powerlifter.tech](https://www.producthunt.com/products/powerlifter-tech) · Product Hunt

> powerlifter.tech 在 Product Hunt 发布，为力量举运动员提供个人简介链接，整合比赛成绩、个人纪录与相关链接。

[Solid](https://www.producthunt.com/products/solid-3) · Product Hunt

> Solid：让企业自主化程度最大化，用 AI 代理自动运行业务流程。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了一个「游戏领航师」，让你平时已经在用的 AI 助理直接看懂 Steam 游戏陪你玩](https://www.v2ex.com/t/1263418) · 💬 0 回复

> 「游戏领航师」让你现有的 AI 助理读懂 Steam 游戏，陪你一起玩。

[做了个产品，帮你制作有好看的 UI](https://www.v2ex.com/t/1263412) · 💬 2 回复

> 这位开发者在 V2EX 分享了一款产品，它能帮用户制作美观的 UI。

[Claude Code 最慢的环节，是坐在电脑前的你（UULink 定时任务，第三帖）](https://www.v2ex.com/t/1263411) · 💬 0 回复

> UULink 推出定时任务功能，让 Claude Code 在无人值守时自动运行，省去你坐在电脑前等待的环节。

[\[送码\]《刷相册》随机从“成千上万”张照片里挑几张，一边整理一边放烟花🎇](https://www.v2ex.com/t/1263404) · 💬 7 回复

> 独立开发者发布《刷相册》，可随机从成千上万张照片里挑几张，边整理边放烟花，并送码。

[新写了个查域名和全网用户名的站点 dotslug.com，支持 API/MCP，方便给新项目起名字用](https://www.v2ex.com/t/1263403) · 💬 1 回复

> 开发者推出 dotslug.com，支持查域名和全网用户名并提供 API/MCP，方便给新项目起名。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 把 Chrome DevTools 的调试与性能分析能力接入 AI 编程助手，让 agen… | `TypeScript` | 62,568 | +577 |
| 2 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直… | `Python` | 9,490 | +602 |
| 3 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | Hindsight：不只记住对话、还能持续学习的 Agent 长期记忆系统，MIT 开源。 | `Python` | 66,933 | +1,563 |
| 4 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 把工具输出挡在上下文窗口之外的免费本地插件，支持 11 种编码代理 | `JavaScript` | 35,211 | +117 |
| 5 | [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 一个免费开源的桌面本地 AI 工作室，把聊天、图像、视频和编程智能体打包进一个应用。 | `TypeScript` | 5,737 | +463 |
| 6 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 开源生产级平台，把大模型接入主流 IM，可视化编排 Agent、知识库与插件。 | `Python` | 20,265 | +282 |
| 7 | [XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook) | 一份把AI副业赚钱思路、案例与工具整理成册的开源手册，从选题到变现都有参考路径。 | `CSS` | 9,306 | +217 |
| 8 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。 | `JavaScript` | 319,856 | +1,192 |
| 9 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | 把任意想法、计划或代码库变成可交互可视化图表的 AI Agent 技能 | `JavaScript` | 106,573 | +1,148 |
| 10 | [flectar/mail](https://github.com/flectar/mail) | 用 Rust 从零构建的原生邮件客户端，启动瞬间完成，空闲时私有内存约 20 MB。 | `Rust` | 3,658 | +825 |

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
