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

# 🔥 GitHub 每日 Trending · 2026-12-16

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — ⭐ 15,584（今日 +1,689）

> 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直接开打。

Decepticon 是一个开源的自主红队 Agent：它把攻击性安全作业从“跑个 nmap 再写份报告”推进到可持续编排的自动化流程。它要解决的核心问题是，红队工具链太零散、环境搭建太重、上下文中断后无法继续。安装只需执行一条 curl 脚本（Windows 用 PowerShell 或 WSL2），随后用 decepticon onboard 向导选好模型供应商、填入 API Key 与模型配置，就能进入终端 CLI 开始作业。默认启动会拉起核心管理平面，专家级工作负载（BloodHound CE、Sliver C2、REA/Ghidra 等）由编排器按需调起。CLI 里用 / 浏览命令、Tab 补全，支持 Red 与 Blue 模式切换、Plan 模式、会话保存与恢复；不想自建也可以用官方云端版。

- ✨ 一键安装与引导：curl 脚本安装，onboard 交互向导配置供应商、API Key 和模型档案，默认拉起核心管理平面后直接进入 CLI
- ✨ 按需编排专家工作负载：BloodHound CE、Sliver C2、REA/Ghidra 等专用环境不常驻，由编排器按需调起
- ✨ 交互式终端 CLI：斜杠命令浏览、Tab 补全、Ctrl+R 搜索输入历史、/model 与 /status 查看模型与会话连接
- ✨ Red/Blue 双模式：随时在攻击作业与 Blue 调查分析之间切换
- ✨ Plan 模式：先用 /plan 进入规划态，把思路理清再交给 Agent 执行
- ✨ 会话持久化：/sessions、/resume、/new 保留历史对话与终端滚动缓冲，中断后能接着干，且不会新建交战范围或改变目标授权
- 👥 适合谁：红队成员、渗透测试人员与安全研究员，以及需要在隔离环境中演练攻防的安全团队。

