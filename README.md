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

# 🔥 GitHub 每日 Trending · 2026-12-18

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — ⭐ 6,144（今日 +265）

> 为 Gemini API 与 SDK 提供的 Agent Skills 合集，补齐编码助手对最新 API 的知识空白。

大模型知识固定在训练时刻，而 Gemini API、SDK 和最佳实践迭代很快，模型常写出过时或错误的调用方式。这个仓库用轻量级的 Skills 机制给编码助手注入上下文，覆盖 Gemini API 开发、CLI 调用、RAG、实时音视频、视频生成和 Genie 世界模拟等场景。安装后再让 AI 助手写 Gemini 相关代码，正确率明显提升：官方评测中 Gemini 3 Flash 达到 87%，Gemini 3.1 Pro 达到 96%。支持 Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codex 等多种助手和包管理器。

- ✨ gemini-api-dev：覆盖文本生成、多轮对话、流式输出、函数调用、结构化输出、图像/音乐生成、TTS、Deep Research 等，含 Python 与 TypeScript SDK
- ✨ gemini-api-cli：在 shell 中调用 Gemini API，支持 image/tts/music/video 生成、文件与 YouTube 分析、转录，以及 --jq/--body 脚本化
- ✨ gemini-embeddings-rag：用 gemini-embedding 系列构建 RAG，包含检索设计、向量库、File Search 存储、元数据过滤与引用
- ✨ gemini-live-api-dev：开发实时双向音视频流应用，涉及 WebRTC/WebSocket、临时鉴权 token、VAD、后台推理、断线重连、实时翻译与转录
- ✨ gemini-omni-flash-api：专注 Gemini Omni 1.2 Flash 的视频生成与编辑，支持首尾帧过渡和视频延长（每轮 3–10 秒，最长 30 秒）
- ✨ genie-4-live-world：用 Genie 4 构建实时交互式 3D/视频世界生成与模拟，支持 world_setup、键盘 user_action 控制与会话中提示词引导
- 👥 适合谁：使用 Gemini API 开发应用的工程师，以及想让编码助手稳定产出正确 SDK 代码的团队。

