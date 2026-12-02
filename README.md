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

# 🔥 GitHub 每日 Trending · 2026-12-03

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — ⭐ 79,510（今日 +691）

> 由 AI agent 驱动的跨平台搜索技能，汇总 Reddit、X、YouTube、HN 与 Polymarket 上的真实声音。

last30days 是一个可装进 Claude Code、Cursor、Copilot、Gemini CLI 等 50 多个 Agent Skills 宿主的搜索技能。它解决的核心问题是：Google 只聚合编辑和 SEO 内容，而 Reddit 评论、X 帖子、YouTube 逐字稿、TikTok 互动、Polymarket 赔率分散在各自的围墙花园里，没有哪个 AI 原生能同时搜到。你只需带上自己的 API key 或浏览器会话，用一句 /last30days <主题或人名> 就能并行检索十几个平台，按点赞、投票和真金白银的赔率打分，再由 agent 裁判合成一份有据可查的简报。零配置即可用 Reddit、HN、Polymarket、GitHub，跑一次向导 30 秒解锁其余源。

- ✨ 一条命令 /last30days <主题> 并行检索 Reddit、X、YouTube、TikTok、Instagram Reels、Hacker News、Polymarket、GitHub、Digg 等多个平台
- ✨ 按各平台真实互动信号（upvote、likes、播放量、Polymarket 资金赔率）排序打分，而不是按编辑推荐
- ✨ 对搜索对象做人物尽调：近期推文、播客逐字稿、PR 合并速度、高星仓库与发布说明
- ✨ YouTube 长视频逐字稿全文检索，提炼出最值得引用的几句话
- ✨ Polymarket 市场赔率自动附在相关事件下方，并标注赔率变动幅度
- ✨ 零配置开箱可用 Reddit、HN、Polymarket、GitHub、专利申请与招聘页面，向导 30 秒解锁 X、YouTube、TikTok、arXiv、Techmeme
- 👥 适合谁：需要快速摸清某个话题或某个人近 30 天真实动态的开发者、创业者、销售与投资人。

`Python` · Fork 7,252

### 2. [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) — ⭐ 23,466（今日 +771）

> 一个跨四大平台、通吃几乎所有下载协议的多合一开源下载器，专治网络差和资源分散。

Ghost-Downloader-3 是一个用 Python 编写、基于 Qt 的跨平台下载器，目标是把日常可能用到的下载场景全部收进一个应用里。它起源于帮一位 Bilibili 创作者管理资源的个人项目，如今已支持 Windows、macOS、Linux、Android 四个平台。它解决的问题很直接：以前下 HTTP 资源用一个工具、下 BT 用另一个、下视频又要装扩展或第三方软件，而它对 HTTP、Magnet/BT、FTP、M3U8、MPEG-DASH、eD2k 全都原生支持，还能直接解析 YouTube、Bilibili 的视频（可选清晰度、字幕、播放列表与多 P），并对 GitHub、HuggingFace 做镜像加速。除了图形界面，它还提供 ghd 命令行工具和兼容 aria2 的 RPC API，方便脚本化与第三方集成。

- ✨ 多协议统一支持：HTTP、Magnet/BT、FTP、M3U8、MPEG-DASH、eD2k 一个应用全搞定
- ✨ 智能分块下载且无需文件合并，自动检测带宽，在弱网环境下依然能保持速度
- ✨ 内置真实浏览器 TLS 指纹，降低被反爬机制拦截的概率
- ✨ 视频站点深度解析：YouTube、Bilibili 可选清晰度与字幕，支持播放列表和多 P 剧集
- ✨ 浏览器扩展可嗅探页面所有媒体资源，一键接管下载并沿用登录状态，无需复制链接
- ✨ 跨平台原生体验，Android 端支持直播 M3U8 录制与后台持续下载
- 👥 适合谁：需要频繁下载各类资源的普通用户、追剧与收藏视频的内容爱好者，以及希望用 CLI/RPC 做自动化的开发者。

