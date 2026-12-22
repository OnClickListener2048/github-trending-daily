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

# 🔥 GitHub 每日 Trending · 2026-12-22

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) — ⭐ 9,414（今日 +1,926）

> 给编码 Agent 用的动效设计技能，把一句需求变成带可编辑源码的发布短片。

Cinetic v3 是一个面向 coding agent 的动效设计技能（skill）。你给出一段 brief（例如发布片、功能演示、产品更新或解释视频），Agent 就能借助 Cinetic Studio 撰写脚本、为画面制作动画、配合音乐剪辑并检查导出结果；最终交付成片和可继续修改的代码。安装方式很简单：运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio，或通过 Codex CLI、Claude Code 的插件市场安装。默认输出 1920×1080、60fps，可在 brief 中指定画幅和时长。

- ✨ Studio 工作流：根据一条 brief 生成脚本、画面动画、配乐和字幕，并检查导出结果
- ✨ 交付成片的同时交付可编辑源码，修改一个变量（例如配色）就能重渲染验证
- ✨ 分镜方向指导与带时间轴的脚本排练，帮助判断镜头先后顺序
- ✨ 字体与动效参考：提供实测基线、轮廓和字距，保证切换后画面元素稳定不动
- ✨ 八种合成特效，均带可运行示例、遮罩与时序说明，涵盖镜头过渡
- ✨ 本地节奏与导出审查工具：听音对比、弱秒检视、并排回放和成片检查
- 👥 适合谁：需要做发布短片、功能演示或解释视频的开发者、独立产品团队和自动化内容创作者。

`TypeScript` · Fork 595

### 2. [NVIDIA/garak](https://github.com/NVIDIA/garak) — ⭐ 12,099（今日 +678）

> NVIDIA 开源的 LLM 漏洞扫描器，像 nmap 一样给大模型做红队测试

garak 是 NVIDIA 开源的生成式 AI 红队与评估工具，用来检验基于 LLM 的应用是否会被诱导出错。它内置 190 多个探针，覆盖幻觉、数据泄露、提示注入、虚假信息、毒性生成、越狱等弱点，并结合静态、动态和自适应探针进行检测。它既能测裸模型，也能测带护栏和工具链的完整应用；安装后以命令行方式运行，指定目标模型或端点即可自动跑完全部活跃探针。

- ✨ 内置 190+ 探针，覆盖幻觉、数据泄露、提示注入、虚假信息、毒性生成、越狱等风险
- ✨ 插件化架构：generators 连接被测系统，probes 发送诱导性提示，detectors 判定响应是否失败，buffs 在发送前做编码、改写、翻译等变换，harnesses 与 evaluators 负责编排和打分
- ✨ 广泛的目标支持：本地模型（Hugging Face、Ollama、llama.cpp 的 gguf）、主流模型 API（OpenAI 及兼容接口、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、watsonx、Replicate）、框架（LiteLLM、LangChain、NeMo Guardrails、Rasa）以及 REST/WebSocket 端点和 Python 函数
- ✨ 命令行驱动，默认对所有活跃探针做全量扫描，也可用 --target_type / --target_name 指定目标，用 --spec 精确选择探针族或单个插件
- ✨ --list_probes 查看探针清单（未激活的会标记），每个探针自带推荐使用的漏洞检测器
- ✨ Apache 2.0 许可、免费使用，支持 Linux、macOS、Windows，可通过 pip 或 conda 安装
- 👥 适合谁：AI 安全工程师、红队测试人员、LLM 应用开发者，以及需要做模型安全评估与合规检查的团队

