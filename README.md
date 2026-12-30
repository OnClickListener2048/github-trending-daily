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

# 🔥 GitHub 每日 Trending · 2026-12-30

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) — ⭐ 13,705（今日 +2,086）

> 把一句话变成整套 2D 游戏精灵、地图乃至可玩网页游戏的 Agent 技能集

Agent Sprite Forge 是一组面向 Claude Code、Codex、Grok 和 Antigravity 的 Agent 技能：你说要一个角色，它就先用你手里最好的图像路线生成一张定稿母图，再为每个动作生成一段图生视频，最后由一套确定性的 Python 工具完成抠像、对齐、选循环、调速、画面精修与打包，直接导出给 Godot、Aseprite 或网页游戏使用。它解决的是 AI 生成美术“一张图好看但凑不成一套动画”的问题——一张定稿就能得到带真实时序的整套动作，v1.0 起还能生成三种可以直接在浏览器里玩的完整游戏。

- ✨ 一张定稿母图即可产出整套动作精灵：待机、行走、奔跑循环，攻击、跳跃、受伤一次性动作，全部带真实时序
- ✨ 母图走你现有最好的图像路线，每个动作单独跑一段图生视频，再交给确定性 Python 工具处理，不靠碰运气
- ✨ 工具链负责抠像、对齐、按测量结果挑选循环、一次性动作重定时、HD 精修上色，并打包成 Godot、Aseprite 或网页可用资源
- ✨ v1.0 新增三种可直接在浏览器里玩的成品：HD-2D Boss 战、带真实纵深的横版关卡、可自由行走的俯视活地图，每个都是单个 HTML 文件
- ✨ 支持地图生成，角色跑动速度按脚部接触点测量，放进场景里不会打滑
- ✨ 同时支持 Claude Code（插件）、Codex、Grok、Antigravity 等多种 Agent，并可选多家图像与视频服务路线
- 👥 适合谁：用 Agent 做 2D 游戏美术的独立开发者、做原型的小团队和游戏美术爱好者

`Python` · Fork 1,115

### 2. [shinyobjectz/raea](https://github.com/shinyobjectz/raea) — ⭐ 8,280（今日 +295）

> TypeScript 写的渲染引擎，让 AI agent 帮你做视频、动效、3D 和游戏，本地 GPU 出片。

raea（Render Anything Engine）把视频、广告、动效、3D 和游戏统一成一份 TypeScript 场景代码。画面用 Solid 和 Three.js 描述，AI agent 负责编辑，你只需要说改什么。它解决的是批量广告物料重复渲染的问题：同一段素材套不同开场、价格和尺寸时，引擎会自动复用已渲染的部分；12 条广告只需渲染 12,084 帧中的 2,062 帧。安装一条命令即可完成，免费且不需要账号，渲染完全在本地显卡上运行，甚至不需要浏览器。

- ✨ 一份代码搞定视频、动效、3D 和游戏，用 agent 熟悉的 Solid 和 Three.js 写场景
- ✨ 按台词剪辑：raea 识别谁说哪句，agent 直接选台词而非时间码，改剪后字幕自动跟随
- ✨ 一次剪辑生成所有版本：开场、卖点、时长、比例共享剪辑关系，改一处就能同步到全部
- ✨ 自动去重渲染：同一素材在不同版本中被复用，批量广告大幅减少实际渲染帧数
- ✨ `raea serve` 在浏览器里预览并通过修改评论与 agent 对话，标注画面并指出当前版本
- ✨ 可选 `rays: true` 开启光追，覆盖反射、玻璃、软阴影与颜色溢出，Slang 编写一次，适配 Mac 光追硬件或 WebGPU
- 👥 适合谁：做批量广告和社媒内容的创作者、动效设计师，以及用 AI agent 写代码的开发者。

