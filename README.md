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

# 🔥 GitHub 每日 Trending · 2026-12-27

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — ⭐ 173,267（今日 +1,299）

> 一个为 AI 编程助手注入设计智能的 Skills 工具，让 AI 生成的界面达到专业 UI/UX 水准。

UI UX Pro Max 是一套提供给 AI 编程助手（如 Claude、Cursor 等支持 skills 的 Agent）使用的设计智能技能包。它解决的问题很直接：AI 会写代码，但做出来的界面常常难看、配色混乱、布局业余。这个项目内置了 194 条推理规则和 80 种可检索的 UI 风格，当你要做某个产品或页面时，AI 会基于这些规则推理出合适的设计系统——包括布局模式、配色、字体、组件规范和交互细节，而不只是凭感觉写 CSS。它支持多平台与多框架（Web、移动端等），通过 npm 包 ui-ux-pro-max-cli 安装接入，v2.0 的核心是 Design System Generator，能在几秒内根据项目需求生成一套完整、量身定制的设计方案。

- ✨ Design System Generator：根据项目需求自动推理并生成完整设计系统，含布局模式、配色、字体与组件规范
- ✨ 194 条设计推理规则，覆盖转化率优化、信任感营造、CTA 布局等实际设计决策
- ✨ 80 种可检索 UI 风格库，让 AI 能按产品调性挑选并落地统一视觉风格
- ✨ 面向多平台、多框架的 UI/UX 支持，不局限于单一前端技术栈
- ✨ 以 AI Skill 形式集成进开发流程，在编码时直接产出专业级界面，而非事后返工
- ✨ 通过 npm CLI 快速安装接入，并配有官方网站与多语言文档（含简体/繁体中文等十余种语言）
- 👥 适合谁：适合用 AI 辅助写前端但苦于界面不够专业的开发者、独立开发者和快速做原型的团队。