`Python` · Fork 1,846 · 🔗 [官网](https://discord.gg/uVch4puUCs)

### 3. [scenario-labs/skills](https://github.com/scenario-labs/skills) — ⭐ 5,847（今日 +115）

> 让 AI 编程 Agent 通过 Scenario MCP 产出生产级图像、视频、音频与 3D 资产的技能库

这是一套遵循 Agent Skills 规范的技能包，教 Claude Code、Cursor、Codex、Copilot 等 70 多种 AI Agent 如何通过 Scenario MCP 服务器生成可直接上生产的图像、视频、音频、贴图、天空盒、3D 资产和自定义训练模型。它解决的核心问题是：Agent 不知道选哪个模型、不清楚调用会花多少钱、以及跨镜头难以保持角色和品牌一致。技能包里既有自动挑选合适模型、先算价格再花钱、维持角色与品牌一致性的能力，也包含按角色和场景组织的专用流程，比如产品图、漫画、游戏资产、音乐视频、广告变体等。安装只需一行 npx skills add，可整套装也可按需装单个技能。另外还有一类「专家工具」技能族，不需要 Scenario MCP，而是驱动本机安装的 ZBrush、Blender、Maya、Unreal、Unity 等软件，内容提炼自专家教程、会议演讲和官方文档。

- ✨ 覆盖图像、视频、音频、贴图、天空盒、3D 的完整 Scenario 技能集，按需安装或整套安装
- ✨ 自动挑选合适的生成模型，并在花钱前先给出价格估算
- ✨ 跨镜头保持角色与品牌一致性，含身份库和模型训练类技能
- ✨ 面向具体场景的工作流：产品图、品牌套件、分镜、漫画、游戏资产、精灵动画、音乐视频、UGC 广告等
- ✨ 质量把关与迭代：质量门禁、精修循环、模型对比、内容审核、任务追踪、配额与团队管理
- ✨ 专家工具技能族，用技能团队驱动 Blender、Maya、ZBrush、Unreal、Unity、Godot、Roblox Studio、After Effects 本地 DCC 与引擎
- 👥 适合谁：用 AI 编程 Agent 做游戏、娱乐及创意内容生产的开发者和美术、制作团队

`Python` · Fork 546 · 🔗 [官网](https://www.skills.sh/scenario-labs/skills)

### 4. [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) — ⭐ 1,824（今日 +159）

> 把老 Echo 智能屏刷成 Alpine Linux，做本地 Home Assistant 语音终端

TECHO5 是一个用 Alpine Linux 和单一主程序替换 Fire OS / Alexa 的开源固件，让 Amazon Echo Show 5（1/2 代）等设备变成完全本地化的 Home Assistant 语音终端。语音唤醒词在设备端识别，指令直接进你自己的 HA，断网也能用。它保留了带触摸屏的交互界面，提供时钟天气、音乐、相机、闹钟、对讲和 SIP 电话等功能，并支持 SSH 和 A/B 分区 OTA 更新，失败会自动回滚。安装方式包括刷机和面板 App，适合动手能力强的玩家。

- ✨ 本地语音卫星：同时支持两个唤醒词、各自绑定不同助手，内置 11 个唤醒词（含 Alexa、Okay Nabu、Hey Jarvis），也可自训练；无需唤醒词说 stop 即可停止闹钟或音乐
- ✨ 完全脱离 Amazon 云：无 Alexa、无 Amazon 账号，只要 Home Assistant 管线是本地，断网下语音与控制仍可用
- ✨ 触屏信息面板：时钟天气、正在播放带封面和歌词、HA 仪表盘、摄像头、日历、计时器、闹钟、降雨雷达与天气预警，13 套主题 / 16 种时钟样式 / 15 种语言
- ✨ 音乐与多协议音频：支持 Music Assistant (Sendspin)、AirPlay 2、Spotify Connect、DLNA、蓝牙和网络电台，设备本地生成助眠音效
- ✨ 家庭对讲与通话：全屋广播、设备间通话、可选 Drop In，唤醒词只由最近的设备应答；也可通过自建 SIP 服务商拨打电话
- ✨ 独立闹钟与设备相机：HA 宕机时闹钟仍会响，可选屏幕日出渐亮；摄像头在 HA 中呈现，只有被查看时才开启
- 👥 适合谁：手里有闲置 Echo 设备、想让 Home Assistant 获得本地语音面板的 DIY 玩家与智能家居爱好者

`Go` · Fork 229

### 5. [anomalyco/rune](https://github.com/anomalyco/rune) — ⭐ 13,688（今日 +221）

> Rust 原生 GPU 渲染 UI 框架，自带渲染器、文本、布局与弹簧动画

Rune 是一个用 Rust 编写的原生 GPU 渲染 UI 框架，一份代码覆盖 macOS、Windows、Linux、iOS、Android 和 Web，并自带渲染器、文本排版、布局引擎和弹簧动画，不依赖 WebView。它用声明式的函数来构建元素树，写法和 React 比较接近，同时保留原生性能。每个应用都能以无头模式运行：渲染 PNG、导出元素树、用脚本驱动输入，让编码智能体可以自己检查界面效果。引入方式是在 Cargo.toml 里固定 dev 分支的 rev，或者装 rune CLI，用 rune new、rune dev、rune bundle 完成脚手架、热重载和打包。

- ✨ 一套代码覆盖 macOS、Windows、Linux、iOS、Android 与 Web
- ✨ 自研的 GPU 渲染器、文本、布局与弹簧动画，不依赖 WebView
- ✨ 声明式 El API：链式设置尺寸、圆角、颜色、动效与 on_press 等事件
- ✨ 无头运行：渲染 PNG、导出元素树、脚本驱动输入，便于自动化验证
- ✨ rune CLI：rune new 创建项目、rune dev 热重载与监听重启、rune bundle 打包签名桌面应用
- ✨ 配套 rune-kit 组件库、示例集，以及 React / Electron 迁移文档
- 👥 适合谁：想用 Rust 写原生跨端 GUI 的开发者，及希望 Agent 能自检界面的团队

`Rust` · Fork 614

### 6. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) — ⭐ 11,787（今日 +396）

> 面向 AI 训练与推理的高性能分布式文件系统，用 SSD 与 RDMA 构建共享存储层。

3FS 是 DeepSeek 开源的分布式文件系统，用来解决 AI 训练和推理中数据加载、检查点保存、推理缓存等场景对共享存储的高吞吐需求。它采用分离式架构聚合数千块 SSD 的带宽，用 CRAQ 保证强一致性，元数据服务基于事务型 KV 存储（如 FoundationDB），因此应用可以直接用熟悉的文件接口，不必学习新的存储 API。使用时可按 README 初始化子模块，并借助仓库自带的 Ubuntu 24.04 Docker 构建环境编译；客户端侧提供 FUSE 挂载、USRBIO 用户态 ring I/O、原生文件系统客户端和 Blob KV 客户端，vnext 分支还新增了纠删码（EC）与专门的 KVCache 客户端。

- ✨ 分离式架构：聚合数千 SSD 吞吐与数百存储节点网络带宽，应用可无视数据位置访问存储
- ✨ 基于 CRAQ 的强一致性，简化应用代码逻辑
- ✨ 无状态元数据服务 + 事务型 KV 存储，保留通用文件接口，无需新存储 API
- ✨ 多种 I/O 接口：FUSE、USRBIO 用户态 ring I/O、原生 filesystem 客户端与 blob 客户端
- ✨ 面向 AI 全流程的工作负载支持：数据准备、dataloader 随机读取、并行 checkpoint、KVCache 推理缓存
- ✨ vnext 分支新增纠删码（EC）支持与直连 chunk API 的专用 KVCache 客户端 SDK
- 👥 适合谁：AI 训练与推理平台的基础设施工程师、分布式存储与高性能计算开发者。

`C++` · Fork 1,273

### 7. [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) — ⭐ 78,344（今日 +137）

> LLM 驱动的多市场自选股分析系统，每日自动生成决策仪表盘并推送到常用 IM。

这是一套基于大模型的股票分析系统：你只需给出自选股代码，它就会把行情、K 线与技术指标、新闻公告、基本面数据聚合起来，让 AI 输出包含核心结论、评分、趋势、买卖点位、风险警报、催化因素和操作清单的决策报告，并推送到企业微信、飞书、Telegram、Discord、Slack 或邮箱。使用时无需服务器：Fork 仓库后配好模型 Key、推送渠道和 STOCK_LIST，即可用 GitHub Actions 零成本定时运行；也支持 Docker、本地定时任务与 FastAPI 服务，还有 Web/桌面工作台可手动分析、翻历史报告、做回测。

- ✨ AI 决策报告：核心结论、评分、趋势、买卖点位、风险警报、催化因素与操作检查清单一次给全
- ✨ 多市场数据聚合：覆盖 A股、港股、美股、日股、韩股、台股和 ETF 的行情、K 线、技术指标、新闻、公告与基本面
- ✨ Web / 桌面工作台：手动分析、任务进度、历史报告、完整 Markdown、回测、持仓与配置管理，支持浅色/深色主题
- ✨ Agent 策略问股：多轮追问，内置均线、缠论、波浪、趋势、热点、事件、成长、预期等 15 种策略，Web/Bot/API 均可调用
- ✨ 智能导入与补全：支持图片、CSV/Excel、剪贴板导入自选股，股票代码/名称/拼音/别名自动补全
- ✨ 自动化与推送：GitHub Actions、Docker、本地定时任务、FastAPI 服务，推送到企业微信/飞书/Telegram/Discord/Slack/邮件
- 👥 适合谁：适合跟踪 A股、港股、美股等多市场的个人投资者，以及想低成本搭自选股日报的开发者。

`Python` · Fork 60,298 · 🔗 [官网](https://dsa.zhulinsen.tech)

### 8. [MengTo/Skills](https://github.com/MengTo/Skills) — ⭐ 12,690（今日 +505）

> 为 Codex、Claude Code 等 AI 编程 Agent 准备的设计与游戏开发技能库。

这是 DesignCode 作者开源的一套 Agent Skills：每个技能都是一个 SKILL.md 文件，你把它和想做的页面或场景一起交给 Codex、Claude Code、Cursor 等编程 Agent，Agent 就能照着复现出对应的效果。技能来自作者真实做过的落地页、3D 场景和游戏，覆盖网页交互、Three.js 三维场景、游戏开发与工作流四大类。例如雨滴落在玻璃按钮上、悬停时墨迹显现、粒子消散、程序化地牢、Boss 连招等，部分技能还附带可运行的示例场景和代码。

- ✨ 网页交互类技能：3D 机器人跟随光标扫描界面、玻璃控件滴水、水墨风景逐笔显现等落地页效果
- ✨ Three.js 3D 技能：悬停粒子消散、交互式地形图、无尽摩托骑行的视差、滚动控制鱼眼变焦
- ✨ 场景精细制作技能：赛博朋克房间打光、3D 书本翻页不变形、游戏卡带 360° 检视、复古主机建模、站牌动态切换
- ✨ 游戏开发技能：Boss 战设计、从短视频提取动作做动画、程序化地牢生成、法术 VFX、角色分件绑定、像素游戏
- ✨ 真实感迭代：按同一场景反复运行、对比帧画面并修正，检查相机、光照、雨、树和水的变化
- ✨ 配套工作流：生成私有 HISTORY.md 记录提示词与修正，再把项目过程规划成五章节的 YouTube 教程脚本
- 👥 适合谁：使用 AI 编程 Agent 做设计稿的前端、创意开发者、Three.js 学习者和独立游戏制作者。

`HTML` · Fork 1,367 · 🔗 [官网](https://designcode.io)

### 9. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) — ⭐ 6,742（今日 +3,282）

> NVIDIA 开源的计算机使用 Agent 研究工具包，在隔离虚拟机上跑桌面、浏览器和终端任务

一个面向 AI Agent 安全研究的实验工具包：目标虚拟机和 Agent 运行环境完全分开，Agent 在 OpenShell 沙箱里通过 HTTPS 控制远端 VM 的屏幕、浏览器和终端。你用 CLI 创建 VM、启动沙箱、指定模型端点并下发任务，模型供应商凭证不会进入沙箱。任务结束后可以回看录制的动作、中间状态和结果，也能接收工具审批请求。支持从一条终端并行编排多台 VM、多个沙箱和多个任务。

- ✨ 命令行统一编排，一条终端可并行驱动多台 VM、多个沙箱和多组任务
- ✨ 覆盖桌面 GUI、浏览器、终端三类工具，适用于图形界面与命令行混合的工作流
- ✨ 基于 NVIDIA OpenShell 的隔离沙箱，对文件系统和网络访问做运行时策略控制
- ✨ 凭证分离：模型请求由 CLI 路由器转发，供应商密钥不会暴露给沙箱内的 Agent
- ✨ 支持工具调用审批与人工介入，可随时查看日志、响应输入请求并控制任务执行
- ✨ 规划、执行、评估三个阶段可分别指定不同模型，并完整记录动作与结果用于失败分析
- 👥 适合谁：研究 AI Agent 安全性与可靠性的研究者、评测人员，以及需要隔离环境验证自动化任务的开发者

`Python` · Fork 656 · 🔗 [官网](https://docs.nvidia.com/noca/docs/overview)

### 10. [RinDig/icm-architect](https://github.com/RinDig/icm-architect) — ⭐ 14,581（今日 +385）

> ICM 架构技能：把流程、想法或问题设计成文件夹即架构的 agent 工作区

icm-architect 是一个 Agent Skill，遵循开放的 Agent Skills 格式，在 Codex、Gemini CLI、Claude Code、Cursor 等任何读取 SKILL.md 的 agent 中都能用。它用结构代替编排代码：编号文件夹承载顺序，层级承载上下文范围，纯 markdown 承载状态，一个 agent 在正确时机读正确文件，就能完成过去需多 agent 框架才能做的事，人也能随时打开文件夹看到系统状态。它有两种模式：Build 从你对工作的描述中提取已有结构（阶段、检查点、稳定部分与每次运行部分），选出形态，并搭建最小工作区；Restructure 审计现有文件夹，把文件分类为 catalog、contract、factory、product、dead，找出引用关系，提出迁移方案，待批准后迁移并校验。装好后对 agent 说“ICM this”即可。

- ✨ Build 模式：从工作描述中提取阶段与检查点，自动搭建最小 ICM 工作区
- ✨ Restructure 模式：审计现有文件夹或 repo，分类每个文件并给出待批准的迁移映射
- ✨ 三种基本构件（sequence 序列、shelf 架、catalog 目录）组合出 Pipeline、Record library、Knowledge bundle、Context map、System map 等可嵌套形态
- ✨ 每步以 check 收尾，由人、脚本或小模型把关，防止错误在下一步被放大
- ✨ walk test 校验：无记忆的 agent 仅凭文件即可定位、行动并汇报状态
- ✨ 内置可选 Python 脚本：校验链接与输入路径、把工作区画成交互图、生成索引、核对引文与来源
- 👥 适合谁：使用 Claude Code、Codex、Cursor 等 agent 工具，想把流程或项目结构化为可读工作区的开发者

`Python` · Fork 1,206


## 🚀 Show HN 今日新品

[Supergif – Rethinking GIF compression 38 years later](https://news.ycombinator.com/item?id=50950997) · ⬆️ 181 · 💬 48

> Show HN：Supergif 重新思考 GIF 压缩，38 年后推出新方案，获 181 分讨论。


## 🧡 Product Hunt 今日榜

[Lake Browser](https://www.producthunt.com/products/lake-browser) · Product Hunt

> Lake Browser：iPhone 上的私密浏览器，数据与 AI 全部留在设备本地。

[Raycast Agents](https://www.producthunt.com/products/raycast) · Product Hunt

> Raycast Agents 在同一个 Mac 应用里运行 Claude Code 和 Codex。

[Year of Travel](https://www.producthunt.com/products/year-of-travel) · Product Hunt

> Product Hunt 今日新品 Year of Travel：把你的全年旅行轨迹绘制在地球仪上。

[Add to Sheets for Chrome](https://www.producthunt.com/products/add-to-sheets) · Product Hunt

> Add to Sheets for Chrome 让你无需切换标签页，即可把内容保存到 Google Sheets。

[Descript Expand Frame & Erase](https://www.producthunt.com/products/descript) · Product Hunt

> Descript 新推出 Expand Frame & Erase 功能，可重新构图并去除视频中的物体，无需重拍。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了个 App，把 iPhone 相机控制键变成 7 个快捷指令的选择器（开发者自荐）](https://www.v2ex.com/t/1266649) · 💬 0 回复

> 开发者自荐一款 App，把 iPhone 相机控制键变成 7 个快捷指令的选择器。

[MFlare: 在菜单栏里监控你的 Cloudflare \[送 v2 专属折扣\]](https://www.v2ex.com/t/1266646) · 💬 0 回复

> MFlare 是一款可在菜单栏实时监控 Cloudflare 的 Mac 工具，V2EX 用户可享受专属折扣。

[开源了一个面向企业内网的 AI Agent 桌面端，刚发 v0.1.0，求拍砖](https://www.v2ex.com/t/1266628) · 💬 0 回复

> 开发者开源了面向企业内网的 AI Agent 桌面端，刚发布 v0.1.0，邀请大家批评指正。

[拿闲置的 Google Flow 额度做了部短片《最后一次编译》，致所有还在思考的程序员](https://www.v2ex.com/t/1266624) · 💬 3 回复

> 独立开发者用闲置的 Google Flow 额度制作短片《最后一次编译》，献给仍在思考的程序员。

[开源两份 AI 元数据注册表：@agent-nota/agents 与 @agent-nota/providers](https://www.v2ex.com/t/1266623) · 💬 0 回复

> 独立开发者开源 AI 元数据注册表 @agent-nota/agents 和 @agent-nota/providers 两份。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 给编码 Agent 用的动效设计技能，把一句需求变成带可编辑源码的发布短片。 | `TypeScript` | 9,414 | +1,926 |
| 2 | [NVIDIA/garak](https://github.com/NVIDIA/garak) | NVIDIA 开源的 LLM 漏洞扫描器，像 nmap 一样给大模型做红队测试 | `Python` | 12,099 | +678 |
| 3 | [scenario-labs/skills](https://github.com/scenario-labs/skills) | 让 AI 编程 Agent 通过 Scenario MCP 产出生产级图像、视频、音频与 … | `Python` | 5,847 | +115 |
| 4 | [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) | 把老 Echo 智能屏刷成 Alpine Linux，做本地 Home Assistant… | `Go` | 1,824 | +159 |
| 5 | [anomalyco/rune](https://github.com/anomalyco/rune) | Rust 原生 GPU 渲染 UI 框架，自带渲染器、文本、布局与弹簧动画 | `Rust` | 13,688 | +221 |
| 6 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 面向 AI 训练与推理的高性能分布式文件系统，用 SSD 与 RDMA 构建共享存储层。 | `C++` | 11,787 | +396 |
| 7 | [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | LLM 驱动的多市场自选股分析系统，每日自动生成决策仪表盘并推送到常用 IM。 | `Python` | 78,344 | +137 |
| 8 | [MengTo/Skills](https://github.com/MengTo/Skills) | 为 Codex、Claude Code 等 AI 编程 Agent 准备的设计与游戏开发技… | `HTML` | 12,690 | +505 |
| 9 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | NVIDIA 开源的计算机使用 Agent 研究工具包，在隔离虚拟机上跑桌面、浏览器和终端… | `Python` | 6,742 | +3,282 |
| 10 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | ICM 架构技能：把流程、想法或问题设计成文件夹即架构的 agent 工作区 | `Python` | 14,581 | +385 |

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
