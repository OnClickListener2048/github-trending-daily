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

# 🔥 GitHub 每日 Trending · 2026-12-05

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [mattpocock/skills](https://github.com/mattpocock/skills) — ⭐ 339,838（今日 +694）

> 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编码代理技能集

这是 Matt Pocock 每天实际使用的一套 agent skills，目标是用它们做真正的工程开发，而不是让 AI 随意生成代码（俗称 vibe coding）。README 明确指出 GSD、BMAD、Spec-Kit 这类方案虽然想帮忙，但通过接管流程夺走了开发者的控制权，出了问题也难以排查；这些技能则反过来追求小而可改、可自由组合，并且不绑定任何模型。安装上支持 Claude Code、Codex、GitHub Copilot、Gemini CLI，也能通过 npx skills 装到 cursor、opencode、devin、windsurf、amp 等代理里；插件方式会自动更新，也可以复制成可编辑文件手动维护。装完在每个仓库跑一次 /setup-matt-pocock-skills，告诉它你用哪个 issue tracker、triage 打什么标签、文档存哪里，就能开工。

- ✨ grill-me：在动手前让 agent 反过来追问你细节，先对齐需求再写代码
- ✨ grill-with-docs：grill-me 的加强版，额外带上文档与上下文资料一起盘问
- ✨ setup-matt-pocock-skills：每个仓库跑一次，配置 issue tracker、triage 标签和文档存放位置
- ✨ /triage 配合自定义标签做工单分类
- ✨ 共享语言（glossary）文档，让 agent 用项目自己的术语说话，避免啰嗦绕圈
- ✨ 小而可组合的技能设计，不接管流程、任何模型都能用，改起来没有负担
- 👥 适合谁：用 Claude Code、Codex、Copilot 等代理写真实项目、想在保留控制权的前提下提升协作效率的开发者

`Shell` · Fork 28,768 · 🔗 [官网](https://aihero.dev/skills)

### 2. [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) — ⭐ 91,128（今日 +49）

> 比特币官方全节点实现，连接 P2P 网络下载并完整校验区块与交易，自带钱包

Bitcoin Core 是比特币协议的参考实现，也是整个网络的集成/暂存开发主干。它做的核心一件事：连上比特币点对点网络，把区块和交易完整下载下来并做全量校验，而不是信任第三方。除了节点本身，仓库还包含一个钱包，以及可选择性编译的图形界面（GUI 的日常开发放在独立的 bitcoin-core/gui 仓库）。想直接用可以到 bitcoincore.org 下载预编译版本；想从源码构建，按 doc/build-*.md 的说明操作。master 分支持续构建和测试，但不保证完全稳定，正式稳定版通过 release 分支打 tag 发布。代码以 MIT 协议开源。

- ✨ 完整验证：下载全部区块与交易并逐项校验，不依赖可信第三方
- ✨ P2P 网络接入：直接连接比特币点对点网络同步链上数据
- ✨ 内置钱包：节点自带钱包功能，GUI 可作为可选组件编译
- ✨ 自动化测试体系：C++ 单元测试用 ctest 运行，另有 Python 编写的回归与集成测试（test_runner.py）
- ✨ 跨平台 CI：每个 PR 都在 Windows、Linux、macOS 上跑通 CI 才允许合并
- ✨ 社区翻译流程：通过 Transifex 提交译文并定期合并回仓库，不接受翻译类 PR
- 👥 适合谁：想运行全节点自行验证交易的开发者、研究比特币协议与钱包的工程师，以及愿意参与安全关键项目测试与代码审查的贡献者

`C++` · Fork 39,568 · 🔗 [官网](https://bitcoincore.org/en/download)

### 3. [thesysdev/openui](https://github.com/thesysdev/openui) — ⭐ 17,498（今日 +231）

> 一个流式优先的生成式 UI 框架，用自带的 OpenUI Lang 让模型直接输出可渲染的界面。

OpenUI 围绕一种专为模型生成 UI 设计的紧凑语言 OpenUI Lang 构建：你先定义组件库，它据此生成系统提示词交给模型，模型以 OpenUI Lang 流式返回，渲染器在 token 到达的同时逐步渲染成真实界面。OpenUI Lang 比 JSON 少用最多 67% 的 token，因此响应更快、成本更低。框架无关的核心为 React、Vue、Svelte、Angular 提供官方运行时，React 还附带内置组件库和现成聊天界面。一条 npx create 命令即可拉起带流式与组件库的完整示例应用。

- ✨ OpenUI Lang：紧凑、面向流式输出的结构化 UI 生成语言，比 JSON 省最多 67% token
- ✨ 从组件库自动生成提示词，模型只能使用你允许的组件
- ✨ 流式渲染器：在 React、Vue、Svelte、Angular 中随 token 到达渐进渲染
- ✨ 内置图表、表单、表格、布局等组件库，可直接使用或扩展
- ✨ React 预置聊天布局与 UI 原语，快速搭出完整对话体验
- ✨ Headless 聊天状态、流式适配器与消息格式转换，方便接入自有 UI
- 👥 适合谁：想把模型输出变成真实交互界面而非纯文本的前端与全栈开发者，尤其是做 AI 助手、Copilot 的团队。

`TypeScript` · Fork 1,233 · 🔗 [官网](https://www.openui.com)

### 4. [andrewyng/openworker](https://github.com/andrewyng/openworker) — ⭐ 20,558（今日 +297）

> OpenWorker 是一款桌面 AI 工作助手，同时提供可嵌入自有应用的 Harness SDK。

OpenWorker 由两件事组成：一个桌面 App 和一个 Harness SDK，前者让 AI 帮你在本机完成日常工作，后者把同一套 agent 能力嵌入你自己的桌面端或 Web 应用。桌面 App 可以直接把一堆会议记录整理成 brief，也能审查代码、排查配置风险、处理邮件和日程，还可以通过 Slack 的 @OpenWorker 把任务委派给本地电脑执行。模型可接入云端服务，也可用 Ollama 跑本地模型；agent 能访问哪些工具、哪些操作需要你审批，都由你设置。命令可以放进 NVIDIA OpenShell 沙箱中执行。SDK 用 TypeScript 和 npm 安装，也可以用 Rust 引擎嵌入，agent 循环、工具调用、审批、流式输出和会话持久化都由它负责。

- ✨ 研究写作与整理：把笔记、文件和研究材料变成简报、文档、表格和报告
- ✨ 代码与安全审查：扫描代码和依赖、检查云配置、调查安全事件，修复方案会重新扫描后再交你批准
- ✨ 跨工具协作：连接 GitHub、Slack、邮件、日历等应用，并通过 MCP 扩展新工具
- ✨ Slack 委派：在 Slack 里 @OpenWorker，任务在你电脑上运行，结果回帖到原线程
- ✨ 定时自动化：安排每日早报、周报等重复任务，并保留执行记录供你复查
- ✨ 模型自选：可接入云端模型供应商，也可用 Ollama 等本地兼容服务
- 👥 适合谁：需要 AI 助手处理日常研究与代码工作的开发者，以及想给自家产品加 agent 能力的团队。

`Python` · Fork 2,991 · 🔗 [官网](http://openworker.com)

### 5. [Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao) — ⭐ 21,363（今日 +59）

> 巴西开源计算机科学自学课程表，用葡语免费资源铺出完整本科学习路径

这是 Universidade Brasileira Livre 维护的开源计算机科学自学路线图，把巴西各大学与教育机构公开的葡语课程按本科培养体系组织成一份完整课表。它解决的是自学 CS 的人常见的两个难题：不知道该学什么、按什么顺序学。课程筛选有明确标准——免费或可公开观看、有教学方法、社区认可质量、符合 CS 课程预期，并参考了 SBC 与 UFRGS 的课程指南及巴西多所高校的实际教学计划。每门课配有推荐阅读书单，你可以按给定顺序或跨课学习，只需尊重先修要求；不匹配主线的优质课程与书籍另设 extras 目录收录。所有课程均可免费完成，部分课程的可选证书需付费，Coursera 提供助学金。

- ✨ 按本科培养体系组织完整 CS 课表，而非零散资源清单
- ✨ 课程全部来自巴西高校与机构的公开葡语内容，免费可观看
- ✨ 每门课附推荐阅读书单，方便自主选择学习方法
- ✨ 明确标注先修关系，可单门学、也可按完整路径推进
- ✨ 另设 extras/courses.md 与 extras/books.md 收录未入主线的优质课程和书籍
- ✨ 配套社区支持，可在巴西全国范围内与其他自学者交流同行
- 👥 适合谁：葡萄牙语阅读无障碍、希望系统性自学计算机科学基础的开发者或转行者

Fork 1,767

### 6. [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) — ⭐ 3,206（今日 +135）

> 在已 Root 的 Android 手机或 Linux 电脑上，用约 450KB 的静态二进制直接运行完整 Linux 发行版容器。

Droidspaces 是一个轻量级容器运行时，它让 Ubuntu、Debian、Fedora、Arch、Alpine、NixOS、OpenWrt 等发行版以容器方式直接跑在宿主内核上，各自用 systemd、OpenRC 等作为 PID 1 启动。它不做模拟，也不使用虚拟机，因此程序以原生速度运行。它解决的问题是：在手机上获得一个真正可用的 Linux 系统，而不是 chroot、PRoot 那种半残方案。整个后端只有一个约 450KB 的静态二进制，Android 端还配了图形应用，从下载镜像、安装、启动到打开终端都有向导，不碰命令行也能上手。Linux 上则用 sudo droidspaces check 验证环境后直接使用。

- ✨ 真实 init 系统：容器以 systemd、OpenRC 等作为 PID 1 启动，服务、定时器、容器内 reboot 都正常
- ✨ 开箱即用的网络：NAT 模式自动分配地址并联网，Gateway 模式经 OpenWrt 等路由容器转发，macvlan 直接接入局域网
- ✨ 手机上的桌面：配合 Anland 或 Termux:X11 显示，VirGL 或高通 Turnip 提供 GPU 加速，PulseAudio 输出声音，显示、VirGL 和音频服务随容器一起启动
- ✨ 嵌套容器：容器内可运行 Docker 和 Podman，Allow Sandboxing 开关还支持 rootless Docker、Podman、Flatpak、bwrap 自建沙箱
- ✨ 按需硬件直通：一个开关把真实 /dev 交给容器，暴露 GPU、USB 和块设备；同一二进制支持 x86_64、aarch64、armhf、x86、riscv64
- ✨ 常驻运行：Android 上容器可在开机、解锁前启动，无论应用打开、关闭还是被卸载都继续运行
- 👥 适合谁：想在已 Root 的 Android 手机上跑完整 Linux 服务或桌面，或在 Linux 上要极轻量容器运行时的开发者与折腾党。

`Kotlin` · Fork 398 · 🔗 [官网](https://www.droidspaces.org)

### 7. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — ⭐ 7,343（今日 +28）

> 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直接开打。

Decepticon 是一个开源的自主红队 Agent：它把攻击性安全作业从“跑个 nmap 再写份报告”推进到可持续编排的自动化流程。它要解决的核心问题是，红队工具链太零散、环境搭建太重、上下文中断后无法继续。安装只需执行一条 curl 脚本（Windows 用 PowerShell 或 WSL2），随后用 decepticon onboard 向导选好模型供应商、填入 API Key 与模型配置，就能进入终端 CLI 开始作业。默认启动会拉起核心管理平面，专家级工作负载（BloodHound CE、Sliver C2、REA/Ghidra 等）由编排器按需调起。CLI 里用 / 浏览命令、Tab 补全，支持 Red 与 Blue 模式切换、Plan 模式、会话保存与恢复；不想自建也可以用官方云端版。

- ✨ 一键安装与引导：curl 脚本安装，onboard 交互向导配置供应商、API Key 和模型档案，默认拉起核心管理平面后直接进入 CLI
- ✨ 按需编排专家工作负载：BloodHound CE、Sliver C2、REA/Ghidra 等专用环境不常驻，由编排器按需调起
- ✨ 交互式终端 CLI：斜杠命令浏览、Tab 补全、Ctrl+R 搜索输入历史、/model 与 /status 查看模型与会话连接
- ✨ Red/Blue 双模式：随时在攻击作业与 Blue 调查分析之间切换
- ✨ Plan 模式：先用 /plan 进入规划态，把思路理清再交给 Agent 执行
- ✨ 会话持久化：/sessions、/resume、/new 保留历史对话与终端滚动缓冲，中断后能接着干，且不会新建交战范围或改变目标授权
- 👥 适合谁：红队成员、渗透测试人员与安全研究员，以及需要在隔离环境中演练攻防的安全团队。

`Python` · Fork 1,484 · 🔗 [官网](https://decepticon.red)

### 8. [Infisical/infisical](https://github.com/Infisical/infisical) — ⭐ 31,517（今日 +66）

> 开源安全基础设施平台，统一管理密钥、证书、特权访问与 AI Agent 访问。

Infisical 是一个开源的统一安全基础设施平台，目标是让安全工具不只服务安全团队，而是融入每个开发者的日常工作。它把散落在各处、常用于管理敏感配置的工具集中到一个平台：应用密钥与配置按项目和环境集中管理，支持版本记录、回滚、定时轮换、动态临时凭证、密钥同步到 GitHub/Vercel/AWS 等平台，以及通过链接限时分享密钥。除密钥外，它还提供仓库与本地密钥扫描、提交前拦截、X.509 证书签发与续期、特权访问管理和 AI Agent 访问控制。可自托管或使用云端，配合 CLI、Kubernetes Operator、Agent 和 Terraform 等方式接入现有工作流。

- ✨ 密钥管理仪表盘：按项目和环境集中管理密钥与配置，内置版本记录与时间点恢复
- ✨ Secret Syncs：将密钥同步到 GitHub、Vercel、AWS Secrets Manager，并支持 Terraform、Ansible 等工具
- ✨ 密钥轮换与动态密钥：为 PostgreSQL、MySQL、AWS IAM 等定期轮换，或按需生成临时凭证
- ✨ 密钥扫描：扫描 GitHub、GitLab、Bitbucket 仓库历史与每次推送，CLI 可扫本地文件并安装 pre-commit 钩子拦截含密钥的提交
- ✨ 证书管理：从内部或外部 CA 签发、跟踪和续期 X.509 证书，并支持软件制品签名
- ✨ 交付与防泄漏：Kubernetes Operator 注入并自动重载、Agent 免改代码注入密钥、Honey Tokens 诱饵凭证告警
- 👥 适合谁：适合需要统一管理密钥与证书的开发、DevOps 和平台安全团队，尤其重视自托管与开发者体验的组织。

`TypeScript` · Fork 2,616 · 🔗 [官网](https://infisical.com)

### 9. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) — ⭐ 60,718（今日 +158）

> 把 Chrome DevTools 的调试与性能分析能力接入 AI 编程助手，让 agent 能操控真实浏览器。

chrome-devtools-mcp 是 Google 官方推出的 MCP 服务器兼 CLI 工具，让你的编码 agent（Claude、Cursor、Copilot、Antigravity 等）直接控制和检查一个正在运行的 Chrome。它解决的是 AI 写前端代码时“看不见浏览器里发生了什么”的问题：agent 可以录制性能 trace、分析网络请求、截图、读取带 source map 的 console 报错，并借助 puppeteer 可靠地执行操作、自动等待结果。接入只需在 MCP 客户端配置里加一行 npx 启动命令，无需 MCP 时也能用 chrome-devtools CLI 在终端里导航页面、截图。

- ✨ 录制性能 trace 并提取可执行的性能优化建议
- ✨ 深入调试：分析网络请求、截图、查看带 source map 堆栈的 console 消息
- ✨ 基于 puppeteer 的可靠自动化，自动等待操作结果
- ✨ 同时提供 MCP 服务器与 chrome-devtools 命令行两种使用方式
- ✨ 内置多个技能包，覆盖可访问性审计、Cookie/会话调试、LCP 优化、内存泄漏排查等场景
- ✨ 性能数据可结合 CrUX 真实用户数据，可用 --no-performance-crux 关闭
- 👥 适合谁：使用 Claude、Cursor、Copilot 等 AI 编码工具的前端与 Web 性能开发者。

`TypeScript` · Fork 4,947 · 🔗 [官网](https://developer.chrome.com/docs/devtools/agents)

### 10. [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) — ⭐ 125,327（今日 +215）

> 终端里的智能体投研工具，多智能体协作完成公司、宏观与量化研究，答案标注来源。

TradingAgents 是 Tauric Research 推出的终端智能体投研工具。它针对投研信息分散、结论难溯源的问题：输入一个问题，主智能体先规划研究路径，调用数据与计算工具，再派股票研究、宏观策略、量化研究、风险分析等专职智能体分工深挖，答案中每个数字都标注来源并附编号来源列表。安装一行脚本或 npm 全局安装，运行 tradingagents 即可提问；/model 选模型与推理强度，/resume 恢复会话，/export 导出 PDF 报告或 Markdown，Shift+Tab 进入先出研究计划的 plan 模式。模型可接 Tauric、OpenAI、Anthropic、Google、DeepSeek、OpenRouter，也支持 vLLM/Ollama 自托管与 ChatGPT 订阅登录。

- ✨ 多智能体分工：主智能体负责规划与调度，股票研究、宏观策略、量化研究、风险分析四个专家智能体各自在独立上下文中深挖
- ✨ 逐条标注来源：回答中每个数字都标记出处，并附上编号的来源清单，结论可追溯
- ✨ 内置技能化研究流程：公司快照、财报预览与复盘、文件审阅、DCF 与相对估值、情景分析、宏观展望、市场简报、同业比较、行业复盘等
- ✨ 终端内完整交互：/model 切换模型与推理强度，/resume 恢复历史会话，/export 导出 PDF 报告或 Markdown，/copy 复制答案，/help 查看全部命令
- ✨ plan 模式：Shift+Tab 切换后，智能体先提出研究计划再动手执行
- ✨ 模型自由选择：支持 Tauric、OpenAI、Anthropic、Google、DeepSeek、OpenRouter，也支持 vLLM/Ollama 自托管及 ChatGPT 订阅登录
- 👥 适合谁：做公司、宏观与量化研究的投研人员、分析师，以及需要可溯源结论的个人投资者。

`TypeScript` · Fork 23,965 · 🔗 [官网](https://tauric.ai)


## 🚀 Show HN 今日新品

[Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://news.ycombinator.com/item?id=50762625) · ⬆️ 278 · 💬 127

> Weavon 用 9.3 MB Rust 实现 99.93% Pandoc 兼容，速度快 15–50 倍且无需 TeX 生成 PDF


## 🧡 Product Hunt 今日榜

[CybeDefend Open Source](https://www.producthunt.com/products/cybedefend) · Product Hunt

> CybeDefend Open Source 发布，是可供编码代理运行的开源 Snyk 替代品。

[Quantum Guard for Mac](https://www.producthunt.com/products/quantum-guard-for-mac) · Product Hunt

> Quantum Guard for Mac 今日发布，可帮你发现并修复 Mac 上的后量子安全缺口。

[Deskora](https://www.producthunt.com/products/deskora-desktop-effects-for-mac) · Product Hunt

> Deskora 是一款为 Mac 桌面添加动态季节特效的新产品。

[Wispr Flow Canto-2](https://www.producthunt.com/products/wisprflow) · Product Hunt

> Wispr Flow 发布新语音模型 Canto-2，规模比 Canto-1 大十倍。

[Automono](https://www.producthunt.com/products/automono) · Product Hunt

> Automono 可将 iPhone 中的每张照片自动打印成黑白实体照片。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了一个免拆机、免采集棒把旧 5K iMac 变身 Mac 外接显示器的工具 BoltDisplay（5K 60Hz + 4:4:4 清晰文字）](https://www.v2ex.com/t/1262405) · 💬 0 回复

> 开发者推出 BoltDisplay 工具，无需拆机或采集棒，即可将旧 5K iMac 变为 Mac 外接显示器，支持 5K 60Hz 与 4:4:4 清晰文字。

[用 Rust 和 GPUI 重写了 MQTT Explorer](https://www.v2ex.com/t/1262401) · 💬 0 回复

> 开发者用 Rust 和 GPUI 重写了 MQTT Explorer。

[写了份 Web3 入门教程，想找几位没用过钱包的开发者试读](https://www.v2ex.com/t/1262399) · 💬 0 回复

> 作者分享自写的 Web3 入门教程，招募未用过钱包的开发者试读并反馈。

[由于红果末世剧看多了,做了款末世文游戏](https://www.v2ex.com/t/1262396) · 💬 1 回复

> 开发者因沉迷红果末世剧，自制了一款末世题材文字游戏。

[\[开源\] 写了三个多月，DeepSeek Harness / DSH 跨机协同插件 dsh-zen-remote 3.0 发布](https://www.v2ex.com/t/1262394) · 💬 0 回复

> 独立开发者历时三个多月开源 DeepSeek Harness / DSH 跨机协同插件 dsh-zen-remote 3.0。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [mattpocock/skills](https://github.com/mattpocock/skills) | 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编… | `Shell` | 339,838 | +694 |
| 2 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | 比特币官方全节点实现，连接 P2P 网络下载并完整校验区块与交易，自带钱包 | `C++` | 91,128 | +49 |
| 3 | [thesysdev/openui](https://github.com/thesysdev/openui) | 一个流式优先的生成式 UI 框架，用自带的 OpenUI Lang 让模型直接输出可渲染的… | `TypeScript` | 17,498 | +231 |
| 4 | [andrewyng/openworker](https://github.com/andrewyng/openworker) | OpenWorker 是一款桌面 AI 工作助手，同时提供可嵌入自有应用的 Harness… | `Python` | 20,558 | +297 |
| 5 | [Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao) | 巴西开源计算机科学自学课程表，用葡语免费资源铺出完整本科学习路径 | — | 21,363 | +59 |
| 6 | [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) | 在已 Root 的 Android 手机或 Linux 电脑上，用约 450KB 的静态二… | `Kotlin` | 3,206 | +135 |
| 7 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直… | `Python` | 7,343 | +28 |
| 8 | [Infisical/infisical](https://github.com/Infisical/infisical) | 开源安全基础设施平台，统一管理密钥、证书、特权访问与 AI Agent 访问。 | `TypeScript` | 31,517 | +66 |
| 9 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 把 Chrome DevTools 的调试与性能分析能力接入 AI 编程助手，让 agen… | `TypeScript` | 60,718 | +158 |
| 10 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 终端里的智能体投研工具，多智能体协作完成公司、宏观与量化研究，答案标注来源。 | `TypeScript` | 125,327 | +215 |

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