`Python` · Fork 17,973 · 🔗 [官网](https://www.uupm.cc/)

### 2. [google/or-tools](https://github.com/google/or-tools) — ⭐ 15,464（今日 +207）

> Google 开源的组合优化工具箱，内置约束规划、线性规划和车辆路径等求解器。

OR-Tools 是 Google 开源的组合优化套件，用来求解调度、路径规划、装箱、网络流等 NP 难问题。它用 C++ 实现，同时提供 Python、C#、Java 包装，可直接通过 PyPI、NuGet、Maven 安装，也支持用 Bazel 或 CMake 源码构建；测试覆盖 Ubuntu、macOS 与 Windows。上手推荐跟着官方开发者指南的教程走，或直接翻 examples 目录下的多语言示例与 Jupyter notebook。Apache 2.0 协议，仓库还包含 CONTRIBUTING 指引，方便贡献者走 CLA 流程。

- ✨ 约束规划求解器：CP* 与 CP-SAT
- ✨ 线性规划求解器：单纯形法的 Glop 和一阶方法的 PDLP
- ✨ MPSolver / MathOpt，可对接商业及其他开源混合整数求解器
- ✨ 装箱、集合覆盖、背包等组合算法
- ✨ 旅行商问题与车辆路径问题（TSP / VRP）的专用路由算法
- ✨ 图算法：最短路、最小费用流、最大流、线性指派
- 👥 适合谁：需要解决调度、路径规划、资源分配等组合优化问题的算法与运筹工程师，以及做研究的学生。

`C++` · Fork 2,696 · 🔗 [官网](https://developers.google.com/optimization/)

### 3. [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) — ⭐ 11,081（今日 +253）

> 面向 GitHub PR 与 Issue 的 Claude Code 通用 Action，能回答问题、审查代码并直接改代码。

这是一个 GitHub Action，把 Claude Code 接入你的 PR 和 Issue 流程。它会根据工作流上下文自动判断何时启动：响应 @claude 提及、Issue 指派，或按显式提示执行自动化任务。Claude 可以回答代码与架构问题、审查 PR 改动并给建议，也能直接实现小修复、重构甚至新功能；过程中用可动态更新的勾选框展示进度。它支持 Anthropic 直连 API（API Key 或工作负载身份联邦）、Amazon Bedrock、Google Vertex AI 和 Microsoft Foundry 等多种鉴权方式，并且整个 Action 运行在你自己的 GitHub Runner 上。上手最快的方式是在终端打开 Claude Code 执行 /install-github-app，由它引导配置 GitHub App 和密钥（需要仓库管理员权限）。

- ✨ 智能模式检测：无需配置，按工作流上下文自动选择执行模式
- ✨ 交互式代码助手：回答代码、架构与编程问题
- ✨ PR 代码审查：分析改动并给出改进建议
- ✨ 代码实现：可做简单修复、重构乃至新增功能
- ✨ PR/Issue 深度集成：原生响应评论与 PR review
- ✨ 灵活工具权限：可访问 GitHub API 与文件操作，并能通过配置扩展
- 👥 适合谁：希望在 PR/Issue 流程里引入 AI 代码审查与自动改代码的团队和仓库维护者。

`TypeScript` · Fork 2,423

### 4. [alibaba/open-code-review](https://github.com/alibaba/open-code-review) — ⭐ 61,992（今日 +433）

> 阿里开源的 AI 代码审查 CLI，混合架构（确定性流水线 + LLM Agent），能给出精确到行级的审查意见。

Open Code Review 是阿里巴巴开源的 AI 代码审查命令行工具，源自其内部官方 AI 代码审查助手——两年间服务了数万名开发者、识别出数百万个代码缺陷，经过大规模验证后开源。它读取 Git diff，把变更文件交给可配置的 LLM，由一个具备工具调用能力的 Agent 生成结构化的行级审查评论：Agent 可以读取完整文件内容、搜索代码库、查看其他变更文件来获取上下文，做深度审查而不只停留在 diff 表面。除了 diff 审查，它还提供 ocr scan 命令审查整个文件，适合审计没有有效 diff 的陌生代码库或目录。使用门槛很低，配置好一个模型端点就能开始，兼容 OpenAI 与 Anthropic 接口。

- ✨ 混合架构：确定性流水线负责覆盖与定位，LLM Agent 负责深度推理，兼顾审查速度与准确度
- ✨ 行级精确的结构化评论，Agent 可读完整文件、搜索代码库、跨变更文件获取上下文，避免只看到 diff 片段
- ✨ ocr scan 全文件审查模式，用于代码库审计或没有有意义 diff 的目录
- ✨ 内置多语言规则集，覆盖 NPE、线程安全、XSS、SQL 注入等常见缺陷类型
- ✨ 模型端点可配置，兼容 OpenAI 与 Anthropic 接口，无需绑定特定厂商
- ✨ 支持 Claude Code、Codex、Cursor、Kimi Code 等 Agent 环境，覆盖 Windows、macOS、Linux，可通过 npm 安装
- 👥 适合谁：需要把代码审查自动化接入日常开发或 CI 的团队与个人开发者，尤其是对误报噪音、API 成本和审查耗时敏感的工程团队。

`Go` · Fork 4,803 · 🔗 [官网](https://open-codereview.ai)

### 5. [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) — ⭐ 7,403（今日 +71）

> 为 Claude Code 和 Codex 提供 12 个 LinkedIn 创作与营销技能包

这是一套开源的 Claude Skills 集合，包含 12 个技能，专门用来在终端里完成 LinkedIn 的内容工作：写帖子、写评论和回复、分析你的信息流，并帮你建立稳定的发布节奏。它解决的是 AI 生成内容机械、不像本人语气，以及发出去前没有把关的问题。这些技能会按你的语气起草内容，去掉 AI 套话，并且在任何内容真正发布前先等你确认。支持 Claude Code、Codex CLI、claude.ai、Claude Desktop、Hermes Agent 等，安装用插件市场命令或一条 npx skills add 即可，不需要写代码。

- ✨ 按你的口吻起草 LinkedIn 帖子和回复，预置 12 个可调用技能
- ✨ 写容易被看到的评论，而不是泛泛的“说得好”
- ✨ 分析你的 feed、帖子评论和互动人群，找出值得参与的话题
- ✨ 梳理并建立可持续的发布节奏，告别想起来才发
- ✨ 自动清理 AI 腔和套话，让内容读起来像真人写的
- ✨ 发布前必须经你审批确认，不会自行发出内容
- 👥 适合谁：在 LinkedIn 做个人品牌或内容营销的创始人、运营和顾问，不写代码也能用

`Python` · Fork 1,125 · 🔗 [官网](https://cccrafts.ai)

### 6. [meta/astryx](https://github.com/meta/astryx) — ⭐ 37,909（今日 +183）

> Meta 开源的设计系统，含 150+ 组件，可深度定制，也面向 AI 编程助手

Astryx 是一个在 Meta 内部发展八年、支撑 13000+ 应用的设计系统，现在以 MIT 协议开源。它把 150+ 无障碍组件、品牌级主题、暗色模式、现成模板和一个 CLI 打包成一套完整方案，解决的是组件库难以定制、样式被锁死、人和 AI 助手各用各的参考这几类问题。使用方式很简单：安装核心包、一个主题和 CLI，引入预构建 CSS，再用带类型的 React 组件，全程不需要配置构建插件或 PostCSS/Babel；组件内部实现可以直接导出，也可用 swizzle 把组件源码弹出到项目里。

- ✨ 150+ 无障碍 React 组件，覆盖常见界面需求
- ✨ 品牌级主题与暗色模式，主题本质上是一组 CSS 自定义属性覆盖，不 fork 源码也能彻底换皮
- ✨ 不锁定样式方案：组件用 StyleX 编写，但消费方可以用 Tailwind、CSS Modules 或普通 CSS 通过 className 覆盖
- ✨ 开放内部实现：组件可在任意层级组合，需要时用 swizzle 把组件完整源码弹出到自己的项目中接管
- ✨ CLI 工具链：查看组件文档、模板与脚手架、主题生成和 codemod，并可全局安装让编码助手随时调用
- ✨ 自带七套现成主题（neutral、butter、chocolate、matcha、stone、gothic、y2k），开箱即用
- 👥 适合谁：需要可深度定制、不锁定样式的 React 19 团队，尤其是希望人和 AI 助手共用同一套工具链的开发者

`TypeScript` · Fork 2,879 · 🔗 [官网](http://astryx.atmeta.com)

### 7. [opendatalab/MinerU](https://github.com/opendatalab/MinerU) — ⭐ 86,528（今日 +71）

> 把 PDF、Office 等复杂文档转成 LLM 可用的 Markdown/JSON 的开源解析工具。

MinerU 是一个文档解析工具，专门解决“复杂文件喂不进 LLM”的问题：PDF、Office 文档和扫描件往往带着多栏排版、表格、公式和插图，直接抽取出来是乱码。MinerU 把这类文档转换成干净的 Markdown 或结构化 JSON，并且支持对扫描件和文档图片执行 OCR。它以 Python 包形式发布在 PyPI 上，本地装好后即可批量处理，也可以直接使用官方网页版和 HuggingFace Demo 先试效果。转换结果保留页码与内容块信息，方便在长文档问答中定位和引用原始出处。

- ✨ 将 PDF、Office 文档转换为 LLM 友好的 Markdown 或结构化 JSON
- ✨ 对扫描件和文档图片执行 OCR，识别其中的文字内容
- ✨ 完整抽取正文文本、表格、数学公式和图片等元素
- ✨ 输出保留页码与内容块标识，便于精确引用原文出处
- ✨ 支持长文档分段读取，不必一次性把整篇塞进上下文
- ✨ 提供 PyPI 上的 mineru 包，以及在线 Web App 和 HuggingFace Demo 供快速验证
- 👥 适合谁：构建 RAG、Agent 应用的开发者，以及需要批量处理论文、财报、扫描件的 LLM 数据工程团队。

`Python` · Fork 7,071 · 🔗 [官网](https://opendatalab.github.io/MinerU/)

### 8. [agegr/pi-web](https://github.com/agegr/pi-web) — ⭐ 9,373（今日 +157）

> pi coding agent 的本地浏览器 UI，复用同一份配置与会话文件

Pi Web 是 pi coding agent 的本地浏览器界面，直接读取 pi 的本地配置和会话文件，因此你可以在浏览器里浏览、恢复历史对话，发起新的 agent 回合，配置模型与资源，还能查看项目文件。它提供 macOS 和 Windows 桌面应用，下载即用；也可通过 npx @agegr/pi-web@latest 启动，默认打开 http://127.0.0.1:30141。命令行支持端口、主机名、免自动打开浏览器、密码保护和反向代理相关选项，也提供 Docker 镜像。

- ✨ 会话工作区：按项目分组的对话可浏览、恢复、重命名、导出、删除，并显示运行状态、上下文用量、成本与压缩详情
- ✨ 两种分支方式：New session 从早期消息生成独立会话文件，Edit from here 在当前会话内建分支
- ✨ 引用其他会话：在输入框输入 # 选择一段对话，把它的有界转录作为历史上下文带进当前消息
- ✨ 项目文件工具：浏览与上传文件、查看 Git diff，预览源码、Markdown、图片、音频、PDF 和 DOCX，并自动刷新
- ✨ Git worktree 切换：侧边栏可切换 checkout，同时让同一仓库的会话保持分组
- ✨ Web 端配置：管理 provider 登录与 API key、模型、模型测试、插件包和 skills，无需离开界面
- 👥 适合谁：已经在用 pi agent、想要图形化会话管理与项目文件视图的开发者

`TypeScript` · Fork 1,423 · 🔗 [官网](https://agegr.github.io/pi-web/)

### 9. [stablyai/orca](https://github.com/stablyai/orca) — ⭐ 215,664（今日 +1,969）

> Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Codex 等编码代理。

Orca 是一个 AI 编排器：把 Claude Code、Codex 等编码代理组织成一支“代理舰队”，每个代理跑在各自独立的 git worktree 里，互不干扰。它要解决的是代理能写代码、但没人管理它们的问题：任务怎么拆、多个代理怎么并行、结果怎么回收、人不在电脑前怎么办。你可以把大任务交给一个协调者代理，由它拆解并启动 worker 代理；同一段对话能在 Chat 界面和原生终端之间来回切换而不丢上下文；worktree 还能跑在 SSH 主机或云端 VM 上，合上笔记本代理照样干活。桌面端支持 macOS/Windows/Linux，另有 iOS 与 Android 移动端。

- ✨ Chat 与终端双形态：同一个代理会话可在 Chat UI 和原生 CLI 之间自由切换，上下文不丢失
- ✨ 代理编排：把大任务交给协调者代理，它自动拆分、在各自 workspace 启动 worker 代理并汇总结果
- ✨ 并行 worktree：任务快速拆进互相隔离的环境，多个代理同时推进互不踩脚
- ✨ 任意环境运行：配对 Remote Orca Server、在任意 SSH 主机上工作，或给单个 worktree 分配云 VM，笔记本休眠也不中断
- ✨ 移动端伴随：iOS/Android App 在代理需要你时推送通知，直接在聊天里回复，人不在工位也能推动任务（比如让它开 PR）
- ✨ 审查与 Git 集成：查看 diff、在具体改动行上留批注回传给代理，还能用 diff 起草 commit 与 PR，并把失败的检查或 PR 评论回抛给代理修
- 👥 适合谁：同时推进多个 AI 编码任务的独立开发者与小团队，尤其是重度使用 Claude Code、Codex 的人。

`TypeScript` · Fork 14,071 · 🔗 [官网](https://orca.dev)

### 10. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — ⭐ 54,137（今日 +1,148）

> 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。

ARTEX 是一个自托管的 LLM 驱动渗透测试平台，它不只是给扫描器套一层聊天界面：规划器把目标拆成意图，worker 用真实工具执行，结果回写到资产图与探索图两张关联图谱中。所有发现都绑定抓取到的请求与响应作为证据，自主行动则受范围规则、审批门和预算约束。用 Docker Compose 三条命令即可启动，接入自己的 Anthropic/OpenAI 兼容端点或本地 Ollama。

- ✨ 闭环自主探索：目标分解、意图派发、worker 执行与结果回写形成循环，持续推进直到目标被证明，而不是停留在对话
- ✨ 双图谱审计轨迹：共享资产图记录目标上存在什么，每任务探索图记录尝试过什么、产出了什么、为什么，两者用锚点关联
- ✨ 带证据的发现：录制式 MITM 代理与浏览器扩展捕获真实流量，发现、证据引用和复测都绑定到具体的请求与响应
- ✨ 自主但有刹车：人工在环审批、argv 前缀规则、范围与拒绝门、token 和轮次预算、目标噪声治理，以及对工具输出的提示注入隔离
- ✨ 自托管且模型无关：单个 Go 二进制内嵌 Next.js 界面，配 PostgreSQL，可接自己的 Anthropic/OpenAI 兼容端点或本地 Ollama
- ✨ 多模型 worker 轮换：按 LLM 配置链顺序把 worker 意图轮流分配到不同 provider，支持并发执行、故障转移与排除已耗尽配置
- 👥 适合谁：安全团队、渗透测试人员与红队，以及希望把自动化渗透测试跑在自己基础设施上的开发者。

`Go` · Fork 19,412


## 🚀 Show HN 今日新品

[Touch screens for Home Assistant – esphome / lvgl](https://news.ycombinator.com/item?id=51059526) · ⬆️ 238 · 💬 64

> 用 esphome 和 LVGL 为 Home Assistant 打造触摸屏设备的新品发布帖


## 🧡 Product Hunt 今日榜

[Google Flow Agent](https://www.producthunt.com/products/google-flow) · Product Hunt

> Google Flow Agent 今日在 Product Hunt 发布，可在单次对话中生成含配音和配乐的 60 秒视频。

[GPT-6.2 Cyber](https://www.producthunt.com/products/openai) · Product Hunt

> GPT-6.2 Cyber：OpenAI 推出的安全模型，可用于漏洞利用、补丁和二进制文件分析。

[Google Stitch Skills](https://www.producthunt.com/products/stitch-by-google) · Product Hunt

> Google Stitch Skills 让 AI 编程助手具备 Google Stitch 的能力

[Second Brain for AI 4.2](https://www.producthunt.com/products/second-brain-cloudflare) · Product Hunt

> Second Brain for AI 4.2 发布：一个开源记忆库，让 Claude、ChatGPT 与 Cursor 共享同一份记忆。

[Vercel Racing Club](https://www.producthunt.com/products/vercel) · Product Hunt

> Product Hunt 今日上线 Vercel Racing Club，让你与领先 AI 模型训练的驾驶员同场竞速。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了个开源打字练习网站，可以根据平时打字和练习的表现自动出题](https://www.v2ex.com/t/1267936) · 💬 0 回复

> 有开发者分享了自研的开源打字练习网站，能依据日常打字与练习表现自动出题。

[做了个纯浏览器端的免费表情包文字生成器（100+ 模板 / 无水印 / 透明 PNG）](https://www.v2ex.com/t/1267935) · 💬 0 回复

> 独立开发者做了纯浏览器端免费表情包文字生成器，含100+模板、无水印、可导出透明PNG。

[有了 agent，感觉 esp32 这种小板子是真好玩啊](https://www.v2ex.com/t/1267930) · 💬 2 回复

> 独立开发者称借助 agent 编程后，觉得 esp32 这类开发板用起来很好玩。

[上次 V 友提议给同福客栈加段剧情，这回能绕到老邢背后看他结酒钱了（Three.js）](https://www.v2ex.com/t/1267927) · 💬 1 回复

> 独立开发者用 Three.js 给《同福客栈》加新剧情，可绕到老邢背后看他结酒钱。

[分享一款自己在用的 Hexo 主题 Pine，偏向技术文档阅读体验](https://www.v2ex.com/t/1267926) · 💬 0 回复

> 独立开发者分享自用 Hexo 主题 Pine，主打技术文档阅读体验。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 一个为 AI 编程助手注入设计智能的 Skills 工具，让 AI 生成的界面达到专业 U… | `Python` | 173,267 | +1,299 |
| 2 | [google/or-tools](https://github.com/google/or-tools) | Google 开源的组合优化工具箱，内置约束规划、线性规划和车辆路径等求解器。 | `C++` | 15,464 | +207 |
| 3 | [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) | 面向 GitHub PR 与 Issue 的 Claude Code 通用 Action，… | `TypeScript` | 11,081 | +253 |
| 4 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 阿里开源的 AI 代码审查 CLI，混合架构（确定性流水线 + LLM Agent），能给… | `Go` | 61,992 | +433 |
| 5 | [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | 为 Claude Code 和 Codex 提供 12 个 LinkedIn 创作与营销技… | `Python` | 7,403 | +71 |
| 6 | [meta/astryx](https://github.com/meta/astryx) | Meta 开源的设计系统，含 150+ 组件，可深度定制，也面向 AI 编程助手 | `TypeScript` | 37,909 | +183 |
| 7 | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 把 PDF、Office 等复杂文档转成 LLM 可用的 Markdown/JSON 的开… | `Python` | 86,528 | +71 |
| 8 | [agegr/pi-web](https://github.com/agegr/pi-web) | pi coding agent 的本地浏览器 UI，复用同一份配置与会话文件 | `TypeScript` | 9,373 | +157 |
| 9 | [stablyai/orca](https://github.com/stablyai/orca) | Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Code… | `TypeScript` | 215,664 | +1,969 |
| 10 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。 | `Go` | 54,137 | +1,148 |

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
