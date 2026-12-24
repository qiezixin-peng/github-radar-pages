# GitHub 每日趋势总榜 · 2026-12-24

> 数据来源：GitHub 每日趋势 23 + 每周趋势 7（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [mlflow/mlflow](https://github.com/mlflow/mlflow) · `新上榜`

⭐ 29,436 · 今日 +14 · Python · Apache-2.0

**定位：** 面向 Agent、LLM 与 ML 模型的开源 AI 工程平台，帮助团队追踪、评估、监控并优化生产应用，同时控制成本与模型数据访问。

MLflow 是一个开源 AI 工程平台，覆盖 LLM/Agent 可观测性、评估、提示管理与优化，以及 AI Gateway。其追踪功能基于 OpenTelemetry，可接入任意 LLM 提供商和 Agent 框架，记录完整调用链路并查看成本与安全指标；评估提供 50+ 内置指标和 LLM 裁判，也可自定义。平台可通过 Docker、Kubernetes 或云自托管，支持 Python、TypeScript/JavaScript、Java 等语言，并原生集成 OpenTelemetry 与 MCP。

**核心能力与机制：**
- 基于 OpenTelemetry 捕获 LLM 应用和 Agent 的完整调用轨迹，支持任意 LLM 提供商与 Agent 框架，便于观测生产质量、成本与安全。
- 提供系统化评估能力，内置 50+ 指标和 LLM 裁判，可跟踪质量随时间变化并在上线前发现回归，也支持自定义评估。
- 提示可版本化、测试与部署并保留完整血缘；另有自动提示优化算法，用于提升性能。
- AI Gateway 提供统一 LLM 提供商接口，支持路由、限流、降级、成本控制、凭据管理、护栏与 A/B 测试流量拆分。

- **技术生态**：Python / TypeScript/JavaScript / Java / OpenTelemetry / MCP / Docker/Kubernetes
- **上手参考**：可先运行 `uvx mlflow server` 启动 MLflow 服务器，再在代码中设置追踪端点并调用 `mlflow.openai.autolog()` 启用日志，随后运行应用代码，在 http://localhost:5000 的 UI 查看追踪与指标。README 也提供通过 curl 运行 setup.sh 的向导，适合已安装 Claude Code、Codex 或 OpenCode 的项目。
- **适合人群**：适合正在开发或上线 LLM/Agent 应用、需要统一追踪与评估的团队，以及希望自托管并控制模型成本与数据访问的组织。建议重点看 GenAI 追踪、评估与 AI Gateway 文档，及自托管部署说明；README 未给出详细性能数据，涉及具体成本与扩展表现需结合实际部署验证。
- **客观备注**：主要依赖云服务或自建基础设施，AI Gateway 与自托管部署可能带来运维、网络与成本开销；README 未披露详细性能与扩展数据，需按场景验证。

---

## 每日趋势 #2 · [pydantic/pydantic](https://github.com/pydantic/pydantic) · `新上榜`

⭐ 30,129 · 今日 +34 · Python · MIT

**定位：** 基于 Python 类型提示的数据校验工具，用模型定义约束输入并自动转换，面向需要可靠解析与校验的 Python 开发者。

Pydantic 让开发者用 Python 类型定义数据模型（如继承 BaseModel 的类），传入外部数据时按类型提示校验并转换，失败则报错；README 示例中字符串 id 变成 int、时间字符串变成 datetime、数字字符串列表元素也被转换。定位为快速、可扩展的校验库，并与 linter/IDE 协作；V2 是自底重写的版本，性能与功能较 V1 增强但有破坏性变更，且内置 V1 便于增量迁移。

**核心能力与机制：**
- 用 Python 类型提示定义数据模型，校验并转换外部数据，示例中 id、时间戳与 friends 列表均被正确转换。
- 支持可选字段与默认值等模型定义，README 示例含 id: int、name 默认值、signup_ts 可选 datetime 与 friends 列表。
- V2 系自底重写，提供新特性与性能改进并含破坏性变更；同时内置 V1，可用 from pydantic import v1 做增量迁移。

- **技术生态**：Python / 类型提示 / JSON Schema / Pydantic V2 / pip / conda
- **上手参考**：执行 pip install -U pydantic 或 conda install pydantic -c conda-forge 安装；然后用 from pydantic import BaseModel 定义模型并传入数据校验。README 另指向文档中的更多安装选项。
- **适合人群**：适合正在做 Python 数据解析、API 输入校验或模型定义的开发者。进仓库可重点看 V2 迁移说明、核心校验/转换机制文档，以及 V1 与 V2 兼容与升级路径。
- **客观备注**：V2 与 V1 存在破坏性差异，升级需按迁移文档处理；具体性能与功能表现应以文档和实测为准，README 未列完整限制。

---

## 每日趋势 #3 · [apache/kafka](https://github.com/apache/kafka) · `新上榜`

⭐ 34,444 · 今日 +17 · Java · Apache-2.0

**定位：** Apache Kafka 是 Java 编写的分布式事件流平台，用于构建高性能数据管道、流式分析与关键应用。

Apache Kafka 是一个开源分布式事件流平台，面向需要高性能数据管道、流式分析、数据集成和关键任务应用的团队。它以 Java 实现，支持 Scala 2.13，构建与测试使用 Java 17 和 25；客户端与流模块的 javac 目标为 11，其余模块为 17。仓库提供 Gradle 构建、JAR 生成、测试、覆盖率报告和二进制发布打包等流程，实际使用通常参考官方快速开始。

**核心能力与机制：**
- 作为分布式事件流平台，支持高性能数据管道、流式分析、数据集成和关键任务应用。
- 使用 Java 实现，构建与测试兼容 Java 17 和 25，并明确客户端/流模块与其他模块的 Java 目标版本。
- 提供 Gradle 构建、JAR、源 JAR、Javadoc/Scaladoc、单元与集成测试、覆盖率报告和发布 tarball 等开发流程。

- **技术生态**：Java / Scala 2.13 / Gradle / Javadoc/Scaladoc / JUnit/测试插件 / Apache-2.0
- **上手参考**：安装 Java 后，可运行 ./gradlew jar 构建 JAR，并按 https://kafka.apache.org/quickstart 的说明操作；也可用 ./gradlew test 运行测试。
- **适合人群**：适合关注分布式消息/事件流、数据管道和流处理的开发者与团队。建议重点看官方快速开始、客户端与 Streams 模块文档，以及构建/测试与发布流程。
- **客观备注**：README 未提供运行成本、集群部署细节或商业支持信息；使用前需自行满足 Java 环境并参考官方文档。

---

## 每日趋势 #4 · [solidjs/solid](https://github.com/solidjs/solid) · `新上榜`

⭐ 37,181 · 今日 - · TypeScript · MIT

**定位：** Solid 是一个无虚拟 DOM、编译为真实 DOM 操作的响应式 UI 库，面向需要高性能、细粒度更新的 Web 应用开发者。

Solid 用编译时将 JSX 转换为真实 DOM 节点的方式构建界面，组件函数只在挂载时执行一次；状态变化时，依赖该状态的表达式会自动订阅并只更新对应 DOM 位置，避免虚拟 DOM 比对。它提供 createSignal、createMemo、createStore 等响应式原语，更新按微任务批处理，并提供 flush 用于同步互操作；还支持 Promise/AsyncIterable 的异步计算、SSR 流式渲染与渐进式水合，以及通过 @solidjs/universal 构建自定义渲染器。

**核心能力与机制：**
- 编译 JSX 为真实 DOM 操作，组件函数运行一次，只有依赖变化的表达式更新，不使用虚拟 DOM diff。
- 自动依赖追踪：读取响应式状态即建立订阅，配合 createSignal、createMemo、createStore 实现细粒度更新。
- 支持异步计算与 Promise/AsyncIterable，并提供 SSR 流式渲染和渐进式水合。
- 提供 createOptimistic、createOptimisticStore 及 action(...) 结构化变更，适合乐观 UI 与状态更新场景。

- **技术生态**：TypeScript / JSX / SolidJS / @solidjs/web / Vite / 响应式系统
- **上手参考**：可使用 npx degit solidjs/templates/solid-v2/basic my-app 生成模板，进入目录后 npm install 并运行 npm run dev；也可在现有 Vite 项目中安装 solid-js、@solidjs/web 与 @solidjs/vite-plugin，并配置 JSX 类型。
- **适合人群**：适合关注高性能前端渲染、细粒度响应式和无虚拟 DOM 的开发者；建议重点看编译输出、响应式原语文档、SSR/水合说明以及 Solid 1.x 到 2.0 的迁移指南。
- **客观备注**：需配合构建工具与 JSX 配置使用，Solid 2.0 API 较 1.x 变化较大；具体性能与生态适配需按项目场景验证。

---

## 每日趋势 #5 · [sveltejs/svelte](https://github.com/sveltejs/svelte) · `新上榜`

⭐ 90,225 · 今日 +24 · JavaScript · MIT

**定位：** Svelte 是一款编译型前端框架，用声明式组件生成高效 JavaScript，精准更新 DOM，面向 Web 应用开发者。

Svelte 把开发者声明式编写的组件交给编译器处理，编译后输出高效 JavaScript，并在运行时只做必要的 DOM 更新，减少传统框架在浏览器侧的开销。它主要用于构建 Web 应用，采用编译器加组件的形态，适合希望把 UI 逻辑写成声明式代码的开发者；README 仅说明其编译与 DOM 更新机制，未展开具体生态与命令。

**核心能力与机制：**
- Svelte 是编译器，将声明式组件转换为高效 JavaScript。
- 编译结果针对 DOM 做手术式更新，避免不必要的整体操作。
- MIT 开源，由志愿者持续开发，并设有路线图与贡献指南。

- **技术生态**：JavaScript / compiler / template / UI / MIT 许可
- **适合人群**：适合关注前端框架与编译器原理的开发者；建议深入 packages/svelte 源码、编译输出与路线图，比较其声明式组件和运行时更新方式。
- **客观备注**：README 未提供安装、版本或生态细节，实际使用前需自行查阅官方文档；主要依赖开源社区与捐赠支持。

---

## 每日趋势 #6 · [golang/go](https://github.com/golang/go) · `新上榜`

⭐ 138,392 · 今日 +45 · Go · BSD-3-Clause

**定位：** Go 编程语言官方仓库，提供简单、可靠、高效软件的开源语言实现与安装、贡献指南。

Go 是开源编程语言，目标是让构建简单、可靠且高效的软件更轻松。该仓库包含 Go 语言源码与工具链，官方二进制发行版可从 go.dev/dl 获取，若无对应平台二进制则可从源码安装。贡献者需遵循 go.dev/doc/contribute 的指南，问题与提案走 issue tracker。

**核心能力与机制：**
- 定位为开源编程语言，强调构建简单、可靠和高效的软件。
- 提供官方二进制发行版下载与安装说明，覆盖多操作系统与架构。
- 支持从源码安装，适合二进制发行版不可用的平台与架构组合。
- 贡献流程明确，指向贡献指南，并区分 bug 报告与提案的 issue tracker 使用。

- **技术生态**：Go / 开源编程语言 / BSD-3-Clause / 二进制发行版 / 源码安装
- **上手参考**：访问 https://go.dev/dl/ 下载官方二进制发行版，再按 https://go.dev/doc/install 安装；若无对应平台二进制，按 https://go.dev/doc/install/source 从源码安装。
- **适合人群**：适合使用或评估 Go 语言的开发者与贡献者。建议重点看官方下载/安装文档、贡献指南，以及 issue tracker 与问题提问渠道的区分。
- **客观备注**：README 未提及运行时性能数据或具体功能清单；使用前需按平台选择二进制或源码安装，并遵守 BSD-3-Clause 许可与贡献规范。

---

## 每日趋势 #7 · [dmlc/xgboost](https://github.com/dmlc/xgboost) · `新上榜`

⭐ 29,157 · 今日 +5 · C++ · Apache-2.0

**定位：** XGBoost 是一个高效、灵活、可移植的分布式梯度提升库，面向数据科学家与工程师，用于快速准确地解决各类机器学习问题。

XGBoost 实现了 Gradient Boosting 框架下的机器学习算法，核心是并行树 boosting（GBDT/GBM），能以较快速度和较高准确度解决许多数据科学问题。它同一代码可运行于单机及 Kubernetes、Hadoop、SGE、Dask、Spark、PySpark 等分布式环境，适合处理超十亿量级示例的任务，提供 Python、R、Java、Scala、C 等多语言接口。

**核心能力与机制：**
- 提供并行树 boosting（GBDT/GBM），在快速与准确之间取得平衡，适合多种数据科学问题。
- 设计目标为高效、灵活、可移植，同一代码可在单机和多种分布式环境运行。
- 可处理超十亿示例规模的数据问题，并支持 Python、R、Java、Scala、C 等语言。

- **技术生态**：C++ / Gradient Boosting / GBDT / Distributed Computing / Python / R
- **适合人群**：适合使用梯度提升进行表格数据建模、需要分布式或大规模训练的数据科学家与工程师。可重点看官方文档、示例 demo 与分布式环境支持说明，并对比其在单机与集群场景下的性能与易用性。
- **客观备注**：README 未列明明显限制；但实际使用可能涉及分布式环境配置、数据规模与计算资源成本，具体取决于任务与部署方式。

---

## 每日趋势 #8 · [vllm-project/vllm](https://github.com/vllm-project/vllm) · `新上榜`

⭐ 99,412 · 今日 +55 · Python · Apache-2.0

**定位：** vLLM 是面向 LLM 的高吞吐、内存高效推理与服务引擎，支持 200+ 模型，适合开发者与部署团队快速构建高性能推理服务。

vLLM 是一个用于 LLM 推理与服务的 Python 库，源自 UC Berkeley Sky Computing Lab，主打高吞吐与显存效率。它通过 PagedAttention 管理注意力 KV 内存，结合连续批处理、分块预填充、前缀缓存、CUDA/HIP 图、量化与优化内核等能力提升吞吐；提供 OpenAI 兼容 API 服务，并支持分布式并行、流式输出、结构化输出、工具调用与多 LoRA 等场景，可在 NVIDIA、AMD、Intel GPU 及 CPU 等硬件上运行。

**核心能力与机制：**
- 用 PagedAttention 高效管理注意力 KV 内存，并结合连续批处理、分块预填充与前缀缓存提升服务吞吐。
- 支持 FP8、MXFP8/MXFP4、NVFP4、INT8、INT4、GPTQ/AWQ、GGUF、compressed-tensors、ModelOpt、TorchAO 等量化方案。
- 集成 FlashAttention、FlashInfer、TRTLLM-GEN、FlashMLA、Triton 等注意力内核，以及 CUTLASS、TRTLLM-GEN、CuTeDSL 等 GEMM/MoE 优化。
- 提供 OpenAI 兼容 API 服务器，并支持 Anthropic Messages API、gRPC、流式输出、结构化输出、工具调用与推理解析器。

- **技术生态**：Python / PyTorch / torch.compile / CUDA / HIP / Hugging Face Transformers / PagedAttention / OpenAI-compatible API
- **上手参考**：推荐使用 uv 安装：uv pip install vllm；然后运行 vllm download-kernels 预编译内核以加快启动。也可 pip 安装，或从源码构建开发版本。
- **适合人群**：适合需要部署 LLM 推理服务的开发者、平台团队与研究者。建议重点看 PagedAttention 与批处理/调度文档、量化与硬件支持说明，以及 OpenAI 兼容服务的快速启动与性能对比。
- **客观备注**：依赖 GPU/硬件与 CUDA/HIP 等环境，量化、内核与硬件插件支持可能因版本和设备而异；生产使用前需按场景验证吞吐、显存与成本。

---

## 每日趋势 #9 · [n8n-io/n8n](https://github.com/n8n-io/n8n) · `新上榜`

⭐ 215,126 · 今日 +139 · TypeScript · Other

**定位：** n8n 是一款面向 AI 代理与工作流自动化的可视化平台，支持自定义代码、自托管或云端，并连接 1500+ 集成。

n8n 提供可视化画布与自定义代码相结合的工作流构建方式，用户可拖拽节点搭建多步 AI 流程，也用 JavaScript、Python 和 npm 包补充复杂逻辑。它支持接入 OpenAI、Anthropic、Google 或开源模型，可设计工具调用、人工审批与可观测性，适合从原型到生产部署。运行形态包括自托管（Docker）或云服务，编辑器默认在 localhost:5678 访问。

**核心能力与机制：**
- 可视化画布加代码节点：用 JavaScript、Python 和 npm 扩展 AI 工作流，兼顾低代码构建与高级定制。
- 模型灵活且可切换：支持 OpenAI、Anthropic、Google 或开源模型，替换提供商不必重构架构。
- 多步 AI 流程与生产能力：含逻辑、工具使用、人工审批和可观测性，面向原型到生产。
- 集成与模板丰富：提供 1500+ 集成和 9000+ 工作流模板，便于把 AI 接入既有系统。

- **技术生态**：TypeScript / Node.js / Docker / JavaScript / Python / AI/LLM 集成
- **上手参考**：需 Docker 后，可运行 curl -fsSL https://get.n8n.io | sh 安装；或手动执行 docker volume create n8n_data 并运行 docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n，随后访问 http://localhost:5678。
- **适合人群**：适合需要可视化自动化并嵌入 AI 代理的开发者、运维和企业团队。建议重点看文档中的 AI/LangChain 指南、集成列表、Docker 自托管部署以及许可证与企业功能边界。
- **客观备注**：使用 fair-code 许可（Sustainable Use License/企业许可），自托管与企业功能可能受许可限制；依赖 Docker 及外部模型/集成服务，可能涉及 API 成本与数据合规。

---

## 每日趋势 #10 · [electron/electron](https://github.com/electron/electron) · `新上榜`

⭐ 124,506 · 今日 +17 · C++ · MIT

**定位：** 基于 Node.js 与 Chromium 的跨平台桌面应用框架，让开发者用 JavaScript、HTML、CSS 构建 macOS、Windows、Linux 桌面软件。

Electron 把 Chromium 渲染引擎与 Node.js 运行时打包进同一个桌面应用，开发者用 Web 技术写界面和逻辑，再由 Electron 提供系统级能力与进程模型，运行于桌面端。它面向需要图形界面、跨平台发行的应用开发者，常见于 VS Code 等桌面软件。典型形态是通过 npm 安装 prebuilt 二进制并作为开发依赖，应用可在 macOS、Windows、Linux 上运行；也提供 Electron Fiddle 用于小实验、运行与打包。

**核心能力与机制：**
- 基于 Node.js 和 Chromium，允许用 JavaScript、HTML、CSS 开发跨平台桌面应用。
- 每个 Electron release 提供 macOS、Windows、Linux 的预编译二进制，覆盖 x64 与 arm64 架构。
- macOS 支持 Ventura 及更高版本，Windows 支持 Windows 10 及更高版本；Linux 面向仍受 Chromium 与发行版支持的主要发行版。
- 可通过 npm 安装 electron 开发依赖，也可在 Node 脚本中获取二进制路径并用 child_process 启动。

- **技术生态**：C++ / JavaScript / HTML / CSS / Node.js / Chromium
- **上手参考**：使用 npm 安装 Electron 开发依赖：npm install electron --save-dev。README 未给出完整运行示例，安装与排障可参考 docs/tutorial/installation.md。
- **适合人群**：适合需要构建或评估跨平台桌面应用的开发者。建议重点看安装与版本管理文档、平台支持说明，以及 Electron Fiddle 的小实验流程；涉及具体 API 时再查官方文档。
- **客观备注**：需按 Chromium 与 Node.js 版本处理更新、平台与发行版支持，并依赖预构建二进制与 npm 安装；README 未说明具体性能或资源开销。

---

## 每日趋势 #11 · [eslint/eslint](https://github.com/eslint/eslint) · `新上榜`

⭐ 27,773 · 今日 +4 · JavaScript · MIT

**定位：** ESLint 是一个用于 ECMAScript/JavaScript 代码的可插拔静态代码检查工具，能识别并报告代码中的问题，并可自动修复。

ESLint 通过 Espree 解析 JavaScript 代码，生成 AST 并评估代码中的模式，报告潜在问题。它完全可插拔，每个规则都可视为插件，可运行时添加；配置写在 eslint.config.js 中，规则可设为关闭、警告或错误，便于按项目需要控制。它主要以命令行工具形式使用，可对单个文件或目录运行，并配合 npm init @eslint/config 初始化配置。

**核心能力与机制：**
- 使用 Espree 解析 JavaScript，并基于 AST 评估代码中的模式。
- 完全可插拔，每个规则都是插件，可在运行时添加更多规则。
- 原生支持解析 JSX 语法，但需在配置中启用。
- 规则可设置为 off、warn 或 error，警告不影响退出码，错误会使退出码为 1。

- **技术生态**：JavaScript / Node.js / Espree / AST / ESLint 规则/插件 / eslint.config.js
- **上手参考**：需安装 Node.js（^20.19.0、^22.13.0 或 >=24）并支持 SSL 与 ICU。可运行 npm init @eslint/config@latest 初始化配置，然后用 npx eslint yourfile.js 检查文件或目录；使用 pnpm 时建议配置 .npmrc 设 auto-install-peers=true 和 node-linker=hoisted。
- **适合人群**：适合使用 JavaScript/TypeScript 并希望统一代码质量与问题检查的开发者和团队。建议重点看 ESLint 配置文档、规则列表以及插件/可扩展规则的实现方式，结合实际项目配置评估规则与自动修复能力。
- **客观备注**：依赖 Node.js 运行环境，规则与配置需按项目维护；部分功能如 JSX 解析需在配置中启用，自动修复能力与具体规则相关。

---

## 每日趋势 #12 · [ruvnet/RuView](https://github.com/ruvnet/RuView) · `新上榜`

⭐ 110,046 · 今日 +649 · Rust · MIT

**定位：** 用普通WiFi信号（ESP32传感器采集CSI）做无摄像头的空间感知，能探测人体、呼吸心率与活动，接入Home Assistant等智能家居。

RuView把WiFi路由器和低成本ESP32传感器捕获的信道状态信息（CSI）转化为空间智能：人移动、呼吸或静止都会扰动电磁波，系统据此识别在场与人数、呼吸与心率、步行/坐姿/跌倒等活动、房间与家具移动，并可做无摄像头姿态估计与睡眠监测。它提供本地自动化HOMECORE、CSI记录与模型训练流程，以及可接Home Assistant（MQTT）、Apple Home/Google Home/Alexa/SmartThings（HAP/Matter桥接）的集成；另有RuView MetaHarness用于AI辅助上线、校准与验证。

**核心能力与机制：**
- 利用ESP32等低成本传感器采集WiFi CSI，通过人体对电磁波的扰动检测在场、计数、移动与穿墙感知。
- 可接触式测量呼吸率与心率，并支持睡眠阶段分类与睡眠呼吸暂停筛查等睡眠质量监测。
- 从时间序列CSI做活动识别（行走、坐姿、手势、跌倒），并用RF指纹识别房间、检测家具移动与新物体。
- 每节点提供21个实体（11条原始信号+10个推断语义状态），并可通过MQTT接入Home Assistant或作为Matter桥接接入Apple/Google/Alexa/SmartThings。

- **技术生态**：Rust / ESP32 / 固件 / WiFi CSI（信道状态信息） / Home Assistant / MQTT / Matter / HAP / MCP / WASM
- **上手参考**：README给出AI工具箱命令：npx @ruvnet/ruview@0.9.1 doctor 检查本地环境；guidance 按主题获取带来源引导；devices 查看设备；esp32 --watch 查看ESP32/Realtek RAC1节点实时CSI，--seconds 45 --analyze 做分析。硬件与具体安装需按README/Hardware与文档展开。
- **适合人群**：适合智能家居、物联网、无摄像头远程健康/在场感知与边缘AI开发者。建议重点看ESP32固件与CSI采集、Home Assistant/Matter集成、模型训练与验证文档，以及MetaHarness的MCP/Claude Code接入与准确性诚实检查。
- **客观备注**：准确性依赖真实数据与硬件校准，README称统一RF世界模型准确性仍为合成数据阶段；需ESP32等传感器与家庭网络，涉及隐私与误报/健康筛查边界。

---

## 每日趋势 #13 · [gohugoio/hugo](https://github.com/gohugoio/hugo) · `新上榜`

⭐ 90,859 · 今日 +14 · Go · Apache-2.0

**定位：** 用 Go 编写的快速静态站点生成器，面向博客、文档与企业站点，通过高效模板与资产管线在秒内渲染完整网站。

Hugo 是用 Go 编写的静态站点生成器，主打速度与灵活性：它用高级模板系统和快速资产管线渲染完整站点，常在秒内完成。开发时可用内置 web server 即时预览内容、结构与样式变化，构建后可部署到主机或通过 Git 提供方自动构建。适合官网、文档、图片集、落地页、博客、简历等场景，并支持多语言与分类体系。资产处理涵盖 CSS、图片、JavaScript、Sass 与 Tailwind 等转换、压缩、源映射与 SRI 哈希。另有 Hugo Modules，可通过公共或私有 Git 仓库复用内容、资源、数据、翻译、主题与模板。

**核心能力与机制：**
- 以 Go 实现并强调速度，能在秒内渲染完整站点，常少于秒，适合高频构建与预览。
- 内置开发 web server，可即时查看内容、结构、行为与表现的变化。
- 资产管线支持 CSS/JS/Sass/Tailwind 处理，以及图片转换、缩放、裁剪、滤镜与元数据提取。
- Hugo Modules 可通过公共或私有 Git 仓库复用内容、资源、数据、翻译、主题与模板。

- **技术生态**：Go / 静态站点生成 / Hugo Modules / 模板系统 / 资产管线 / Sass/Tailwind/PostCSS
- **上手参考**：可从预构建二进制、包管理器或包仓库安装；也可从源码构建，需安装 Git 与 Go 1.27.0 或更高版本。标准版命令：CGO_ENABLED=0 go install github.com/gohugoio/hugo@latest；部署版加 -tags withdeploy。
- **适合人群**：适合需要快速构建博客、文档或企业站点的开发者与内容运营。进仓库可重点看安装与特性文档、Hugo Modules 说明，以及标准版与部署版的差异。
- **客观备注**：标准版不含直接云部署能力；从源码构建需 Git 与较新 Go 版本，且依赖外部 Git 仓库的模块可能带来网络与供应链注意。

---

## 每日趋势 #14 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 168,532 · 今日 +1,249 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，生成多平台专业设计系统，帮开发者快速产出符合审美与可访问性的界面方案。

这是一个可接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等 AI 编程工具的设计技能，核心是 Design System Generator：根据项目需求与目标场景，推理出推荐模式、风格、配色、字体、关键效果与需避免的反模式，并给出性能与可访问性提示。它以技能/规则形式工作，适合在生成 UI 代码前先对齐设计语言，减少从零审美发散；README 示例显示输出可包含具体色值与字体组合。

**核心能力与机制：**
- v2.0 设计系统生成器：分析项目需求，秒级生成定制化设计系统，含模式、风格、配色、字体与效果建议。
- 输出包含具体设计 token 示例，如 Serenity Spa 场景下的主色 #E8B4B8、辅助色 #A8D5BA 与 CTA 色 #D4AF37。
- 提供 Anti-patterns 避坑清单，并标注性能成本与可访问性风险，便于开发者在实现前校验。
- 面向多平台与多框架，并支持多语言文档，便于不同团队与地区使用。

- **技术生态**：Python / AI Skill / Claude Code / Cursor AI / Codex / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可按仓库与所用 AI 工具的技能/插件接入方式，将该 skill 配置到 Claude Code、Cursor、Codex、Copilot 或 Antigravity 等环境后，再向助手描述项目需求以生成设计系统。
- **适合人群**：适合经常用 AI 编码助手搭建前端/产品界面的开发与设计团队，适合在 UI 生成前统一视觉基线。建议重点看 Design System Generator 的输出规则、平台/框架适配与性能/可访问性提示，以及与手工设计系统的对比。
- **客观备注**：设计建议可能依赖具体项目上下文与工具集成，性能与可访问性提示需人工验证；README 未说明完整安装与计费/模型依赖细节。

---

## 每日趋势 #15 · [mongodb/mongo](https://github.com/mongodb/mongo) · `新上榜`

⭐ 28,777 · 今日 +7 · C++ · Other

**定位：** MongoDB 数据库服务器与分片路由的开源源码仓库，提供 mongod 服务、mongos 路由和 mongosh 客户端，面向需要文档型 NoSQL 存储的开发者。

MongoDB 是面向文档的数据库，核心组件包括数据库服务器 mongod 和分片路由 mongos；README 说明可从社区下载、Homebrew 或 Docker 镜像启动，并用 mongosh 连接 localhost 的 test 数据库。仓库同时提供构建说明、打包脚本、驱动链接和 Compass 安装脚本，运行形态以本地或服务端数据库进程为主，适合需要文档存储、扩展和分片能力的应用。

**核心能力与机制：**
- 仓库包含 mongod 数据库服务器与 mongos 分片路由两个核心组件，支持单机启动和分片架构。
- 提供 mongosh  shell，默认连接 localhost 的 test 数据库，并可通过 ./mongod --help 查看命令行选项。
- 支持通过 Homebrew、Docker 镜像或社区下载包安装，并提供 install_compass 脚本安装 MongoDB Compass。
- 提供 buildscripts/packager.py 生成 RPM 和 Debian 包，并链接多语言客户端驱动与官方文档。

- **技术生态**：C++ / MongoDB / NoSQL / mongod / mongos / mongosh
- **上手参考**：README 给出社区下载链接、Homebrew 方式（brew tap mongodb/brew）和 Docker 镜像（docker pull mongodb/mongodb-community-server）；也可从源码构建，构建见 docs/building.md。
- **适合人群**：适合使用或评估 MongoDB 文档数据库的开发者、运维和服务器二次开发者；建议重点看 docs/building.md、运行与分片组件说明，以及打包和驱动文档。
- **客观备注**：README 未提供具体性能数据或功能细节；许可证为 SSPL v1（2018-10-16 后版本），使用前需注意许可证约束。

---

## 每日趋势 #16 · [keycloak/keycloak](https://github.com/keycloak/keycloak) · `新上榜`

⭐ 38,575 · 今日 +23 · Java · Apache-2.0

**定位：** Keycloak 是面向应用与服务的开源身份与访问管理平台，帮开发者省去自建用户存储和认证的繁琐。

Keycloak 提供用户联邦、强认证、用户管理与细粒度授权，开发者无需自行存储用户或实现认证逻辑。它可作为服务端运行，应用通过认证流程接入；也提供 Java 适配器与客户端库等配套组件。README 给出本地启动方式：下载发行版后运行 bin/kc.[sh|bat] start-dev，或用 Docker 镜像 quay.io/keycloak/keycloak 启动。

**核心能力与机制：**
- 提供用户联邦、强认证、用户管理与细粒度授权，减少应用自建用户和认证逻辑。
- 支持 OIDC 与 SAML 协议，面向现代应用和服务的身份访问集成。
- 可通过发行版命令或 Docker 快速启动开发环境，适合本地试用与集成。

- **技术生态**：Java / OIDC / SAML / Docker / Apache-2.0
- **上手参考**：下载 Keycloak 发行版并解压，运行 bin/kc.[sh|bat] start-dev；或执行 docker run quay.io/keycloak/keycloak start-dev。
- **适合人群**：适合需要统一身份认证、用户管理与授权的应用开发者。建议重点看文档中的快速开始、认证与授权能力，以及与现有用户存储/系统集成的方案。
- **客观备注**：主要依赖 Java 运行与外部身份源/协议集成，生产部署需按文档配置；README 未提供完整运维与性能细节。

---

## 每日趋势 #17 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 8,602 · 今日 +851 · Python · MIT

**定位：** 用浏览器抓取网站网络流量，自动生成可用的类型化 API 客户端，省去手动查 DevTools 和拼接 cURL。

Reverse API Engineer 把“访问网站—捕获请求—生成客户端”流程自动化：用户给出网站与目标（如抓取 Apple 招聘岗位），浏览器由用户操作或 AI 代理驱动，网络记录为 HAR 文件，再由配置的模型读取流量，生成 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C 或 PowerShell 客户端。支持 agent 模式（默认，经 Node 浏览器工具/Playwright 或 Chrome DevTools MCP，或 Vercel agent-browser CLI）与 manual 模式（本地 Playwright）。也提供 coding agent skill，便于 Claude Code、Codex、Cursor、OpenCode 等驱动 CLI。

**核心能力与机制：**
- 通过浏览器访问网站并捕获 HAR 网络流量，避免手动打开 DevTools、复制 cURL 并手工组装客户端。
- 可由 AI 代理自主驱动浏览器捕获，也支持用户手动操作浏览器，生成对应接口客户端。
- 生成代码覆盖 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 等多种语言。
- 提供 RAE Desktop 演示，可将 Airbnb 搜索转为返回 18 条纽约住宿（含价格与评分）的 Python 客户端。

- **技术生态**：Python / HAR 网络捕获 / Playwright / Chrome DevTools MCP / Node.js / AI 模型驱动代码生成
- **上手参考**：可用 uv tool install reverse-api-engineer 或 pip install reverse-api-engineer 安装；agent 模式默认经 Node 浏览器工具。若用 manual 模式，安装 reverse-api-engineer[manual] 并运行 playwright install chromium。安装后运行 reverse-api-engineer，输入目标如“fetch all apple jobs from their careers page”，浏览器打开后操作并关闭，生成 ./scripts/apple_jobs_api/ 下的客户端。
- **适合人群**：适合需要快速把网站变成可调用接口的开发者，尤其想批量获取数据或复用前端交互背后 API 的人。进仓库可重点看 HAR 捕获与模型生成流程、agent 模式 provider 配置，以及各语言客户端生成示例。
- **客观备注**：依赖配置的 AI 模型与浏览器/Node 环境，agent 模式需 Chrome/Node 版本或远程调试配置；部分模式不保存 HAR，无法用 engineer 模式重新生成。

---

## 每日趋势 #18 · [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · `连续上榜`

⭐ 11,161 · 今日 +2,957 · Python · Apache-2.0

**定位：** NVIDIA 实验性计算机使用 Agent 与 CLI，能在隔离目标机上驱动桌面、浏览器和终端，并审查工具审批与执行记录。

NOCA 面向安全计算机使用研究，提供 Agent、CLI 与目标机服务：CLI 管理目标 VM（Multipass 或 SSH 机器）和 OpenShell 沙箱，Agent 在沙箱内用计算机、浏览器和终端工具把自然语言任务转成动作，并通过 HTTPS 调用目标机服务；模型请求经 CLI 路由，凭据不进入沙箱。适合运行实验、比较模型与配置，并检查任务状态、事件日志和工具审批。

**核心能力与机制：**
- Agent 运行在 OpenShell 沙箱中，沙箱与目标机器分离，目标机控制器通过目标用户会话操作桌面、浏览器和终端。
- CLI 创建和管理 VM 及沙箱，路由模型请求，启动和监控任务，并支持读取日志、响应输入请求、审查工具审批和控制执行。
- README 报告 OSWorld 1.0 用 Claude Opus 5.5 完成 360 项任务的全成功率 88.1%（含部分信用 90.8%），并列出 WebArena-Verified、MyPCBench、WeaveBench 等结果。
- 一个终端可编排八个 VM、八个沙箱和八个任务并行运行，适合批量实验与评估。

- **技术生态**：Python / Go / OpenShell / Multipass / SSH / HTTPS
- **上手参考**：按 README quickstart 配置 NOCA，运行首个任务并检查答案与记录动作；再从 repeatable examples 选择任务。具体安装与启动命令以 README/文档为准。
- **适合人群**：适合研究 AI 代理计算机使用、沙箱安全与模型评估的开发者和研究者；进仓库可重点看架构文档、CLI 参考、安全/工具审批机制及可重复示例与基准测试。
- **客观备注**：README 标注为实验性研究工具，依赖 OpenShell 沙箱、目标 VM/SSH 及模型服务；基准结果绑定特定模型与任务集，复现与成本需自行评估。

---

## 每日趋势 #19 · [earendil-works/pi](https://github.com/earendil-works/pi) · `连续上榜`

⭐ 128,968 · 今日 +526 · TypeScript · MIT

**定位：** 一个极简可扩展的 AI agent 工具包，提供统一 LLM API、agent 循环、TUI 与编码代理 CLI，适配自定义工作流。

Pi 是一个可自定义的 agent 运行框架，核心由 pi-ai 统一多提供商 LLM API、pi-agent-core 带工具调用与状态管理的 agent 运行时、pi-tui 差分渲染终端 UI，以及 pi-coding-agent 交互式编码 CLI 组成。它支持扩展、技能、提示模板与主题，并可打包成 npm 或 git 包分享；既可交互使用，也支持 print/JSON 模式、RPC 和 TypeScript SDK 构建应用。README 明确它不内置子代理与计划模式，默认由用户权限运行。

**核心能力与机制：**
- pi-ai 提供 OpenAI、Anthropic、Google 等多提供商的统一 LLM API，简化多模型接入。
- pi-agent-core 实现带工具调用与状态管理的 agent 运行时，可用于构建自定义 agent 应用。
- pi-coding-agent 提供交互式编码 CLI，并支持扩展、技能、提示模板、主题和 npm/git 包分发。
- 支持交互、print/JSON 自动化、RPC 控制及 TypeScript SDK，适配不同集成形态。

- **技术生态**：TypeScript / Node.js 22.19+ / Terminal UI (TUI) / LLM API / npm / Nix
- **上手参考**：安装 CLI：curl -fsSL https://pi.dev/install.sh | sh；Windows 用 PowerShell 执行 install.ps1。需 Node.js 22.19+，进入项目目录运行 pi，先在 Pi 内执行 /login 连接订阅或 API Key，再给任务。也可用 npm install -g --ignore-scripts @earendil-works/pi-coding-agent 或 nix run github:earendil-works/pi/stable。
- **适合人群**：适合希望用编码 agent 辅助开发、并希望按自身工作流扩展的开发者。建议重点看 coding-agent 的扩展/技能/CLI 文档，以及 pi-ai、pi-agent-core 的接口设计；若需权限隔离，应自行容器化或沙箱。
- **客观备注**：无内置权限系统，默认以启动用户权限运行文件、进程、网络和凭据访问；需自行容器化或沙箱。README 还称不含子代理与计划模式，相关能力需自行构建或安装包。

---

## 每日趋势 #20 · [appwrite/appwrite](https://github.com/appwrite/appwrite) · `新上榜`

⭐ 59,211 · 今日 +34 · TypeScript · BSD-3-Clause

**定位：** 面向 AI 代理与开发者的开源后端云，集成认证、数据库、存储、函数、消息、托管与实时，并提供 MCP 接入。

Appwrite 是一个开源的“代理优先”后端平台，给 AI 代理和开发者提供统一的后端能力：认证、数据库、存储、函数、消息、站点托管、实时事件与防火墙。它既可作为托管云使用，也可自托管；MCP 已内置，Cursor、Claude Code、Codex 等编码代理可通过托管 MCP 服务器操作真实 Appwrite 项目，也能集成 SDK 到应用中。产品模块化，从原型到生产保持统一。

**核心能力与机制：**
- MCP 内置，编码代理可通过托管 MCP 服务器直接操作真实 Appwrite 项目、API 与文档，无需本地安装。
- 提供 Auth、Databases、Storage、Functions、Messaging、Realtime、Sites 与 Firewall 等模块化后端服务。
- 支持托管云和自托管；自托管可在运行 Docker CLI 的操作系统上用命令安装，适合希望控制基础设施的用户。
- 数据库可配合 Appwrite 数据库或托管 PostgreSQL/MySQL，存储支持压缩、加密、图片转换与访问控制。

- **技术生态**：TypeScript / Docker / MCP / Appwrite SDKs / PostgreSQL/MySQL / BSD-3-Clause
- **上手参考**：可直接注册 Appwrite Cloud 并使用免费计划开始；也可自托管：先安装 Docker，再按 README 用 Docker 命令运行安装向导，向导监听本地 20080 端口并打印一次性安装密钥。
- **适合人群**：适合正在用 Cursor、Claude Code、Codex 等代理开发并希望统一后端服务的开发者与团队；建议重点看 MCP 接入文档、Agents/SDKs 快速开始，以及自托管安装与升级说明。
- **客观备注**：自托管需 Docker 及基础设施，远程部署需注意端口与安装密钥安全；MCP 云端可用，具体功能与计费可能依赖云计划或外部服务。

---

## 每日趋势 #21 · [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · `连续上榜`

⭐ 60,364 · 今日 +414 · Go · Apache-2.0

**定位：** 阿里开源的 AI 代码审查 CLI 工具，面向开发者与 CI 场景，通过确定性流水线加 LLM Agent 生成精确到代码行的审查意见。

Open Code Review 源自阿里内部两年使用的 AI 代码审查助手，读取 Git diff，经 Agent 调用可配置的 LLM（兼容 OpenAI 与 Anthropic），Agent 可读取完整文件、检索代码库并查看其他改动文件获取上下文，输出带行号精确度的结构化评论。设计上把必须稳定的环节交给确定性工程：精确选文件、按相关性打包文件并让每个包以隔离上下文运行子 Agent、用模板引擎做规则匹配；同时支持 ocr scan 对无 diff 的整个文件或目录做审查，适合审陌生代码库。

**核心能力与机制：**
- 确定性工程与 Agent 混合：文件选择、规则匹配等关键步骤由工程逻辑保证，减少纯自然语言驱动的覆盖缺失与位置漂移。
- 按相关性对文件打包成审查单，相关文件如中英文消息文件合并，每个包以隔离上下文运行子 Agent，支持大改动集与并发审查。
- 内置多语言规则集，含 NPE、线程安全、XSS、SQL injection 等检查，并可配置模型端点使用。
- 除 diff 审查外，ocr scan 可审查整个文件或目录，适合没有实质 diff 的代码库审计。

- **技术生态**：Go / LLM Agent / Tool-use / OpenAI 兼容 API / Anthropic 兼容 API / Git diff / CLI
- **上手参考**：README 提到只需配置模型端点即可开始使用；具体安装命令在节选中未给出，需参考仓库文档。
- **适合人群**：适合需要稳定、可规模化接入代码审查与 CI 的团队及关注 Agent 工程化落地的人；建议重点看确定性流水线与 Agent 协作的架构说明、文件打包与规则匹配实现，以及 AACR-Bench 的评测与对比。
- **客观备注**：依赖可配置的 LLM 服务，审查质量与成本受模型、Token 用量和接口计费影响；具体功能与限制以完整 README 为准。

---

## 每日趋势 #22 · [mrdoob/three.js](https://github.com/mrdoob/three.js) · `新上榜`

⭐ 122,276 · 今日 +150 · JavaScript · MIT

**定位：** 一个面向 Web 的通用 3D 库，用 JavaScript 快速搭建场景、几何体、相机与渲染，适合开发交互式 3D 应用。

three.js 旨在提供易用、轻量、跨浏览器的通用 3D 库，核心是通过 JavaScript 组织场景、相机、几何与材质，并交给渲染器绘制。当前官方构建主要包含 WebGL 与 WebGPU 渲染器，SVG 和 CSS3D 渲染器以 addon 形式提供；README 示例用 import 创建 PerspectiveCamera、Scene、BoxGeometry 与 Mesh，再通过 WebGLRenderer 输出到页面并用 setAnimationLoop 旋转动画。典型形态是嵌入网页的前端库/CLI 无关的运行时代码，常见于浏览器 3D 项目。

**核心能力与机制：**
- 以 Scene、Camera、Geometry、Material、Mesh 和 Renderer 组织 3D 内容，示例展示创建立方体并持续旋转渲染。
- 当前构建包含 WebGL 与 WebGPU 渲染器，SVG 与 CSS3D 渲染器作为 addon 提供，覆盖多种显示方式。
- 定位为通用、跨浏览器 3D 库，面向在网页中构建交互式 3D 场景与可视化内容。
- 提供 Examples、Docs、Manual、Wiki、迁移指南、Stack Overflow 标签与 Discord 等社区与学习入口。

- **技术生态**：JavaScript / WebGL / WebGPU / SVG / CSS3D / npm
- **上手参考**：README 未给出完整安装命令；示例通过 import * as THREE from 'three' 使用库，并用 THREE.WebGLRenderer 渲染场景。克隆仓库可使用 git clone --depth=1 https://github.com/mrdoob/three.js.git 减少历史体积。
- **适合人群**：适合需要在浏览器做 3D 场景、可视化或交互内容的前端开发者。建议重点看官方 Examples 与 Docs，理解场景/相机/渲染器组合，并关注 WebGL 与 WebGPU 渲染器及 addon 的差异。
- **客观备注**：README 未说明具体性能、浏览器兼容细节或商业支持；使用 WebGPU/WebGL 可能受设备与浏览器支持影响，需按目标环境验证。

---

## 每日趋势 #23 · [evanw/esbuild](https://github.com/evanw/esbuild) · `新上榜`

⭐ 40,310 · 今日 +4 · Go · MIT

**定位：** 一个极快的 Web 前端 bundler，支持 JS/CSS/TS/JSX，开箱即用，面向开发者与构建流程。

esbuild 是一个用 Go 编写的 Web 构建工具，主打极高构建速度，声称无需缓存即可达到极快性能。它内置 JavaScript、CSS、TypeScript 和 JSX 支持，可打包 ESM 与 CommonJS 模块，并支持 CSS modules、tree shaking、压缩和 source maps。提供 CLI、JS 和 Go API，还带本地服务器、watch 模式和插件机制，适合前端项目构建与开发服务。

**核心能力与机制：**
- 主打极高构建速度，README 称其无需缓存即可实现快速构建，目标是让构建工具快 10-100 倍。
- 内置 JavaScript、CSS、TypeScript 和 JSX 支持，可直接处理这些常见前端资源类型。
- 支持 ESM 和 CommonJS 打包，并包含 CSS modules、tree shaking、压缩、source maps、本地服务器、watch 模式和插件。
- 提供 CLI、JS 和 Go 三种 API，便于在命令行、脚本或 Go 程序中集成。

- **技术生态**：Go / JavaScript / TypeScript / CSS / JSX / ESM/CommonJS
- **上手参考**：README 未给出具体安装命令，仅指向 getting started 文档；可按文档中的安装与入门说明使用 CLI 或 API。
- **适合人群**：适合关注前端构建速度与构建工具集成的开发者。建议重点看 getting started、API 文档、插件文档，并对比其构建速度、输出兼容性和实际项目配置。
- **客观备注**：README 未明确说明商业 API 依赖或平台限制；实际使用前需确认与项目构建流程、插件和输出格式的兼容性。

---

## 每周趋势 #1 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 11,614 · 本周 +9,219 · TypeScript · MIT

**定位：** 面向编码代理的电影级启动片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 源码与成片。

Cinetic v3 是一个给编码代理用的 motion design 技能，面向产品发布、功能演示、产品更新或科普解释片。你给出 brief，Studio 帮代理写脚本、设计画面、配音乐、剪辑并检查导出，最终交付成片和可改源码。默认 1920×1080、60fps，可指定尺寸与时长；也可参考本地素材的节奏与动画。安装后可通过 Codex/Claude Code 插件或 skills 命令使用，适合把视觉创作交给代理但保留代码可控性。

**核心能力与机制：**
- 用自然语言 brief 生成 20 秒左右的电影，包含音乐、音效、字幕与片头片尾，并保留可编辑源码。
- 提供脚本排练、字体与运动基线、八种合成特效、配音/配乐试听和节奏复核等创作与检查环节。
- 可基于本地参考片段比较节奏与动画，生成原创画面；默认横屏 1920×1080 60fps，也可指定其他尺寸时长。
- 支持本地渲染，依赖 Python 3.10+、FFmpeg（libx264/ffprobe）及 numpy、scipy、skia-python、uharfbuzz、opencv-python-headless 等工具。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex 插件 / FFmpeg / Python / MIT 许可
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio 安装独立技能；或按 README 用 Codex CLI / Claude Code 命令安装插件，再用 $cinetic-studio 提交片段 brief。
- **适合人群**：适合想用代理快速制作产品发布片、功能演示或解释视频的开发者与设计者。建议重点看 Studio 技能文档、examples 的剪辑与改色示例，以及本地渲染与自定义渲染器说明。
- **客观备注**：依赖本地 Python/FFmpeg 等渲染工具与代理环境，首次设置可能较繁琐；成片质量与创作判断仍受 brief 和代理能力影响。

---

## 每周趋势 #2 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 12,935 · 本周 +3,459 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供 Figma、Notion、移动端与 Web 应用等可安装插件模板，帮助开发者快速搭建技能与 MCP 能力。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需包含 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场位于 .agents/plugins/marketplace.json 并指向 plugins/ 目录，API 密钥登录用户另有 .agents/plugins/api_marketplace.json。示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 开发、Web 部署与支付、Expo/React Native 等场景，适合了解 Codex 插件的结构与组合方式。

**核心能力与机制：**
- plugins/figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则，面向设计与代码协作。
- plugins/notion 示例覆盖规划、研究、会议与知识捕获，适合文档与工作流自动化。
- plugins/build-ios-apps 与 build-macos-apps 提供 SwiftUI/AppKit 实现、重构、性能、调试与打包指导。
- plugins/build-web-apps 涉及部署、UI、支付与数据库流程；plugins/expo 覆盖 Expo/React Native、SDK 升级与 EAS 工作流。

- **技术生态**：JavaScript / Codex / MCP / Skills / SwiftUI / Expo
- **适合人群**：适合使用 Codex 并想了解插件、技能与 MCP 集成的开发者。建议重点看 plugins/ 下各示例的 plugin.json、skills/ 与 .mcp.json 结构，并对比 Figma、Notion、移动端与 Web 场景的实现差异。
- **客观备注**：仓库主要是示例与市场定义，未标注许可证；实际使用可能依赖 Codex、MCP 服务或各平台账号与 API，具体能力以插件与后端支持为准。

---

## 每周趋势 #3 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 75,446 · 本周 +4,733 · HTML · MIT

**定位：** 面向 Claude Code 用户的实践手册，收集 Agents、Commands、Skills 等配置与工作流示例，帮开发者从 vibe coding 过渡到 agentic engineering。

这是一个围绕 Claude Code 的实践资料库，主要用 HTML 页面组织内容，覆盖子代理、命令、技能、工作流、钩子、MCP、插件、设置、记忆、会话与上下文管理等机制，并给出对应文件位置和官方文档链接。README 还列出 Ultrareview、Eval Builder、Devcontainers、Channels、Auto Mode、Fast Mode 等热门功能，适合按功能查阅和复制配置，而不是提供一个独立运行的软件。

**核心能力与机制：**
- 以 Agents、Commands、Skills 为核心，分别指向 .claude/agents、.claude/commands、.claude/skills 下的 Markdown 示例。
- 把 Workflows、Hooks、MCP Servers、Plugins、Settings 等 Claude Code 特性集中到可导航的概念表中。
- 提供 Ultrareview、Eval Builder、Devcontainers、Channels、Auto Mode、Fast Mode 等热门功能的入口与说明。
- 包含 Memory、Checkpointing、Sessions、Context Window、CLI 启动标志等使用要点，并链接 Anthropic 官方文档。

- **技术生态**：Claude Code / Markdown / HTML / Agents/Commands/Skills / MCP / Anthropic 官方文档
- **上手参考**：克隆或访问仓库，阅读 README 的 How to Use 部分，按 Concepts 与 Hot 表查找对应 .claude 配置或官方文档，再按需复制示例到项目中。
- **适合人群**：适合正在用 Claude Code 做 agentic coding 的开发者，适合想查配置、复制工作流示例并对照官方文档的读者；进仓库可重点看 How to Use、概念表与各功能报告。
- **客观备注**：主要是文档与示例集合，功能依赖 Claude Code 及相关服务/配置；内容随官方功能更新，示例兼容性需自行验证。

---

## 每周趋势 #4 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `连续上榜`

⭐ 12,546 · 本周 +1,847 · C++ · MIT

**定位：** 面向 AI 训练与推理的高性能分布式文件系统，利用 SSD 与 RDMA 提供共享存储，兼容常用文件接口。

3FS（Fire-Flyer File System）由 DeepSeek 开发，面向 AI 训练和推理的海量数据、检查点与 KV 缓存场景。它采用 disaggregated 架构，汇聚大量 SSD 与存储节点的网络带宽，提供强一致性共享存储；元数据服务无状态并基于事务型 KV 存储（如 FoundationDB），应用可直接用熟悉的文件接口，无需学习新存储 API。运行形态上提供 FUSE、USRBIO（用户态环形 I/O）以及原生文件系统/blob 客户端，支持数据准备、随机数据加载、并行检查点和推理 KV 缓存。

**核心能力与机制：**
- 采用 Chain Replication with Apportioned Queries（CRAQ）实现强一致性，让应用逻辑更简单、更易推理。
- 提供 FUSE 与 USRBIO 高性能 I/O 接口，并支持原生文件系统和 blob 客户端，适合无需 FUSE 挂载的直接访问。
- 可随机访问训练样本、支持高吞吐并行检查点，并用 KV 缓存替代部分 DRAM 缓存，扩大缓存容量并降低成本。
- vnext 分支新增 erasure coding（EC）与专用 KVCache client，后者通过 chunk API 直接访问存储服务，不再把 KV 缓存只当普通文件存储。

- **技术生态**：C++ / Distributed File System / Erasure Coding / RDMA / SSD / FoundationDB
- **上手参考**：README 节选未给出完整安装命令。克隆后需执行 git submodule update --init --recursive 初始化子模块；目标主机需 x86_64 的 SSE4.2/AVX2，或 ARM64 的 ARMv8-A 且 LSE。仓库提供 Docker 构建环境（推荐），并有容器运行文档。
- **适合人群**：适合关注 AI 基础设施、分布式存储与大模型训练/推理缓存的开发者。建议重点看 disaggregated 架构与 CRAQ 一致性设计、FUSE/USRBIO 与原生客户端文档，以及 vnext 的 erasure coding 和 KVCache client 实现；README 含生产集群性能数据，可对照 fio/USRBIO 基准理解实际吞吐与延迟。
- **客观备注**：主要面向大规模 AI 工作负载，依赖 RDMA 网络、SSD 集群及特定 CPU 指令，部署与运维复杂度高；性能数据来自特定生产环境，不能直接通用。

---

## 每周趋势 #5 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 13,813 · 本周 +3,416 · Rust · MIT

**定位：** 一款本地优先的开源 AI 笔记本，用于会议记录：无需加入会议的机器人，可在本地转录并存入 SQLite，支持自带模型或自定义 API。

anarlog 是一个开源的会议 AI 笔记工具，定位为 Granola 的替代品。它不向通话加入机器人，而是监听设备音频；可在本机完成转写（如 Apple 系统的 Soniqo/Apple Speech 或内置 Whisper 模型），并把笔记保存在本地 SQLite 数据库中。支持 macOS、Windows 和 Linux（后者多为 beta），提供桌面应用安装方式；转写可在设备上进行，也可使用你选择的提供商。

**核心能力与机制：**
- 无需机器人加入会议，通过监听设备音频记录会议，减少对通话的侵入。
- 支持本地转写：Apple Silicon 上可用 Soniqo/Apple Speech 或内置 Whisper 模型实时或批量处理。
- 笔记与数据保存在本地 SQLite 数据库，强调本地优先和隐私。
- 支持 BYOK（自带密钥），可使用你选择的转写/提供商；同时提供开源与 MIT 许可。

- **技术生态**：Rust / GPUI / SQLite / 本地转写 / Whisper / MCP / BYOK
- **上手参考**：macOS 15+ 可执行 `brew install --cask anarlog`；Windows 10/11 x64 先安装 VC++ 运行时再用 WinGet 安装；Linux 需按发行版配置 APT/PKGBUILD 或使用 AppImage，具体见 README 与下载页。
- **适合人群**：适合重视会议隐私、希望本地处理音频/转写并替代 Granola 的用户。建议重点看本地转写与模型支持、BYOK 提供商配置、SQLite 数据结构，以及 Windows/Linux beta 的平台适配与限制。
- **客观备注**：Windows 与 Linux 仍为 beta，平台支持与启动条件可能不稳定；本地转写依赖硬件/模型，部分设备或 x86  CPU 需特定指令集，亦可能依赖你选择的云提供商。

---

## 每周趋势 #6 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 7,883 · 本周 +2,498 · Python · Apache-2.0

**定位：** 面向 Gemini API 与 SDK 开发的技能库，通过可安装的上下文包补足模型知识缺口，提升生成正确 API 代码的能力。

该仓库提供一组可安装的“skills”，用于给 AI 编码助手或 agent 补充 Gemini API 相关上下文，弥补模型训练时点过旧、无法及时了解 SDK 变更和最佳实践的问题。技能覆盖 Gemini API 开发、CLI 调用、嵌入与 RAG、实时音视频流、视频生成及 3D/视频世界模拟等场景，包含 Python 与 TypeScript SDK 用法。开发者可用 skills CLI 按需安装到助手或包管理器中，属于给模型加提示/上下文的轻量方案，而非直接提供一个运行服务。

**核心能力与机制：**
- gemini-api-dev 技能覆盖 Interactions API、Decisions API、函数调用、结构化输出、图像/音乐/语音/转写等 Gemini API 能力，并提及 Python 与 TypeScript SDK。
- gemini-api-cli 技能指导从 shell 调用 Gemini API，支持文本与媒体生成、文件/YouTube 分析、转写、Deep Research、Antigravity sandboxes 以及 --jq / --body 脚本化。
- gemini-embeddings-rag 聚焦用 Gemini embeddings 与 File Search 构建 RAG，涵盖 embedding 模型、检索设计、向量库、metadata filters 与 citations。
- gemini-live-api-dev 覆盖 Gemini Live 1、Live Duplex 1 与 Live Interactions API，涉及 WebRTC/WebSocket、临时认证 token、语音活动检测、异步工具、重连与实时翻译/转写。

- **技术生态**：Python / TypeScript / Gemini API / Gemini SDK / RAG / embeddings / WebRTC / WebSocket
- **上手参考**：可通过 Vercel skills CLI 安装：npx skills add google-gemini/gemini-skills --skill gemini-api-dev；也可用 --list 浏览技能。README 另提及 Context7 skills CLI 等安装方式。
- **适合人群**：适合正在用 Gemini API/SDK 开发应用、并希望让编码助手遵循最新最佳实践的开发者。建议重点看各 skill 目录说明、评估结果，以及与官方 API 文档的对照，确认版本与模型参数是否匹配。
- **客观备注**：技能内容依赖 Gemini API/SDK 版本与模型可用性；README 提到部分技能已迁移，安装或使用前需确认当前位置与模型/参数兼容性。

---

## 每周趋势 #7 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 23,194 · 本周 +5,794 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，基于 CLI 与 Docker Compose 运行，能自动化执行攻击任务并生成报告。

Decepticon 是一个自主红队渗透测试 Agent，面向安全研究人员和红队团队，用于自动化执行攻击性测试任务。当前可安装版本是 Python CLI 加 Docker Compose 栈：启动后会拉起 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱等本地核心服务，专项工具如 BloodHound CE、Sliver C2、REA/Ghidra 按需启动；交互式终端 CLI 提供模型选择、会话与命令操作。Rust 运行时只是源码预览，桌面和移动端尚未发布，当前 OSS 安装器不包含。

**核心能力与机制：**
- 以自主 Agent 方式开展渗透测试，而非只运行 nmap 后写报告；README 称其为 Autonomous Red Team Agent。
- 安装后通过 Docker Compose 启动本地核心服务，并进入终端 CLI；专项攻击/分析工作负载按需启动。
- 交互 CLI 支持命令浏览、模型选择与会话状态查看；README 还提到 /help、/shortcuts、/model、/status 等命令。
- 路线图包括移植到 Rust、迁移 Agent 运行时到 Quantum Agent，并计划发布桌面和移动应用；当前均未随 OSS 安装器提供。

- **技术生态**：Python / LangGraph / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：需 Docker 与 Docker Compose v2，支持 macOS、Linux、Windows（原生或 WSL2）。可先下载并查看安装脚本，再运行：curl -fsSL https://decepticon.red/install -o /tmp/decepticon-install.sh；less /tmp/decepticon-install.sh；bash /tmp/decepticon-install.sh；然后 decepticon onboard 交互配置提供商、API Key 与模型配置，最后 decepticon 启动核心栈并进入终端 CLI。
- **适合人群**：适合关注 AI 自动化渗透测试、红队工作流和开源 Agent 的开发者/安全团队。建议重点看 CLI 命令与交互流程、Docker Compose 服务架构，以及路线图中 Rust/Quantum 迁移与桌面应用状态；不要把未发布的桌面/移动功能当作当前可用能力。
- **客观备注**：当前 OSS 版为 Python CLI + Docker Compose，Rust 运行时仅为源码预览，桌面/移动端未发布；自主渗透测试可能涉及高风险操作，需在合法授权环境使用并注意 API 密钥与模型成本。

---
