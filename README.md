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

# 🔥 GitHub 每日 Trending · 2026-12-28

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) — ⭐ 127,477（今日 +1,913）

> 给 AI Agent 装上访问全网的眼睛：用一个 CLI 工具读取并搜索主流社交与视频平台，无需支付 API 费用。

Agent Reach 是一个开源 Python 工具，用来补足 AI Agent 的联网能力。通用网页搜索往往拿不到需要登录才能查看的内容（小红书笔记与评论、社交平台动态）；视频和播客里的干货（B站、YouTube 字幕、语音转文字）；以及中文社区和垂直站点的数据（V2EX、雪球、GitHub Issue 讨论）。它接入 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等支持 MCP 或能执行本地命令的 Agent，装上后你不需要记任何命令，直接用自然语言提问即可；例如让它拉取某个 B站视频的字幕并总结要点，或对比 Reddit 和 V2EX 上对某工具的讨论。它为所有平台提供一个 CLI 入口，不收取 API 费用，登录状态只保留在本机，并且只读不发帖。不想本地安装的用户，也可以使用官方云端版，通过远程 MCP 或 HTTP API Key 接入网页端和手机端 Agent。

- ✨ 一个 CLI 覆盖 14 个渠道：搜索并读取 Twitter、Reddit、YouTube、GitHub、B站、小红书等内容，统一调用入口，无需为每个平台单独配置 API
- ✨ 处理需要登录才能查看的内容：小红书笔记与高赞评论、社交平台动态、招聘 JD 等通用搜索抓不全的信息
- ✨ 提取视频与播客文字：拉取 B站、YouTube 字幕，并把 YouTube 视频和小宇宙播客的语音转成文字，方便 AI 按要点总结
- ✨ 对接中文社区与垂直数据：V2EX 帖子及完整回复、雪球行情、GitHub 仓库与 Issue 讨论，返回结构化信息而非搜索碎片
- ✨ 以自然语言驱动：把安装指令交给 Agent 即可完成安装和升级，之后用日常口语提问，不需要记住任何子命令
- ✨ 隐私与成本友好：MIT 开源完全免费、零 API 费用；只读不发帖，登录状态仅保存在本机，不上传也不读取密码库
- 👥 适合谁：使用 Claude Code、Cursor、Codex 等本地 Agent，且需要读取小红书、B站、Reddit 等平台内容的开发者与内容研究者。