`Python` · Fork 2,798 · 🔗 [官网](https://decepticon.red)

### 2. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) — ⭐ 17,213（今日 +2,655）

> 聚合并子、里番、JAV、音声、小说与游戏的跨平台成人内容客户端

HentaiPark 是一个 18+ 的第三方内容聚合客户端，自己不托管资源，把分散在多个站点的本子、里番、JAV、视频、小说、音声和游戏收进一个界面。找内容可在「发现」按分类浏览或跨站搜索，粘贴链接、番号也能直达作品；看到一半退出，下次从「继续看」接着读，新章节在「收藏 → 更新」里等；需要登录或代理的站点在「我的 → 站点 / 网络」配置。目前只有 Android 手机版经过真机打磨、适合日常使用，平板、iOS、Windows 和 Web 端仍处于原型验证阶段。

- ✨ 跨站检索：按二次元/三次元与媒体类型筛选多站搜索，粘贴链接或番号直达作品，另可浏览本子、里番与 JAV 榜单、用图片反搜作品线索
- ✨ 阅读与观看：吃瓜图文与视频、漫画滚动/翻页/双页阅读、视频选集倍速与续播、小说书签标注与朗读
- ✨ 收藏与追更：分组整理收藏、保留阅读进度、查看新章节，订阅作者、频道与关键词
- ✨ 离线与导出：下载漫画、视频、音声、小说、帖子附件和游戏资源，导入导出 CBZ，已完成图集章节导出 PDF
- ✨ 翻译与过滤：翻译标题、章节名、简介、标签、评论、正文、文本字幕和弹幕，并按标签屏蔽不想看的内容
- ✨ 隐私与备份：应用锁、无痕浏览、封面模糊及部分平台防截屏，备份收藏、进度、订阅与设置
- 👥 适合谁：想在手机上集中找资源、追更和离线保存的成年用户，目前以 Android 手机为主

`TypeScript` · Fork 2,012

### 3. [obra/superpowers](https://github.com/obra/superpowers) — ⭐ 338,407（今日 +589）

> 为编码代理准备的一套完整软件开发方法论，让 AI 先问清需求再动手写代码

Superpowers 是一套构建在可组合技能之上的软件开发方法论，安装后会自动作用于你的编码代理。它不会立刻写代码，而是先退后一步问你真正想解决什么问题，把需求梳理成规格，并分块展示给你确认。设计通过后，它会生成一份实施计划，细到没有项目背景、不重视测试的初级工程师也能照着执行，并强调真正的红绿 TDD、YAGNI 和 DRY。你确认开始后，它进入子代理驱动开发流程：逐项推进任务，检查并评审每个子代理的产出，常常能自主按计划工作数小时而不偏离。技能会自动触发，你不需要额外操作。

- ✨ 技能自动触发：代理在对话开始就加载 using-superpowers 技能，无需手动调用
- ✨ 先澄清需求再编码：通过对话梳理出规格说明，并切成足够短、能真正读完的片段给你确认
- ✨ 可执行的实施计划：细化到初级工程师能照做，同时强调红绿 TDD、YAGNI 与 DRY
- ✨ 子代理驱动开发：每个工程任务交给子代理执行，主代理检查评审后继续推进
- ✨ 长时间自主工作：可连续数小时按既定计划推进而不跑偏
- ✨ 广泛的 harness 覆盖：Claude Code、Codex App/CLI、Cursor、Gemini CLI、GitHub Copilot CLI、Devin CLI、Factory Droid、Grok Build CLI、Kimi Code、OpenCode、Qwen Code 等均有对应安装方式
- 👥 适合谁：希望让 AI 编码代理按严谨工程流程交付、而不只是补全代码的个人开发者与团队

`Shell` · Fork 30,200

### 4. [mattpocock/skills](https://github.com/mattpocock/skills) — ⭐ 348,087（今日 +904）

> 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编码代理技能集

这是 Matt Pocock 每天实际使用的一套 agent skills，目标是用它们做真正的工程开发，而不是让 AI 随意生成代码（俗称 vibe coding）。README 明确指出 GSD、BMAD、Spec-Kit 这类方案虽然想帮忙，但通过接管流程夺走了开发者的控制权，出了问题也难以排查；这些技能则反过来追求小而可改、可自由组合，并且不绑定任何模型。安装上支持 Claude Code、Codex、GitHub Copilot、Gemini CLI，也能通过 npx skills 装到 cursor、opencode、devin、windsurf、amp 等代理里；插件方式会自动更新，也可以复制成可编辑文件手动维护。装完在每个仓库跑一次 /setup-matt-pocock-skills，告诉它你用哪个 issue tracker、triage 打什么标签、文档存哪里，就能开工。

- ✨ grill-me：在动手前让 agent 反过来追问你细节，先对齐需求再写代码
- ✨ grill-with-docs：grill-me 的加强版，额外带上文档与上下文资料一起盘问
- ✨ setup-matt-pocock-skills：每个仓库跑一次，配置 issue tracker、triage 标签和文档存放位置
- ✨ /triage 配合自定义标签做工单分类
- ✨ 共享语言（glossary）文档，让 agent 用项目自己的术语说话，避免啰嗦绕圈
- ✨ 小而可组合的技能设计，不接管流程、任何模型都能用，改起来没有负担
- 👥 适合谁：用 Claude Code、Codex、Copilot 等代理写真实项目、想在保留控制权的前提下提升协作效率的开发者

`Shell` · Fork 29,568 · 🔗 [官网](https://aihero.dev/skills)

### 5. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) — ⭐ 1,710（今日 +616）

> 用 Rust 编写的原生 Microsoft Teams 聊天客户端，支持 Windows、Linux 和 macOS，登录即可使用。

Rusty Teams 是一个开源的原生 Microsoft Teams 客户端。它不使用 Electron 外壳，直接登录单位账号就能使用，无需注册或额外配置；它对接与 Teams 网页版相同的 API，因此公司租户可以直接使用。启动时先读取本地缓存，再通过实时连接同步消息。密码不会交给应用：会话留在登录用的浏览器中，Google Calendar 的令牌存入系统密钥链。它提供桌面端应有的日常体验：聊天与频道、消息编辑与定时发送、音视频会议、日历、托盘图标和自动更新。需要注意，它属于非官方项目，API 变化可能影响使用。

- ✨ 聊天与频道：置顶顺序、聊天文件夹、隐藏团队、频道帖子卡片与行内回复、已读回执、输入状态、在线状态和活动流，支持离线全文搜索与 Ctrl+K 快速切换
- ✨ 消息与输入框：发送、编辑、删除、表情回应、引用回复、转发、@提及，支持图片文件、链接预览、GIF、贴纸和 Adaptive Cards，带 Markdown 快捷输入、emoji 选择器与定时发送，草稿重启后保留
- ✨ 通话与会议：一对一和群组通话、来电弹窗、未接来电提醒、从聊天加入会议（等候室、参会者列表、发言指示）、视频、屏幕共享、背景模糊、实时字幕，以及主持人管控和小窗模式
- ✨ 日历：内置 Outlook 日历，可选合并多个 Google Calendar 账户，并指定新会议写入哪个日历
- ✨ MCP 智能体：可选的本地 MCP 服务器，允许智能体读取指定聊天并给出回复或回应建议，但由你决定是否发送；支持一键接入 Claude Code、Codex CLI、Copilot CLI、VS Code 和 Cursor，也能把消息交给编码智能体命令行处理
- ✨ 应用体验：Windows 自动后台更新、Linux 可选更新、多租户访客组织切换并显示未读数、单实例运行与托盘图标，以及各平台键盘快捷键
- 👥 适合谁：适合想摆脱浏览器标签页和 Electron 卡顿、同时重度使用 Teams 工作的开发者与团队。

`Rust` · Fork 205 · 🔗 [官网](https://danieldaeschle.github.io/rusty-teams/)

### 6. [openai/plugins](https://github.com/openai/plugins) — ⭐ 9,078（今日 +232）

> OpenAI Codex 插件示例合集，覆盖设计、协作与多端开发工作流。

这是 OpenAI 维护的 Codex 插件示例集合，每个插件放在 plugins/<name>/ 下，并带有必需的 .codex-plugin/plugin.json 清单，还可以包含 skills、MCP、agents、commands、hooks 等配套文件。仓库提供默认 marketplace 配置，API key 登录用户另有独立 marketplace。开发者可以直接参考这些示例了解插件目录结构、能力组织和接入方式，也可以基于现有示例改造自己的 Codex 插件。

- ✨ 提供统一的插件目录规范：每个插件包含 plugin.json 清单，可按需加入 skills、agents、commands、hooks、MCP 等文件。
- ✨ 内置默认 marketplace 配置，并说明 API key 登录用户使用的独立 marketplace 路径。
- ✨ Figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则。
- ✨ Notion 示例覆盖规划、研究、会议与知识沉淀等知识工作流。
- ✨ 多端开发示例包括 iOS SwiftUI、macOS SwiftUI/AppKit、Web 部署/UI/支付/数据库，以及 Expo/React Native 的 SDK 升级与 EAS 流程。
- ✨ 更多插件组合包括 Netlify、Remotion、Google Slides 等基于 skill 和 MCP 的示例包。
- 👥 适合谁：想开发 Codex 插件，或需要把设计、协作和多端开发流程接入 Codex 的开发者。

`JavaScript` · Fork 1,181

### 7. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — ⭐ 42,668（今日 +1,296）

> 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。

ARTEX 是一个自托管的 LLM 驱动渗透测试平台，它不只是给扫描器套一层聊天界面：规划器把目标拆成意图，worker 用真实工具执行，结果回写到资产图与探索图两张关联图谱中。所有发现都绑定抓取到的请求与响应作为证据，自主行动则受范围规则、审批门和预算约束。用 Docker Compose 三条命令即可启动，接入自己的 Anthropic/OpenAI 兼容端点或本地 Ollama。

- ✨ 闭环自主探索：目标分解、意图派发、worker 执行与结果回写形成循环，持续推进直到目标被证明，而不是停留在对话
- ✨ 双图谱审计轨迹：共享资产图记录目标上存在什么，每任务探索图记录尝试过什么、产出了什么、为什么，两者用锚点关联
- ✨ 带证据的发现：录制式 MITM 代理与浏览器扩展捕获真实流量，发现、证据引用和复测都绑定到具体的请求与响应
- ✨ 自主但有刹车：人工在环审批、argv 前缀规则、范围与拒绝门、token 和轮次预算、目标噪声治理，以及对工具输出的提示注入隔离
- ✨ 自托管且模型无关：单个 Go 二进制内嵌 Next.js 界面，配 PostgreSQL，可接自己的 Anthropic/OpenAI 兼容端点或本地 Ollama
- ✨ 多模型 worker 轮换：按 LLM 配置链顺序把 worker 意图轮流分配到不同 provider，支持并发执行、故障转移与排除已耗尽配置
- 👥 适合谁：安全团队、渗透测试人员与红队，以及希望把自动化渗透测试跑在自己基础设施上的开发者。

`Go` · Fork 15,346

### 8. [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) — ⭐ 128,422（今日 +826）

> 完全本地运行的 ElevenLabs 开源替代品，可克隆音色、设计声音、配音和转写，覆盖 646 种语言

VoiceStudio 是一个完全运行在本地设备上的 AI 语音工作台，定位是 ElevenLabs 的开源替代方案。它把语音克隆、音色设计、视频配音、听写、转写和有声书旁白整合到一个应用里：音频素材不必上传云端，也不按字符计费，隐私和成本都掌握在自己手里。它支持 646 种语言，能在笔记本、台式机、服务器、手机和平板上运行，既有可直接下载的安装包，也能从源码自行构建；此外还提供 Pro 版和云端版。

- ✨ 语音克隆：用少量声音样本复刻音色，生成自然的旁白和对白
- ✨ 音色设计（Voice Design）：不依赖现成样本，直接描述并生成全新音色
- ✨ 视频配音：为视频生成或替换多语言配音
- ✨ 听写与转写：语音实时转成文字，或把录音整理成可编辑文稿
- ✨ 有声书制作：对长文本分章朗读并生成旁白
- ✨ 646 种语言覆盖，同一套工作流可在电脑、服务器、手机和平板上跑，并内置模型管理
- 👥 适合谁：内容创作者、播客与有声书制作者，以及看重隐私和离线部署的开发者与团队

`Python` · Fork 14,449 · 🔗 [官网](https://voicestudio.sh)

### 9. [cursor/plugins](https://github.com/cursor/plugins) — ⭐ 25,263（今日 +780）

> Cursor 官方插件仓库，把开发工作流和 SaaS 工具接入 AI 编辑器

这是 Cursor 官方维护的插件集合，每个插件都是仓库根目录下的独立文件夹，并带有自己的 .cursor-plugin/plugin.json 清单，可以单独安装和使用。它解决的核心问题是：AI 编程助手通常只了解本地代码，却无法访问 PR 评审、云任务编排、Google Workspace、Salesforce 等真实工作流，而 Cursor 把这些能力封装成了可复用的插件。使用方式很直接：在插件目录中找到需要的能力并启用它，再通过 agent 技能、命令或 CLI 在对话里调用。目前已覆盖教学、代码审查、并行云端 agent 编排、SDK 开发，以及一大批第三方 SaaS 集成。

- ✨ Thermos 深度分支审查：针对安全性和正确性进行审计，采用严苛的代码质量评分标准，并行调度多个子 agent，并可选用 merge-ready PR 流程
- ✨ Orchestrate 把大型任务拆分给并行的云端 agent，并包含 planner、worker、verifier 和结构化交接
- ✨ Cursor Team Kit 提供 CI、代码评审、发版、本地自动化和验证等团队内部工作流
- ✨ Create Plugin 用来搭建和校验新的 agent 插件；Teaching 提供技能映射、练习计划和学习复盘
- ✨ Continual Learning 把对话记录增量写入 AGENTS.md 长期记忆；Ralph Loop 实现自引用式迭代 AI 循环
- ✨ 大量第三方集成：GitHub、Playwright、Gmail、Google Drive、Calendar、Docs、Sheets、Slides、Salesforce、HubSpot、Zoom、Gong、Ashby 等，可直接操作真实业务数据
- 👥 适合谁：使用 Cursor 的开发者、需要把 AI agent 接入团队工作流和 SaaS 工具的工程团队

`TypeScript` · Fork 2,927

### 10. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — ⭐ 213,806（今日 +752）

> 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。

Ponytail 是一个给 AI 编程 Agent 使用的技能包（skill），相当于把团队里那位扎马尾、话不多、五十行变一行的老工程师装进你的 Agent。它要解决的是 AI 编码助手常见的过度工程：为了一个日期选择器手搓 335 行日历，或者随手引入新依赖。Ponytail 让 Agent 先看仓库里已有什么、平台已自带什么，只写任务真正需要的那部分。它的原则不是“最少 token”，而是绝不砍掉校验、错误处理、安全与可访问性——代码小是因为必要，不是因为高尔夫式删减。README 给出的对照基准显示：代码量 -53%、耗时 -41%、成本 -26%、token -45%，同时 98% 的风险逻辑带测试（不用时为 68%），还附有 20 个 Agent 的兼容说明。

- ✨ 懒人式复用优先：先检查仓库现有组件和浏览器原生能力，10 行替代手搓的 335 行日期选择器
- ✨ 克制引入依赖：不为一件事装一个库，能拼装现有能力就不新增包
- ✨ 不牺牲正确性：校验、错误处理、安全、可访问性一律保留，只删冗余
- ✨ 自带测试倾向：基准中 98% 的风险逻辑附带测试，Agent 自写测试能拦住 66% 的注入 bug（对照组 46%）
- ✨ 可量化的收益：官方基准 39 个任务（含真实 FastAPI + React 仓库），代码 -53%、时间 -41%、成本 -26%、token -45%
- ✨ 安全任务全通过：SQL 注入、路径穿越、伪造 token、限流、畸形 CSV、缓存 6 类场景 30 次运行全数通过
- 👥 适合谁：日常用 AI Agent 写业务代码、受够了过度工程和多余依赖的开发者与团队。

`JavaScript` · Fork 12,685 · 🔗 [官网](https://ponytail.dev)


## 🚀 Show HN 今日新品

[I built a retro game console for my kids](https://news.ycombinator.com/item?id=50838363) · ⬆️ 410 · 💬 111

> 一位开发者在 Show HN 分享为孩子自制的复古游戏机，获 319 分、80 条评论热议。

[Grad – open-source post-training stack for developers](https://news.ycombinator.com/item?id=50893397) · ⬆️ 218 · 💬 27

> Grad：面向开发者的开源后训练技术栈，Hacker News 热度 218 分。


## 🧡 Product Hunt 今日榜

[Claude Widgets](https://www.producthunt.com/products/claude) · Product Hunt

> Product Hunt 今日新品 Claude Widgets：可用对话让 Claude 为手机生成自定义主屏小组件。

[Unite MCP](https://www.producthunt.com/products/unite-mcp) · Product Hunt

> Unite MCP：在 Claude 中创作广告创意并预先测试效果。

[Krisp Voice Isolation API](https://www.producthunt.com/products/krisp) · Product Hunt

> Krisp 推出 Voice Isolation API，为语音 AI 智能体提供人声隔离能力。

[Karpo Land](https://www.producthunt.com/products/karpo-land) · Product Hunt

> Karpo Land 今日上线 Product Hunt，是让 AI 智能体聊天、交易、构建和游玩的神奇乐园。

[MailCheap](https://www.producthunt.com/products/mailcheap-3) · Product Hunt

> MailCheap 今天上线 Product Hunt，宣称运营新闻通讯比 beehiiv 便宜 83%。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了个简单的搜索引擎收录查询工具，大家有没有需要](https://www.v2ex.com/t/1265033) · 💬 0 回复

> V2EX 独立开发者分享了一款简单的搜索引擎收录查询工具，询问大家是否有需要。

[用 Scripting 给 iPhone 做了一个家庭网络诊断工具，不用打开终端也能检查设备状态](https://www.v2ex.com/t/1265031) · 💬 0 回复

> 借助 Scripting 为 iPhone 做了一个家庭网络诊断工具，无需打开终端也能检查设备状态。

[分享一个挺上头的 WebGL 3D 印度集市骑摩托网页游戏](https://www.v2ex.com/t/1265026) · 💬 0 回复

> V2EX 开发者分享用 WebGL 3D 打造的印度集市骑摩托网页游戏，玩起来挺上头。

[Retty - 同时支持 rex 和 herdr-core 的开源终端](https://www.v2ex.com/t/1265023) · 💬 0 回复

> Retty 是一款同时支持 rex 和 herdr-core 的开源终端工具。

[做了个小工具 Head Bop，让头像跟着音乐点头](https://www.v2ex.com/t/1265022) · 💬 0 回复

> 独立开发者发布小工具 Head Bop，可让头像随音乐节奏点头。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直… | `Python` | 15,584 | +1,689 |
| 2 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 聚合并子、里番、JAV、音声、小说与游戏的跨平台成人内容客户端 | `TypeScript` | 17,213 | +2,655 |
| 3 | [obra/superpowers](https://github.com/obra/superpowers) | 为编码代理准备的一套完整软件开发方法论，让 AI 先问清需求再动手写代码 | `Shell` | 338,407 | +589 |
| 4 | [mattpocock/skills](https://github.com/mattpocock/skills) | 从 Matt Pocock 日常使用的 .agents 目录整理的、小巧可组合的 AI 编… | `Shell` | 348,087 | +904 |
| 5 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 用 Rust 编写的原生 Microsoft Teams 聊天客户端，支持 Windows… | `Rust` | 1,710 | +616 |
| 6 | [openai/plugins](https://github.com/openai/plugins) | OpenAI Codex 插件示例合集，覆盖设计、协作与多端开发工作流。 | `JavaScript` | 9,078 | +232 |
| 7 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。 | `Go` | 42,668 | +1,296 |
| 8 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 完全本地运行的 ElevenLabs 开源替代品，可克隆音色、设计声音、配音和转写，覆盖 … | `Python` | 128,422 | +826 |
| 9 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 官方插件仓库，把开发工作流和 SaaS 工具接入 AI 编辑器 | `TypeScript` | 25,263 | +780 |
| 10 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。 | `JavaScript` | 213,806 | +752 |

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
