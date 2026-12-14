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

# 🔥 GitHub 每日 Trending · 2026-12-14

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [horizon-rust/horizon](https://github.com/horizon-rust/horizon) — ⭐ 12,404（今日 +131）

> 用 Rust 从零重写的 Minecraft 26.3 客户端与服务器，可直接玩原版存档和联机服务器。

Horizon 是把 Minecraft: Java Edition 26.3 用 Rust 从零重写的一体化项目：既能当客户端玩原版生存、创造、硬核，也自带服务端。它解决的是 Java 版启动慢、帧率低、内存占用高的问题——官方测试中，相比装了 Sodium、Lithium、FerriteCore、ImmediatelyFast 的 Java 版，启动快 3.5 倍、FPS 高 38%。你现有的存档可以直接打开，也能连原版服务器、局域网联机，或用邀请码把世界分享给朋友，还可以自己架服。注意：它不附带任何 Minecraft 文件，需要你自备正版 Java 版 26.3 并先启动一次，支持 Windows（x64/ARM64）、macOS 12+、Linux x86-64。

- ✨ 原版兼容：生存、创造、硬核模式与全部维度，地形、生物、村民、红石保持一致，现有存档原样打开
- ✨ 多人联机：可进入原版和 Horizon 服务器、局域网联机，或用邀请码邀请朋友，也支持自行托管服务器
- ✨ 模组与光影：自带模组系统，已有缩放、小地图等模组，支持光影包，并提供把 Java 模组移植到 Rust 的模组 API
- ✨ 性能提升：启动速度是装齐 Sodium 等优化模组的 Java 版的 3.5 倍，帧率高 38%，官方公布了多机benchmark
- ✨ 超越原版：视距最远 1024 区块、HDR、手柄支持、画质预设与动态光源
- ✨ 专用服务器：面向高性能、低内存占用和近乎瞬时启动设计的服务端软件，附服务器端基准测试
- 👥 适合谁：想更流畅地玩原版 Minecraft 的玩家、服主，以及想用 Rust 写模组的开发者。

`Rust` · Fork 2,437 · 🔗 [官网](https://playhorizon.dev)

### 2. [openai/skills](https://github.com/openai/skills) — ⭐ 29,695（今日 +99）

> Codex 官方 Agent Skills 目录仓库，现已废弃并迁移至 OpenAI Plugins 仓库

这是 Codex 官方的 Agent Skills 目录仓库，用于整理和分发可复用的技能包。所谓技能，就是文件夹形式的指令、脚本和资源；AI agent 可以发现这些技能，并用它们完成特定任务，从而实现“写一次、到处可用”。仓库按 .system（自动安装）、.curated（精选）和 .experimental（实验）三类组织技能，并借助 Codex 内置的 $skill-installer，按名称、文件夹或 GitHub 目录 URL 安装技能，重启 Codex 后生效。需要注意，该仓库已被标记为 deprecated，官方已把当前示例和技能提交指引移到了 OpenAI Plugins 仓库及 Build plugins 指南。

- ✨ 技能分为 .system、.curated、.experimental 三类目录，分级管理，便于使用与分发
- ✨ .system 目录下的技能会在最新版 Codex 中自动安装，无需手动操作
- ✨ 在 Codex 内通过 $skill-installer 按技能名安装精选技能，默认从 skills/.curated 读取
- ✨ 实验性技能可以指定文件夹名安装，也可以直接提供 GitHub 目录 URL 安装
- ✨ 技能采用“一个技能对应一个文件夹”的打包形式，包含指令、脚本与资源，可跨项目复用
- ✨ 每个技能目录自带 LICENSE.txt，可单独查看该技能自身的许可条款
- 👥 适合谁：原本面向使用 Codex 的团队和个人；现已废弃，建议改用 OpenAI Plugins 仓库

`Python` · Fork 2,154

### 3. [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) — ⭐ 79,707（今日 +500）

> 本地代理把 12 种编码 agent 接到 61 家模型供应商，每月可用 13 亿+ 免费 token

Free Claude Code（FCC）是一个独立开源项目：它在本地启动一个代理，把 Claude Code、Codex、Pi、OpenCode、Cline、Aider 等 12 种编码 agent，连接到包括免费、付费、订阅和本地模型在内的 61 家供应商，官方称每月可用 13 亿以上免费 token。安装脚本一条命令完成，启动后在 Admin UI 里添加 API key、从下拉框选模型、点 Apply，就能继续用你熟悉的终端、IDE 或桌面客户端写代码，无需改动原有工作流。

- ✨ 12 种 harness 与 61 家供应商可自由组合，在 Claude Code 里还能把 Fable、Opus、Sonnet、Haiku 分别路由到不同模型
- ✨ 保留原生的流式输出、工具调用和交错思考，路由后不牺牲使用体验
- ✨ 终端、桌面应用（Codex App、Claude Desktop、DeepSeek Desktop）、VS Code 与 JetBrains 插件、Discord 与 Telegram 手机端，以及浏览器原生 Code 会话皆可接入
- ✨ Discord 与 Telegram 支持语音消息，可选本地 Whisper 或 NVIDIA NIM 转写
- ✨ 借助 RTK 与 Headroom 最高降低 90% token 消耗
- ✨ 面向供应商故障的可靠性设计：自动重试、可配置限流与并发、模型与供应商自动降级、多 API key 自动切换
- 👥 适合谁：想低成本用编码 agent 的个人开发者，以及需要多模型冗余、手机或浏览器远程接入的团队

`Python` · Fork 12,383

### 4. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) — ⭐ 272,056（今日 +676）

> 自带学习闭环、能自我进化的 AI agent，可跑在云端，通过 Telegram 等随时对话。

Hermes Agent 是 Nous Research 打造的开源 AI agent，最大特点是有内置的「学习闭环」：完成复杂任务后自动总结出技能，使用中不断自我改进，主动提醒自己沉淀知识，还能检索自己过去的会话记录，并借助 Honcho 建立对你的长期理解。它不绑定在你的笔记本上——可以跑在 5 美元 VPS、GPU 集群或按需唤醒的 serverless 环境里，环境空闲时休眠、几乎不花钱，你则可以从 Telegram 等平台远程指挥它。模型不锁定，用 hermes model 一条命令就能在 Nous Portal、OpenRouter、OpenAI 或自建端点之间切换，无需改代码。

- ✨ 完整 TUI 终端界面：多行编辑、斜杠命令自动补全、会话历史、中断后重定向、流式工具输出
- ✨ 单一网关接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音转写与跨平台会话连续
- ✨ 闭环学习：自主创建技能并在使用中自我改进，FTS5 会话检索配 LLM 摘要实现跨会话记忆，Honcho 用户建模，兼容 agentskills.io 标准
- ✨ 内置 cron 定时任务，用自然语言定义日报、夜间备份、每周审计，结果可推送到任意平台
- ✨ 可派生隔离子 agent 并行处理任务，也可用 Python 脚本通过 RPC 调用工具，把多步流水线压缩成零上下文开销的一轮
- ✨ 六种终端后端（本地、Docker、SSH、Modal、Daytona、Vercel Sandbox）外加插件后端，Daytona 与 Modal 支持空闲休眠、按需唤醒；并提供批量轨迹生成与压缩，方便训练下一代工具调用模型
- 👥 适合谁：想让 AI agent 长期驻留云端、跨 IM 平台随时使唤，并看重记忆与自我进化能力的开发者。

`Python` · Fork 62,555 · 🔗 [官网](https://hermesagent.com)

### 5. [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent) — ⭐ 42,507（今日 +40）

> 用 C++/Qt 编写的开源 BitTorrent 客户端，主打快速、稳定，支持 Unicode。

qBittorrent 是一个用 C++ 和 Qt 编写的 BitTorrent 客户端，底层使用 Arvid Norberg 的 libtorrent（libtorrent-rasterbar）。它的目标是成为同类客户端的一个好替代：快速、稳定，完整支持 Unicode，并提供大量功能。免费开源的 DB-IP IP to Country Lite 数据库被用来解析 Peer 所在国家/地区。安装方式参见仓库的 INSTALL 文件，许可证参见 COPYING；官网、Wiki、论坛、Bug 追踪器和官方 IRC 频道都列在 README 中。

- ✨ 基于 libtorrent（libtorrent-rasterbar）内核，配合 C++/Qt 构建跨平台客户端界面
- ✨ 强调速度与稳定性，定位为其他 BitTorrent 客户端的开源替代品
- ✨ 完整的 Unicode 支持，中文等非拉丁字符的文件名与路径可正常处理
- ✨ 通过 DB-IP 的 IP to Country Lite 数据库解析 Peer 的国家/地区信息
- ✨ 自 v3.3.4 起所有源码包与二进制文件均提供 PGP 签名，可核对密钥指纹
- ✨ 配套官网、Wiki、论坛、Bug 追踪系统与官方 IRC 频道，便于排错和反馈
- 👥 适合谁：想要一款开源、稳定、支持中文的 BitTorrent 客户端的普通用户与进阶玩家。

`C++` · Fork 5,105 · 🔗 [官网](https://www.qbittorrent.org)

### 6. [openai/openai-cookbook](https://github.com/openai/openai-cookbook) — ⭐ 77,971（今日 +70）

> OpenAI 官方 API 示例与任务指南合集，用 Notebook 讲清常见用法。

这是 OpenAI 官方维护的示例代码与指南仓库，围绕 OpenAI API 解决各类常见任务。内容以 Jupyter Notebook 呈现，绝大多数示例使用 Python 编写，但其中的思路同样可以迁移到其他语言。使用前需要一个 OpenAI 账号和 API Key：把密钥写入环境变量 OPENAI_API_KEY，或在仓库根目录创建 .env 文件，多数 IDE（如 VS Code）会自动读取。除了阅读仓库，你也可以直接访问 cookbook.openai.com 按主题浏览，官方还整理了网上其他实用工具、指南和课程资源。

- ✨ 覆盖 OpenAI API 常见任务的示例代码与实操指南
- ✨ 以 Jupyter Notebook 组织，可直接运行、修改和复用
- ✨ 示例以 Python 为主，但概念可迁移到任意语言
- ✨ API Key 配置说明清晰，支持环境变量与 .env 文件两种方式
- ✨ 提供 cookbook.openai.com 站点，便于按主题在线导航
- ✨ 附带官方整理的相关工具、指南与课程资源链接
- 👥 适合谁：适合正在接入 OpenAI API 的开发者、AI 应用工程师及需要快速上手的团队。

`Jupyter Notebook` · Fork 13,175 · 🔗 [官网](https://cookbook.openai.com)

### 7. [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) — ⭐ 157,548（今日 +165）

> 把 Android 设备画面和声音投到电脑，并用键鼠直接控制的开源工具

scrcpy 是 Genymobile 开源的 Android 投屏与控制工具，通过 USB 或 TCP/IP 把手机画面、声音镜像到 Linux、Windows 或 macOS 电脑上，并允许用电脑键盘鼠标操作。它不需要 root 权限，也不用在手机上安装任何 App，启动到看到第一帧约 1 秒，延迟约 35~70ms，只显示设备屏幕本身。使用时先开启 USB 调试，再用命令行参数调整画质、码率、音频、虚拟显示或录制等，比如 scrcpy -m1024 降低分辨率来提升流畅度。

- ✨ USB 或 TCP/IP 无线镜像视频与音频，支持 Android 11+ 音频转发
- ✨ 低延迟、低开销：30~120fps，延迟约 35~70ms，启动显示首帧约 1 秒
- ✨ 支持双向复制粘贴，可用桌面键盘鼠标或模拟物理 HID 键鼠操控设备
- ✨ 支持录屏录制、虚拟显示器（可在新显示器里只启动某个 App）
- ✨ 摄像头镜像（Android 12+）与 Linux 下 V4L2 网络摄像头输出
- ✨ OTG 模式、游戏手柄支持，以及关闭设备屏幕后继续镜像
- 👥 适合谁：需要在大屏或电脑上调试、演示、操控 Android 设备的开发者与测试人员，以及想把手机或摄像头当电脑外设用的用户

`C` · Fork 14,442

### 8. [koala73/worldmonitor](https://github.com/koala73/worldmonitor) — ⭐ 94,665（今日 +852）

> 开源实时全球情报仪表盘，聚合地缘政治、冲突、航运、市场与国别风险。

World Monitor 是一个开源的实时全球情报平台，把 AI 驱动的新闻聚合、地缘政治监控和基础设施追踪整合进同一个态势感知界面，帮你在信息过载时快速看清世界上正在发生什么。它以多种形态交付：直接打开 worldmonitor.app 网页版（另有 tech、finance、commodity、energy、happy 等主题变体），下载 Windows/macOS/Linux 桌面客户端，或在终端里跑 npx worldmonitor 看实时面板；同时也提供 REST API 与 MCP server，方便把情报数据接入自己的应用或 AI 工作流。开发者可以用 npm、pip、gem、go get 安装对应语言的 SDK，把全球事件与风险数据当成结构化数据源来用。

- ✨ 实时全球情报仪表盘，统一呈现新闻、地缘政治与基础设施动态
- ✨ AI 驱动的新闻聚合，从海量信源中提炼关键事件
- ✨ 地缘政治与冲突监控，跟踪热点地区局势变化
- ✨ 航运咽喉要道（chokepoints）追踪，关注全球物流关键节点
- ✨ 金融市场与大宗商品行情监控，含 finance、commodity、energy 等主题变体
- ✨ 国别风险评估，按国家维度查看风险状况
- 👥 适合谁：关注地缘政治与全球市场的分析师、研究人员、交易员，以及需要把实时全球情报接入自有系统或 AI 工作流的开发者。

`TypeScript` · Fork 15,017 · 🔗 [官网](https://www.worldmonitor.app)

### 9. [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) — ⭐ 65,441（今日 +366）

> 聚合 87 家免费 LLM 的额度，统一到一个 OpenAI 兼容 /v1 接口。

FreeLLMAPI 解决的是「免费额度很多，但用起来很麻烦」的问题：各家 AI 实验室每月送几百万 token，单独看都像玩具，87 家叠加起来约等于每月 101 亿 token 的可用推理能力，但要接 87 个 SDK、盯 87 份限流规则，在 87 个地方处理失败。它把这些免费层连同你自定义的 OpenAI 兼容 chat / embedding / image / audio 端点，收拢到一个 /v1 接口后面。任何 OpenAI 客户端只要把 base URL 指向它就能用：路由器为每次请求挑当前最合适的模型，某个 provider 被限流就自动切到下一个，并按每个 key 记录用量，确保不越过任何一家免费层的上限。API key 加密存储。支持 macOS / Windows 桌面端、Docker 自托管和移动端，模型目录通过签名 feed 自动更新，无需 git pull。

- ✨ 一个 OpenAI 兼容的 /v1 端点，聚合 87 家免费提供商、736 个模型家族 / 1,313 个免费端点
- ✨ 智能路由：按请求挑选当前最佳可用模型，而非固定绑定某一家
- ✨ 自动故障转移：某个 provider 触发限流或失败时，自动切换到下一个
- ✨ 按 key 追踪用量，让你始终卡在各家免费层的配额之内
- ✨ 所有 provider 密钥加密存储
- ✨ 除内置免费层外，还能接入任意自定义的 OpenAI 兼容 chat、embedding、image、audio 端点
- 👥 适合谁：想低成本做实验、跑原型或个人项目的开发者，以及习惯用 OpenAI 兼容客户端和编码 agent 的人。

`TypeScript` · Fork 9,809 · 🔗 [官网](https://freellmapi.co)

### 10. [paperclipai/paperclip](https://github.com/paperclipai/paperclip) — ⭐ 121,816（今日 +352）

> 开源 AI Agent 团队管理应用：像经营公司一样编排、授权并追踪多个智能体。

Paperclip 是一个 Node.js 服务端 + React 界面的开源项目，把多个 AI Agent 组织成一支可运营的团队：你定义业务目标（比如“做出第一的笔记应用做到 100 万美元 MRR”），再“雇佣”CEO、CTO、工程师、设计师、市场等角色，每个角色可使用任意模型及其 harness。它表面上像任务管理器，底层提供组织架构、预算、治理、目标对齐和 Agent 协同。你审核策略、设定预算、点击运行，然后在同一个仪表板里查看任务、技能、权限、历史与成本。

- ✨ 目标驱动的编排：定义业务目标后自动拆解并分派给团队中的各 Agent
- ✨ 多 Agent 阵容：可接入 OpenClaw、Claude Code、Codex、Cursor、Gemini CLI、OpenCode、Pi、Hermes、Grok Build、Kimi Code 等，支持自定义进程、HTTP 端点与外部适配器包
- ✨ 组织架构与治理：包含角色层级、权限管理、策略审批与目标对齐
- ✨ 预算与成本追踪：为团队与 Agent 设置预算，在仪表板中监控花费与工作进展
- ✨ 统一的任务、技能与历史记录：一个地方查看所有 Agent 的任务状态、能力与完整执行历史
- ✨ 按 Agent 选择模型与 harness，可混合不同供应商
- 👥 适合谁：想用多个 AI Agent 自主运营业务的团队与个人开发者，尤其是同时协调多种编码或通用 Agent 的人。

`TypeScript` · Fork 20,352 · 🔗 [官网](https://paperclip.ing)


## 🚀 Show HN 今日新品

[A logic puzzle game where you guide lasers with mirrors and portals](https://news.ycombinator.com/item?id=50854572) · ⬆️ 145 · 💬 90

> Show HN 上一款逻辑解谜游戏：用镜子和传送门引导激光，获145分、90条评论。

[Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://news.ycombinator.com/item?id=50868134) · ⬆️ 131 · 💬 50

> 开发者通过直接向传感器 I²C 总线写入数据，修复宜家被锁定的空气监测仪。


## 🧡 Product Hunt 今日榜

[Monid: Free Social API](https://www.producthunt.com/products/monid) · Product Hunt

> Monid 推出免费社交 API，可免费抓取 TikTok、YouTube 和 Reddit 数据。

[Enio](https://www.producthunt.com/products/enio) · Product Hunt

> Enio 是一款能在你电脑上直接执行操作的本地 AI 智能体。

[Workout Notes: Gym Tracker Log](https://www.producthunt.com/products/workout-notes-gym-tracker-log) · Product Hunt

> Workout Notes: Gym Tracker Log：便捷的健身训练记录工具，还能用语音引导你完成整套训练流程。

[Searchlight](https://www.producthunt.com/products/searchlight-3) · Product Hunt

> Searchlight：一个能搜索 Mac 应用、文件，以及 Codex 和 Claude 对话记录的工具。

[PixVerse V7](https://www.producthunt.com/products/pixverse) · Product Hunt

> PixVerse V7：面向快速精准生产的旗舰级AI视频模型


## 🇨🇳 中文独立开发 · V2EX 分享创造

[独立开发了「多邻国式」声乐练习 App VocalSpark，征集 20 位朋友过 Google Play 14 天封测（送终身会员）](https://www.v2ex.com/t/1264683) · 💬 0 回复

> 独立开发了「多邻国式」声乐练习 App VocalSpark，征集 20 位朋友过 Google Play 14 天封测…

[做了个免费的预测小孩长相的网站](https://www.v2ex.com/t/1264678) · 💬 0 回复

> 独立开发者分享了一个免费网站，可用来预测小孩未来的长相，帖子发布在 V2EX 的分享创造节点上。

[一个蜜蜂主题的番茄钟，iOS / Android / macOS / Windows / Linux 都有原生版](https://www.v2ex.com/t/1264676) · 💬 1 回复

> 独立开发者发布蜜蜂主题番茄钟，提供 iOS、Android、macOS、Windows、Linux 五个平台原生版本。

[做了一个面向海外的免费 AI 12 季个人色彩分析工具，本地实时虚拟试色，求 V 友挑刺](https://www.v2ex.com/t/1264671) · 💬 0 回复

> 独立开发者推出面向海外的免费 AI 12 季个人色彩分析工具，支持本地实时虚拟试色，向 V 友求挑刺。

[做了个 Watchtower 的轻量级替代](https://www.v2ex.com/t/1264670) · 💬 0 回复

> 中文独立开发者在 V2EX 分享自制的 Watchtower 轻量级替代品。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | 用 Rust 从零重写的 Minecraft 26.3 客户端与服务器，可直接玩原版存档和… | `Rust` | 12,404 | +131 |
| 2 | [openai/skills](https://github.com/openai/skills) | Codex 官方 Agent Skills 目录仓库，现已废弃并迁移至 OpenAI Pl… | `Python` | 29,695 | +99 |
| 3 | [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | 本地代理把 12 种编码 agent 接到 61 家模型供应商，每月可用 13 亿+ 免费… | `Python` | 79,707 | +500 |
| 4 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 自带学习闭环、能自我进化的 AI agent，可跑在云端，通过 Telegram 等随时对… | `Python` | 272,056 | +676 |
| 5 | [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent) | 用 C++/Qt 编写的开源 BitTorrent 客户端，主打快速、稳定，支持 Unic… | `C++` | 42,507 | +40 |
| 6 | [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | OpenAI 官方 API 示例与任务指南合集，用 Notebook 讲清常见用法。 | `Jupyter Notebook` | 77,971 | +70 |
| 7 | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 把 Android 设备画面和声音投到电脑，并用键鼠直接控制的开源工具 | `C` | 157,548 | +165 |
| 8 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 开源实时全球情报仪表盘，聚合地缘政治、冲突、航运、市场与国别风险。 | `TypeScript` | 94,665 | +852 |
| 9 | [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | 聚合 87 家免费 LLM 的额度，统一到一个 OpenAI 兼容 /v1 接口。 | `TypeScript` | 65,441 | +366 |
| 10 | [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 开源 AI Agent 团队管理应用：像经营公司一样编排、授权并追踪多个智能体。 | `TypeScript` | 121,816 | +352 |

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
