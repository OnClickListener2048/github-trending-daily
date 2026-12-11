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

# 🔥 GitHub 每日 Trending · 2026-12-11

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — ⭐ 84,693（今日 +453）

> 把编码 Agent 变成安全审计员的多阶段审计技能，输出可机器校验的漏洞结论

这是一个装进编码 Agent 的安全审计技能：让 Agent 依次执行侦察、按覆盖清单狩猎、候选验证、结构化输出、独立复核、中立报告六个阶段，解决人工审计容易漏掉攻击面、结论不可复现的问题。用 npx skills add 安装后，直接对 Agent 说"security audit this codebase"即可触发，审计产物写入 findings.json 与 REPORT.md。它是 Cloudflare 漏洞挖掘 harness 的单仓库起点。

- ✨ 六阶段编排：侦察产出 architecture.md 与覆盖账本，再依次狩猎、验证、输出、复核、报告
- ✨ 覆盖账本 coverage-ledger.json 驱动狩猎，并用覆盖批评者找出未审区域，避免漏审
- ✨ 每个候选漏洞交给全新的验证 Agent 尝试证伪，结论分为 confirmed、needs_validation、rejected 三态
- ✨ findings.json 对照 report-schema.json 校验，附带零依赖校验脚本 validate-findings.cjs 与 validate-coverage-ledger.cjs
- ✨ Phase 5 独立记录复核，被替换的结论必须再经一名独立验证者确认
- ✨ 十余份攻击类提示词库，覆盖内存安全与二进制、LLM 提示注入、Web 协议与认证、客户端、供应链、云与部署、RPC 消息、资源耗尽、数据隔离、桌面移动端本地 IPC
- 👥 适合谁：已有支持工具调用与并行子 Agent 的编码 Agent、想对代码库做系统化安全审计的开发者与安全团队

`JavaScript` · Fork 5,827

### 2. [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) — ⭐ 23,374（今日 +175）

> 数字生命卡兹克开源的7个AI Skills合集，遵循Agent Skills标准，40+ Agent可用

这是博主卡兹克把自己每天在用的一套AI Skill开源出来的合集——每个Skill都是Agent能直接加载的结构化指令集，遵循agentskills.io开放标准，Claude Code、Codex、Cursor、Kimi Code等40多个Agent都能装。7个Skill分别解决多模型协作、目标定义、磁盘清理、AI资讯获取、项目文档对齐、深度调研、公众号长文写作这些具体场景，都是作者在自己项目里跑通、确认省事之后才搬出来的。安装很简单，在支持Skills的工具里说一句“帮我安装这个skill”加上目录地址，Agent会自己clone到正确位置；也可以当成一个插件整体安装并跟随版本更新。

- ✨ agent-cast：让当前AI助手随时叫电脑上装的其他AI（内置15个工具自动识别）一起独立出方案、挑毛病、分活干、审改动
- ✨ leader：把一句模糊想法逼问成一份带七问心法（目的、完成态、证据、反作弊、地界、取舍、未知）的目标任务书，交给/goal跑几小时
- ✨ storage-analyzer：一句话扫描Mac/Windows/Linux整机磁盘，三色分级给清理决策，在网页上一键移废纸篓
- ✨ aihot：让Agent一句话拿到aihot.news每天的AI HOT日报和全部AI动态，无需API Key
- ✨ neat-freak：干完活跑一下/neat，自动对齐项目文档、CLAUDE.md和Agent记忆，并审计规则有没有被执行
- ✨ hv-analysis：丢给它一个产品/公司/概念，产出万字PDF研究报告；khazix-writer则用卡兹克本人的口吻和节奏写公众号长文
- 👥 适合谁：日常用Claude Code、Codex等Agent写代码、做调研、写内容的开发者与内容创作者

`Python` · Fork 2,459

### 3. [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) — ⭐ 9,973（今日 +24）

> 能在自己电脑上、甚至完全离线运行的 Python AI Agent 框架，MIT 开源。

