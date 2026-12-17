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

# 🔥 GitHub 每日 Trending · 2026-12-17

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — ⭐ 108,978（今日 +2,118）

> 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI 编码代理设计。

HyperFrames 是 HeyGen 开源的 AI 视频编辑器：用 HTML、CSS、JavaScript、媒体素材和可定位动画描述画面，最终确定性渲染为 MP4，无需 React。它解决的核心问题是——视频编辑通常离不开复杂时间轴软件，AI 代理也无法直接理解工程文件；而在这里，视频就是代码，你可以让 Claude Code、Codex、Cursor 直接改写某一帧上的文字、加快剪辑节奏或更换字幕。它提供四种使用方式：浏览器里的 Studio（免安装、免费 HeyGen 账号登录）、Mac/Windows/Linux 桌面应用、通过 skills 接入你自己的编码代理，以及直接调用 hyperframes CLI。

- ✨ 四种入口：浏览器 Studio、桌面应用、AI 编码代理 skills、命令行 CLI
- ✨ 用 HTML/CSS/JS 加媒体素材和可定位动画组合画面，确定性渲染为 MP4
- ✨ 自然语言编辑：请求加大标题、加快剪辑或换字幕时，只改对应局部而非整体重做
- ✨ 支持自带素材剪辑，也支持复刻参考视频
- ✨ 内置 HyperFrames agent，可在 Studio 中免写代码完成制作与修改
- ✨ 提供组件目录（Catalog）、示例库（Showcase）和快速上手文档
- 👥 适合谁：前端开发者、AI 编码代理用户，以及想用代码或自然语言做视频、不愿学传统剪辑软件的创作者。

