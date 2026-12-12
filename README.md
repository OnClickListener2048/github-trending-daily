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

# 🔥 GitHub 每日 Trending · 2026-12-12

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) — ⭐ 15,367（今日 +223）

> 一个可自托管的 AI 同事工作空间，每个 Bot 拥有独立浏览器、文件与工具，兼容任意 AG-UI 智能体。

OpenBot 是 CopilotKit（AG-UI 协议作者）开源的模块化 AI 同事工作台。它给每个 Bot 一台自己的“电脑”：浏览器、文件和工具，让 AI 真正动手完成任务，而不是只回一段文字。关键在于：每个动作在执行前先被决定、执行后被记录，敏感操作会停下来等你批准，你也可以随时接管。模型可选 OpenAI、Claude、Gemini 或任意 OpenAI 兼容端点，已有智能体可通过 AG-UI 接入。上手很简单：Mac/Windows 安装包双击即用，内置前端加 Docker 后端，无需终端；团队场景可跑 Kubernetes 或等 Business 版。

- ✨ 每个 Bot 拥有独立的浏览器、文件系统和工具，像真人同事一样操作电脑
- ✨ 动作执行前先规划决策、执行后全程留痕记录，支持审批与人工接管
- ✨ 模型自由选择：OpenAI、Claude、Gemini 或自托管 OpenAI 兼容端点
- ✨ 通过 AG-UI 协议接入你已有的智能体，不同技术栈的 agent 可同处一个工作区
- ✨ 桌面端一键安装（Apple silicon / Intel Mac、Windows x64），内置 Docker 后端，无需开发者工具
- ✨ 支持从源码运行与 Kubernetes 部署，数据与基础设施完全自持
- 👥 适合谁：需要让 AI 真正动手干活、又要求权限审批与审计留痕的开发者、技术团队和注重数据自主的企业。

