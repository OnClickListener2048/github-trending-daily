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

# 🔥 GitHub 每日 Trending · 2026-12-25

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [google-gemini/demolab](https://github.com/google-gemini/demolab) — ⭐ 9,609（今日 +560）

> Gemini 团队开源的四款 Agent Skills，涵盖深度调研、前端设计与 2.5D 视差叙事站。

DemoLab 是 Gemini 团队开源的 Agent Skills 库，把设计方向、工作流与脚本封装成按需加载的技能，避免每条提示词都被塞满说明。共四个技能：deep-research 做多智能体调研并输出带引用的报告；gemini-frontend-design 负责网站与 Web 应用设计；nano-banana-parallax 生成滚动驱动的 4K 多层 2.5D 视差叙事站；research-visuals 把验证过的证据转成图表、插图与地图。可通过 Vercel/Context7 CLI 或 Claude Code、Cursor、Codex 等插件市场安装。

- ✨ deep-research：派发并行子代理独立检索、核验一手来源并汇总成带引用报告；在数百次盲测中，评审更偏好使用该技能产出的结果（超过 90%）。
- ✨ gemini-frontend-design：针对 Gemini 模型的设计偏好调校，覆盖首屏格式、布局、配色、字体、定制图像、文案与动效；评测中相比无技能提升 67%，相比热门第三方前端设计技能提升 75%。
- ✨ nano-banana-parallax：基于 Gemini Nano Banana 3 的原生透明通道，用 Node.js + sharp 的 RGBA 管线和 Playwright 像素对比 QA，构建滚动驱动的 4K 多平面 2.5D 视差叙事网站。
- ✨ research-visuals：deep-research 的配套技能，用 HTML/SVG 与 Nano Banana 3 生成减法式图表、示意图、硬件剖面、科学与编辑插图及地图，表格保持原生形式。
- ✨ 双技能联动：在 40 个主题的盲测多模态评审中，deep-research + research-visuals 相对单独使用 deep-research 并配 Mermaid 图表，在 80 次定向对比中赢下 78 次；遇到纯文本提示时，不生成任何视觉内容。
- ✨ 多客户端安装：支持 Vercel skills CLI、Context7 CLI、Antigravity AGY CLI，以及 Claude Code、Cursor、OpenAI Codex 的插件市场命令，可按单个技能安装或整包安装。
- 👥 适合谁：使用 Claude Code、Cursor 等编码 Agent 的前端与全栈开发者，以及需要深度调研和视觉化产出的团队。

`JavaScript` · Fork 602

### 2. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) — ⭐ 10,445（今日 +986）

> 把任意网站逆向成带类型定义的 API 客户端，支持人工浏览和 AI 代理自动抓包

Reverse API Engineer 是一个 Python CLI 工具：你给出一个网站和一句目标（如"抓取 Apple 所有招聘岗位"），它用浏览器访问该站点——由你手动操作，或让 AI 代理自主操作——同时把网络流量录成 HAR 文件。随后由你配置的模型读取这些流量，自动生成可用的 API 客户端代码，支持 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 等语言。再也不用打开 DevTools 翻请求、手动复制 cURL、再拼一个客户端出来。它还能作为 skill 装进 Claude Code、Codex、Cursor、OpenCode 等编码代理，让你直接用自然语言要一个客户端。

- ✨ 浏览器抓包生成 HAR，模型读流量并输出可运行 API 客户端
- ✨ 手动模式、Agent 模式、engineer 重跑生成三种模式，Shift+Tab 切换
- ✨ 支持 Python、JS、TS、Go、Java、C#、PHP、Ruby、C、PowerShell 多语言输出
- ✨ Agent 模式支持 chrome-mcp（驱动你自己的 Chrome，保留登录态）与 Playwright MCP、Vercel agent-browser CLI
- ✨ 手动模式可选用独立 Chrome 配置（rae）或附加到自己已登录的 Chrome 窗口（mine）
- ✨ 生成产物包含 api_client、README、example_usage；可用 engineer <run_id> 基于旧抓包重新生成
- 👥 适合谁：需要把没有公开 API 的网站变成可用客户端的开发者、数据采集与自动化脚本作者，以及用 Claude Code、Cursor 等代理写代码的工程师

`Python` · Fork 972 · 🔗 [官网](https://reverseapi.dev)

### 3. [f/prompts.chat](https://github.com/f/prompts.chat) — ⭐ 181,329（今日 +127）

> 全球最大的开源 AI 提示词库，可浏览、贡献并私有化自托管部署。

prompts.chat（前身是 Awesome ChatGPT Prompts）是一个开源提示词库，收录了面向 ChatGPT、Claude、Gemini、Llama、Mistral 等各类模型的精选提示词。它解决了“不知道怎么写提示词、好提示词散落各处”的问题：你可以直接在网站按分类浏览，也可以拉取 PROMPTS.md、prompts.csv 或 Hugging Face 数据集随项目一起使用。想在团队内部用？项目支持完整自托管，数据留在自己手里。贡献提示词只需在网页提交，会自动同步回仓库。除提示词外，它还包括开源 AI 智能体和智能体团队，以及一本 31+ 章、覆盖 17 种语言的免费交互式提示工程指南，面向 8-14 岁儿童的儿童版内容也没有落下。

- ✨ 包含大量精选提示词，支持按网站分类浏览，并可获取 CSV、Markdown、Hugging Face 数据集等多种格式
- ✨ 网页端提交新提示词，提交后会自动同步回 GitHub 仓库，已有 180k+ star 的社区持续维护
- ✨ 完整自托管方案，组织可在内网部署并获得完全隐私保护
- ✨ Bots 与 Bot Teams：可发现和分享常驻运行的 AI 智能体，以及它们之间转交工作的团队，支持投票、评论、安装指引和变更请求
- ✨ 免费交互式《提示工程之书》：31+ 章节，覆盖思维链、少样本学习、智能体、计算机使用、AI 辅助软件开发（vibe coding 与 agentic engineering），提供 17 种语言版本
- ✨ Prompting for Kids：面向 8-14 岁儿童的交互式游戏化冒险内容
- 👥 适合谁：AI 使用者、提示词工程师，以及希望建立内部私有提示词库并支持合规自托管的企业团队。

`MDX` · Fork 22,937 · 🔗 [官网](https://prompts.chat)

### 4. [BerriAI/litellm](https://github.com/BerriAI/litellm) — ⭐ 65,847（今日 +75）

> 开源 AI 网关与 Python SDK，用 OpenAI 格式调用 100+ LLM 并统一治理成本、路由与日志。

LiteLLM 是一个可自托管、企业级能力的开源 AI Gateway。它解决多家模型接入时的 SDK 差异、鉴权方式、请求格式和错误类型不统一问题：你可以把它当作 Python SDK 直接集成到代码里，或部署成集中式 Proxy Server 供整个团队使用。核心体验是“一行改成 OpenAI 格式就能换模型”，同时把虚拟密钥、花费追踪、护栏、负载均衡、日志和管理后台一起带上。官方给出的性能基准是 1k RPS 下 8ms P95 延迟，仓库提供 Render、Railway、AWS、GCP 等一键部署入口。

- ✨ 统一接口：用 OpenAI 格式调用 OpenAI、Anthropic、Gemini、Bedrock、Azure、VertexAI、vLLM 等 100+ 提供商
- ✨ 双形态使用：Python SDK 直接集成，或部署 AI Gateway (Proxy Server) 作为组织级集中服务
- ✨ 成本治理：内置花费追踪、预算与虚拟密钥，支持团队级配额管理
- ✨ 可靠性与路由：负载均衡、故障切换，声称 1k RPS 下 8ms P95 延迟
- ✨ 安全护栏与日志：guardrails 策略控制，并记录请求/响应日志用于审计
- ✨ 全覆盖端点：/chat/completions、/responses、/embeddings、/images、/audio、/batches、/rerank、/messages 等
- 👥 适合谁：需要统一接入多家 LLM、做成本管控和多租户密钥管理的平台/后端与 AI 应用团队。

`Python` · Fork 14,391 · 🔗 [官网](https://docs.litellm.ai/docs/)

### 5. [anthropics/skills](https://github.com/anthropics/skills) — ⭐ 212,023（今日 +414）

> Anthropic 官方的 Agent Skills 示例库，教 Claude 可复用地完成专项任务。

这是 Anthropic 公开的 Claude Skills 实现集合。Skill 就是一个文件夹，里面装有说明、脚本和资源，Claude 会在需要时动态加载它们，从而学会按可重复的方式完成特定任务，例如按公司品牌规范做文档、按组织流程分析数据，或自动化个人琐事。仓库收录了覆盖创意设计、开发技术、企业沟通和文档处理的示例技能，每个技能都自包含在独立文件夹中，并含一个 SKILL.md；开发者可从中获取灵感，或参考其中的模式。仓库还以 Apache 2.0 开源了支撑 Claude 文档能力的 docx、pdf、pptx、xlsx 技能，作为复杂生产级技能的参考。用法很简单：在 Claude Code 中把仓库注册为插件市场，再安装 document-skills 或 example-skills；在 Claude.ai 付费计划中已内置；也可通过 Claude API 使用。

- ✨ Skill 机制：文件夹 + SKILL.md，Claude 按需动态加载
- ✨ YAML frontmatter 仅需 name 与 description 两个字段
- ✨ 按创意设计、开发技术、企业沟通、文档四类组织的示例技能集
- ✨ 开源 docx / pdf / pptx / xlsx 文档创建与编辑技能，生产环境在用
- ✨ Claude Code 插件市场一键安装 document-skills 或 example-skills
- ✨ 提供 Agent Skills 规范文档与 template 模板起步
- 👥 适合谁：想给 Claude 定制可复用能力、或想学习 Skill 写法的开发者与团队。

`Python` · Fork 24,714

### 6. [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — ⭐ 111,306（今日 +1,051）

> T3 Code 是 agent 控制台，可用手机、网页或桌面端远程操控本机上的编码智能体。

T3 Code 是一个「agent harness 控制面」：它自己不训练模型，而是接管你电脑上已经装好并登录的编码智能体，让你在 iOS、Android、网页和 Electron 桌面端统一查看和控制它们运行。它解决的是 agent 只能在单机终端里跑、离开工位就断线的问题，并沿用你已有的 Claude Code、Codex、Cursor 等订阅，不必另买 API key。装一行 curl 脚本或 npx t3@latest 即可试用；运行 t3 会启动服务并打开本地 Web 应用，t3 service install 能让它常驻后台，再从手机远程接入。

- ✨ 一个界面统管本机多个编码智能体：Claude Code、Codex、Cursor、Grok Build、OpenCode、Antigravity、fx
- ✨ iOS、Android、Web、Electron 桌面四端覆盖，支持从手机或另一台机器远程访问
- ✨ 复用你已有的订阅和 CLI 登录状态，前提是这些工具已在本机安装并认证
- ✨ 安装轻量：一行 curl / PowerShell 脚本，或 npx t3@latest 免安装试用，t3 update 升级
- ✨ 可注册为后台服务常驻运行，并支持通过 MCP 让外部 agent 接入
- ✨ 提供权限模式、键盘快捷键、项目设置、外观偏好和多账号切换等细粒度控制
- 👥 适合谁：已经在用 Claude Code、Codex 等命令行 agent 写代码，并希望多端或远程操控它们的开发者。

`TypeScript` · Fork 18,394 · 🔗 [官网](https://t3.codes)

### 7. [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) — ⭐ 8,488（今日 +435）

> 在操作系统层为任意进程加文件与网络沙箱的轻量工具，无需容器。

srt 是 Anthropic 为 Claude Code 打造的研究预览版沙箱工具。它借助 macOS 的 sandbox-exec、Linux 的 bubblewrap 和 Windows 的账户级过滤，在操作系统层面为任意进程施加文件与网络双重隔离，不用启动容器。默认采用最小权限，只放行你显式允许的路径和域名，适合用来安全运行 Agent、本地 MCP 服务器和 bash 命令。安装后以 srt "命令" 执行，规则写在 ~/.srt-settings.json 中。

- ✨ 文件系统限制：读取默认全部放行，但可用 denyRead 拒绝访问较大范围，再用 allowRead 重新放行其中指定路径；写入默认全部禁止，必须通过 allowWrite 显式放行路径。
- ✨ 网络限制：默认断网，通过 allowedDomains 和 deniedDomains 配置域名白名单，流量经宿主上的代理转发。
- ✨ Unix socket 限制：控制被沙箱进程对本地 IPC socket 的访问。
- ✨ 违规监控：在 macOS 上接入系统沙箱违规日志，实时告警。
- ✨ 使用方便：在 .mcp.json 的命令前加一层 srt 即可把 MCP 服务器关进沙箱，也能作为库嵌入自有程序。
- ✨ 跨平台：macOS 使用 Seatbelt 动态配置，Linux 使用 bubblewrap 和 network namespace，Windows 使用独立账户、WFP 出站过滤和写受限令牌。
- 👥 适合谁：需要给 AI Agent、MCP 服务器或本地脚本收紧权限的开发者与安全工程师。

`TypeScript` · Fork 760

### 8. [pydantic/monty](https://github.com/pydantic/monty) — ⭐ 9,941（今日 +118）

> 用 Rust 编写的高性能 Python 沙箱，专为安全执行 AI 生成的代码而设计。

Monty 是一个用 Rust 实现的 Python 沙箱，用来执行 LLM 生成的代码，避免容器沙箱带来的延迟、复杂度和成本。从运行中的池里取一个沙箱实例，耗时不到 1ms；官方文档称，除官方托管的 Agent Sandboxes 约需 20ms 外，常见沙箱服务约需 1500ms。沙箱内不存在文件系统、环境变量和网络，它只能通过你传入的函数与挂载点与宿主交互，因此外部调用只在宿主侧执行，沙箱内只拿到返回值。它支持 Python 3.15 子集，可作为 Python、JavaScript/TypeScript 和 Rust 的依赖直接嵌入，已被 Pydantic AI 的 Code Mode 采用。

- ✨ 启动快：从运行池中取沙箱实例耗时不到 1ms，官方文档称常见沙箱服务约需 1500ms
- ✨ 强隔离：沙箱内没有文件系统、环境变量和网络，外部访问只能通过你注入的函数与挂载点
- ✨ 宿主侧回调：像 nutrition 这样的外部函数在宿主上运行，沙箱内只能看到其返回值
- ✨ 多语言嵌入：提供 pydantic-monty（Python）、@pydantic/monty（JS/TS）、monty（Rust）三种包
- ✨ 可控的资源与状态：支持设置资源限制，并提供快照机制来管理执行状态
- ✨ 可观测的托管版：Pydantic Logfire 的 Agent Sandboxes 运行同一套 worker，并追踪每次执行
- 👥 适合谁：需要安全执行 AI 生成代码的 agent 框架开发者与平台工程师，尤其是对延迟敏感的 LLM 工具调用场景。

`Rust` · Fork 588 · 🔗 [官网](https://pydantic.dev/docs/monty/)

### 9. [Thysrael/Horizon](https://github.com/Thysrael/Horizon) — ⭐ 17,229（今日 +361）

> 用 AI 把散乱新闻源自动筛选并汇总成中英双语每日简报的自托管新闻雷达。

Horizon 是一个可以自己部署的 AI 新闻雷达。它先从你配置的多个新闻源抓取内容，再调用大模型完成筛选、归类和总结，最后每天生成一份中英文双语简报，让你只看真正值得看的部分。项目支持 Claude、GPT、Gemini、DeepSeek、豆包、MiniMax 等多种模型，你可以按成本和效果灵活切换；配合 GitHub Actions 的每日定时任务，也能做到无需手动操作、每天自动产出简报。

- ✨ 接入多个新闻源，持续抓取你关心的资讯（欢迎贡献新源）
- ✨ 用 AI 筛选、归类和总结新闻，过滤噪音只留重点
- ✨ 自动生成中英双语每日简报，中英文读者都能直接阅读
- ✨ 支持 Claude、GPT、Gemini、DeepSeek、豆包、MiniMax 等多种大模型，可自行切换
- ✨ 提供每日定时自动运行能力，挂上 GitHub Actions 即可每天自动更新
- ✨ 支持自托管部署，数据与信息源完全由自己掌控，并有在线文档与示例站点
- 👥 适合谁：想减少信息过载、希望每天用固定时间看完关键新闻的开发者与技术从业者。

`Python` · Fork 2,485 · 🔗 [官网](https://www.horizon1123.top)

### 10. [x119/OpenIHU](https://github.com/x119/OpenIHU) — ⭐ 264（今日 +37）

> 沃尔沃 SPA/CMA 车主的开源社区项目，为已停更的 Sensus 车机开发新应用与开发工具。

沃尔沃在旧版 SPA1 Sensus 车机上停掉了 Local Search、天气、Wikilocation、Yelp、Internet Maps 等联网应用，背后的 HERE 服务已下线，官方也明确不会补上。OpenIHU 就是一个非商业社区，自己动手把这些功能做回来，并开发 Sensus 原本没有的应用。仓库里提供 SDK（工具链、库和示例应用，v0.1，目前只在自研模拟器跑通）以及全屏 CarPlay 的教程和补丁脚本——脚本在你自己的车机文件上运行，可逐字节复现已实车验证的版本。项目不分发任何沃尔沃文件，改车机有风险，请先备份原厂文件。

- ✨ 全屏原生 CarPlay（748×840 竖屏），替代原厂的小窗口显示
- ✨ 把手机导航投到方向盘后的 DIM 仪表盘上
- ✨ OpenIHU SDK：用于构建 Sensus 应用的工具链、库与示例应用（v0.1，模拟器验证）
- ✨ 全屏 CarPlay 教程与补丁脚本，在自己车机文件上运行并复现实车验证版本
- ✨ 为沃尔沃已下线的联网应用（Local Search、天气、Yelp、Internet Maps 等）提供替代方案
- ✨ 配套文档与工具，降低 Sensus 平台开发门槛，方便新应用接入
- 👥 适合谁：沃尔沃 SPA/CMA 车主、应用开发者、逆向工程师、愿意在实车上测试的人以及设计师。

`Python` · Fork 54


## 🚀 Show HN 今日新品

[I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti](https://news.ycombinator.com/item?id=51035998) · ⬆️ 250 · 💬 90

> 有开发者用 3D 重建 5.3 公里柏林墙，并还原其 1984 年涂鸦。

[Say Sans – see how English sounds](https://news.ycombinator.com/item?id=51028540) · ⬆️ 207 · 💬 104

> Say Sans：把英语发音可视化，直观"看见"英语听起来是什么样。


## 🧡 Product Hunt 今日榜

[n8n Werk](https://www.producthunt.com/products/n8n-io) · Product Hunt

> n8n

[21st](https://www.producthunt.com/products/21st-dev-the-npm-for-design-engineers) · Product Hunt

> Product Hunt 今日新品 21st：教你的编程智能体理解并遵循你的设计审美。

[Skylight](https://www.producthunt.com/products/skylight-5) · Product Hunt

> Skylight：面向 Windows、Mac 和 Linux 的最佳开源动态岛工具

[Fastdive](https://www.producthunt.com/products/fastdive) · Product Hunt

> Fastdive：Mac 语音助手，能看你的屏幕并直接完成任务，今日 Product Hunt 上线。

[Railway Express](https://www.producthunt.com/products/railway-2) · Product Hunt

> Railway Express 在 Product Hunt 发布，让每个编程智能体都能拥有独立的云栈副本。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[开源写了个 Mac 机械键盘音效工具 KeyThock，塞进木鱼/Lo-Fi/麻将音等 8 种解压玩法](https://www.v2ex.com/t/1267581) · 💬 0 回复

> 开源 Mac 机械键盘音效工具 KeyThock，内置木鱼、Lo-Fi、麻将等 8 种解压音效。

[兄弟们我做了 2 个巨变态的游戏](https://www.v2ex.com/t/1267577) · 💬 1 回复

> V2EX独立开发者发帖，向网友分享自己做的两个被他称为“巨变态”的游戏。

[为醋包了盘饺子：不想写正则切小说章节，干脆自己训了个 880 万参数的端侧小模型 WTV5（附免上传 TXT 转 EPUB / 分章网页工具）](https://www.v2ex.com/t/1267560) · 💬 2 回复

> 开发者自训

[使用 muse 蹬了一个抽塔罗牌的网站 ，登录送积分 ，欢迎提意见](https://www.v2ex.com/t/1267556) · 💬 0 回复

> 独立开发者用 muse 做了个塔罗牌抽牌网站，登录送积分，欢迎提意见。

[一个神奇的网站，只有不上班的人才用的上](https://www.v2ex.com/t/1267555) · 💬 2 回复

> V2EX 独立开发者分享自制的"只有不上班的人才用得上"的神奇网站，主打非上班族使用场景。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [google-gemini/demolab](https://github.com/google-gemini/demolab) | Gemini 团队开源的四款 Agent Skills，涵盖深度调研、前端设计与 2.5D… | `JavaScript` | 9,609 | +560 |
| 2 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 把任意网站逆向成带类型定义的 API 客户端，支持人工浏览和 AI 代理自动抓包 | `Python` | 10,445 | +986 |
| 3 | [f/prompts.chat](https://github.com/f/prompts.chat) | 全球最大的开源 AI 提示词库，可浏览、贡献并私有化自托管部署。 | `MDX` | 181,329 | +127 |
| 4 | [BerriAI/litellm](https://github.com/BerriAI/litellm) | 开源 AI 网关与 Python SDK，用 OpenAI 格式调用 100+ LLM 并… | `Python` | 65,847 | +75 |
| 5 | [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方的 Agent Skills 示例库，教 Claude 可复用地完… | `Python` | 212,023 | +414 |
| 6 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | T3 Code 是 agent 控制台，可用手机、网页或桌面端远程操控本机上的编码智能体。 | `TypeScript` | 111,306 | +1,051 |
| 7 | [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | 在操作系统层为任意进程加文件与网络沙箱的轻量工具，无需容器。 | `TypeScript` | 8,488 | +435 |
| 8 | [pydantic/monty](https://github.com/pydantic/monty) | 用 Rust 编写的高性能 Python 沙箱，专为安全执行 AI 生成的代码而设计。 | `Rust` | 9,941 | +118 |
| 9 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 用 AI 把散乱新闻源自动筛选并汇总成中英双语每日简报的自托管新闻雷达。 | `Python` | 17,229 | +361 |
| 10 | [x119/OpenIHU](https://github.com/x119/OpenIHU) | 沃尔沃 SPA/CMA 车主的开源社区项目，为已停更的 Sensus 车机开发新应用与开发… | `Python` | 264 | +37 |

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
