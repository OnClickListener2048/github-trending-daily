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

# 🔥 GitHub 每日 Trending · 2026-12-06

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [jundot/omlx](https://github.com/jundot/omlx) — ⭐ 24,563（今日 +81）

> 面向 Apple Silicon 的本地 LLM 推理服务，可从 macOS 菜单栏直接管理。

oMLX 是一个跑在 Mac 上的本地大模型推理服务器。它把 KV 缓存分成内存热层和 SSD 冷层，即使对话中途上下文发生变化，历史上下文依然保持缓存并可跨请求复用，让本地模型真正能支撑 Claude Code 这类工具做实际编码工作。你可以在菜单栏里常驻常用小模型、按需自动换入大模型、设置上下文上限；也可以直接用 omlx CLI 或 Homebrew 后台服务运行，对外提供 OpenAI 兼容接口，任何兼容客户端都能接上。

- ✨ 连续批处理（continuous batching），支持多请求并发推理
- ✨ 分层 KV 缓存：内存热层 + SSD 冷层，上下文变化后历史内容仍可复用
- ✨ 菜单栏管理：常驻常模型、按需自动切换、设置上下文上限
- ✨ 自动发现模型目录中的 LLM、VLM、embedding 与 reranker 模型
- ✨ OpenAI 兼容 API（localhost:8000/v1），另带内置聊天界面 /admin/chat
- ✨ 多种安装形态：DMG 应用（内置自动更新与 omlx CLI shim）、Homebrew 后台服务、源码安装，可选 MCP 支持与原生自定义 kernel
- 👥 适合谁：在 Apple Silicon Mac 上做本地 LLM 开发、需要长期常驻推理服务的开发者。

`Python` · Fork 2,363 · 🔗 [官网](https://omlx.ai)

### 2. [unslothai/unsloth](https://github.com/unslothai/unsloth) — ⭐ 81,350（今日 +181）

> 一站式本地桌面应用，跑模型也能训模型，从推理到微调全包了

Unsloth 是一个本地桌面应用，把「跑模型」和「训模型」这两件事塞进同一个界面。以前想在自己电脑上试 Qwen4、DeepSeek-V4、Gemma 4 这类新模型，或者拿自己的数据微调一个 LoRA，得装一堆依赖、写脚本、和显存较劲；现在下载安装包点开就能用。它对硬件相当宽容：Windows、macOS、Linux 都支持，NVIDIA、AMD、Intel 显卡、CPU、Vulkan 后端乃至多卡环境都能跑。训练侧宣称比常规方案快 2 倍、省 70% 显存且不掉精度，覆盖 LoRA、QLoRA、全量微调、RL/GRPO/DPO 等玩法，训完可直接导出 GGUF、NVFP4、FP8 等格式部署。装完还能把本地模型接进 Claude Code、Codex 和 MCP，或者通过 OpenAI 兼容 API 对外服务。

- ✨ 图形界面下运行与训练 LLM、扩散、TTS、embedding、语音等多种模型，支持 GGUF、MLX、NVFP4、FP8 格式
- ✨ 微调提速 2 倍、显存省 70% 且不掉精度，涵盖 LoRA、QLoRA、全量微调、预训练、RL、GRPO、DPO
- ✨ 把本地模型接入 Claude Code、Codex、MCP，支持工具调用与代码执行，还能操作桌面和浏览器、填表单、读 PDF
- ✨ 内置私有无限的联网搜索、深度研究与 RAG，并用滚动上下文窗口做自动压缩
- ✨ 一键导出 GGUF、NVFP4、FP8 等格式部署，也能用 OpenAI 兼容 API 对外提供模型服务
- ✨ 通过局域网或 Cloudflare 加密 HTTPS 远程访问本地模型，并可为模型执行的命令设置沙箱限制文件访问
- 👥 适合谁：想在自己电脑上低成本跑模型、做微调的开发者，以及需要数据不出本地的团队

`Python` · Fork 7,683 · 🔗 [官网](https://unsloth.ai)

### 3. [Niko1221/Strata](https://github.com/Niko1221/Strata) — ⭐ 52,350（今日 +804）

> 开源本地大模型运行引擎，一键安装即可在普通电脑上离线聊天、写代码、处理图片。

Strata 是一个免费开源的本地 AI 推理引擎与桌面应用，目标很直接：不用云账号、不用联网、不买新硬件，就在自己电脑上跑起大模型。它提供 Windows、Linux、macOS 三端安装包，装好后选一个模型就能开始聊天，首次启动会自动下载匹配你显卡的推理引擎。硬件覆盖 Intel、AMD、Nvidia 和 Apple 芯片，官方还针对不同显存准备了 Compact、Balanced、Ultra 等多档模型包，小到 6 GiB 显卡或 16 GiB 内存的 Mac 也能起步。除此之外还有终端版本，方便接入自己喜欢的编码工具。

- ✨ 跨平台一键安装：Windows、Linux、Mac 各有独立安装包，首次启动自动匹配显卡下载引擎
- ✨ 全硬件支持：Intel、AMD、Nvidia 显卡与 Apple 芯片都能跑，不绑定单一厂商
- ✨ 分档模型包：按显存和内存划分 Compact / Balanced / Ultra / SQ 系列，最低 6 GiB 显存或 4 GiB 显卡即可起步
- ✨ 官方预打包模型：Qwen4-35B-A3B、Qwen3.8-Flash-Next、腾讯 Hy4-Flash、Inkling 2 Mini 等，托管在 Hugging Face 直接取用
- ✨ 一体化桌面体验：聊天、文件与代码实时预览同窗口并列显示，支持本地图像处理
- ✨ 终端版本与工具接入：偏好命令行的用户可用 strata 命令，接入自选的编码工具
- 👥 适合谁：想在本地私密运行大模型的开发者、程序员和注重数据隐私的普通用户。

`C++` · Fork 6,062

### 4. [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) — ⭐ 137,758（今日 +173）

> 纯 C/C++ 实现的 LLM 与 VLM 推理引擎，无需额外依赖即可在多种硬件上本地运行大模型

llama.cpp 的目标是让你以最小的配置成本，在从笔记本到服务器的各类硬件上运行大语言模型和视觉语言模型，并获得业界一流的性能。它用纯 C/C++ 实现，不依赖任何第三方库；支持 1.5 到 8 位整数量化，可显著降低内存占用并加速推理；还支持 CPU+GPU 混合推理，即使模型体积超过显存总量，也能把一部分计算放到 GPU 上加速。使用起来很简单：安装后，用 `llama cli -hf <模型仓库>` 即可直接从 Hugging Face 拉取并对话，或用 `llama serve` 启动一个兼容 OpenAI 接口的 API 服务（自带 Web UI）。

- ✨ 纯 C/C++ 实现，无第三方依赖，编译后即可离线运行
- ✨ 支持 1.5/2/3/4/5/6/8 位整数量化，大幅降低内存占用并提升推理速度
- ✨ 针对 Apple Silicon 深度优化（ARM NEON、Accelerate、Metal），并对 x86 提供 AVX/AVX2/AVX512/AMX 支持
- ✨ 后端覆盖极广：CUDA、HIP（AMD）、MUSA（摩尔线程）、Vulkan、SYCL、CANN（昇腾）、OpenCL、WebGPU、Hexagon 等
- ✨ CPU+GPU 混合推理，可运行超出总显存容量的大模型
- ✨ 内置 llama-server，提供 OpenAI 兼容的 REST API 与自带 Web UI，并支持 VLM 多模态会话
- 👥 适合谁：希望在本地或自有服务器上低成本部署大模型、又不想被复杂框架和 Python 依赖困扰的开发者与研究者

`C++` · Fork 26,695 · 🔗 [官网](https://llama.app)

### 5. [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) — ⭐ 77,528（今日 +397）

> 本地代理把 12 种编码 agent 接到 61 家模型供应商，每月可用 13 亿+ 免费 token

Free Claude Code（FCC）是一个独立开源项目：它在本地启动一个代理，把 Claude Code、Codex、Pi、OpenCode、Cline、Aider 等 12 种编码 agent，连接到包括免费、付费、订阅和本地模型在内的 61 家供应商，官方称每月可用 13 亿以上免费 token。安装脚本一条命令完成，启动后在 Admin UI 里添加 API key、从下拉框选模型、点 Apply，就能继续用你熟悉的终端、IDE 或桌面客户端写代码，无需改动原有工作流。

- ✨ 12 种 harness 与 61 家供应商可自由组合，在 Claude Code 里还能把 Fable、Opus、Sonnet、Haiku 分别路由到不同模型
- ✨ 保留原生的流式输出、工具调用和交错思考，路由后不牺牲使用体验
- ✨ 终端、桌面应用（Codex App、Claude Desktop、DeepSeek Desktop）、VS Code 与 JetBrains 插件、Discord 与 Telegram 手机端，以及浏览器原生 Code 会话皆可接入
- ✨ Discord 与 Telegram 支持语音消息，可选本地 Whisper 或 NVIDIA NIM 转写
- ✨ 借助 RTK 与 Headroom 最高降低 90% token 消耗
- ✨ 面向供应商故障的可靠性设计：自动重试、可配置限流与并发、模型与供应商自动降级、多 API key 自动切换
- 👥 适合谁：想低成本用编码 agent 的个人开发者，以及需要多模型冗余、手机或浏览器远程接入的团队

`Python` · Fork 12,114

### 6. [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) — ⭐ 2,450（今日 +14）

> 把 Figma 设计文件接入 AI 编码工作流的 MCP 服务配置指南。

这个仓库是 Figma 官方 MCP Server 的使用指南。它把 Figma 设计文件里的 frame、组件、变量和布局信息，直接提供给 Cursor、VS Code、Claude Code 里的 AI 编码代理，让生成的代码贴合你的设计系统与真实组件库。README 给出了各客户端的接入步骤、插件安装方式、速率限制说明，照做即可跑通。

- ✨ 写回画布（仅远程服务器）：让 agent 直接在 Figma 文件里创建和修改 frame、组件、变量与 auto layout，以你的设计系统为唯一依据
- ✨ 生成占位图：缺少可用素材时调用 generate_image 并提示消耗了 Figma AI 额度，额度不足时先询问再换其他图源
- ✨ 从选中的 frame 生成代码：选中一个 Figma 画框就能转成代码，适合产品团队搭新流程或迭代功能
- ✨ 提取设计上下文：把 variables、components 和布局数据拉进 IDE，服务设计系统与组件化开发
- ✨ Code Connect：复用代码库中的真实组件，让 AI 生成的代码与现有代码库保持一致
- ✨ 从网页生成 Figma 设计（灰度中）：让 AI 编码 agent 抓取、导入或转换网页为 Figma 设计
- 👥 适合谁：使用 Cursor、VS Code 或 Claude Code，希望生成代码贴合 Figma 设计系统的前端与产品团队。

`Python` · Fork 309 · 🔗 [官网](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Dev-Mode-MCP-Server)

### 7. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — ⭐ 135,182（今日 +1,600）

> 收录 134 份真实网站 DESIGN.md，让 AI 编码代理照着生成风格统一的 UI。

这是一个 DESIGN.md 合集：每份文件都是对某个知名网站或产品设计语言的纯文本解析，包含配色、字体、间距、组件规则等设计 token 与模式。它要解决的问题很具体——AI 编码代理写页面时经常“能跑但不好看、每次风格都不一样”。做法也简单：把对应的 DESIGN.md 复制到项目根目录，对代理说“照这个风格给我做一个页面”，任何支持读文件的 AI 编码代理（以及 Google Stitch）都能直接理解，无需 Figma 导出、JSON schema 或额外工具。README 用 AGENTS.md 管“怎么建”，DESIGN.md 管“长什么样”，二者分工清晰。

- ✨ 收录 134 份 DESIGN.md，覆盖 OpenAI、Anthropic、Claude、Gemini、Perplexity、Midjourney、v0、LangChain 等热门产品
- ✨ 每份文件包含真实设计分析：色彩与字体的具体取值、间距 token、组件形态与使用规则，而不是泛泛的风格描述
- ✨ 纯 Markdown 格式，复制到项目根目录即可生效，无需任何解析工具或配置
- ✨ 与 AGENTS.md 形成互补：一个定义工程规范，一个定义视觉语言
- ✨ 支持按需请求特定网站的 DESIGN.md，包括仅交付给请求者的私有版本
- ✨ 按 AI & LLM 平台等类别组织索引，每条附有一句话风格摘要，方便快速挑选
- 👥 适合谁：用 Cursor、Claude Code 等 AI 代理写前端的前端与全栈开发者、独立 hacker，以及需要快速对齐视觉风格的 vibe coding 玩家。

Fork 14,850 · 🔗 [官网](https://getdesign.md/design-md-pro)

### 8. [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) — ⭐ 3,352（今日 +167）

> MIT 许可、可自托管的 WhatsApp 官方 API CRM 模板，Fork 即可自建

wacrm 是一个 MIT 许可的开源 WhatsApp CRM 模板，运行在官方 WhatsApp Business API 上。它本身就是要交付的产品：Fork 到自己的 GitHub，填好 Supabase 和 Meta 凭据，执行一条 npm run dev 就能跑起来，代码、数据库、域名和数据全归自己。它解决的是 Kommo、Trengo 这类托管型 WhatsApp CRM 按席位订阅收费、数据存放在厂商云上的问题——团队共用一个号码收消息、管理联系人、跑销售漏斗、发模板群发、搭无代码自动化，还能接自己的 OpenAI 或 Anthropic Key 做 AI 回复。技术栈（Next.js + Supabase + Tailwind）刻意选得保守，方便直接改代码定制。

- ✨ 共享收件箱：多个客服共用一个官方 WhatsApp 号码，支持会话分配、状态流转和内部备注
- ✨ 联系人管理：标签、自定义字段、CSV 导入和自动去重
- ✨ 销售漏斗：Kanban 看板管理商机，商机可直接关联到具体会话
- ✨ 群发广播：使用 Meta 审核通过的模板，支持送达与已读追踪、逐收件人变量替换
- ✨ 无代码自动化：由入站消息、新联系人、关键词或定时任务触发，可视化搭建条件分支、等待、打标签和 Webhook
- ✨ AI 回复助手：自带 OpenAI 或 Anthropic Key（加密存储），收件箱一键生成草稿；接入知识库后可基于自有内容做混合检索问答，还支持有次数上限的自动回复与人工接管
- 👥 适合谁：想自托管 WhatsApp 客服与销售系统的中小团队、独立开发者，以及在意数据主权和深度定制空间的公司

`TypeScript` · Fork 7,374 · 🔗 [官网](https://wacrm.tech)

### 9. [stablyai/orca](https://github.com/stablyai/orca) — ⭐ 158,857（今日 +1,858）

> Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Codex 等编码代理。

Orca 是一个 AI 编排器：把 Claude Code、Codex 等编码代理组织成一支“代理舰队”，每个代理跑在各自独立的 git worktree 里，互不干扰。它要解决的是代理能写代码、但没人管理它们的问题：任务怎么拆、多个代理怎么并行、结果怎么回收、人不在电脑前怎么办。你可以把大任务交给一个协调者代理，由它拆解并启动 worker 代理；同一段对话能在 Chat 界面和原生终端之间来回切换而不丢上下文；worktree 还能跑在 SSH 主机或云端 VM 上，合上笔记本代理照样干活。桌面端支持 macOS/Windows/Linux，另有 iOS 与 Android 移动端。

- ✨ Chat 与终端双形态：同一个代理会话可在 Chat UI 和原生 CLI 之间自由切换，上下文不丢失
- ✨ 代理编排：把大任务交给协调者代理，它自动拆分、在各自 workspace 启动 worker 代理并汇总结果
- ✨ 并行 worktree：任务快速拆进互相隔离的环境，多个代理同时推进互不踩脚
- ✨ 任意环境运行：配对 Remote Orca Server、在任意 SSH 主机上工作，或给单个 worktree 分配云 VM，笔记本休眠也不中断
- ✨ 移动端伴随：iOS/Android App 在代理需要你时推送通知，直接在聊天里回复，人不在工位也能推动任务（比如让它开 PR）
- ✨ 审查与 Git 集成：查看 diff、在具体改动行上留批注回传给代理，还能用 diff 起草 commit 与 PR，并把失败的检查或 PR 评论回抛给代理修
- 👥 适合谁：同时推进多个 AI 编码任务的独立开发者与小团队，尤其是重度使用 Claude Code、Codex 的人。

`TypeScript` · Fork 10,249 · 🔗 [官网](https://orca.dev)

### 10. [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) — ⭐ 123,679（今日 +756）

> 完全本地运行的 ElevenLabs 开源替代品，可克隆音色、设计声音、配音和转写，覆盖 646 种语言

VoiceStudio 是一个完全运行在本地设备上的 AI 语音工作台，定位是 ElevenLabs 的开源替代方案。它把语音克隆、音色设计、视频配音、听写、转写和有声书旁白整合到一个应用里：音频素材不必上传云端，也不按字符计费，隐私和成本都掌握在自己手里。它支持 646 种语言，能在笔记本、台式机、服务器、手机和平板上运行，既有可直接下载的安装包，也能从源码自行构建；此外还提供 Pro 版和云端版。

- ✨ 语音克隆：用少量声音样本复刻音色，生成自然的旁白和对白
- ✨ 音色设计（Voice Design）：不依赖现成样本，直接描述并生成全新音色
- ✨ 视频配音：为视频生成或替换多语言配音
- ✨ 听写与转写：语音实时转成文字，或把录音整理成可编辑文稿
- ✨ 有声书制作：对长文本分章朗读并生成旁白
- ✨ 646 种语言覆盖，同一套工作流可在电脑、服务器、手机和平板上跑，并内置模型管理
- 👥 适合谁：内容创作者、播客与有声书制作者，以及看重隐私和离线部署的开发者与团队

`Python` · Fork 13,865 · 🔗 [官网](https://voicestudio.sh)


## 🚀 Show HN 今日新品

[Device, a free open-source DAW for Mac, Windows and Linux](https://news.ycombinator.com/item?id=50704595) · ⬆️ 208 · 💬 100

> Device 是一款面向 Mac、Windows 和 Linux 的免费开源数字音频工作站（DAW）。


## 🧡 Product Hunt 今日榜

[Clipjack](https://www.producthunt.com/products/clipjack) · Product Hunt

> Clipjack 可将 GTA VI 直播内容自动剪辑成玩家愿意回看的精彩片段。

[Hannes Free Music Tools](https://www.producthunt.com/products/hannes-free-music-tools) · Product Hunt

> Hannes Free Music Tools 在 Product Hunt 发布，提供 8 款基于 Rust-WASM 的即时浏览器音乐工具。

[posy](https://www.producthunt.com/products/posy-3) · Product Hunt

> Product Hunt 新品 posy：说出你的感受，它便种出替你表达心意的花。

[Molmo 3](https://www.producthunt.com/products/allen-institute-of-artificial-intelligence) · Product Hunt

> Molmo 3 发布开源 4B/8B 视觉语言模型，支持 3D 定位。

[Marsell](https://www.producthunt.com/products/marsell) · Product Hunt

> Marsell 是一款让内容、营销和销售全自动运转的产品。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[用 deepseek 做了一个思维导图软件](https://www.v2ex.com/t/1262524) · 💬 0 回复

> 开发者用 deepseek 打造了一款思维导图软件，并在 V2EX 分享创造节点发帖介绍。

[\[开源分享\] Quiet v0.7.0 – 纯 .md 本地优先笔记（macOS + iOS），千条随笔满帧滚动、Cloudflare R2 免费加密同步](https://www.v2ex.com/t/1262518) · 💬 0 回复

> 开源笔记 Quiet v0.7.0 发布：纯 Markdown 本地优先，支持 macOS 和 iOS，千条笔记滚动流畅，并可通过 Cloudflare R2 免费加密同步。

[小翻译 Loose Translation v0.0.3 在 reddit 里玩的翻译游戏，每个帖子一句话，大家来写怎么翻](https://www.v2ex.com/t/1262516) · 💬 0 回复

> 小翻译 Loose Translation v0.0.3 在 reddit 里玩的翻译游戏，每个帖子一句话，大家来写怎么…

[指定关键字或正则过滤 V2EX 上不喜欢的帖子，比如重置、封号、降智这种](https://www.v2ex.com/t/1262513) · 💬 1 回复

> 开发者分享了一款工具，可按关键字或正则过滤 V2EX 上不喜欢的帖子，如重置、封号、降智等。

[做小游戏最怕的就是突然想到一个点子,然后咔咔就开始做](https://www.v2ex.com/t/1262510) · 💬 5 回复

> 一位独立开发者分享感悟：做小游戏最怕突然想到点子就立刻动手，应先想清楚再行动。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [jundot/omlx](https://github.com/jundot/omlx) | 面向 Apple Silicon 的本地 LLM 推理服务，可从 macOS 菜单栏直接管… | `Python` | 24,563 | +81 |
| 2 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | 一站式本地桌面应用，跑模型也能训模型，从推理到微调全包了 | `Python` | 81,350 | +181 |
| 3 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | 开源本地大模型运行引擎，一键安装即可在普通电脑上离线聊天、写代码、处理图片。 | `C++` | 52,350 | +804 |
| 4 | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 纯 C/C++ 实现的 LLM 与 VLM 推理引擎，无需额外依赖即可在多种硬件上本地运行… | `C++` | 137,758 | +173 |
| 5 | [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | 本地代理把 12 种编码 agent 接到 61 家模型供应商，每月可用 13 亿+ 免费… | `Python` | 77,528 | +397 |
| 6 | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | 把 Figma 设计文件接入 AI 编码工作流的 MCP 服务配置指南。 | `Python` | 2,450 | +14 |
| 7 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 收录 134 份真实网站 DESIGN.md，让 AI 编码代理照着生成风格统一的 UI。 | — | 135,182 | +1,600 |
| 8 | [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | MIT 许可、可自托管的 WhatsApp 官方 API CRM 模板，Fork 即可自建 | `TypeScript` | 3,352 | +167 |
| 9 | [stablyai/orca](https://github.com/stablyai/orca) | Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Code… | `TypeScript` | 158,857 | +1,858 |
| 10 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 完全本地运行的 ElevenLabs 开源替代品，可克隆音色、设计声音、配音和转写，覆盖 … | `Python` | 123,679 | +756 |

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