`Python` · Fork 1,650 · 🔗 [官网](https://gd.xychr.com/)

### 3. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) — ⭐ 20,934（今日 +793）

> 把播客、访谈、课程等长视频一键剪成适配全平台短视频的开源桌面工具。

AutoClip 是一款开源的 AI 视频剪辑桌面工具，解决的正是「长视频剪成短视频」这件费力的事：播客、访谈、课程动辄一两个小时，人工挑高光、卡字幕、套画幅、写文案，一条成片能耗掉大半天。它的用法很简单——贴一个视频链接，选好要发的平台，剩下的交给它：自动挑出值得剪的片段，配上分页字幕、封面和发布文案，直接出片。剪辑与渲染都在你自己的电脑上完成，软件本身免费，只有调用云端模型时按量计费。对自动结果不满意，还能进编辑器手动调整。

- ✨ 贴链接一键出片：给一个 YouTube、B 站等长视频地址，自动挑片段、剪辑、配字幕，直接输出可发布的短视频
- ✨ 多平台画幅与排版：竖版访谈式、满屏播客式适配抖音、小红书、TikTok、Reels、YouTube Shorts，横版保留原画幅给 B 站与 YouTube
- ✨ 视频、字幕、封面、发布文案一起生成，字幕支持中文、英文等多语言
- ✨ 本地剪辑与渲染：素材和成片都在自己电脑上处理，MIT 开源，软件免费，云端模型按量计费
- ✨ 内置编辑器：自动结果需要微调时手动改，字幕分页、人物取景都能调
- ✨ 桌面端之外还有 CLI 与 MCP，可脚本化跑长视频队列，也能接进支持 MCP 的 AI 客户端
- 👥 适合谁：做播客、访谈、课程的内容创作者，需要批量做短视频分发的运营与自媒体团队，以及想把剪辑流程脚本化的开发者。

`Python` · Fork 2,930 · 🔗 [官网](https://zhouxiaoka.github.io/autoclip_intro/)

### 4. [affaan-m/ECC](https://github.com/affaan-m/ECC) — ⭐ 315,256（今日 +839）

> 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。

ECC 是一套面向 AI 编码代理的 harness 优化系统。它要解决的是：代理虽然能用，但每次都得重写提示、丢掉上下文、缺少安全边界。ECC 把技能（Skills）、直觉（Instincts）、记忆（Memory）、安全（Security）和“先调研后开发”的流程做成一层可安装的能力，并同时适配 Claude Code、Codex、Opencode、Cursor 等多种 harness。用法很轻：在 Claude Code 里跑引导式安装，或用原生插件命令装同一个 ecc@ecc 插件（两者别叠加）；另外还有 npm 包 ecc-universal、ecc-agentshield 和面向私有仓库的 GitHub App。项目为 MIT 许可，仓库本身永久免费。

- ✨ Skills 技能层：把常用工作流封装成代理可直接调用的技能，不用每次从零写提示
- ✨ Instincts 直觉机制：让代理在合适场景自动触发既定行为，减少人工干预
- ✨ Memory 记忆能力：在会话之间保留项目上下文，避免反复交代背景
- ✨ Security 安全防护：通过 ecc-agentshield 为代理行为加一层安全检查
- ✨ Research-first 开发流程：强调先调研、再动手的代理工作方式
- ✨ 跨 harness 适配：同一套能力覆盖 Claude Code、Codex、Opencode、Cursor 等，并支持插件、npm 包与 GitHub App 多种安装方式
- 👥 适合谁：使用 Claude Code、Cursor 等 AI 编码代理的个人开发者与团队。

`JavaScript` · Fork 46,207 · 🔗 [官网](https://ecc.tools)

### 5. [p-e-w/heretic](https://github.com/p-e-w/heretic) — ⭐ 45,067（今日 +482）

> 无需训练即可改造本地大模型，去掉拒答、减少废话和谄媚。

Heretic 是一个让普通开发者在自己的显卡上直接改造语言模型的工具。过去这类修改（例如去除审查）通常只有算力充足的大公司才能做，而 Heretic 不做昂贵的训练，而是利用一组数学方法，根据对比示例提示和对应的评分器来引导模型行为。安装后执行一条命令（如 heretic Qwen/Qwen3-4B-Instruct-2507）即可运行，默认行为是去除模型的拒绝回答倾向；在 RTX 3090 上处理 Qwen3-4B 大约需要 30-40 分钟，完成后可以选择保存模型、上传到 Hugging Face、直接对话测试或运行基准评测。

- ✨ 去除审查、抑制拒答（默认行为）
- ✨ 通过配置文件切换目标：减少废话、减少幽默、降低谄媚、调整情绪倾向
- ✨ 支持通过插件自定义 scorer，控制优化目标
- ✨ 支持多数稠密模型、多种 MoE 架构、多模态与混合模型
- ✨ 支持 bitsandbytes 4-bit 动态量化，降低显存占用
- ✨ 运行前自动测试硬件以确定最优批大小，完成后可保存、上传、对话测试或跑基准
- 👥 适合谁：想在本地改造开源大模型行为、但缺乏大规模训练算力的开发者与爱好者。

`Python` · Fork 8,061 · 🔗 [官网](https://heretic-project.org)

### 6. [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) — ⭐ 132,783（今日 +291）

> 用 Rust 编写的开源远程桌面，可自托管，是 TeamViewer 的开源替代品

RustDesk 是一个用 Rust 编写的开源远程桌面应用，定位是 TeamViewer 的自托管替代品。它开箱即用、无需配置，安装后即可建立远程连接；同时把数据的控制权完全交给你：你可以使用官方提供的 rendezvous/relay 服务器，也可以按官方文档自建服务器，甚至参照 rustdesk-server-demo 写一个自己的中继服务。官方提供 Windows、macOS、Linux 的安装包与 nightly 构建，Android 可从 F-Droid 获取，Linux 上还有 Flathub 版本；如需进阶功能可选 RustDesk Server Pro。

- ✨ 开箱即用的远程桌面连接，安装后无需额外配置即可使用
- ✨ 支持自建 rendezvous/relay 服务器，数据完全由自己掌控
- ✨ 可选用官方公共服务器，或基于 server-demo 自行实现中继服务端
- ✨ 跨平台：Windows、macOS、Linux 桌面端，Android 可通过 F-Droid 安装，Linux 另有 Flathub 版本
- ✨ 提供正式 release 与 nightly 构建，可直接下载二进制文件
- ✨ 界面与文档支持数十种语言的社区翻译，含中文、日语、法语、德语、西班牙语等
- 👥 适合谁：注重数据隐私、希望自托管远程桌面来替代 TeamViewer 的个人用户、IT 运维与企业团队

`Rust` · Fork 21,602 · 🔗 [官网](https://rustdesk.com)

### 7. [anomalyco/opencode](https://github.com/anomalyco/opencode) — ⭐ 230,676（今日 +237）

> 开源 AI 编码智能体，在终端里直接帮你写代码、查代码、跑命令。

OpenCode 是一个开源的 AI 编码智能体，官方定位就是「The open source coding agent」。它把 AI 助手放进你的终端：既能直接改代码、跑 bash 命令干开发活，也能切成只读模式，先摸清陌生代码库再动手。安装很轻，一条 curl 脚本或 npm、brew、pacman、mise、nix 都能装好，另外还提供处于 Beta 阶段的桌面应用（macOS、Windows、Linux）。想深入了解配置可以看官方文档，社区在 Discord 和 X 上。

- ✨ 终端 UI（TUI）形式的编码智能体，直接在命令行里工作
- ✨ 内置 build 与 plan 两个 agent，用 Tab 键随时切换
- ✨ plan 为只读模式：默认拒绝文件编辑，执行 bash 前先征求许可，适合探索陌生代码库
- ✨ general 子代理用于复杂搜索和多步任务，可在消息中用 @general 调用
- ✨ 安装方式覆盖 curl 脚本、npm/bun/pnpm/yarn、Homebrew、Arch 的 pacman 与 AUR、mise、Nix
- ✨ 提供 Beta 桌面应用，支持 macOS（Apple Silicon/Intel）、Windows 和 Linux 的 deb/rpm/AppImage
- 👥 适合谁：适合习惯在终端工作的开发者，尤其是需要 AI 辅助读代码、改代码、执行命令的人。

`TypeScript` · Fork 31,506 · 🔗 [官网](https://opencode.ai)

### 8. [earendil-works/pi](https://github.com/earendil-works/pi) — ⭐ 125,289（今日 +215）

> 一个极简、可扩展的 TypeScript AI agent 工具箱，覆盖统一 LLM API、agent 运行时、TUI 和编码 CLI。

Pi 是一套可改造的 agent harness：它把多供应商 LLM 调用、agent 循环与状态管理、终端界面、编码 agent CLI 打包成一个 monorepo，你可以按自己的流程定制它，而不是迁就它的默认工作方式。它不自带 sub-agent、plan mode 这类功能，而是通过 extensions、skills、prompt 模板和主题来扩展，并能打成 Pi packages 经 npm 或 git 分享。使用上，用安装脚本或 npm 装上 CLI，在项目目录执行 pi，/login 接入供应商后即可派活；同时支持交互模式、print/JSON 自动化、RPC 控制和 TypeScript SDK 嵌入。

- ✨ 统一多供应商 LLM API，覆盖 OpenAI、Anthropic、Google 等
- ✨ 带工具调用与状态管理的 agent 运行时
- ✨ 差分渲染的终端 UI 库与交互式编码 agent CLI
- ✨ 通过 extensions、skills、prompt 模板、themes 定制，并可打包成 Pi packages 分享
- ✨ 多种使用形态：交互式、print/JSON 模式、RPC、TypeScript SDK
- ✨ 提供容器化/沙箱方案（Gondolin 微虚拟机、Docker、OpenShell）补足权限边界
- 👥 适合谁：想把 AI 编码 agent 改造成自己工作流的开发者、需要嵌入 agent 能力的工具作者与团队。

`TypeScript` · Fork 16,223

### 9. [microsoft/markitdown](https://github.com/microsoft/markitdown) — ⭐ 199,502（今日 +202）

> 微软出品的轻量 Python 工具，把各类文档转成适合 LLM 处理的 Markdown。

MarkItDown 是一个轻量级 Python 工具，用来把 PDF、Office 文档、图片、音频、HTML 等多种格式转换成 Markdown。它和 textract 定位相似，但重点是保留标题、列表、表格、链接等文档结构，方便喂给 LLM 和文本分析流水线。可以用命令行直接转换（markitdown file.pdf > out.md，支持 -o 和管道输入），也可以作为库调用。它更偏向给分析工具消费，而不是追求人类阅读级的高保真排版。

- ✨ 支持 PDF、Word、PowerPoint、Excel、EPub、HTML、CSV/JSON/XML、ZIP 等多种输入格式
- ✨ 保留标题、列表、表格、链接等关键文档结构，而不是退化为纯文本
- ✨ 图片可提取 EXIF 元数据并做描述，音频可提取元数据并转写（依赖托管服务）
- ✨ 支持 YouTube URL 转录和 Outlook 邮件转换
- ✨ 可选依赖按格式拆分安装（如 [pdf, docx, pptx]），也可用 [all] 一次装齐
- ✨ 支持第三方插件，默认关闭，需用 --list-plugins / --use-plugins 管理，官方还提供 markitdown-ocr 插件为 PDF、DOCX、PPTX、XLSX 中的内嵌图片补充 OCR
- 👥 适合谁：需要给 LLM 或文本分析流水线批量准备文档数据的 Python 开发者、数据工程师和 AI 应用团队。

`Python` · Fork 15,182

### 10. [github/spec-kit](https://github.com/github/spec-kit) — ⭐ 153,501（今日 +189）

> 为 AI 编程代理提供结构化流程、可复用模板与可记录产出的开源工具包

Spec Kit 是 GitHub 开源的一套工具包，用来给 AI 编码代理补上“流程”这一环：它不再只靠一句提示词就动手写代码，而是按规范推进、留下可追溯的产物。核心是 SDD（规范驱动开发），把一份规范贯穿到规划、实现和收敛阶段；另有修 bug 和评估想法两个扩展流程，也可以只用它的基础能力自行组装流程。安装 specify-cli 后用 specify init 建项目，在项目目录里启动你的编码代理即可开始。

- ✨ 规范驱动开发（SDD）：从一份规范出发，贯穿规划、实现到收敛，产出可追溯
- ✨ Bug 修复流程：定位并评估成因、限定修复范围、记录验证结果
- ✨ 想法评估流程：用证据支撑给出继续投入、先澄清或止损的判断
- ✨ 多代理集成：连接并随时切换不同的 AI 编码代理
- ✨ 扩展机制：新增命令、质量门禁或完整流程，并可挂接到代理生命周期事件与命令前后钩子
- ✨ 预设与项目级覆盖：改造模板、命令、术语和方法论，满足组织或合规要求
- 👥 适合谁：使用 AI 编码代理、希望用规范与流程约束开发过程的个人开发者和团队

`Python` · Fork 13,792 · 🔗 [官网](https://github.github.com/spec-kit/)


## 🚀 Show HN 今日新品

[I made a tiny live replica of SFO](https://news.ycombinator.com/item?id=50681616) · ⬆️ 628 · 💬 186

> 我制作了一个 SFO 机场的微型实时复刻版，在 Hacker News 上获 442 分、128 条评论。

[A GUI for polishing the text your coding agent writes](https://news.ycombinator.com/item?id=50713581) · ⬆️ 225 · 💬 100

> Show HN 新品：一款图形界面工具，

[Learn Japanese kanji by understanding their parts](https://news.ycombinator.com/item?id=50690132) · ⬆️ 184 · 💬 76

> Show HN 新工具教你通过理解部件构成来学习日语汉字，已获184分、76条评论。


## 🧡 Product Hunt 今日榜

[Keynod](https://www.producthunt.com/products/keynod) · Product Hunt

> Keynod 让 AI 智能体调用你的 API 密钥，却始终无法查看密钥本身。

[Wellows 2.0](https://www.producthunt.com/products/wellows-3) · Product Hunt

> Wellows 2.0 上线，助你在 ChatGPT 和 Google AI 中被引用并保持引用。

[Atelier by Drippy](https://www.producthunt.com/products/drippy-beta) · Product Hunt

> Drippy 发布 Atelier，一款面向现代街头潮牌的 AI 驱动 3D 创意工作室。

[Localhero.ai](https://www.producthunt.com/products/localhero-ai) · Product Hunt

> Localhero.ai 今日发布，可帮助开发者快速让应用支持多语言。

[HobCrew](https://www.producthunt.com/products/hobcrew) · Product Hunt

> HobCrew 在 Product Hunt 发布，提供现成 AI 团队，帮你处理日常事务。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[\[送码\] CityMaker 2048 - 把 2048 的数字换成建筑：从胡同小屋一路合到中国尊（送 20 个兑换码）](https://www.v2ex.com/t/1261739) · 💬 5 回复

> [送码] CityMaker 2048 - 把 2048 的数字换成建筑：从胡同小屋一路合到中国尊（送 20 个兑换码）

[用 AI 做了个画兵打架的网页小游戏：涂鸦战场，邀请大家试玩](https://www.v2ex.com/t/1261737) · 💬 0 回复

> 独立开发者用 AI 制作了一款涂鸦风格网页小游戏「涂鸦战场」，玩家可画兵打架，现邀请大家试玩。

[我做了个给墨水屏换壁纸的站：EinkFace](https://www.v2ex.com/t/1261736) · 💬 0 回复

> 独立开发者做了个墨水屏换壁纸的网站 EinkFace。

[把之前很素的 iOS 小组件重写了 3 套样式，分享下我的小工具「上次」2.2](https://www.v2ex.com/t/1261734) · 💬 5 回复

> 独立开发者将 iOS 小工具「上次」2.2 的小组件重写为三套新样式，并分享更新。

[\[开源\] cospan: 让 Codex、Claude Code 与 AGY 互相协作](https://www.v2ex.com/t/1261728) · 💬 0 回复

> 开源工具 cospan 让 Codex、Claude Code 与 AGY 三个 AI 编程工具实现互相协作。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 由 AI agent 驱动的跨平台搜索技能，汇总 Reddit、X、YouTube、HN … | `Python` | 79,510 | +691 |
| 2 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | 一个跨四大平台、通吃几乎所有下载协议的多合一开源下载器，专治网络差和资源分散。 | `Python` | 23,466 | +771 |
| 3 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 把播客、访谈、课程等长视频一键剪成适配全平台短视频的开源桌面工具。 | `Python` | 20,934 | +793 |
| 4 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。 | `JavaScript` | 315,256 | +839 |
| 5 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | 无需训练即可改造本地大模型，去掉拒答、减少废话和谄媚。 | `Python` | 45,067 | +482 |
| 6 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 用 Rust 编写的开源远程桌面，可自托管，是 TeamViewer 的开源替代品 | `Rust` | 132,783 | +291 |
| 7 | [anomalyco/opencode](https://github.com/anomalyco/opencode) | 开源 AI 编码智能体，在终端里直接帮你写代码、查代码、跑命令。 | `TypeScript` | 230,676 | +237 |
| 8 | [earendil-works/pi](https://github.com/earendil-works/pi) | 一个极简、可扩展的 TypeScript AI agent 工具箱，覆盖统一 LLM AP… | `TypeScript` | 125,289 | +215 |
| 9 | [microsoft/markitdown](https://github.com/microsoft/markitdown) | 微软出品的轻量 Python 工具，把各类文档转成适合 LLM 处理的 Markdown。 | `Python` | 199,502 | +202 |
| 10 | [github/spec-kit](https://github.com/github/spec-kit) | 为 AI 编程代理提供结构化流程、可复用模板与可记录产出的开源工具包 | `Python` | 153,501 | +189 |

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
