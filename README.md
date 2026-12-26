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

# 🔥 GitHub 每日 Trending · 2026-12-26

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) — ⭐ 78,299（今日 +2,375）

> 把 DeepSeek Harness 和多个编程 Agent 装进口袋的多端客户端，手机本机运行也能遥控电脑。

DSH Go 是 DeepSeek Harness 的社区客户端，覆盖 Android、iOS、鸿蒙、Windows、macOS 和 Linux。你可以在手机上直接和 DSH 对话，也能在同一界面切换到 Claude Code、Codex、Antigravity、Gemini CLI 等其他 Agent；Model Channels 里填一次 API Key，即可在兼容 Agent 间共用。Agent Hive 还能把手机、PC、Mac 和 Linux 服务器上的 Agent 拉进一张蜂巢地图，让它们平等协作；另有 Live2D 陪伴房间等可选模块。

- ✨ 多端可用：Android 8+、iOS 15+、HarmonyOS 7+、Windows x64、macOS 13+、Linux x64 均有构建
- ✨ 多个 Agent 共用同一界面：DSH、Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Qwen Code、Goose、Pi 及自定义 ACP Agent
- ✨ Model Channels：填一次 API Key，就能在兼容 Agent 之间共用；支持通过 SSH 连接未安装 DSH 的远程机器
- ✨ Agent Hive：把手机、PC、Mac、Linux 服务器上的 Agent 放进同一张蜂巢地图，各 Agent 没有固定主从、地位平等；可以开房间，把任务拆到共享任务板上分工，或让各 Agent 独立思考，并支持按席位设置权限和集中管理待审批项
- ✨ Live2D 陪伴房间：记忆保存在手机本地，可让陪伴角色在你电脑上开 Hive 房间并在结束时通知你；Porch 支持访客互寄明信片，另有 3D Whale Island 场景
- ✨ 主题与宠物系统：六种配色、壁纸着色、四种应用图标、三种图标风格，Deepy 与鲸鱼娘会陪着运行任务，并可出现在主屏；在 Simple mode 下可随时隐藏多余模块
- 👥 适合谁：想让编程 Agent 随身、在手机上随时开工，或用一台设备调度多台电脑上 Agent 的开发者。

`Dart` · Fork 3,259 · 🔗 [官网](go.chimneys.ai)

### 2. [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) — ⭐ 3,842（今日 +281）

> 把闲置 Amazon Echo 改造成不连亚马逊云的 Home Assistant 本地语音卫星

echo-dot-assist 能把闲置或不想再用 Alexa 的 Echo 变成 Home Assistant 的本地语音卫星。它保留亚马逊的麦克风阵列、音频前端和唤醒词引擎，因此隔着房间或播放音乐时也能听清你说话，只把 Alexa 客户端替换为自行开发的 C 守护进程 hassmic。Home Assistant 会把它当作 ESPHome 设备自动发现，无需编写 YAML，也不用安装 add-on。多房间音乐通过 Music Assistant 播放，设备还能充当蓝牙音箱和蓝牙代理，全程不连接亚马逊云。刷机需要先用 R0rt1z2 的漏洞解锁引导加载程序并 root，每个型号都有独立教程，需手动完成。

- ✨ 保留原厂麦克风阵列、音频处理与唤醒词引擎，原生唤醒词照旧可用，也可换成任意 microWakeWord 或 openWakeWord 模型
- ✨ hassmic 以 ESPHome 设备的形式被 Home Assistant 自动发现，不用写 YAML、不用装 add-on
- ✨ 语音助手从云端 Alexa 换成本地 Home Assistant Assist，定时器、播报、追问等功能都能正常使用
- ✨ 多台 Echo 就近应答由本地网络决定，不再依赖亚马逊云端
- ✨ 通过 Music Assistant 播放多房间音乐，Echo 还能用作蓝牙音箱和蓝牙代理
- ✨ 防火墙阻断亚马逊云连接，另有 Drop In 的本地替代方案；已支持 Echo Dot 2/3、Echo 2、Echo Show 5/8、Echo Input 等型号
- 👥 适合谁：手里有闲置 Echo、想自建本地语音助手的 Home Assistant 玩家，以及愿意动手解锁硬件的 DIY 爱好者

