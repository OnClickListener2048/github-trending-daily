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

# 🔥 GitHub 每日 Trending · 2026-12-13

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [mksglu/context-mode](https://github.com/mksglu/context-mode) — ⭐ 38,495（今日 +1,067）

> 把工具输出挡在上下文窗口之外的免费本地插件，支持 11 种编码代理

编码代理读文件、跑命令、抓网页时，所有原始输出都会被放进上下文窗口，很快就会占满。Context Mode 是一个免费、本地运行的插件，它把这些操作放进本地沙箱执行，完整输出留在你机器上的 SQLite 索引里，只把代理真正需要的那部分返回给它。安装时选择你使用的代理（Claude Code、Codex、Gemini CLI、Copilot CLI 等 11 种），装好后就能像平时一样工作。插件零遥测，数据都在 ~/.context-mode 下按项目分库，装完即可离线使用。README 给出的基准显示，在 36 条原始输出超过 10KB 的记录上，回复体积中位数比原始输出小 99.4%。

- ✨ 本地沙箱执行工具调用，完整输出保存在本机 SQLite 索引中，不进入上下文窗口
- ✨ SQLite FTS5 全文检索，代理按需检索并取回所需片段，而不是整段读入
- ✨ Code Mode：代理写一小段脚本处理数据，只有脚本打印的内容才进入上下文
- ✨ 一次完整调试会话从 281,261 字节压缩到 3,266 字节，约 70K token 降到约 817 token
- ✨ 压缩后恢复：44 万字节的会话记录可压缩成约 2KB 的块继续接力
- ✨ 零遥测、数据全部留在本机，装完可离线运行，覆盖 11 种编码代理和 9 个 MCP 工具
- 👥 适合谁：日常用 Claude Code、Codex、Gemini CLI 等代理做开发，常被长输出占满上下文的工程师

`JavaScript` · Fork 2,751 · 🔗 [官网](https://contextmode.ai)

### 2. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) — ⭐ 53,144（今日 +78）

> 自主式 AI 渗透测试工具：先读源码找攻击路径，再用真实漏洞利用验证 Web 应用与 API 漏洞。

Shannon 是 Keygraph 开源的自主 AI 渗透测试代理，用来补上“一年一次渗透测试、其余 364 天裸奔上线”的空档。它会先分析你 Web 应用及其后端 API 的源码，推断可能的攻击向量，然后借助浏览器自动化和命令行工具，对运行中的应用发起真实攻击，验证漏洞是否真的可利用。它坚持“没有可用的漏洞利用，就不写进报告”，因此报告里的每一条都带有可复现的 PoC，而不是一堆待人工核实的告警。使用上很轻：在命令行里跑 npx @keygraph/shannon@latest，交互式启动器会带你完成配置并跑完第一次渗透测试。

- ✨ 源码分析驱动的攻击路径识别：先读代码推断攻击向量，再决定打哪里，而不是盲目扫描
- ✨ 真实漏洞利用验证：用浏览器自动化和命令行工具对运行中的应用与 API 发起实际攻击，拿到 PoC 才算数
- ✨ 只报告可复现漏洞：没有可用 exploit 的发现不会进最终报告，显著减少误报噪音
- ✨ 本地命令行运行的完整开源代理：一条 npx 命令启动，交互式引导完成配置和首次渗透测试
- ✨ CI/CD 集成：提供 GitHub Actions 等方式，可以把渗透测试挂到每次构建或发布上
- ✨ 灵活的模型与部署选项：支持自带密钥（BYOK）、自托管，并可直接扫描 Git worktree，还能为慢速模型端点调整扫描限制、在开扫前检查 OpenAI 访问权限
- 👥 适合谁：适合频繁迭代 Web 应用与 API 的开发团队、安全工程师和需要持续做渗透测试的 DevSecOps 团队。

`TypeScript` · Fork 6,314 · 🔗 [官网](https://keygraph.io/)

### 3. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) — ⭐ 40,014（今日 +193）

> 检测你的 CPU、GPU 与内存，用一条命令告诉你硬件能跑哪些开源大模型

llmfit 是一个 Rust 写的终端工具，专门回答「我这台机器到底能跑哪个开源大模型」。它自动识别 CPU 核心、系统内存、独显与集显、VRAM 以及统一内存架构（NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI），再结合模型参数量、上下文长度和量化格式（GGUF、AWQ、GPTQ、EXL2）推算显存占用与 tok/s，按质量、速度、匹配度、上下文四个维度打分排序。默认进入交互式 TUI，也提供经典 CLI、Web 面板和 REST API。

- ✨ 硬件自动探测：识别 CPU 核心数、系统内存、可用的独立显卡与集成显卡、VRAM 及统一内存架构（NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI）
- ✨ 模型兼容性引擎：按参数量、上下文长度与 GGUF/AWQ/GPTQ/EXL2 量化格式推算显存占用和吞吐，从质量、速度、匹配度、上下文四个维度给每个模型打分
- ✨ 交互式 TUI 与 Web 面板：零依赖的终端界面开箱即用，另附功能更全的 Web Dashboard，并暴露 /api/v1/system、/api/v1/models 等 JSON 接口，方便接入编排器与自动化部署流水线
- ✨ 集群模式：指向 Kubernetes 集群（llmfit cluster init --kubernetes）、Ray dashboard 或手写的 cluster.toml，针对当前空闲 GPU 为模型家族的 vLLM 可服务变体排名，展示张量并行、流水线并行布局会占用哪些卡，并估算并发会话数
- ✨ 实测基准与社区回传：下载并服务模型后测出真实 tok/s，结果先落地本地并替换表格里的估算值，还能直接从 TUI 以 PR 形式贡献回项目，让别人在相同硬件上直接看到实测数字
- ✨ 多卡与运行时适配：支持多 GPU、MoE 架构、动态量化选择和速度估算，兼容 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时，覆盖 macOS、Linux 与 Windows
- 👥 适合谁：在本地跑开源模型的开发者，以及需要做模型选型和多卡、集群部署规划的工程师

`Rust` · Fork 2,661

### 4. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) — ⭐ 48,910（今日 +65）

> 首个开源金融K线基础模型，预训练覆盖45+全球交易所，可做K线序列预测。

Kronos是专门针对金融市场K线序列（OHLCV）预训练的decoder-only基础模型家族，不同于通用时间序列模型，它针对金融数据的高噪声特性做了专门设计：先用专用tokenizer把连续多维K线数据量化成分层离散token，再在这些token上预训练自回归Transformer，从而作为一个统一模型服务多种量化任务。使用上，加载Hugging Face上的tokenizer和模型后，用KronosPredictor几行代码即可完成预处理、归一化、预测与反归一化，得到未来K线预测；项目还提供微调脚本，便于适配自有任务。

- ✨ 首个开源的金融K线（candlestick）基础模型，预训练数据来自45+全球交易所
- ✨ 分层离散tokenizer将连续多维OHLCV K线量化成token，再由自回归Transformer建模
- ✨ KronosPredictor封装预处理、归一化、预测和反归一化，几行代码完成预测
- ✨ 提供Kronos-mini、small、base、large多种规格模型，参数从4.1M到499.2M，按算力需求选择
- ✨ 模型权重托管在Hugging Face Hub，可直接from_pretrained加载
- ✨ 提供微调脚本，可将Kronos适配到自己的量化任务
- 👥 适合谁：量化研究者、金融时序预测开发者，以及想把K线基础模型微调到自己任务的人。

`Python` · Fork 8,110

### 5. [antoniaci/blackbird](https://github.com/antoniaci/blackbird) — ⭐ 10,597（今日 +61）

> 一款 OSINT 命令行工具，能用用户名和邮箱在 600 多个社交平台批量反查账号，顺带生成 AI 画像。

Blackbird 是一个 Python 写的命令行 OSINT 工具，解决的问题很直接：手上只有一个用户名或邮箱，想知道这个人在哪些社交平台注册过。它集成了 WhatsMyName 社区维护的 600 多个站点清单来做反向用户名搜索，误报率低，结果质量比较可靠。用法也简单，装完依赖后一条命令就能跑，例如 python blackbird.py --username johndoe 或 --email johndoe@example.com；加上 --pdf 可以把结果导出成排版好的 PDF 或 CSV，方便整理进报告。它还内置了一个免费的 AI 分析引擎，会根据账号命中的站点，给出这个用户的行为和技术画像，而且只把站点名称发给服务端，不上传敏感数据，AI 结论也会一并写进 PDF 导出。

- ✨ 用户名反查：基于 WhatsMyName 的 600+ 平台清单做账号搜索
- ✨ 邮箱反查：用邮箱地址在社交网络上匹配注册账号
- ✨ 免费 AI 画像：根据命中的站点分析用户的行为与技术特征，仅上传站点名
- ✨ 一键导出 PDF/CSV，AI 分析结果也会写进 PDF 报告
- ✨ 智能过滤，降低误报，提升结果可用性
- ✨ 支持 --setup-ai 生成 API Key，OTinstaller 第三方安装方式
- 👥 适合谁：适合做 OSINT 调查、安全研究、渗透测试前期信息收集的人员，以及需要核查账号归属的安全从业者。

`Python` · Fork 1,580 · 🔗 [官网](https://p1ngul1n0.gitbook.io/blackbird/)

### 6. [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) — ⭐ 3,868（今日 +169）

> 单二进制自托管的开源客服台，统一处理邮件、在线聊天和 WhatsApp。

LibreDesk 是一个开源、自托管的客服系统，定位为 Intercom、Zendesk、Chatwoot 的轻量替代品。它把邮件、网站实时聊天和 WhatsApp 会话收进同一个共享收件箱，团队可以用标签、自定义状态、团队和搜索来分派与跟进。除工单处理外，它还提供可搜索的多语言帮助中心、基于知识库的 AI 助手和坐席 Copilot，以及自动化规则、宏、按坐席容量自动分配、SLA、CSAT 与报表。部署很直接：Railway 一键、Docker Compose 或下载二进制，初始化 Postgres、设置 System 用户密码后访问 9000 端口即可。

- ✨ 共享收件箱统一接入邮件、网站实时聊天和通过 Meta Cloud API 连接的 WhatsApp，并可添加网站聊天组件。
- ✨ 提供可搜索的多语言帮助中心，AI 助手能基于知识库回答在线聊天问题，必要时转接人工坐席。
- ✨ 坐席 Copilot 可在收件箱内起草回复、总结对话和查找答案，减少切换工具。
- ✨ 用团队、标签、自定义状态、自定义属性和 snoozing 组织会话，并支持搜索。
- ✨ 自动化规则可打标签、分配和路由会话；宏可一步发送保存的回复并执行会话操作；支持按坐席容量自动分配。
- ✨ 支持 SLA 响应目标与违约预警、CSAT 评分和响应时长/解决率/坐席活动分析；另有角色权限、Google/Microsoft/OIDC 单点登录、活动日志、API 和 webhooks。
- 👥 适合谁：需要自托管客服台的中小团队、初创公司，以及重视数据控制权的运维和支持团队。

`Go` · Fork 440 · 🔗 [官网](https://libredesk.io)

### 7. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — ⭐ 101,342（今日 +2,142）

> 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI 编码代理设计。

HyperFrames 是 HeyGen 开源的 AI 视频编辑器：用 HTML、CSS、JavaScript、媒体素材和可定位动画描述画面，最终确定性渲染为 MP4，无需 React。它解决的核心问题是——视频编辑通常离不开复杂时间轴软件，AI 代理也无法直接理解工程文件；而在这里，视频就是代码，你可以让 Claude Code、Codex、Cursor 直接改写某一帧上的文字、加快剪辑节奏或更换字幕。它提供四种使用方式：浏览器里的 Studio（免安装、免费 HeyGen 账号登录）、Mac/Windows/Linux 桌面应用、通过 skills 接入你自己的编码代理，以及直接调用 hyperframes CLI。

- ✨ 四种入口：浏览器 Studio、桌面应用、AI 编码代理 skills、命令行 CLI
- ✨ 用 HTML/CSS/JS 加媒体素材和可定位动画组合画面，确定性渲染为 MP4
- ✨ 自然语言编辑：请求加大标题、加快剪辑或换字幕时，只改对应局部而非整体重做
- ✨ 支持自带素材剪辑，也支持复刻参考视频
- ✨ 内置 HyperFrames agent，可在 Studio 中免写代码完成制作与修改
- ✨ 提供组件目录（Catalog）、示例库（Showcase）和快速上手文档
- 👥 适合谁：前端开发者、AI 编码代理用户，以及想用代码或自然语言做视频、不愿学传统剪辑软件的创作者。

`TypeScript` · Fork 9,632 · 🔗 [官网](https://hyperframes.studio)

### 8. [hindsightai/hindsight](https://github.com/hindsightai/hindsight) — ⭐ 72,330（今日 +1,198）

> Hindsight：不只记住对话、还能持续学习的 Agent 长期记忆系统，MIT 开源。

Hindsight 是一个面向 Agent 的记忆系统，目标是让智能体具备长期记忆，并在此基础上不断学习，而不是仅能回放聊天历史。README 指出，它规避了 RAG 和知识图谱在长期记忆任务上的短板，并在 LongMemEval 基准上达到 SOTA；相关成绩由弗吉尼亚理工 Sanghani 人工智能与数据分析中心和《华盛顿邮报》独立复现。接入方式灵活：你可以通过 Docker 一键启动服务（数据存入本地卷，也可对接外部 PostgreSQL 或 Oracle），也可以使用 Python 内嵌模式，无需单独起服务；客户端覆盖 Python 与 NPM，还提供两行代码即可套用的 LLM Wrapper、各类框架集成、编码 Agent 技能包和 MCP Server。它支持 25+ LLM 提供商，包括本地 Ollama、LM Studio，以及直接用 ChatGPT Plus、Claude Pro、Cursor、GitHub Copilot 订阅而无需 API Key。

- ✨ 以 retain / recall / reflect 三个核心操作组织记忆读写与反思
- ✨ 区分多种记忆类型，并支持 observations 观察沉淀
- ✨ 提供 mental models & pages 与 decision models，让记忆结构化为可复用认知
- ✨ memory banks 记忆库隔离，适配多用户、多 Agent 场景
- ✨ LongMemEval 长期记忆基准 SOTA，成绩经第三方独立复现
- ✨ Docker 一键部署或 Python 内嵌免服务运行，25+ LLM 提供商与 MCP/编码 Agent 集成
- 👥 适合谁：需要为 Agent 构建长期记忆与学习能力的 AI 开发者、初创团队及企业工程团队。

`Python` · Fork 9,063 · 🔗 [官网](https://hindsight.ai/oss)

### 9. [tt-a1i/archify](https://github.com/tt-a1i/archify) — ⭐ 109,338（今日 +945）

> 把任意想法、计划或代码库变成可交互可视化图表的 AI Agent 技能

Archify 是一个开源的 Agent Skill，可以安装在 Claude Code、Codex CLI、Cursor、OpenCode 等 AI 编程助手中使用。它解决的问题是：想法、系统架构和代码库通常只用文字说明，既不直观也不方便分享。安装后，你只要用自然语言向 AI Agent 描述需求，例如“画一个 Web 请求流程：浏览器调用 API，API 查 Redis，缓存未命中则查 PostgreSQL 并回填缓存”，Archify 就会生成可在浏览器中探索、修改和分享的交互式 HTML。你也可以让它直接阅读仓库代码，生成有源码依据的架构图；或者把一个开放性问题做成结论先行的单页问答。生成的图表支持继续对话式修改，例如添加认证、高亮某条路径、切换主题。

- ✨ 10 种图表类型，覆盖流程、架构、思维导图等多种表达需求
- ✨ 单页问答（Explainer）：结论先行，每问一屏，混排表格、步骤、图表、代码和校验过的示意图
- ✨ 架构诊断（Architecture Diagnosis）：读取仓库并给出有源码依据的架构分析与问题发现
- ✨ Story 故事化讲解，可导出 1080p 视频
- ✨ PR/MR 走查：对真实 Pull Request 生成可交互的讲解页面
- ✨ 对话式迭代：用自然语言继续增删节点、高亮路径、切换明暗主题
- 👥 适合谁：适合用 AI Agent 写代码的开发者、需要讲清系统架构的技术负责人，以及要分享 PR 变更和方案思路的工程团队

`JavaScript` · Fork 7,545 · 🔗 [官网](https://archify.si)

### 10. [langbot-app/LangBot](https://github.com/langbot-app/LangBot) — ⭐ 24,309（今日 +813）

> 开源生产级平台，把大模型接入主流 IM，可视化编排 Agent、知识库与插件。

LangBot 是一个开源的生产级平台，用来构建接入即时通讯的 AI 机器人。它解决的核心问题是：模型能力再强，也得落到团队每天在用的聊天工具里，而各家 IM 的接口、鉴权、限流、运维方式都不同。LangBot 用一套代码抹平这些差异，覆盖 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉、KOOK，并内置知识库、插件体系与可视化工作流。部署方式包括一行安装脚本、Docker Compose、Zeabur/Railway 一键上云和官方托管云，装完打开 localhost:5300，在 Web 面板里配好模型和机器人就能跑，不需要手写 YAML。

- ✨ AI 对话与 Agent 能力：支持多轮对话、工具调用、多模态输入和流式输出，内置 RAG 知识库，并深度对接 Dify、Coze、n8n、Langflow、Deerflow 等外部编排平台。
- ✨ 工作流（Beta）：在可视化画布上编排固定步骤，可由消息、命令、定时任务、平台事件或 webhook 触发，串起分类、模型/Agent/API 调用、数据存储与回复；用一句话描述需求，Workspace 助手即可自动生成、测试并启用。
- ✨ 全平台 IM 覆盖：Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉、KOOK 共用一套代码。
- ✨ 生产级治理能力：访问控制、速率限制、敏感词过滤、完整监控与异常处理，可直接承载企业场景。
- ✨ 插件生态与扩展性：数百个插件、事件驱动架构、组件扩展，支持 MCP 协议，并提供插件市场。
- ✨ Web 管理面板与多流水线：在浏览器里完成配置、管理与监控，无需编辑 YAML；不同业务场景可并行运行多条流水线。
- 👥 适合谁：想把大模型快速落地到 IM 场景的开发者、创业团队与企业 IT/运维团队。

`Python` · Fork 2,538 · 🔗 [官网](https://space.langbot.app/cloud)


## 🚀 Show HN 今日新品

[Building a peer to peer "internet"](https://news.ycombinator.com/item?id=50864434) · ⬆️ 229 · 💬 138

> Building a peer to peer "internet"

[Gaussian Splat of a Blue Morpho Didius](https://news.ycombinator.com/item?id=50807506) · ⬆️ 198 · 💬 33

> Hacker News 热帖展示用高斯泼溅技术重建的 Blue Morpho Didius 蝴蝶，获 180 分、31 条评论。

[No Slop UI](https://news.ycombinator.com/item?id=50865101) · ⬆️ 182 · 💬 126

> Show HN 发布 No Slop UI，主打拒绝 AI 生成粗糙感的界面设计，获 182 分、126 条评论热议。


## 🧡 Product Hunt 今日榜

[SoftSync](https://www.producthunt.com/products/softsync) · Product Hunt

> SoftSync 是一款面向增长的一体化 AI 客户关系管理（CRM）工具，今天在 Product Hunt 发布。

[Sitepeel](https://www.producthunt.com/products/sitepeel) · Product Hunt

> Sitepeel 发布：可复制任意网站的设计、字体、配色和素材资源。

[CabinCRM](https://www.producthunt.com/products/cabincrm) · Product Hunt

> CabinCRM 是一款运行在 Mac 上的简洁 CRM 工具，采用一次付费买断制。

[Google MedGemma 2](https://www.producthunt.com/products/google) · Product Hunt

> 谷歌发布开源健康AI模型MedGemma 2，可在手机上直接运行。

[Nimbra](https://www.producthunt.com/products/nimbra) · Product Hunt

> Nimbra 是一款快速的原生电子邮件客户端，支持 Mac、Windows 和 Linux。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了一个零广告免登录的法律速算与法考刷题桌面网页版，支持微信扫码和小程序云同步](https://www.v2ex.com/t/1264350) · 💬 1 回复

> 做了一个零广告免登录的法律速算与法考刷题桌面网页版，支持微信扫码和小程序云同步

[基于 decision API 做了一个垃圾内容过滤器](https://www.v2ex.com/t/1264347) · 💬 0 回复

> 独立开发者分享了一款基于 decision API 制作的垃圾内容过滤器，用于自动识别并拦截垃圾信息。

[独立开发了一个跑在 iPhone 上的 AI Agent，支持本地 Linux 、SSH、Skills、插件和生成式 UI](https://www.v2ex.com/t/1264346) · 💬 0 回复

> 独立开发者推出

[对于大家提的智能组织，我是这样看的](https://www.v2ex.com/t/1264345) · 💬 0 回复

> 独立开发者发帖回应社区关于“智能组织”功能的讨论，阐述自己的设计思路。

[\[首发+送码\] Mirror Hub：用手机远程控真机/模拟器，补齐 AI Coding 开发 App 的最后一步验收](https://www.v2ex.com/t/1264338) · 💬 8 回复

> 独立开发者发布 Mirror Hub，用手机远程控制真机或模拟器，补齐 AI Coding 开发 App 的最后验收环节。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 把工具输出挡在上下文窗口之外的免费本地插件，支持 11 种编码代理 | `JavaScript` | 38,495 | +1,067 |
| 2 | [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | 自主式 AI 渗透测试工具：先读源码找攻击路径，再用真实漏洞利用验证 Web 应用与 AP… | `TypeScript` | 53,144 | +78 |
| 3 | [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 检测你的 CPU、GPU 与内存，用一条命令告诉你硬件能跑哪些开源大模型 | `Rust` | 40,014 | +193 |
| 4 | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | 首个开源金融K线基础模型，预训练覆盖45+全球交易所，可做K线序列预测。 | `Python` | 48,910 | +65 |
| 5 | [antoniaci/blackbird](https://github.com/antoniaci/blackbird) | 一款 OSINT 命令行工具，能用用户名和邮箱在 600 多个社交平台批量反查账号，顺带生… | `Python` | 10,597 | +61 |
| 6 | [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) | 单二进制自托管的开源客服台，统一处理邮件、在线聊天和 WhatsApp。 | `Go` | 3,868 | +169 |
| 7 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用 HTML/CSS/JS 写视频、再渲染成 MP4 的开源 AI 视频编辑器，专为 AI… | `TypeScript` | 101,342 | +2,142 |
| 8 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | Hindsight：不只记住对话、还能持续学习的 Agent 长期记忆系统，MIT 开源。 | `Python` | 72,330 | +1,198 |
| 9 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | 把任意想法、计划或代码库变成可交互可视化图表的 AI Agent 技能 | `JavaScript` | 109,338 | +945 |
| 10 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 开源生产级平台，把大模型接入主流 IM，可视化编排 Agent、知识库与插件。 | `Python` | 24,309 | +813 |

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
