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

# 🔥 GitHub 每日 Trending · 2026-12-31

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [cursor/plugins](https://github.com/cursor/plugins) — ⭐ 33,272（今日 +2,574）

> Cursor 官方插件仓库，把开发工作流和 SaaS 工具接入 AI 编辑器

这是 Cursor 官方维护的插件集合，每个插件都是仓库根目录下的独立文件夹，并带有自己的 .cursor-plugin/plugin.json 清单，可以单独安装和使用。它解决的核心问题是：AI 编程助手通常只了解本地代码，却无法访问 PR 评审、云任务编排、Google Workspace、Salesforce 等真实工作流，而 Cursor 把这些能力封装成了可复用的插件。使用方式很直接：在插件目录中找到需要的能力并启用它，再通过 agent 技能、命令或 CLI 在对话里调用。目前已覆盖教学、代码审查、并行云端 agent 编排、SDK 开发，以及一大批第三方 SaaS 集成。

- ✨ Thermos 深度分支审查：针对安全性和正确性进行审计，采用严苛的代码质量评分标准，并行调度多个子 agent，并可选用 merge-ready PR 流程
- ✨ Orchestrate 把大型任务拆分给并行的云端 agent，并包含 planner、worker、verifier 和结构化交接
- ✨ Cursor Team Kit 提供 CI、代码评审、发版、本地自动化和验证等团队内部工作流
- ✨ Create Plugin 用来搭建和校验新的 agent 插件；Teaching 提供技能映射、练习计划和学习复盘
- ✨ Continual Learning 把对话记录增量写入 AGENTS.md 长期记忆；Ralph Loop 实现自引用式迭代 AI 循环
- ✨ 大量第三方集成：GitHub、Playwright、Gmail、Google Drive、Calendar、Docs、Sheets、Slides、Salesforce、HubSpot、Zoom、Gong、Ashby 等，可直接操作真实业务数据
- 👥 适合谁：使用 Cursor 的开发者、需要把 AI agent 接入团队工作流和 SaaS 工具的工程团队

`TypeScript` · Fork 3,534

### 2. [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — ⭐ 70,138（今日 +313）

> 为 AI 编程助手提供营销技能库，覆盖 CRO、文案、SEO、分析与增长。

这是一套面向 AI 代理的营销技能集合，本质是一批 Markdown 技能文件，让 Claude Code、Codex、Cursor、Windsurf 等支持 Agent Skills 规范的编码助手在遇到营销任务时，自动套用正确的框架和最佳实践。它解决的是技术型营销人和创始人用 AI 做营销时缺乏专业方法论的问题：所有技能都以 product-marketing 为基础，先读懂你的产品、受众与定位，再展开 SEO 审计、转化优化、冷邮件撰写、A/B 测试分析、推荐计划等具体工作。安装到项目后，代理会自行识别任务类型并调用相应技能，还可按引导流程连接营销工具账号，拿到真实的只读数据，而不必凭猜测下结论。

- ✨ product-marketing 基础技能，为所有其他技能提供产品、受众与定位上下文
- ✨ SEO 与内容方向：seo-audit、ai-seo、site-architecture、programmatic SEO
- ✨ CRO 方向：转化优化、注册流程、新手引导、弹窗设计
- ✨ 内容与文案：copywriting、copy-editing、cold-email、邮件撰写
- ✨ 付费与度量：广告、广告创意、A/B 测试、analytics 分析
- ✨ 增长与留存：推荐计划、免费工具、流失预防，以及 revops、销售赋能、定价、发布、营销创意与心理、用户研究等 GTM 与策略技能
- 👥 适合谁：技术型营销人、增长工程师和需要用 AI 代理执行营销任务的创始人。

`JavaScript` · Fork 10,500 · 🔗 [官网](https://marketing-skills.com)

### 3. [opendatalab/MinerU](https://github.com/opendatalab/MinerU) — ⭐ 90,018（今日 +403）

> 把 PDF、Office 等复杂文档转成 LLM 可用的 Markdown/JSON 的开源解析工具。

MinerU 是一个文档解析工具，专门解决“复杂文件喂不进 LLM”的问题：PDF、Office 文档和扫描件往往带着多栏排版、表格、公式和插图，直接抽取出来是乱码。MinerU 把这类文档转换成干净的 Markdown 或结构化 JSON，并且支持对扫描件和文档图片执行 OCR。它以 Python 包形式发布在 PyPI 上，本地装好后即可批量处理，也可以直接使用官方网页版和 HuggingFace Demo 先试效果。转换结果保留页码与内容块信息，方便在长文档问答中定位和引用原始出处。

- ✨ 将 PDF、Office 文档转换为 LLM 友好的 Markdown 或结构化 JSON
- ✨ 对扫描件和文档图片执行 OCR，识别其中的文字内容
- ✨ 完整抽取正文文本、表格、数学公式和图片等元素
- ✨ 输出保留页码与内容块标识，便于精确引用原文出处
- ✨ 支持长文档分段读取，不必一次性把整篇塞进上下文
- ✨ 提供 PyPI 上的 mineru 包，以及在线 Web App 和 HuggingFace Demo 供快速验证
- 👥 适合谁：构建 RAG、Agent 应用的开发者，以及需要批量处理论文、财报、扫描件的 LLM 数据工程团队。

`Python` · Fork 7,243 · 🔗 [官网](https://opendatalab.github.io/MinerU/)

### 4. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) — ⭐ 226,684（今日 +515）

> 把任意网页和文档转成 LLM 可用的干净数据，并提供搜索、抓取、交互和 550+ 数据源的一站式知识基础设施。

Firecrawl 是一个面向 AI 应用和智能体的网页数据层：你给它一个 URL 或者一句搜索词，它返回干净的 Markdown、结构化 JSON 或截图，省掉代理轮换、JS 渲染、限流这些脏活。README 强调它覆盖 96% 的网页（包括重 JS 的站点），P95 延迟约 3.4 秒，输出对 LLM 友好，能少烧 token。除了单页抓取，它还支持整站爬取、URL 发现、批量异步抓取、内容变更监控，以及用 Actions 先点击、滚动、输入再抽取，甚至用 AI 提示词在页面上继续操作。既可以开源自托管，也可以直接用托管服务，Python、Node、cURL、CLI 都提供一行调用的入口。

- ✨ Search：搜索网页并直接返回结果页的完整内容（markdown），省去二次抓取
- ✨ Scrape：把任意 URL 转成 Markdown、HTML、截图或结构化 JSON，自带代理、JS 渲染和限流处理
- ✨ Interact：先抓页面再用 AI 提示词或代码与页面交互，Actions 支持点击、滚动、输入、等待、按键
- ✨ Crawl 与 Map：一次请求爬完整站所有 URL，或快速发现站点全部链接
- ✨ Batch Scrape 与 Monitor：异步批量抓取上千 URL，并在网页内容变化时收到通知
- ✨ Parse 与 Alexandria：把 PDF、DOCX 等文档解析成 Markdown/JSON，并通过 Firecrawl Cloud 接入 550+ 数据提供商
- 👥 适合谁：适合做 AI Agent、RAG、知识库和数据采集的开发者与团队，需要稳定网页数据的后端与全栈工程师。

`TypeScript` · Fork 11,821 · 🔗 [官网](https://firecrawl.dev)

### 5. [obra/superpowers](https://github.com/obra/superpowers) — ⭐ 346,293（今日 +541）

> 为编码代理准备的一套完整软件开发方法论，让 AI 先问清需求再动手写代码

Superpowers 是一套构建在可组合技能之上的软件开发方法论，安装后会自动作用于你的编码代理。它不会立刻写代码，而是先退后一步问你真正想解决什么问题，把需求梳理成规格，并分块展示给你确认。设计通过后，它会生成一份实施计划，细到没有项目背景、不重视测试的初级工程师也能照着执行，并强调真正的红绿 TDD、YAGNI 和 DRY。你确认开始后，它进入子代理驱动开发流程：逐项推进任务，检查并评审每个子代理的产出，常常能自主按计划工作数小时而不偏离。技能会自动触发，你不需要额外操作。

- ✨ 技能自动触发：代理在对话开始就加载 using-superpowers 技能，无需手动调用
- ✨ 先澄清需求再编码：通过对话梳理出规格说明，并切成足够短、能真正读完的片段给你确认
- ✨ 可执行的实施计划：细化到初级工程师能照做，同时强调红绿 TDD、YAGNI 与 DRY
- ✨ 子代理驱动开发：每个工程任务交给子代理执行，主代理检查评审后继续推进
- ✨ 长时间自主工作：可连续数小时按既定计划推进而不跑偏
- ✨ 广泛的 harness 覆盖：Claude Code、Codex App/CLI、Cursor、Gemini CLI、GitHub Copilot CLI、Devin CLI、Factory Droid、Grok Build CLI、Kimi Code、OpenCode、Qwen Code 等均有对应安装方式
- 👥 适合谁：希望让 AI 编码代理按严谨工程流程交付、而不只是补全代码的个人开发者与团队

`Shell` · Fork 30,679

### 6. [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) — ⭐ 33,315（今日 +1,164）

> 收录 68 份覆盖 22 家模型厂商的提示词文件，包含系统提示、人格设定与工作区策略规范。

这是一个按厂商与模型分类整理的提示词仓库，收录覆盖 Claude、Gemini、Grok、GLM、DeepSeek、Kimi、Qwen、Gemma、GPT-OSS 以及 OpenCode Zen 免费模型在内的 68 份文件。所有文件都保持完整可粘贴，而不是只给出片段或摘要，内容涵盖系统提示、人格设定、内容策略、工作区配置文件、AGENTS.md 和 Ollama Modelfile。使用时，可按目录找到对应模型，再把文件内容复制到系统提示、AGENTS.md 或模型配置中。作者说明，这些材料用于研究指令层级、人格框架与策略覆盖如何影响模型行为，也可用于研究如何提高模型抗提示注入的能力。

- ✨ 收录 68 份提示词文件，覆盖 22 家模型厂商
- ✨ 文件按厂商和模型分目录组织，便于按目标模型检索
- ✨ 每份文件完整交付，可直接粘贴使用，不含摘要或截断片段
- ✨ 包含系统提示、人格锁定、内容策略、工作区运行策略等多种类型
- ✨ 提供 AGENTS.md 可直接放入的版本和 Ollama Modelfile 配置
- ✨ Markdown 表格按模型列出文件与类型，并支持通过 PR 贡献
- 👥 适合谁：研究提示词注入和指令层级行为的研究者、开发者，以及需要编写 AGENTS.md、工作区策略的 AI 工程师，尤其是红队与模型安全方向。

Fork 6,863

### 7. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — ⭐ 60,165（今日 +1,678）

> 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。

ARTEX 是一个自托管的 LLM 驱动渗透测试平台，它不只是给扫描器套一层聊天界面：规划器把目标拆成意图，worker 用真实工具执行，结果回写到资产图与探索图两张关联图谱中。所有发现都绑定抓取到的请求与响应作为证据，自主行动则受范围规则、审批门和预算约束。用 Docker Compose 三条命令即可启动，接入自己的 Anthropic/OpenAI 兼容端点或本地 Ollama。

- ✨ 闭环自主探索：目标分解、意图派发、worker 执行与结果回写形成循环，持续推进直到目标被证明，而不是停留在对话
- ✨ 双图谱审计轨迹：共享资产图记录目标上存在什么，每任务探索图记录尝试过什么、产出了什么、为什么，两者用锚点关联
- ✨ 带证据的发现：录制式 MITM 代理与浏览器扩展捕获真实流量，发现、证据引用和复测都绑定到具体的请求与响应
- ✨ 自主但有刹车：人工在环审批、argv 前缀规则、范围与拒绝门、token 和轮次预算、目标噪声治理，以及对工具输出的提示注入隔离
- ✨ 自托管且模型无关：单个 Go 二进制内嵌 Next.js 界面，配 PostgreSQL，可接自己的 Anthropic/OpenAI 兼容端点或本地 Ollama
- ✨ 多模型 worker 轮换：按 LLM 配置链顺序把 worker 意图轮流分配到不同 provider，支持并发执行、故障转移与排除已耗尽配置
- 👥 适合谁：安全团队、渗透测试人员与红队，以及希望把自动化渗透测试跑在自己基础设施上的开发者。

`Go` · Fork 21,667

### 8. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — ⭐ 222,846（今日 +832）

> 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。

Ponytail 是一个给 AI 编程 Agent 使用的技能包（skill），相当于把团队里那位扎马尾、话不多、五十行变一行的老工程师装进你的 Agent。它要解决的是 AI 编码助手常见的过度工程：为了一个日期选择器手搓 335 行日历，或者随手引入新依赖。Ponytail 让 Agent 先看仓库里已有什么、平台已自带什么，只写任务真正需要的那部分。它的原则不是“最少 token”，而是绝不砍掉校验、错误处理、安全与可访问性——代码小是因为必要，不是因为高尔夫式删减。README 给出的对照基准显示：代码量 -53%、耗时 -41%、成本 -26%、token -45%，同时 98% 的风险逻辑带测试（不用时为 68%），还附有 20 个 Agent 的兼容说明。

- ✨ 懒人式复用优先：先检查仓库现有组件和浏览器原生能力，10 行替代手搓的 335 行日期选择器
- ✨ 克制引入依赖：不为一件事装一个库，能拼装现有能力就不新增包
- ✨ 不牺牲正确性：校验、错误处理、安全、可访问性一律保留，只删冗余
- ✨ 自带测试倾向：基准中 98% 的风险逻辑附带测试，Agent 自写测试能拦住 66% 的注入 bug（对照组 46%）
- ✨ 可量化的收益：官方基准 39 个任务（含真实 FastAPI + React 仓库），代码 -53%、时间 -41%、成本 -26%、token -45%
- ✨ 安全任务全通过：SQL 注入、路径穿越、伪造 token、限流、畸形 CSV、缓存 6 类场景 30 次运行全数通过
- 👥 适合谁：日常用 AI Agent 写业务代码、受够了过度工程和多余依赖的开发者与团队。

`JavaScript` · Fork 13,289 · 🔗 [官网](https://ponytail.dev)

### 9. [heydamir/unslop](https://github.com/heydamir/unslop) — ⭐ 35,738（今日 +403）

> 一个把 AI 生成的「屎感」界面改成有设计感界面的 Claude 技能。

unslop 是一个给 Claude Code、Codex 和 Google Antigravity 用的技能。它专门处理「vibecoded」的界面，也就是 AI 生成感很重的那种：紫色渐变、发光、emoji 标签、夸张文案、间距不齐。它会先审一遍屏幕，列出所有 slop 证据，再根据你的产品定一个视觉方向，然后像设计师做 redline review 一样分轮修复间距、颜色、图标、文案、字体、布局、细节、视觉和动效；不绑定 Next.js、React、Vue、Svelte、Tailwind 或纯 HTML/CSS，仪表盘、App、落地页都能用，甚至只给一个线上链接也能改。

- ✨ 先发审计报告，逐条列出界面里的 slop 痕迹和所在位置，改之前先给方向让你把关
- ✨ 定义视觉方向：角色感、世界观、一两个主打色时刻和一个签名细节，全部从你的产品里推出来
- ✨ 按固定顺序分轮修复：间距、色彩、图标、文案、字体、排版、细节、视觉素材、动效
- ✨ 视觉素材建议用真实产品截图代替光滑的抽象光斑，需要场景或物体时可接 fal、Replicate、OpenAI images、Higgsfield 生成，生成前展示 prompt 并确认付费
- ✨ 生成不到 10 秒的方形 story 视频，展示屏幕一步步被 unslop 的过程，方便直接发社交平台
- ✨ 支持三种安装方式：Claude Code 插件市场（可设 local/project 作用域）、Codex 的 skill-installer 或手动复制、Antigravity 技能目录
- 👥 适合谁：用 AI 快速搭出界面、但想让它看起来像设计师做过的前端、独立开发者和产品团队。

`JavaScript` · Fork 2,415

### 10. [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) — ⭐ 98,168（今日 +367）

> 把423家AI提供商的免费额度聚合成一个OpenAI兼容端点的开源网关

OmniRoute 是一个 OpenAI 兼容的 AI 网关：它把几十家提供商的免费额度、你自己的付费 key，以及任何自定义 OpenAI 兼容端点，统统收进一个 /v1 接口后面。手撸免费层要对接几十个 SDK、记住几十套限流规则，还完全不知道额度剩多少——它替你解决这些：每个请求自动选路，某家触限就切下一家，所有配额都被跟踪并显示在 dashboard 上。密钥在本机加密保存。用 npm、Docker 或桌面二进制几分钟跑起来，然后把 Claude Code、Codex、Cursor、Cline、Copilot 的 base URL 指过来即可。MIT 开源，目录数据不设付费墙。

- ✨ 单一 OpenAI 兼容 /v1 端点聚合 423 家提供商（66 家带免费额度、284 个免费模型），同时可挂自有付费 key 与自定义端点
- ✨ 智能路由 + 配额感知自动故障转移，某家打到上限就无缝切到下一家，支持 22 种路由策略
- ✨ 免费额度账本：323 条免费目录行、30 个公开配额池，dashboard 实时显示已用与剩余 token
- ✨ 提示压缩（RTK + Caveman 叠加）平均省约 89%（15–95%），让同样的配额撑更久
- ✨ API key 本地加密存储，不经过第三方
- ✨ npm、Docker、macOS/Windows/Linux 二进制多路安装，开箱接入 Claude Code、Codex、Cursor、Cline、Copilot
- 👥 适合谁：想把多家免费额度叠起来用、又不想在几十个 SDK 和限流之间来回折腾的开发者

`TypeScript` · Fork 15,775 · 🔗 [官网](https://omniroute.online)


## 🚀 Show HN 今日新品

[Touch screens for Home Assistant – esphome / lvgl](https://news.ycombinator.com/item?id=51059526) · ⬆️ 262 · 💬 69

> 用 esphome 和 LVGL 为 Home Assistant 打造触摸屏设备的新品发布帖

[Trapman – Endless honeypot maze for AI attack agents like ARTEX](https://news.ycombinator.com/item?id=51102137) · ⬆️ 191 · 💬 52

> Trapman：为 ARTEX 等 AI 攻击智能体打造的无限蜜罐迷宫，HN 上获 191 分热议。

[Melbourne in 3D, with its real trams, trains and buses moving live](https://news.ycombinator.com/item?id=51099219) · ⬆️ 144 · 💬 61

> Show HN 发布墨尔本 3D 城市模型，真实的有轨电车、火车和公交实时运行。


## 🧡 Product Hunt 今日榜

[Bloodmotion](https://www.producthunt.com/products/bloodmotion) · Product Hunt

> Bloodmotion：无需浏览器即可把 HTML 转成视频的开源软件。

[Wislet](https://www.producthunt.com/products/wislet) · Product Hunt

> Product Hunt 今日新品 Wislet：把天气呈现为一座小巧、会动的 3D 岛屿。

[Tesser](https://www.producthunt.com/products/tesser-2) · Product Hunt

> Tesser：为每个编码智能体和worktree提供专属云端虚拟机。

[Left on README](https://www.producthunt.com/products/left-on-readme) · Product Hunt

> Left on README 上线：追踪你如何对待编程代理，以及它们的花费。

[GitHub Copilot Automations for JetBrains](https://www.producthunt.com/products/github-copilot) · Product Hunt

> GitHub Copilot Automations 登陆 JetBrains，可在 IDE 内定时执行重复性 AI 编码任务。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做个 3d 俯视角的搜打撤，欢迎来提点意见](https://www.v2ex.com/t/1269079) · 💬 0 回复

> 独立开发者在 V2EX 分享自制的 3D 俯视角搜打撤游戏，欢迎各位提意见。

[写了本开源书讲 Agent 外面那层 Harness，附两套能跑的实验](https://www.v2ex.com/t/1269076) · 💬 0 回复

> 中文独立开发者开源了一本书，讲解 Agent 外层的 Harness，并附两套可运行实验。

[尝试做了个完全离线友好的输入法，支持 Android 和 iOS](https://www.v2ex.com/t/1269075) · 💬 0 回复

> 有开发者在 V2EX 分享一款完全离线友好的输入法，同时支持 Android 和 iOS。

[2026 年的最后一天，给自己做一本独一无二的 2027 年日历吧](https://www.v2ex.com/t/1269071) · 💬 0 回复

> 独立开发者在 V2EX 分享自制的 2027 年独一无二日历，可为自己定制。

[扫完国内外 80 个科技官网的 AI 爬虫就绪度：37% 国内大厂首页是空壳 SPA，全场第一反而是 TiDB（附开源数据集）](https://www.v2ex.com/t/1269069) · 💬 0 回复

> 扫完国内外 80 个科技官网的 AI 爬虫就绪度：37% 国内大厂首页是空壳 SPA，全场第一反而是 TiDB（附开源数…

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 官方插件仓库，把开发工作流和 SaaS 工具接入 AI 编辑器 | `TypeScript` | 33,272 | +2,574 |
| 2 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 为 AI 编程助手提供营销技能库，覆盖 CRO、文案、SEO、分析与增长。 | `JavaScript` | 70,138 | +313 |
| 3 | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 把 PDF、Office 等复杂文档转成 LLM 可用的 Markdown/JSON 的开… | `Python` | 90,018 | +403 |
| 4 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 把任意网页和文档转成 LLM 可用的干净数据，并提供搜索、抓取、交互和 550+ 数据源的… | `TypeScript` | 226,684 | +515 |
| 5 | [obra/superpowers](https://github.com/obra/superpowers) | 为编码代理准备的一套完整软件开发方法论，让 AI 先问清需求再动手写代码 | `Shell` | 346,293 | +541 |
| 6 | [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | 收录 68 份覆盖 22 家模型厂商的提示词文件，包含系统提示、人格设定与工作区策略规范。 | — | 33,315 | +1,164 |
| 7 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。 | `Go` | 60,165 | +1,678 |
| 8 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。 | `JavaScript` | 222,846 | +832 |
| 9 | [heydamir/unslop](https://github.com/heydamir/unslop) | 一个把 AI 生成的「屎感」界面改成有设计感界面的 Claude 技能。 | `JavaScript` | 35,738 | +403 |
| 10 | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 把423家AI提供商的免费额度聚合成一个OpenAI兼容端点的开源网关 | `TypeScript` | 98,168 | +367 |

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