`C` · Fork 348

### 3. [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) — ⭐ 9,734（今日 +83）

> DSH 官方首推的终端 UI 插件：多内核、分屏工作区、像素鲸鱼、npm 一键装

dsh-TUI 是 DeepSeek Harness（DSH）的官方首推终端界面插件。它把原本朴素的命令行交互升级为精致的 TUI：流式展示思考过程、左右并排的 diff 卡片、可拖拽的侧边面板和实时 TPS 仪表盘，并且全部在终端内原生渲染。它不局限于一个模型后端，通过 /kernel 可在 DSH、Claude、Codex 之间切换，还能只读导入 Claude Code、Codex 等已有会话历史。安装只需用 npm 全局安装两个包，再执行 dsh-tui（别名 dst）；Windows 用户还有离线一键安装包。

- ✨ 分屏工作区与并排 diff 卡片，流式思考过程、可调宽度的 Ctrl+B 侧边面板（9 个内置面板）
- ✨ 多编码内核：/kernel 在 DSH、Claude、Codex 间切换，并支持 acp-agy、acp-opencode、acp-gemini、acp-qwen、acp-pi 等 ACP 代理
- ✨ 会话迁移：dsh-tui migrate 只读导入 Claude Code、Codex、OMP、zcode、Grok Build 的现有历史
- ✨ 主题系统：Mist Blue 与 Sakura Pink 两套家族，各含亮色、暗色、16 色 ANSI 版本，auto 跟随终端背景，支持 ~/.dsh-tui/themes/ 自定义 JSON 主题
- ✨ Agent Teams 与任务时间线：/team 组织智能体协作，配合时间线插件和可点击的时间线轨道追踪任务
- ✨ 运维与自动化：dst -p 无头自动化 CLI、dsh-tui update 一次性对齐升级、doctor 预检、safe 诊断救援
- 👥 适合谁：重度使用终端的开发者、AI 编码代理用户，以及希望在多个模型后端间切换的人。