`TypeScript` · Fork 10,157 · 🔗 [官网](https://hyperframes.studio)

### 2. [mksglu/context-mode](https://github.com/mksglu/context-mode) — ⭐ 41,863（今日 +794）

> 把工具输出挡在上下文窗口之外的免费本地插件，支持 11 种编码代理

编码代理读文件、跑命令、抓网页时，所有原始输出都会被放进上下文窗口，很快就会占满。Context Mode 是一个免费、本地运行的插件，它把这些操作放进本地沙箱执行，完整输出留在你机器上的 SQLite 索引里，只把代理真正需要的那部分返回给它。安装时选择你使用的代理（Claude Code、Codex、Gemini CLI、Copilot CLI 等 11 种），装好后就能像平时一样工作。插件零遥测，数据都在 ~/.context-mode 下按项目分库，装完即可离线使用。README 给出的基准显示，在 36 条原始输出超过 10KB 的记录上，回复体积中位数比原始输出小 99.4%。

- ✨ 本地沙箱执行工具调用，完整输出保存在本机 SQLite 索引中，不进入上下文窗口
- ✨ SQLite FTS5 全文检索，代理按需检索并取回所需片段，而不是整段读入
- ✨ Code Mode：代理写一小段脚本处理数据，只有脚本打印的内容才进入上下文
- ✨ 一次完整调试会话从 281,261 字节压缩到 3,266 字节，约 70K token 降到约 817 token
- ✨ 压缩后恢复：44 万字节的会话记录可压缩成约 2KB 的块继续接力
- ✨ 零遥测、数据全部留在本机，装完可离线运行，覆盖 11 种编码代理和 9 个 MCP 工具
- 👥 适合谁：日常用 Claude Code、Codex、Gemini CLI 等代理做开发，常被长输出占满上下文的工程师

`JavaScript` · Fork 2,761 · 🔗 [官网](https://contextmode.ai)

### 3. [yetone/magpie](https://github.com/yetone/magpie) — ⭐ 49,633（今日 +404）

> 把多个 AI 订阅额度汇成共享池，让任意 agent 都能使用任意模型

magpie 是一个本地运行的聚合网关，把你在 Claude、ChatGPT、Copilot、Gemini、GLM Coding Plan、Kimi Code 等平台订阅的账号、按量付费的 API key 和本地模型统一管理起来。每个 agent 原本都把模型配置写死在各自的格式里，导致买来的订阅只能用在对应的那个 agent 上；magpie 让你只需修改 agent 配置里的一个关键项，就能从同一个列表里为任意 agent 挑选任意模型。安装后你可以通过菜单栏应用、窗口、TUI、Web UI 或 CLI 使用它。

- ✨ 订阅池化：把已登录的 Claude、ChatGPT、Copilot、Gemini、Grok 订阅、按 key 售卖的 coding plan（GLM、Kimi Code、Volcengine、Bailian、StepFun）、按量付费 key 与本地模型全部纳入统一的池子中
- ✨ 为任意 agent 选择任意模型：从统一列表中选择，magpie 会自动改写该 agent 自身配置文件里那个关键的 key 或 base URL
- ✨ 额度耗尽时自动接管：同一供应商的下一个账号会接手，路由组则会切换到其它模型或供应商，agent 端不会感知到中断；只有一个账号且没有配置路由组时，错误才会真正返回给 agent
- ✨ 隐私掩码：在 Settings → Privacy 中开启后（默认关闭），prompt 里的 key、密码和邮箱会在本机脱敏后再发出请求，并在收到回复时还原
- ✨ 支持多种运行形态：在 macOS、Windows、Linux 上，提供菜单栏应用、窗口、TUI、Web UI 和 CLI，并支持在 Docker 与 Termux 中运行
- ✨ 安装与更新方便：一行 curl 安装脚本可选 --gui 或 --tui，支持 --proxy 和 --mirror 参数，以及 Nix、go install、Docker 镜像；每次发布都会自动更新，并附带 GitHub Actions 构建证明；卸载时会把各 agent 的配置还原
- 👥 适合谁：同时使用多个 agent、多个供应商或多个账号的开发者；只用单一 agent 和单一订阅的人不需要使用。

`Go` · Fork 4,674 · 🔗 [官网](https://usemagpie.ai)

### 4. [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — ⭐ 125,348（今日 +364）

> 为 AI 编程代理打包的 25 个生产级工程技能，把资深工程师的工作流和质量关卡固化下来。

这是一套面向 AI 编程代理的「技能包」：把资深工程师在造软件时用的工作流、质量门禁和最佳实践写成结构化技能，让代理在开发的每个阶段都按同一套规矩办事。它解决的是 AI 写代码时流程随意、跳过测试、缺少评审的问题——用 9 个斜杠命令把开发切成定义、规划、构建、验证、评审、上线六段，每个命令自动挂载对应技能。通过 npx skills add 可一键装进 Claude Code、Cursor、Codex、Copilot、Cline 等 70 多个代理，也支持插件市场和本地目录方式集成。

- ✨ 9 个生命周期斜杠命令：/spec、/plan、/build、/test、/constraints、/review、/webperf、/code-simplify、/ship，每个自动激活对应技能
- ✨ 共 25 个技能，也可按需单独安装，例如 code-review-and-quality 做五维评审、interview-me 一次一问地追问需求、test-driven-development 强制红绿重构
- ✨ /build auto 模式：批准一次计划后自动实现所有任务，仍然每任务测试驱动、逐个提交，遇失败或高风险步骤会暂停
- ✨ 技能按上下文自动触发：设计 API 时启用 api-and-interface-design，写 UI 时启用 frontend-ui-engineering
- ✨ 一条命令跨代理安装（npx skills add，支持 70+ 代理），并提供 Claude Code 插件市场、Cursor 的 .cursor/skills 与 rules 分离方案、Antigravity CLI 原生插件等集成方式
- ✨ 把项目级的硬性约束集中到 /constraints：一次决定、处处强制执行，避免规则散落
- 👥 适合谁：使用 Claude Code、Cursor、Codex 等 AI 编程代理，希望让代理稳定产出生产级代码的开发者与团队。

`JavaScript` · Fork 13,066 · 🔗 [官网](https://skills.addy.ie)

### 5. [commaai/openpilot](https://github.com/commaai/openpilot) — ⭐ 64,869（今日 +359）

> 面向机器人的开源操作系统，为 325+ 款车型升级驾驶辅助系统

openpilot 是 comma 开源的机器人操作系统，目前为 325+ 款车型升级原厂驾驶辅助系统。在车上使用需要四样东西：comma four 设备、安装地址 openpilot.comma.ai、受支持的车型，以及连接车辆的车载线束，装好后按官方 setup 指引即可上车。开发者可以从 master 或 release/nightly 分支入手，参与 Discord 社区、阅读贡献文档、使用 tools 目录与 docs.comma.ai，代码以 MIT 协议开源。

- ✨ 支持 325+ 款车型的驾驶辅助升级，车型清单见 docs/CARS.md
- ✨ 提供 release、staging、nightly、nightly-dev 等多分支安装 URL，可按稳定性需求选择
- ✨ 适配 comma four、comma 3X、chestnut 等硬件，也支持非即插即用的其他硬件方案
- ✨ MIT 协议开源，配套 Discord 社区、贡献文档、tools 工具目录和 docs.comma.ai 文档站
- ✨ 遵循 ISO26262 指南，安全模型相关代码以 C 编写在 opendbc 和 panda 中
- ✨ 每次提交运行软件在环测试，opendbc 为每款支持车型提供安全测试，内部还有硬件在环测试套件
- 👥 适合谁：想给爱车加装开源驾驶辅助的车主，以及做机器人、自动驾驶研发的开发者

`Python` · Fork 11,548 · 🔗 [官网](https://comma.ai/openpilot)

### 6. [JustVugg/colibri](https://github.com/JustVugg/colibri) — ⭐ 56,862（今日 +269）

> 纯 C 编写的分层推理引擎，让普通电脑跑起千亿参数 MoE 大模型

colibri 是一个用纯 C 写的推理引擎，专门用来在你自己已有的硬件上运行超大规模的开源 MoE 模型。它利用 MoE 模型每次推理只激活少量专家的特点，把热专家放在 GPU、温专家放在内存、冷专家放在 NVMe 上按需流式读取；这样一来，744B 的 GLM-5.2 在 int4 量化下只需约 9.9 GB 常驻内存即可启动。它提供一键安装脚本，自动检测内存、磁盘和显卡，推荐能装下的模型，编译或下载引擎，支持断点续传下载模型，随后启动 Web 面板，并暴露 OpenAI 与 Anthropic 兼容接口。

- ✨ 分层专家调度：热专家驻留 GPU（CUDA/Vulkan）、温专家放 RAM、冷专家从 NVMe 流式读取，按 token 需要加载
- ✨ 十三个引擎覆盖多类模型：GLM-5.2/5.3、Kimi K3、DeepSeek V4 Flash、Qwen3.6、OLMoE 等十个语言模型，Qwen-Image-2.1 图像模型，以及 Laya、GLiNER2.5-Decide 决策模型
- ✨ 直接读取社区已发布的 GGUF 文件，无需转换即可运行
- ✨ 一键安装：START-HERE.bat 或 start-here.sh 自动探测硬件、推荐放得下的模型、按需为 CPU/Vulkan/CUDA 编译，缺依赖时打印安装命令
- ✨ 模型下载支持进度显示与断点续传，中断后重跑可接着下载
- ✨ 启动后开箱即用的 Web 控制台，并提供 OpenAI 兼容的 /v1 与 Anthropic 兼容的接口地址供其他应用接入
- 👥 适合谁：想在消费级电脑或单卡工作站上本地跑大 MoE 模型的开发者与自建服务爱好者

`C` · Fork 6,863 · 🔗 [官网](https://justvugg.github.io/colibri)

### 7. [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) — ⭐ 135,875（今日 +237）

> 用 Rust 编写的开源远程桌面，可自托管，是 TeamViewer 的开源替代品

RustDesk 是一个用 Rust 编写的开源远程桌面应用，定位是 TeamViewer 的自托管替代品。它开箱即用、无需配置，安装后即可建立远程连接；同时把数据的控制权完全交给你：你可以使用官方提供的 rendezvous/relay 服务器，也可以按官方文档自建服务器，甚至参照 rustdesk-server-demo 写一个自己的中继服务。官方提供 Windows、macOS、Linux 的安装包与 nightly 构建，Android 可从 F-Droid 获取，Linux 上还有 Flathub 版本；如需进阶功能可选 RustDesk Server Pro。

- ✨ 开箱即用的远程桌面连接，安装后无需额外配置即可使用
- ✨ 支持自建 rendezvous/relay 服务器，数据完全由自己掌控
- ✨ 可选用官方公共服务器，或基于 server-demo 自行实现中继服务端
- ✨ 跨平台：Windows、macOS、Linux 桌面端，Android 可通过 F-Droid 安装，Linux 另有 Flathub 版本
- ✨ 提供正式 release 与 nightly 构建，可直接下载二进制文件
- ✨ 界面与文档支持数十种语言的社区翻译，含中文、日语、法语、德语、西班牙语等
- 👥 适合谁：注重数据隐私、希望自托管远程桌面来替代 TeamViewer 的个人用户、IT 运维与企业团队

`Rust` · Fork 22,408 · 🔗 [官网](https://rustdesk.com)

### 8. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) — ⭐ 41,383（今日 +222）

> 检测你的 CPU、GPU 与内存，用一条命令告诉你硬件能跑哪些开源大模型

llmfit 是一个 Rust 写的终端工具，专门回答「我这台机器到底能跑哪个开源大模型」。它自动识别 CPU 核心、系统内存、独显与集显、VRAM 以及统一内存架构（NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI），再结合模型参数量、上下文长度和量化格式（GGUF、AWQ、GPTQ、EXL2）推算显存占用与 tok/s，按质量、速度、匹配度、上下文四个维度打分排序。默认进入交互式 TUI，也提供经典 CLI、Web 面板和 REST API。

- ✨ 硬件自动探测：识别 CPU 核心数、系统内存、可用的独立显卡与集成显卡、VRAM 及统一内存架构（NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI）
- ✨ 模型兼容性引擎：按参数量、上下文长度与 GGUF/AWQ/GPTQ/EXL2 量化格式推算显存占用和吞吐，从质量、速度、匹配度、上下文四个维度给每个模型打分
- ✨ 交互式 TUI 与 Web 面板：零依赖的终端界面开箱即用，另附功能更全的 Web Dashboard，并暴露 /api/v1/system、/api/v1/models 等 JSON 接口，方便接入编排器与自动化部署流水线
- ✨ 集群模式：指向 Kubernetes 集群（llmfit cluster init --kubernetes）、Ray dashboard 或手写的 cluster.toml，针对当前空闲 GPU 为模型家族的 vLLM 可服务变体排名，展示张量并行、流水线并行布局会占用哪些卡，并估算并发会话数
- ✨ 实测基准与社区回传：下载并服务模型后测出真实 tok/s，结果先落地本地并替换表格里的估算值，还能直接从 TUI 以 PR 形式贡献回项目，让别人在相同硬件上直接看到实测数字
- ✨ 多卡与运行时适配：支持多 GPU、MoE 架构、动态量化选择和速度估算，兼容 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时，覆盖 macOS、Linux 与 Windows
- 👥 适合谁：在本地跑开源模型的开发者，以及需要做模型选型和多卡、集群部署规划的工程师

`Rust` · Fork 2,723

### 9. [wshobson/agents](https://github.com/wshobson/agents) — ⭐ 43,858（今日 +221）

> 一套 Markdown 组件，适配七种 AI 编程工具，含 94 个插件、199 个 agent 和 186 个 skill

这个仓库维护一份统一的插件、agent、skill 和命令集合，维护者只写一遍 Markdown，适配层就会为 Claude Code、Codex CLI、Cursor、OpenCode、Antigravity CLI、GitHub Copilot 和 Pi 生成各自所需的格式，并由 CI 校验产物。它解决的问题是：同一套工作流需要针对多个工具重复编写和维护内容。目录包含 94 个插件：92 个本地插件，另含 2 个外部条目；覆盖 Python/JS 开发、代码审查、测试、基础设施和安全等方向，可按所用工具选择插件市场或 make 安装命令接入。

- ✨ 一次编写、多工具适配：在 Claude Code 插件格式的 Markdown 中维护源文件，适配器将其转换为各 harness 所需格式，并映射模型别名与工具权限
- ✨ 规模完整的组件目录：94 个插件，含 199 个 agent、186 个 skill 和 103 个命令，涵盖 python-development、javascript-typescript、developer-essentials、security-scanning 等主题
- ✨ 针对各工具的安装方式与能力矩阵：Claude Code 与 Cursor 可通过插件市场安装，其余工具通过 make install-* 生成产物，docs/harnesses.md 列出各工具支持的模型映射、权限与 hook 差异
- ✨ CI 自动生成与严格校验：make generate-all、make validate STRICT=1、make garden 用于生成产物、校验结构并整理文档
- ✨ 内置 plugin-eval 质量评估：无需模型调用即可对单个 skill 打分，另有 LLM judge 和蒙特卡洛层，但这些实验层评估尚未经过人工标注验证
- ✨ Verified 工作流评分卡：在固定测试集上，按工具和模型多次重复运行并公布置信区间；这是独立于免费 MIT 目录的付费层，由维护者创立的 Major7 Apps 提供
- 👥 适合谁：同时使用多个 AI 编程工具的开发者、需要可复用 agent/skill 工作流规范的团队

`Python` · Fork 4,639 · 🔗 [官网](https://sethhobson.com)

### 10. [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) — ⭐ 38,327（今日 +196）

> Anthropic 官方开源插件集，把 Claude 变成各岗位的专员。

这是 Anthropic 官方维护的 11 个插件集合，面向 Claude Cowork 和 Claude Code。插件把某个岗位需要的技能、外部工具连接器、斜杠命令和子代理打包在一起，比如销售、法务、财务、产品管理、数据分析、客户支持、营销、企业搜索和生物研究。它解决的问题是：不仅让 Claude 理解任务目标，还能让它了解公司偏好如何完成工作、使用哪些工具和数据、关键流程如何处理。每个插件都由纯 markdown 和 JSON 文件组成，没有代码，也没有构建步骤；修改 .mcp.json 就能替换连接器，修改 skill 文件就能写入公司术语、组织架构和流程，让它真正贴合团队。用 /sales:call-prep、/data:write-query 这类命令触发，技能会在相关时自动启用。

- ✨ 11 个按岗位划分的插件（覆盖销售、法务、财务、数据分析、客户支持、业务管理、营销、企业搜索、生物研究等）
- ✨ 技能自动触发；斜杠命令显式触发（如 /sales:call-prep、/finance:reconciliation）
- ✨ 通过 MCP 连接器接入 CRM、项目管理工具、数据仓库、邮件、文档和聊天工具
- ✨ 纯文件结构（plugin.json、.mcp.json、commands、skills），没有代码，也没有构建步骤
- ✨ 可以修改 .mcp.json 替换工具栈，并在 skill 文件中写入公司术语和流程进行定制
- ✨ cowork-plugin-management 插件支持创建新插件或改造现有插件
- 👥 适合谁：知识工作者、各职能团队，以及希望把公司流程沉淀进 Claude 的团队负责人。

`Python` · Fork 4,323


## 🚀 Show HN 今日新品

[Building a peer to peer "internet"](https://news.ycombinator.com/item?id=50864434) · ⬆️ 236 · 💬 144

> Show HN 热帖：有人构建点对点“互联网”，获 236 分、144 条评论热议。

[I'm 80 and built a wisdom playground with AI](https://news.ycombinator.com/item?id=50927560) · ⬆️ 226 · 💬 48

> 80岁老人用AI打造 Wisdom Playground 智慧乐园，Hacker News 获226分。

[No Slop UI](https://news.ycombinator.com/item?id=50865101) · ⬆️ 220 · 💬 146

> Show HN 发布 No Slop UI，主打拒绝 AI 生成粗糙感的界面设计，获 182 分、126 条评论热议。


## 🧡 Product Hunt 今日榜

[Solid Labs](https://www.producthunt.com/products/solid-labs) · Product Hunt

> Solid Labs 在 Product Hunt 发布：基于真实素材的 AI 视频广告创意引擎。

[Willow Notetaker](https://www.producthunt.com/products/willow-voice) · Product Hunt

> Willow Notetaker 在 Product Hunt 发布：无需邀请机器人，即可自动记录会议笔记。

[Tempo](https://www.producthunt.com/products/tempo-labs) · Product Hunt

> Tempo 是一款可直接对接生产代码的设计画布，今天在 Product Hunt 发布。

[Kea by Heard Labs](https://www.producthunt.com/products/kea-by-heard-labs) · Product Hunt

> He

[Validere](https://www.producthunt.com/products/validere) · Product Hunt

> Product Hunt 今日新品 Validere：一款环境运营管理软件。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[我做了个叫“城探”的出行工具，选个范围，随机找个地方逛逛（鸿蒙和 Android）](https://www.v2ex.com/t/1265446) · 💬 0 回复

> 独立开发者推出出行工具「城探」，支持鸿蒙与 Android，选定范围后随机选点带你去逛。

[上课偷吃零食有多难？我专门做了个游戏验证了一下](https://www.v2ex.com/t/1265444) · 💬 0 回复

> 独立开发者在V2EX分享自制小游戏，验证上课偷吃零食到底有多难。

[给 Obsidian 做了个 AI 插件：回答带出处，它记住了你什么也能直接看、直接改](https://www.v2ex.com/t/1265439) · 💬 0 回复

> 开发者给 Obsidian 做了个 AI 插件，回答会标注出处，还能直接查看和修改它记住的内容。

[我是大嘴，把你电脑中不需要的文件交给我！](https://www.v2ex.com/t/1265434) · 💬 10 回复

> 独立开发者大嘴发布作品帖：让大嘴帮你清理电脑中不需要的文件。

[做了个给产品经理和运营用的办公 Agent：只跟一个主控说话，它去调 Claude / GPT / Gemini / 豆包干活](https://www.v2ex.com/t/1265432) · 💬 0 回复

> 独立开发者做了一款办公 Agent，用户只与主控对话，由它调用 Claude、GPT、Gemini 和豆包完成任务。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI… | `TypeScript` | 108,978 | +2,118 |
| 2 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 把工具输出挡在上下文窗口之外的免费本地插件，支持 11 种编码代理 | `JavaScript` | 41,863 | +794 |
| 3 | [yetone/magpie](https://github.com/yetone/magpie) | 把多个 AI 订阅额度汇成共享池，让任意 agent 都能使用任意模型 | `Go` | 49,633 | +404 |
| 4 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 为 AI 编程代理打包的 25 个生产级工程技能，把资深工程师的工作流和质量关卡固化下来。 | `JavaScript` | 125,348 | +364 |
| 5 | [commaai/openpilot](https://github.com/commaai/openpilot) | 面向机器人的开源操作系统，为 325+ 款车型升级驾驶辅助系统 | `Python` | 64,869 | +359 |
| 6 | [JustVugg/colibri](https://github.com/JustVugg/colibri) | 纯 C 编写的分层推理引擎，让普通电脑跑起千亿参数 MoE 大模型 | `C` | 56,862 | +269 |
| 7 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 用 Rust 编写的开源远程桌面，可自托管，是 TeamViewer 的开源替代品 | `Rust` | 135,875 | +237 |
| 8 | [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 检测你的 CPU、GPU 与内存，用一条命令告诉你硬件能跑哪些开源大模型 | `Rust` | 41,383 | +222 |
| 9 | [wshobson/agents](https://github.com/wshobson/agents) | 一套 Markdown 组件，适配七种 AI 编程工具，含 94 个插件、199 个 ag… | `Python` | 43,858 | +221 |
| 10 | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic 官方开源插件集，把 Claude 变成各岗位的专员。 | `Python` | 38,327 | +196 |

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
