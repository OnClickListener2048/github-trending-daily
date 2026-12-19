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

# 🔥 GitHub 每日 Trending · 2026-12-19

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [php/php-src](https://github.com/php/php-src) — ⭐ 42,004（今日 +24）

> PHP 的官方解释器源码仓库，包含语言运行时、内置扩展与完整测试套件。

这是 PHP 解释器的官方源码仓库，也就是 PHP 语言本身：它是一门面向 Web 开发的通用脚本语言，从个人博客到全球访问量最大的网站都在运行它。仓库里不仅有虚拟机核心，还有大量内置扩展、构建系统和测试套件。实际使用时，普通用户可以走 windows.php.net 或包管理器安装预编译二进制；需要改代码或加扩展的开发者则通过 ./buildconf 生成 configure，再 ./configure（开发时建议加 --enable-debug）和 make 编译，用 make test 跑测试，最后 make install 安装。第三方扩展由 PIE 安装，旧的 PECL 已标记为弃用。代码采用 BSD-3-Clause 许可。

- ✨ 完整的 PHP 解释器源码，含核心运行时与全部内置扩展
- ✨ 标准构建流程：buildconf / configure / make，可切换开发调试与生产配置
- ✨ 自带大规模测试套件，make test 默认并行，可用 TEST_PHP_ARGS 或 TESTS 指定并发数与单个目录
- ✨ 扩展生态清晰：内置扩展开箱即用，第三方扩展通过 PIE（PHP Installer for Extensions）获取，旧 PECL 已弃用
- ✨ 跨平台支持：Windows 提供现成二进制（windows.php.net），Linux/macOS 可从源码构建
- ✨ 贡献流程规范：新功能需经 RFC 投票，Bug 修复可直接提 PR 并用 GH-NNNNNN 关联 issue
- 👥 适合谁：适合 PHP 核心贡献者、想修复或扩展 PHP 行为的开发者，以及需要从源码定制或嵌入式部署 PHP 的团队。

`C` · Fork 8,566 · 🔗 [官网](https://www.php.net)

### 2. [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) — ⭐ 4,094（今日 +68）

> 面向数据与 AI 的统一开放目录，用一套接口治理表、文件、模型、函数与 Agent 上下文。

Unity Catalog 是 LF AI & Data 基金会下的沙盒项目（Apache 2.0），提供一个开放、多模态的元数据目录与治理层：它让你用同一套 API 管理表格数据、非结构化文件、函数和 AI 模型，并审计和授权访问。它兼容 Apache Hive Metastore API 和 Apache Iceberg REST Catalog API。项目用 Java 实现，仓库自带可运行的 UC Server 和 uc 命令行工具；运行 build/sbt package 后，用 bin/start-uc-server 就能启动服务，用 bin/uc tab 浏览表，也支持用 docker compose up 启动。此外还有原型阶段的 Unity Ontology，为 AI Agent 提供受治理的业务知识上下文层。

- ✨ 统一目录：用单一接口治理、审计并保护表格数据、非结构化资产、AI 模型、函数、Agent 和 MCP
- ✨ 多格式支持：支持 Delta Lake、Apache Iceberg、Apache Hudi（通过 UniForm），以及 Parquet、JSON、CSV 等格式
- ✨ 开放 API 与开源实现：提供 OpenAPI 规范，并与 Hive Metastore API、Iceberg REST Catalog API 兼容，可被多种计算引擎读取
- ✨ Unity Ontology（1.0 原型）：包含 Pages 与 Typed Pages 业务建模、Pages 草稿与发布审核、RDF/OWL 导入导出、Domains 图谱 UI
- ✨ Snippets 与 Connectors：通过可扩展的 Python 连接器从 Wiki、术语表、Markdown 目录同步知识，并可提升为受治理的 Page
- ✨ 内置 MCP 端点：通过 Streamable HTTP 提供 ontology_search、ontology_get_asset_info、ontology_create_page 等 Agent 工具，并按调用者的表权限过滤返回内容
- 👥 适合谁：适合需要跨引擎、跨格式统一管理数据资产与 AI 资产，并构建 Agent 知识上下文的平台工程师、数据治理团队和 AI 应用开发者。

`Java` · Fork 761 · 🔗 [官网](https://unitycatalog.io/)

### 3. [fastrepl/anarlog](https://github.com/fastrepl/anarlog) — ⭐ 10,668（今日 +24）

> 本地优先、开源无机器人的AI会议记事本，Granola 的开源替代品

anarlog 是一个开源的 AI 会议记事本，直接采集本机音频来记录会议，不派任何机器人加入通话，也不出现在参会者列表里。转录可在本机完成（Apple Silicon 实时转录，或用内置 Whisper 批量转录），配合 Ollama、LM Studio 等本地模型，摘要和问答也能完全离线。笔记和转录记录存于本地 SQLite，录音是本地文件，导出 Markdown 也随时可用。使用自己的 API Key 或 OpenAI 兼容服务都可以，不使用本地模型时云端为可选；MIT 协议，桌面端用 Rust 与 GPUI 原生实现。

- ✨ 无机器人录音：直接捕获设备音频，不派机器人入会
- ✨ 本机转录：Apple Silicon 实时转录，以及 Apple Silicon、Windows、Linux 上使用内置 Whisper 批量转录
- ✨ 本地 SQLite 存储笔记与转录，并提供 Markdown 导出
- ✨ 自带 AI：使用自己的 API Key 或任意 OpenAI 兼容的本地服务器
- ✨ 云同步可选：本地录音和笔记无需账号，Pro 提供 CloudSync 与托管 AI
- ✨ 跨平台桌面端：macOS 15+、Linux（APT、AppImage、deb、Arch）、Windows x64（Beta）
- 👥 适合谁：需要隐私的会议记录用户与开发者：用 AI 做会议纪要，但不愿让机器人入会或上传录音的团队

`Rust` · Fork 889 · 🔗 [官网](https://anarlog.so)

### 4. [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) — ⭐ 3,869（今日 +38）

> NVIDIA 开源的物理 AI 框架，用 PyTorch 构建、训练并扩展科学计算模型。

PhysicsNeMo 是 NVIDIA 推出的开源 PyTorch 框架，面向物理机器学习、科学机器学习（SciML）和科学工程 AI。它解决的是把神经网络用到仿真与科学计算场景时，数据管线、模型结构、训练流程都要自己搭一遍的问题：这里既有可复用的库组件，也有端到端的训练配方（recipe），装好后按示例改数据就能跑。安装只需 pip install "nvidia-physicsnemo[cu13]"，CUDA 12 或源码方式在文档的 installation options 里有说明。

- ✨ 提供可复用的库组件与端到端训练配方，覆盖从数据到训练再到部署的流程
- ✨ 内置多种现成模型（如 GeoTransolver、MeshGraphNet、StormCast 等），可通过 Models 文档查阅调用
- ✨ 丰富的行业示例：统一外气动、区域天气生成式预报、半导体 underfill 点胶、整车碰撞、地震 FWI、一维血流等
- ✨ 示例覆盖稳态与瞬态预测、生成式扩散模型、网格变形等不同建模形态
- ✨ 支持按 CUDA 版本选择安装（cu13、CUDA 12、基础安装、可选功能、源码安装）
- ✨ 配套完整文档、示例索引、技术博客和 GitHub Discussions 讨论区
- 👥 适合谁：做 CFD、天气预报、结构仿真等科学计算的 ML 工程师、研究人员和高校团队。

`Python` · Fork 894 · 🔗 [官网](https://developer.nvidia.com/physicsnemo)

### 5. [stablyai/orca](https://github.com/stablyai/orca) — ⭐ 194,904（今日 +2,729）

> Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Codex 等编码代理。

Orca 是一个 AI 编排器：把 Claude Code、Codex 等编码代理组织成一支“代理舰队”，每个代理跑在各自独立的 git worktree 里，互不干扰。它要解决的是代理能写代码、但没人管理它们的问题：任务怎么拆、多个代理怎么并行、结果怎么回收、人不在电脑前怎么办。你可以把大任务交给一个协调者代理，由它拆解并启动 worker 代理；同一段对话能在 Chat 界面和原生终端之间来回切换而不丢上下文；worktree 还能跑在 SSH 主机或云端 VM 上，合上笔记本代理照样干活。桌面端支持 macOS/Windows/Linux，另有 iOS 与 Android 移动端。

- ✨ Chat 与终端双形态：同一个代理会话可在 Chat UI 和原生 CLI 之间自由切换，上下文不丢失
- ✨ 代理编排：把大任务交给协调者代理，它自动拆分、在各自 workspace 启动 worker 代理并汇总结果
- ✨ 并行 worktree：任务快速拆进互相隔离的环境，多个代理同时推进互不踩脚
- ✨ 任意环境运行：配对 Remote Orca Server、在任意 SSH 主机上工作，或给单个 worktree 分配云 VM，笔记本休眠也不中断
- ✨ 移动端伴随：iOS/Android App 在代理需要你时推送通知，直接在聊天里回复，人不在工位也能推动任务（比如让它开 PR）
- ✨ 审查与 Git 集成：查看 diff、在具体改动行上留批注回传给代理，还能用 diff 起草 commit 与 PR，并把失败的检查或 PR 评论回抛给代理修
- 👥 适合谁：同时推进多个 AI 编码任务的独立开发者与小团队，尤其是重度使用 Claude Code、Codex 的人。

`TypeScript` · Fork 12,607 · 🔗 [官网](https://orca.dev)

### 6. [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) — ⭐ 15,326（今日 +654）

> 把 Claude、GPT 等 AI 代理接到 150+ 真实安全工具上的 MCP 服务器框架

HexStrike AI MCP Agents v6.0 是一个开源 MCP 服务器，充当 AI 代理与真实渗透测试工具之间的中间层：Claude、GPT、Copilot 等 MCP 兼容客户端连上它之后，就能自主调用 150+ 网络安全工具完成自动化渗透测试、漏洞发现、Bug Bounty 流程和 CTF 解题。项目采用多代理架构，内置智能决策引擎会根据目标自动选工具、优化参数、发现攻击链，并根据扫描结果实时调整策略，最终输出带漏洞卡片和风险分析的可视化报告。使用上先克隆仓库、创建虚拟环境并安装 requirements.txt 依赖，再按需装好 nmap、nuclei、sqlmap、ffuf、ghidra 等安全工具，最后在 Claude Desktop、Cursor、VS Code Copilot、Roo Code、5ire 等客户端中配置 MCP 即可接入。

- ✨ 150+ 安全工具统一接入：网络侦察 25+、Web 应用 40+、云安全 20+、二进制分析 25+、CTF 20+、OSINT 20+，覆盖 nmap、nuclei、sqlmap、ffuf、hydra、hashcat、ghidra、prowler 等
- ✨ 12+ 自主 AI 代理：BugBounty Agent、CTF Solver Agent、CVE Intelligence Agent、Exploit Generator Agent 等各司其职
- ✨ 智能决策引擎：自动选择工具、优化参数、发现攻击链，并依据扫描结果实时调整后续策略
- ✨ MCP 协议兼容：可作为标准 MCP 服务器接入 Claude Desktop、Cursor、VS Code Copilot、Roo Code、5ire 等任意 MCP 客户端
- ✨ 可视化输出：实时仪表盘、进度可视化、漏洞卡片与风险分析报告
- ✨ 高级进程管理：智能缓存、资源优化与错误恢复，支撑长时间、多工具的自动化扫描任务
- 👥 适合谁：做渗透测试、漏洞挖掘、Bug Bounty、CTF 竞赛和安全研究的工程师与红队人员。

`Python` · Fork 3,227 · 🔗 [官网](https://www.hexstrike.com/)

### 7. [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — ⭐ 131,084（今日 +620）

> 为编码 Agent 提供设计品味的技能包，让 AI 产出的网页具有具体的视觉风格。

Taste Skill 是一组面向编码 Agent 的 Agent Skills，用来解决 AI 生成的页面千篇一律、缺乏美术指导的问题。你只需提供一段需求说明和手上的素材，Agent 就会自行确定版式、撰写文案，并在浏览器中检查成品效果。安装只需一行命令：npx skills add Leonxlnx/taste-skill --skill design-taste-frontend；项目还包含 taste-copywriting 等技能，官方提供了 Tracewell、Rimshot、Late Rally、Haus August 等桌面端和手机端示例。

- ✨ 根据需求说明和素材自动确定版式与视觉方向，不套用通用 AI 模板
- ✨ 包含 taste-copywriting 技能，让版式和文案一起产出
- ✨ 在浏览器中检查：生成完成后，Agent 会实际打开页面，核对渲染效果
- ✨ 以参考图驱动美术指导，并同时覆盖桌面端与手机端布局
- ✨ 一行命令即可安装：npx skills add Leonxlnx/taste-skill --skill design-taste-frontend
- ✨ 配套 TasteCode 桌面应用，把 Taste Skill 做成内置设计 Agent 的开源工具
- 👥 适合谁：适合用编码 Agent 制作落地页、作品集和仪表盘的前端开发者与独立创作者。

`JavaScript` · Fork 8,898 · 🔗 [官网](https://tasteskill.dev)

### 8. [pbakaus/impeccable](https://github.com/pbakaus/impeccable) — ⭐ 128,215（今日 +418）

> 给编码 Agent 装上设计词汇表：用具体命令引导、评审并拦截 AI 味界面。

Impeccable 是给 AI 编码工具用的界面设计技能包。执行 npx impeccable install 后，在 Claude Code、Cursor、Codex CLI 等 20 多种工具里用 /impeccable 斜杠命令调用。它针对一个很具体的问题：让 Agent 做页面，得到的往往是奶油底色、细衬线标题、紫色到蓝色渐变、卡片套卡片这类跨模型跨项目重复出现的「安全默认值」。它的解法是把「让它跳一点」这种模糊诉求换成 bolder、quieter、polish、critique 这样的明确动词，再用 init 生成的 PRODUCT.md 交代产品定位，让每次改动都有依据。

- ✨ Steer 系列命令（bolder、quieter、distill、colorize、typeset、layout、animate、delight、overdrive）用明确动词指挥 Agent 调视觉方向，每条命令都配一份针对该动作的 playbook 并指向单一目标
- ✨ critique 按可用性启发式给设计打分并排好修复优先级；audit 检查无障碍、性能、主题和响应式表现，问题按 P0（阻断）到 P3（打磨）分级
- ✨ 内置 62 条确定性规则的 slop 检测器，不依赖 LLM 也不需要 API key，能识别 Inter 一统天下、紫蓝渐变、卡片套卡片、灰字压在彩色背景上、每个标题都顶个圆角图标块这类 AI 味，也抓内边距过窄、标题层级跳级等质量问题
- ✨ live 模式在本地开发服务器上打开浮层，在浏览器里点选元素、循环切换变体，选中后直接写回源码；支持 Vite、Next、SvelteKit、Astro、Nuxt 和纯 HTML
- ✨ init 读代码后只问它推断不出来的信息（产品给谁用、要做什么、约束是什么）生成 PRODUCT.md；document 把现有视觉体系沉淀为 DESIGN.md，保证后续改动不偏离品牌
- ✨ 24 条命令覆盖收尾（polish、harden、clarify、adapt、optimize、onboard）和规划（shape、extract、generate），常用的可以用 pin 钉成 /audit 这样的独立快捷命令
- 👥 适合谁：已在用 Claude Code、Cursor 等工具做前端，想让界面摆脱模板感的开发者和设计师。

`Rust` · Fork 7,830 · 🔗 [官网](https://impeccable.style)

### 9. [anomalyco/opencode](https://github.com/anomalyco/opencode) — ⭐ 234,292（今日 +398）

> 开源 AI 编码智能体，在终端里直接帮你写代码、查代码、跑命令。

OpenCode 是一个开源的 AI 编码智能体，官方定位就是「The open source coding agent」。它把 AI 助手放进你的终端：既能直接改代码、跑 bash 命令干开发活，也能切成只读模式，先摸清陌生代码库再动手。安装很轻，一条 curl 脚本或 npm、brew、pacman、mise、nix 都能装好，另外还提供处于 Beta 阶段的桌面应用（macOS、Windows、Linux）。想深入了解配置可以看官方文档，社区在 Discord 和 X 上。

- ✨ 终端 UI（TUI）形式的编码智能体，直接在命令行里工作
- ✨ 内置 build 与 plan 两个 agent，用 Tab 键随时切换
- ✨ plan 为只读模式：默认拒绝文件编辑，执行 bash 前先征求许可，适合探索陌生代码库
- ✨ general 子代理用于复杂搜索和多步任务，可在消息中用 @general 调用
- ✨ 安装方式覆盖 curl 脚本、npm/bun/pnpm/yarn、Homebrew、Arch 的 pacman 与 AUR、mise、Nix
- ✨ 提供 Beta 桌面应用，支持 macOS（Apple Silicon/Intel）、Windows 和 Linux 的 deb/rpm/AppImage
- 👥 适合谁：适合习惯在终端工作的开发者，尤其是需要 AI 辅助读代码、改代码、执行命令的人。

`Rust` · Fork 32,212 · 🔗 [官网](https://opencode.ai)

### 10. [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack) — ⭐ 14,694（今日 +245）

> 借用苹果查找网络的离线定位框架，自制可追踪蓝牙标签

OpenHaystack 是达姆施塔特工业大学安全移动网络实验室逆向苹果「查找」离线定位协议后开源的框架，包含一个 macOS 应用和配套固件。它解决的问题是：不用买 AirTag，只要有一台 Mac 和 BBC micro:bit 或其他蓝牙设备，就能把自己做的标签挂到钥匙、背包上，靠附近路过的 iPhone 匿名上报位置，全球范围内无需蜂窝网络也能找回。应用负责生成密钥对、把公钥烧进设备、在地图上展示各设备最近一次上报的位置；私钥保存在本机钥匙串。安装时需要临时关闭 Gatekeeper 并启用一个 Apple Mail 插件，才能调用苹果私有接口拉取加密的位置报告。

- ✨ macOS 客户端生成密钥对并在地图上查看所有配件的最近位置与更新时间
- ✨ 内置固件部署：USB 连接 BBC micro:bit 等设备后一键烧录公钥
- ✨ 支持手动复制广播公钥，自行集成到笔记本等任意蓝牙设备
- ✨ 基于苹果「查找」离线定位网络，设备无蜂窝网络也能被附近 iPhone 匿名上报
- ✨ 私钥保存在本机钥匙串，位置报告加密传输并在本地解密
- ✨ 提供完整的离线定位协议文档与安全隐私分析论文，便于二次开发研究
- 👥 适合谁：想自己动手做定位标签的硬件爱好者、蓝牙与安全研究者，以及需要自建私有追踪方案的开发者

`Swift` · Fork 743 · 🔗 [官网](https://owlink.org)


## 🚀 Show HN 今日新品

[107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://news.ycombinator.com/item?id=50956530) · ⬆️ 256 · 💬 83

> Show HN：单张 RTX 3090 跑 Mistral 5 Nano（95B）达 107.9 tok/s。


## 🧡 Product Hunt 今日榜

[Agentcall](https://www.producthunt.com/products/agentcall-3) · Product Hunt

> Agentcall：让你的 AI 智能体加入会议，并支持 90 多种语言发言。

[Wandeo](https://www.producthunt.com/products/wandeo) · Product Hunt

> Wandeo 上线，主打端到端 AI 导演功能，可自动生成产品视频。

[Revternal](https://www.producthunt.com/products/revternal) · Product Hunt

> Revternal：把你的产品演示视频转化为一份潜在客户名单。

[Inflow AI](https://www.producthunt.com/products/meridian-16) · Product Hunt

> Inflow AI 今日在 Product Hunt 发布，可为每个文本输入框提供结合上下文的 AI 输出。

[OpenQodex](https://www.producthunt.com/products/openqodex) · Product Hunt

> OpenQodex 是一款开源 AI 代码审查工具，支持使用自己的 AI 订阅。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[看到 Anthropic 开源 Rattle，分享我这几个月做的另一条路线：零依赖双端原生 AI 编程语言 Dopant（内置汇编器 + 自举）](https://www.v2ex.com/t/1265881) · 💬 2 回复

> 开发者分享自研的 Dopant：零依赖双端原生 AI 编程语言，内置汇编器并已自举。

[做了个零依赖小工具 Replica，给 Claude Code / Codex 加个个人语风库和写后把关 Hook](https://www.v2ex.com/t/1265879) · 💬 2 回复

> 开发者推出零依赖工具 Replica，为 Claude Code 和 Codex 提供个人语风库和写后把关 Hook。

[看了 V 友晒的草缸，我也跟着开了个缸](https://www.v2ex.com/t/1265878) · 💬 1 回复

> 一位开发者在 V2EX 看到网友晒的水草缸后，也跟风开了个自己的草缸。

[我把自己一直在用的外链工作台做成了产品，诚邀试用](https://www.v2ex.com/t/1265873) · 💬 0 回复

> 独立开发者把自用的外链工作台做成正式产品，诚邀 V2EX 社区试用。

[用 PixiJS 做了一个类似《杀戮尖塔》的卡牌构筑小游戏，分享给大家玩玩](https://www.v2ex.com/t/1265872) · 💬 0 回复

> 开发者用 PixiJS 做了一款类《杀戮尖塔》的卡牌构筑小游戏，分享给大家试玩。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [php/php-src](https://github.com/php/php-src) | PHP 的官方解释器源码仓库，包含语言运行时、内置扩展与完整测试套件。 | `C` | 42,004 | +24 |
| 2 | [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) | 面向数据与 AI 的统一开放目录，用一套接口治理表、文件、模型、函数与 Agent 上下文… | `Java` | 4,094 | +68 |
| 3 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 本地优先、开源无机器人的AI会议记事本，Granola 的开源替代品 | `Rust` | 10,668 | +24 |
| 4 | [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) | NVIDIA 开源的物理 AI 框架，用 PyTorch 构建、训练并扩展科学计算模型。 | `Python` | 3,869 | +38 |
| 5 | [stablyai/orca](https://github.com/stablyai/orca) | Orca 是一个 AI 编排器，让你用自己的订阅并行调度 Claude Code、Code… | `TypeScript` | 194,904 | +2,729 |
| 6 | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 把 Claude、GPT 等 AI 代理接到 150+ 真实安全工具上的 MCP 服务器框… | `Python` | 15,326 | +654 |
| 7 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 为编码 Agent 提供设计品味的技能包，让 AI 产出的网页具有具体的视觉风格。 | `JavaScript` | 131,084 | +620 |
| 8 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 给编码 Agent 装上设计词汇表：用具体命令引导、评审并拦截 AI 味界面。 | `Rust` | 128,215 | +418 |
| 9 | [anomalyco/opencode](https://github.com/anomalyco/opencode) | 开源 AI 编码智能体，在终端里直接帮你写代码、查代码、跑命令。 | `Rust` | 234,292 | +398 |
| 10 | [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack) | 借用苹果查找网络的离线定位框架，自制可追踪蓝牙标签 | `Swift` | 14,694 | +245 |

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
