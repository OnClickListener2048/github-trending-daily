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

# 🔥 GitHub 每日 Trending · 2026-12-29

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [Thysrael/Horizon](https://github.com/Thysrael/Horizon) — ⭐ 23,037（今日 +1,853）

> 用 AI 把散乱新闻源自动筛选并汇总成中英双语每日简报的自托管新闻雷达。

Horizon 是一个可以自己部署的 AI 新闻雷达。它先从你配置的多个新闻源抓取内容，再调用大模型完成筛选、归类和总结，最后每天生成一份中英文双语简报，让你只看真正值得看的部分。项目支持 Claude、GPT、Gemini、DeepSeek、豆包、MiniMax 等多种模型，你可以按成本和效果灵活切换；配合 GitHub Actions 的每日定时任务，也能做到无需手动操作、每天自动产出简报。

- ✨ 接入多个新闻源，持续抓取你关心的资讯（欢迎贡献新源）
- ✨ 用 AI 筛选、归类和总结新闻，过滤噪音只留重点
- ✨ 自动生成中英双语每日简报，中英文读者都能直接阅读
- ✨ 支持 Claude、GPT、Gemini、DeepSeek、豆包、MiniMax 等多种大模型，可自行切换
- ✨ 提供每日定时自动运行能力，挂上 GitHub Actions 即可每天自动更新
- ✨ 支持自托管部署，数据与信息源完全由自己掌控，并有在线文档与示例站点
- 👥 适合谁：想减少信息过载、希望每天用固定时间看完关键新闻的开发者与技术从业者。

`Python` · Fork 2,994 · 🔗 [官网](https://www.horizon1123.top)

### 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) — ⭐ 28,828（今日 +1,546）

> 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直接开打。

Decepticon 是一个开源的自主红队 Agent：它把攻击性安全作业从“跑个 nmap 再写份报告”推进到可持续编排的自动化流程。它要解决的核心问题是，红队工具链太零散、环境搭建太重、上下文中断后无法继续。安装只需执行一条 curl 脚本（Windows 用 PowerShell 或 WSL2），随后用 decepticon onboard 向导选好模型供应商、填入 API Key 与模型配置，就能进入终端 CLI 开始作业。默认启动会拉起核心管理平面，专家级工作负载（BloodHound CE、Sliver C2、REA/Ghidra 等）由编排器按需调起。CLI 里用 / 浏览命令、Tab 补全，支持 Red 与 Blue 模式切换、Plan 模式、会话保存与恢复；不想自建也可以用官方云端版。

- ✨ 一键安装与引导：curl 脚本安装，onboard 交互向导配置供应商、API Key 和模型档案，默认拉起核心管理平面后直接进入 CLI
- ✨ 按需编排专家工作负载：BloodHound CE、Sliver C2、REA/Ghidra 等专用环境不常驻，由编排器按需调起
- ✨ 交互式终端 CLI：斜杠命令浏览、Tab 补全、Ctrl+R 搜索输入历史、/model 与 /status 查看模型与会话连接
- ✨ Red/Blue 双模式：随时在攻击作业与 Blue 调查分析之间切换
- ✨ Plan 模式：先用 /plan 进入规划态，把思路理清再交给 Agent 执行
- ✨ 会话持久化：/sessions、/resume、/new 保留历史对话与终端滚动缓冲，中断后能接着干，且不会新建交战范围或改变目标授权
- 👥 适合谁：红队成员、渗透测试人员与安全研究员，以及需要在隔离环境中演练攻防的安全团队。

`Python` · Fork 5,069 · 🔗 [官网](https://decepticon.red)

### 3. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) — ⭐ 14,907（今日 +843）

> 把任意网站逆向成带类型定义的 API 客户端，支持人工浏览和 AI 代理自动抓包

Reverse API Engineer 是一个 Python CLI 工具：你给出一个网站和一句目标（如"抓取 Apple 所有招聘岗位"），它用浏览器访问该站点——由你手动操作，或让 AI 代理自主操作——同时把网络流量录成 HAR 文件。随后由你配置的模型读取这些流量，自动生成可用的 API 客户端代码，支持 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 等语言。再也不用打开 DevTools 翻请求、手动复制 cURL、再拼一个客户端出来。它还能作为 skill 装进 Claude Code、Codex、Cursor、OpenCode 等编码代理，让你直接用自然语言要一个客户端。

- ✨ 浏览器抓包生成 HAR，模型读流量并输出可运行 API 客户端
- ✨ 手动模式、Agent 模式、engineer 重跑生成三种模式，Shift+Tab 切换
- ✨ 支持 Python、JS、TS、Go、Java、C#、PHP、Ruby、C、PowerShell 多语言输出
- ✨ Agent 模式支持 chrome-mcp（驱动你自己的 Chrome，保留登录态）与 Playwright MCP、Vercel agent-browser CLI
- ✨ 手动模式可选用独立 Chrome 配置（rae）或附加到自己已登录的 Chrome 窗口（mine）
- ✨ 生成产物包含 api_client、README、example_usage；可用 engineer <run_id> 基于旧抓包重新生成
- 👥 适合谁：需要把没有公开 API 的网站变成可用客户端的开发者、数据采集与自动化脚本作者，以及用 Claude Code、Cursor 等代理写代码的工程师

`Python` · Fork 1,403 · 🔗 [官网](https://reverseapi.dev)

### 4. [google-gemini/demolab](https://github.com/google-gemini/demolab) — ⭐ 11,725（今日 +501）

> Gemini 团队开源的四款 Agent Skills，涵盖深度调研、前端设计与 2.5D 视差叙事站。

DemoLab 是 Gemini 团队开源的 Agent Skills 库，把设计方向、工作流与脚本封装成按需加载的技能，避免每条提示词都被塞满说明。共四个技能：deep-research 做多智能体调研并输出带引用的报告；gemini-frontend-design 负责网站与 Web 应用设计；nano-banana-parallax 生成滚动驱动的 4K 多层 2.5D 视差叙事站；research-visuals 把验证过的证据转成图表、插图与地图。可通过 Vercel/Context7 CLI 或 Claude Code、Cursor、Codex 等插件市场安装。

- ✨ deep-research：派发并行子代理独立检索、核验一手来源并汇总成带引用报告；在数百次盲测中，评审更偏好使用该技能产出的结果（超过 90%）。
- ✨ gemini-frontend-design：针对 Gemini 模型的设计偏好调校，覆盖首屏格式、布局、配色、字体、定制图像、文案与动效；评测中相比无技能提升 67%，相比热门第三方前端设计技能提升 75%。
- ✨ nano-banana-parallax：基于 Gemini Nano Banana 3 的原生透明通道，用 Node.js + sharp 的 RGBA 管线和 Playwright 像素对比 QA，构建滚动驱动的 4K 多平面 2.5D 视差叙事网站。
- ✨ research-visuals：deep-research 的配套技能，用 HTML/SVG 与 Nano Banana 3 生成减法式图表、示意图、硬件剖面、科学与编辑插图及地图，表格保持原生形式。
- ✨ 双技能联动：在 40 个主题的盲测多模态评审中，deep-research + research-visuals 相对单独使用 deep-research 并配 Mermaid 图表，在 80 次定向对比中赢下 78 次；遇到纯文本提示时，不生成任何视觉内容。
- ✨ 多客户端安装：支持 Vercel skills CLI、Context7 CLI、Antigravity AGY CLI，以及 Claude Code、Cursor、OpenAI Codex 的插件市场命令，可按单个技能安装或整包安装。
- 👥 适合谁：使用 Claude Code、Cursor 等编码 Agent 的前端与全栈开发者，以及需要深度调研和视觉化产出的团队。

`JavaScript` · Fork 728

### 5. [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) — ⭐ 70,204（今日 +393）

> 聚合 87 家免费 LLM 的额度，统一到一个 OpenAI 兼容 /v1 接口。

FreeLLMAPI 解决的是「免费额度很多，但用起来很麻烦」的问题：各家 AI 实验室每月送几百万 token，单独看都像玩具，87 家叠加起来约等于每月 101 亿 token 的可用推理能力，但要接 87 个 SDK、盯 87 份限流规则，在 87 个地方处理失败。它把这些免费层连同你自定义的 OpenAI 兼容 chat / embedding / image / audio 端点，收拢到一个 /v1 接口后面。任何 OpenAI 客户端只要把 base URL 指向它就能用：路由器为每次请求挑当前最合适的模型，某个 provider 被限流就自动切到下一个，并按每个 key 记录用量，确保不越过任何一家免费层的上限。API key 加密存储。支持 macOS / Windows 桌面端、Docker 自托管和移动端，模型目录通过签名 feed 自动更新，无需 git pull。

- ✨ 一个 OpenAI 兼容的 /v1 端点，聚合 87 家免费提供商、736 个模型家族 / 1,313 个免费端点
- ✨ 智能路由：按请求挑选当前最佳可用模型，而非固定绑定某一家
- ✨ 自动故障转移：某个 provider 触发限流或失败时，自动切换到下一个
- ✨ 按 key 追踪用量，让你始终卡在各家免费层的配额之内
- ✨ 所有 provider 密钥加密存储
- ✨ 除内置免费层外，还能接入任意自定义的 OpenAI 兼容 chat、embedding、image、audio 端点
- 👥 适合谁：想低成本做实验、跑原型或个人项目的开发者，以及习惯用 OpenAI 兼容客户端和编码 agent 的人。

`TypeScript` · Fork 10,883 · 🔗 [官网](https://freellmapi.co)

### 6. [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) — ⭐ 45,706（今日 +345）

> 无分词器的端到端TTS系统，支持30种语言、音色设计与高保真克隆

VoxCPM 是一个 tokenizer-free 的文本转语音系统，采用扩散自回归架构直接生成连续语音表征，跳过离散 token 化，让合成结果更自然、更有表现力。最新版 VoxCPM2 是 2B 参数模型，基于 MiniCPM-4 骨干，用超过 200 万小时多语种语音数据训练，支持 30 种语言（含四川话、粤语等中文方言）、音色设计、可控/极致克隆与 48kHz 输出。它提供 Python API、CLI、Web Demo 以及基于 vLLM 的生产部署方式，权重与代码以 Apache-2.0 开源，可商用，也支持 SFT 与 LoRA 微调。

- ✨ 30 语种多语言合成：直接输入文本即可合成，无需语言标签；还支持四川话、粤语、吴语、东北话等 9 种中文方言
- ✨ Voice Design：只用一段自然语言描述（性别、年龄、语气、情绪、语速）就能造出全新音色，不需要任何参考音频
- ✨ 可控克隆：从一段短参考音频克隆音色，并可叠加风格引导来调整情绪、语速和表达，同时保留原始音色
- ✨ 极致克隆：同时给出参考音频和对应文本，模型从参考无缝续写，忠实还原音色、节奏、情绪与风格等每个细节
- ✨ 48kHz 录音棚级输出：接收 16kHz 参考音频，经 AudioVAE V2 非对称编解码直接输出 48kHz 音频，内置超分，无需外部升采样器
- ✨ 实时流式合成：在 NVIDIA RTX 4090 上 RTF 低至约 0.3，经 Nano-vLLM 或 vLLM-Omni 加速可到约 0.13，并提供兼容 OpenAI 的 API
- 👥 适合谁：做多语言语音合成、有声内容、虚拟人配音产品的开发者与研究团队

`Python` · Fork 5,200 · 🔗 [官网](https://voxcpm.com)

### 7. [DaxPerera/after-effects-mcp](https://github.com/DaxPerera/after-effects-mcp) — ⭐ 1,452（今日 +297）

> MCP Server for Adobe After Effects. Enables remote

MCP Server for Adobe After Effects. Enables remote control (compositions, text, shapes, solids, properties) via the Model Context Protocol using ExtendScript.


`JavaScript` · Fork 209

### 8. [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) — ⭐ 12,336（今日 +259）

> Eleven Claude skills that run a YouTube channel: s

Eleven Claude skills that run a YouTube channel: scripts off 21 hook formulas with a scored hook, title and thumbnail linted as one pairing, an edit decision list from your transcript, a retention reader that finds where viewers actually leave, a Shorts cutter, and a virality engine. Free, MIT.


`Python` · Fork 3,186

### 9. [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) — ⭐ 10,948（今日 +228）

> The open source AI research agent.

The open source AI research agent.


`TypeScript` · Fork 1,158 · 🔗 [官网](https://feynman.is)

### 10. [google/filament](https://github.com/google/filament) — ⭐ 21,421（今日 +193）

> Filament is a real-time physically based rendering

Filament is a real-time physically based rendering engine for Android, iOS, Windows, Linux, macOS, WebGPU, and WebGL2


`C++` · Fork 2,388 · 🔗 [官网](https://google.github.io/filament/)


## 🚀 Show HN 今日新品

[I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti](https://news.ycombinator.com/item?id=51035998) · ⬆️ 305 · 💬 102

> 有开发者用 3D 重建 5.3 公里柏林墙，并还原其 1984 年涂鸦。

[Say Sans – see how English sounds](https://news.ycombinator.com/item?id=51028540) · ⬆️ 274 · 💬 154

> Say Sans：把英语发音可视化，直观"看见"英语听起来是什么样。


## 🧡 Product Hunt 今日榜

[Lanes by Polylane](https://www.producthunt.com/products/polylane) · Product Hunt

> Product Hunt 今日新品 Lanes by Polylane：用自主智能体持续改进你的软件。

[Conjuro](https://www.producthunt.com/products/conjuro) · Product Hunt

> Conjuro把客户通话转为任务再生成发票，确保不漏计费。

[AIWriteBook](https://www.producthunt.com/products/aiwritebook) · Product Hunt

> AIWriteBook 可让你用自己的风格写作、编辑、排版并发行书籍。

[AI Engineering from Scratch](https://www.producthunt.com/products/ai-engineering-from-scratch) · Product Hunt

> AI Engineering from Scratch 推出

[World Model for Agentic Commerce](https://www.producthunt.com/products/gordon-world-model) · Product Hunt

> Stress-test your store checkout with AI agents before launch


## 🇨🇳 中文独立开发 · V2EX 分享创造

[我把待办管理做成了 Agent Skills，直接让 AI 帮你管理待办事项](https://www.v2ex.com/t/1268518) · 💬 0 回复

> 开发者将待办管理做成 Agent Skills，可直接让 AI 接管并管理你的待办事项。

[做了个自动保存公众号文章的网站，有需要可以试试](https://www.v2ex.com/t/1268511) · 💬 0 回复

> 独立开发者在 V2EX 分享了一个可自动保存公众号文章的网站，欢迎有需要的人试用。

[用 AI 翻译了 220 本美国公版书，做了个中英对照阅读站](https://www.v2ex.com/t/1268500) · 💬 0 回复

> 开发者用 AI 翻译了 220 本美国公版书，并搭建了一个中英对照阅读站。

[\[送码\]因为被裁了，所以自己开发了一个书签插件求一点收入能过渡下](https://www.v2ex.com/t/1268497) · 💬 0 回复

> 被裁后独立开发书签插件的开发者在V2EX发帖送码，盼赚点收入过渡。

[\[送码\] 在 Windows 里让 Agent 自由操控 iPhone 回微信/买咖啡](https://www.v2ex.com/t/1268496) · 💬 7 回复

> 独立开发者在V2EX分享作品：让Windows上的Agent自由操控iPhone回微信、买咖啡，发帖送码。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 用 AI 把散乱新闻源自动筛选并汇总成中英双语每日简报的自托管新闻雷达。 | `Python` | 23,037 | +1,853 |
| 2 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 面向红队的自主 AI 攻击代理，用一条命令拉起 Docker 全套环境，在终端 CLI 直… | `Python` | 28,828 | +1,546 |
| 3 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 把任意网站逆向成带类型定义的 API 客户端，支持人工浏览和 AI 代理自动抓包 | `Python` | 14,907 | +843 |
| 4 | [google-gemini/demolab](https://github.com/google-gemini/demolab) | Gemini 团队开源的四款 Agent Skills，涵盖深度调研、前端设计与 2.5D… | `JavaScript` | 11,725 | +501 |
| 5 | [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | 聚合 87 家免费 LLM 的额度，统一到一个 OpenAI 兼容 /v1 接口。 | `TypeScript` | 70,204 | +393 |
| 6 | [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | 无分词器的端到端TTS系统，支持30种语言、音色设计与高保真克隆 | `Python` | 45,706 | +345 |
| 7 | [DaxPerera/after-effects-mcp](https://github.com/DaxPerera/after-effects-mcp) | MCP Server for Adobe After Effects. Enables r… | `JavaScript` | 1,452 | +297 |
| 8 | [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | Eleven Claude skills that run a YouTube chann… | `Python` | 12,336 | +259 |
| 9 | [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | The open source AI research agent. | `TypeScript` | 10,948 | +228 |
| 10 | [google/filament](https://github.com/google/filament) | Filament is a real-time physically based rend… | `C++` | 21,421 | +193 |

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