`Python` · Fork 652 · 🔗 [官网](https://ai.google.dev/gemini-api/docs)

### 2. [morluto/rea](https://github.com/morluto/rea) — ⭐ 503,157（今日 +1,215）

> 把逆向工程工具接进 AI 编程助手，让 Agent 拆解 App、游戏与网站的功能实现。

REA 是一套开源的逆向工程工具集，通过本地 MCP 方式接入你的编程 Agent。你在 Agent 里问某个 App、游戏或网站的功能怎么实现，它就能检查原生二进制、JavaScript 与 Electron 应用、.NET 程序集和网站，讲清工作原理、给出证据，并帮你为自己的项目重做一个版本。分析全程在本机运行，结论都附带依据和局限。用 npx rea-agents setup 安装，配置前会先备份；同一套工具也能直接在终端里调用。

- ✨ 让 Agent 分析原生二进制、JS/Electron 应用、.NET 程序集与网站，输出带证据的解释
- ✨ 对接 Hopper、Ghidra、IDA、Kuna 等反汇编与反编译工具，可在询问后自动安装 Hopper
- ✨ 分析在本机完成，每条结论都标明证据来源与局限
- ✨ 用 npx rea-agents setup 配置：选择 Agent、确认计划、重启即可，自动备份原有配置
- ✨ 支持多种主流 Agent，也可手动注册 MCP server 或在终端直接使用
- ✨ 提供恐龙游戏提速规则、Notion 复制链路等实战案例与入门指南
- 👥 适合谁：想借鉴成熟产品功能、研究第三方应用实现方式的开发者，以及刚上手 AI Agent 和逆向工程的新手。

`TypeScript` · Fork 120,432 · 🔗 [官网](https://rea.tools)

### 3. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) — ⭐ 3,104（今日 +812）

> 给编码 Agent 用的动效设计技能，把一句需求变成带可编辑源码的发布短片。

Cinetic v3 是一个面向 coding agent 的动效设计技能（skill）。你给出一段 brief（例如发布片、功能演示、产品更新或解释视频），Agent 就能借助 Cinetic Studio 撰写脚本、为画面制作动画、配合音乐剪辑并检查导出结果；最终交付成片和可继续修改的代码。安装方式很简单：运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio，或通过 Codex CLI、Claude Code 的插件市场安装。默认输出 1920×1080、60fps，可在 brief 中指定画幅和时长。

- ✨ Studio 工作流：根据一条 brief 生成脚本、画面动画、配乐和字幕，并检查导出结果
- ✨ 交付成片的同时交付可编辑源码，修改一个变量（例如配色）就能重渲染验证
- ✨ 分镜方向指导与带时间轴的脚本排练，帮助判断镜头先后顺序
- ✨ 字体与动效参考：提供实测基线、轮廓和字距，保证切换后画面元素稳定不动
- ✨ 八种合成特效，均带可运行示例、遮罩与时序说明，涵盖镜头过渡
- ✨ 本地节奏与导出审查工具：听音对比、弱秒检视、并排回放和成片检查
- 👥 适合谁：需要做发布短片、功能演示或解释视频的开发者、独立产品团队和自动化内容创作者。

`TypeScript` · Fork 220

### 4. [horizon-rust/horizon](https://github.com/horizon-rust/horizon) — ⭐ 15,161（今日 +539）

> 用 Rust 从零重写的 Minecraft 26.3 客户端与服务器，可直接玩原版存档和联机服务器。

Horizon 是把 Minecraft: Java Edition 26.3 用 Rust 从零重写的一体化项目：既能当客户端玩原版生存、创造、硬核，也自带服务端。它解决的是 Java 版启动慢、帧率低、内存占用高的问题——官方测试中，相比装了 Sodium、Lithium、FerriteCore、ImmediatelyFast 的 Java 版，启动快 3.5 倍、FPS 高 38%。你现有的存档可以直接打开，也能连原版服务器、局域网联机，或用邀请码把世界分享给朋友，还可以自己架服。注意：它不附带任何 Minecraft 文件，需要你自备正版 Java 版 26.3 并先启动一次，支持 Windows（x64/ARM64）、macOS 12+、Linux x86-64。

- ✨ 原版兼容：生存、创造、硬核模式与全部维度，地形、生物、村民、红石保持一致，现有存档原样打开
- ✨ 多人联机：可进入原版和 Horizon 服务器、局域网联机，或用邀请码邀请朋友，也支持自行托管服务器
- ✨ 模组与光影：自带模组系统，已有缩放、小地图等模组，支持光影包，并提供把 Java 模组移植到 Rust 的模组 API
- ✨ 性能提升：启动速度是装齐 Sodium 等优化模组的 Java 版的 3.5 倍，帧率高 38%，官方公布了多机benchmark
- ✨ 超越原版：视距最远 1024 区块、HDR、手柄支持、画质预设与动态光源
- ✨ 专用服务器：面向高性能、低内存占用和近乎瞬时启动设计的服务端软件，附服务器端基准测试
- 👥 适合谁：想更流畅地玩原版 Minecraft 的玩家、服主，以及想用 Rust 写模组的开发者。

`Rust` · Fork 2,533 · 🔗 [官网](https://playhorizon.dev)

### 5. [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) — ⭐ 165,528（今日 +322）

> 基于 Tauri 2 的 Clash Meta 桌面客户端，跨平台管理代理、订阅与规则

Clash Verge Rev 是 Clash Verge 的延续项目，一个用 Rust 与 Tauri 2 构建的桌面代理客户端，支持 Windows、macOS 11+ 和 Linux（x64/arm64）。它把 Clash.Meta（mihomo）内核和图形界面打包在一起：导入订阅后即可管理代理组、编辑规则、开启系统代理或 TUN 虚拟网卡模式，还支持用 Merge 和 Script 增强配置，并用 WebDAV 同步备份。直接从 Release 页面下载对应安装包即可使用，正式版之外另有滚动更新的 AutoBuild 通道。

- ✨ 内置 Clash.Meta（mihomo）内核，并可切换使用 Alpha 版本内核
- ✨ 系统代理与代理守卫、TUN 虚拟网卡模式
- ✨ 配置文件管理与 Merge/Script 增强，附带配置文件语法提示
- ✨ 可视化编辑节点和规则，无需手写 YAML
- ✨ 界面自定义主题颜色、代理组与托盘图标，支持 CSS Injection
- ✨ WebDAV 配置备份与同步
- 👥 适合谁：需要跨平台桌面代理客户端、想可视化配置 mihomo 规则与节点的开发者和日常用户

`TypeScript` · Fork 11,849 · 🔗 [官网](https://www.clashverge.dev)

### 6. [yikart/AiToEarn](https://github.com/yikart/AiToEarn) — ⭐ 30,040（今日 +321）

> AiToEarn 是面向一人公司的 AI 内容营销智能体，支持全球多平台内容发布并变现。

AiToEarn 是一个开源的 AI 内容营销平台，通过 AI Agent 自动化，帮助创作者和品牌构建、分发内容并实现变现。它整合国内抖音、小红书、快手、B站、视频号、公众号，以及海外 TikTok、YouTube、Instagram、X、LinkedIn 等主流平台。使用时，把 AiToEarn 接入 Codex、豆包、DeepSeek Harness、WorkBuddy 等 AI 助手：连接中国站或国际站，完成 OAuth 授权，之后就能在对话中发布内容，并调用发布渠道完成分发。

- ✨ 覆盖国内外 14 个以上主流内容平台的统一发布和变现
- ✨ 接入 Codex、豆包、DeepSeek Harness、WorkBuddy 等 AI 助手，作为 Agent 技能使用
- ✨ 在对话中完成内容创作、分发和发布渠道管理，并支持 MCP 与 OAuth 授权
- ✨ 提供中国站（aitoearn.cn）与国际站（aitoearn.ai）双站点，可一键切换
- ✨ 内置专家角色「自媒体运营增长变现专家」，打开即可使用
- ✨ 为通用 AI 助手提供通用技能包（skills/aitoearn/），还可参考后续指南
- 👥 适合谁：一人公司、独立创作者、自媒体运营者，以及希望用 AI 降低内容分发成本的中小品牌。

`TypeScript` · Fork 5,112 · 🔗 [官网](https://aitoearn.ai/)

### 7. [truefoundry/trueforge](https://github.com/truefoundry/trueforge) — ⭐ 7,239（今日 +279）

> 开源的 agent 运行时层，把 LLM 变成真正可用的 agent

TrueForge 是一个开源的 agent harness，替你跑完整个 agent 执行循环：模型调用、MCP 工具、技能、沙箱、人工审批、上下文管理和会话状态，然后用聊天 UI、带 TypeScript SDK 的 HTTP API 以及可嵌入的 UI SDK 三种方式对外提供。它解决的是“agent 写得出来但运行不到生产水平”的问题——流式输出、会话持久化、工具服务器、隔离执行和审批界面本来都得自己搭建。`npx @truefoundry/trueforge@latest` 即可单进程 + SQLite 本地启动；团队场景切换成 Postgres + Redis，用 Docker Compose、Helm 或 Railway 部署。

- ✨ 模型供应商自由：接入 OpenAI、Anthropic、Google Gemini 等目录内置供应商，或任何 OpenAI 兼容端点
- ✨ MCP 工具：支持远程 MCP 服务器，含 header 认证与 OAuth、对话内授权
- ✨ 技能包：git 托管的 SKILL.md 指令集，按需在沙箱中加载
- ✨ 沙箱即工具：隔离的代码与文件执行（目前支持 Daytona），按需分配，密钥留在 harness 内
- ✨ 人工检查点：工具审批、向用户提问、聊天中的 Generative UI
- ✨ 上下文工程：子 agent、延迟工具加载、Code Mode、大结果卸载与上下文压缩
- 👥 适合谁：想把 agent 快速投入生产的前后端工程师和团队平台负责人

`TypeScript` · Fork 623 · 🔗 [官网](https://trueforge.dev)

### 8. [FortoGraphy/prism-download-manager](https://github.com/FortoGraphy/prism-download-manager) — ⭐ 5,479（今日 +278）

> Prism 是免费开源的跨平台下载管理器，多连接加速、可续传，并能接管浏览器与下载视频。

Prism 是一款用 Rust 编写的免费开源下载管理器，定位为 IDM 的跨平台替代品：它把每个文件拆成最多 32 条并行连接一起下载，在单个连接被限速的服务器上比浏览器自带下载快得多，并支持暂停、休眠或断电后从断点精确续传；续传前还会校验服务器上的文件是否已变更。装上浏览器扩展后，点击链接即可自动交给 Prism；鼠标悬停在视频上，可以抓取指定画质的 MP4 或单独提取 MP3。它无广告、无账号、无遥测，提供 Windows、macOS、Linux 安装包。

- ✨ 多连接加速与崩溃安全续传：单文件最多 32 条并行连接，中断后从断点继续并校验远端文件是否变化
- ✨ 浏览器接管：Chrome、Edge、Brave、Opera、Vivaldi、Firefox 扩展，点击链接约 0.25 秒内转入 Prism
- ✨ 视频与音频下载：支持 YouTube 等 1800+ 站点，可下 8K/HDR 的 MP4 或仅 MP3，附带字幕、章节与 SponsorBlock
- ✨ 协议覆盖全面：HTTP(S)、FTP/FTPS、HLS、DASH 流，以及 BitTorrent 和磁力链接
- ✨ AI 智能体与自动化：内置 MCP server 和命令行，Claude、Cursor、VS Code 等可调用它下载、跟踪并等待完成（默认关闭）
- ✨ Hugging Face 模型下载：按名称、链接或搜索下载，自动挑选需要的 GGUF 版本，多连接下载并逐个校验 SHA-256，支持 gated 模型与 hf-mirror 等镜像
- 👥 适合谁：想替代 IDM 的跨平台用户，以及需要批量下载、视频抓取或拉取 AI 模型的开发者。

`Rust` · Fork 305 · 🔗 [官网](https://prismdl.site)

### 9. [t8y2/dbx](https://github.com/t8y2/dbx) — ⭐ 33,826（今日 +225）

> 25 MB 的跨平台数据库客户端，一个工具连 100+ 种数据库，还自带 AI 助手和 MCP Server。

DBX 是一个用 Rust 写的轻量级跨平台数据库管理工具，安装包只有 25 MB，却能连接 MySQL、PostgreSQL、SQLite、Redis、MongoDB、DuckDB、SQL Server、达梦等 100 多种数据库。它解决的是“为每种数据库各装一个客户端、来回切换”的麻烦：桌面端开箱即用，也能跑在 Docker 里或通过 CLI 调用；内置 AI 助手和 MCP Server，让查数据、写 SQL、接入自动化流程都在同一个工具里完成。

- ✨ 25 MB 体积支持 100+ 数据库，涵盖 MySQL、PostgreSQL、SQLite、Redis、MongoDB、DuckDB、SQL Server、达梦等
- ✨ 桌面客户端开箱即用，跨平台运行
- ✨ 同时提供 Docker 镜像和 CLI，方便在服务器、容器和脚本里使用
- ✨ 内置 AI 助手，在客户端内直接辅助查询与 SQL 编写
- ✨ 内置 MCP Server，可被 AI 工具链调用
- ✨ 一个客户端管理多种数据库，不必为每种数据库单独安装一套工具
- 👥 适合谁：需要同时对接多种数据库的开发者、DBA 和数据工程团队，尤其是偏好轻量工具的人。

`Rust` · Fork 3,045 · 🔗 [官网](https://dbxio.com)

### 10. [maboloshi/github-chinese](https://github.com/maboloshi/github-chinese) — ⭐ 41,276（今日 +178）

> 给 GitHub 界面套上中文皮肤的用户脚本，菜单、按钮、时间、项目描述都能翻译。

这是一个浏览器用户脚本，安装 Tampermonkey、Violentmonkey 等脚本管理器后即可在 GitHub 页面生效，把菜单栏、标题、按钮、提示语等界面元素全面替换为中文，还会自动本地化时间显示，并支持对项目描述进行人机翻译。它源自 52cik/github-hans，词库持续更新：开发版每周五自动更新词库，稳定版每周一同步，另有 VS Code 集成浏览器扩展版本。安装后刷新页面就能用，不需要复杂配置。

- ✨ 基于词库与正则匹配全面中文化界面元素：菜单栏、标题、按钮、提示语等
- ✨ 支持项目描述的人机翻译，翻译结果以浮层按钮形式展示并适配暗色主题
- ✨ 自动本地化页面时间元素，按中文环境显示时间
- ✨ 词库持续更新：开发版每周五自动更新，稳定版每周一同步
- ✨ 按页面按需构建词库，并合并 MutationObserver 变更、缓存翻译结果，降低启动开销与常驻内存
- ✨ 适配 Chrome、Firefox、Safari、Via 及 VS Code 集成浏览器等多种脚本管理器环境
- 👥 适合谁：习惯中文界面的 GitHub 日常用户，特别是用 Tampermonkey 的中文开发者。

`JavaScript` · Fork 2,251 · 🔗 [官网](https://maboloshi.github.io/github-chinese/)


## 🚀 Show HN 今日新品

[Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://news.ycombinator.com/item?id=50868134) · ⬆️ 137 · 💬 53

> 开发者通过直接向传感器 I²C 总线写入数据，修复宜家被锁定的空气监测仪。

[Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) · ⬆️ 129 · 💬 62

> Dedalus Machines 发布新品，主张把“弹性”重新带回 EC2，聚焦云计算的弹性能力。

[Undertone – Offline encrypted messaging using near-ultrasonic sound](https://news.ycombinator.com/item?id=50914988) · ⬆️ 123 · 💬 34

> Undertone：用近超声波实现离线加密消息传输。


## 🧡 Product Hunt 今日榜

[Ateve](https://www.producthunt.com/products/ateve) · Product Hunt

> Ateve 发布专为 AI 智能体打造的搜索工具，成本仅为 Exa 的一小部分。

[Asa: Calendar](https://www.producthunt.com/products/asa-calendar) · Product Hunt

> Asa: Calendar 今日

[Caramel-2](https://www.producthunt.com/products/caramel-2-3) · Product Hunt

> Caramel-2 是今日在 Product Hunt 发布的免费开源语音模型，听起来非常接近真人。

[Mailspring 2.0](https://www.producthunt.com/products/mailspring) · Product Hunt

> Mailspring 2.0：一款只需一句话就能重塑的邮件客户端，今日在 Product Hunt 发布。

[Infino for OpenSearch](https://www.producthunt.com/products/infino-ai) · Product Hunt

> Infino for OpenSearch 发布：兼容同一套 API、不依赖 Lucene，成本仅为 OpenSearch 的十分之一。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[野心勃勃的计划，我要做一个全新的移动端操作系统，做华为也没做到的事。](https://www.v2ex.com/t/1265693) · 💬 3 回复

> 一位中文独立开发者在 V2EX「分享创造」节点宣布，计划做一个全新的移动端操作系统，挑战华为未做到的事。

[浏览器已经能跑很多 AI 模型了，做了一个浏览器端 AI 模型导航站](https://www.v2ex.com/t/1265689) · 💬 0 回复

> 开发者分享了一个浏览器端 AI 模型导航站，方便查找可直接在浏览器里运行的 AI 模型。

[BrainGuard：一个卸不掉的 Android 短视频、短剧拦截器](https://www.v2ex.com/t/1265687) · 💬 0 回复

> 独立开发者推出 BrainGuard，专为 Android 设计的短视频与短剧拦截器，且无法卸载。

[自己做了个音乐盒子 Melofly，网页、Windows、安卓都能用，邀请制小范围体验，来求吐槽](https://www.v2ex.com/t/1265676) · 💬 0 回复

> 独立开发者推出音乐盒子 Melofly，网页、Windows、安卓都能用，邀请制小范围体验，征集吐槽。

[终于不用网盘们斗智斗勇了！](https://www.v2ex.com/t/1265666) · 💬 0 回复

> 开发者分享新作品，帮用户摆脱网盘限速与会员套路，不用再和网

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 为 Gemini API 与 SDK 提供的 Agent Skills 合集，补齐编码助手… | `Python` | 6,144 | +265 |
| 2 | [morluto/rea](https://github.com/morluto/rea) | 把逆向工程工具接进 AI 编程助手，让 Agent 拆解 App、游戏与网站的功能实现。 | `TypeScript` | 503,157 | +1,215 |
| 3 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 给编码 Agent 用的动效设计技能，把一句需求变成带可编辑源码的发布短片。 | `TypeScript` | 3,104 | +812 |
| 4 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | 用 Rust 从零重写的 Minecraft 26.3 客户端与服务器，可直接玩原版存档和… | `Rust` | 15,161 | +539 |
| 5 | [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 基于 Tauri 2 的 Clash Meta 桌面客户端，跨平台管理代理、订阅与规则 | `TypeScript` | 165,528 | +322 |
| 6 | [yikart/AiToEarn](https://github.com/yikart/AiToEarn) | AiToEarn 是面向一人公司的 AI 内容营销智能体，支持全球多平台内容发布并变现。 | `TypeScript` | 30,040 | +321 |
| 7 | [truefoundry/trueforge](https://github.com/truefoundry/trueforge) | 开源的 agent 运行时层，把 LLM 变成真正可用的 agent | `TypeScript` | 7,239 | +279 |
| 8 | [FortoGraphy/prism-download-manager](https://github.com/FortoGraphy/prism-download-manager) | Prism 是免费开源的跨平台下载管理器，多连接加速、可续传，并能接管浏览器与下载视频。 | `Rust` | 5,479 | +278 |
| 9 | [t8y2/dbx](https://github.com/t8y2/dbx) | 25 MB 的跨平台数据库客户端，一个工具连 100+ 种数据库，还自带 AI 助手和 M… | `Rust` | 33,826 | +225 |
| 10 | [maboloshi/github-chinese](https://github.com/maboloshi/github-chinese) | 给 GitHub 界面套上中文皮肤的用户脚本，菜单、按钮、时间、项目描述都能翻译。 | `JavaScript` | 41,276 | +178 |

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
