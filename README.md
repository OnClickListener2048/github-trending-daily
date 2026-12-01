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

# 🔥 GitHub 每日 Trending · 2026-11-30

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [obra/superpowers](https://github.com/obra/superpowers) — ⭐ 330,191（今日 +826）

> 为编码代理准备的一套完整软件开发方法论，让 AI 先问清需求再动手写代码

Superpowers 是一套构建在可组合技能之上的软件开发方法论，安装后会自动作用于你的编码代理。它不会立刻写代码，而是先退后一步问你真正想解决什么问题，把需求梳理成规格，并分块展示给你确认。设计通过后，它会生成一份实施计划，细到没有项目背景、不重视测试的初级工程师也能照着执行，并强调真正的红绿 TDD、YAGNI 和 DRY。你确认开始后，它进入子代理驱动开发流程：逐项推进任务，检查并评审每个子代理的产出，常常能自主按计划工作数小时而不偏离。技能会自动触发，你不需要额外操作。

- ✨ 技能自动触发：代理在对话开始就加载 using-superpowers 技能，无需手动调用
- ✨ 先澄清需求再编码：通过对话梳理出规格说明，并切成足够短、能真正读完的片段给你确认
- ✨ 可执行的实施计划：细化到初级工程师能照做，同时强调红绿 TDD、YAGNI 与 DRY
- ✨ 子代理驱动开发：每个工程任务交给子代理执行，主代理检查评审后继续推进
- ✨ 长时间自主工作：可连续数小时按既定计划推进而不跑偏
- ✨ 广泛的 harness 覆盖：Claude Code、Codex App/CLI、Cursor、Gemini CLI、GitHub Copilot CLI、Devin CLI、Factory Droid、Grok Build CLI、Kimi Code、OpenCode、Qwen Code 等均有对应安装方式
- 👥 适合谁：希望让 AI 编码代理按严谨工程流程交付、而不只是补全代码的个人开发者与团队

`Shell` · Fork 29,426

### 2. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) — ⭐ 73,279（今日 +353）

> 从零训练64M参数小语言模型，2小时3块钱，完整覆盖LLM全流程的开源教程项目。

MiniMind 是一个从零手写大语言模型全流程的开源项目：用约3元GPU租用成本、单卡3090跑2小时，就能训练出64M参数的迷你语言模型。它要解决的是主流框架把训练封装得太黑箱、付费课程又讲不透的问题——核心算法全部用PyTorch原生实现，不依赖transformers/trl/peft的高层抽象，让你真正读懂每一行代码。项目还提供Tokenizer训练、全阶段开源数据、OpenAI兼容API服务端和Streamlit聊天界面，可直接上手复现和二次开发。

- ✨ 完整的MiniMind-LLM结构代码（Dense与MoE），主线对齐Qwen3/Qwen3-MoE生态
- ✨ 覆盖Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO/GRPO/CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏全流程
- ✨ 提供从收集、蒸馏、清洗到去重的高质量全阶段开源数据集，含工具调用与思考标记的Tokenizer训练代码
- ✨ 关键训练算法从零原生实现，同时兼容transformers/trl/peft、llama.cpp/vllm/ollama与Llama-Factory
- ✨ 支持单机单卡及多卡DDP/DeepSpeed训练、断点续训、wandb/swanlab可视化，并可在C-Eval等第三方评测集上测评
- ✨ 附带兼容OpenAI协议的极简服务端与Streamlit聊天WebUI，支持reasoning_content、tool_calls与open_thinking，可接入FastGPT、Open-WebUI
- 👥 适合谁：想深入理解大模型原理、亲手从零训练模型的学生、开发者与AI教学者。

`Python` · Fork 9,685 · 🔗 [官网](https://jingyaogong.github.io/minimind)

### 3. [cursor/plugins](https://github.com/cursor/plugins) — ⭐ 20,480（今日 +175）

> Cursor 官方插件仓库，把开发工作流和 SaaS 工具接入 AI 编辑器

这是 Cursor 官方维护的插件集合，每个插件都是仓库根目录下的独立文件夹，并带有自己的 .cursor-plugin/plugin.json 清单，可以单独安装和使用。它解决的核心问题是：AI 编程助手通常只了解本地代码，却无法访问 PR 评审、云任务编排、Google Workspace、Salesforce 等真实工作流，而 Cursor 把这些能力封装成了可复用的插件。使用方式很直接：在插件目录中找到需要的能力并启用它，再通过 agent 技能、命令或 CLI 在对话里调用。目前已覆盖教学、代码审查、并行云端 agent 编排、SDK 开发，以及一大批第三方 SaaS 集成。

- ✨ Thermos 深度分支审查：针对安全性和正确性进行审计，采用严苛的代码质量评分标准，并行调度多个子 agent，并可选用 merge-ready PR 流程
- ✨ Orchestrate 把大型任务拆分给并行的云端 agent，并包含 planner、worker、verifier 和结构化交接
- ✨ Cursor Team Kit 提供 CI、代码评审、发版、本地自动化和验证等团队内部工作流
- ✨ Create Plugin 用来搭建和校验新的 agent 插件；Teaching 提供技能映射、练习计划和学习复盘
- ✨ Continual Learning 把对话记录增量写入 AGENTS.md 长期记忆；Ralph Loop 实现自引用式迭代 AI 循环
- ✨ 大量第三方集成：GitHub、Playwright、Gmail、Google Drive、Calendar、Docs、Sheets、Slides、Salesforce、HubSpot、Zoom、Gong、Ashby 等，可直接操作真实业务数据
- 👥 适合谁：使用 Cursor 的开发者、需要把 AI agent 接入团队工作流和 SaaS 工具的工程团队

`TypeScript` · Fork 2,401

### 4. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — ⭐ 201,740（今日 +638）

> 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。

Ponytail 是一个给 AI 编程 Agent 使用的技能包（skill），相当于把团队里那位扎马尾、话不多、五十行变一行的老工程师装进你的 Agent。它要解决的是 AI 编码助手常见的过度工程：为了一个日期选择器手搓 335 行日历，或者随手引入新依赖。Ponytail 让 Agent 先看仓库里已有什么、平台已自带什么，只写任务真正需要的那部分。它的原则不是“最少 token”，而是绝不砍掉校验、错误处理、安全与可访问性——代码小是因为必要，不是因为高尔夫式删减。README 给出的对照基准显示：代码量 -53%、耗时 -41%、成本 -26%、token -45%，同时 98% 的风险逻辑带测试（不用时为 68%），还附有 20 个 Agent 的兼容说明。

- ✨ 懒人式复用优先：先检查仓库现有组件和浏览器原生能力，10 行替代手搓的 335 行日期选择器
- ✨ 克制引入依赖：不为一件事装一个库，能拼装现有能力就不新增包
- ✨ 不牺牲正确性：校验、错误处理、安全、可访问性一律保留，只删冗余
- ✨ 自带测试倾向：基准中 98% 的风险逻辑附带测试，Agent 自写测试能拦住 66% 的注入 bug（对照组 46%）
- ✨ 可量化的收益：官方基准 39 个任务（含真实 FastAPI + React 仓库），代码 -53%、时间 -41%、成本 -26%、token -45%
- ✨ 安全任务全通过：SQL 注入、路径穿越、伪造 token、限流、畸形 CSV、缓存 6 类场景 30 次运行全数通过
- 👥 适合谁：日常用 AI Agent 写业务代码、受够了过度工程和多余依赖的开发者与团队。

`JavaScript` · Fork 11,506 · 🔗 [官网](https://ponytail.dev)

### 5. [hieunc229/mailflare](https://github.com/hieunc229/mailflare) — ⭐ 8,072（今日 +149）

> 一个可自托管的 Google Workspace 替代品，为自定义域名提供邮箱、日历、网盘、预约和 AI 代理。

Mailflare 是开源的 Google Workspace 替代方案，解决小团队和开发者想用自己的域名提供专业邮箱，又不想被大厂订阅绑定、数据托管在别人手里的问题。它把邮件、日历、网盘、预约页面和内置 AI 代理整合成一套应用：你可以为域名创建个人或共享邮箱，设置收信路由规则，通过 Cloudflare Email、Resend 或 Amazon SES 收发邮件，文件存到 R2、B2 或 S3，数据库可选 D1、Postgres、MySQL、Turso 或本地 SQLite。部署很轻：点一下 Deploy to Cloudflare 按钮跑在 Workers 上，或用一个 Docker 容器自托管，然后访问 /setup 创建管理员、接入域名即可。

- ✨ 自定义域名邮箱，支持个人与共享邮箱及访问权限控制
- ✨ 收信路由规则：存储、转发、拒收或分类归档
- ✨ 日历支持带时区的重复事件，并向参与者发送邮件邀请
- ✨ Booking 公共预约链接，别人可直接挑选你的空闲时间
- ✨ Drive 文件存储与分享
- ✨ 内置 AI 代理，可搜索邮件、起草回复、管理日程，并可通过 MCP 接入其他 AI 工具
- 👥 适合谁：想用自有域名搭建专业邮箱、又希望数据自主可控的开发者、小团队和自托管爱好者。

`TypeScript` · Fork 1,454 · 🔗 [官网](https://mailflare.co)

### 6. [LUC4N3X/Levyra-deepsound](https://github.com/LUC4N3X/Levyra-deepsound) — ⭐ 2,153（今日 +141）

> 一款跨 Android、Windows、Linux 的开源音乐播放器，把流媒体与本地音乐合成一个曲库。

Levyra 是一个用 Kotlin 写的开源音乐播放器，覆盖 Android、Windows 和 Linux。它想解决的核心问题是：你平时听的流媒体歌曲和自己硬盘里的本地文件，通常散落在不同 App 里，而主流播放器又往往要求登录、推送广告、收集数据。Levyra 把两者合进同一个曲库，支持离线下载和逐行同步歌词，不需要注册任何 Levyra 账号，也没有广告和遥测。界面布局可以按自己的喜好调整，播放响应很快，曲库和收听记录不被平台绑定。安装渠道包括 GitHub Releases、F-Droid、OpenAPK 和 Obtainium，许可证为 GPL-3.0。项目方也明确声明只做播放器、不托管音乐，反对盗版。

- ✨ 流媒体曲目与本地文件合并到同一个曲库，统一浏览和播放
- ✨ 支持离线下载与逐行同步歌词
- ✨ 可在 JioSaavn 上匹配 320 kbps 音源，Android 和桌面端可选无损 FLAC，匹配校验不通过时回退到标准音源且队列、歌词、历史仍绑定原曲目
- ✨ 无需 Levyra 账号，无广告、无遥测、无数据锁定
- ✨ 可自定义的界面布局与快速播放体验，手机和 PC 上都能日常使用
- ✨ 内置广播（radio）与精美封面展示，并提供完善文档和多渠道分发（GitHub Releases、F-Droid、OpenAPK、Obtainium）
- 👥 适合谁：适合想要无广告、无账号、跨手机与桌面听歌，并且同时有流媒体和本地收藏的开发者和音乐爱好者。

`Kotlin` · Fork 63 · 🔗 [官网](https://levyra.dpdns.org)

### 7. [phone-harness/phone-harness](https://github.com/phone-harness/phone-harness) — ⭐ 6,488（今日 +140）

> 让 Claude Code、Codex 等 AI agent 直接操控真实 iPhone 和 Android 手机的开源工具

phone-harness 是一个 Python 命令行工具，目标是让 AI agent 真正“上手”你的手机。装上 CLI 后，agent 就能在你的实体手机上滑动、点击、输入文字、读取屏幕内容，从而完成订车、点单这类跨 App 的操作。它不需要越狱、不需要 Xcode，手机上也不用装任何东西：iPhone 通过 Mac 的“iPhone 镜像”窗口操作，Android 通过 adb 连接，也支持用 Phone Harness Cloud 把云端真机接入。安装方式很省心，把 README 里的 setup prompt 丢给你的编码 agent，它会自己装 CLI、注册 skill、询问用哪台手机，并带你走完需要手动确认的步骤。

- ✨ 支持 iPhone：通过 macOS 的 iPhone 镜像窗口操控，无需越狱或 Xcode
- ✨ 支持 Android：在 macOS、Linux、Windows 上通过 adb 连接真机
- ✨ 提供 find_text、tap、读屏等原语，agent 可滚动、点击、输入并读取屏幕内容
- ✨ 手机端零安装，不往设备里塞任何 App
- ✨ 一键 setup prompt，让编码 agent 自行完成安装、注册 skill 与引导配置
- ✨ 内置 phone-harness doctor 连接诊断，并可选 Phone Harness Cloud 云端真机（含 2FA、真实号码）
- 👥 适合谁：想让 AI agent 代操作真实手机的开发者，以及做移动端自动化、Agent 工具链的工程师

`Python` · Fork 684 · 🔗 [官网](phone-harness.com)

### 8. [sveltejs/svelte](https://github.com/sveltejs/svelte) — ⭐ 90,004（今日 +120）

> 把声明式组件编译成高效 JavaScript，并精准更新 DOM 的 Web 框架。

Svelte 提供了一种构建 Web 应用的新方式：一个编译器，它接收你写的声明式组件，把这些组件转换成高效的 JavaScript，并在数据变化时精准地更新 DOM。它要解决的是传统前端框架把大量工作留到浏览器运行时、依赖运行时机制查找界面差异所带来的开销问题——Svelte 把这一步提前到构建阶段完成。使用上，你按组件的方式组织界面和逻辑，交给 Svelte 编译后产出可直接运行的前端代码。项目采用 MIT 许可，开发完全由志愿者社区推动。

- ✨ 编译器式框架：在构建阶段将声明式组件转换为高效 JavaScript，而不是在浏览器里背着沉重的运行时
- ✨ 精准更新 DOM（surgically updates the DOM），数据变化时只改动真正需要改的部分，无需整棵虚拟 DOM 比对
- ✨ 声明式组件写法，界面与逻辑按组件组织，可读性和可维护性更好
- ✨ MIT 许可的完全开源项目，代码与许可条款透明
- ✨ 由志愿者社区驱动开发，可通过 Open Collective 资助，捐款用于托管等开发相关支出
- ✨ 有公开的 roadmap 和 Contributing Guide（含 packages/svelte 包）方便了解进展与参与贡献
- 👥 适合谁：希望减少运行时开销、愿意尝试编译式框架的前端开发者与 Web 应用团队。

`JavaScript` · Fork 5,989 · 🔗 [官网](https://svelte.dev)

### 9. [multica-ai/multica](https://github.com/multica-ai/multica) — ⭐ 58,435（今日 +98）

> 把 AI 编码 agent 当队友派活的开源自托管工作区，工作进度全程留在看板上

Multica 是一个可自托管的协作工作区，用来解决「同时开了好几个 agent 终端标签、每个都要重新解释上下文、还要全程盯着」的问题。它把你已经在用的编码 agent（Claude Code、Codex、Cursor、Copilot、Kimi、OpenCode 等）变成看板上的正式成员：给 agent 起名、指定 provider 和 runtime 后，就能像给同事派活一样把 issue 指派给它。agent 自己领取任务、在你自己机器或云主机上的 daemon runtime 里执行、边跑边评论、遇到阻塞会抛出来，最后交回给人类 review。意图、执行过程、决策和 diff 都挂在同一个 issue 上，没人需要重建上下文，也没有东西能在人类点头前上线。

- ✨ Agent 即队友：给每个 agent 起名字、绑定 provider 和 runtime，它会像普通成员一样出现在看板上并被指派 issue
- ✨ 兼容现有 agent CLI：Claude Code、Codex、Cursor、Copilot、Kimi、OpenCode 等直接用，不锁定厂商
- ✨ 自托管 runtime：agent 的「工位」是你笔记本或云主机上的 daemon，代码不离开你的机器
- ✨ 执行日志与实时干预：每次工具调用、命令和报错都带时间戳可回放，运行中回复消息会落进当前 run 而不是下一个
- ✨ Squads 与 Skills：人和 agent 混编成队由 leader 分派任务，把解决过的问题沉淀成所有 agent 可复用的 playbook
- ✨ Autopilots、Chat 与 Projects：用 cron 跑站会、审计和报告，直接向工作区提问或不起单就开始干活，并给项目挂上仓库和文档作为上下文
- 👥 适合谁：已经同时使用多个编码 agent、想要可审计可自托管的团队与独立开发者

`Go` · Fork 7,692 · 🔗 [官网](https://multica.ai)

### 10. [rtk-ai/rtk](https://github.com/rtk-ai/rtk) — ⭐ 88,250（今日 +96）

> 把常见开发命令的输出压缩 60-90% 的 CLI 代理，单个 Rust 二进制，装完即用。

RTK 是一个面向 AI 编程 Agent 的 token 成本削减工具。它安装在你的机器上，通过 hook 自动接管 git status、测试、diff、日志、构建等 100+ 条常见命令：Agent 发出命令时，实际执行的是 rtk 包装后的版本，原始输出在 Agent 读取前就被压缩成精简摘要，例如 40 行的 git status 变成 3 行总结。无需改配置、无需学习新命令，装完重启 Agent 即生效；每条命令开销低于 25ms。它同时提供 pipelines 机制，用一份 Agent 无关的配置文件做更进一步的优化，比如把重读取交给更便宜的模型、压缩 bash 之外的内容、在不破坏 prompt 缓存的前提下清理 API 流量。

- ✨ 开箱即用的输出压缩：100+ 条常用命令，单条开销低于 25ms，无需任何配置
- ✨ 透明接入 Agent：rtk init -g 注册 hook，重启后命令自动被包装，工作方式完全不变
- ✨ rtk gain 用量仪表盘：汇总统计、30 天 ASCII 图表、历史记录、按天明细与 JSON 导出
- ✨ rtk discover 找出被遗漏的节省机会，支持跨项目、按时间范围扫描
- ✨ Pipelines 进阶优化：一份 Agent 无关的配置文件，可从内置模板起步、安装社区分享的、或自己编写并分享
- ✨ 跨平台单二进制分发：Homebrew、winget、安装脚本均可，另有 RTK Pro 为团队提供统一网关、成本与合规管控
- 👥 适合谁：适合使用 Claude Code 等 AI 编程 Agent、希望降低 token 开销的开发者与团队。

`Rust` · Fork 5,681 · 🔗 [官网](https://www.rtk-ai.app)


## 🚀 Show HN 今日新品

[Old Nvidia and ATI tech demos, running again in the browser](https://news.ycombinator.com/item?id=50638503) · ⬆️ 358 · 💬 80

> 有人在浏览器中重新运行了 Nvidia 和 ATI 的旧技术演示，引发热议。

[Luciole Mono – terminal font designed for legibility](https://news.ycombinator.com/item?id=50677091) · ⬆️ 183 · 💬 73

> Luciole Mono 是一款主打高可读性的终端字体，在 Hacker News 上获 183 分、73 条评论。


## 🧡 Product Hunt 今日榜

[Nobody Knows My App](https://www.producthunt.com/products/nobody-knows-my-app-nykma) · Product Hunt

> Nobody Knows My App 在 Product Hunt 发布，主打“从应用到广告的最短路径”，帮开发者快速推广。

[AEOsome](https://www.producthunt.com/products/aeosome) · Product Hunt

> AEOsome 帮助商家让自家产品被 AI 推荐，今天在 Product Hunt 上线。

[MAI Cyber 2 Flash](https://www.producthunt.com/products/mai-image-2-3) · Product Hunt

> 微软推出 MAI Cyber 2 Flash，低成本安全 AI，支持 100 万 token 上下文。

[Trophy 2.0](https://www.producthunt.com/products/trophy-1-0) · Product Hunt

> Trophy 2.0 发布，为消费类应用提供 AI 生命周期营销代理，覆盖用户运营关键阶段。

[fastn](https://www.producthunt.com/products/fastn-ai) · Product Hunt

> fastn：让 AI 智能体构建客户可自定义的集成方案。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[巧鹊药历 1.3 更新：一周吃几天、一次吃几种药，现在更方便提交了](https://www.v2ex.com/t/1260997) · 💬 0 回复

> 巧鹊药历1.3更新，优化了按“一周吃几天、一次吃几种药”提交用药记录的操作，更方便。

[GPT 语考试，你能得几分？](https://www.v2ex.com/t/1260985) · 💬 0 回复

> GPT 语考试，你能得几分？

[做了个基于 Google Chrome 官方访问数据的网站分析与新站工具：HotRadar](https://www.v2ex.com/t/1260982) · 💬 0 回复

> 开发者推出 HotRadar，基于 Chrome 官方访问数据，做网站分析和新站工具。

[宠物动态壁纸](https://www.v2ex.com/t/1260981) · 💬 0 回复

> 独立开发者在 V2EX 分享「宠物动态壁纸」作品，把宠物动画搬上电脑桌面。

[ATO v2.4.0｜跨设备、跨 Agent 的开源编程任务编排工具](https://www.v2ex.com/t/1260977) · 💬 0 回复

> ATO v2.4.0 发布，这是一款开源编程任务编排工具，支持跨设备、跨 Agent 调度。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [obra/superpowers](https://github.com/obra/superpowers) | 为编码代理准备的一套完整软件开发方法论，让 AI 先问清需求再动手写代码 | `Shell` | 330,191 | +826 |
| 2 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 从零训练64M参数小语言模型，2小时3块钱，完整覆盖LLM全流程的开源教程项目。 | `Python` | 73,279 | +353 |
| 3 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 官方插件仓库，把开发工作流和 SaaS 工具接入 AI 编辑器 | `TypeScript` | 20,480 | +175 |
| 4 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。 | `JavaScript` | 201,740 | +638 |
| 5 | [hieunc229/mailflare](https://github.com/hieunc229/mailflare) | 一个可自托管的 Google Workspace 替代品，为自定义域名提供邮箱、日历、网盘… | `TypeScript` | 8,072 | +149 |
| 6 | [LUC4N3X/Levyra-deepsound](https://github.com/LUC4N3X/Levyra-deepsound) | 一款跨 Android、Windows、Linux 的开源音乐播放器，把流媒体与本地音乐合… | `Kotlin` | 2,153 | +141 |
| 7 | [phone-harness/phone-harness](https://github.com/phone-harness/phone-harness) | 让 Claude Code、Codex 等 AI agent 直接操控真实 iPhone … | `Python` | 6,488 | +140 |
| 8 | [sveltejs/svelte](https://github.com/sveltejs/svelte) | 把声明式组件编译成高效 JavaScript，并精准更新 DOM 的 Web 框架。 | `JavaScript` | 90,004 | +120 |
| 9 | [multica-ai/multica](https://github.com/multica-ai/multica) | 把 AI 编码 agent 当队友派活的开源自托管工作区，工作进度全程留在看板上 | `Go` | 58,435 | +98 |
| 10 | [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 把常见开发命令的输出压缩 60-90% 的 CLI 代理，单个 Rust 二进制，装完即用… | `Rust` | 88,250 | +96 |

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
