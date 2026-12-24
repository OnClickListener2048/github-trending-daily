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

# 🔥 GitHub 每日 Trending · 2026-12-24

> 数据来源：[github.com/trending](https://github.com/trending?since=daily) · 每天 08:30（北京时间）自动推送 · 共 10 个仓库
> 🎨 [打开精美 HTML 报告](https://onclicklistener2048.github.io/github-trending-daily/)（推荐浏览器查看）

## 🏆 今日精选（详细介绍）

### 1. [mlflow/mlflow](https://github.com/mlflow/mlflow) — ⭐ 29,753（今日 +14）

> 开源 AI 工程平台，覆盖 Agent、LLM 与 ML 模型的追踪、评估、监控和提示词优化。

MLflow 是一个面向 Agent、LLM 和传统 ML 模型的开源 AI 工程平台，解决 AI 应用上线后难以调试、评估和监控的问题。用法很直接：先用 uvx mlflow server 启动服务，再设置 tracking URI，并调用 mlflow.openai.autolog() 自动记录调用，之后在 UI 中查看 trace、指标和评估结果。它同时提供 Prompt 注册与优化、AI Gateway，以及基于 OpenTelemetry 的观测能力，并支持 Docker、Kubernetes 或任意云自托管整套平台。

- ✨ LLM 与 Agent 全链路可观测性：基于 OpenTelemetry 采集完整 trace，兼容任意 LLM 提供商与 Agent 框架，并支持 MCP
- ✨ 系统化评估：内置 50+ 指标与 LLM judge，也支持自定义评估，用于追踪质量并提前发现回归
- ✨ 生产环境监控：持续观测线上应用的质量、成本与安全表现
- ✨ Prompt 管理与优化：集中管理版本化的提示词，并对提示词进行自动优化调优
- ✨ AI Gateway：统一管理模型访问权限与调用成本
- ✨ 多语言 SDK 与开箱集成：提供 Python、TypeScript/JavaScript、Java SDK，通过 autolog 自动接入少量代码即可完成接入
- 👥 适合谁：适合需要将 LLM 与 Agent 应用推向生产并持续迭代的 AI 工程师、平台团队和 MLOps 团队。

`Python` · Fork 6,812 · 🔗 [官网](https://mlflow.org)

### 2. [pydantic/pydantic](https://github.com/pydantic/pydantic) — ⭐ 30,293（今日 +34）

> 用 Python 类型提示做数据校验的库，快速且可扩展

Pydantic 让你用纯 Python 类型注解定义数据应该长什么样，然后自动完成解析与校验。你只需写一个继承 BaseModel 的类，声明字段类型和默认值，把外部传入的字典直接喂进去，它就会把 "123" 转成 int、把时间字符串转成 datetime、把字节串转成数字，类型不符时抛出清晰错误。它兼容 IDE、linter 和类型检查器，V2 是彻底重写版本，性能大幅提升，同时内置 V1 兼容层，便于渐进升级。

- ✨ 基于类型注解声明数据模型并自动校验
- ✨ 自动类型转换：字符串转数字、时间字符串转 datetime、字节转数值等
- ✨ 字段默认值与可选类型（如 datetime | None）声明
- ✨ 校验失败时给出清晰报错信息
- ✨ 与 IDE、linter、类型检查器良好协作
- ✨ V2 重写带来的性能提升，并内置 V1 兼容层支持渐进式升级
- 👥 适合谁：需要处理外部数据（API 请求、配置、JSON）的 Python 开发者

`Python` · Fork 3,411 · 🔗 [官网](https://pydantic.dev/docs/validation)

### 3. [apache/kafka](https://github.com/apache/kafka) — ⭐ 34,496（今日 +17）

> Apache Kafka：分布式事件流平台，支撑高吞吐数据管道与实时流分析

Apache Kafka 是开源的分布式事件流平台，被数千家公司用于构建高性能数据管道、流式分析、数据集成与关键业务应用。这个仓库是它的完整源码，含 broker、clients、streams 等模块，用 Gradle 构建：./gradlew jar 打包后按官网 Quickstart 启动；也可用 kafka-storage.sh 生成 cluster id、格式化存储，再由 kafka-server-start.sh 启动 broker，或直接 docker run apache/kafka:latest。需要 Java，项目用 17/25 构建测试，Scala 2.13 是唯一支持版本。

- ✨ 完整源码仓库：包含 broker、clients、streams 等模块，覆盖数据管道、流式分析、数据集成等场景
- ✨ Gradle 构建体系：./gradlew jar 生成 JAR，srcJar、javadocJar、scaladocJar、docsJar 按需产出
- ✨ 多种启动方式：kafka-storage.sh format 初始化存储后由 kafka-server-start.sh 启动 broker，或 docker run -p 9092:9092 apache/kafka:latest
- ✨ 测试运行：./gradlew test 跑单测与集成测试，可单独 unitTest/integrationTest，支持 --tests 精确到测试类或方法、--rerun-tasks 强制重跑
- ✨ 可调测试行为：-Pkafka.test.run.flaky=true 运行标记为 flaky 的用例，-PmaxTestRetries / -PmaxTestRetryFailures 开启失败重试
- ✨ 覆盖率与发布：reportCoverage 生成报告（core 用 scoverage，其他模块用 JaCoCo），releaseTarGz 产出二进制发布压缩包
- 👥 适合谁：需要搭建数据管道、做实时流处理，或对 Kafka 做二次开发与源码调试的 Java 开发者和平台工程师

`Java` · Fork 15,793 · 🔗 [官网](https://kafka.apache.org/)

### 4. [solidjs/solid](https://github.com/solidjs/solid) — ⭐ 37,238（今日 +1）

> Solid 是一个用细粒度响应式直接更新真实 DOM 的声明式 JavaScript UI 库，不依赖虚拟 DOM。

Solid 用编译器把 JSX 模板编译成真实的 DOM 操作，再用细粒度响应式精确更新数据变化所影响的那部分代码。它要解决的是虚拟 DOM diff 带来的运行时开销，以及组件反复重渲染带来的心智负担：组件函数只在挂载时执行一次，之后的更新精确到具体的 DOM 节点和表达式。用法上，用 createSignal、createMemo、createStore 声明状态，在 JSX 里读取即可自动建立依赖；更新会在微任务中批量执行，也可以调用 flush() 同步刷新。它通过 @solidjs/vite-plugin 接入 Vite，开箱即用，还支持流式 SSR 与渐进式水合。

- ✨ 细粒度响应式更新真实 DOM，没有虚拟 DOM diff
- ✨ render-once 组件：组件函数只运行一次，更新精确到单个表达式
- ✨ 声明式响应式原语：createSignal、createMemo、createStore，读取即自动追踪依赖
- ✨ 微任务批量更新，并提供 flush() 用于同步互操作
- ✨ 一等公民的异步支持：任意计算可返回 Promise/AsyncIterable，以 <Loading> 作为边界
- ✨ 乐观 UI 原语 createOptimistic/createOptimisticStore 与结构化 action 变更
- 👥 适合谁：适合追求极致运行时性能、喜欢 JSX 与 TypeScript、希望组件逻辑简单可预测的前端开发者。

`TypeScript` · Fork 1,265 · 🔗 [官网](https://solidjs.com)

### 5. [sveltejs/svelte](https://github.com/sveltejs/svelte) — ⭐ 90,279（今日 +24）

> 把声明式组件编译成高效 JavaScript，并精准更新 DOM 的 Web 框架。

Svelte 提供了一种构建 Web 应用的新方式：一个编译器，它接收你写的声明式组件，把这些组件转换成高效的 JavaScript，并在数据变化时精准地更新 DOM。它要解决的是传统前端框架把大量工作留到浏览器运行时、依赖运行时机制查找界面差异所带来的开销问题——Svelte 把这一步提前到构建阶段完成。使用上，你按组件的方式组织界面和逻辑，交给 Svelte 编译后产出可直接运行的前端代码。项目采用 MIT 许可，开发完全由志愿者社区推动。

- ✨ 编译器式框架：在构建阶段将声明式组件转换为高效 JavaScript，而不是在浏览器里背着沉重的运行时
- ✨ 精准更新 DOM（surgically updates the DOM），数据变化时只改动真正需要改的部分，无需整棵虚拟 DOM 比对
- ✨ 声明式组件写法，界面与逻辑按组件组织，可读性和可维护性更好
- ✨ MIT 许可的完全开源项目，代码与许可条款透明
- ✨ 由志愿者社区驱动开发，可通过 Open Collective 资助，捐款用于托管等开发相关支出
- ✨ 有公开的 roadmap 和 Contributing Guide（含 packages/svelte 包）方便了解进展与参与贡献
- 👥 适合谁：希望减少运行时开销、愿意尝试编译式框架的前端开发者与 Web 应用团队。

`JavaScript` · Fork 5,442 · 🔗 [官网](https://svelte.dev)

### 6. [golang/go](https://github.com/golang/go) — ⭐ 138,445（今日 +45）

> Go 语言官方仓库，一门让构建简单、可靠、高效软件变得容易的开源编程语言。

这是 Go 编程语言（Golang）的官方代码仓库，由 Go 团队和遍布全球的数千名贡献者共同维护。正如其定位，Go 旨在让开发者更容易构建简单、可靠、高效的软件。仓库的正式仓库托管在 go.googlesource.com/go，GitHub 上提供镜像。使用上，可直接从 go.dev/dl 下载官方二进制发行版并按 go.dev/doc/install 安装；若你的操作系统和架构没有对应的二进制包，则可参考 go.dev/doc/install/source 从源码安装。除特别说明外，Go 源码文件均以 BSD 风格许可证分发。

- ✨ 官方开源编程语言仓库，正式仓库位于 go.googlesource.com/go，GitHub 提供镜像
- ✨ 官方二进制发行版可通过 go.dev/dl 下载，并按 go.dev/doc/install 安装
- ✨ 支持按 go.dev/doc/install/source 指引从源码编译安装，覆盖没有二进制包的平台与架构
- ✨ 源码默认采用 BSD 风格许可证，见仓库 LICENSE 文件
- ✨ 由数千名贡献者共同开发，贡献前需阅读 go.dev/doc/contribute 指南
- ✨ Issue 追踪器仅用于 bug 报告和提案，提问交流请参考 go.dev/wiki/Questions
- 👥 适合谁：适合希望用 Go 构建简单、可靠、高效软件的开发者，以及想参与 Go 语言开发的贡献者。

`Go` · Fork 19,595 · 🔗 [官网](https://go.dev)

### 7. [dmlc/xgboost](https://github.com/dmlc/xgboost) — ⭐ 29,205（今日 +5）

> 高效、灵活、可移植的分布式梯度提升树库，单机到集群用同一套代码。

XGBoost 是基于梯度提升框架的并行树提升（GBDT/GBRT/GBM）库，用统一的接口解决分类、回归、排序等数据科学问题。它的核心优势是在大规模数据下依然又快又准：同一套代码既能在单机笔记本上训练，也能直接运行在 Kubernetes、Hadoop、SGE、Spark、PySpark、Dask 等分布式环境，处理数十亿级样本。提供 Python、R、Java、Scala、C 等多语言绑定，Conda/PyPI/CRAN 均可直接安装，从实验原型到生产部署都能沿用。采用 Apache-2 协议开源，持续获得活跃社区和 CI/测试基础设施的支持。

- ✨ 并行树提升算法，支持 GBDT/GBRT/GBM 等多种梯度提升形态
- ✨ 分类、回归、排序等通用机器学习任务，精度与速度兼顾
- ✨ 单机与分布式统一：Kubernetes、Hadoop、Spark、PySpark、Dask、Flink 等环境运行同一份代码
- ✨ Python、R、Java、Scala、C 等多语言绑定，覆盖主流数据科学栈
- ✨ 可扩展到数十亿级样本的大规模训练
- ✨ 与 Optuna 等超参数调优生态集成，并提供 Colab 教程示例
- 👥 适合谁：处理表格或结构化数据、追求精度和训练速度的数据科学家、算法工程师及 MLOps 团队。

`C++` · Fork 9,049 · 🔗 [官网](https://xgboost.readthedocs.io/)

### 8. [vllm-project/vllm](https://github.com/vllm-project/vllm) — ⭐ 99,464（今日 +55）

> 开源高吞吐、省显存的 LLM 推理与部署引擎，让大模型服务变得快速且低成本

vLLM 是 UC Berkeley Sky Computing Lab 起源、由 2000 多名贡献者共建的开源 LLM 推理服务库，核心解决大模型部署时吞吐低、显存吃紧的问题：PagedAttention 分页管理 KV Cache，连续批处理与 chunked prefill 让请求流水线化。安装 uv pip install vllm 即可启动 OpenAI 兼容 API 服务，也能加载 Hugging Face 上的 200+ 模型架构，支持流式输出、结构化输出与多机并行推理。

- ✨ PagedAttention 高效管理注意力 K/V 显存，配连续批处理、chunked prefill 与前缀缓存提升吞吐
- ✨ 覆盖 FP8、NVFP4、INT8/INT4、GPTQ/AWQ、GGUF 等多种量化方案，配合 FlashAttention、FlashInfer、CUTLASS 等优化内核
- ✨ 支持张量、流水线、数据、专家与上下文并行，并可做 prefill/decode 分离式部署
- ✨ 兼容 OpenAI API，另提供 Anthropic Messages API 与 gRPC，支持流式输出、工具调用与推理过程解析
- ✨ 投机解码（n-gram、EAGLE 等）、结构化输出（xgrammar/guidance）与多 LoRA 服务
- ✨ 硬件覆盖面广：NVIDIA/AMD/Intel GPU、x86/ARM/PowerPC CPU，以及 TPU、Gaudi、Ascend、Apple Silicon 等插件
- 👥 适合谁：需要自建高性能模型服务的 AI 工程师、推理平台与基础设施团队，以及做 LLM 系统研究的研究者

`Python` · Fork 26,733 · 🔗 [官网](https://vllm.ai)

### 9. [n8n-io/n8n](https://github.com/n8n-io/n8n) — ⭐ 215,246（今日 +139）

> 可自托管或云端的 fair-code 工作流自动化平台，原生支持构建和运营 AI 智能体。

n8n 是一个 fair-code（源码可见、可自托管、可扩展）的工作流自动化平台，把可视化画布和自定义代码结合起来。它要解决的是：AI 自动化从原型走向生产时，既能编排多步智能体、接入自有数据和模型，又能保留逻辑分支、人工审批和可观测性，而不是把业务流程绑死在某一家模型厂商上。用法很直接：有 Docker 就能用官方脚本或一条 docker run 命令在本地 5678 端口启动编辑器，也可以直接用云端版；在画布上拖拽节点搭建流程，需要时插入 JavaScript、Python 或 npm 包，再连接 1500+ 集成把 AI 接入现有系统。

- ✨ AI 原生：用自有数据、模型和工具构建并运营多步 AI 智能体与工作流
- ✨ 模型不锁定：可接 OpenAI、Anthropic、Google 或开源模型，切换供应商无需改动架构
- ✨ 从原型到生产：支持逻辑分支、工具调用、人工审批和完整可观测性
- ✨ 可视化 + 代码：画布拖拽搭建，按需嵌入 JavaScript、Python 和 npm 包
- ✨ 企业级能力：自托管部署，提供基于角色的访问控制、审计追踪，适配敏感数据
- ✨ 生态丰富：1500+ 集成与 9000+ 工作流模板，快速对接现有系统
- 👥 适合谁：需要把 AI 工作流落到生产、又想自托管掌控数据的开发者和自动化团队。

`TypeScript` · Fork 61,973 · 🔗 [官网](https://n8n.io)

### 10. [electron/electron](https://github.com/electron/electron) — ⭐ 124,569（今日 +17）

> 用 JavaScript、HTML 和 CSS 构建跨平台桌面应用的框架

Electron 是一个让你用 Web 技术写桌面程序的框架，底层基于 Node.js 和 Chromium。它解决的痛点是：不用为 macOS、Windows、Linux 各写一套原生界面，一套前端代码就能打包成三端桌面应用，同时还能通过 Node.js 调用本地文件、系统 API 等能力。Visual Studio Code 等大量应用都基于它构建。使用上，在项目里执行 npm install electron --save-dev 装开发依赖即可，每个版本都自带 mac、Windows、Linux 的预编译二进制。新手可以用 Electron Fiddle 跑小实验、试 API、切换 Electron 版本。

- ✨ 一套 JS/HTML/CSS 代码同时支持 macOS、Windows 和 Linux 桌面
- ✨ 内置 Node.js，可在桌面应用中直接做程序、文件、系统级操作
- ✨ 基于 Chromium，Web 前端生态和调试工具直接可用
- ✨ 每个版本提供预编译二进制，支持 Intel x64 与 Apple Silicon、arm64 等多架构
- ✨ Electron Fiddle 提供示例代码、快速运行打包和小型实验环境
- ✨ 官方文档多语言翻译（中、法、德、日、葡、俄、西）与国内镜像加速安装
- 👥 适合谁：熟悉 Web 前端、需要把产品做成三端桌面应用的开发者与团队

`C++` · Fork 18,011 · 🔗 [官网](https://electronjs.org)


## 🚀 Show HN 今日新品

[Tracking HN sentiment on AI labs and their models](https://news.ycombinator.com/item?id=51026332) · ⬆️ 399 · 💬 190

> Show HN 新工具追踪 Hacker News 对各家 AI 实验室及其模型的情感倾向，获 399 分热议。

[Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://news.ycombinator.com/item?id=51022963) · ⬆️ 316 · 💬 96

> Inferrax 是用 Rust 与 Metal 4.1 打造的 LLM 引擎，可在 23 GiB 显存中运行 95B MoE 模型。

[ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://news.ycombinator.com/item?id=50972864) · ⬆️ 157 · 💬 52

> ESP-DECT：在 5 美元的 ESP32-S3 上实现 DECT 基站，无需专用 DECT 芯片。


## 🧡 Product Hunt 今日榜

[Snugward](https://www.producthunt.com/products/snugward) · Product Hunt

> Snugward 上架 Product Hunt：帮你扫描 Mac 上泄露的 API 密钥，并清理无用垃圾。

[YoLearn Live Tutor](https://www.producthunt.com/products/yolearn-voice-tutor) · Product Hunt

> YoLearn Live Tutor：AI 直播家教可实时对话、手绘演示，并依据你的教材授课。

[GentleMail](https://www.producthunt.com/products/gentlemail) · Product Hunt

> GentleMail 是一个开源邮件平台，可直接部署在你自己的 Cloudflare 账户上。

[Browser use Permission Layer for agents](https://www.producthunt.com/products/browser-use-permission-layer-for-agents) · Product Hunt

> Browser use Permission Layer 为智能体浏览器操作增加权限层，降低使用风险。

[Things MCP](https://www.producthunt.com/products/things) · Product Hunt

> Things MCP 让 AI 助手直接帮你整理 Things 里的待办事项。


## 🇨🇳 中文独立开发 · V2EX 分享创造

[Minute Brick 上架 Google Play 了，求封闭测试小伙伴，感谢](https://www.v2ex.com/t/1267268) · 💬 0 回复

> 独立开发者宣布 Minute Brick 已上架 Google Play，正在招募封闭测试伙伴。

[做了一款 100% 离线的 iPhone 相册整理与回忆 App「留一张」：4K 视频左右同屏对比压缩、本地 CLIP 找图、往年今日 4×2 桌面小组件（送 20 枚终身码）](https://www.v2ex.com/t/1267263) · 💬 9 回复

> 做了一款 100% 离线的 iPhone 相册整理与回忆 App「留一张」：4K 视频左右同屏对比压缩、本地 CLIP …

[我的播放器 Vivid Player 现在支持 macOS 了，送波码，欢迎取用](https://www.v2ex.com/t/1267241) · 💬 11 回复

> Vivid Player 播放器现已支持 macOS，作者发帖送兑换码，欢迎取用。

[赶在圣诞前，为了烧 token 做了个网页小游戏平台「火花」，欢迎体验](https://www.v2ex.com/t/1267240) · 💬 3 回复

> 独立开发者赶在圣诞前推出网页小游戏平台「火花」，自称为烧 token 而做，欢迎体验。

[做了个 iPhone 相册 App，想从随机翻到的一张合影，找回那天还拍了什么](https://www.v2ex.com/t/1267236) · 💬 1 回复

> 独立开发者分享 iPhone 相册 App，可从随机翻到的一张合影找回当天还拍的其他照片。

## 📋 完整榜单

> ℹ️ 同一仓库 3 天内不会重复出现，往期出现过的不会重复收录

| # | 仓库 | 一句话定位 | 语言 | ⭐ | 今日 |
| --- | --- | --- | --- | --- | --- |
| 1 | [mlflow/mlflow](https://github.com/mlflow/mlflow) | 开源 AI 工程平台，覆盖 Agent、LLM 与 ML 模型的追踪、评估、监控和提示词优… | `Python` | 29,753 | +14 |
| 2 | [pydantic/pydantic](https://github.com/pydantic/pydantic) | 用 Python 类型提示做数据校验的库，快速且可扩展 | `Python` | 30,293 | +34 |
| 3 | [apache/kafka](https://github.com/apache/kafka) | Apache Kafka：分布式事件流平台，支撑高吞吐数据管道与实时流分析 | `Java` | 34,496 | +17 |
| 4 | [solidjs/solid](https://github.com/solidjs/solid) | Solid 是一个用细粒度响应式直接更新真实 DOM 的声明式 JavaScript UI… | `TypeScript` | 37,238 | +1 |
| 5 | [sveltejs/svelte](https://github.com/sveltejs/svelte) | 把声明式组件编译成高效 JavaScript，并精准更新 DOM 的 Web 框架。 | `JavaScript` | 90,279 | +24 |
| 6 | [golang/go](https://github.com/golang/go) | Go 语言官方仓库，一门让构建简单、可靠、高效软件变得容易的开源编程语言。 | `Go` | 138,445 | +45 |
| 7 | [dmlc/xgboost](https://github.com/dmlc/xgboost) | 高效、灵活、可移植的分布式梯度提升树库，单机到集群用同一套代码。 | `C++` | 29,205 | +5 |
| 8 | [vllm-project/vllm](https://github.com/vllm-project/vllm) | 开源高吞吐、省显存的 LLM 推理与部署引擎，让大模型服务变得快速且低成本 | `Python` | 99,464 | +55 |
| 9 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | 可自托管或云端的 fair-code 工作流自动化平台，原生支持构建和运营 AI 智能体。 | `TypeScript` | 215,246 | +139 |
| 10 | [electron/electron](https://github.com/electron/electron) | 用 JavaScript、HTML 和 CSS 构建跨平台桌面应用的框架 | `C++` | 124,569 | +17 |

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