PraisonAI 是一个 Python 智能体框架，解决的核心问题是：很多团队（银行、保险、医院等强监管行业）不能把数据和提示词发到外部云模型上。它让你用同一套 Agent 代码，既接 OpenAI 等云端模型，也接本机 Ollama、vLLM、LM Studio 上的开源模型，配好模型名和 base_url 即可，无需 API Key，断网也能跑。它不是单一库而是一组包：praisonaiagents 是轻量核心（Agent、团队、工作流、记忆、工具），另有 Bot（把 agent 部署到 Telegram、Discord、Slack、WhatsApp）、Code（终端里读写代码的 agent）、MCP（在 Cursor、Claude Desktop 中调用你的工具）、Train（用自有 GPU 微调模型）。三行代码即可起步。

- ✨ Agent 核心：pip install praisonaiagents，三行代码创建 Agent 并 start() 执行任务，支持团队协作、工作流、记忆和工具
- ✨ 完全离线运行：model="ollama/llama3.2" 走本机 Ollama，无 API Key、无网络；也支持 vLLM 的 hosted_vllm/ 与 lm_studio/，可指定 base_url 连局域网机器
- ✨ Bot：把 agent 接到 Telegram、Discord、Slack、WhatsApp 上 7×24 小时常驻，一条 praisonai-bot onboard 完成配置
- ✨ Code：装在终端的编程 agent，可直接读取并修改你的代码库
- ✨ MCP：praisonai-mcp connect cursor，把自家 agent 和工具注册进 Cursor、Claude Desktop 等 MCP 客户端
- ✨ Train：在自己的 GPU 上微调开源模型，并基于历史运行记录训练 agent
- 👥 适合谁：强监管行业的团队（银行、保险、医院），以及想把 AI 跑在自己电脑上、不愿数据出本机的开发者。

