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

# 🔥 GitHub 每日 Trending · 2026-12-08

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [helm/helm](https://github.com/helm/helm) — ⭐ 30,641（今日 +17）

> Helm 是 Kubernetes 的包管理器，用 Chart 打包、安装和升级应用，像 apt 或 homebrew 一样管理 K8s 资源。

Helm 是 CNCF 旗下的 Kubernetes 包管理工具，把一组预先配置好的 Kubernetes 资源打包成 Chart。Chart 至少包含一个描述文件 Chart.yaml 和若干模板，模板里写的就是 Kubernetes manifest。使用时 Helm 渲染模板并与 Kubernetes API 通信，完成安装、升级和回滚，让同一套应用在不同集群上可复现地部署。Chart 可以放在本地磁盘，也可以从远程仓库拉取，类似 Debian 或 RPM 包的用法；Helm 本身是单个二进制，能跑在笔记本、CI/CD 流水线或任何你需要的地方。当前稳定版是 v4（main 分支），v3 进入维护模式，在 dev-v3 分支上继续提供缺陷修复和安全修复。

- ✨ 用 Chart 打包 Kubernetes 资源，一个 Chart.yaml 加一组模板即可描述完整应用
- ✨ 从 Artifact Hub 等 Chart 仓库查找并安装现成的流行软件
- ✨ 把自己的应用发布成 Chart 分享给他人使用
- ✨ 模板渲染加版本化发布，为 Kubernetes 应用生成可复现的构建
- ✨ 管理 release 的安装、升级与回滚，智能维护 manifest 文件
- ✨ 跨环境运行：本地开发机、CI/CD 流水线均可执行同一套 Helm 命令
- 👥 适合谁：需要在 Kubernetes 上部署、分发和版本化管理应用的开发者、运维与平台工程师。

`Go` · Fork 7,966 · 🔗 [官网](https://helm.sh)

### 2. [ruvnet/ruflo](https://github.com/ruvnet/ruflo) — ⭐ 83,165（今日 +135）

> 面向 Claude Code 与 Codex 的智能体元框架，支持多智能体蜂群协作与自适应记忆。

ruflo 是一个 TypeScript 写的「智能体元框架」（agent meta-harness），主要服务于 Claude Code 和 Codex 这类 AI 编程工具。它要解决的问题是：AI 编程助手默认只能单打独斗，缺少长期记忆、任务编排和团队协作能力。在项目目录里执行 npx ruflo@latest init，它会向工程注入一整套智能体、hooks、记忆系统和 MCP 服务器，Claude Code 下次启动即可直接调用。之后你可以用自然语言下达任务，例如让一个 swarm 审查仓库、找出最危险的模块、补上测试并总结改动，再通过 Mission Control 查看每次运行的细节。除 Claude Code 外，Codex 以及其他 MCP 客户端也能接入，只需把它们指向 npx -y ruflo@latest mcp start 即可。

- ✨ 多智能体蜂群：通过 swarm 把复杂任务拆给多个智能体并行协作完成
- ✨ 自适应记忆系统：为项目持久保存上下文，让智能体跨会话记住历史
- ✨ 完整运行时注入：init 一次性写入 98 个智能体、60+ 命令、30 个技能、hooks 与 MCP 服务器
- ✨ Mission Control：可视化查看任务运行过程、智能体分工与执行证据
- ✨ 多客户端接入：官方插件覆盖 Claude Code、Codex、ChatGPT，其他 MCP 客户端同样可连
- ✨ 两个安装路径：轻量插件方式零文件侵入，或 CLI 全量安装获得完整能力
- 👥 适合谁：使用 Claude Code、Codex 等 AI 编程工具的开发者，尤其是需要多智能体协作与长期项目记忆的团队。

`TypeScript` · Fork 9,815 · 🔗 [官网](https://cognitum.one/ruPro)

### 3. [prettier/prettier](https://github.com/prettier/prettier) — ⭐ 52,523（今日 +17）

> Prettier 是一个有明确主见的代码格式化工具，自动统一代码风格，省去争论。

Prettier 是一个有明确主见的代码格式化工具。它会解析你的代码，再按自己的一套规则重新输出，并会自动考虑最大行宽、在需要时折行，所以你不用再手动调整换行和缩进。它主要解决团队里代码风格不统一、代码评审时反复争论格式的问题：只要保存时、提交前或 CI 里跑一遍 Prettier，全仓库风格就会自动统一。它支持 JavaScript、TypeScript、JSX、CSS、HTML、Vue、Angular、GraphQL、Markdown、YAML 等众多语言，还能用插件扩展。你可以把它集成到编辑器、pre-commit 钩子或 CI 中，也可以用 CLI、API 和在线 Playground 调用。

- ✨ 按固定规则解析并重新打印代码，自动处理行宽与折行
- ✨ 覆盖 JavaScript、TypeScript、Flow、JSX、JSON 等前端语言
- ✨ 支持 CSS、SCSS、Less 样式文件格式化
- ✨ 支持 HTML、Vue、Angular 模板格式化
- ✨ 支持 GraphQL、Markdown、YAML 等非代码文件
- ✨ 可集成编辑器保存时格式化、pre-commit 钩子与 CI 检查
- 👥 适合谁：适合个人开发者与团队，尤其是多人协作、使用 JS/TS 及前端技术栈、希望统一代码风格的项目。

`JavaScript` · Fork 5,077 · 🔗 [官网](https://prettier.io)

### 4. [fluxcd/flux2](https://github.com/fluxcd/flux2) — ⭐ 8,594（今日 +5）

> Kubernetes 上的 GitOps 持续交付工具，让集群自动与 Git、OCI 等配置源保持同步。

Flux v2 是一个让 Kubernetes 集群持续与配置源保持同步的工具：只要 Git 仓库或 OCI 制品里出现新代码，它就会自动把变更部署到集群，免去手工 kubectl apply。它完全基于 Kubernetes 的 API 扩展机制构建，用一组自定义资源（CRD）和控制器来描述“从哪里取配置、怎么渲染、怎么发布、怎么通知”，因此天然支持多租户和任意数量的 Git 仓库，也能与 Prometheus 等生态组件配合。使用方式通常是先用 CLI 引导（bootstrap）把 Flux 装进集群并接管仓库，之后所有变更都通过提交配置来驱动。

- ✨ Source 控制器：把 GitRepository、OCIRepository、HelmRepository、HelmChart、Bucket 等统一抽象为可被下游消费的配置源
- ✨ Kustomize 控制器：通过 Kustomization CRD 对拉取到的清单做 Kustomize 构建并应用到集群，支持依赖顺序与按目录分权
- ✨ Helm 控制器：用 HelmRelease CRD 声明式管理 Helm 发布，包括版本、值覆盖与升级策略
- ✨ 通知控制器：Provider、Alert、Receiver 三类 CRD，把同步与发布事件推送到外部系统，并支持从外部触发协调
- ✨ 镜像自动化：ImageRepository、ImagePolicy、ImageUpdateAutomation 组合起来，自动发现新镜像 tag 并把更新写回 Git
- ✨ 可组合的 GitOps Toolkit：每个控制器都是独立 API，可单独使用，也可在其上自建持续交付系统或扩展 Flux 自身能力
- 👥 适合谁：负责 Kubernetes 集群交付的平台工程师、SRE 与 DevOps 团队。

`Go` · Fork 841 · 🔗 [官网](https://fluxcd.io)

### 5. [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) — ⭐ 82,121（今日 +219）

> 542 节开源课程，带你从零实现模型内部、检索管线和智能体运行时，边写代码边学 AI 工程。

这是一个免费的 MIT 开源 AI 工程课程仓库，目标是让你不止于调包，而是真的把东西造出来：亲手实现模型内部机制、检索管线、智能体运行时，跑测试、排查失败原因，并把代码和评测结果留成自己的作品。全站共 542 节课、20 个阶段，覆盖 Python、TypeScript、Rust、Julia、Go。你可以直接在官网按课时学习，也可以配合编码智能体跟练，或者把仓库拉到本地跑代码。官网提供三条学习路线（模型基础、LLM 系统、智能体与交付），并配有交互式实验和项目挑战，学完就能上手做真实项目。

- ✨ 完整课程体系：542 节课分成 20 个阶段，从开发环境搭建一路走到智能体工程与交付
- ✨ 三条学习路线：模型基础、LLM 系统（从提示工程起步）、智能体与交付（从智能体循环起步），可按职业方向选择
- ✨ 动手实现核心组件：模型内部、检索管线、智能体运行时都要自己写，而不是只调用现成 API
- ✨ 交互式实验：例如梯度下降可视化，20 个起点在二次损失上迭代，实时展示位置与平均损失变化
- ✨ 项目挑战与评测留存：写完要测试、检查失败案例，并把代码和评测结果保留下来作为作品
- ✨ 多语言代码示例（Python、TypeScript、Rust、Julia、Go）与 30 多种语言的 README 翻译
- 👥 适合谁：想真正理解 AI 底层、愿意动手写代码的开发者，以及从后端或前端转向 AI 工程的工程师。

`Python` · Fork 14,831 · 🔗 [官网](https://aiengineeringfromscratch.com)

### 6. [elastic/elasticsearch](https://github.com/elastic/elasticsearch) — ⭐ 78,997（今日 +40）

> 分布式搜索与分析引擎、可扩展数据存储和向量数据库，针对生产级负载优化速度与相关性。

Elasticsearch 是 Elastic 开源栈的底座，一个分布式搜索与分析引擎，同时也是可扩展的数据存储和向量数据库。它解决的是在海量数据上做近实时检索的问题：既能做全文搜索，也能做向量检索，还能接入生成式 AI 应用。典型场景包括 RAG、向量搜索、全文搜索、日志、指标、APM 和安全日志分析。使用方式很直接：通过 REST API 或官方多语言客户端收发请求，用 curl 也能直接建索引、写数据。想快速上手可运行 start-local 脚本，在 Docker 里一键拉起 Elasticsearch 和 Kibana（仅限本地开发测试，带一个月全功能试用授权）；生产环境则推荐用 Elastic Cloud 托管部署，或自行下载安装。

- ✨ 近实时全文搜索，可在大规模数据集上快速返回相关结果
- ✨ 向量搜索能力，支持 RAG 等生成式 AI 应用集成
- ✨ 兼具可扩展数据存储角色，统一承载多种数据形态
- ✨ 覆盖日志、指标、APM、安全日志等可观测性与安全分析场景
- ✨ 完整 REST API 与官方多语言客户端，curl 也可直接调用
- ✨ start-local 脚本一键在 Docker 中启动 Elasticsearch 与 Kibana，并在 .env 中生成 API Key 和 elastic 用户密码
- 👥 适合谁：需要在生产环境做搜索、向量检索、日志与指标分析的后端开发、数据工程师和 SRE。

`Java` · Fork 26,135 · 🔗 [官网](https://www.elastic.co/products/elasticsearch)

### 7. [nodejs/node](https://github.com/nodejs/node) — ⭐ 123,669（今日 +79）

> 跨平台开源 JavaScript 运行时，让 JS 脱离浏览器在服务端运行

Node.js 是一个开源、跨平台的 JavaScript 运行时环境，把 JavaScript 从浏览器里解放出来，可以直接在服务器和本机跑。它解决的核心问题是：让前端开发者用同一门语言写后端、命令行工具和自动化脚本，不必再学一套新语言。日常使用很简单——到官网下载对应系统的安装包或二进制，或用包管理器装好后直接执行 node 命令运行脚本；需要尝鲜可以用 Nightly 构建，追求稳定则选 LTS 版本。项目采用开放治理模型，由 OpenJS Foundation 支持，遵循语义化版本，并有明确的贡献指南和行为准则。

- ✨ 跨平台 JavaScript 运行时，支持在服务端和本机执行 JS
- ✨ 清晰的版本发布体系：Alpha、Current、LTS、Nightly 四条线路
- ✨ LTS 提供自首个 Current 版起共 36 个月的支持周期，主打稳定与安全
- ✨ 官方提供二进制、安装包和源码包下载，另有每日 Nightly 构建
- ✨ 发布文件附带 SHA 校验和与 PGP 签名，可用官方 keyring 验证完整性
- ✨ 完善的 API 文档，按版本分别提供，历史版本文档也可查
- 👥 适合谁：需要用 JavaScript 写服务端、命令行工具或自动化脚本的开发者，以及关注运行时选型和 LTS 稳定性的团队。

`JavaScript` · Fork 37,963 · 🔗 [官网](https://nodejs.org)

### 8. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) — ⭐ 12,349（今日 +1,026）

> 开源推理引擎，把模型分散到 GPU、内存和 SSD，让普通 Mac 和 PC 也能跑大模型

Magnitude 是一个开源推理引擎，目标是把原本只有高端工作站才跑得动的大模型搬到日常电脑上。它把模型按专家分层放进 GPU 显存、系统内存和 NVMe SSD，并在生成每个 token 前预测、预取马上要用到的专家，所以显存装不下整个模型也能跑。安装包覆盖 macOS、Windows、Linux，也支持纯 CLI 和 Docker 部署；装好之后一鍵接入你已经在用的 agent 就能开始。

- ✨ 分层流式加载：共享层和热点专家放显存，次热专家放内存，其余放 SSD，按 token 预取上层
- ✨ 下载模型时在你实际使用的芯片上自动编译调优 kernel，并为每个模型配好最合适的投机解码 drafter
- ✨ 开箱即用：自动识别你的机器配置并推荐能跑的模型，不需要手写 flag 或手动调参
- ✨ 为并发 agent 设计，支持弹性 KV 显存和共享 prefix cache
- ✨ 一键对接 Pi、OpenCode、Hermes、Codex 等已有 agent
- ✨ 跨硬件跨平台：Apple Silicon、NVIDIA、AMD、Intel 或纯 CPU，macOS/Linux/Windows，桌面应用、headless CLI、Docker 任选
- 👥 适合谁：想在本地跑开源大模型的个人开发者、agent 用户，以及手上只有普通 Mac 或 PC 的人

`Rust` · Fork 1,028 · 🔗 [官网](https://magnitude.dev)

### 9. [rancher/rancher](https://github.com/rancher/rancher) — ⭐ 26,127（今日 +2）

> 开源容器管理平台，让企业在任何环境轻松运行和管理 Kubernetes

Rancher 是 SUSE 出品、面向生产环境部署容器的开源容器管理平台。它要解决的核心问题是：Kubernetes 虽然强大，但在不同基础设施上安装、运维和统一管理却相当麻烦。Rancher 让你在任意环境运行 Kubernetes，满足企业 IT 的合规与运维要求，同时让 DevOps 团队自主管理集群。上手很快：用一条 docker run 命令启动容器，浏览器打开 https://localhost 即可进入管理界面，安装与升级的完整选项见官方文档。当前稳定版为 v2.16.0，镜像为 rancher/rancher:v2.16.0 或 rancher/rancher:stable，也可在 AWS Marketplace 获取 EKS 版本。该项目为元仓库，包含大部分 Rancher 代码库，构建与打包方式可参考 docs/build.md 自定义。

- ✨ 一条 docker run 命令即可启动并访问 Web 管理界面
- ✨ 在多种基础设施上统一安装和运行 Kubernetes
- ✨ 面向生产环境的容器管理，满足企业 IT 要求
- ✨ 为 DevOps 团队提供自助式集群管理能力
- ✨ 支持通过 AWS Marketplace 获取面向 EKS 的 SUSE Rancher
- ✨ 提供版本发布说明、论坛公告与 RSS 订阅等升级渠道
- 👥 适合谁：在生产环境部署容器的企业 IT 与运维团队、平台工程师及 DevOps 团队

`Go` · Fork 3,253 · 🔗 [官网](http://rancher.com)

### 10. [goharbor/harbor](https://github.com/goharbor/harbor) — ⭐ 29,881（今日 +22）

> CNCF 毕业的云原生镜像仓库，为容器镜像和 OCI 制品提供安全存储、扫描与签名。

Harbor 是 CNCF 毕业的开源云原生 registry 项目，它在 Docker Distribution 的基础上补齐了企业真正需要的那层能力：安全、身份和管理。它解决的核心问题是，让镜像仓库不再只是一个“能 push/pull 的存储”，而是能按项目做权限隔离、按策略在多个仓库间同步、定期扫描漏洞并按策略阻止有风险的镜像被部署。你可以用 Docker Compose 或 Helm Chart 部署，把 registry 放在离构建和运行环境更近的地方以提升传输效率，再通过 RESTful API 和内置 Swagger UI 与外部系统集成。

- ✨ 云原生 registry：同时托管容器镜像和 Helm Chart
- ✨ 基于项目的角色访问控制（RBAC），细粒度管理镜像与 Chart 权限
- ✨ 基于策略的复制：按仓库、tag、标签过滤同步，失败自动重试，支持负载均衡、高可用与多云多数据中心
- ✨ 漏洞扫描：定期扫描镜像，并用策略检查阻止有漏洞的镜像被部署
- ✨ LDAP/AD 与 OIDC 集成，支持导入 LDAP 组授权和单点登录
- ✨ 镜像删除与垃圾回收，定期清理悬空 manifest 和未引用 blob 释放空间
- 👥 适合谁：需要自建企业级镜像仓库、做多集群镜像分发或对镜像安全合规有要求的平台与 DevOps 团队。

`Go` · Fork 5,467 · 🔗 [官网](https://goharbor.io)


## 🚀 Show HN 今日新品

[I found a dead Microsoft URL on a $3 shirt and registered it](https://news.ycombinator.com/item?id=50799160) · ⬆️ 370 · 💬 83

> 开发者在3美元的T恤上发现一条失效的微软网址，并把它注册了下来。

[misa77 – Up to 3x faster decompression than zstd, with better ratios](https://news.ycombinator.com/item?id=50742379) · ⬆️ 290 · 💬 96

> Misa77 解压速度最高达 zstd 的 3 倍，且压缩率更优。

[Open-source guitar practice studio with stem extraction and NAM rigs](https://news.ycombinator.com/item?id=50735795) · ⬆️ 189 · 💬 61

> 开源吉他练习工作室，支持分轨提取和 NAM 音色设备配置，获 Hacker News 175 分。


## 🧡 Product Hunt 今日榜

[Callhome by Casco](https://www.producthunt.com/products/callhome-by-casco) · Product Hunt

> Casco 推出的 Callhome 让你无需离开编码代理即可测试 webhook。

[redu.cloud Sandboxes](https://www.producthunt.com/products/redu-cloud) · Product Hunt

> Product Hunt 今日上线 redu.cloud Sandboxes，一款开源的高性能沙箱工具。

[EnvKit](https://www.producthunt.com/products/envkit) · Product Hunt

> EnvKit 发布：面向 Windows、macOS 和 Linux 的免费本地开发环境栈。

[Athletica](https://www.producthunt.com/products/athletica-3) · Product Hunt

> Athletica 发布，面向混合型运动员提供恢复与训练支持。

[MagicOS by Magic Patterns](https://www.producthunt.com/products/magicpatterns) · Product Hunt

> Magic Patterns 在 Product Hunt 发布 MagicOS，定位为 Claude Design 的替代方案。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[花了几天把十多年的 Mac 老站重构成了工具库，顺手给 Mac 玩家做了 6 个免费在线小工具](https://www.v2ex.com/t/1263149) · 💬 0 回复

> 独立开发者将十多年的 Mac 老站重构成工具库，并免费上线 6 个 Mac 在线小工具。

[AI 邮件自动化开发记录：终于跑通了人工审批后的 Gmail 真实发送](https://www.v2ex.com/t/1263147) · 💬 0 回复

> AI 邮件自动化开发记录：终于跑通了人工审批后的 Gmail 真实发送

[做了个小框架 hui：用 HTML/CSS/JS 写桌面应用，GPUI 原生绘制，不内置浏览器（约 10 MB）](https://www.v2ex.com/t/1263143) · 💬 1 回复

> 独立开发者发布小框架 hui：用 HTML/CSS/JS 编写桌面应用，由 GPUI 原生绘制且不内置浏览器，体积约 10 MB。

[高并发下的卡密与虚拟账本设计——AES 盲索引、DECIMAL 精度与并发 CAS 防超扣](https://www.v2ex.com/t/1263140) · 💬 0 回复

> 高并发下的卡密与虚拟账本设计——AES 盲索引、DECIMAL 精度与并发 CAS 防超扣

[开源了一个 Rust + GPUI 本地文档与写作工作台 Gmark，请大家帮忙看看](https://www.v2ex.com/t/1263136) · 💬 0 回复

> 独立开发者开源了基于 Rust 和 GPUI 的本地文档与写作工作台 Gmark，邀请大家试用。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [helm/helm](https://github.com/helm/helm) | Helm 是 Kubernetes 的包管理器，用 Chart 打包、安装和升级应用，像 … | `Go` | 30,641 | +17 |
| 2 | [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 面向 Claude Code 与 Codex 的智能体元框架，支持多智能体蜂群协作与自适应… | `TypeScript` | 83,165 | +135 |
| 3 | [prettier/prettier](https://github.com/prettier/prettier) | Prettier 是一个有明确主见的代码格式化工具，自动统一代码风格，省去争论。 | `JavaScript` | 52,523 | +17 |
| 4 | [fluxcd/flux2](https://github.com/fluxcd/flux2) | Kubernetes 上的 GitOps 持续交付工具，让集群自动与 Git、OCI 等配… | `Go` | 8,594 | +5 |
| 5 | [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 542 节开源课程，带你从零实现模型内部、检索管线和智能体运行时，边写代码边学 AI 工程… | `Python` | 82,121 | +219 |
| 6 | [elastic/elasticsearch](https://github.com/elastic/elasticsearch) | 分布式搜索与分析引擎、可扩展数据存储和向量数据库，针对生产级负载优化速度与相关性。 | `Java` | 78,997 | +40 |
| 7 | [nodejs/node](https://github.com/nodejs/node) | 跨平台开源 JavaScript 运行时，让 JS 脱离浏览器在服务端运行 | `JavaScript` | 123,669 | +79 |
| 8 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 开源推理引擎，把模型分散到 GPU、内存和 SSD，让普通 Mac 和 PC 也能跑大模型 | `Rust` | 12,349 | +1,026 |
| 9 | [rancher/rancher](https://github.com/rancher/rancher) | 开源容器管理平台，让企业在任何环境轻松运行和管理 Kubernetes | `Go` | 26,127 | +2 |
| 10 | [goharbor/harbor](https://github.com/goharbor/harbor) | CNCF 毕业的云原生镜像仓库，为容器镜像和 OCI 制品提供安全存储、扫描与签名。 | `Go` | 29,881 | +22 |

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