`TypeScript` · Fork 620 · 🔗 [官网](https://renderanything.ai)

### 3. [infiniflow/ragflow](https://github.com/infiniflow/ragflow) — ⭐ 96,850（今日 +280）

> 开源 RAG 引擎，融合 Agent 能力，为 LLM 构建高质量上下文层。

RAGFlow 是一个开源检索增强生成（RAG）引擎，把 RAG 与 Agent 能力结合起来，充当大模型的上下文基础设施。它主要解决非结构化数据难以用好、文档格式复杂导致检索质量差的问题：通过深度文档理解做知识抽取，用可解释的模板化切分把内容整理成可靠的知识块，再让开发者用预置 Agent 模板搭出可直接上线的 AI 系统。既可以试官方云服务 cloud.ragflow.io，也可以用 Docker 在本地一键部署，文档提供中文、英文、日文等十余种语言版本。

- ✨ "Quality in, quality out"：基于深度文档理解处理格式复杂的非结构化数据，并对超长上下文做精准检索
- ✨ 模板化切分：切分过程智能且可解释，提供多种模板可选
- ✨ 知识编译（Knowledge Compilation）：在文档和数据集两个层级生成 Wiki、图谱、树、PageIndex、思维导图、时间线和 Skills
- ✨ Agentic RAG：支持 Low、Medium、High、Ultra 四档思考模式，并附带预置 Agent 模板
- ✨ 多数据源接入与增量同步，包括通过 sitemap 抓取网站内容、接入 Google BigQuery 数据源
- ✨ 云端服务与本地 Docker 部署两种使用方式，提供完整文档与开放路线图
- 👥 适合谁：需要构建企业级 RAG 与 Agent 应用的开发者、AI 工程师和数据平台团队。

`Go` · Fork 11,876 · 🔗 [官网](https://ragflow.io)

### 4. [mattpocock/skills](https://github.com/mattpocock/skills) — ⭐ 361,298（今日 +1,134）

> 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编码代理技能集

这是 Matt Pocock 每天实际使用的一套 agent skills，目标是用它们做真正的工程开发，而不是让 AI 随意生成代码（俗称 vibe coding）。README 明确指出 GSD、BMAD、Spec-Kit 这类方案虽然想帮忙，但通过接管流程夺走了开发者的控制权，出了问题也难以排查；这些技能则反过来追求小而可改、可自由组合，并且不绑定任何模型。安装上支持 Claude Code、Codex、GitHub Copilot、Gemini CLI，也能通过 npx skills 装到 cursor、opencode、devin、windsurf、amp 等代理里；插件方式会自动更新，也可以复制成可编辑文件手动维护。装完在每个仓库跑一次 /setup-matt-pocock-skills，告诉它你用哪个 issue tracker、triage 打什么标签、文档存哪里，就能开工。

- ✨ grill-me：在动手前让 agent 反过来追问你细节，先对齐需求再写代码
- ✨ grill-with-docs：grill-me 的加强版，额外带上文档与上下文资料一起盘问
- ✨ setup-matt-pocock-skills：每个仓库跑一次，配置 issue tracker、triage 标签和文档存放位置
- ✨ /triage 配合自定义标签做工单分类
- ✨ 共享语言（glossary）文档，让 agent 用项目自己的术语说话，避免啰嗦绕圈
- ✨ 小而可组合的技能设计，不接管流程、任何模型都能用，改起来没有负担
- 👥 适合谁：用 Claude Code、Codex、Copilot 等代理写真实项目、想在保留控制权的前提下提升协作效率的开发者

`Shell` · Fork 30,569 · 🔗 [官网](https://aihero.dev/skills)

### 5. [pbakaus/impeccable](https://github.com/pbakaus/impeccable) — ⭐ 133,280（今日 +561）

> 给编码 Agent 装上设计词汇表：用具体命令引导、评审并拦截 AI 味界面。

Impeccable 是给 AI 编码工具用的界面设计技能包。执行 npx impeccable install 后，在 Claude Code、Cursor、Codex CLI 等 20 多种工具里用 /impeccable 斜杠命令调用。它针对一个很具体的问题：让 Agent 做页面，得到的往往是奶油底色、细衬线标题、紫色到蓝色渐变、卡片套卡片这类跨模型跨项目重复出现的「安全默认值」。它的解法是把「让它跳一点」这种模糊诉求换成 bolder、quieter、polish、critique 这样的明确动词，再用 init 生成的 PRODUCT.md 交代产品定位，让每次改动都有依据。

- ✨ Steer 系列命令（bolder、quieter、distill、colorize、typeset、layout、animate、delight、overdrive）用明确动词指挥 Agent 调视觉方向，每条命令都配一份针对该动作的 playbook 并指向单一目标
- ✨ critique 按可用性启发式给设计打分并排好修复优先级；audit 检查无障碍、性能、主题和响应式表现，问题按 P0（阻断）到 P3（打磨）分级
- ✨ 内置 62 条确定性规则的 slop 检测器，不依赖 LLM 也不需要 API key，能识别 Inter 一统天下、紫蓝渐变、卡片套卡片、灰字压在彩色背景上、每个标题都顶个圆角图标块这类 AI 味，也抓内边距过窄、标题层级跳级等质量问题
- ✨ live 模式在本地开发服务器上打开浮层，在浏览器里点选元素、循环切换变体，选中后直接写回源码；支持 Vite、Next、SvelteKit、Astro、Nuxt 和纯 HTML
- ✨ init 读代码后只问它推断不出来的信息（产品给谁用、要做什么、约束是什么）生成 PRODUCT.md；document 把现有视觉体系沉淀为 DESIGN.md，保证后续改动不偏离品牌
- ✨ 24 条命令覆盖收尾（polish、harden、clarify、adapt、optimize、onboard）和规划（shape、extract、generate），常用的可以用 pin 钉成 /audit 这样的独立快捷命令
- 👥 适合谁：已在用 Claude Code、Cursor 等工具做前端，想让界面摆脱模板感的开发者和设计师。

`Rust` · Fork 8,164 · 🔗 [官网](https://impeccable.style)

### 6. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) — ⭐ 277,715（今日 +390）

> 自带学习闭环、能自我进化的 AI agent，可跑在云端，通过 Telegram 等随时对话。

Hermes Agent 是 Nous Research 打造的开源 AI agent，最大特点是有内置的「学习闭环」：完成复杂任务后自动总结出技能，使用中不断自我改进，主动提醒自己沉淀知识，还能检索自己过去的会话记录，并借助 Honcho 建立对你的长期理解。它不绑定在你的笔记本上——可以跑在 5 美元 VPS、GPU 集群或按需唤醒的 serverless 环境里，环境空闲时休眠、几乎不花钱，你则可以从 Telegram 等平台远程指挥它。模型不锁定，用 hermes model 一条命令就能在 Nous Portal、OpenRouter、OpenAI 或自建端点之间切换，无需改代码。

- ✨ 完整 TUI 终端界面：多行编辑、斜杠命令自动补全、会话历史、中断后重定向、流式工具输出
- ✨ 单一网关接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音转写与跨平台会话连续
- ✨ 闭环学习：自主创建技能并在使用中自我改进，FTS5 会话检索配 LLM 摘要实现跨会话记忆，Honcho 用户建模，兼容 agentskills.io 标准
- ✨ 内置 cron 定时任务，用自然语言定义日报、夜间备份、每周审计，结果可推送到任意平台
- ✨ 可派生隔离子 agent 并行处理任务，也可用 Python 脚本通过 RPC 调用工具，把多步流水线压缩成零上下文开销的一轮
- ✨ 六种终端后端（本地、Docker、SSH、Modal、Daytona、Vercel Sandbox）外加插件后端，Daytona 与 Modal 支持空闲休眠、按需唤醒；并提供批量轨迹生成与压缩，方便训练下一代工具调用模型
- 👥 适合谁：想让 AI agent 长期驻留云端、跨 IM 平台随时使唤，并看重记忆与自我进化能力的开发者。

`Python` · Fork 63,861 · 🔗 [官网](https://hermesagent.com)

### 7. [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — ⭐ 117,470（今日 +1,526）

> T3 Code 是 agent 控制台，可用手机、网页或桌面端远程操控本机上的编码智能体。

T3 Code 是一个「agent harness 控制面」：它自己不训练模型，而是接管你电脑上已经装好并登录的编码智能体，让你在 iOS、Android、网页和 Electron 桌面端统一查看和控制它们运行。它解决的是 agent 只能在单机终端里跑、离开工位就断线的问题，并沿用你已有的 Claude Code、Codex、Cursor 等订阅，不必另买 API key。装一行 curl 脚本或 npx t3@latest 即可试用；运行 t3 会启动服务并打开本地 Web 应用，t3 service install 能让它常驻后台，再从手机远程接入。

- ✨ 一个界面统管本机多个编码智能体：Claude Code、Codex、Cursor、Grok Build、OpenCode、Antigravity、fx
- ✨ iOS、Android、Web、Electron 桌面四端覆盖，支持从手机或另一台机器远程访问
- ✨ 复用你已有的订阅和 CLI 登录状态，前提是这些工具已在本机安装并认证
- ✨ 安装轻量：一行 curl / PowerShell 脚本，或 npx t3@latest 免安装试用，t3 update 升级
- ✨ 可注册为后台服务常驻运行，并支持通过 MCP 让外部 agent 接入
- ✨ 提供权限模式、键盘快捷键、项目设置、外观偏好和多账号切换等细粒度控制
- 👥 适合谁：已经在用 Claude Code、Codex 等命令行 agent 写代码，并希望多端或远程操控它们的开发者。

`TypeScript` · Fork 19,151 · 🔗 [官网](https://t3.codes)

### 8. [affaan-m/ECC](https://github.com/affaan-m/ECC) — ⭐ 331,862（今日 +774）

> 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。

ECC 是一套面向 AI 编码代理的 harness 优化系统。它要解决的是：代理虽然能用，但每次都得重写提示、丢掉上下文、缺少安全边界。ECC 把技能（Skills）、直觉（Instincts）、记忆（Memory）、安全（Security）和“先调研后开发”的流程做成一层可安装的能力，并同时适配 Claude Code、Codex、Opencode、Cursor 等多种 harness。用法很轻：在 Claude Code 里跑引导式安装，或用原生插件命令装同一个 ecc@ecc 插件（两者别叠加）；另外还有 npm 包 ecc-universal、ecc-agentshield 和面向私有仓库的 GitHub App。项目为 MIT 许可，仓库本身永久免费。

- ✨ Skills 技能层：把常用工作流封装成代理可直接调用的技能，不用每次从零写提示
- ✨ Instincts 直觉机制：让代理在合适场景自动触发既定行为，减少人工干预
- ✨ Memory 记忆能力：在会话之间保留项目上下文，避免反复交代背景
- ✨ Security 安全防护：通过 ecc-agentshield 为代理行为加一层安全检查
- ✨ Research-first 开发流程：强调先调研、再动手的代理工作方式
- ✨ 跨 harness 适配：同一套能力覆盖 Claude Code、Codex、Opencode、Cursor 等，并支持插件、npm 包与 GitHub App 多种安装方式
- 👥 适合谁：使用 Claude Code、Cursor 等 AI 编码代理的个人开发者与团队。

`JavaScript` · Fork 48,281 · 🔗 [官网](https://ecc.tools)

### 9. [Niko1221/Strata](https://github.com/Niko1221/Strata) — ⭐ 71,649（今日 +567）

> 开源本地大模型运行引擎，一键安装即可在普通电脑上离线聊天、写代码、处理图片。

Strata 是一个免费开源的本地 AI 推理引擎与桌面应用，目标很直接：不用云账号、不用联网、不买新硬件，就在自己电脑上跑起大模型。它提供 Windows、Linux、macOS 三端安装包，装好后选一个模型就能开始聊天，首次启动会自动下载匹配你显卡的推理引擎。硬件覆盖 Intel、AMD、Nvidia 和 Apple 芯片，官方还针对不同显存准备了 Compact、Balanced、Ultra 等多档模型包，小到 6 GiB 显卡或 16 GiB 内存的 Mac 也能起步。除此之外还有终端版本，方便接入自己喜欢的编码工具。

- ✨ 跨平台一键安装：Windows、Linux、Mac 各有独立安装包，首次启动自动匹配显卡下载引擎
- ✨ 全硬件支持：Intel、AMD、Nvidia 显卡与 Apple 芯片都能跑，不绑定单一厂商
- ✨ 分档模型包：按显存和内存划分 Compact / Balanced / Ultra / SQ 系列，最低 6 GiB 显存或 4 GiB 显卡即可起步
- ✨ 官方预打包模型：Qwen4-35B-A3B、Qwen3.8-Flash-Next、腾讯 Hy4-Flash、Inkling 2 Mini 等，托管在 Hugging Face 直接取用
- ✨ 一体化桌面体验：聊天、文件与代码实时预览同窗口并列显示，支持本地图像处理
- ✨ 终端版本与工具接入：偏好命令行的用户可用 strata 命令，接入自选的编码工具
- 👥 适合谁：想在本地私密运行大模型的开发者、程序员和注重数据隐私的普通用户。

`C++` · Fork 8,032

### 10. [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) — ⭐ 4,798（今日 +541）

> 在 UEFI 驱动加载前解锁 NVIDIA 显卡 Tensor 算力限制的启动工具

这是一个基于 Rust 开发的 UEFI 预驱动层工具，专门用于解除 NVIDIA GeForce 显卡被限制的 Tensor 计算性能（包括 SS、ReBAR、TPC 等）。它不需要刷写 VBIOS，只要从 U 盘启动并执行解锁，之后就能自动进入 Windows、Linux、Hackintosh 或任何支持 EFI 启动的系统；只要断电或重启，就会恢复到原来的状态，因此风险可控。工具支持 GTX 16、RTX 20/30/40 等主流系列，并已提供兼容性矩阵、FAQ 和大量社区实测算力数据可供参考。

- ✨ UEFI 预驱动阶段解锁，无需刷写 VBIOS，断电即恢复原状
- ✨ 针对 Tensor 核心解锁，实测 FP16/BF16/TF32 吞吐最高约 2.6 倍，FP8 约 1.9 倍
- ✨ 覆盖 GTX 16、RTX 20/30/40 全系，兼容台式机、笔记本以及 eGPU 场景
- ✨ 可从启动介质直接运行，完成后自动引导 Windows、Linux、黑苹果等系统
- ✨ 支持解锁 SS、ReBAR、TPC 等能力，并附带诊断与回锁机制
- ✨ 提供逐卡兼容性矩阵、理论算力上限天梯图和丰富的社区实测记录
- 👥 适合谁：适合希望提升 GeForce 显卡 AI 推理和训练吞吐、又不想刷写 VBIOS 的开发者与发烧友。

`Rust` · Fork 400 · 🔗 [官网](https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html)


## 🚀 Show HN 今日新品

[Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model](https://news.ycombinator.com/item?id=51104266) · ⬆️ 219 · 💬 79

> Kanti TTS 开源神经语音合成模型仅254KB，纯CPU即可运行。

[Stem Fission, a new music source separation model](https://news.ycombinator.com/item?id=51094636) · ⬆️ 155 · 💬 46

> Hacker News 新品发布：Stem Fission 是一款新的音乐源分离模型，引发 46 条讨论。

[Windows 3.1 ported to WebAssembly, no emulator or VM](https://news.ycombinator.com/item?id=51104864) · ⬆️ 147 · 💬 75

> Show HN：有人把 Windows 3.1 移植到 WebAssembly，无需模拟器或虚拟机。


## 🧡 Product Hunt 今日榜

[NVIDIA Open Computer Agent (NOCA)](https://www.producthunt.com/products/nvidia) · Product Hunt

> 英伟达在Product Hunt发布开源AI代理NVIDIA Open Computer Agent，可实现安全的计算机自动化操作。

[Dinghy Chat](https://www.producthunt.com/products/dinghy-2) · Product Hunt

> Dinghy Chat 今日发布，是 Crisp 与 Intercom 的简洁开源替代品。

[Wee Woo](https://www.producthunt.com/products/wee-woo) · Product Hunt

> Product Hunt 今日新品 Wee Woo：为你的 MacBook 当安全守卫的软件。

[Perplexity Guardian 1 Decider](https://www.producthunt.com/products/perplexity-ai) · Product Hunt

> Perplexity Guardian 1 Decider 发布：一款单次扫描即可为威胁打分的快速安全模型

[Cloudy](https://www.producthunt.com/products/cloudy-7) · Product Hunt

> Cloudy 发布：仅 567 KB，把 Cloudflare Workers 放进 Mac 菜单栏，随时管理。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了个网页，给小镇定一条怪规矩，方块人就演给你看](https://www.v2ex.com/t/1268788) · 💬 0 回复

> 这位独立开发者做了个网页，给小镇定一条怪规矩，方块人就自动演给你看。

[签页集 Tabfolio —— 又一款书签新标签页](https://www.v2ex.com/t/1268786) · 💬 0 回复

> 独立开发者发布签页集 Tabfolio，一款把书签变成新标签页的浏览器扩展。

[做了一个 ZFS 模拟器，可以在网页上直接控制一个 zpool 从而熟悉 ZFS 的日常操作](https://www.v2ex.com/t/1268784) · 💬 0 回复

> 开发者在网页上做出 ZFS 模拟器，可直接操作 zpool，熟悉 ZFS 日常操作。

[\[送终身 License\] 支持语音输入和实时字幕的 Mac 翻译工作台，主要不想用沉浸式翻译了](https://www.v2ex.com/t/1268781) · 💬 1 回复

> 独立开发者发布支持语音输入和实时字幕的Mac翻译工作台并送终身License，称不想再用沉浸式翻译。

[告别 LibreOffice 内存爆炸与 AGPL 陷阱：我开源了一套纯 Rust 跨平台 Office 渲染引擎 oxpage（附零后端 WASM 在线演示）](https://www.v2ex.com/t/1268774) · 💬 0 回复

> 独立开发者开源纯 Rust 跨平台 Office 渲染引擎 oxpage，附零后端 WASM 在线演示。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | 把一句话变成整套 2D 游戏精灵、地图乃至可玩网页游戏的 Agent 技能集 | `Python` | 13,705 | +2,086 |
| 2 | [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | TypeScript 写的渲染引擎，让 AI agent 帮你做视频、动效、3D 和游戏，… | `TypeScript` | 8,280 | +295 |
| 3 | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 开源 RAG 引擎，融合 Agent 能力，为 LLM 构建高质量上下文层。 | `Go` | 96,850 | +280 |
| 4 | [mattpocock/skills](https://github.com/mattpocock/skills) | 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编… | `Shell` | 361,298 | +1,134 |
| 5 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 给编码 Agent 装上设计词汇表：用具体命令引导、评审并拦截 AI 味界面。 | `Rust` | 133,280 | +561 |
| 6 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 自带学习闭环、能自我进化的 AI agent，可跑在云端，通过 Telegram 等随时对… | `Python` | 277,715 | +390 |
| 7 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | T3 Code 是 agent 控制台，可用手机、网页或桌面端远程操控本机上的编码智能体。 | `TypeScript` | 117,470 | +1,526 |
| 8 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。 | `JavaScript` | 331,862 | +774 |
| 9 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | 开源本地大模型运行引擎，一键安装即可在普通电脑上离线聊天、写代码、处理图片。 | `C++` | 71,649 | +567 |
| 10 | [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) | 在 UEFI 驱动加载前解锁 NVIDIA 显卡 Tensor 算力限制的启动工具 | `Rust` | 4,798 | +541 |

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