`Python` · Fork 1,723 · 🔗 [官网](https://praison.ai)

### 4. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — ⭐ 209,019（今日 +645）

> 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。

Ponytail 是一个给 AI 编程 Agent 使用的技能包（skill），相当于把团队里那位扎马尾、话不多、五十行变一行的老工程师装进你的 Agent。它要解决的是 AI 编码助手常见的过度工程：为了一个日期选择器手搓 335 行日历，或者随手引入新依赖。Ponytail 让 Agent 先看仓库里已有什么、平台已自带什么，只写任务真正需要的那部分。它的原则不是“最少 token”，而是绝不砍掉校验、错误处理、安全与可访问性——代码小是因为必要，不是因为高尔夫式删减。README 给出的对照基准显示：代码量 -53%、耗时 -41%、成本 -26%、token -45%，同时 98% 的风险逻辑带测试（不用时为 68%），还附有 20 个 Agent 的兼容说明。

- ✨ 懒人式复用优先：先检查仓库现有组件和浏览器原生能力，10 行替代手搓的 335 行日期选择器
- ✨ 克制引入依赖：不为一件事装一个库，能拼装现有能力就不新增包
- ✨ 不牺牲正确性：校验、错误处理、安全、可访问性一律保留，只删冗余
- ✨ 自带测试倾向：基准中 98% 的风险逻辑附带测试，Agent 自写测试能拦住 66% 的注入 bug（对照组 46%）
- ✨ 可量化的收益：官方基准 39 个任务（含真实 FastAPI + React 仓库），代码 -53%、时间 -41%、成本 -26%、token -45%
- ✨ 安全任务全通过：SQL 注入、路径穿越、伪造 token、限流、畸形 CSV、缓存 6 类场景 30 次运行全数通过
- 👥 适合谁：日常用 AI Agent 写业务代码、受够了过度工程和多余依赖的开发者与团队。

`JavaScript` · Fork 12,171 · 🔗 [官网](https://ponytail.dev)

### 5. [weave-os/router](https://github.com/weave-os/router) — ⭐ 5,901（今日 +65）

> 把每个请求路由到合适模型的代理，兼容 Anthropic、OpenAI、Gemini 三家接口

Weave Router 是一个模型路由代理：客户端把请求打到它的端点，它按请求内容从已启用的模型里挑一个再转发给上游厂商。它兼容 Anthropic、OpenAI、Gemini 的接口，支持流式输出、工具调用和图片输入，所以既能接 Claude Code、Codex、Copilot、Cursor 这类编码工具，也能接你自己的应用。托管版跑一条 npx 命令就能完成配置，也可以用 Docker 自托管，官方称每次路由判定在 50ms 以内。

- ✨ 按请求挑模型：用 HMM 分类器策略在每个请求上判定路由分组，官方说法是判定耗时低于 50ms，业务代码不用改就能换模型
- ✨ 一条命令接入编码工具：npx @weave-os/router 支持 --claude / --codex / --copilot / --opencode / --pi，自动改写工具配置，还能用 on/off/--uninstall 随时切回原厂商
- ✨ 同时兼容三家协议：暴露 /v1/messages、/v1/chat/completions、/v1beta/models 和 /v1/route，支持流式、工具调用、视觉输入
- ✨ 托管与自托管双模式：托管版发 rk_ 路由密钥；自托管用 Docker 加 Postgres 起全套，make full-setup 会自动建库、生成密钥并引导配置 Claude Code，仪表盘在 /ui
- ✨ 密钥隔离与 BYOK：厂商密钥留在 .env.local 或以加密形式存进 Postgres，客户端只用 rk_ 路由密钥认证；不设管理员密码时仍可推理，只是后台管理被关掉
- ✨ 可观测与第三方接入：支持 OpenTelemetry 追踪；FreeHand 走 openai-responses provider 接入，Cursor 则用 Override OpenAI Base URL 加自定义模型名 weave-auto
- 👥 适合谁：用 Claude Code、Codex、Cursor 等工具的开发者，以及要给自研 Agent 做多模型路由和降本的团队

`Go` · Fork 301 · 🔗 [官网](https://weaveos.com/products/router)

### 6. [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) — ⭐ 2,055（今日 +12）

> 《流放之路2》离线BD规划器，算清DPS、防御与天赋树的社区工具。

Path of Building 2 Community 是《流放之路2》的离线角色构建（BD）规划器，用于在游戏外提前设计、验证和优化角色。它把天赋树、技能宝石、装备放进同一个模型里，实时计算伤害与生存能力。使用时可直接粘贴游戏内复制的装备文本，导入官网或 PoEPlanner 的天赋链接，也可以从已有角色导入整套配置；随后在侧边栏查看属性概览，或进入详细计算页看每一项数值的来源。想分享给别人时，生成一个分享码即可。支持哪些词缀会以蓝色标注，未支持的显示为红色，方便判断计算结果的可信范围。

- ✨ 完整的攻防计算：技能DPS、持续伤害、生命/魔力/护盾、光环增益、诅咒、怪物抗性、魔力保留，并提供详细计算明细
- ✨ 天赋树规划器：支持珠宝（含范围转换与永恒珠宝）、按住 Shift 悬停路径后一键分配整段节点，并实时显示每个节点对角色数值的影响
- ✨ 技能规划：任意数量的主技能与辅助技能，辅助类光环/诅咒/增益可开关，自动套用装备上的插槽宝石与装备授予的辅助宝石
- ✨ 装备规划：粘贴游戏内物品文本导入、自动为未腐化物品加品质、可搜索全部暗金（含联赛专属与旧版变体）并自选词缀数值
- ✨ 装备制作与稀有模板：从基础物品类型出发选前后缀、添加自定义/大师/精华词缀，或用稀有物品模板近似目标装备
- ✨ 导入与分享：从现有角色导入天赋/装备/技能，支持官网与 PoEPlanner 天赋链接（含 PoEURL 短链），生成分享码，内置自动更新
- 👥 适合谁：适合《流放之路2》玩家，尤其是想提前规划BD、比较装备提升、研究机制数值的开发者型玩家。

`Lua` · Fork 587

### 7. [xtool-org/xtool](https://github.com/xtool-org/xtool) — ⭐ 17,268（今日 +531）

> 在 Linux、Windows、macOS 上用 SwiftPM 构建和部署 iOS 应用的开源 Xcode 替代品。

xtool 用开放标准复刻了 Xcode 的核心能力，让没有 Mac 的开发者也能开发 iOS 应用。它能把 SwiftPM 包直接构建成 iOS App，完成签名与安装，并以编程方式对接 Apple Developer Services。使用时先用 setup、auth、sdk 配置环境，再用 new 创建项目、dev 构建运行，通过 devices/install/launch 等子命令操作真机。除 CLI 外，还可把 XKit 或 XToolSupport 作为 SwiftPM 依赖引入自己的项目，复用其设备通信与开发者服务能力。

- ✨ 把 SwiftPM 包直接构建成 iOS 应用
- ✨ 对 iOS 应用进行签名并安装到设备
- ✨ 以编程方式对接 Apple Developer Services
- ✨ 跨平台运行：Linux、WSL/Windows、macOS
- ✨ 提供 new、dev、devices、install、launch、uninstall 等完整 CLI 子命令
- ✨ 可作为 Swift Package 引入（XKit、XToolSupport），在自己的 App 中复用其能力
- 👥 适合谁：需要在非 macOS 环境开发 iOS 应用，或想把 iOS 构建、签名、装包流程脚本化、自动化的开发者。

`Swift` · Fork 1,152 · 🔗 [官网](https://xtool.sh)

### 8. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — ⭐ 37,680（今日 +1,370）

> 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。

ARTEX 是一个自托管的 LLM 驱动渗透测试平台，它不只是给扫描器套一层聊天界面：规划器把目标拆成意图，worker 用真实工具执行，结果回写到资产图与探索图两张关联图谱中。所有发现都绑定抓取到的请求与响应作为证据，自主行动则受范围规则、审批门和预算约束。用 Docker Compose 三条命令即可启动，接入自己的 Anthropic/OpenAI 兼容端点或本地 Ollama。

- ✨ 闭环自主探索：目标分解、意图派发、worker 执行与结果回写形成循环，持续推进直到目标被证明，而不是停留在对话
- ✨ 双图谱审计轨迹：共享资产图记录目标上存在什么，每任务探索图记录尝试过什么、产出了什么、为什么，两者用锚点关联
- ✨ 带证据的发现：录制式 MITM 代理与浏览器扩展捕获真实流量，发现、证据引用和复测都绑定到具体的请求与响应
- ✨ 自主但有刹车：人工在环审批、argv 前缀规则、范围与拒绝门、token 和轮次预算、目标噪声治理，以及对工具输出的提示注入隔离
- ✨ 自托管且模型无关：单个 Go 二进制内嵌 Next.js 界面，配 PostgreSQL，可接自己的 Anthropic/OpenAI 兼容端点或本地 Ollama
- ✨ 多模型 worker 轮换：按 LLM 配置链顺序把 worker 意图轮流分配到不同 provider，支持并发执行、故障转移与排除已耗尽配置
- 👥 适合谁：安全团队、渗透测试人员与红队，以及希望把自动化渗透测试跑在自己基础设施上的开发者。

`Go` · Fork 13,620

### 9. [jesdga95/basalt](https://github.com/jesdga95/basalt) — ⭐ 5,976（今日 +557）

> 为 NVIDIA Blackwell 优化的本地 LLM 推理引擎，能把 MoE 专家权重卸载到内存

Basalt 是一个跑在自己机器上的大模型推理引擎，专为 NVIDIA Blackwell（sm_120）显卡调优。它解决的核心问题是：MoE 模型太大，显存装不下所有专家权重。Basalt 把放不进 VRAM 的专家留在系统内存里，显存够的话还能跨多张卡做 peer 模式。它支持 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Gemma 4、GLM-5.3-Flash 等十余款模型，服务端直接说 OpenAI 和 Anthropic 的 API，自带流式输出的 Web UI。用起来是先按 -DBASALT_MODELS 编译出需要的模型，从 Hugging Face 下载 .basalt 权重包，写一份 basalt_config.json 指定模型路径、GPU 编号和 kv 精度，然后 bin/basalt serve 起服务。

- ✨ MoE 专家卸载：把 VRAM 装不下的专家权重放到系统内存，可配置多 GPU peer 模式
- ✨ 一份代码覆盖十余款模型：Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Gemma 4、GLM-5.3-Flash 等
- ✨ 服务端兼容 OpenAI 与 Anthropic API，自带 Web 前端，回复流式输出
- ✨ 长上下文：多数模型 262K 到 1M，Qwen3.8-Flash-Next 可借 YaRN 再拉长，KV cache 支持 int8
- ✨ 内置各模型的 drafter（MTP、DFlash 2、DSpark、DFly2 等）做投机解码加速
- ✨ 多平台支持：Linux x86-64、Windows x64、DGX Spark / GB10 的 Arm64，以及 RTX Spark 笔记本（Windows on Arm）
- 👥 适合谁：手里有 Blackwell 显卡或 DGX Spark、想在本地跑大 MoE 模型的开发者与研究者

`C++` · Fork 1,087 · 🔗 [官网](https://basalt.jgulfo.com)

### 10. [usemoss/moss](https://github.com/usemoss/moss) — ⭐ 4,421（今日 +516）

> 面向实时与长时运行智能体的低延迟 LLM 推理网关，内置检索能力

Moss 是一个带检索能力的低延迟 LLM 推理服务，主要用来解决实时对话和长时间运行的智能体需要又快又稳地访问外部知识的问题。它提供 OpenAI 兼容的 /v1/responses 接口，让你既可以直接用 curl，也可以用 Python 和 Node SDK 调用；如果你已经在用 OpenAI SDK，只需要换掉 base URL 和密钥。调用时在 indexes 参数里指定 Moss 索引，网关会先检索该索引，再让模型作答，从而把回答限定在你的数据范围内。项目里的 examples/inference 目录提供可直接运行的 recipe，包括流式输出、检索问答和评测。

- ✨ OpenAI 兼容的 responses 接口，现有 OpenAI 客户端只需改 base URL 和密钥
- ✨ 内置检索：请求中通过 indexes 参数指定索引，网关会在模型作答前先搜索该索引
- ✨ 回答以检索到的数据为依据，并可限制只能依据提供的事实作答，缺少答案就明确表示不知道
- ✨ 提供官方 Python（pip install moss）和 Node（@moss-js/moss）SDK，支持流式输出
- ✨ 附有可运行的示例 recipe，含 quickstart、grounded-answer、eval 与 OpenAI 迁移示例
- ✨ moss/fastlane-1 模型在 CALLM 对话式 AI 基准上排名第一，中位首 token 延迟约 242ms
- 👥 适合谁：构建实时语音助手、客服机器人和长时间运行智能体的开发者

`Python` · Fork 1,667 · 🔗 [官网](https://moss.dev)


## 🚀 Show HN 今日新品

[Clx 0.6 – Lua native compiler passes Lua 5.5.1 test suite](https://news.ycombinator.com/item?id=50782864) · ⬆️ 99 · 💬 33

> Clx 0.6 发布：这款 Lua 原生编译器已通过 Lua 5.5.1 测试套件。


## 🧡 Product Hunt 今日榜

[Vibe Kids](https://www.producthunt.com/products/vibe-kids) · Product Hunt

> Vibe coding for kids: make games & teach AI, 5-12 year olds

[Texthyper](https://www.producthunt.com/products/texthyper) · Product Hunt

> Texthyper 是一款以高亮标注为核心的开源稍后阅读应用，现已发布。

[Claude Explore](https://www.producthunt.com/products/claude-explore) · Product Hunt

> Claude Explore 上线，支持发现、改编并分享人们用 Claude 创作的内容。

[Koyal TTS by Plivo](https://www.producthunt.com/products/plivo) · Product Hunt

> TTS for voice agents native in 14+ languages all <200ms

[Behavly](https://www.producthunt.com/products/behavly-2) · Product Hunt

> Behavly 是一款面向 SaaS 的智能体驱动分析与生命周期邮件工具。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[给之前做的「12 分钟说出 100 位名人」小游戏补了男性版和 500+ 答案复盘库，顺便聊聊实测里大家最容易卡壳的盲区](https://www.v2ex.com/t/1264019) · 💬 0 回复

> 独立开发者给「12 分钟说出 100 位名人」小游戏补男性版和 500+ 答案复盘库，并分享实测易卡壳盲区。

[MacBook Air 莫名掉电差点走售后，查出是通知中心小组件卡死——顺手写了个 2.6MB 的开源电池休眠诊断工具](https://www.v2ex.com/t/1264017) · 💬 0 回复

> V2EX 开发者因 MacBook Air 异常掉电，排查后发现是通知中心小组件卡死，随后写了一个 2.6MB 的开源电池休眠诊断工具。

[我也做了一个爆火的网站](https://www.v2ex.com/t/1264015) · 💬 0 回复

> 一位中文独立开发者在V2EX分享自己跟风做的一个爆火网站作品，但原帖没给出产品名和具体功能。

[邀请大家体验《回笺》App](https://www.v2ex.com/t/1264012) · 💬 0 回复

> 独立开发者在V2EX分享新作《回笺》App，邀请大家上手体验

[我做了一个可以手搓妹子的桌面端软件，轻松打造你的后宫](https://www.v2ex.com/t/1264010) · 💬 0 回复

> 我做了一个可以手搓妹子的桌面端软件，轻松打造你的后宫

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 把编码 Agent 变成安全审计员的多阶段审计技能，输出可机器校验的漏洞结论 | `JavaScript` | 84,693 | +453 |
| 2 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 数字生命卡兹克开源的7个AI Skills合集，遵循Agent Skills标准，40+ … | `Python` | 23,374 | +175 |
| 3 | [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) | 能在自己电脑上、甚至完全离线运行的 Python AI Agent 框架，MIT 开源。 | `Python` | 9,973 | +24 |
| 4 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 给 AI 编程助手加上“最懒资深开发”的思维，让它少写代码但不少写安全。 | `JavaScript` | 209,019 | +645 |
| 5 | [weave-os/router](https://github.com/weave-os/router) | 把每个请求路由到合适模型的代理，兼容 Anthropic、OpenAI、Gemini 三家… | `Go` | 5,901 | +65 |
| 6 | [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) | 《流放之路2》离线BD规划器，算清DPS、防御与天赋树的社区工具。 | `Lua` | 2,055 | +12 |
| 7 | [xtool-org/xtool](https://github.com/xtool-org/xtool) | 在 Linux、Windows、macOS 上用 SwiftPM 构建和部署 iOS 应用… | `Swift` | 17,268 | +531 |
| 8 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 自托管、模型无关的自主渗透测试平台，每个发现都带可验证证据。 | `Go` | 37,680 | +1,370 |
| 9 | [jesdga95/basalt](https://github.com/jesdga95/basalt) | 为 NVIDIA Blackwell 优化的本地 LLM 推理引擎，能把 MoE 专家权重… | `C++` | 5,976 | +557 |
| 10 | [usemoss/moss](https://github.com/usemoss/moss) | 面向实时与长时运行智能体的低延迟 LLM 推理网关，内置检索能力 | `Python` | 4,421 | +516 |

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
