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

# 🔥 GitHub 每日 Trending · 2027-01-02

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [t8y2/motty](https://github.com/t8y2/motty) — ⭐ 7,090（今日 +124）

> 把终端、SFTP、端口转发、远程桌面和 AI 助手装进一个窗口的开源 SSH 客户端。

Motty 是一款 Go 写的原生桌面 SSH 客户端，终端、SFTP 文件面板、端口转发、VNC/RDP 远程桌面和 AI 助手共用同一个窗口，不用为传文件另开应用、为看屏幕另开浏览器标签页。主机支持分组、标签、颜色和图标，可从 OpenSSH config、PuTTY、MobaXterm 等十余种来源导入，密码保存在 AES-256-GCM 保险库、密钥交给系统密钥存储。它也提供 Docker 镜像（t8y2/motty-web），能在浏览器里跑，适合 NAS 或无头服务器。

- ✨ 终端、SFTP 面板、端口转发、VNC/RDP 与 AI 助手共用同一窗口
- ✨ 主机分组、标签、颜色、图标管理，从 OpenSSH config、PuTTY、MobaXterm 等导入
- ✨ AES-256-GCM 保险库存密码，密钥放在系统密钥存储
- ✨ 分屏后在 shell 旁边直接看主机 CPU、内存、磁盘与网络曲线
- ✨ 本地/远程/SOCKS5/HTTP CONNECT 等隧道规则保存为条目，默认只绑定回环，随所属 SSH 标签关闭而停止
- ✨ VNC、RDP 可经 SSH 主机跳转，适用于只监听本机回环的服务端
- 👥 适合谁：经常管理多台 Linux 服务器的运维、后端与运维安全工程师，以及需要远程桌面和跳板机的人。

`Go` · Fork 642 · 🔗 [官网](https://motty.page)

### 2. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) — ⭐ 42,578（今日 +45）

> 检测你的 CPU、GPU 与内存，用一条命令告诉你硬件能跑哪些开源大模型

llmfit 是一个 Rust 写的终端工具，专门回答「我这台机器到底能跑哪个开源大模型」。它自动识别 CPU 核心、系统内存、独显与集显、VRAM 以及统一内存架构（NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI），再结合模型参数量、上下文长度和量化格式（GGUF、AWQ、GPTQ、EXL2）推算显存占用与 tok/s，按质量、速度、匹配度、上下文四个维度打分排序。默认进入交互式 TUI，也提供经典 CLI、Web 面板和 REST API。

- ✨ 硬件自动探测：识别 CPU 核心数、系统内存、可用的独立显卡与集成显卡、VRAM 及统一内存架构（NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI）
- ✨ 模型兼容性引擎：按参数量、上下文长度与 GGUF/AWQ/GPTQ/EXL2 量化格式推算显存占用和吞吐，从质量、速度、匹配度、上下文四个维度给每个模型打分
- ✨ 交互式 TUI 与 Web 面板：零依赖的终端界面开箱即用，另附功能更全的 Web Dashboard，并暴露 /api/v1/system、/api/v1/models 等 JSON 接口，方便接入编排器与自动化部署流水线
- ✨ 集群模式：指向 Kubernetes 集群（llmfit cluster init --kubernetes）、Ray dashboard 或手写的 cluster.toml，针对当前空闲 GPU 为模型家族的 vLLM 可服务变体排名，展示张量并行、流水线并行布局会占用哪些卡，并估算并发会话数
- ✨ 实测基准与社区回传：下载并服务模型后测出真实 tok/s，结果先落地本地并替换表格里的估算值，还能直接从 TUI 以 PR 形式贡献回项目，让别人在相同硬件上直接看到实测数字
- ✨ 多卡与运行时适配：支持多 GPU、MoE 架构、动态量化选择和速度估算，兼容 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时，覆盖 macOS、Linux 与 Windows
- 👥 适合谁：在本地跑开源模型的开发者，以及需要做模型选型和多卡、集群部署规划的工程师

`Rust` · Fork 2,816

### 3. [google/osv-scanner](https://github.com/google/osv-scanner) — ⭐ 12,737（今日 +144）

> Google 开源的漏洞扫描器，基于 OSV.dev 数据库定位项目依赖中的已知漏洞

OSV-Scanner 是 OSV.dev 的官方前端，也是 OSV-Scalibr 的命令行接口，用来把项目的依赖清单和影响这些依赖的已公开漏洞对应起来。它覆盖 C/C++、Go、Java、JavaScript、Python、Rust 等十余种语言生态，以及 npm、pip、maven、go modules、cargo 等包管理器，支持递归扫描源码目录、检测 Linux 系统包漏洞和容器镜像扫描。由于 OSV 格式以机器可读方式精确描述受影响版本，告警更准确，也更容易据此修复。可直接从 releases 下载二进制，或用 go install 安装 v2。

- ✨ 递归扫描源码目录，识别 package.json、go.mod、pom.xml 等 19+ 种 lockfile 并报告漏洞
- ✨ 基于 call analysis 进行调用分析，判断漏洞函数是否真的被项目使用，从而减少误报
- ✨ 容器镜像分层扫描，覆盖 Alpine、Debian、Ubuntu 系统包以及 Go、Java、Node、Python 产物
- ✨ 以 OSV.dev 为底层数据库，汇总 GitHub Security Advisories、RustSec、Ubuntu 安全公告等权威来源
- ✨ 引导式修复建议，根据依赖深度、最低严重级别、修复策略和投入产出比推荐升级版本
- ✨ 检测 vendored 的 C/C++ 代码并扫描其漏洞
- 👥 适合谁：需要为多语言项目、容器镜像做依赖漏洞排查的开发者和安全团队

`Go` · Fork 983 · 🔗 [官网](https://google.github.io/osv-scanner/)

### 4. [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird) — ⭐ 73,711（今日 +161）

> 一个基于 Web 标准自研引擎、真正独立的开源浏览器

Ladybird 是一个不依赖现有浏览器内核的独立浏览器项目，用自研引擎按 Web 标准实现网页渲染与脚本执行。它目前处于 alpha 阶段，部分网站无法正常打开，偶尔会崩溃；用户可在浏览器内上报故障站点，崩溃后可查看崩溃报告并决定是否发送。官方为 Linux、macOS、Windows 提供 alpha 版下载，也支持自行编译。项目采用多进程架构：不同站点的文档在各自的沙箱化渲染进程中运行，图像解码和网络连接也在进程外按站点隔离处理，以增强抵抗恶意内容的能力。

- ✨ 自研 Web 渲染引擎，按 Web 标准构建，不基于任何现有浏览器内核
- ✨ 多进程架构：主 UI 进程、WebContent 渲染进程，以及负责网络、图像解码、合成、媒体等任务的辅助进程
- ✨ 按站点隔离进程：来自不同站点的文档在各自独立的沙箱渲染进程中运行
- ✨ 图像解码与网络连接在进程外完成，且按站点分离，以更安全地处理恶意内容
- ✨ 内置故障反馈：在浏览器内一键上报坏站点，崩溃后可查看崩溃报告并选择是否发送
- ✨ 跨平台支持 Linux、macOS、众多 *Nix 与 Windows，提供官方 alpha 下载和自行构建路径
- 👥 适合谁：对浏览器引擎与 Web 标准实现感兴趣的开发者，以及想参与开源浏览器建设的贡献者

`Rust` · Fork 3,566 · 🔗 [官网](https://ladybird.org)

### 5. [unslothai/unsloth](https://github.com/unslothai/unsloth) — ⭐ 86,698（今日 +200）

> 一站式本地桌面应用，跑模型也能训模型，从推理到微调全包了

Unsloth 是一个本地桌面应用，把「跑模型」和「训模型」这两件事塞进同一个界面。以前想在自己电脑上试 Qwen4、DeepSeek-V4、Gemma 4 这类新模型，或者拿自己的数据微调一个 LoRA，得装一堆依赖、写脚本、和显存较劲；现在下载安装包点开就能用。它对硬件相当宽容：Windows、macOS、Linux 都支持，NVIDIA、AMD、Intel 显卡、CPU、Vulkan 后端乃至多卡环境都能跑。训练侧宣称比常规方案快 2 倍、省 70% 显存且不掉精度，覆盖 LoRA、QLoRA、全量微调、RL/GRPO/DPO 等玩法，训完可直接导出 GGUF、NVFP4、FP8 等格式部署。装完还能把本地模型接进 Claude Code、Codex 和 MCP，或者通过 OpenAI 兼容 API 对外服务。

- ✨ 图形界面下运行与训练 LLM、扩散、TTS、embedding、语音等多种模型，支持 GGUF、MLX、NVFP4、FP8 格式
- ✨ 微调提速 2 倍、显存省 70% 且不掉精度，涵盖 LoRA、QLoRA、全量微调、预训练、RL、GRPO、DPO
- ✨ 把本地模型接入 Claude Code、Codex、MCP，支持工具调用与代码执行，还能操作桌面和浏览器、填表单、读 PDF
- ✨ 内置私有无限的联网搜索、深度研究与 RAG，并用滚动上下文窗口做自动压缩
- ✨ 一键导出 GGUF、NVFP4、FP8 等格式部署，也能用 OpenAI 兼容 API 对外提供模型服务
- ✨ 通过局域网或 Cloudflare 加密 HTTPS 远程访问本地模型，并可为模型执行的命令设置沙箱限制文件访问
- 👥 适合谁：想在自己电脑上低成本跑模型、做微调的开发者，以及需要数据不出本地的团队

`Python` · Fork 8,139 · 🔗 [官网](https://unsloth.ai)

### 6. [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech) — ⭐ 14,888（今日 +195）

> 开源模型搭的低延迟语音智能体，一条命令全本地跑通对话

这是一个完全运行在你电脑上的实时语音对话智能体，不需要 API key，也不依赖云服务。执行 pip install speech-to-speech 后运行 speech-to-speech local，说一段话、停顿一下，助手就会用扬声器回答。默认管线是 Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS，每一段都可替换成其他模型，并会按平台自动选择推理后端（Apple Silicon 用 MLX 4 位量化，NVIDIA 用 Transformers，其他机器走 CPU）。服务端兼容 OpenAI Realtime 协议，因此为 OpenAI Realtime API 写的应用只需改 endpoint，就能接到你自己的机器上。首次下载模型后即可离线使用。

- ✨ 一条命令启动完整语音对话，全程本地推理，无需 API key 或云服务
- ✨ 默认 Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS 管线，各阶段均可自由替换
- ✨ 服务端实现 OpenAI Realtime 协议（WebSocket 与 WebRTC），现有 OpenAI Realtime 客户端改地址即可接入
- ✨ local / serve / talk 三种模式：可一体化运行，也可只起服务端再用自带客户端或浏览器 demo 连接
- ✨ 支持接入 llama.cpp 服务与托管模型提供方，TTS 可选 Kokoro 等后端，可按平台选 MLX、Transformers 或 CPU
- ✨ 语音打断与扬声器回声消除（--echo-cancellation）、--verbose 诊断日志、离线运行，并已作为 Reachy Mini 机器人的对话后端量产使用
- 👥 适合谁：想做本地私有语音助手、为 OpenAI Realtime 应用换自托管后端、或在机器人上部署语音交互的开发者

`Python` · Fork 1,821

### 7. [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) — ⭐ 6,052（今日 +177）

> NVIDIA 出品的 AI Agent 技能评估框架，通过三层质量门禁检查技能质量并量化其对任务结果的影响。

SkillEvaluator 是 NVIDIA Verified Skills 流水线的一部分，专门评估按 Agent Skills 规范组织的技能文件夹（包含指令与配套文件）。它解决的核心问题是：技能写得对不对、是否安全、是否与已有技能重复，以及引入技能后 agent 的实际表现究竟变好还是变坏。它分为三个相互独立、可单独启用的层级：Tier 1 做静态验证，Tier 2 做语义去重，Tier 3 做实时评估。使用方式灵活：可以直接命令行运行，可以一条命令 skillevaluator ci init 接入 GitHub CI，在每次 PR 时检查变更的技能，也可以作为技能安装进 Claude Code、Codex 等 agent，用自然语言提问。

- ✨ 三层评估体系：Tier 1 验证技能是否安全、格式规范、与 harness 兼容；Tier 2 检测技能内和技能间的语义重复与重叠；Tier 3 通过有无技能的对照实验测量技能对 agent 行为的真实影响
- ✨ 无需 LLM 即可跑通：纯静态质量检查不需要 API key、扫描器、GPU 或 Docker，几分钟内得到确定性评分和问题清单，默认及格线 70 分
- ✨ 语义重叠检测：用嵌入模型发现指导内容中的重复与冲突，支持传入 skill-catalog 做跨技能比对，避免技能库冗余
- ✨ 合成评估数据集生成：自动构造评估用的数据集，让实时评估不必完全依赖人工标注的测试用例
- ✨ NVIDIA Build 免费接入：符合条件的开发者可用 NVIDIA 托管端点做原型验证，同一把 key 同时支持 Tier 2 的嵌入和 Tier 3 的 agent 评估
- ✨ 开箱即用的 CI 集成：skillevaluator ci init 自动提交 setup PR，GitHub Actions 与 GitLab CI 模板齐全，PR 中直接产出质量报告
- 👥 适合谁：构建和维护 AI agent 技能的开发者、需要在 CI 中把关技能质量的平台团队，以及做 agent 能力评测的研究者。

`Python` · Fork 531 · 🔗 [官网](https://docs.nvidia.com/skills/skillevaluator/)

### 8. [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) — ⭐ 56,937（今日 +397）

> 220+ 个免费、可动画、可定制的 React 组件库，含文字、背景与交互动效。

React Bits 是一个开源 React/Next.js 动画组件库，提供 220+ 个免费组件，覆盖文字动画、鼠标悬停与边框等交互动效、卡片轮播等界面组件、按钮开关等细节控件，以及渐变、粒子、网格、着色器整屏背景五大类。每个组件都配有带可调参数的在线演示，并提供 JavaScript/TypeScript 与 CSS/Tailwind 四种版本。它解决了“想要有记忆点的动效，又不想从零写动画”的问题：你可以用 shadcn CLI 或 jsrepo 一行命令把任意组件安装进项目，例如 npx shadcn@latest add @react-bits/SplitText-TS-TW；也可以手动复制源码，放进自己的项目，组件代码可自由修改。

- ✨ 220+ 个免费动画组件，分为文字动画、动画、组件、微交互、背景五大类
- ✨ 每个组件提供带参数的实时演示，可直接试玩并调整后使用
- ✨ 提供 JS/TS 与 CSS/Tailwind 四种版本，按需选择
- ✨ 通过 shadcn CLI 或 jsrepo 一行命令安装，也可手动复制源码
- ✨ 包含 67 个整屏背景类效果：渐变、粒子、网格、着色器特效
- ✨ 官方 MCP 支持让 AI 编码代理查找、预览并安装组件（Pro 版扩展）
- 👥 适合谁：需要为 React / Next.js 站点快速加入高质量动效的前端开发者、独立开发者与设计工程师。

`JavaScript` · Fork 2,969 · 🔗 [官网](https://reactbits.dev)

### 9. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — ⭐ 118,388（今日 +529）

> 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI 编码代理设计。

HyperFrames 是 HeyGen 开源的 AI 视频编辑器：用 HTML、CSS、JavaScript、媒体素材和可定位动画描述画面，最终确定性渲染为 MP4，无需 React。它解决的核心问题是——视频编辑通常离不开复杂时间轴软件，AI 代理也无法直接理解工程文件；而在这里，视频就是代码，你可以让 Claude Code、Codex、Cursor 直接改写某一帧上的文字、加快剪辑节奏或更换字幕。它提供四种使用方式：浏览器里的 Studio（免安装、免费 HeyGen 账号登录）、Mac/Windows/Linux 桌面应用、通过 skills 接入你自己的编码代理，以及直接调用 hyperframes CLI。

- ✨ 四种入口：浏览器 Studio、桌面应用、AI 编码代理 skills、命令行 CLI
- ✨ 用 HTML/CSS/JS 加媒体素材和可定位动画组合画面，确定性渲染为 MP4
- ✨ 自然语言编辑：请求加大标题、加快剪辑或换字幕时，只改对应局部而非整体重做
- ✨ 支持自带素材剪辑，也支持复刻参考视频
- ✨ 内置 HyperFrames agent，可在 Studio 中免写代码完成制作与修改
- ✨ 提供组件目录（Catalog）、示例库（Showcase）和快速上手文档
- 👥 适合谁：前端开发者、AI 编码代理用户，以及想用代码或自然语言做视频、不愿学传统剪辑软件的创作者。

`TypeScript` · Fork 11,661 · 🔗 [官网](https://hyperframes.studio)

### 10. [tt-a1i/archify](https://github.com/tt-a1i/archify) — ⭐ 116,925（今日 +469）

> 把任意想法、计划或代码库变成可交互可视化图表的 AI Agent 技能

Archify 是一个开源的 Agent Skill，可以安装在 Claude Code、Codex CLI、Cursor、OpenCode 等 AI 编程助手中使用。它解决的问题是：想法、系统架构和代码库通常只用文字说明，既不直观也不方便分享。安装后，你只要用自然语言向 AI Agent 描述需求，例如“画一个 Web 请求流程：浏览器调用 API，API 查 Redis，缓存未命中则查 PostgreSQL 并回填缓存”，Archify 就会生成可在浏览器中探索、修改和分享的交互式 HTML。你也可以让它直接阅读仓库代码，生成有源码依据的架构图；或者把一个开放性问题做成结论先行的单页问答。生成的图表支持继续对话式修改，例如添加认证、高亮某条路径、切换主题。

- ✨ 10 种图表类型，覆盖流程、架构、思维导图等多种表达需求
- ✨ 单页问答（Explainer）：结论先行，每问一屏，混排表格、步骤、图表、代码和校验过的示意图
- ✨ 架构诊断（Architecture Diagnosis）：读取仓库并给出有源码依据的架构分析与问题发现
- ✨ Story 故事化讲解，可导出 1080p 视频
- ✨ PR/MR 走查：对真实 Pull Request 生成可交互的讲解页面
- ✨ 对话式迭代：用自然语言继续增删节点、高亮路径、切换明暗主题
- 👥 适合谁：适合用 AI Agent 写代码的开发者、需要讲清系统架构的技术负责人，以及要分享 PR 变更和方案思路的工程团队

`JavaScript` · Fork 8,027 · 🔗 [官网](https://archify.si)


## 🚀 Show HN 今日新品

[OoOpsie – Out-of-order pipeline simulator and interactive explorer](https://news.ycombinator.com/item?id=51146566) · ⬆️ 213 · 💬 101

> OoOpsie：乱序执行流水线模拟器与可交互探查工具，Hacker News 获 213 分。


## 🧡 Product Hunt 今日榜

[Claude Live Translation](https://www.producthunt.com/products/claude) · Product Hunt

> Claude Live Translation 在 Product Hunt 上线，把一部手机变成双向语音翻译器。

[StarVessel](https://www.producthunt.com/products/starvessel) · Product Hunt

> StarVessel 是一款编码智能体，能展示每次模型请求的具体输入内容。

[Lucebox](https://www.producthunt.com/products/lucebox) · Product Hunt

> Lucebox：把编程智能体放到你桌下的一台小盒子上运行。

[Autumn](https://www.producthunt.com/products/autumn-5) · Product Hunt

> Autumn 发布：开源的 Skydive 替代品，用语音控制 Windows。

[Sturdy](https://www.producthunt.com/products/sturdy-2) · Product Hunt

> Sturdy：一款主打在生产环境中不会崩溃的工作流自动化工具，今天在 Product Hunt 发布。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[\[开源\] 做了个 Windows 原生 Clash 客户端，GUI 只有约 180 KiB](https://www.v2ex.com/t/1269410) · 💬 0 回复

> 开发者开源了 Windows 原生 Clash 客户端，GUI 仅约 180 KiB。

[在高铁上手机开热点被烧到 50.7°C 强杀两次后，我写了个 480 KB 原生 Mac 菜单栏工具 HushDock](https://www.v2ex.com/t/1269408) · 💬 0 回复

> 独立开发者因手机开热点烧到50.7°C被强杀两次，写了480 KB原生Mac菜单栏工具HushDock。

[做了个开源中文桌面助手，想请大家试一条能被打断的口令](https://www.v2ex.com/t/1269406) · 💬 0 回复

> 开发者分享开源中文桌面助手，请大家试一条能被打断的口令。

[8-Zip 比 7-zip 快一点](https://www.v2ex.com/t/1269404) · 💬 2 回复

> 独立开发者分享压缩工具 8-Zip，宣称其速度比 7-zip 略快一点。

[确定性引擎驱动的单人 TRPG 跑团产品「雪鸦」公开 demo，免注册开箱即玩！](https://www.v2ex.com/t/1269396) · 💬 0 回复

> 中文独立开发者发布确定性引擎驱动的单人TRPG跑团产品「雪鸦」公开demo，免注册即玩。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [t8y2/motty](https://github.com/t8y2/motty) | 把终端、SFTP、端口转发、远程桌面和 AI 助手装进一个窗口的开源 SSH 客户端。 | `Go` | 7,090 | +124 |
| 2 | [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 检测你的 CPU、GPU 与内存，用一条命令告诉你硬件能跑哪些开源大模型 | `Rust` | 42,578 | +45 |
| 3 | [google/osv-scanner](https://github.com/google/osv-scanner) | Google 开源的漏洞扫描器，基于 OSV.dev 数据库定位项目依赖中的已知漏洞 | `Go` | 12,737 | +144 |
| 4 | [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird) | 一个基于 Web 标准自研引擎、真正独立的开源浏览器 | `Rust` | 73,711 | +161 |
| 5 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | 一站式本地桌面应用，跑模型也能训模型，从推理到微调全包了 | `Python` | 86,698 | +200 |
| 6 | [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech) | 开源模型搭的低延迟语音智能体，一条命令全本地跑通对话 | `Python` | 14,888 | +195 |
| 7 | [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | NVIDIA 出品的 AI Agent 技能评估框架，通过三层质量门禁检查技能质量并量化其… | `Python` | 6,052 | +177 |
| 8 | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) | 220+ 个免费、可动画、可定制的 React 组件库，含文字、背景与交互动效。 | `JavaScript` | 56,937 | +397 |
| 9 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI… | `TypeScript` | 118,388 | +529 |
| 10 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | 把任意想法、计划或代码库变成可交互可视化图表的 AI Agent 技能 | `JavaScript` | 116,925 | +469 |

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