`TypeScript` · Fork 478 · 🔗 [官网](https://tui.chimneys.ai/)

### 4. [armanlife/arman-vpn-client](https://github.com/armanlife/arman-vpn-client) — ⭐ 2,592（今日 +340）

> 用 Firefox 账号就能连的免费开源 VPN 客户端，流量经 Mozilla 服务器转发，覆盖四大平台

Arman VPN 是一个第三方开源的 VPN 客户端，用你的 Firefox 账号登录即可获得每月 50 GB 免费流量，无需额外注册或付费。它把你的网络流量通过 Mozilla 服务器（底层跑在 Fastly 基础设施上）走 HTTP/1.1、HTTP/2、HTTP/3 加密隧道转发出去，手机、电脑都能用。装好客户端、登录账号、选一个服务器国家点连接就行，界面上还有 ping 测试帮你挑节点。网络封锁较严的地区，可以开启 TLS 分片、上游 SOCKS5 代理或自建中继服务器来绕过。项目明确声明与 Mozilla 无任何官方关联。

- ✨ 跨平台支持 Android、Windows、macOS、Linux，另适配 Android TV 遥控器操作
- ✨ 登录 Firefox 账号即可每月免费使用 50 GB 流量，无广告
- ✨ 服务器列表支持按国家选择并显示 ping 延迟，也可让应用自动挑选最优节点
- ✨ 支持 HTTP/1.1、HTTP/2、HTTP/3 三种协议隧道，连接快且稳定
- ✨ 用 Firefox 自身的 TLS 指纹（uTLS）发起连接，降低被识别和阻断的概率
- ✨ 抗封锁工具箱：TLS 分片、上游 SOCKS5 代理、自建中继服务器
- 👥 适合谁：想用 Firefox 免费流量在手机和电脑上翻墙或加密上网的个人用户，尤其是网络受限地区、不想要广告和付费订阅的人

`Go` · Fork 166 · 🔗 [官网](https://t.me/ArmanVPNClient)

### 5. [thesysdev/openui](https://github.com/thesysdev/openui) — ⭐ 26,202（今日 +354）

> 一个流式优先的生成式 UI 框架，用自带的 OpenUI Lang 让模型直接输出可渲染的界面。

OpenUI 围绕一种专为模型生成 UI 设计的紧凑语言 OpenUI Lang 构建：你先定义组件库，它据此生成系统提示词交给模型，模型以 OpenUI Lang 流式返回，渲染器在 token 到达的同时逐步渲染成真实界面。OpenUI Lang 比 JSON 少用最多 67% 的 token，因此响应更快、成本更低。框架无关的核心为 React、Vue、Svelte、Angular 提供官方运行时，React 还附带内置组件库和现成聊天界面。一条 npx create 命令即可拉起带流式与组件库的完整示例应用。

- ✨ OpenUI Lang：紧凑、面向流式输出的结构化 UI 生成语言，比 JSON 省最多 67% token
- ✨ 从组件库自动生成提示词，模型只能使用你允许的组件
- ✨ 流式渲染器：在 React、Vue、Svelte、Angular 中随 token 到达渐进渲染
- ✨ 内置图表、表单、表格、布局等组件库，可直接使用或扩展
- ✨ React 预置聊天布局与 UI 原语，快速搭出完整对话体验
- ✨ Headless 聊天状态、流式适配器与消息格式转换，方便接入自有 UI
- 👥 适合谁：想把模型输出变成真实交互界面而非纯文本的前端与全栈开发者，尤其是做 AI 助手、Copilot 的团队。

`TypeScript` · Fork 1,721 · 🔗 [官网](https://www.openui.com)

### 6. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) — ⭐ 7,543（今日 +142）

> 把一句话变成整套 2D 游戏精灵、地图乃至可玩网页游戏的 Agent 技能集

Agent Sprite Forge 是一组面向 Claude Code、Codex、Grok 和 Antigravity 的 Agent 技能：你说要一个角色，它就先用你手里最好的图像路线生成一张定稿母图，再为每个动作生成一段图生视频，最后由一套确定性的 Python 工具完成抠像、对齐、选循环、调速、画面精修与打包，直接导出给 Godot、Aseprite 或网页游戏使用。它解决的是 AI 生成美术“一张图好看但凑不成一套动画”的问题——一张定稿就能得到带真实时序的整套动作，v1.0 起还能生成三种可以直接在浏览器里玩的完整游戏。

- ✨ 一张定稿母图即可产出整套动作精灵：待机、行走、奔跑循环，攻击、跳跃、受伤一次性动作，全部带真实时序
- ✨ 母图走你现有最好的图像路线，每个动作单独跑一段图生视频，再交给确定性 Python 工具处理，不靠碰运气
- ✨ 工具链负责抠像、对齐、按测量结果挑选循环、一次性动作重定时、HD 精修上色，并打包成 Godot、Aseprite 或网页可用资源
- ✨ v1.0 新增三种可直接在浏览器里玩的成品：HD-2D Boss 战、带真实纵深的横版关卡、可自由行走的俯视活地图，每个都是单个 HTML 文件
- ✨ 支持地图生成，角色跑动速度按脚部接触点测量，放进场景里不会打滑
- ✨ 同时支持 Claude Code（插件）、Codex、Grok、Antigravity 等多种 Agent，并可选多家图像与视频服务路线
- 👥 适合谁：用 Agent 做 2D 游戏美术的独立开发者、做原型的小团队和游戏美术爱好者

`Python` · Fork 742

### 7. [RxinnotRstar/Rxinns-video-museum](https://github.com/RxinnotRstar/Rxinns-video-museum) — ⭐ 5,735（今日 +1,526）

> 一个收录互联网“失传视频”的 GitHub 仓库，配网页目录按需播放原片，支持分卷补档。

这是 Rxinns 从 2021 年开始维护的“视频博物馆”，专门收录那些曾在网上火过、成了梗、如今却难再找到的“失传视频”，比如东北往事、岛市老八这类。收录有明确门槛：必须是有梗的人或事物、难以在互联网上轻易见到、不碰法律政治红线，且作者认为可以收。仓库里存的是原片，视频提交到 main 后，GitHub Actions 会按实际文件路径自动更新目录，移动、改名、删除也会同步。访问者打开 GitHub Pages 站点，从目录选片即可播放；构建产物只含网页和目录索引，选中视频才从仓库按需读取原片，因此大文件用 001、002、part1.rar 这类分卷压缩包来规避上传限制。

- ✨ 网页版视频博物馆：打开 GitHub Pages 站点，按目录选片直接播放，不用先下载整个仓库
- ✨ GitHub Actions 自动生成目录索引：视频增删、移动、改名后索引自动同步，无需手动维护
- ✨ 按需加载原片：构建产物只有网页和目录索引，选中视频时才从仓库读取文件
- ✨ 分卷压缩包存放：用 001/002、part1.rar 等后缀绕开 GitHub 大文件限制，下载同名分卷后解压任意一卷即可
- ✨ 明确的收录标准：有梗、难以轻易见到、不触及法律政治红线，四条同时满足才收录
- ✨ 社区共建：欢迎通过 issue 或 PR 提交文件名修正、补充视频，也可通过 B 站私信或邮件联系作者
- 👥 适合谁：喜欢互联网老梗、想考古“失传视频”的网友，以及愿意按规范补档的投稿者。

`JavaScript` · Fork 358

### 8. [future-agi/future-agi](https://github.com/future-agi/future-agi) — ⭐ 5,915（今日 +1,180）

> 开源自托管的 LLM 与 AI Agent 评测、可观测与自我改进一体化平台。

Future AGI 是一个开源自托管的一站式平台，围绕 LLM 与 AI Agent 应用做全链路评测与优化。它把线上真实运行轨迹接入 Trace 逐步记录，用 Agent/LLM/代码评测给每次运行打分并给出成败原因，再用模拟用户回放失败用例、验证修复方案，最后经网关与护栏护航上线，形成从 v1 到 v2 的自我改进闭环。支持 Docker 自托管部署，也提供 Python、TypeScript、Java、Go、C# 等多语言 SDK 快速接入。

- ✨ Trace：逐步追踪每次 Agent 运行，覆盖会话与用户、实时评测、即时评测、仪表盘、告警、Error Feed 与 Insights
- ✨ Evaluate：Agent 评测、LLM 评测与代码评测，以及 Jev、复合评测、数据集、实验、标注和 CI 内评测
- ✨ Simulate：围绕 Agent 构建测试环境，用场景与 persona 驱动文本和语音的模拟用户，还能从真实流量生成场景并调试失败
- ✨ Improve（Epoch）：把修复方案当作完整运行来尝试并验证，保留胜出方案，破坏已通过用例的修复会被拒绝，无改善的修复被丢弃
- ✨ Ship 与保护：上线前人工审批变更，由网关在运行时守护生产流量
- ✨ 自托管与多语言接入：Apache 2.0 协议，提供 Python/TypeScript/Java/Go/C# 追踪 SDK、平台 SDK 与 Gateway SDK
- 👥 适合谁：正在开发并上线 LLM 应用或 AI Agent、需要可观测性与评测闭环的开发者与 AI 工程团队。

`Python` · Fork 789 · 🔗 [官网](https://futureagi.com)

### 9. [affaan-m/ECC](https://github.com/affaan-m/ECC) — ⭐ 329,110（今日 +910）

> 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。

ECC 是一套面向 AI 编码代理的 harness 优化系统。它要解决的是：代理虽然能用，但每次都得重写提示、丢掉上下文、缺少安全边界。ECC 把技能（Skills）、直觉（Instincts）、记忆（Memory）、安全（Security）和“先调研后开发”的流程做成一层可安装的能力，并同时适配 Claude Code、Codex、Opencode、Cursor 等多种 harness。用法很轻：在 Claude Code 里跑引导式安装，或用原生插件命令装同一个 ecc@ecc 插件（两者别叠加）；另外还有 npm 包 ecc-universal、ecc-agentshield 和面向私有仓库的 GitHub App。项目为 MIT 许可，仓库本身永久免费。

- ✨ Skills 技能层：把常用工作流封装成代理可直接调用的技能，不用每次从零写提示
- ✨ Instincts 直觉机制：让代理在合适场景自动触发既定行为，减少人工干预
- ✨ Memory 记忆能力：在会话之间保留项目上下文，避免反复交代背景
- ✨ Security 安全防护：通过 ecc-agentshield 为代理行为加一层安全检查
- ✨ Research-first 开发流程：强调先调研、再动手的代理工作方式
- ✨ 跨 harness 适配：同一套能力覆盖 Claude Code、Codex、Opencode、Cursor 等，并支持插件、npm 包与 GitHub App 多种安装方式
- 👥 适合谁：使用 Claude Code、Cursor 等 AI 编码代理的个人开发者与团队。

`JavaScript` · Fork 47,967 · 🔗 [官网](https://ecc.tools)

### 10. [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) — ⭐ 33,375（今日 +369）

> 面向编码代理的 99 种代码影片风格工具箱，选风格、给故事，代理全代码出片。

Lemo-Opuscar 是一套装在 Claude Code 里的影片风格库：99 种风格，每种由一段风格提示词（STYLE.md）和一支完全用代码做出来的示范短片组成。你从画廊里挑一种风格，用一句话说清想拍什么，代理就会照着导演和技术指南，用 canvas/WebGL 逐帧渲染画面、用免费采样库写配乐、用文本转语音解说，全程不调用视频生成模型。目标是让没有拍摄团队的人也能稳定产出有统一视觉与声音风格的短片，还能把某种风格改成自己的版本并长期保存。

- ✨ 99 种现成影片风格，按画面观感分成 15 个类别，每个风格都有代码制作的示范短片和独立页面
- ✨ 一条命令把风格库安装为 Claude Code 插件，之后在任何项目目录里用一句话出片，支持中英文风格名
- ✨ 每种风格附带 STYLE.md 提示词，另有 DIRECTOR.md 与 TECHNIQUE.md 两份指南，代理像小团队一样完成叙事、镜头、节奏与声音
- ✨ 全流程代码实现：逐帧渲染画面、用免费采样库写原创配乐、文本转语音旁白，不需要视频模型
- ✨ 可先出分镜确认关键镜头，支持指定时长、旁白、以及用自己的照片、音乐和声音素材
- ✨ 可以改风格或从空白新建，个人风格存在 ~/lemo-my-styles，更新和卸载插件都不会丢失
- 👥 适合谁：用 Claude Code 做创作和内容的人：独立开发者、产品发布和科普视频作者、想低成本产出风格统一短片的创作者。

`JavaScript` · Fork 4,410 · 🔗 [官网](https://lemomo-ai.github.io/lemo-opuscar/)


## 🚀 Show HN 今日新品

[Give any Web-LLM read/write access to your stuff with just a link (PCP)](https://news.ycombinator.com/item?id=51012583) · ⬆️ 197 · 💬 7

> Show HN 新作 PCP：只需一个链接，即可让任意 Web-LLM 读写你的资料。

[Wikimile: Pokémon Go for Wikipedia](https://news.ycombinator.com/item?id=51034656) · ⬆️ 98 · 💬 28

> Wikimile 将维基百科探索游戏化，像宝可梦Go那样边走边发现附近词条。


## 🧡 Product Hunt 今日榜

[Neutrino-2](https://www.producthunt.com/products/neutrino-2) · Product Hunt

> Neutrino-2 今日登上 Product Hunt：4.8GB 即可运行的 Frontier 26B 推理模型。

[HeyMint](https://www.producthunt.com/products/hey-mint) · Product Hunt

> HeyMint：一款驻留在 Mac 刘海区域的开源语音助手。

[Hunted Space 3](https://www.producthunt.com/products/hunted-space) · Product Hunt

> Product Hunt 今日新品 Hunted Space 3，打造你的产品发布大本营，提供早期数据统计、洞察与仪表盘。

[Creature Lab](https://www.producthunt.com/products/creature-lab) · Product Hunt

> Creature Lab 能够把机器人摔倒的那次事故自动转成一条回归测试。

[Diffkind](https://www.producthunt.com/products/diffkind) · Product Hunt

> Diffkind：捕获出错的 API 调用，并在 API 变更时自动生成草稿 PR。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[Apple Watch 能解锁 Mac，为什么不能锁屏？](https://www.v2ex.com/t/1267778) · 💬 0 回复

> V2EX 开发者发帖：Apple Watch 能解锁 Mac，为什么不能锁屏？

[Tether — 想连啥，直接输入。跨平台终端 / SSH / SFTP / 数据库工作台](https://www.v2ex.com/t/1267770) · 💬 0 回复

> Tether：一个跨平台工作台，把终端、SSH、SFTP 和数据库集成在一起，输入即可连接。

[Arc 还装着却登录不了？先把工作区导出来，再搬到 Chrome](https://www.v2ex.com/t/1267767) · 💬 0 回复

> V2EX 帖分享先导出 Arc 工作区再搬到 Chrome，解决 Arc 无法登录的问题。

[之前在看到有人吐槽 PDF 转 Word 效果太差，于是我自己做了一个，免费开源，纯本地运行](https://www.v2ex.com/t/1267765) · 💬 1 回复

> 开发者因网友吐槽 PDF 转 Word 效果差，自制了免费开源、纯本地运行的转换工具。

[分享一个自用桌面 clash/singbox 代理客户端 cantabox-gui](https://www.v2ex.com/t/1267762) · 💬 4 回复

> 开发者分享自用的桌面代理客户端 cantabox-gui，支持 clash 和 singbox。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 把 DeepSeek Harness 和多个编程 Agent 装进口袋的多端客户端，手机本… | `Dart` | 78,299 | +2,375 |
| 2 | [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) | 把闲置 Amazon Echo 改造成不连亚马逊云的 Home Assistant 本地语… | `C` | 3,842 | +281 |
| 3 | [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) | DSH 官方首推的终端 UI 插件：多内核、分屏工作区、像素鲸鱼、npm 一键装 | `TypeScript` | 9,734 | +83 |
| 4 | [armanlife/arman-vpn-client](https://github.com/armanlife/arman-vpn-client) | 用 Firefox 账号就能连的免费开源 VPN 客户端，流量经 Mozilla 服务器转… | `Go` | 2,592 | +340 |
| 5 | [thesysdev/openui](https://github.com/thesysdev/openui) | 一个流式优先的生成式 UI 框架，用自带的 OpenUI Lang 让模型直接输出可渲染的… | `TypeScript` | 26,202 | +354 |
| 6 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | 把一句话变成整套 2D 游戏精灵、地图乃至可玩网页游戏的 Agent 技能集 | `Python` | 7,543 | +142 |
| 7 | [RxinnotRstar/Rxinns-video-museum](https://github.com/RxinnotRstar/Rxinns-video-museum) | 一个收录互联网“失传视频”的 GitHub 仓库，配网页目录按需播放原片，支持分卷补档。 | `JavaScript` | 5,735 | +1,526 |
| 8 | [future-agi/future-agi](https://github.com/future-agi/future-agi) | 开源自托管的 LLM 与 AI Agent 评测、可观测与自我改进一体化平台。 | `Python` | 5,915 | +1,180 |
| 9 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 给 AI 编码代理提速的 harness 优化系统，把技能、记忆与安全打包成可装插件。 | `JavaScript` | 329,110 | +910 |
| 10 | [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 面向编码代理的 99 种代码影片风格工具箱，选风格、给故事，代理全代码出片。 | `JavaScript` | 33,375 | +369 |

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
