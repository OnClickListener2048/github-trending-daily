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

# 🔥 GitHub 每日 Trending · 2026-12-07

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [jesdga95/basalt](https://github.com/jesdga95/basalt) — ⭐ 3,657（今日 +304）

> 为 NVIDIA Blackwell 优化的本地 LLM 推理引擎，能把 MoE 专家权重卸载到内存

Basalt 是一个跑在自己机器上的大模型推理引擎，专为 NVIDIA Blackwell（sm_120）显卡调优。它解决的核心问题是：MoE 模型太大，显存装不下所有专家权重。Basalt 把放不进 VRAM 的专家留在系统内存里，显存够的话还能跨多张卡做 peer 模式。它支持 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Gemma 4、GLM-5.3-Flash 等十余款模型，服务端直接说 OpenAI 和 Anthropic 的 API，自带流式输出的 Web UI。用起来是先按 -DBASALT_MODELS 编译出需要的模型，从 Hugging Face 下载 .basalt 权重包，写一份 basalt_config.json 指定模型路径、GPU 编号和 kv 精度，然后 bin/basalt serve 起服务。

- ✨ MoE 专家卸载：把 VRAM 装不下的专家权重放到系统内存，可配置多 GPU peer 模式
- ✨ 一份代码覆盖十余款模型：Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Gemma 4、GLM-5.3-Flash 等
- ✨ 服务端兼容 OpenAI 与 Anthropic API，自带 Web 前端，回复流式输出
- ✨ 长上下文：多数模型 262K 到 1M，Qwen3.8-Flash-Next 可借 YaRN 再拉长，KV cache 支持 int8
- ✨ 内置各模型的 drafter（MTP、DFlash 2、DSpark、DFly2 等）做投机解码加速
- ✨ 多平台支持：Linux x86-64、Windows x64、DGX Spark / GB10 的 Arm64，以及 RTX Spark 笔记本（Windows on Arm）
- 👥 适合谁：手里有 Blackwell 显卡或 DGX Spark、想在本地跑大 MoE 模型的开发者与研究者

`C++` · Fork 689 · 🔗 [官网](https://basalt.jgulfo.com)

### 2. [RinDig/icm-architect](https://github.com/RinDig/icm-architect) — ⭐ 7,728（今日 +2,723）

> ICM 架构技能：把流程、想法或问题设计成文件夹即架构的 agent 工作区

icm-architect 是一个 Agent Skill，遵循开放的 Agent Skills 格式，在 Codex、Gemini CLI、Claude Code、Cursor 等任何读取 SKILL.md 的 agent 中都能用。它用结构代替编排代码：编号文件夹承载顺序，层级承载上下文范围，纯 markdown 承载状态，一个 agent 在正确时机读正确文件，就能完成过去需多 agent 框架才能做的事，人也能随时打开文件夹看到系统状态。它有两种模式：Build 从你对工作的描述中提取已有结构（阶段、检查点、稳定部分与每次运行部分），选出形态，并搭建最小工作区；Restructure 审计现有文件夹，把文件分类为 catalog、contract、factory、product、dead，找出引用关系，提出迁移方案，待批准后迁移并校验。装好后对 agent 说“ICM this”即可。

- ✨ Build 模式：从工作描述中提取阶段与检查点，自动搭建最小 ICM 工作区
- ✨ Restructure 模式：审计现有文件夹或 repo，分类每个文件并给出待批准的迁移映射
- ✨ 三种基本构件（sequence 序列、shelf 架、catalog 目录）组合出 Pipeline、Record library、Knowledge bundle、Context map、System map 等可嵌套形态
- ✨ 每步以 check 收尾，由人、脚本或小模型把关，防止错误在下一步被放大
- ✨ walk test 校验：无记忆的 agent 仅凭文件即可定位、行动并汇报状态
- ✨ 内置可选 Python 脚本：校验链接与输入路径、把工作区画成交互图、生成索引、核对引文与来源
- 👥 适合谁：使用 Claude Code、Codex、Cursor 等 agent 工具，想把流程或项目结构化为可读工作区的开发者

`Python` · Fork 699

### 3. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — ⭐ 160,104（今日 +606）

> 一个为 AI 编程助手注入设计智能的 Skills 工具，让 AI 生成的界面达到专业 UI/UX 水准。

UI UX Pro Max 是一套提供给 AI 编程助手（如 Claude、Cursor 等支持 skills 的 Agent）使用的设计智能技能包。它解决的问题很直接：AI 会写代码，但做出来的界面常常难看、配色混乱、布局业余。这个项目内置了 194 条推理规则和 80 种可检索的 UI 风格，当你要做某个产品或页面时，AI 会基于这些规则推理出合适的设计系统——包括布局模式、配色、字体、组件规范和交互细节，而不只是凭感觉写 CSS。它支持多平台与多框架（Web、移动端等），通过 npm 包 ui-ux-pro-max-cli 安装接入，v2.0 的核心是 Design System Generator，能在几秒内根据项目需求生成一套完整、量身定制的设计方案。

- ✨ Design System Generator：根据项目需求自动推理并生成完整设计系统，含布局模式、配色、字体与组件规范
- ✨ 194 条设计推理规则，覆盖转化率优化、信任感营造、CTA 布局等实际设计决策
- ✨ 80 种可检索 UI 风格库，让 AI 能按产品调性挑选并落地统一视觉风格
- ✨ 面向多平台、多框架的 UI/UX 支持，不局限于单一前端技术栈
- ✨ 以 AI Skill 形式集成进开发流程，在编码时直接产出专业级界面，而非事后返工
- ✨ 通过 npm CLI 快速安装接入，并配有官方网站与多语言文档（含简体/繁体中文等十余种语言）
- 👥 适合谁：适合用 AI 辅助写前端但苦于界面不够专业的开发者、独立开发者和快速做原型的团队。

`Python` · Fork 16,843 · 🔗 [官网](https://www.uupm.cc/)

### 4. [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes) — ⭐ 6,168（今日 +480）

> 用 Rust 代码渲染视频的框架，主打 AI 友好、实时预览和极速渲染

fframes 是一个用代码渲染视频的框架，它不是让你手写几千行动画代码,而是把每帧画面抽象成一棵由 Rust 函数返回的 SVG 树，用 svgr! 宏声明式地写出来。它要解决的是程序化视频制作中迭代太慢的问题：给 AI agent 快速改代码的余地、给你可用的实时预览，以及官方称比 Remotion 快 30 倍以上的渲染速度。上手方式是先跑 npx skills add https://fframes.studio 给你的 AI agent 装上技能，然后描述想要的效果，再基于生成代码反复迭代。

- ✨ 每一帧都是一个 SVG 树，用 svgr! 宏在 Rust 里直接声明画面元素与属性，所见即代码
- ✨ timeline! 时间轴宏：按秒定义关键帧与 Easing 缓动，frame.animate 把时间映射成 transform 等属性
- ✨ 渲染速度是核心卖点，官方称在同类方案中行业最快、比 Remotion 快 30 倍以上
- ✨ 面向 AI agent 的工作流：用 npx skills add 安装技能后，让 agent 生成并迭代视频代码
- ✨ 对实时预览友好，改一行就能快速看到结果，适合高频调整构图与节奏
- ✨ 进阶能力齐全：AudioMap 音频映射（示例里做音频可视化、按节拍排布）、3D 动画（机械臂示例）、着色器与像素物体效果
- 👥 适合谁：想用代码或 AI 批量生产视频的开发者、动效工程师，以及要做发布片和技术演示的团队

`Rust` · Fork 191 · 🔗 [官网](https://fframes.studio/)

### 5. [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) — ⭐ 1,485（今日 +286）

> 一个 APK 把闲置安卓手机变成免 root 的家庭服务器，运行 Jellyfin、Immich、qBittorrent 等服务。

Homedroid 是一个 Kotlin 写的安卓应用，让抽屉里吃灰的旧手机重新上岗：装上 APK、启动服务器、浏览器打开 Web 控制台，就得到一个 7x24 在线的家庭服务器。它解决的是「想自托管又不想让台式机常年开机」的问题——手机本身有 CPU、Wi-Fi 和存储，功耗却低得多。全程不需要 root，也不需要 Termux，应用内置了服务模块管理、更新检查和健康监控，USB 硬盘和 microSD 卡可以直接挂成 NAS 存储。

- ✨ 应用模块化安装：在 Web 控制台或手机端一键部署 SSH、Caddy 网页托管、Jellyfin（支持硬件转码）、Immich 照片备份、qBittorrent、Home Assistant、Vaultwarden、Syncthing、aria2、Mosquitto MQTT 和 Minecraft Paper 服务器
- ✨ Web 控制台统一管理：查看服务器健康与实时指标、浏览模块库、检查更新并批量逐个升级过期应用
- ✨ 把 USB 硬盘和 microSD 卡挂载成家庭 NAS，用于文档、照片和备份，局域网内直接访问
- ✨ Direct Share 浏览器到浏览器的加密直传，支持来宾设备列表和大文件批量传输
- ✨ Homedroid Desktop 桌面伴侣：把手机变成待机时钟、MacroPads 按键面板和无线摄像头（含 Windows 虚拟摄像头）
- ✨ 内置本地 AI 能力，以及 Tailscale 等网络方案的兼容处理，适配 Android 9 及以上、包括 32 位机型
- 👥 适合谁：想低成本自托管文件、影音和照片备份的个人玩家，手里有闲置安卓手机的人，以及需要轻量内网 Web 应用的小团队。

`Kotlin` · Fork 126 · 🔗 [官网](https://sudiptacmd.github.io/homedroid/)

### 6. [realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) — ⭐ 4,437（今日 +271）

> Mochy Music 是一款开源、不收集数据的现代 Android 音乐播放器，目前仍在公测。

Mochy Music 是一款面向 Android 的开源音乐播放器，主打好看的界面和不追踪用户：README 明确写着它不收集你的数据，而且搜索、播放、歌词、下载这些核心功能都不需要登录账号。只有当你想把 YouTube Music 资料库同步过来，或从 Spotify、Apple Music 等平台导入歌单时，才需要登录。安装方式很直接：从 GitHub Releases 下载对应架构的 APK 安装包，覆盖安装即可升级且保留曲库；首次打开会走一遍引导，依次设置用户名、导入数据（可跳过）、进行模糊效果检查，之后就能开始听歌。应用内还会提示新版本，另有 F-Droid 变体，不带自更新权限和 Play 服务。项目处于 beta 阶段，作者坦承会有 bug 并欢迎反馈，完整文档在 mochy.fun/wiki。

- ✨ 无需账号即可搜索、播放、查看歌词和下载
- ✨ 可登录同步 YouTube Music 资料库
- ✨ 支持从 Spotify、Apple Music 等平台导入歌单
- ✨ 开源且不收集用户数据，隐私友好
- ✨ 提供 arm64、Universal、F-Droid 多种构建，支持应用内更新提示
- ✨ 支持 Android 8.0 及以上，Android 7 可非官方运行
- 👥 适合谁：适合注重隐私与界面观感、想找开源替代品的 Android 用户与音乐爱好者。

`Kotlin` · Fork 194 · 🔗 [官网](https://mochy.fun/)

### 7. [Hao0321/Editkin](https://github.com/Hao0321/Editkin) — ⭐ 1,262（今日 +269）

> 本地优先、时间线可编辑、用结构化命令驱动 AI 剪辑的开源视频编辑器

Editkin 是一个本地优先的视频编辑器，核心是一条可编辑的时间线、一份共享的 EditGraph 编辑图，以及供给 AI 工具调用的结构化命令。它解决的是“让 AI 参与剪辑但不夺走编辑权”的问题：Codex、Claude Code 等 MCP 兼容代理读取 Video Autopilot Kit 的剪辑规则，检查素材后用 Editkin 的本地 MCP 工具生成、审计、应用并渲染一份可继续手工修改的 v4 剪辑计划，引擎负责执行，决策仍交给代理和用户。仓库是社区源码版，内置中性预设与合成的彩条演示素材，不含维护者的私有素材包、模型权重与签名凭据。

- ✨ 可编辑时间线与共享 EditGraph：素材拖入会吸附到剪辑锚点，片段可按帧微调
- ✨ 结构化 AI 命令：MCP 工具链支持 prepare、audit、apply、render 完整的 v4 计划流程，应用前会重新校验 Skill 契约是否变更
- ✨ Video Autopilot Kit 联动：代理侧提供剪辑规则与公开设计参考，Editkin 只做编辑引擎
- ✨ 运动预设：带柔化外缘的可编辑浮动画框、竖屏透视环绕，以及主画面后方双竖屏面板场景，通过 2.5D 透视平面实现
- ✨ 浏览器构建：可导入媒体、预览、编辑时间线，导出 EditGraph JSON，适合发到 GitHub Pages 让人试界面
- ✨ 桌面端补齐自动流程：语音转录与媒体分析依赖本地 Whisper 与 FFmpeg，视频渲染也需桌面版
- 👥 适合谁：想把 AI 代理接进自己剪辑流程的开发者、MCP 工具集成者，以及愿意读源码改工作流的视频创作者

`TypeScript` · Fork 167

### 8. [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) — ⭐ 8,823（今日 +242）

> 跑在你 Claude 或 ChatGPT 订阅里的开源外呼平台，从找客户到回信全流程

Sellbird（原 Harvey）是一个开源的对外销售外呼平台：它运行在你自己的机器上，直接使用你已有的 Claude 或 ChatGPT 订阅，不额外收取模型费用。它把一条完整的外呼流水线拆成可以单独执行的环节：找符合画像的公司、阅读官网判断购买信号、定位决策人、验证邮箱、逐封撰写个性化冷邮件、发送并处理回复。默认情况下，任何邮件都要经过你确认后才会发出。自 0.5 版起，它还能接入 Claude Code、Claude desktop 和 Codex：连接一次后，你在聊天里问一句“有什么需要我处理？”或“昨晚你做了什么？”，它就会用卡片汇报进展，点一下即可打开完整应用。

- ✨ 找公司：按你的客户画像搜索企业；数据来源可选 OpenStreetMap（免费）或你指定的付费数据源，付费搜索会先显示花费再执行
- ✨ 判断购买信号：读取每家公司的官网，找出你确认过的信号，比如没有在线预约、正在投广告、正在招聘某个岗位；这一步不调用模型、不产生费用
- ✨ 定位决策人并验证邮箱地址，避免把邮件发给错误的人或无效邮箱
- ✨ 为每个人单独撰写个性化冷邮件、发送并处理回复；默认全部进入待审批队列，不会自动发出
- ✨ 应用内包含 Today、Outbound、Inbound、People、Calendar、Numbers 和 Set up 七个板块，界面能适配手机，也能适配 agent 应用狭窄的侧边栏
- ✨ 可接入 Claude Code、Claude desktop 和 Codex，agent 使用受限的独立密钥，每次调用都有日志，并可一键切断；审批、发送、付费和恢复始终需要你手动点击
- 👥 适合谁：适合独立开发者、小团队创始人和需要自己做 B2B 冷启动的人；尤其适合要求数据留在本地、发送节奏由自己掌控的人。

`Python` · Fork 1,863 · 🔗 [官网](https://sellbird.ai)

### 9. [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) — ⭐ 92,688（今日 +221）

> 把423家AI提供商的免费额度聚合成一个OpenAI兼容端点的开源网关

OmniRoute 是一个 OpenAI 兼容的 AI 网关：它把几十家提供商的免费额度、你自己的付费 key，以及任何自定义 OpenAI 兼容端点，统统收进一个 /v1 接口后面。手撸免费层要对接几十个 SDK、记住几十套限流规则，还完全不知道额度剩多少——它替你解决这些：每个请求自动选路，某家触限就切下一家，所有配额都被跟踪并显示在 dashboard 上。密钥在本机加密保存。用 npm、Docker 或桌面二进制几分钟跑起来，然后把 Claude Code、Codex、Cursor、Cline、Copilot 的 base URL 指过来即可。MIT 开源，目录数据不设付费墙。

- ✨ 单一 OpenAI 兼容 /v1 端点聚合 423 家提供商（66 家带免费额度、284 个免费模型），同时可挂自有付费 key 与自定义端点
- ✨ 智能路由 + 配额感知自动故障转移，某家打到上限就无缝切到下一家，支持 22 种路由策略
- ✨ 免费额度账本：323 条免费目录行、30 个公开配额池，dashboard 实时显示已用与剩余 token
- ✨ 提示压缩（RTK + Caveman 叠加）平均省约 89%（15–95%），让同样的配额撑更久
- ✨ API key 本地加密存储，不经过第三方
- ✨ npm、Docker、macOS/Windows/Linux 二进制多路安装，开箱接入 Claude Code、Codex、Cursor、Cline、Copilot
- 👥 适合谁：想把多家免费额度叠起来用、又不想在几十个 SDK 和限流之间来回折腾的开发者

`TypeScript` · Fork 14,619 · 🔗 [官网](https://omniroute.online)

### 10. [donutbrowser/donutbrowser](https://github.com/donutbrowser/donutbrowser) — ⭐ 4,843（今日 +213）

> 开源反检测浏览器，为每个账号提供独立指纹、Cookie 与代理的隔离环境。

Donut Browser 是一个跨 macOS、Windows、Linux 的开源反检测浏览器（AGPL-3.0）。它要解决的是同一台设备上的多个账号被网站关联、一封号就连带全灭的问题：每个账号跑在独立 profile 里，各自拥有独立的指纹、Cookie 和代理，对外表现为不同的设备。指纹由 Chromium 分支 Wayfern 直接在引擎层写入，而不是靠页面脚本伪造，因此更难被识破。日常用法就是新建 profile、配好代理、分别登录，profile 列表中能直接看到运行状态、代理位置和实时流量；同时提供自动化与 AI Agent 接入能力，方便脚本化批量操作。

- ✨ 无限浏览器 profile，每个 profile 拥有独立指纹、Cookie 与代理，账号之间互不牵连
- ✨ 指纹由 Chromium 分支 Wayfern 在引擎层设置，不依赖注入页面脚本
- ✨ profile 列表实时展示启动状态、代理所在地区和实时流量
- ✨ 内置自动化与 AI Agent 支持，可用脚本驱动 profile 完成重复操作
- ✨ 覆盖 macOS、Windows、Linux 全平台，提供 dmg、exe、portable zip、deb、rpm、AppImage、Flatpak、Snap 多种安装包
- ✨ 支持 Homebrew、apt/dnf 软件源、Nix 安装，发布包附 SHA256SUMS.txt 校验，另有 main 分支 nightly 构建
- 👥 适合谁：需要在同一台机器上安全管理多个账号的运营、营销、测试人员，以及做浏览器自动化的开发者。

`Rust` · Fork 527 · 🔗 [官网](https://donutbrowser.com)


## 🚀 Show HN 今日新品

[A GUI for polishing the text your coding agent writes](https://news.ycombinator.com/item?id=50713581) · ⬆️ 237 · 💬 102

> Show HN 新品：一款图形界面工具，


## 🧡 Product Hunt 今日榜

[Featurebase](https://www.producthunt.com/products/featurebase) · Product Hunt

> Featurebase 将面向客户的所有工具整合到一个平台，方便统一管理。

[HippO](https://www.producthunt.com/products/hippo-3) · Product Hunt

> HippO 让你在手机上随时调用工作站的 AI 编程代理。

[Opaline](https://www.producthunt.com/products/rudel) · Product Hunt

> Opaline 为 Claude Code、Codex 和 Antigravity 提供本地分析功能。

[Virtual Audio Cable](https://www.producthunt.com/products/virtual-audio-cable) · Product Hunt

> Virtual Audio Cable 今日在 Product Hunt 发布，支持在 Windows 应用间录制、路由和混合音频。

[OpenBase by Afterfault](https://www.producthunt.com/products/openbase-by-afterfault) · Product Hunt

> Afterfault 发布 OpenBase，为 AI 智能体提供浏览器基础设施。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[除了发朋友圈，独立开发者还能去哪找第一批用户？](https://www.v2ex.com/t/1262818) · 💬 0 回复

> 独立开发者发帖探讨：除了发朋友圈，还能去哪里找到第一批用户。

[烧了百亿 token, 一行代码没写，我开源了一个前端监控平台 OpenRUM](https://www.v2ex.com/t/1262812) · 💬 0 回复

> 烧了百亿 token, 一行代码没写，我开源了一个前端监控平台 OpenRUM

[面向 AI 协作的原生自举语言 Qi：390 行 Python 种子直出 <1MB 双端编译器，0 GCC/LLVM/libc](https://www.v2ex.com/t/1262800) · 💬 0 回复

> 面向 AI 协作的原生自举语言 Qi：390 行 Python 种子直出 <1MB 双端编译器，0 GCC/LLVM/l…

[\[开源自荐\] GitStride: 开源的 Github Projects 原生 iOS/macOS 客户端，并增强 project item 随 pr 自动切换状态的能力](https://www.v2ex.com/t/1262798) · 💬 0 回复

> GitStride 是开源的原生 iOS/macOS GitHub Projects 客户端，支持项目条目随 PR 自动切换状态。

[Hugo 博客国内加速实践：移动端平均 LCP 从 1.3s 降到 0.6s](https://www.v2ex.com/t/1262785) · 💬 5 回复

> Hugo 博客通过国内加速实践，将移动端平均 LCP 从 1.3 秒降至 0.6 秒。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [jesdga95/basalt](https://github.com/jesdga95/basalt) | 为 NVIDIA Blackwell 优化的本地 LLM 推理引擎，能把 MoE 专家权重… | `C++` | 3,657 | +304 |
| 2 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | ICM 架构技能：把流程、想法或问题设计成文件夹即架构的 agent 工作区 | `Python` | 7,728 | +2,723 |
| 3 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 一个为 AI 编程助手注入设计智能的 Skills 工具，让 AI 生成的界面达到专业 U… | `Python` | 160,104 | +606 |
| 4 | [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes) | 用 Rust 代码渲染视频的框架，主打 AI 友好、实时预览和极速渲染 | `Rust` | 6,168 | +480 |
| 5 | [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) | 一个 APK 把闲置安卓手机变成免 root 的家庭服务器，运行 Jellyfin、Imm… | `Kotlin` | 1,485 | +286 |
| 6 | [realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) | Mochy Music 是一款开源、不收集数据的现代 Android 音乐播放器，目前仍在… | `Kotlin` | 4,437 | +271 |
| 7 | [Hao0321/Editkin](https://github.com/Hao0321/Editkin) | 本地优先、时间线可编辑、用结构化命令驱动 AI 剪辑的开源视频编辑器 | `TypeScript` | 1,262 | +269 |
| 8 | [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) | 跑在你 Claude 或 ChatGPT 订阅里的开源外呼平台，从找客户到回信全流程 | `Python` | 8,823 | +242 |
| 9 | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 把423家AI提供商的免费额度聚合成一个OpenAI兼容端点的开源网关 | `TypeScript` | 92,688 | +221 |
| 10 | [donutbrowser/donutbrowser](https://github.com/donutbrowser/donutbrowser) | 开源反检测浏览器，为每个账号提供独立指纹、Cookie 与代理的隔离环境。 | `Rust` | 4,843 | +213 |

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
