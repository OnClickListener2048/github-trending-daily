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

# 🔥 GitHub 每日 Trending · 2027-01-01

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) — ⭐ 56,113（今日 +207）

> 自主式 AI 渗透测试工具：先读源码找攻击路径，再用真实漏洞利用验证 Web 应用与 API 漏洞。

Shannon 是 Keygraph 开源的自主 AI 渗透测试代理，用来补上“一年一次渗透测试、其余 364 天裸奔上线”的空档。它会先分析你 Web 应用及其后端 API 的源码，推断可能的攻击向量，然后借助浏览器自动化和命令行工具，对运行中的应用发起真实攻击，验证漏洞是否真的可利用。它坚持“没有可用的漏洞利用，就不写进报告”，因此报告里的每一条都带有可复现的 PoC，而不是一堆待人工核实的告警。使用上很轻：在命令行里跑 npx @keygraph/shannon@latest，交互式启动器会带你完成配置并跑完第一次渗透测试。

- ✨ 源码分析驱动的攻击路径识别：先读代码推断攻击向量，再决定打哪里，而不是盲目扫描
- ✨ 真实漏洞利用验证：用浏览器自动化和命令行工具对运行中的应用与 API 发起实际攻击，拿到 PoC 才算数
- ✨ 只报告可复现漏洞：没有可用 exploit 的发现不会进最终报告，显著减少误报噪音
- ✨ 本地命令行运行的完整开源代理：一条 npx 命令启动，交互式引导完成配置和首次渗透测试
- ✨ CI/CD 集成：提供 GitHub Actions 等方式，可以把渗透测试挂到每次构建或发布上
- ✨ 灵活的模型与部署选项：支持自带密钥（BYOK）、自托管，并可直接扫描 Git worktree，还能为慢速模型端点调整扫描限制、在开扫前检查 OpenAI 访问权限
- 👥 适合谁：适合频繁迭代 Web 应用与 API 的开发团队、安全工程师和需要持续做渗透测试的 DevSecOps 团队。

