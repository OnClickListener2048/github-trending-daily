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

# 🔥 GitHub 每日 Trending · 2026-12-21

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) — ⭐ 23,488（今日 +57）

> 一个开放、轻量、基于事件的协议，标准化 AI Agent 与前端应用的连接方式。

AG-UI 解决的是“Agent 很强，但接不进用户界面”这一环：它规定 Agent 后端在运行过程中输出约 16 种标准事件，同时接受少量简单的 AG-UI 输入参数，前端依据这些事件实时渲染聊天、状态与界面组件。协议自带中间件层，支持 SSE、WebSocket、webhook 等任意传输方式，并允许宽松的事件格式匹配，因此不同框架写的 Agent 可以接入同一个前端。它还提供参考 HTTP 实现和默认连接器，用 npx create-ag-ui-app 就能在几秒内起一个可运行的应用。在协议栈中它与 MCP（给 Agent 工具）、A2A（Agent 之间通信）互补，负责把 Agent 带进面向用户的应用。

- ✨ 支持流式输出的实时 Agent 聊天
- ✨ 前后端双向状态同步，Agent 与 UI 共享同一份状态
- ✨ 生成式 UI 与结构化消息，让 Agent 直接驱动界面渲染
- ✨ 实时上下文增强，把用户当前环境信息持续喂给 Agent
- ✨ 前端工具集成，Agent 可调用浏览器侧定义的工具
- ✨ Human-in-the-loop 协作，支持人工介入、审批与修正
- 👥 适合谁：适合正在把 AI Agent 接入 Web 前端的开发者，以及想为自己的 Agent 框架补上用户交互层的团队。

