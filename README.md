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

# 🔥 GitHub 每日 Trending · 2026-12-23

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [google/skills](https://github.com/google/skills) — ⭐ 26,837（今日 +117）

> Google 官方 Agent Skills 合集，一条 npx 命令即可安装到 AI 编码助手。

这是把 Google 产品（主要是 Google Cloud）的专业知识打包成 Agent Skills 的官方仓库。AI 助手通常擅长通用编程，但面对 IAM 授权、Agent Platform 模型部署、GKE 推理迁移这类具体场景时往往不够准确，而这里每个 skill 都是一份可被 Agent 直接加载的操作指南。安装只需执行 npx skills add google/skills，过程中可以选择需要的技能、要配置的目标 Agent 以及作用域（项目级或全局），后续用 npx skills update 统一升级，并可顺手清理已废弃的技能。

- ✨ Google Cloud 起步技能：涵盖 IAM 认证与授权、Onboarding 流程、Foundation Builder 基础搭建
- ✨ 多产品解决方案技能：提供 solution-architecture 工作流、RAG 企业搜索、AlloyDB 混合搜索、多智能体安全网关和 n-tier 无服务器架构等端到端方案
- ✨ AI/ML 与 Agent Platform 全套能力：模型部署、调优与调优管理、Prompt 管理、Model Registry、RAG Engine、评测飞轮、访问审计和故障排查
- ✨ Gemini API 相关技能：包括 LiveAPI 实时流式、Interactions API、Managed Agents API，以及从 AI Studio 迁移到 Agent Platform 的指南
- ✨ Genkit 多语言开发技能：分别覆盖 Dart、Go、JS、Python 四个语言生态
- ✨ 基础设施技能：包括 Cloud Storage 基础配置、诊断与 Bucket 架构设计，Cloud Storage FUSE、Compute Engine 预留、网络洞察、Application Design Center 部署等
- 👥 适合谁：在 Claude Code、Cursor 等 AI 编码工具中工作，需要在 Google Cloud 上实施 AI 应用与基础设施的开发者、架构师。

`Python` · Fork 2,234

### 2. [alibaba/open-code-review](https://github.com/alibaba/open-code-review) — ⭐ 60,110（今日 +63）

> 阿里开源的 AI 代码审查 CLI，混合架构（确定性流水线 + LLM Agent），能给出精确到行级的审查意见。

Open Code Review 是阿里巴巴开源的 AI 代码审查命令行工具，源自其内部官方 AI 代码审查助手——两年间服务了数万名开发者、识别出数百万个代码缺陷，经过大规模验证后开源。它读取 Git diff，把变更文件交给可配置的 LLM，由一个具备工具调用能力的 Agent 生成结构化的行级审查评论：Agent 可以读取完整文件内容、搜索代码库、查看其他变更文件来获取上下文，做深度审查而不只停留在 diff 表面。除了 diff 审查，它还提供 ocr scan 命令审查整个文件，适合审计没有有效 diff 的陌生代码库或目录。使用门槛很低，配置好一个模型端点就能开始，兼容 OpenAI 与 Anthropic 接口。

- ✨ 混合架构：确定性流水线负责覆盖与定位，LLM Agent 负责深度推理，兼顾审查速度与准确度
- ✨ 行级精确的结构化评论，Agent 可读完整文件、搜索代码库、跨变更文件获取上下文，避免只看到 diff 片段
- ✨ ocr scan 全文件审查模式，用于代码库审计或没有有意义 diff 的目录
- ✨ 内置多语言规则集，覆盖 NPE、线程安全、XSS、SQL 注入等常见缺陷类型
- ✨ 模型端点可配置，兼容 OpenAI 与 Anthropic 接口，无需绑定特定厂商
- ✨ 支持 Claude Code、Codex、Cursor、Kimi Code 等 Agent 环境，覆盖 Windows、macOS、Linux，可通过 npm 安装
- 👥 适合谁：需要把代码审查自动化接入日常开发或 CI 的团队与个人开发者，尤其是对误报噪音、API 成本和审查耗时敏感的工程团队。

`Go` · Fork 4,658 · 🔗 [官网](https://open-codereview.ai)

### 3. [twbs/bootstrap](https://github.com/twbs/bootstrap) — ⭐ 175,477（今日 +22）

> 最流行的 HTML、CSS、JavaScript 响应式前端框架，主干正在开发 Bootstrap 6。

Bootstrap 是一套开箱即用的 HTML、CSS、JavaScript 前端框架，用来更快、更省力地搭建响应式、移动优先的网页。它提供编译好的完整 CSS/JS、压缩版本和 source map，也把网格、reboot 基础重置与工具类拆成独立文件，方便按需引入。安装方式覆盖直接下载、git clone，以及 npm、yarn、Bun、Composer、NuGet 等包管理器。注意默认分支是 Bootstrap 6 的开发线（当前 6.0.0-alpha.2），需要 Bootstrap 5 的代码和文档请切到 v5-dev 分支。

- ✨ 响应式、移动优先的完整 CSS/JS 前端框架
- ✨ 提供编译版与压缩版（bootstrap.* 与 bootstrap.min.*）及 source map
- ✨ CSS 拆分为 grid、reboot、utilities 独立构建，便于按需引入
- ✨ bootstrap.bundle.js 打包版内置 Floating UI，带依赖即可直接用
- ✨ 支持下载、git clone 及 npm、yarn、Bun、Composer、NuGet 多种安装方式
- ✨ 默认分支为 Bootstrap 6 开发线，并提供 v5-dev 分支保留 5.x 源码与文档
- 👥 适合谁：需要快速搭建响应式、移动优先页面的前端开发者与团队。

`JavaScript` · Fork 78,585 · 🔗 [官网](https://getbootstrap.com)

### 4. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — ⭐ 167,627（今日 +432）

> 一个为 AI 编程助手注入设计智能的 Skills 工具，让 AI 生成的界面达到专业 UI/UX 水准。

UI UX Pro Max 是一套提供给 AI 编程助手（如 Claude、Cursor 等支持 skills 的 Agent）使用的设计智能技能包。它解决的问题很直接：AI 会写代码，但做出来的界面常常难看、配色混乱、布局业余。这个项目内置了 194 条推理规则和 80 种可检索的 UI 风格，当你要做某个产品或页面时，AI 会基于这些规则推理出合适的设计系统——包括布局模式、配色、字体、组件规范和交互细节，而不只是凭感觉写 CSS。它支持多平台与多框架（Web、移动端等），通过 npm 包 ui-ux-pro-max-cli 安装接入，v2.0 的核心是 Design System Generator，能在几秒内根据项目需求生成一套完整、量身定制的设计方案。

- ✨ Design System Generator：根据项目需求自动推理并生成完整设计系统，含布局模式、配色、字体与组件规范
- ✨ 194 条设计推理规则，覆盖转化率优化、信任感营造、CTA 布局等实际设计决策
- ✨ 80 种可检索 UI 风格库，让 AI 能按产品调性挑选并落地统一视觉风格
- ✨ 面向多平台、多框架的 UI/UX 支持，不局限于单一前端技术栈
- ✨ 以 AI Skill 形式集成进开发流程，在编码时直接产出专业级界面，而非事后返工
- ✨ 通过 npm CLI 快速安装接入，并配有官方网站与多语言文档（含简体/繁体中文等十余种语言）
- 👥 适合谁：适合用 AI 辅助写前端但苦于界面不够专业的开发者、独立开发者和快速做原型的团队。

`Python` · Fork 17,532 · 🔗 [官网](https://www.uupm.cc/)

### 5. [fastrepl/anarlog](https://github.com/fastrepl/anarlog) — ⭐ 13,401（今日 +802）

> 本地优先、开源无机器人的AI会议记事本，Granola 的开源替代品

anarlog 是一个开源的 AI 会议记事本，直接采集本机音频来记录会议，不派任何机器人加入通话，也不出现在参会者列表里。转录可在本机完成（Apple Silicon 实时转录，或用内置 Whisper 批量转录），配合 Ollama、LM Studio 等本地模型，摘要和问答也能完全离线。笔记和转录记录存于本地 SQLite，录音是本地文件，导出 Markdown 也随时可用。使用自己的 API Key 或 OpenAI 兼容服务都可以，不使用本地模型时云端为可选；MIT 协议，桌面端用 Rust 与 GPUI 原生实现。

- ✨ 无机器人录音：直接捕获设备音频，不派机器人入会
- ✨ 本机转录：Apple Silicon 实时转录，以及 Apple Silicon、Windows、Linux 上使用内置 Whisper 批量转录
- ✨ 本地 SQLite 存储笔记与转录，并提供 Markdown 导出
- ✨ 自带 AI：使用自己的 API Key 或任意 OpenAI 兼容的本地服务器
- ✨ 云同步可选：本地录音和笔记无需账号，Pro 提供 CloudSync 与托管 AI
- ✨ 跨平台桌面端：macOS 15+、Linux（APT、AppImage、deb、Arch）、Windows x64（Beta）
- 👥 适合谁：需要隐私的会议记录用户与开发者：用 AI 做会议纪要，但不愿让机器人入会或上传录音的团队

`Rust` · Fork 1,013 · 🔗 [官网](https://anarlog.so)

### 6. [earendil-works/pi](https://github.com/earendil-works/pi) — ⭐ 128,661（今日 +321）

> 一个极简、可扩展的 TypeScript AI agent 工具箱，覆盖统一 LLM API、agent 运行时、TUI 和编码 CLI。

Pi 是一套可改造的 agent harness：它把多供应商 LLM 调用、agent 循环与状态管理、终端界面、编码 agent CLI 打包成一个 monorepo，你可以按自己的流程定制它，而不是迁就它的默认工作方式。它不自带 sub-agent、plan mode 这类功能，而是通过 extensions、skills、prompt 模板和主题来扩展，并能打成 Pi packages 经 npm 或 git 分享。使用上，用安装脚本或 npm 装上 CLI，在项目目录执行 pi，/login 接入供应商后即可派活；同时支持交互模式、print/JSON 自动化、RPC 控制和 TypeScript SDK 嵌入。

- ✨ 统一多供应商 LLM API，覆盖 OpenAI、Anthropic、Google 等
- ✨ 带工具调用与状态管理的 agent 运行时
- ✨ 差分渲染的终端 UI 库与交互式编码 agent CLI
- ✨ 通过 extensions、skills、prompt 模板、themes 定制，并可打包成 Pi packages 分享
- ✨ 多种使用形态：交互式、print/JSON 模式、RPC、TypeScript SDK
- ✨ 提供容器化/沙箱方案（Gondolin 微虚拟机、Docker、OpenShell）补足权限边界
- 👥 适合谁：想把 AI 编码 agent 改造成自己工作流的开发者、需要嵌入 agent 能力的工具作者与团队。

`TypeScript` · Fork 16,730

### 7. [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) — ⭐ 7,602（今日 +127）

> 可复制即用的 CSS 过渡动画库，附带 CLI 和 AI 编码助手技能包

Transitions.dev 是一个可交互浏览的 CSS 过渡动画合集：首页每张卡片演示一种交互模式，例如卡片缩放、数字翻转、菜单展开、模态弹出、页面切换、图标交换、成功勾选、头像悬浮和错误抖动。每张卡片都附带一个复制按钮，点击后会输出一段自包含的 CSS 片段；其中包含定义在 :root 上的语义化自定义属性、在 t-* 类名下隔离的过渡规则，以及 prefers-reduced-motion 保护。你可以把片段粘贴到任意项目中，并用到任意组件上，不需要引入演示用的 HTML 结构和尺寸。除了手动复制，也能用 npx transitions-dev add 从终端拉取，或把同一套过渡安装为 agent skill，让 Cursor、Claude Code 等工具直接在你的项目里套用。

- ✨ 交互式卡片演示，覆盖 18 种左右的过渡模式，包括菜单、模态、页面切换、图标交换、成功勾选、错误抖动等
- ✨ 每张卡片一键复制自包含 CSS 片段：:root 自定义属性、t-* 命名空间和 prefers-reduced-motion 降级处理
- ✨ npm CLI：npx transitions-dev add/list，可单条拉取或一次装下所有免费过渡；Pro 过渡通过设备流密码登录后获取 CSS 和 React
- ✨ 可作为 agent skill 安装（npx skills add），直接供 Cursor、Claude Code、Codex 等 AI 编码工具在项目中应用
- ✨ 额外提供 UI 生成动效技能：点阵线框到真实界面的“AI 正在生成”效果，含 skeleton、text、image、transform、scan 等多种变体
- ✨ Refine 面板：一条命令注入时间线与面板，让编码 agent 把现有 CSS/Motion 过渡对齐到这套动效 token
- 👥 适合谁：做界面动效的前端工程师、设计工程师，以及用 AI 编码工具落地动效的团队

`HTML` · Fork 359 · 🔗 [官网](https://transitions.dev/)

### 8. [vitejs/vite](https://github.com/vitejs/vite) — ⭐ 84,862（今日 +42）

> Vite 是面向现代 Web 项目的下一代前端构建工具，主打即时启动与极速热更新。

Vite（法语意为“快”，读作 /viːt/）是一个试图让现代 Web 项目开发体验更快、更轻量的构建工具。它由两部分组成：一个基于原生 ES Modules 的开发服务器，提供极快的热模块替换（HMR）和丰富的功能增强；一个打包命令，基于 Rolldown 将代码打包为高度优化的生产静态资源。项目通过 Plugin API 和 JavaScript API 提供完整类型支持的扩展能力，可用 create-vite 脚手架快速起步，仓库还包含 @vitejs/plugin-legacy 等官方包。

- ✨ 即时启动的开发服务器
- ✨ 极速热模块替换（HMR）
- ✨ 基于原生 ES Modules 的功能增强
- ✨ 基于 Rolldown 的生产环境优化打包
- ✨ 通用插件接口，支持通过 Plugin API 扩展
- ✨ 带完整类型标注的 JavaScript API
- 👥 适合谁：适合使用现代 JavaScript 和 TypeScript 的 Web 开发者，以及需要提升构建速度、编写自定义插件的框架与库作者。

`TypeScript` · Fork 9,339 · 🔗 [官网](http://vite.dev)

### 9. [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) — ⭐ 100,904（今日 +417）

> 只需一张照片，就能实时换脸并一键生成视频深度伪造的开源工具。

Deep-Live-Cam 是一个实时换脸工具：选好一张人脸图片，再选择摄像头，按下 Live 即可在视频流里实时换成目标脸；同一套流程也支持图片和视频导出。它解决了传统换脸需要训练模型、准备大量素材的问题，单张照片就能启动。项目提供图形界面，Simple 视图三步即可上手，也有口型保留、额头遮罩、多人脸映射等调节项。安装需要 Python、ffmpeg 等手动配置，官方另提供预构建的 Lite/Ultimate 版本免去环境折腾。

- ✨ 单张照片实时换脸：选人脸、选摄像头、按 Live 三步开播
- ✨ 一键视频和图片深度伪造导出，额头遮罩等遮罩参数同时作用于导出
- ✨ Mouth Mask 保留原始嘴型，保证说话动作自然准确
- ✨ Face Mapping 支持在多个主体上同时映射不同人脸
- ✨ 实时看电影换脸、直播表演、表情包和视频通话场景
- ✨ 内置内容审查，阻止处理裸露、血腥、敏感素材
- 👥 适合谁：适合内容创作者、AI 媒体从业者、影视与直播玩家，以及能折腾 Python 环境的开发者。

`Python` · Fork 14,763 · 🔗 [官网](https://deeplivecam.net/)

### 10. [stablyai/orca](https://github.com/stablyai/orca) — ⭐ 205,825（今日 +2,960）

> Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Codex 等编码代理。

Orca 是一个 AI 编排器：把 Claude Code、Codex 等编码代理组织成一支“代理舰队”，每个代理跑在各自独立的 git worktree 里，互不干扰。它要解决的是代理能写代码、但没人管理它们的问题：任务怎么拆、多个代理怎么并行、结果怎么回收、人不在电脑前怎么办。你可以把大任务交给一个协调者代理，由它拆解并启动 worker 代理；同一段对话能在 Chat 界面和原生终端之间来回切换而不丢上下文；worktree 还能跑在 SSH 主机或云端 VM 上，合上笔记本代理照样干活。桌面端支持 macOS/Windows/Linux，另有 iOS 与 Android 移动端。

- ✨ Chat 与终端双形态：同一个代理会话可在 Chat UI 和原生 CLI 之间自由切换，上下文不丢失
- ✨ 代理编排：把大任务交给协调者代理，它自动拆分、在各自 workspace 启动 worker 代理并汇总结果
- ✨ 并行 worktree：任务快速拆进互相隔离的环境，多个代理同时推进互不踩脚
- ✨ 任意环境运行：配对 Remote Orca Server、在任意 SSH 主机上工作，或给单个 worktree 分配云 VM，笔记本休眠也不中断
- ✨ 移动端伴随：iOS/Android App 在代理需要你时推送通知，直接在聊天里回复，人不在工位也能推动任务（比如让它开 PR）
- ✨ 审查与 Git 集成：查看 diff、在具体改动行上留批注回传给代理，还能用 diff 起草 commit 与 PR，并把失败的检查或 PR 评论回抛给代理修
- 👥 适合谁：同时推进多个 AI 编码任务的独立开发者与小团队，尤其是重度使用 Claude Code、Codex 的人。

`TypeScript` · Fork 13,359 · 🔗 [官网](https://orca.dev)


## 🚀 Show HN 今日新品

[107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://news.ycombinator.com/item?id=50956530) · ⬆️ 424 · 💬 122

> Show HN：单张 RTX 3090 跑 Mistral 5 Nano（95B）达 107.9 tok/s。

[Free EU stock prices API thanks to EU reg. MiFID II](https://news.ycombinator.com/item?id=50987780) · ⬆️ 324 · 💬 56

> 受欧盟 MiFID II 法规之惠，有人推出免费的欧盟股票价格 API，引发热议。

[600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS](https://news.ycombinator.com/item?id=51000025) · ⬆️ 236 · 💬 54

> Show HN 发布 Distilled KokoroTTS：体积仅 0.7MB，实时语音合成速度达 600-1200 倍。


## 🧡 Product Hunt 今日榜

[Gainflow](https://www.producthunt.com/products/gainflow-2) · Product Hunt

> Gainflow：把任意网页转成数据，直接喂给你的 AI 智能体使用。

[Flytrap](https://www.producthunt.com/products/flytrap-2) · Product Hunt

> Product Hunt 今日上线 Flytrap：一款面向 AI 黑客代理的开源防火墙。

[Matty](https://www.producthunt.com/products/matty-2) · Product Hunt

> Matty 是今天在 Product Hunt 上发布的开源桌面与网页端聊天客户端。

[Recupra](https://www.producthunt.com/products/recupra) · Product Hunt

> Recupra：帮诊所追回因空置号源而流失的收入。

[Claude Opus 5.6](https://www.producthunt.com/products/claude) · Product Hunt

> Anthropic 在 Product Hunt 发布 Claude Opus 5.6，面向编码、设计与 3D 构建。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[\[开源\] IPTV 组播源探测工具](https://www.v2ex.com/t/1266950) · 💬 0 回复

> 开发者开源了一款 IPTV 组播源探测工具，可检测并筛选可用组播源。

[做了个 App 叫 PolyCast，可以用中文听国外的优质播客](https://www.v2ex.com/t/1266947) · 💬 0 回复

> 独立开发者做了款叫 PolyCast 的 App，可以用中文收听国外优质播客。

[做了一个 Agent 上下文分享 skill](https://www.v2ex.com/t/1266934) · 💬 0 回复

> 中文独立开发者在 V2EX 分享自制的 Agent 上下文分享 skill，用于共享上下文。

[做了一款跨应用的划词软件，支持悬浮球、工具条、二级菜单、 PPT 排版、图片作为背景皮肤，支持 Windows 和 MAC，欢迎大家提意见](https://www.v2ex.com/t/1266932) · 💬 1 回复

> 开发者分享跨应用划词软件，支持悬浮球、工具条、二级菜单与PPT排版，兼容Windows和Mac。

[现在提交备案的游戏是不是数量暴增了，要等好久，刚做了个微信小游戏，备案等了一个多月。。](https://www.v2ex.com/t/1266929) · 💬 0 回复

> 开发者吐槽游戏备案数量暴增、排队漫长，自己刚做完微信小游戏，备案等了一个多月。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [google/skills](https://github.com/google/skills) | Google 官方 Agent Skills 合集，一条 npx 命令即可安装到 AI 编… | `Python` | 26,837 | +117 |
| 2 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 阿里开源的 AI 代码审查 CLI，混合架构（确定性流水线 + LLM Agent），能给… | `Go` | 60,110 | +63 |
| 3 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 最流行的 HTML、CSS、JavaScript 响应式前端框架，主干正在开发 Boots… | `JavaScript` | 175,477 | +22 |
| 4 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 一个为 AI 编程助手注入设计智能的 Skills 工具，让 AI 生成的界面达到专业 U… | `Python` | 167,627 | +432 |
| 5 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 本地优先、开源无机器人的AI会议记事本，Granola 的开源替代品 | `Rust` | 13,401 | +802 |
| 6 | [earendil-works/pi](https://github.com/earendil-works/pi) | 一个极简、可扩展的 TypeScript AI agent 工具箱，覆盖统一 LLM AP… | `TypeScript` | 128,661 | +321 |
| 7 | [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) | 可复制即用的 CSS 过渡动画库，附带 CLI 和 AI 编码助手技能包 | `HTML` | 7,602 | +127 |
| 8 | [vitejs/vite](https://github.com/vitejs/vite) | Vite 是面向现代 Web 项目的下一代前端构建工具，主打即时启动与极速热更新。 | `TypeScript` | 84,862 | +42 |
| 9 | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | 只需一张照片，就能实时换脸并一键生成视频深度伪造的开源工具。 | `Python` | 100,904 | +417 |
| 10 | [stablyai/orca](https://github.com/stablyai/orca) | Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Code… | `TypeScript` | 205,825 | +2,960 |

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