`TypeScript` · Fork 1,990 · 🔗 [官网](https://open.bot)

### 2. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) — ⭐ 9,315（今日 +1,638）

> 聚合并子、里番、JAV、音声、小说与游戏的跨平台成人内容客户端

HentaiPark 是一个 18+ 的第三方内容聚合客户端，自己不托管资源，把分散在多个站点的本子、里番、JAV、视频、小说、音声和游戏收进一个界面。找内容可在「发现」按分类浏览或跨站搜索，粘贴链接、番号也能直达作品；看到一半退出，下次从「继续看」接着读，新章节在「收藏 → 更新」里等；需要登录或代理的站点在「我的 → 站点 / 网络」配置。目前只有 Android 手机版经过真机打磨、适合日常使用，平板、iOS、Windows 和 Web 端仍处于原型验证阶段。

- ✨ 跨站检索：按二次元/三次元与媒体类型筛选多站搜索，粘贴链接或番号直达作品，另可浏览本子、里番与 JAV 榜单、用图片反搜作品线索
- ✨ 阅读与观看：吃瓜图文与视频、漫画滚动/翻页/双页阅读、视频选集倍速与续播、小说书签标注与朗读
- ✨ 收藏与追更：分组整理收藏、保留阅读进度、查看新章节，订阅作者、频道与关键词
- ✨ 离线与导出：下载漫画、视频、音声、小说、帖子附件和游戏资源，导入导出 CBZ，已完成图集章节导出 PDF
- ✨ 翻译与过滤：翻译标题、章节名、简介、标签、评论、正文、文本字幕和弹幕，并按标签屏蔽不想看的内容
- ✨ 隐私与备份：应用锁、无痕浏览、封面模糊及部分平台防截屏，备份收藏、进度、订阅与设置
- 👥 适合谁：想在手机上集中找资源、追更和离线保存的成年用户，目前以 Android 手机为主

`TypeScript` · Fork 975

### 3. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) — ⭐ 18,096（今日 +1,422）

> 开源推理引擎，把模型分散到 GPU、内存和 SSD，让普通 Mac 和 PC 也能跑大模型

Magnitude 是一个开源推理引擎，目标是把原本只有高端工作站才跑得动的大模型搬到日常电脑上。它把模型按专家分层放进 GPU 显存、系统内存和 NVMe SSD，并在生成每个 token 前预测、预取马上要用到的专家，所以显存装不下整个模型也能跑。安装包覆盖 macOS、Windows、Linux，也支持纯 CLI 和 Docker 部署；装好之后一鍵接入你已经在用的 agent 就能开始。

- ✨ 分层流式加载：共享层和热点专家放显存，次热专家放内存，其余放 SSD，按 token 预取上层
- ✨ 下载模型时在你实际使用的芯片上自动编译调优 kernel，并为每个模型配好最合适的投机解码 drafter
- ✨ 开箱即用：自动识别你的机器配置并推荐能跑的模型，不需要手写 flag 或手动调参
- ✨ 为并发 agent 设计，支持弹性 KV 显存和共享 prefix cache
- ✨ 一键对接 Pi、OpenCode、Hermes、Codex 等已有 agent
- ✨ 跨硬件跨平台：Apple Silicon、NVIDIA、AMD、Intel 或纯 CPU，macOS/Linux/Windows，桌面应用、headless CLI、Docker 任选
- 👥 适合谁：想在本地跑开源大模型的个人开发者、agent 用户，以及手上只有普通 Mac 或 PC 的人

`Rust` · Fork 1,535 · 🔗 [官网](https://magnitude.dev)

### 4. [Ray-lea/Argus](https://github.com/Ray-lea/Argus) — ⭐ 15,655（今日 +1,408）

> 用 Rust 与 GPUI 重写的 Windows 任务管理器，启动快、信息全，还能回看 30 天资源历史。

Argus 是面向 Windows 10/11 的现代任务管理器，直接调用系统原生接口，界面用 GPUI Kit 原生组件搭建，图表随屏幕刷新率连续流动。它针对系统任务管理器的几处不足：打开慢、切换页面和排序卡顿、性能曲线只看得到最近 60 秒、CPU 温度和磁盘健康都没有，查文件占用还得另开资源监视器。在 Argus 里，进程排序几乎没有等待感，顶部曲线同时给出最近一分钟的 CPU、内存、磁盘、网络与 GPU 负载，资源历史默认保留 30 天，可翻回任意时刻看当时哪个进程最吃资源。从 Releases 下载安装包，或到官网在线体验。

- ✨ 页面切换与排序 28–52 ms，冷启动约 739 ms，电脑繁忙时差距更明显
- ✨ 默认保留 30 天资源占用历史，可回看任意时刻最忙的进程
- ✨ 进程页顶部曲线实时展示最近一分钟 CPU、内存、磁盘、网络与 GPU 负载，随刷新率连续流动
- ✨ 硬件读数更全：CPU 温度（需开启内核传感器）与功耗、磁盘健康与 SMART 属性
- ✨ 内置排查工具：文件占用、端口与连接、资源泄漏提示，不必再借助资源监视器
- ✨ 原生支持 Windows 10/11 的 x64 与 ARM64，界面提供十余种语言，并有官网在线体验
- 👥 适合谁：适合 Windows 10/11 用户、开发者和需要排障的运维人员，尤其是嫌系统任务管理器慢、信息少的人。

`Rust` · Fork 517 · 🔗 [官网](https://argustask.com)

### 5. [realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) — ⭐ 6,708（今日 +442）

> Mochy Music 是一款开源、不收集数据的现代 Android 音乐播放器，目前仍在公测。

Mochy Music 是一款面向 Android 的开源音乐播放器，主打好看的界面和不追踪用户：README 明确写着它不收集你的数据，而且搜索、播放、歌词、下载这些核心功能都不需要登录账号。只有当你想把 YouTube Music 资料库同步过来，或从 Spotify、Apple Music 等平台导入歌单时，才需要登录。安装方式很直接：从 GitHub Releases 下载对应架构的 APK 安装包，覆盖安装即可升级且保留曲库；首次打开会走一遍引导，依次设置用户名、导入数据（可跳过）、进行模糊效果检查，之后就能开始听歌。应用内还会提示新版本，另有 F-Droid 变体，不带自更新权限和 Play 服务。项目处于 beta 阶段，作者坦承会有 bug 并欢迎反馈，完整文档在 mochy.fun/wiki。

- ✨ 无需账号即可搜索、播放、查看歌词和下载
- ✨ 可登录同步 YouTube Music 资料库
- ✨ 支持从 Spotify、Apple Music 等平台导入歌单
- ✨ 开源且不收集用户数据，隐私友好
- ✨ 提供 arm64、Universal、F-Droid 多种构建，支持应用内更新提示
- ✨ 支持 Android 8.0 及以上，Android 7 可非官方运行
- 👥 适合谁：适合注重隐私与界面观感、想找开源替代品的 Android 用户与音乐爱好者。

`Kotlin` · Fork 250 · 🔗 [官网](https://mochy.fun/)

### 6. [jub0t/Concat](https://github.com/jub0t/Concat) — ⭐ 26,707（今日 +379）

> 免费开源的跨平台视频编辑器，CapCut 替代品，所有处理（含 AI）都在本地完成。

Concat 是一个用 Rust 编写的免费开源视频编辑器，支持 macOS、Windows、Linux 和 Android。它想解决的是同类剪辑工具常见的限制：导出带水印、必须注册账号、订阅付费、素材要上传云端处理。Concat 把这些限制全部去掉：不加水印、不用登录、没有付费墙，字幕、语音分离、抠像等 AI 模型只需在设置里一次性下载，之后完全离线运行，视频文件始终留在本地磁盘上。日常剪辑所需的多轨剪切、关键帧、动画、特效、字幕、配音、4K 导出都内置其中，适合做短视频、教程、播客切片等。除图形界面外，还提供 MCP 服务器和 JSON-RPC API，让 AI 代理和脚本也能调用它剪视频。

- ✨ 自动生成字幕：按你说话的语言在本机识别，可设置样式并直接落到时间线
- ✨ 语音分离：从音乐或噪声环境中提取人声，也能把伴奏、人声分别调整到各自音量
- ✨ 语音克隆与文本转语音：使用免费的本地音色，或凭几秒录音克隆任意音色（桌面端）
- ✨ 背景移除、绿幕抠像与蒙版：自动抠出人物和物体，每个片段可叠加多个蒙版并各自设置模式和关键帧
- ✨ 关键帧动画与特效：位置、缩放、旋转、透明度、音量及特效参数均可打关键帧，内置曲线编辑器；提供 100+ 特效、滤镜、转场和 25 种音效
- ✨ 面向机器的接口：内置 MCP 服务器（concat --mcp）和 JSON-RPC API，可被 AI 代理或脚本调用完成剪辑
- 👥 适合谁：做 TikTok/Reels/Shorts、YouTube 视频、教程录屏和播客切片的创作者，以及希望用脚本或 AI 代理自动剪视频的开发者。

`Rust` · Fork 3,311 · 🔗 [官网](https://concatapp.com)

### 7. [serhii-londar/open-source-mac-os-apps](https://github.com/serhii-londar/open-source-mac-os-apps) — ⭐ 52,267（今日 +350）

> 一份收录 1418 款开源 macOS 应用的精选清单，覆盖 53 个分类

这是一个由社区维护的 macOS 开源应用索引，把 1418 款免费开源软件按 53 个分类整理好，从 AI、音频、浏览器一路到终端和窗口管理都有。每个条目都给出 GitHub 仓库链接、一句话说明和主要开发语言，方便按需检索，也方便判断技术栈。它解决的问题很直接：macOS 上究竟有哪些值得用的开源软件、去哪儿找。同时它也是一个对新手友好的贡献入口，配有 CONTRIBUTING.md 流程和 Telegram 频道，持续推送新增和热门应用，你还可以把自己发现或开发的项目提进去。

- ✨ 收录 1418 款应用、划分 53 个分类，每条包含 GitHub 链接、一句话简介和开发语言标签
- ✨ 覆盖 AI、音频、备份、区块链、浏览器、聊天、加密货币、数据库、下载器、图形、IDE、菜单栏、笔记、播放器、安全、终端、VPN、壁纸、窗口管理等大类
- ✨ 开发工具再细分为 Git、JSON 解析、Web 开发、iOS/macOS 等子类，编辑器细分 CSV、JSON、Markdown、TeX、文本
- ✨ 统计主流语言分布：Swift 793、TypeScript 236、Rust 206、JavaScript 145、Objective-C 102，原生与跨平台应用兼收
- ✨ 提供 GitHub Pages 网页版与 Telegram 频道，持续推送新上架和热门应用
- ✨ 开放的 CONTRIBUTING.md 贡献流程，任何人都能提交自己发现或开发的开源应用
- 👥 适合谁：刚换到 Mac、想找免费开源替代软件的开发者，以及想找项目练手、首次贡献开源的新手

`JavaScript` · Fork 3,712 · 🔗 [官网](https://serhii-londar.github.io/open-source-mac-os-apps/)

### 8. [aquamarine5/ChaoxingSignFaker](https://github.com/aquamarine5/ChaoxingSignFaker) — ⭐ 1,775（今日 +310）

> 一个开源的安卓应用，用于伪造学习通（超星）各类签到活动，被称为“随地大小签”。

ChaoxingSignFaker（随地大小签）是一个用 Kotlin 开发的 Android 应用，专门解决学习通签到形式太多、手动逐项操作麻烦的问题。装上它并登录账号后，你可以在应用内完成点击签到、位置签到、拍照签到、二维码签到、手势码与签到码签到、人脸识别签到，以及签到结束后的签退。它还支持一台设备登录并管理多个账号，从而给其他人代签；不过，签到码和手势码本身仍需要你自己拿到。项目要求 Android 8.0 及以上，不支持 iOS 与鸿蒙，采用 AGPLv3.0 许可，作者明确反对换皮、二次分发和商业化。

- ✨ 在单台设备上登录多个账号，并通过扫码或链接添加账号，从而为他人签到
- ✨ 可自定义当前位置，以完成位置签到
- ✨ 可从图库选择照片，以完成拍照签到
- ✨ 二维码签到：由一台现场设备扫码，理论上可为任意数量的用户完成签到
- ✨ 自动处理带滑动验证码的签到，并支持签到之后发布的签退
- ✨ 支持点击签到、手势签到、签到码签到、从群聊获取签到、自动获取人脸照片完成人脸识别签到，以及学习通校园定制版的签到
- 👥 适合谁：需要频繁应对学习通各种签到形式的学生，以及想用一台安卓手机帮同学代签的人。

`Kotlin` · Fork 125 · 🔗 [官网](http://cdn.aquamarine5.fun)

### 9. [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) — ⭐ 3,012（今日 +293）

> 一个 APK 把闲置安卓手机变成免 root 的家庭服务器，运行 Jellyfin、Immich、qBittorrent 等服务。

Homedroid 是一个 Kotlin 写的安卓应用，让抽屉里吃灰的旧手机重新上岗：装上 APK、启动服务器、浏览器打开 Web 控制台，就得到一个 7x24 在线的家庭服务器。它解决的是「想自托管又不想让台式机常年开机」的问题——手机本身有 CPU、Wi-Fi 和存储，功耗却低得多。全程不需要 root，也不需要 Termux，应用内置了服务模块管理、更新检查和健康监控，USB 硬盘和 microSD 卡可以直接挂成 NAS 存储。

- ✨ 应用模块化安装：在 Web 控制台或手机端一键部署 SSH、Caddy 网页托管、Jellyfin（支持硬件转码）、Immich 照片备份、qBittorrent、Home Assistant、Vaultwarden、Syncthing、aria2、Mosquitto MQTT 和 Minecraft Paper 服务器
- ✨ Web 控制台统一管理：查看服务器健康与实时指标、浏览模块库、检查更新并批量逐个升级过期应用
- ✨ 把 USB 硬盘和 microSD 卡挂载成家庭 NAS，用于文档、照片和备份，局域网内直接访问
- ✨ Direct Share 浏览器到浏览器的加密直传，支持来宾设备列表和大文件批量传输
- ✨ Homedroid Desktop 桌面伴侣：把手机变成待机时钟、MacroPads 按键面板和无线摄像头（含 Windows 虚拟摄像头）
- ✨ 内置本地 AI 能力，以及 Tailscale 等网络方案的兼容处理，适配 Android 9 及以上、包括 32 位机型
- 👥 适合谁：想低成本自托管文件、影音和照片备份的个人玩家，手里有闲置安卓手机的人，以及需要轻量内网 Web 应用的小团队。

`Kotlin` · Fork 253 · 🔗 [官网](https://sudiptacmd.github.io/homedroid/)

### 10. [spin311/epic-free-games-claim](https://github.com/spin311/epic-free-games-claim) — ⭐ 991（今日 +262）

> 浏览器扩展，定时自动领取五大平台的免费游戏，无需服务器

Free Game Claimer 是一个 Chrome / Firefox 扩展，用来解决「免费游戏限时、总是忘记领」的问题：它按照你设定的周期自动检查 Epic Games Store、Steam、GOG、IndieGala 和 Prime Gaming，把你已登录账号能领的免费游戏直接加进库。使用门槛很低，不用装 Node 或 Docker，不用跑服务器：只要在同一个浏览器里登录各商店，打开弹窗勾选商店和检查频率即可，安装 30 分钟后会首次运行。它复用浏览器现有登录会话，不接触密码，没有统计和跟踪，设置只存在本地。

- ✨ 灵活的检查计划：浏览器启动时检查，或每 1 / 6 / 12 小时、每天指定时间检查一次，也可在弹窗里点「立即领取」马上跑一遍
- ✨ Epic Games Store：领取每周免费游戏、100% 折扣促销，以及 Android / iOS 免费手游（iOS 仅限欧盟地区）
- ✨ Steam：领取 free-to-keep 游戏，并可按最低好评率过滤，避免把评价太差的游戏塞进库
- ✨ GOG 赠送游戏与 IndieGala 免费品，还会替你转每日 Wheel of Fortune，转盘赢到的 Steam key 自动激活
- ✨ Prime Gaming：领取 offers，并自动把兑换码在 Amazon Games、Epic、GOG、Microsoft Store 或 Legacy Games 上兑换（需 Amazon Prime）
- ✨ 列出当前与即将上线的免费游戏并按商店筛选；未能自动兑换的码会留在弹窗里供复制，同时显示各商店登录状态、解释报错，可直接从弹窗向 GitHub 提交问题反馈
- 👥 适合谁：同时在多个平台领免费游戏、不想每天手动逐个点开的玩家

`TypeScript` · Fork 49


## 🚀 Show HN 今日新品

[I found a dead Microsoft URL on a $3 shirt and registered it](https://news.ycombinator.com/item?id=50799160) · ⬆️ 552 · 💬 114

> 开发者在3美元的T恤上发现一条失效的微软网址，并把它注册了下来。

[I built a retro game console for my kids](https://news.ycombinator.com/item?id=50838363) · ⬆️ 319 · 💬 80

> 一位开发者在 Show HN 分享为孩子自制的复古游戏机，获 319 分、80 条评论热议。


## 🧡 Product Hunt 今日榜

[SoloRiff](https://www.producthunt.com/products/soloriff) · Product Hunt

> SoloRiff 是一款 AI 销售代理，能寻找客户、进行产品演示并促成成交。

[Wenya](https://www.producthunt.com/products/wenya) · Product Hunt

> Wenya 让你直接在聊天中找出所有人都合适的时间。

[Tabifai](https://www.producthunt.com/products/tabifai) · Product Hunt

> Tabifai 发布：AI 能自动构建并修复网页爬虫，简化数据采集流程。

[GPT-6.3 Astra](https://www.producthunt.com/products/openai) · Product Hunt

> OpenAI 发布旗舰模型 GPT-6.3 Astra，可看、可听，并能连续工作数小时。

[Pocket Clear](https://www.producthunt.com/products/pocket-clear-2) · Product Hunt

> Pocket Clear 登上 Product Hunt，主打 5 秒快速记账的极简支出追踪工具。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[做了个小工具：看清照片里哪段隐藏数据让 Instagram 打上「AI info」标签，并在浏览器里清掉](https://www.v2ex.com/t/1264193) · 💬 0 回复

> 做了个小工具：看清照片里哪段隐藏数据让 Instagram 打上「AI info」标签，并在浏览器里清掉

[分享一个开源的 AutoCAD 风格 CAD 工具，支持浏览器在线使用和 AI Agent 自动化](https://www.v2ex.com/t/1264192) · 💬 0 回复

> 开发者分享开源 AutoCAD 风格 CAD 工具，支持浏览器在线使用与 AI Agent 自动化。

[群晖 NAS 勒索：强口令+RAID+本地备份全失效之后，我把家里网络重构成微缩企业级](https://www.v2ex.com/t/1264175) · 💬 3 回复

> 群晖 NAS 勒索：强口令+RAID+本地备份全失效之后，我把家里网络重构成微缩企业级

[找副业 - 副业平台大全](https://www.v2ex.com/t/1264166) · 💬 0 回复

> 独立开发者整理发布「找副业」副业平台大全，汇总各类副业渠道与资源。

[一款产品反馈、路线图与客户支持工具 Featureship](https://www.v2ex.com/t/1264165) · 💬 0 回复

> 独立开发者推出 Featureship，一款集产品反馈、路线图与客户支持于一体的工具。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | 一个可自托管的 AI 同事工作空间，每个 Bot 拥有独立浏览器、文件与工具，兼容任意 A… | `TypeScript` | 15,367 | +223 |
| 2 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 聚合并子、里番、JAV、音声、小说与游戏的跨平台成人内容客户端 | `TypeScript` | 9,315 | +1,638 |
| 3 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 开源推理引擎，把模型分散到 GPU、内存和 SSD，让普通 Mac 和 PC 也能跑大模型 | `Rust` | 18,096 | +1,422 |
| 4 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | 用 Rust 与 GPUI 重写的 Windows 任务管理器，启动快、信息全，还能回看 … | `Rust` | 15,655 | +1,408 |
| 5 | [realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) | Mochy Music 是一款开源、不收集数据的现代 Android 音乐播放器，目前仍在… | `Kotlin` | 6,708 | +442 |
| 6 | [jub0t/Concat](https://github.com/jub0t/Concat) | 免费开源的跨平台视频编辑器，CapCut 替代品，所有处理（含 AI）都在本地完成。 | `Rust` | 26,707 | +379 |
| 7 | [serhii-londar/open-source-mac-os-apps](https://github.com/serhii-londar/open-source-mac-os-apps) | 一份收录 1418 款开源 macOS 应用的精选清单，覆盖 53 个分类 | `JavaScript` | 52,267 | +350 |
| 8 | [aquamarine5/ChaoxingSignFaker](https://github.com/aquamarine5/ChaoxingSignFaker) | 一个开源的安卓应用，用于伪造学习通（超星）各类签到活动，被称为“随地大小签”。 | `Kotlin` | 1,775 | +310 |
| 9 | [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) | 一个 APK 把闲置安卓手机变成免 root 的家庭服务器，运行 Jellyfin、Imm… | `Kotlin` | 3,012 | +293 |
| 10 | [spin311/epic-free-games-claim](https://github.com/spin311/epic-free-games-claim) | 浏览器扩展，定时自动领取五大平台的免费游戏，无需服务器 | `TypeScript` | 991 | +262 |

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