`TypeScript` · Fork 2,071 · 🔗 [官网](https://ag-ui.com)

### 2. [1jehuang/jcode](https://github.com/1jehuang/jcode) — ⭐ 23,176（今日 +180）

> High performance coding agent harness written in R

High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows


`Rust` · Fork 2,736 · 🔗 [官网](https://jcode.sh)

### 3. [google-research/harness2](https://github.com/google-research/harness2) — ⭐ 31,170（今日 +352）

> （暂无介绍）


`Python` · Fork 3,093

### 4. [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) — ⭐ 13,091（今日 +188）

> claude-red is a curated library of offensive secur

claude-red is a curated library of offensive security skills designed for the Claude skills system. Each skill is a structured SKILL.md file that primes Claude with expert-level methodology for a specific attack surface — from SQLi to shellcode, EDR evasion to exploit development.


`Python` · Fork 1,852

### 5. [openhackai/OpenHack](https://github.com/openhackai/OpenHack) — ⭐ 3,190（今日 +511）

> The #1 Open Source Pentest Harness

The #1 Open Source Pentest Harness


`TypeScript` · Fork 566 · 🔗 [官网](https://openhack.com)

### 6. [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) — ⭐ 131,879（今日 +659）

> 完全本地运行的 ElevenLabs 开源替代品，可克隆音色、设计声音、配音和转写，覆盖 646 种语言

VoiceStudio 是一个完全运行在本地设备上的 AI 语音工作台，定位是 ElevenLabs 的开源替代方案。它把语音克隆、音色设计、视频配音、听写、转写和有声书旁白整合到一个应用里：音频素材不必上传云端，也不按字符计费，隐私和成本都掌握在自己手里。它支持 646 种语言，能在笔记本、台式机、服务器、手机和平板上运行，既有可直接下载的安装包，也能从源码自行构建；此外还提供 Pro 版和云端版。

- ✨ 语音克隆：用少量声音样本复刻音色，生成自然的旁白和对白
- ✨ 音色设计（Voice Design）：不依赖现成样本，直接描述并生成全新音色
- ✨ 视频配音：为视频生成或替换多语言配音
- ✨ 听写与转写：语音实时转成文字，或把录音整理成可编辑文稿
- ✨ 有声书制作：对长文本分章朗读并生成旁白
- ✨ 646 种语言覆盖，同一套工作流可在电脑、服务器、手机和平板上跑，并内置模型管理
- 👥 适合谁：内容创作者、播客与有声书制作者，以及看重隐私和离线部署的开发者与团队

`Python` · Fork 14,840 · 🔗 [官网](https://voicestudio.sh)

### 7. [affaan-m/ECC](https://github.com/affaan-m/ECC) — ⭐ 325,856（今日 +630）

> 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。

ECC 是一套面向 AI 编码代理的 harness 优化系统。它要解决的是：代理虽然能用，但每次都得重写提示、丢掉上下文、缺少安全边界。ECC 把技能（Skills）、直觉（Instincts）、记忆（Memory）、安全（Security）和“先调研后开发”的流程做成一层可安装的能力，并同时适配 Claude Code、Codex、Opencode、Cursor 等多种 harness。用法很轻：在 Claude Code 里跑引导式安装，或用原生插件命令装同一个 ecc@ecc 插件（两者别叠加）；另外还有 npm 包 ecc-universal、ecc-agentshield 和面向私有仓库的 GitHub App。项目为 MIT 许可，仓库本身永久免费。

- ✨ Skills 技能层：把常用工作流封装成代理可直接调用的技能，不用每次从零写提示
- ✨ Instincts 直觉机制：让代理在合适场景自动触发既定行为，减少人工干预
- ✨ Memory 记忆能力：在会话之间保留项目上下文，避免反复交代背景
- ✨ Security 安全防护：通过 ecc-agentshield 为代理行为加一层安全检查
- ✨ Research-first 开发流程：强调先调研、再动手的代理工作方式
- ✨ 跨 harness 适配：同一套能力覆盖 Claude Code、Codex、Opencode、Cursor 等，并支持插件、npm 包与 GitHub App 多种安装方式
- 👥 适合谁：使用 Claude Code、Cursor 等 AI 编码代理的个人开发者与团队。

`JavaScript` · Fork 47,628 · 🔗 [官网](https://ecc.tools)

### 8. [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) — ⭐ 67,587（今日 +337）

> 聚合 87 家免费 LLM 的额度，统一到一个 OpenAI 兼容 /v1 接口。

FreeLLMAPI 解决的是「免费额度很多，但用起来很麻烦」的问题：各家 AI 实验室每月送几百万 token，单独看都像玩具，87 家叠加起来约等于每月 101 亿 token 的可用推理能力，但要接 87 个 SDK、盯 87 份限流规则，在 87 个地方处理失败。它把这些免费层连同你自定义的 OpenAI 兼容 chat / embedding / image / audio 端点，收拢到一个 /v1 接口后面。任何 OpenAI 客户端只要把 base URL 指向它就能用：路由器为每次请求挑当前最合适的模型，某个 provider 被限流就自动切到下一个，并按每个 key 记录用量，确保不越过任何一家免费层的上限。API key 加密存储。支持 macOS / Windows 桌面端、Docker 自托管和移动端，模型目录通过签名 feed 自动更新，无需 git pull。

- ✨ 一个 OpenAI 兼容的 /v1 端点，聚合 87 家免费提供商、736 个模型家族 / 1,313 个免费端点
- ✨ 智能路由：按请求挑选当前最佳可用模型，而非固定绑定某一家
- ✨ 自动故障转移：某个 provider 触发限流或失败时，自动切换到下一个
- ✨ 按 key 追踪用量，让你始终卡在各家免费层的配额之内
- ✨ 所有 provider 密钥加密存储
- ✨ 除内置免费层外，还能接入任意自定义的 OpenAI 兼容 chat、embedding、image、audio 端点
- 👥 适合谁：想低成本做实验、跑原型或个人项目的开发者，以及习惯用 OpenAI 兼容客户端和编码 agent 的人。

`TypeScript` · Fork 10,271 · 🔗 [官网](https://freellmapi.co)

### 9. [jesdga95/basalt](https://github.com/jesdga95/basalt) — ⭐ 8,941（今日 +308）

> 为 NVIDIA Blackwell 优化的本地 LLM 推理引擎，能把 MoE 专家权重卸载到内存

Basalt 是一个跑在自己机器上的大模型推理引擎，专为 NVIDIA Blackwell（sm_120）显卡调优。它解决的核心问题是：MoE 模型太大，显存装不下所有专家权重。Basalt 把放不进 VRAM 的专家留在系统内存里，显存够的话还能跨多张卡做 peer 模式。它支持 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Gemma 4、GLM-5.3-Flash 等十余款模型，服务端直接说 OpenAI 和 Anthropic 的 API，自带流式输出的 Web UI。用起来是先按 -DBASALT_MODELS 编译出需要的模型，从 Hugging Face 下载 .basalt 权重包，写一份 basalt_config.json 指定模型路径、GPU 编号和 kv 精度，然后 bin/basalt serve 起服务。

- ✨ MoE 专家卸载：把 VRAM 装不下的专家权重放到系统内存，可配置多 GPU peer 模式
- ✨ 一份代码覆盖十余款模型：Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Gemma 4、GLM-5.3-Flash 等
- ✨ 服务端兼容 OpenAI 与 Anthropic API，自带 Web 前端，回复流式输出
- ✨ 长上下文：多数模型 262K 到 1M，Qwen3.8-Flash-Next 可借 YaRN 再拉长，KV cache 支持 int8
- ✨ 内置各模型的 drafter（MTP、DFlash 2、DSpark、DFly2 等）做投机解码加速
- ✨ 多平台支持：Linux x86-64、Windows x64、DGX Spark / GB10 的 Arm64，以及 RTX Spark 笔记本（Windows on Arm）
- 👥 适合谁：手里有 Blackwell 显卡或 DGX Spark、想在本地跑大 MoE 模型的开发者与研究者

`C++` · Fork 1,502 · 🔗 [官网](https://basaltllm.com)

### 10. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) — ⭐ 6,495（今日 +277）

> Reverse engineer any website into a typed API clie

Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.


`Python` · Fork 668 · 🔗 [官网](https://reverseapi.dev)


## 🚀 Show HN 今日新品

[I'm 80 and built a wisdom playground with AI](https://news.ycombinator.com/item?id=50927560) · ⬆️ 510 · 💬 155

> 80岁老人用AI打造 Wisdom Playground 智慧乐园，Hacker News 获226分。

[A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) · ⬆️ 452 · 💬 195

> A web browser for going down rabbit holes

[Tiny Camera with Lidar and SLAM for drones and robots](https://news.ycombinator.com/item?id=50939404) · ⬆️ 220 · 💬 68

> Tiny Camera with Lidar and SLAM for drones and robots


## 🧡 Product Hunt 今日榜

[Tarry](https://www.producthunt.com/products/tarry) · Product Hunt

> A personal assistant that runs the AI on your own PC

[ZizkaDB](https://www.producthunt.com/products/zizka-ai) · Product Hunt

> Open-source compliance database for AI agents

[Fish Audio Realtime1-Mini](https://www.producthunt.com/products/fish-speech) · Product Hunt

> Open-weight full-duplex voice agent with 77 ms latency

[Awake](https://www.producthunt.com/products/awake-6) · Product Hunt

> Keep your Mac awake when you need it

[Aureum](https://www.producthunt.com/products/aureum-3) · Product Hunt

> Talk to satellites. Track what’s really happening on Earth.


## 🇨🇳 中文独立开发 · V2EX 分享创造

[别手敲命令了，查库和连服务器全交给 AI 就行——前提是别把密码和 SSH 私钥喂给它（开源了 Veilway）](https://www.v2ex.com/t/1266285) · 💬 2 回复

> 别手敲命令了，查库和连服务器全交给 AI 就行——前提是别把密码和 SSH 私钥喂给它（开源了 Veilway）

[\[送季度订阅\]独立开发快一年了，用户还不到 10 个，分享下我的 iOS 饮酒手账「微醺坊 - We Drink Fun」](https://www.v2ex.com/t/1266284) · 💬 1 回复

> [送季度订阅]独立开发快一年了，用户还不到 10 个，分享下我的 iOS 饮酒手账「微醺坊 - We Drink Fun…

[做个免费短链接，支持批量导入旧链接保留原短码 外贸必备](https://www.v2ex.com/t/1266276) · 💬 0 回复

> 做个免费短链接，支持批量导入旧链接保留原短码 外贸必备

[做了一套纯浏览器本地跑的媒体工具：除了 WebCodecs 音视频处理，把 Whisper 字幕、10MB 语音降噪、全分辨率抠图和离线 TTS 也塞进前端了](https://www.v2ex.com/t/1266275) · 💬 2 回复

> 做了一套纯浏览器本地跑的媒体工具：除了 WebCodecs 音视频处理，把 Whisper 字幕、10MB 语音降噪、全…

[SpecFlow-给公司用的需求管理到开发测试管理一条线的协作平台，平台管数据，端侧跑任务。](https://www.v2ex.com/t/1266273) · 💬 0 回复

> SpecFlow-给公司用的需求管理到开发测试管理一条线的协作平台，平台管数据，端侧跑任务。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | 一个开放、轻量、基于事件的协议，标准化 AI Agent 与前端应用的连接方式。 | `TypeScript` | 23,488 | +57 |
| 2 | [1jehuang/jcode](https://github.com/1jehuang/jcode) | High performance coding agent harness written… | `Rust` | 23,176 | +180 |
| 3 | [google-research/harness2](https://github.com/google-research/harness2) | （暂无介绍） | `Python` | 31,170 | +352 |
| 4 | [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) | claude-red is a curated library of offensive … | `Python` | 13,091 | +188 |
| 5 | [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | The #1 Open Source Pentest Harness | `TypeScript` | 3,190 | +511 |
| 6 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 完全本地运行的 ElevenLabs 开源替代品，可克隆音色、设计声音、配音和转写，覆盖 … | `Python` | 131,879 | +659 |
| 7 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。 | `JavaScript` | 325,856 | +630 |
| 8 | [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | 聚合 87 家免费 LLM 的额度，统一到一个 OpenAI 兼容 /v1 接口。 | `TypeScript` | 67,587 | +337 |
| 9 | [jesdga95/basalt](https://github.com/jesdga95/basalt) | 为 NVIDIA Blackwell 优化的本地 LLM 推理引擎，能把 MoE 专家权重… | `C++` | 8,941 | +308 |
| 10 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse engineer any website into a typed API… | `Python` | 6,495 | +277 |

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