`TypeScript` · Fork 6,624 · 🔗 [官网](https://keygraph.io/)

### 2. [soxoj/maigret](https://github.com/soxoj/maigret) — ⭐ 43,139（今日 +152）

> Maigret 只需一个用户名，就能在近 6000 个网站上查找该用户名对应的账号，并汇总成一份完整的人物档案。

Maigret 是一个用 Python 编写的 OSINT（开源情报）工具，用于账号调查。你只要给它一个用户名，它就会在约 5900 个网站上逐一检查这个用户名是否已被注册，并从可以访问的页面和站点 API 中提取昵称、简介、头像、其他关联账号等信息，最终输出可下载的报告。它不需要任何 API key，默认扫描流量排名前 500 的站点，加上 -a 参数即可全量扫描，也可以用标签按类别或国家缩小范围。安装只需一条 pip 命令，命令行、Python 库、Web 界面和 Telegram 机器人等多种用法都支持。

- ✨ 覆盖 5900 个站点，默认检查前 500 个，支持用 -a 全量扫描、用 --tags 按类别和国家筛选
- ✨ 能从个人主页和站点 API 抓取账号资料，并提取指向其他账号的链接
- ✨ 利用发现的用户名和其他 ID 进行递归搜索，继续扩大线索
- ✨ 可嵌入 Python 项目，直接 import maigret 以编程方式调用
- ✨ 能检测并部分绕过封锁、审查和 CAPTCHA，支持 Tor 与 I2P 站点及域名查询
- ✨ 提供 Web 界面，以关系图展示结果并下载报告；每次运行自动更新站点库，离线时回退到内置数据库
- 👥 适合谁：适合 OSINT 研究者、安全与取证人员、记者、招聘或风控人员，以及调查网络账号归属的开发者。

`Python` · Fork 3,587 · 🔗 [官网](https://maigret.app/gh)

### 3. [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) — ⭐ 8,847（今日 +35）

> Hatchet 是一个用 Go 编写的任务编排引擎，用于后台任务、AI Agent 和持久化工作流。

Hatchet 是一个面向后台任务、AI Agent 和长时工作流的编排平台，支持 Python、TypeScript、Go、Ruby 编写的应用，可以通过云端服务使用，也可以自托管。它提供完整的队列、自动重试、持久化执行、实时监控、告警和日志能力；由于把 Postgres 用作任务运行时和可观测性的持久化层，它部署起来比较省心。它能解决任务容易失败、需要重试、等待事件、按优先级排队以及横向扩容的问题，常见用法是定义任务函数或 DAG，再通过事件、Webhook、Cron、计划触发来运行。

- ✨ 后台任务：支持 fire-and-forget 和 fire-and-wait 两种模式，并可订阅运行结果
- ✨ 灵活的重试策略，支持指数退避
- ✨ Cron 定时任务与未来计划运行
- ✨ 基于 worker labels 和 worker affinity 的任务路由与加权调度
- ✨ 事件驱动触发、事件监听器与 Webhook 触发
- ✨ 持久化任务、DAG，以及 durable sleep、event waits 等暂停/恢复能力
- 👥 适合谁：适合需要可靠运行后台任务、AI Agent 或长周期工作流的后端与平台开发团队，尤其是希望自托管、用 Postgres 支撑全部状态的团队。

`Go` · Fork 603 · 🔗 [官网](https://hatchet.run)

### 4. [bytedance/deer-flow](https://github.com/bytedance/deer-flow) — ⭐ 88,427（今日 +376）

> 开源的超级 Agent 运行框架，编排子代理、记忆与沙箱，搞定长周期任务。

DeerFlow 是字节跳动开源的长周期 SuperAgent harness，用沙箱、记忆、工具、技能、子代理和消息网关，把需要跑几分钟到几小时的任务真正做完——深度研究、写代码、做演示文稿都行。2.0 是基于 LangGraph/LangChain 的彻底重写版，不是要你拼装的框架，而是开箱即用、也能拆开改的运行时。执行 make setup 约两分钟完成配置，用 Docker 或本地 dev 启动，然后打开 localhost:2026 即可使用。

- ✨ 子代理编排与任务规划：把复杂长任务拆成多步，派生多个子代理协同推进
- ✨ 沙箱感知执行：代码与命令在隔离沙箱里运行，Docker 一键拉取镜像并启动服务
- ✨ 内置文件系统、记忆与可扩展技能（skills），让 agent 跨步骤保留上下文、按需加载能力
- ✨ 接入多模型与工具生态，已集成 BytePlus InfoQuest 智能搜索与爬取工具集
- ✨ 自带 Web 界面与消息网关，启动后访问 http://localhost:2026 直接对话和查看过程
- ✨ 上手体验省心：make setup 交互式向导写配置、make doctor 揪出占位 API key，还能把安装说明一句话丢给 Claude Code、Codex、Cursor 等编码 agent 自动完成克隆与引导
- 👥 适合谁：想落地长周期自动化 Agent 的开发者、研究者，以及做数据管线、内容工作流的团队。

`Python` · Fork 12,668 · 🔗 [官网](https://deerflow.tech)

### 5. [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) — ⭐ 28,141（今日 +213）

> 首个原生全双工全模态智能体模型，能边看边听边说边思考边行动

MiniCPM-o 5.5 是 OpenBMB 开源的 35B-A3B MoE 全双工全模态智能体模型。它解决了传统语音模型「你说完我才答、工具一跑就听不见」的问题：在持续处理实时视频与音频的同时，完成说话、推理和工具调用，并在用户打断或改变意图时立刻调整。可用官方平台/API 直接体验，也可通过 vLLM、SGLang-Omni、llama.cpp-omni 本地部署，配套 DuFlex 定制交互流程与 CPM-o Desktop 桌面端。

- ✨ 原生全双工全模态工具调用：OmniAgent-Flow 用时分复用把视频、音频、语音、推理与工具调用排在同一时间线上，工具运行期间仍持续观看和对话
- ✨ 开源全双工全模态 SOTA：Omni-StreamingEval 76.6、FDB v1.5 86.4、FDB v3 60.0，百 B 以下全模态模型中最强，同时保留通用视觉语言与推理能力
- ✨ DuFlex 可定制全双工交互：通过轻量 harness 调整多模态上下文、提示词和工具，决定监控什么、何时开口、何时静默、输出语音还是结构化 UI
- ✨ 前后台并行执行：作为实时全双工前端，把电脑操作（CUA）和长程任务委托给后台模型与 Agent，借助 AgentBus 与 Codex、Claude Code 等共享内存协作
- ✨ 端侧低延迟推理：在 M4 iPad 上本地实时运行，LES 2.0 覆盖 prefill 与 decoding，内存占用降低 82%（42.4→7.58 GiB），P95 决策延迟降至 0.88 秒
- ✨ 广泛的硬件与推理生态：Day 0 支持华为昇腾、Intel、AMD、沐曦、后摩、算力等，开箱即用 vLLM、vLLM-Omni、SGLang-Omni、llama.cpp-omni
- 👥 适合谁：做实时语音/视频交互、全双工助手和端侧多模态应用的开发者与研究者

`Python` · Fork 2,215

### 6. [morluto/rea](https://github.com/morluto/rea) — ⭐ 518,606（今日 +1,416）

> 把逆向工程工具接进 AI 编程助手，让 Agent 拆解 App、游戏与网站的功能实现。

REA 是一套开源的逆向工程工具集，通过本地 MCP 方式接入你的编程 Agent。你在 Agent 里问某个 App、游戏或网站的功能怎么实现，它就能检查原生二进制、JavaScript 与 Electron 应用、.NET 程序集和网站，讲清工作原理、给出证据，并帮你为自己的项目重做一个版本。分析全程在本机运行，结论都附带依据和局限。用 npx rea-agents setup 安装，配置前会先备份；同一套工具也能直接在终端里调用。

- ✨ 让 Agent 分析原生二进制、JS/Electron 应用、.NET 程序集与网站，输出带证据的解释
- ✨ 对接 Hopper、Ghidra、IDA、Kuna 等反汇编与反编译工具，可在询问后自动安装 Hopper
- ✨ 分析在本机完成，每条结论都标明证据来源与局限
- ✨ 用 npx rea-agents setup 配置：选择 Agent、确认计划、重启即可，自动备份原有配置
- ✨ 支持多种主流 Agent，也可手动注册 MCP server 或在终端直接使用
- ✨ 提供恐龙游戏提速规则、Notion 复制链路等实战案例与入门指南
- 👥 适合谁：想借鉴成熟产品功能、研究第三方应用实现方式的开发者，以及刚上手 AI Agent 和逆向工程的新手。

`TypeScript` · Fork 122,443 · 🔗 [官网](https://rea.tools)

### 7. [HeyPuter/everything](https://github.com/HeyPuter/everything) — ⭐ 19,372（今日 +513）

> 把全球专有软件从零重建为免费开源替代品，全部收在一个单体仓库里

Everything Project 是一个野心很大的开源计划：把 Excel、Word、PowerPoint、Miro、Airtable、Photoshop、AutoCAD 这类专有软件，从头重写成免费开源的替代品。仓库是一个 mono-repository，按 Office、协作、创意工具、工程、效率、财务、商业、开发者工具、游戏等分类收录各个应用，每个应用都有独立的源码目录和在线试用地址。上手很简单：需要 Node.js 22.12 以上，克隆仓库后进入 src/[app-name]，npm install 再 npm run dev 就能跑起来，也可以直接打开对应的 puter.com 站点体验。

- ✨ 办公套件：Spreadsheet、Documents、Presentation、PDF、Notes 对标 Excel/Word/PowerPoint/Acrobat/OneNote
- ✨ 协作画板 Whiteboard 对标 Miro 与 FigJam，Meetings 对标 Zoom/Meet/Teams
- ✨ 数据与低代码：Records 对标 Airtable，AI Site Builder 对标 Lovable、Replit、v0
- ✨ 创意工具与工程工具覆盖 Photoshop、AutoCAD 等设计/绘图软件的开源重构
- ✨ 单体仓库内每个应用独立开发运行：npm install && npm run dev，要求 Node.js 22.12+
- ✨ 每个应用都提供在线 Demo 和源码目录双入口，可直接试用再决定读代码或自建
- 👥 适合谁：想找开源自托管办公与协作替代方案的开发者、团队，以及想参与重建软件的贡献者

`JavaScript` · Fork 1,838

### 8. [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) — ⭐ 3,258（今日 +503）

> 基于定制 Chromium 的开源反检测指纹浏览器，为多账号运营与 AI Agent 提供隔离环境

Moltskin 是一个 MIT 开源、本地优先的反检测指纹浏览器，基于打过 C++ 补丁的 Chromium 159。每个浏览器窗口运行在独立配置目录中，拥有连贯的硬件/系统指纹、Cookie 和代理，解决多账号运营被风控关联、以及 AI 编码 Agent 需要隔离浏览器环境的问题。它既可以图形化批量管理账号，也能作为 Antigravity、Claude Code、Codex、Cursor、Playwright 的隔离浏览器后端；通过本地 FastAPI 守护进程、CLI 和 MCP 接入，全程无云端账号、无遥测。

- ✨ C++ 内核级指纹隔离：每个窗口独立的 OS/GPU/屏幕/字体/Canvas/WebAudio 指纹，WebRTC 防泄漏
- ✨ 智能代理池：粘贴 SOCKS5/HTTP 链接、Clash/Mihomo YAML 或端口段，支持前置代理链、动态 IP 轮换与出口 IP 重复告警
- ✨ 无扩展原生网页翻译：地址栏与右键翻译（替换/双语），本地 SQLite 缓存，流量走窗口绑定代理且不改动语言标识
- ✨ 批量操作与一键迁移：批量代理/标签/启动/缓存工具、扩展自动挂载、本地加密凭证库与 2FA 自动填充，支持 Excel/CSV/AdsPower/BitBrowser 导入
- ✨ 内置与外部 AI 控制：多供应商 API 切换、带人工审批门控的 Side Agent，以及 CLI、MCP 和 Playwright/browser-use 的 CDP 集成
- ✨ 100% 本地优先与永久免费：本地 FastAPI 守护进程 + SQLite WAL，密钥用系统钥匙串/DPAPI 加密，无云端账号、无遥测
- 👥 适合谁：做多账号运营、跨境电商、广告投放的团队，以及需要隔离浏览器环境的 AI Agent 用户

`Python` · Fork 493 · 🔗 [官网](https://moltskin.org/zh/)

### 9. [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — ⭐ 136,015（今日 +491）

> 为编码 Agent 提供设计品味的技能包，让 AI 产出的网页具有具体的视觉风格。

Taste Skill 是一组面向编码 Agent 的 Agent Skills，用来解决 AI 生成的页面千篇一律、缺乏美术指导的问题。你只需提供一段需求说明和手上的素材，Agent 就会自行确定版式、撰写文案，并在浏览器中检查成品效果。安装只需一行命令：npx skills add Leonxlnx/taste-skill --skill design-taste-frontend；项目还包含 taste-copywriting 等技能，官方提供了 Tracewell、Rimshot、Late Rally、Haus August 等桌面端和手机端示例。

- ✨ 根据需求说明和素材自动确定版式与视觉方向，不套用通用 AI 模板
- ✨ 包含 taste-copywriting 技能，让版式和文案一起产出
- ✨ 在浏览器中检查：生成完成后，Agent 会实际打开页面，核对渲染效果
- ✨ 以参考图驱动美术指导，并同时覆盖桌面端与手机端布局
- ✨ 一行命令即可安装：npx skills add Leonxlnx/taste-skill --skill design-taste-frontend
- ✨ 配套 TasteCode 桌面应用，把 Taste Skill 做成内置设计 Agent 的开源工具
- 👥 适合谁：适合用编码 Agent 制作落地页、作品集和仪表盘的前端开发者与独立创作者。

`JavaScript` · Fork 9,257 · 🔗 [官网](https://tasteskill.dev)

### 10. [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) — ⭐ 103,927（今日 +444）

> 本地 AI 路由网关：接入免费模型、已有账号与自有 API Key，让多个工具共用一套配置。

OFM（Our Free Model）是一个跑在本地设备上的 AI 路由网关兼 Agent 客户端接管工具。它复用各家客户端已有的登录态，把 170+ 家模型额度、你手里的账号和自备 API Key 集中起来，对外统一成 OpenAI / Anthropic 接口，让 Codex、Claude Code 等工具不必各自配一遍。使用方式有三种：装 Windows x64 或 macOS 桌面安装包；在仓库根目录跑 npm run start:standalone 启动独立服务，默认 18900 端口、数据在 ~/.our-free-model；或把 npm 包作为插件装进 dsh web。

- ✨ 统一网关：对外提供 OpenAI / Anthropic 兼容接口，多个工具共用同一份配置
- ✨ 复用登录态：接管各家客户端已有登录态，一键接入 170+ 家模型额度
- ✨ 多账号路由：多账号调度、自动签到、余额查询与请求报表统一管理
- ✨ 智能决策：按任务自动选择模型，并支持长期记忆
- ✨ 本地模型部署：一键选择并部署开源对话 / TTS / 生图 / 视频模型，多种推理引擎可选
- ✨ 多种安装形态：Windows 桌面包、macOS 社区构建、独立本地服务、DSH 插件包
- 👥 适合谁：想让多个 AI 工具共用一套模型配置、手里有多个免费额度或账号的开发者。

`JavaScript` · Fork 3,055


## 🚀 Show HN 今日新品

[Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP](https://news.ycombinator.com/item?id=51129845) · ⬆️ 209 · 💬 41

> Picgrep 是一款图片版 ripgrep，支持 cat{2} on sofa、-dog 等查询，并集成 OCR 与 CLIP。


## 🧡 Product Hunt 今日榜

[0security](https://www.producthunt.com/products/0security) · Product Hunt

> 0security 是一款开源 AI 代理产品，可以自动发现并修复安全漏洞。

[Notion Custom Blocks](https://www.producthunt.com/products/notion) · Product Hunt

> Notion Custom Blocks 上架 Product Hunt：在 Notion 内用描述就能搭建自己的工具。

[Unsloth Creative Studio](https://www.producthunt.com/products/unsloth) · Product Hunt

> Unsloth Creative Studio 发布：用本地 AI 生成图像、视频和音频。

[ActionMeshV2 by Meta](https://www.producthunt.com/products/meta) · Product Hunt

> Meta 的 ActionMeshV2 可将一段视频转成可动的 3D 模型。

[Stem Fission by Meta](https://www.producthunt.com/products/meta) · Product Hunt

> Meta 在 Product Hunt 发布 Stem Fission，可将任意歌曲拆分为人声、鼓、贝斯及其余音轨。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[\[元旦限免 48h\] 自己用 iOS 26 原生 AlarmKit + Vision 骨骼检测写的俯卧撑/深蹲闹钟 FitAlarm 2.0，永久 Pro（原价 ¥168）免费领](https://www.v2ex.com/t/1269261) · 💬 0 回复

> V2EX 开发者称：FitAlarm 2.0 用 iOS 26 原生 AlarmKit 和 Vision 骨骼检测，做俯卧撑/深蹲闹钟，元旦限免 48 小时，原价 ¥168 的永久 Pro 免费领。

[得益于 TinyASR 的开源， 我把它做成了一个本地的语音输入工具， 飞鸟速记，流式/超快/本地推理](https://www.v2ex.com/t/1269260) · 💬 0 回复

> 开发者基于开源 TinyASR 打造本地语音输入工具飞鸟速记，实现流式、超快的本地推理。

[\[开源\] Browser Station — 基于 Docker 的自托管远程浏览器工作站，支持多浏览器隔离、状态持久化和实时画面传输](https://www.v2ex.com/t/1269259) · 💬 1 回复

> Browser Station 开源：基于 Docker 的自托管远程浏览器工作站，支持多浏览器隔离、状态持久化与实时画面传输。

[换个 AI，又要重新介绍一遍自己？我做了一个开源的个人记忆库](https://www.v2ex.com/t/1269255) · 💬 0 回复

> 独立开发者针对换 AI 就要重新自我介绍的问题，做了开源个人记忆库。

[Nauterm：紧跟 OpenSSH 10.7，支持后量子密码学的轻量级 SSH 客户端](https://www.v2ex.com/t/1269244) · 💬 0 回复

> Nauterm：紧跟 OpenSSH 10.7，支持后量子密码学的轻量级 SSH 客户端

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | 自主式 AI 渗透测试工具：先读源码找攻击路径，再用真实漏洞利用验证 Web 应用与 AP… | `TypeScript` | 56,113 | +207 |
| 2 | [soxoj/maigret](https://github.com/soxoj/maigret) | Maigret 只需一个用户名，就能在近 6000 个网站上查找该用户名对应的账号，并汇总… | `Python` | 43,139 | +152 |
| 3 | [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) | Hatchet 是一个用 Go 编写的任务编排引擎，用于后台任务、AI Agent 和持久… | `Go` | 8,847 | +35 |
| 4 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | 开源的超级 Agent 运行框架，编排子代理、记忆与沙箱，搞定长周期任务。 | `Python` | 88,427 | +376 |
| 5 | [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | 首个原生全双工全模态智能体模型，能边看边听边说边思考边行动 | `Python` | 28,141 | +213 |
| 6 | [morluto/rea](https://github.com/morluto/rea) | 把逆向工程工具接进 AI 编程助手，让 Agent 拆解 App、游戏与网站的功能实现。 | `TypeScript` | 518,606 | +1,416 |
| 7 | [HeyPuter/everything](https://github.com/HeyPuter/everything) | 把全球专有软件从零重建为免费开源替代品，全部收在一个单体仓库里 | `JavaScript` | 19,372 | +513 |
| 8 | [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | 基于定制 Chromium 的开源反检测指纹浏览器，为多账号运营与 AI Agent 提供… | `Python` | 3,258 | +503 |
| 9 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 为编码 Agent 提供设计品味的技能包，让 AI 产出的网页具有具体的视觉风格。 | `JavaScript` | 136,015 | +491 |
| 10 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 本地 AI 路由网关：接入免费模型、已有账号与自有 API Key，让多个工具共用一套配置… | `JavaScript` | 103,927 | +444 |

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