`Python` · Fork 11,540 · 🔗 [官网](https://agent-reach.ai)

### 2. [openai/whisper](https://github.com/openai/whisper) — ⭐ 116,520（今日 +204）

> 通用语音识别模型，支持多语言转写、翻译与语种识别，用一个模型替代传统语音处理流水线。

Whisper 是 OpenAI 开源的通用语音识别模型，基于 Transformer 序列到序列架构，在大规模多样化音频数据上训练，把多语言语音识别、语音翻译、语种识别和语音活动检测等任务统一成同一套 token 预测格式，从而用一个模型取代传统语音流水线中的多个环节。安装只需 pip install -U openai-whisper 并系统里有 ffmpeg，之后命令行执行 whisper audio.mp3 --model turbo 即可转写；模型从 tiny 到 large 共六档，可按显存和速度取舍。

- ✨ 多语言语音识别：一个模型覆盖多种语言，不同语言表现差异较大
- ✨ 语音翻译：可将非英语语音翻译成英文，需选用多语言模型（turbo 未针对翻译训练）
- ✨ 多任务统一：语种识别、语音活动检测等任务与转写共用同一模型
- ✨ 六档模型可选：tiny 到 large 共六种尺寸，另提供英文专用的 .en 版本以提升英文效果
- ✨ 命令行开箱即用：whisper audio.flac audio.mp3 audio.wav --model turbo 直接批量转写
- ✨ 安装与生态友好：支持 pip 安装或源码安装，附带 Colab 示例与模型卡文档
- 👥 适合谁：需要做语音转写、字幕生成或多语言翻译的开发者、研究者与内容处理团队。

`Python` · Fork 14,130

### 3. [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) — ⭐ 1,413（今日 +227）

> 基于定制 Chromium 的开源反检测指纹浏览器，为多账号运营与 AI Agent 提供隔离环境

Moltskin 是一个 MIT 开源、本地优先的反检测指纹浏览器，基于打过 C++ 补丁的 Chromium 159。每个浏览器窗口运行在独立配置目录中，拥有连贯的硬件/系统指纹、Cookie 和代理，解决多账号运营被风控关联、以及 AI 编码 Agent 需要隔离浏览器环境的问题。它既可以图形化批量管理账号，也能作为 Antigravity、Claude Code、Codex、Cursor、Playwright 的隔离浏览器后端；通过本地 FastAPI 守护进程、CLI 和 MCP 接入，全程无云端账号、无遥测。

- ✨ C++ 内核级指纹隔离：每个窗口独立的 OS/GPU/屏幕/字体/Canvas/WebAudio 指纹，WebRTC 防泄漏
- ✨ 智能代理池：粘贴 SOCKS5/HTTP 链接、Clash/Mihomo YAML 或端口段，支持前置代理链、动态 IP 轮换与出口 IP 重复告警
- ✨ 无扩展原生网页翻译：地址栏与右键翻译（替换/双语），本地 SQLite 缓存，流量走窗口绑定代理且不改动语言标识
- ✨ 批量操作与一键迁移：批量代理/标签/启动/缓存工具、扩展自动挂载、本地加密凭证库与 2FA 自动填充，支持 Excel/CSV/AdsPower/BitBrowser 导入
- ✨ 内置与外部 AI 控制：多供应商 API 切换、带人工审批门控的 Side Agent，以及 CLI、MCP 和 Playwright/browser-use 的 CDP 集成
- ✨ 100% 本地优先与永久免费：本地 FastAPI 守护进程 + SQLite WAL，密钥用系统钥匙串/DPAPI 加密，无云端账号、无遥测
- 👥 适合谁：做多账号运营、跨境电商、广告投放的团队，以及需要隔离浏览器环境的 AI Agent 用户

`Python` · Fork 256 · 🔗 [官网](https://moltskin.org/zh/)

### 4. [HeyPuter/everything](https://github.com/HeyPuter/everything) — ⭐ 15,261（今日 +1,529）

> 把全球专有软件从零重建为免费开源替代品，全部收在一个单体仓库里

Everything Project 是一个野心很大的开源计划：把 Excel、Word、PowerPoint、Miro、Airtable、Photoshop、AutoCAD 这类专有软件，从头重写成免费开源的替代品。仓库是一个 mono-repository，按 Office、协作、创意工具、工程、效率、财务、商业、开发者工具、游戏等分类收录各个应用，每个应用都有独立的源码目录和在线试用地址。上手很简单：需要 Node.js 22.12 以上，克隆仓库后进入 src/[app-name]，npm install 再 npm run dev 就能跑起来，也可以直接打开对应的 puter.com 站点体验。

- ✨ 办公套件：Spreadsheet、Documents、Presentation、PDF、Notes 对标 Excel/Word/PowerPoint/Acrobat/OneNote
- ✨ 协作画板 Whiteboard 对标 Miro 与 FigJam，Meetings 对标 Zoom/Meet/Teams
- ✨ 数据与低代码：Records 对标 Airtable，AI Site Builder 对标 Lovable、Replit、v0
- ✨ 创意工具与工程工具覆盖 Photoshop、AutoCAD 等设计/绘图软件的开源重构
- ✨ 单体仓库内每个应用独立开发运行：npm install && npm run dev，要求 Node.js 22.12+
- ✨ 每个应用都提供在线 Demo 和源码目录双入口，可直接试用再决定读代码或自建
- 👥 适合谁：想找开源自托管办公与协作替代方案的开发者、团队，以及想参与重建软件的贡献者

`JavaScript` · Fork 1,529

### 5. [lusor-ai/lusor](https://github.com/lusor-ai/lusor) — ⭐ 2,006（今日 +58）

> 让 AI Agent 操作真实 iPhone 与 Android 的开源工具，支持本地设备和云端真机

Lusor 是一个开源项目，把 AI Agent 接到真实手机上。模拟器只能测试你自己编译的应用，而 Lusor 直接操控 iOS 或 Android 上运行的消费者应用：你可以用它 scrape 并抓取屏幕内容、执行确定性的 phone.* 脚本，也可以在界面变化时交给 AI agent 接管，还能通过 CDP 把 Playwright 连到 Android 上的 Chrome。接入方式很灵活：`npx lusor-ai` 本地 CLI 可以直连自己的手机，其中 Android 支持 Wi-Fi、USB 和模拟器，iPhone 需要 Mac + Xcode 或已配对的 WDA；也可以通过远端 MCP 地址或 `@lusor/sdk` 从代码调用；还可以用 Lusor Cloud 的真机，按月付费、无需自备硬件。本地跑不需要注册账号，录制视频需要显式加 `--record`。

- ✨ 用 `npx lusor-ai` 本地直连真机，Android 支持 Wi-Fi 无线调试、USB adb 和模拟器，无需 Mac 与账号
- ✨ iPhone 支持隔离隧道 WDA、USB iproxy 与 iOS 模拟器，iOS 27 上可用 TestFlight 版应用直接 Wi-Fi 配对
- ✨ `scrape` 命令可把应用界面读成 Markdown，不用模型 key 也能获取屏幕内容
- ✨ 确定性的 `phone.*` 脚本 + 代际快照引用 `{ ref, seq }`，界面变动时可回退到 AI agent
- ✨ 把 Playwright 通过 CDP 接到 Android 上的 Chrome，复用熟悉的浏览器自动化能力
- ✨ 远端 MCP 服务 `https://mcp.lusor.ai/mcp`，Claude、ChatGPT、Cursor、Codex 等 agent 可直接接入
- 👥 适合谁：做移动端 Agent、自动化测试与数据抓取的开发者，以及需要真实手机环境的 AI 应用团队

`TypeScript` · Fork 259 · 🔗 [官网](https://lusor.ai)

### 6. [NVIDIA/warp](https://github.com/NVIDIA/warp) — ⭐ 8,231（今日 +230）

> NVIDIA 出品的 Python 框架：把普通 Python 函数 JIT 编译为可在 CPU 或 GPU 上运行的内核。

Warp 让开发者用普通 Python 函数编写 GPU 加速代码：加上 @wp.kernel 装饰器，函数就会被 JIT 编译成能在 CPU 或 CUDA 显卡上执行的 kernel，再用 wp.launch 启动。它内置大量物理仿真、机器人、几何处理原语，kernel 本身可微，可以直接接入 PyTorch、JAX、Paddle 的训练流程。官方示例用 20 行代码模拟一百万粒子的引力吸引，很适合不想写 CUDA C++、但又需要高性能仿真的场景。安装只需 pip install warp-lang（要求 Python 3.11+），另有 examples 可选依赖和 Colab 教程。

- ✨ @wp.kernel + wp.launch：把普通 Python 函数 JIT 编译为 CPU/GPU 内核
- ✨ 内置物理仿真、机器人、几何处理等丰富原语
- ✨ 可微 kernel，可与 PyTorch、JAX、Paddle 等框架组成机器学习流水线
- ✨ 自带 warp/examples 示例库与 Colab 教程 notebook（Ising 模型、Navier-Stokes、可微仿真等）
- ✨ 支持百万级粒子规模的仿真，如引力 N 体模拟二十行上手
- ✨ 跨平台 wheel 分发，Windows/Linux 支持 CUDA 加速，macOS 支持 CPU 执行
- 👥 适合谁：做物理仿真、机器人、几何处理与可微仿真的研究者和工程师。

`Python` · Fork 845 · 🔗 [官网](https://nvidia.github.io/warp/stable/)

### 7. [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) — ⭐ 2,631（今日 +1,183）

> 无需官方客户端的开源微信客户端，支持桌面、CLI、API 与 AI 智能体。

Agent WeChat 是一个用 Rust 直接与微信协议通信的开源客户端，不依赖官方微信程序，也不做 GUI 点击或无障碍抓取，因此不会因微信更新而失效。它把同一套后端封装成桌面应用、wx 命令行、HTTP/WebSocket API 和 OpenClaw 插件，可以收发消息、处理图片视频语音等媒体、管理群与联系人、刷朋友圈和收藏、处理转账红包，甚至发起语音和视频通话。它支持就地读写官方 Linux 微信配置文件，也能独立运行。

- ✨ 桌面客户端 + wx CLI + HTTP/WebSocket API + OpenClaw AI 插件共享同一后端，行为一致
- ✨ 完整消息与富媒体支持：私聊群聊、引用@、接龙、拍一拍、名片、位置、公众号文章转 Markdown、原始图片视频、SILK 语音与文件转发
- ✨ 朋友圈与收藏：浏览相册、带隐私控制发帖、点赞评论、收藏笔记与标签管理
- ✨ 联系人与群管理：好友请求、备注标签、拉黑星标、建群与成员设置、置顶免打扰、自定义表情包
- ✨ 支付相关：跟踪转账和红包状态，接收或退回转账，查看并打开普通红包
- ✨ 兼容官方 Linux 微信 profile，可在关闭官方客户端时就地读写，或用 wx profiles 离线查看
- 👥 适合谁：想把微信接入自动化脚本或 AI 智能体的开发者，以及需要在 Linux 桌面使用微信的开发者。

`Rust` · Fork 1,247 · 🔗 [官网](https://thisnick.github.io/agent-wechat/)

### 8. [morluto/rea](https://github.com/morluto/rea) — ⭐ 513,100（今日 +1,019）

> 把逆向工程工具接进 AI 编程助手，让 Agent 拆解 App、游戏与网站的功能实现。

REA 是一套开源的逆向工程工具集，通过本地 MCP 方式接入你的编程 Agent。你在 Agent 里问某个 App、游戏或网站的功能怎么实现，它就能检查原生二进制、JavaScript 与 Electron 应用、.NET 程序集和网站，讲清工作原理、给出证据，并帮你为自己的项目重做一个版本。分析全程在本机运行，结论都附带依据和局限。用 npx rea-agents setup 安装，配置前会先备份；同一套工具也能直接在终端里调用。

- ✨ 让 Agent 分析原生二进制、JS/Electron 应用、.NET 程序集与网站，输出带证据的解释
- ✨ 对接 Hopper、Ghidra、IDA、Kuna 等反汇编与反编译工具，可在询问后自动安装 Hopper
- ✨ 分析在本机完成，每条结论都标明证据来源与局限
- ✨ 用 npx rea-agents setup 配置：选择 Agent、确认计划、重启即可，自动备份原有配置
- ✨ 支持多种主流 Agent，也可手动注册 MCP server 或在终端直接使用
- ✨ 提供恐龙游戏提速规则、Notion 复制链路等实战案例与入门指南
- 👥 适合谁：想借鉴成熟产品功能、研究第三方应用实现方式的开发者，以及刚上手 AI Agent 和逆向工程的新手。

`TypeScript` · Fork 121,685 · 🔗 [官网](https://rea.tools)

### 9. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — ⭐ 115,180（今日 +606）

> 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI 编码代理设计。

HyperFrames 是 HeyGen 开源的 AI 视频编辑器：用 HTML、CSS、JavaScript、媒体素材和可定位动画描述画面，最终确定性渲染为 MP4，无需 React。它解决的核心问题是——视频编辑通常离不开复杂时间轴软件，AI 代理也无法直接理解工程文件；而在这里，视频就是代码，你可以让 Claude Code、Codex、Cursor 直接改写某一帧上的文字、加快剪辑节奏或更换字幕。它提供四种使用方式：浏览器里的 Studio（免安装、免费 HeyGen 账号登录）、Mac/Windows/Linux 桌面应用、通过 skills 接入你自己的编码代理，以及直接调用 hyperframes CLI。

- ✨ 四种入口：浏览器 Studio、桌面应用、AI 编码代理 skills、命令行 CLI
- ✨ 用 HTML/CSS/JS 加媒体素材和可定位动画组合画面，确定性渲染为 MP4
- ✨ 自然语言编辑：请求加大标题、加快剪辑或换字幕时，只改对应局部而非整体重做
- ✨ 支持自带素材剪辑，也支持复刻参考视频
- ✨ 内置 HyperFrames agent，可在 Studio 中免写代码完成制作与修改
- ✨ 提供组件目录（Catalog）、示例库（Showcase）和快速上手文档
- 👥 适合谁：前端开发者、AI 编码代理用户，以及想用代码或自然语言做视频、不愿学传统剪辑软件的创作者。

`TypeScript` · Fork 11,046 · 🔗 [官网](https://hyperframes.studio)

### 10. [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) — ⭐ 12,279（今日 +492）

> 把角色卡、姿势、服装、人像四大 AI 绘画参考库合而为一的中文工作台，能自动组装提示词并直连出图模型与 ComfyUI。

原站是日本作者ギア发布的姿势、服装、人像三个独立图库，元数据全是日文。这个仓库把三站合并成一个中英泰三语工作台，并新增 1,000 张原创角色设定卡，本地保存 14,022 张高清图，支持离线浏览与静态托管。它不只用于查图：选好人像、服装、姿势或角色卡后，自动组装中文结构化提示词，一键调用 Gemini、GPT Image、Qwen、Doubao 或本地 ComfyUI 出图；还可作为 ComfyUI 插件、Remote MCP 服务接入你的工作流。

- ✨ 四大参考图库合为本地图库：1,000 张原创角色卡（三视图 + 隐形人台服装拆解，13 个分类）、1,439 组姿势白模与配套深度图、3,224 套服装、1,499 位人像，共 7,162 条资产、14,022 张本地高清图，全量中英泰三语元数据与检索。
- ✨ AI 角色合成台支持自由组合（人像 + 服装 + 姿势）与角色卡模式（角色卡 + 姿势，可选叠加换装）两种模式，两者各自保留已选素材；提供 12 种画风预设，姿势槽可实时切换白模与深度图，并支持导出 1800×1200 拼图 PNG。
- ✨ 直连 5 种 AI 图像协议：Google Gemini、OpenAI GPT Image、阿里云百炼 Qwen、火山方舟 Doubao 与本地 ComfyUI 工作流（支持 .api.json 模板导入导出、占位符注入与队列轮询），生成结果用 IndexedDB 本地持久化，切换页面不中断生图。
- ✨ 本身就是 ComfyUI 原生插件：git clone 到 custom_nodes 即可在画布内使用姿势、服装、人像、三合一角色配方 4 个节点，姿势与配方节点内置 use_depth 深度图切换可直接接 ControlNet Depth，附带 6,162 条中文可视化弹窗选图器。
- ✨ 零安装 Remote MCP 服务：基于 Cloudflare Workers 的 Streamable HTTP 端点，Codex、Claude Code、Cursor 等 Agent 无需克隆 6.8 GB 图库、无需 API Key，填一行 URL 就能双语检索 7,162+ 资产、看 WebP 缩略图并组装 Prompt。
- ✨ 角色卡创作台（/character-studio）提供 4 套专业设定卡版式；配合批量生成（单张 / 2 / 4 / 8 张，可暂停、取消、失败重试）、吸底悬浮生成栏与桌面端吸顶结果预览，以及支持上传、拖拽、剪贴板粘贴和 URL 的自定义附加参考图。
- 👥 适合谁：AI 绘画创作者、角色设定与立绘工作者、ComfyUI 工作流玩家，以及需要大量人物与服装参考的插画师。

`TypeScript` · Fork 3,155 · 🔗 [官网](https://ai-pose-gallery.anhao.app)


## 🚀 Show HN 今日新品

[Tracking HN sentiment on AI labs and their models](https://news.ycombinator.com/item?id=51026332) · ⬆️ 497 · 💬 246

> Show HN 新工具追踪 Hacker News 对各家 AI 实验室及其模型的情感倾向，获 399 分热议。

[Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://news.ycombinator.com/item?id=51022963) · ⬆️ 338 · 💬 109

> Inferrax 是用 Rust 与 Metal 4.1 打造的 LLM 引擎，可在 23 GiB 显存中运行 95B MoE 模型。


## 🧡 Product Hunt 今日榜

[Blood Browser](https://www.producthunt.com/products/blood-browser) · Product Hunt

> Blood Browser 是用 Blood 语言从零编写的 26 MB 无头浏览器，今天在 Product Hunt 发布。

[Canva Dream Lab](https://www.producthunt.com/products/canva) · Product Hunt

> Canva 在 Product Hunt 发布 Dream Lab，这是其重建的 AI 工作室，支持图像、视频与音频生成。

[T3 Code v0.1.18](https://www.producthunt.com/products/t3-code) · Product Hunt

> 开源应用 T3 Code 发布 v0.1.18，让开发者在同一款应用中运行所有编程智能体。

[Tower of HN](https://www.producthunt.com/products/tower-of-hn) · Product Hunt

> Product Hunt 今日上线 Tower of HN：进入 Hacker News，用语音朗读评论内容。

[Reverse API Engineer](https://www.producthunt.com/products/reverse-api-engineer) · Product Hunt

> Product Hunt 今日发布 Reverse API Engineer，可将网站转为带类型的 API 客户端。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[上次发帖被 V 友实测后连肝了 10 天：居住布局诊断工具升级成 2.5D 像素微缩屋，再送 20 个兑换码求拍砖](https://www.v2ex.com/t/1268202) · 💬 0 回复

> 中文独立开发者在V2EX分享居住布局诊断工具，已升级为2.5D像素微缩屋，并送20个兑换码求反馈。

[造了个比较冷门的轮子：用 Rust 写了套施工进度横道图 + 国标双代号时标网络图工具，支持直读 Project (.mpp) 和 Excel 公式导 CAD](https://www.v2ex.com/t/1268197) · 💬 0 回复

> 开发者用 Rust 造施工进度

[\[分享创造\] 做了个不做转盘、不打卡、0 广告的决定 App「要不」，欢迎拍砖（附兑换码）](https://www.v2ex.com/t/1268190) · 💬 1 回复

> 开发者分享决策App「要不」，不做转盘、不打卡、0广告，附兑换码求拍砖。

[Vibe 了一个拼手速+网速的多人在线对战游戏，来一起玩](https://www.v2ex.com/t/1268170) · 💬 1 回复

> V2EX 开发者分享自制多人在线对战游戏 Vibe，靠手速和网速决定胜负，邀请大家来玩。

[找不到一个完美的导航 让 AI 做了个导航 wimotek/nav 支持多桌面和专注模式 快捷键切换 还可以隔空投递](https://www.v2ex.com/t/1268147) · 💬 0 回复

> 开发者因找不到完美导航，让AI做出 wimotek/nav，支持多桌面、专注模式、快捷键切换和

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 给 AI Agent 装上访问全网的眼睛：用一个 CLI 工具读取并搜索主流社交与视频平台… | `Python` | 127,477 | +1,913 |
| 2 | [openai/whisper](https://github.com/openai/whisper) | 通用语音识别模型，支持多语言转写、翻译与语种识别，用一个模型替代传统语音处理流水线。 | `Python` | 116,520 | +204 |
| 3 | [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | 基于定制 Chromium 的开源反检测指纹浏览器，为多账号运营与 AI Agent 提供… | `Python` | 1,413 | +227 |
| 4 | [HeyPuter/everything](https://github.com/HeyPuter/everything) | 把全球专有软件从零重建为免费开源替代品，全部收在一个单体仓库里 | `JavaScript` | 15,261 | +1,529 |
| 5 | [lusor-ai/lusor](https://github.com/lusor-ai/lusor) | 让 AI Agent 操作真实 iPhone 与 Android 的开源工具，支持本地设备… | `TypeScript` | 2,006 | +58 |
| 6 | [NVIDIA/warp](https://github.com/NVIDIA/warp) | NVIDIA 出品的 Python 框架：把普通 Python 函数 JIT 编译为可在 … | `Python` | 8,231 | +230 |
| 7 | [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | 无需官方客户端的开源微信客户端，支持桌面、CLI、API 与 AI 智能体。 | `Rust` | 2,631 | +1,183 |
| 8 | [morluto/rea](https://github.com/morluto/rea) | 把逆向工程工具接进 AI 编程助手，让 Agent 拆解 App、游戏与网站的功能实现。 | `TypeScript` | 513,100 | +1,019 |
| 9 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI… | `TypeScript` | 115,180 | +606 |
| 10 | [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 把角色卡、姿势、服装、人像四大 AI 绘画参考库合而为一的中文工作台，能自动组装提示词并直… | `TypeScript` | 12,279 | +492 |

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
