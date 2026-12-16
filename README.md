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

# 🔥 GitHub 每日 Trending · 2026-12-16

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [openai/plugins](https://github.com/openai/plugins) — ⭐ 9,488（今日 +621）

> OpenAI Codex 插件示例合集，覆盖设计、协作与多端开发工作流。

这是 OpenAI 维护的 Codex 插件示例集合，每个插件放在 plugins/<name>/ 下，并带有必需的 .codex-plugin/plugin.json 清单，还可以包含 skills、MCP、agents、commands、hooks 等配套文件。仓库提供默认 marketplace 配置，API key 登录用户另有独立 marketplace。开发者可以直接参考这些示例了解插件目录结构、能力组织和接入方式，也可以基于现有示例改造自己的 Codex 插件。

- ✨ 提供统一的插件目录规范：每个插件包含 plugin.json 清单，可按需加入 skills、agents、commands、hooks、MCP 等文件。
- ✨ 内置默认 marketplace 配置，并说明 API key 登录用户使用的独立 marketplace 路径。
- ✨ Figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则。
- ✨ Notion 示例覆盖规划、研究、会议与知识沉淀等知识工作流。
- ✨ 多端开发示例包括 iOS SwiftUI、macOS SwiftUI/AppKit、Web 部署/UI/支付/数据库，以及 Expo/React Native 的 SDK 升级与 EAS 流程。
- ✨ 更多插件组合包括 Netlify、Remotion、Google Slides 等基于 skill 和 MCP 的示例包。
- 👥 适合谁：想开发 Codex 插件，或需要把设计、协作和多端开发流程接入 Codex 的开发者。

`JavaScript` · Fork 1,220

### 2. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) — ⭐ 2,232（今日 +830）

> 用 Rust 编写的原生 Microsoft Teams 聊天客户端，支持 Windows、Linux 和 macOS，登录即可使用。

Rusty Teams 是一个开源的原生 Microsoft Teams 客户端。它不使用 Electron 外壳，直接登录单位账号就能使用，无需注册或额外配置；它对接与 Teams 网页版相同的 API，因此公司租户可以直接使用。启动时先读取本地缓存，再通过实时连接同步消息。密码不会交给应用：会话留在登录用的浏览器中，Google Calendar 的令牌存入系统密钥链。它提供桌面端应有的日常体验：聊天与频道、消息编辑与定时发送、音视频会议、日历、托盘图标和自动更新。需要注意，它属于非官方项目，API 变化可能影响使用。

- ✨ 聊天与频道：置顶顺序、聊天文件夹、隐藏团队、频道帖子卡片与行内回复、已读回执、输入状态、在线状态和活动流，支持离线全文搜索与 Ctrl+K 快速切换
- ✨ 消息与输入框：发送、编辑、删除、表情回应、引用回复、转发、@提及，支持图片文件、链接预览、GIF、贴纸和 Adaptive Cards，带 Markdown 快捷输入、emoji 选择器与定时发送，草稿重启后保留
- ✨ 通话与会议：一对一和群组通话、来电弹窗、未接来电提醒、从聊天加入会议（等候室、参会者列表、发言指示）、视频、屏幕共享、背景模糊、实时字幕，以及主持人管控和小窗模式
- ✨ 日历：内置 Outlook 日历，可选合并多个 Google Calendar 账户，并指定新会议写入哪个日历
- ✨ MCP 智能体：可选的本地 MCP 服务器，允许智能体读取指定聊天并给出回复或回应建议，但由你决定是否发送；支持一键接入 Claude Code、Codex CLI、Copilot CLI、VS Code 和 Cursor，也能把消息交给编码智能体命令行处理
- ✨ 应用体验：Windows 自动后台更新、Linux 可选更新、多租户访客组织切换并显示未读数、单实例运行与托盘图标，以及各平台键盘快捷键
- 👥 适合谁：适合想摆脱浏览器标签页和 Electron 卡顿、同时重度使用 Teams 工作的开发者与团队。

`Rust` · Fork 260 · 🔗 [官网](https://danieldaeschle.github.io/rusty-teams/)

### 3. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — ⭐ 70,669（今日 +160）

> Claude Code 最佳实践合集：Subagents、Skills 与编排工作流的实战配置参考。

这个仓库由 shanraisshan 维护，把 Claude Code 的各类能力从"听说过"变成"照着配就能用"。它围绕 Subagents、Commands、Skills、编排工作流、Hooks、MCP Servers、插件、设置和 Memory 等模块，每个模块都配套两套材料：其中 Best Practice 说明该怎么设计，Implementation 给出可直接复制到 .claude/ 目录的落地文件。仓库自身就是一个跑起来的 Claude Code 项目，你可以在 .claude/agents、.claude/commands、.claude/settings.json、.mcp.json 等位置看到真实写法，还有一份 weather-orchestrator 编排示例和若干深度报告，比如面向大型 monorepo 的 Skills 设计、Agent 记忆机制拆解。目标是帮你从凭感觉写代码（vibe coding）过渡到更有工程感的 agentic engineering。

- ✨ Subagents、Commands、Skills 三大能力均提供最佳实践文档与对应的实现示例文件
- ✨ 提供 orchestration workflow 编排示例，展示多个 agent 与命令如何协同完成一个任务
- ✨ Hooks、Status Line 独立仓库配套，可直接接入 settings.json 使用
- ✨ MCP Servers 与 Plugins 的配置说明，以及 Anthropic 官方 Skills 和插件市场入口
- ✨ Memory 与规则体系实践，包含 CLAUDE.md、.claude/rules/ 和 Auto Memory 的深度拆解
- ✨ Settings 配置参考：权限、模型配置、Output Styles、沙箱、快捷键等，并附社区技巧（Tips and Tricks）
- 👥 适合谁：正在使用或准备上手 Claude Code 的开发者、希望搭建团队级 AI 编码规范的工程师。

`HTML` · Fork 6,989 · 🔗 [官网](https://linkedin.com/in/shanraisshan)

### 4. [mattpocock/skills](https://github.com/mattpocock/skills) — ⭐ 348,969（今日 +1,313）

> 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编码代理技能集

这是 Matt Pocock 每天实际使用的一套 agent skills，目标是用它们做真正的工程开发，而不是让 AI 随意生成代码（俗称 vibe coding）。README 明确指出 GSD、BMAD、Spec-Kit 这类方案虽然想帮忙，但通过接管流程夺走了开发者的控制权，出了问题也难以排查；这些技能则反过来追求小而可改、可自由组合，并且不绑定任何模型。安装上支持 Claude Code、Codex、GitHub Copilot、Gemini CLI，也能通过 npx skills 装到 cursor、opencode、devin、windsurf、amp 等代理里；插件方式会自动更新，也可以复制成可编辑文件手动维护。装完在每个仓库跑一次 /setup-matt-pocock-skills，告诉它你用哪个 issue tracker、triage 打什么标签、文档存哪里，就能开工。

- ✨ grill-me：在动手前让 agent 反过来追问你细节，先对齐需求再写代码
- ✨ grill-with-docs：grill-me 的加强版，额外带上文档与上下文资料一起盘问
- ✨ setup-matt-pocock-skills：每个仓库跑一次，配置 issue tracker、triage 标签和文档存放位置
- ✨ /triage 配合自定义标签做工单分类
- ✨ 共享语言（glossary）文档，让 agent 用项目自己的术语说话，避免啰嗦绕圈
- ✨ 小而可组合的技能设计，不接管流程、任何模型都能用，改起来没有负担
- 👥 适合谁：用 Claude Code、Codex、Copilot 等代理写真实项目、想在保留控制权的前提下提升协作效率的开发者

`Shell` · Fork 29,641 · 🔗 [官网](https://aihero.dev/skills)

### 5. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — ⭐ 17,159（今日 +2,615）

> 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直接开打。

Decepticon 是一个开源的自主红队 Agent：它把攻击性安全作业从“跑个 nmap 再写份报告”推进到可持续编排的自动化流程。它要解决的核心问题是，红队工具链太零散、环境搭建太重、上下文中断后无法继续。安装只需执行一条 curl 脚本（Windows 用 PowerShell 或 WSL2），随后用 decepticon onboard 向导选好模型供应商、填入 API Key 与模型配置，就能进入终端 CLI 开始作业。默认启动会拉起核心管理平面，专家级工作负载（BloodHound CE、Sliver C2、REA/Ghidra 等）由编排器按需调起。CLI 里用 / 浏览命令、Tab 补全，支持 Red 与 Blue 模式切换、Plan 模式、会话保存与恢复；不想自建也可以用官方云端版。

- ✨ 一键安装与引导：curl 脚本安装，onboard 交互向导配置供应商、API Key 和模型档案，默认拉起核心管理平面后直接进入 CLI
- ✨ 按需编排专家工作负载：BloodHound CE、Sliver C2、REA/Ghidra 等专用环境不常驻，由编排器按需调起
- ✨ 交互式终端 CLI：斜杠命令浏览、Tab 补全、Ctrl+R 搜索输入历史、/model 与 /status 查看模型与会话连接
- ✨ Red/Blue 双模式：随时在攻击作业与 Blue 调查分析之间切换
- ✨ Plan 模式：先用 /plan 进入规划态，把思路理清再交给 Agent 执行
- ✨ 会话持久化：/sessions、/resume、/new 保留历史对话与终端滚动缓冲，中断后能接着干，且不会新建交战范围或改变目标授权
- 👥 适合谁：红队成员、渗透测试人员与安全研究员，以及需要在隔离环境中演练攻防的安全团队。

`Python` · Fork 3,044 · 🔗 [官网](https://decepticon.red)

### 6. [Zaneris/passenger](https://github.com/Zaneris/passenger) — ⭐ 1,661（今日 +521）

> 基于 Avalonia 的开源 C#/.NET 跨平台 IDE，内置回退调试、热重载、性能分析与数据库工具

Passenger 是一款用 Avalonia 构建的免费开源 C#/.NET IDE，支持 Windows、macOS 和 Linux，无账号、无许可证、无遥测。它把通常只在付费 IDE 里才有的能力做进本体：调试时全程记录执行，可从任意暂停点回退到调用栈上游并查看当时的变量值；内置热重载、CPU/内存性能分析、XAML 预览与数据库客户端 DB Deck。它还带一个 MCP 服务器，让 Claude Code、Codex、Copilot 等编码代理直接驱动 IDE 完成构建、测试、调试与性能分析。

- ✨ 回退调试（Step Back）：调试时自动记录执行过程，可从异常或断点回退到导致它的调用，查看各次调用的参数与返回值
- ✨ 带热重载的调试器：运行中修改代码生效，支持 Smart Step Into、不中断程序的快照点、反编译库以及同时调试多个程序
- ✨ CPU 与内存性能分析：提供调用树、火焰图，以及可对比的堆快照
- ✨ DB Deck 数据库客户端：支持 SQLite、PostgreSQL、SQL Server、MySQL、MongoDB、Redis、DynamoDB、Azure/AWS 等，按实时模式补全查询并在单个事务中编辑
- ✨ 设计器与实时可视化树：Windows 上的 Windows Forms 设计器，Avalonia/WPF/.NET MAUI 的 XAML 实时预览、XAML 热重载和运行中应用的 Live Visual Tree
- ✨ 面向 AI 编码代理的 MCP 服务器：Claude Code、Codex、GitHub Copilot 等代理可通过 Passenger 构建、测试、调试和分析程序
- 👥 适合谁：需要跨平台 .NET IDE 的 C# 开发者，以及想在 Windows/macOS/Linux 上获得回退调试与性能分析能力的团队

`C#` · Fork 120 · 🔗 [官网](https://passenger-ide.net)

### 7. [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) — ⭐ 10,685（今日 +170）

> 用7周从零搭建arXiv论文RAG研究助手的生产级实战课程

这是一门按周推进的手把手课程，带你构建 arXiv Paper Curator：自动抓取和解析学术论文，支持关键词与向量混合检索、流式问答、监控缓存，最后用 LangGraph 做智能体 RAG 并接入 Telegram。项目强调先打好搜索基础再叠加 AI，而不是直接跳到向量检索。用 Docker Compose 一键启动 FastAPI、PostgreSQL、OpenSearch 和 Airflow，适合边做边学。

- ✨ 7周递进式课程，从 Docker、FastAPI、PostgreSQL、OpenSearch、Airflow 基础设施搭建到完整 RAG
- ✨ 自动抓取并解析 arXiv 学术论文的数据管道
- ✨ 生产级 BM25 关键词检索，支持过滤与相关性评分，并进一步实现智能分块与混合检索
- ✨ 完整的 RAG 流水线，包含本地 LLM、流式响应和 Gradio 界面
- ✨ 用 Langfuse 做生产监控追踪，并用 Redis 缓存优化性能
- ✨ LangGraph 智能体 RAG：包含文档评分、查询改写、域外守卫和 Telegram 移动端入口
- 👥 适合谁：具备 Python 基础、想系统掌握生产级 RAG 的开发者与动手型学习者

`Python` · Fork 2,333

### 8. [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) — ⭐ 3,292（今日 +6）

> 让 vLLM 无缝跑在华为昇腾 NPU 上的社区维护硬件插件

vLLM Ascend 是 vLLM 社区官方仓库下、由社区维护的昇腾硬件插件。它借助 vLLM 的硬件插件机制把昇腾 NPU 接入 vLLM，让你不必改动推理代码，就能在昇腾上运行大模型推理与服务化部署。插件按 vLLM 主线版本号同步发版（v0.7.3、v0.13.0、v0.18.0、v0.23.0 直至 v0.30.0.post2），配套官方文档、支持矩阵和安装指南，覆盖从单卡到大规模多机多卡 Expert Parallelism 的场景。

- ✨ 通过 vLLM 硬件插件机制接入昇腾 NPU，无需 fork 或修改 vLLM 核心即可推理
- ✨ 版本与 vLLM 主线对齐并持续发布，最新为 v0.30.0.post2
- ✨ 支持大规模 Expert Parallelism（EP）部署，官方提供大 EP 教程
- ✨ 提供 Support Matrix，可查已适配的模型、特性与硬件组合
- ✨ 官方文档站、DeepWiki AI 问答、中英文 README 与博客
- ✨ 活跃社区：Slack #SIG-Ascend、用户论坛、每周例会，以及 LLaMA-Factory/verl/TRL/GPUStack 等用户案例
- 👥 适合谁：需要在华为昇腾 NPU 上部署 vLLM 推理，或做微调、评测、强化学习的开发者与运维团队

`Python` · Fork 3,046 · 🔗 [官网](https://docs.vllm.ai/projects/ascend)

### 9. [aquasecurity/trivy](https://github.com/aquasecurity/trivy) — ⭐ 40,299（今日 +48）

> Trivy 是 Aqua 开源的统一安全扫描器，一份工具覆盖漏洞、配置错误、密钥与 SBOM。

Trivy 是一个综合性的安全扫描工具，用扫描器（scanners）加扫描目标（targets）的模型覆盖从镜像到集群的整条链路。它可以扫描容器镜像、文件系统、远程 Git 仓库、虚拟机镜像和 Kubernetes，并从中检出操作系统包与依赖组成的 SBOM、已知 CVE 漏洞、IaC 配置错误、敏感信息与密钥，以及软件许可证信息。安装方式很直接：brew、Docker 镜像或直接下载二进制；用法就是 trivy <target> --scanners <...> <subject>，比如 trivy image python:3.4-alpine、trivy fs --scanners vuln,secret,misconfig myproject/、trivy k8s --report summary cluster。它还提供 GitHub Actions、Kubernetes operator 和 VS Code 插件等现成集成，方便嵌入已有流水线。

- ✨ 漏洞扫描：检测容器镜像、依赖与 OS 包中的已知 CVE
- ✨ 配置与 IaC 检查：发现基础设施代码中的错误配置与安全问题
- ✨ 密钥检测：识别代码与镜像中的敏感信息和凭证泄露
- ✨ SBOM 生成：输出软件物料清单，覆盖操作系统包与应用依赖
- ✨ 许可证识别：检查所用依赖的软件许可证信息
- ✨ 多目标扫描：支持容器镜像、文件系统、远程 Git 仓库、VM 镜像和 Kubernetes
- 👥 适合谁：DevOps、平台与安全工程师，以及需要在 CI/CD 和 Kubernetes 中做安全检查的开发者

`Go` · Fork 1,050 · 🔗 [官网](https://trivy.dev)

### 10. [gofiber/fiber](https://github.com/gofiber/fiber) — ⭐ 40,461（今日 +27）

> 基于 Fasthttp 的 Go Web 框架，Express 风格 API 与极致性能兼得

Fiber 是一个受 Express 启发的 Go Web 框架，底层采用 Go 生态中最快的 HTTP 引擎 Fasthttp，主打零内存分配与高性能。它解决了 Go 原生 net/http 写法繁琐、中间件生态分散的问题：用 app := fiber.New() 初始化应用，app.Get("/", func(c fiber.Ctx) error {...}) 这种熟悉的写法定义路由和处理函数，几行代码就能跑起一个 Web 服务。当前主推 v3，要求 Go 1.26+，通过 go get -u github.com/gofiber/fiber/v3 安装；从 v2 升级可用官方 Fiber CLI 执行 fiber migrate --to v3 自动迁移。配套有完整文档站、godoc、基准测试图表和 Discord 社区。

- ✨ Express 风格的 API 设计，路由与处理函数写法直观，熟悉 Node.js 的开发者几乎零学习成本
- ✨ 构建在 Fasthttp 之上，以零内存分配和高吞吐为核心卖点，官方提供公开的 benchmark 图表
- ✨ v3 版本提供官方 Fiber CLI，一条 fiber migrate --to v3 命令即可把 v2 项目迁移过来
- ✨ 处理函数签名为 func(c fiber.Ctx) error，上下文对象统一封装请求与响应，错误直接返回即可统一处理
- ✨ 提供完整的官方文档（docs.gofiber.io）、pkg.go.dev 上的 API 文档以及 Discord 社区支持
- ✨ 项目代码质量有保障，README 展示了 goreport A+、Codecov 覆盖率与 CI 测试状态徽章
- 👥 适合谁：熟悉 Go 或 Express 风格、想快速搭建高性能 HTTP 服务的后端开发者

`Go` · Fork 2,290 · 🔗 [官网](https://gofiber.io)


## 🚀 Show HN 今日新品

[Grad – open-source post-training stack for developers](https://news.ycombinator.com/item?id=50893397) · ⬆️ 224 · 💬 28

> Grad：面向开发者的开源后训练技术栈，Hacker News 热度 218 分。

[AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://news.ycombinator.com/item?id=50906026) · ⬆️ 176 · 💬 52

> AMDA 让 AMD GPU 无需 ROCm，仅 10MB 纯 Rust 直接运行 CUDA 二进制文件。


## 🧡 Product Hunt 今日榜

[Clypy Teams](https://www.producthunt.com/products/clypy) · Product Hunt

> Clypy Teams 今天在 Product Hunt 发布，支持全团队共享快捷回复，可在各设备使用。

[viewtower.ai](https://www.producthunt.com/products/viewtower-ai) · Product Hunt

> viewtower.ai 上线，可跨团队与各类 AI 代理统一管理和同步 AI 代理技能。

[Opendive](https://www.producthunt.com/products/opendive-2) · Product Hunt

> Opendive 是面向 Windows 和 macOS 的开源 Skydive 替代方案。

[CapTable by Lovie](https://www.producthunt.com/products/captable-by-lovie) · Product Hunt

> CapTable by Lovie：以 MCP 优先的股权结构表，直接生成自你签署的 SAFE 协议。

[Google Lyria 4](https://www.producthunt.com/products/google) · Product Hunt

> Google Lyria 4 今日在 Product Hunt 发布，支持借助分轨和歌曲规划来创作、编辑与重混歌曲。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[开源一个 Chrome/Edge DevTools 扩展 NetSnap（网抓快照）：批量筛选导出网络请求与脱敏上下文](https://www.v2ex.com/t/1265270) · 💬 0 回复

> 开发者开源 Chrome/Edge DevTools 扩展 NetSnap，可批量筛选导出网络请求并脱敏上下文。

[做了个浏览器本地运行的视频转文字工具](https://www.v2ex.com/t/1265267) · 💬 0 回复

> 独立开发者做了一个视频转文字工具，能在浏览器本地运行。

[做了一个免费的 AI 工程信号雷达：50+ 源 AI 打分去水、多源共振、支持中英双语和精选 RSS](https://www.v2ex.com/t/1265261) · 💬 0 回复

> 做了一个免费的 AI 工程信号雷达：50+ 源 AI 打分去水、多源共振、支持中英双语和精选 RSS

[做了个开源的身体问题类 wiki-how：主要面向骨盆前倾、富贵包、腰酸等常见体态问题的自我改善](https://www.v2ex.com/t/1265253) · 💬 0 回复

> 独立开发者做出开源体态问题 wiki-how，面向骨盆前倾、富贵包、腰酸等自我改善。

[又做了两个交易游戏：市场迷宫、百万挑战（完全免费）](https://www.v2ex.com/t/1265244) · 💬 0 回复

> 这位独立开发者又发布了两款完全免费的交易游戏：市场迷宫和百万挑战。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [openai/plugins](https://github.com/openai/plugins) | OpenAI Codex 插件示例合集，覆盖设计、协作与多端开发工作流。 | `JavaScript` | 9,488 | +621 |
| 2 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 用 Rust 编写的原生 Microsoft Teams 聊天客户端，支持 Windows… | `Rust` | 2,232 | +830 |
| 3 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Claude Code 最佳实践合集：Subagents、Skills 与编排工作流的实战… | `HTML` | 70,669 | +160 |
| 4 | [mattpocock/skills](https://github.com/mattpocock/skills) | 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编… | `Shell` | 348,969 | +1,313 |
| 5 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直… | `Python` | 17,159 | +2,615 |
| 6 | [Zaneris/passenger](https://github.com/Zaneris/passenger) | 基于 Avalonia 的开源 C#/.NET 跨平台 IDE，内置回退调试、热重载、性能… | `C#` | 1,661 | +521 |
| 7 | [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) | 用7周从零搭建arXiv论文RAG研究助手的生产级实战课程 | `Python` | 10,685 | +170 |
| 8 | [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | 让 vLLM 无缝跑在华为昇腾 NPU 上的社区维护硬件插件 | `Python` | 3,292 | +6 |
| 9 | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | Trivy 是 Aqua 开源的统一安全扫描器，一份工具覆盖漏洞、配置错误、密钥与 SBO… | `Go` | 40,299 | +48 |
| 10 | [gofiber/fiber](https://github.com/gofiber/fiber) | 基于 Fasthttp 的 Go Web 框架，Express 风格 API 与极致性能兼… | `Go` | 40,461 | +27 |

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
