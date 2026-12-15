# GitHub 每日趋势总榜 · 2026-12-15

> 数据来源：GitHub 每日趋势 13 + 每周趋势 10 + 7天新星 7（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · `连续上榜`

⭐ 104,364 · 今日 +1,514 · TypeScript · Apache-2.0

**定位：** HeyGen 开源 AI 视频编辑器：用 HTML/CSS/JS 写动画，经 CLI 或 Claude Code 等 agent 渲染确定性 MP4，支持自带素材、重制视频与免费浏览器 Studio。

HyperFrames 是 HeyGen 推出的开源 AI 视频编辑框架（Apache 2.0），核心是把 HTML、CSS、JavaScript、媒体和可 seek 动画转成确定性 MP4。用户可描述视频、使用自有素材或重制已有视频，生成可逐帧修改的项目；改标题、加快剪辑或换字幕时只改对应部分。使用方式包括浏览器或桌面 Studio（免费计划，含内置 agent）、CLI，以及接入 Claude Code、Codex、Cursor、Gemini CLI 等编码 agent；无需 React。

**核心能力与机制：**
- 以 HTML/CSS/JS 编写视频内容，通过渲染流程输出 MP4，适合脚本化编辑和可重复生成。
- 支持使用自有素材编辑、描述生成视频，以及重制已有视频并局部修改。
- 提供 Claude Code、Codex、Cursor、Gemini CLI 等 agent 集成，也可直接使用 hyperframes CLI。
- 有免费浏览器和桌面 Studio，内置 agent 可生成和编辑视频；免费新账号赠 20,000 credits。

- **技术生态**：TypeScript / HTML/CSS/JavaScript / FFmpeg / Claude Code / Codex / Apache-2.0
- **上手参考**：README 给出的 agent 技能安装命令为 `npx skills add heygen-com/hyperframes`；也可使用 hyperframes CLI，或免费注册 HeyGen 账号在浏览器使用 HyperFrames Studio。
- **适合人群**：适合想用代码/agent 批量生成或批量改视频的开发者、创作者和 AI 工作流用户。建议重点看 CLI 渲染流程、agent skills 接入方式，以及自带素材编辑与重制视频的文档和示例。
- **客观备注**：依赖 HeyGen 账号、云端模型或 credits 可能产生成本；免费/付费额度与平台支持需以实际政策为准，且 agent 集成可能受工具版本影响。

---

## 每日趋势 #2 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 40,358 · 今日 +1,527 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出存入 SQLite 并按需检索，减少上下文占用。

它在本地沙箱中运行 Agent 的文件读取、命令执行和页面抓取，完整输出写入本机 SQLite 索引（每项目一个 context.db），Agent 只获取需要的片段；Code Mode 让 Agent 写短脚本，脚本打印内容才进入上下文。支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent，数据与使用记录留在本机，零遥测，安装后可离线使用。另有独立的付费 Gateway 服务提供会话检索与跨会话记忆。

**核心能力与机制：**
- 工具输出先进入本地 SQLite 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，仅脚本打印内容进入上下文。
- 在 36 条原始输出不小于 10 KB 的测试行中，中等回复较原始输出小 99.4%。
- 支持 11 款编码 Agent，含 Claude Code、Codex、Gemini CLI、Copilot CLI 等。

- **技术生态**：JavaScript/TypeScript / Node.js 24.15.0+ / SQLite FTS5 / 本地沙箱 / MCP/插件/钩子 / npm
- **上手参考**：需 Node 24.15.0 或更高；Windows 另需 Git for Windows（Git Bash）。按 Agent 选择安装命令，npm 包与命令为 context-mode；安装后用 doctor 检查环境。
- **适合人群**：适合上下文窗口紧张、工具输出大量的 Claude Code/Codex 等用户使用。进仓库可重点看安装与兼容 Agent 文档、Code Mode 工作原理，以及 36 行基准测试的原始数据与方法。
- **客观备注**：依赖 Node 24.15+ 及部分 Agent 的插件/钩子机制，Windows 需 Git Bash；另有独立付费 Gateway 服务，开源插件与 Gateway 功能范围不同。

---

## 每日趋势 #3 · [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) · `连续上榜`

⭐ 4,990 · 今日 +768 · Go · AGPL-3.0

**定位：** 单二进制自托管客服工单系统，整合邮件、实时聊天与 WhatsApp，替代 Intercom、Zendesk、Chatwoot。

LibreDesk 是开源自托管客服台，面向需要统一处理邮件、实时聊天和 WhatsApp 会话的团队。后端用 Go 编写，前端为 Vue 3 加 Shadcn UI，发布为单一二进制，也可通过 Docker Compose 运行并依赖 Postgres 与 Redis。核心是共享收件箱：会话可按团队、标签、自定义状态和属性组织；知识库可用于 AI 助手回答聊天问题并必要时交接人工，客服人员还能用 Copilot 起草回复、总结对话和检索答案。另有自动分配、宏、SLA、CSAT 与分析、权限/SSO、活动日志及 API/Webhook。

**核心能力与机制：**
- 共享收件箱把邮件、实时聊天和 WhatsApp 会话集中到一个界面处理。
- AI 助手基于知识库回答实时聊天问题，并在需要时把对话交给客服人员。
- 客服 Copilot 可起草回复、总结对话并在不离开收件箱的情况下查找答案。
- 支持自动分配、宏、SLA 提醒、CSAT 评分与响应时间、解决率等分析。

- **技术生态**：Go / Vue.js 3 / Shadcn UI / PostgreSQL / Redis / Docker Compose
- **上手参考**：可下载最新二进制并编辑 config.toml，运行 ./libredesk --install 初始化 Postgres，再执行 --set-system-user-password 设置 System 用户密码，随后 ./libredesk 并访问 http://localhost:9000。也可下载 docker-compose.yml 与 config.sample.toml，复制为 config.toml 后运行 docker compose up -d。
- **适合人群**：适合希望自托管、降低 Intercom/Zendesk/Chatwoot 成本的客服团队和开发者。建议重点看安装与配置文档、AI 知识库与聊天接入方式，以及 Docker/二进制部署差异。
- **客观备注**：需自行运维 Postgres、Redis 和配置；WhatsApp 依赖 Meta Cloud API，AI 能力可能依赖外部服务或知识库质量，部署与数据安全由自托管方负责。

---

## 每日趋势 #4 · [horizon-rust/horizon](https://github.com/horizon-rust/horizon) · `连续上榜`

⭐ 12,956 · 今日 +85 · Rust · Other

**定位：** 用 Rust 从零重写的 Minecraft 26.3 客户端/服务器，能打开原存档并连接现有服务器，面向想替代 Java 版的玩家。

Horizon 是 Minecraft 26.3 的从零重写版，主语言为 Rust，覆盖生存、创造与硬核模式，地形、怪物、村民和红stone均按原版复现，存档可直接打开。它支持连接原版与 Horizon 服务器、LAN 或邀请码多人玩，并提供自定义模组与着色器包；此外还有面向高性能、低内存和快速启动的专用服务器软件。运行形态上既有桌面客户端，也有服务器软件，但需自备 Minecraft: Java Edition 并启动一次以构建所需游戏文件。

**核心能力与机制：**
- 从零用 Rust 重写 Minecraft 26.3，保留原版生存、创造、硬核及各维度的地形、怪物、村民和红stone行为。
- 可直接打开现有 Minecraft 存档，并连接原版服务器、Horizon 服务器、LAN 或通过邀请码分享世界。
- 提供 Horizon 自定义模组系统（如缩放、小地图）和着色器包，并支持超出原版的 1024 区块地形、HDR、控制器和动态光。
- 配备高性能、低内存占用且近乎即时启动的专用服务器软件，并公开服务器基准测试。

- **技术生态**：Rust / Minecraft Java Edition 26.3 / 游戏引擎/区块世界重写 / 模组系统 / 着色器支持 / 专用服务器
- **上手参考**：从 playhorizon.dev 或官方 Releases 获取 Horizon；需自备 Minecraft: Java Edition 26.3 并启动一次，安装适用于 Windows x64/ARM64、macOS 12+ 或 Linux x86-64 的版本。
- **适合人群**：适合希望用 Rust 实现替代 Minecraft Java 客户端/服务器、关注性能与模组生态的玩家和开发者。建议重点看官方安装与模组文档、服务器基准测试，以及与 Java 版加速模组的对比表现。
- **客观备注**：需自备 Minecraft: Java Edition 并遵循其 EULA；非 Mojang/微软官方产品，且 README 未说明所有平台与功能的完整成熟度。

---

## 每日趋势 #5 · [openai/skills](https://github.com/openai/skills) · `连续上榜`

⭐ 29,887 · 今日 +95 · Python · 未标注 License

**定位：** OpenAI 的 Codex 技能目录，收集可被 AI 代理发现、加载的指令脚本与资源包，用于可重复完成特定任务。

Agent Skills 是一组包含说明、脚本与资源的文件夹，AI 代理可发现并使用它们来完成特定任务，强调一次编写、通用使用。该仓库为 Codex 提供技能与分发示例：.system 技能随最新版 Codex 自动安装，curated 与 experimental 技能可通过 Codex 内的 $skill-installer 按名称或 GitHub 目录地址安装，安装后重启 Codex 生效。每个技能目录内含自己的 LICENSE.txt。

**核心能力与机制：**
- 技能由指令、脚本和资源组成，代理可发现并用于执行特定任务，支持可重复的任务流程。
- .system 技能在最新版 Codex 中自动安装，降低使用门槛。
- curated 与 experimental 技能可用 $skill-installer 按技能名或 GitHub 目录地址安装。
- 安装后需重启 Codex 才能加载新技能。

- **技术生态**：Python / Codex / Agent Skills / $skill-installer / GitHub
- **上手参考**：README 未提供具体安装命令；可在 Codex 中使用 $skill-installer 安装 curated 或 experimental 技能，例如 $skill-installer gh-address-comments，或指定 .experimental 技能文件夹与 GitHub 目录地址，安装后重启 Codex。
- **适合人群**：适合使用 Codex 并希望复用或分发任务技能的团队与个人；建议重点阅读 Codex 技能使用与创建文档、$skill-installer 安装流程，以及各技能目录内的说明与 LICENSE.txt。
- **客观备注**：仓库已标注废弃，当前示例与技能创建应迁移至 OpenAI Plugins 仓库及 Codex 插件构建指南；许可证逐技能目录标注。

---

## 每日趋势 #6 · [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) · `连续上榜`

⭐ 80,044 · 今日 +496 · Python · Other

**定位：** 一个免费转发代理，让 Claude Code、Codex 等 12 种编码工具接入 61 家提供商的免费或付费模型，面向终端、IDE、手机和浏览器。

free-claude-code（FCC）是一个独立开源的路由服务，把常用编码代理（如 Claude Code、Codex、Aider、VS Code Chat 等）转发到多家模型提供商的免费或付费模型，用户无需各自改工具配置。它启动后提供 Admin UI，并通过四种 API（Anthropic Messages、OpenAI Chat Completions、OpenAI Responses、Gemini）暴露接口，兼容终端、桌面应用、IDE 扩展、Discord/Telegram 手机入口及浏览器原生会话；支持原生流式、工具调用和交错思考，并可自动重试、限流与并发控制、模型/密钥/提供商降级。免费额度与限制由各提供商决定，项目遵循提供商 TOS。

**核心能力与机制：**
- 支持 12 种编码代理（含 Claude Code、Codex、Pi、OpenCode、Cline、Hermes、Aider 等），可把它们接到任意受支持提供商的模型。
- 通过 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses、Gemini 四种 API 使用模型，兼容已有工具与直接 API 调用。
- 覆盖 61 家提供商（含免费、付费、订阅与本地），宣称每月 13 亿+免费 token，并支持终端、IDE、手机、浏览器等多入口。
- 用 RTK 与 Headroom 降低 token 用量（宣称最高 90%），并提供自动重试、速率/并发控制、模型与多密钥降级以提高可用性。

- **技术生态**：Python / Claude Code / Codex / RTK / Headroom / NVIDIA NIM
- **上手参考**：macOS/Linux 可执行 curl -fsSL "https://raw.githubusercontent.com/Alishahryar1/main/scripts/install.sh" | sh 安装（README 实际为 .../Alishahryar1/free-claude-code/main/scripts/install.sh）；Windows 用 PowerShell 远程创建脚本块运行 install.ps1。安装后选择至少一个编码代理，可选启用 RTK+Headroom；Linux 运行 fcc-server 并保持终端打开，Windows/macOS 从菜单或托盘打开 Free Claude Code，随后在 Admin UI 配置提供商（如 NVIDIA NIM）并添加 API key。
- **适合人群**：适合希望用低成本或免费额度运行 Claude Code/Codex 等编码代理、并希望统一多模型与多入口的开发者。建议重点看 Providers 免费额度与 TOS 限制、12 种代理的兼容与降级配置，以及 RTK/Headroom 的实际 token 节省效果。
- **客观备注**：免费额度与限制由各提供商控制且可能变化；依赖第三方 API/服务与 TOS，若提供商取消集成可能失效；需自行管理 API key，并注意本地/网络配置与成本。

---

## 每日趋势 #7 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 15,105 · 今日 +3,377 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅与离线下载。

HentaiPark 是一个成人内容聚合客户端，连接多个第三方站点，按二次元、三次元和媒体类型筛选并跨站搜索，也能粘贴链接或番号直达作品。应用内支持漫画滚动/翻页/双页阅读、视频选集与倍速续播、小说书签标注与朗读，并可收藏分组、订阅作者频道关键词、离线下载及 CBZ/PDF 导出；目前仅 Android 手机版推荐日常使用，其他端多为原型或自建部署。

**核心能力与机制：**
- 跨站检索：按二次元、三次元和媒体类型筛选，多站搜索；粘贴链接或番号直达作品。
- 阅读与观看：漫画滚动、翻页与双页阅读；视频选集、倍速和续播；小说书签、标注与朗读。
- 收藏追更与离线：分组收藏、保留阅读进度、订阅作者/频道/关键词；下载漫画、视频、音声、小说、帖子附件及游戏资源，导入导出 CBZ 并导出完成图集 PDF。
- 榜单与反搜：浏览本子、里番与 JAV 榜单；图片反搜可查找作品线索，但图片会发送至所选服务。

- **技术生态**：TypeScript / Android (APK, Android 7.0+) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载对应平台安装包：Android 手机装 Android 7.0+ APK（多数设备选 arm64-v8a）；iOS/iPadOS 15+ 需签名后安装；Windows 按 x64/ARM64 选安装程序或便携 ZIP。打开后在“发现”浏览或搜索作品、标签、链接与番号，再阅读/播放、收藏或下载。
- **适合人群**：适合需要聚合多个成人站点并统一搜索、阅读、播放、订阅和离线下载的成年用户，且能接受仅 Android 手机版成熟、其他端不成熟。进仓库可重点看 docs/PLATFORMS.md、docs/SITES.md 与站点/插件安全说明，并核对各站点能力差异及隐私与备份策略。
- **客观备注**：内容来自第三方站点，HentaiPark 不托管原站内容；各站点阅读、播放、评论、订阅和下载能力不同，站点更新可能要求升级应用。部分功能需登录/代理，图片反搜会发送图片，本机反搜历史未加密；备份与 Cookie 需妥善保护。

---

## 每日趋势 #8 · [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) · `连续上榜`

⭐ 40,776 · 今日 +547 · Rust · MIT

**定位：** 一款 Rust 编写的本地 LLM 硬件适配工具，自动检测 CPU、显存与加速器，推荐适合你机器运行的开源模型与量化方案。

llmfit 通过读取 CPU 核心、系统 RAM、GPU 型号与 VRAM（含统一内存）以及 CUDA、Apple Silicon、ROCm、OneAPI 等加速配置，分析模型参数量、上下文长度与 GGUF/AWQ/GPTQ/EXL2 等量化格式，估算内存占用与 tokens/s，并按质量、速度、适配度和上下文维度打分。它提供默认交互式 TUI、经典 CLI 与 Web 面板，另有 REST API 供编排或自动化调用，支持多 GPU、MoE 架构与动态量化选择，可连接 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时。

**核心能力与机制：**
- 自动检测 CPU、内存、GPU/VRAM 与统一内存，并识别 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI 等加速环境。
- 基于参数量、上下文长度和量化格式估算内存占用与吞吐，并对模型按质量、速度、适配度和上下文评分。
- 内置 TUI、CLI 与 Web 面板，提供 /api/v1/system、/api/v1/models REST API，支持多 GPU、MoE 和动态量化选择。
- 新版集成集群规划，可针对 Kubernetes、Ray 仪表盘或 cluster.toml 评估 vLLM 模型变体、副本与多模型打包，并估算并发会话。

- **技术生态**：Rust / GGUF / TUI / Web Dashboard / REST API / Ollama / llama.cpp / MLX
- **上手参考**：可通过 WinGet（winget install --exact --id AlexsJones.llmfit）或 Scoop（scoop install llmfit）安装；README 节选未给出完整安装与运行命令，具体以仓库文档为准。
- **适合人群**：适合正在本地部署开源 LLM、希望先判断硬件能否舒适运行的开发者与爱好者。建议重点看硬件检测与模型兼容引擎的实现、基准数据贡献流程，以及集群规划文档。
- **客观备注**：依赖模型下载、运行时与本地硬件环境，估算吞吐可能与实测存在差异；集群与基准功能涉及服务配置和资源消耗，需按文档评估。

---

## 每日趋势 #9 · [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) · `连续上榜`

⭐ 54,096 · 今日 +673 · TypeScript · AGPL-3.0

**定位：** Shannon 是 Keygraph 开发的自主 AI 渗透测试工具，面向 Web 应用与 API，通过源码分析加真实漏洞利用验证，帮助团队在生产前发现并证明安全问题。

Shannon 面向 Web 应用和 API 的安全测试，结合源代码分析识别潜在攻击路径，再用浏览器自动化和命令行工具对运行中的应用发起真实攻击，只有能成功验证的漏洞才进入报告，体现“No exploit, no report”。它以命令行方式本地运行，适合在每次构建或发布前按需执行自动化渗透测试，弥补人工渗透测试周期长、覆盖不频繁的缺口；README 也说明它用于协助专业渗透测试人员，而非替代人类。

**核心能力与机制：**
- 分析 Web 应用源代码，识别潜在攻击路径，并针对运行中的应用和 API 执行真实利用。
- 仅将有可用 PoC 的漏洞纳入最终报告，强调“No exploit, no report”。
- 使用浏览器自动化与命令行工具对应用和 API 发起攻击，形成可验证的漏洞证明。
- 可按需在每次构建或发布时运行，试图缩小人工渗透测试与持续交付之间的安全覆盖差距。

- **技术生态**：TypeScript / AI Agent / 浏览器自动化 / 命令行工具 / Web 应用与 API 安全测试 / CI/CD
- **上手参考**：在支持 Node.js 的环境中执行 npx @keygraph/shannon@latest，交互式启动器会引导完成首次设置和渗透测试；具体前置依赖以 README 说明为准。
- **适合人群**：适合关注 DevSecOps、API 安全与自动化渗透测试的开发者和安全团队；建议重点看源码分析与浏览器/命令行攻击执行如何协同，以及报告中 PoC 验证规则。
- **客观备注**：需自行运行并配置环境与模型访问，可能消耗计算或 API 资源；仅覆盖可测试的 Web 应用与 API，且不替代专业人工渗透测试。

---

## 每日趋势 #10 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 272,323 · 今日 +671 · Python · Other

**定位：** Nous Research 推出的自我进化 AI 代理，能从经验创建并改进技能，跨会话记忆与用户建模，适合终端与多平台使用。

Hermes Agent 是 Nous Research 开发的自我改进 AI 代理，核心是闭环学习：完成复杂任务后自主生成技能，技能在使用中自我优化，并用 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，同时用 Honcho 进行对话式用户建模。它提供完整终端 TUI，也可通过单个网关进程接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台；内置 cron 调度、自定义子代理委派与并行工作流，以及本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等多种终端后端。可接入 Nous Portal、OpenRouter、OpenAI 或自定义端点等模型，切换模型无需改代码。

**核心能力与机制：**
- 内置学习循环：从经验创建技能、使用中改进技能，并主动持久化知识。
- FTS5 会话搜索配合 LLM 摘要，支持跨会话检索与回忆。
- 单网关接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音备忘录转写与跨平台会话延续。
- 内置 cron 调度，可用自然语言配置每日报告、夜间备份和每周审计等无人值守任务。

- **技术生态**：Python / Terminal TUI / FTS5 / LLM 工具调用 / Docker/SSH/Modal/Daytona/Vercel Sandbox / Telegram/Discord/Slack/WhatsApp/Signal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermes-agent.nousresearch.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天。
- **适合人群**：适合希望在终端或消息平台使用 AI 代理、并关注长期记忆与技能沉淀的开发者。建议重点看学习循环与技能机制、网关多平台接入、终端后端及调度文档，并对比不同模型与后端下的实际表现。
- **客观备注**：依赖第三方模型服务或自定义端点，成本与可用性受模型和后端影响；不同终端后端的持久化与服务器成本差异较大，需按部署环境评估。

---

## 每日趋势 #11 · [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent) · `连续上榜`

⭐ 42,619 · 今日 +45 · C++ · Other

**定位：** 基于 C++/Qt 与 libtorrent 的跨平台 BitTorrent 客户端，面向需要稳定下载种子的用户，提供功能丰富的桌面下载管理。

qBittorrent 是一个用 C++/Qt 编写的 BitTorrent 客户端，底层使用 libtorrent（libtorrent-rasterbar）处理种子与 peer 连接。它面向普通与进阶下载用户，主打快速、稳定，并带有 Unicode 支持和多项功能；运行形态是桌面客户端，安装方式参考仓库的 INSTALL 文件。其定位是其他 BitTorrent 客户端的替代方案，核心差异在于轻量 Qt 桌面实现与成熟 libtorrent 引擎的组合。

**核心能力与机制：**
- 使用 C++/Qt 开发，并基于 libtorrent 库实现 BitTorrent 下载与 peer 交互。
- 以替代其他 BitTorrent 客户端为目标，强调快速、稳定并提供 Unicode 支持。
- 内置 DB-IP 的 IP to Country Lite 数据库，用于解析 peer 所属国家。
- 提供跨平台桌面客户端形态，并对源码与二进制进行签名分发。

- **技术生态**：C++ / Qt / libtorrent / BitTorrent / 跨平台桌面应用
- **适合人群**：适合需要跨平台 BitTorrent 桌面客户端的用户与爱好者。建议重点看 INSTALL 构建/安装说明、COPYING 许可证，以及与其他客户端的功能差异说明。
- **客观备注**：README 未提供详细功能清单、系统要求或使用限制；需自行参考 INSTALL 与 COPYING 构建、许可与签名信息。

---

## 每日趋势 #12 · [openai/openai-cookbook](https://github.com/openai/openai-cookbook) · `连续上榜`

⭐ 78,146 · 今日 +61 · Jupyter Notebook · MIT

**定位：** OpenAI 官方 API 示例与指南合集，面向开发者，提供用 Python 调用 GPT 等模型完成常见任务的代码。

这是一个由 OpenAI 维护的示例与教程仓库，主要用 Jupyter Notebook 展示如何调用 OpenAI API 完成常见任务，如文本生成、问答等。README 说明大部分示例用 Python 编写，但概念可迁移到其他语言；运行需 OpenAI 账号和 API key，并通过环境变量 OPENAI_API_KEY 或 IDE 中的 .env 文件传入。仓库同时提供在线 cookbook 导航入口，适合快速查阅和上手。

**核心能力与机制：**
- 用 Jupyter Notebook 示例演示 OpenAI API 的常见任务，便于直接运行和修改。
- 要求 OpenAI 账号与 API key，并支持通过 OPENAI_API_KEY 环境变量或 .env 文件配置。
- 大部分示例为 Python 编写，但强调概念可应用到其他语言。
- 提供 cookbook.openai.com 导航入口，并链接相关工具、指南与课程资源。

- **技术生态**：Python / Jupyter Notebook / OpenAI API / OpenAI API key / 环境变量 / .env / MIT License
- **上手参考**：注册 OpenAI 账号并获取 API key，设置环境变量 OPENAI_API_KEY，或在仓库根目录创建含 OPENAI_API_KEY=... 的 .env 文件，然后运行 Notebook 示例。
- **适合人群**：适合刚接触 OpenAI API、想快速找到常见任务示例的开发者。建议重点看 Notebook 示例、API 配置说明，以及 cookbook.openai.com 的相关资源与分类指南。
- **客观备注**：需要 OpenAI 账号和 API key，可能产生 API 调用费用；示例主要面向 Python，其他语言需自行迁移概念。

---

## 每日趋势 #13 · [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) · `连续上榜`

⭐ 157,842 · 今日 +174 · C · Apache-2.0

**定位：** scrcpy 是一款免费开源的 Android 屏幕镜像与控制工具，通过 USB 或 TCP/IP 连接电脑，无需 root 或设备端应用，即可用电脑键鼠操作手机。

scrcpy 通过 ADB 连接 Android 设备，实时传输屏幕视频（并支持音频，Android 11+）并注入键鼠输入，实现屏幕镜像与远程控制。它无需 root、无需在设备上安装应用，仅在电脑端运行，支持 Linux、Windows、macOS。核心定位是轻量低延迟：原生显示仅设备画面，30~120fps、1920×1080 以上、约 35~70ms 延迟、首屏约 1 秒。除基础镜像外，还支持录屏、虚拟显示、屏幕关闭时镜像、双向剪贴板、摄像头镜像（Android 12+）、Linux V4L2 网络摄像头、HID 键鼠模拟、游戏手柄与 OTG 模式等。

**核心能力与机制：**
- 无需 root 且设备端无需安装应用，仅通过 USB 或 TCP/IP 连接即可镜像并控制 Android 设备。
- 性能与延迟表现突出：30~120fps、1920×1080 以上画质、约 35~70ms 延迟，首屏约 1 秒显示。
- 功能丰富：音频转发（Android 11+）、录屏、虚拟显示、屏幕关闭镜像、双向剪贴板、摄像头镜像（Android 12+）与 Linux V4L2 网络摄像头。
- 支持 HID 物理键鼠模拟、游戏手柄、OTG 模式，并可通过命令行调整编解码、分辨率与帧率等参数。

- **技术生态**：C / Android / ADB / FFmpeg/libav / H.264/H.265 / V4L2
- **上手参考**：在 Android 设备启用 USB 调试（至少 API 21，音频需 API 30+），按 README 安装 Linux、Windows 或 macOS 版本，然后运行 scrcpy 连接设备即可开始镜像与控制。
- **适合人群**：适合需要把 Android 设备当大屏使用、做演示、远程操作或录屏的开发者与测试人员。建议重点看 README 文档中的连接、视频编解码/分辨率调优、录屏与虚拟显示章节，并结合实际设备延迟与帧率测试。
- **客观备注**：需启用 USB 调试并依赖 ADB；部分设备（如小米）可能需额外启用安全设置调试权限；音频、摄像头等功能有 Android 版本限制，Linux V4L2 仅限 Linux。

---

## 每周趋势 #1 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 19,676 · 本周 +8,440 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac 与 PC 也能运行大模型。

Magnitude 是一个开源本地推理引擎，面向希望在自家硬件上运行开放模型的开发者与 Agent 用户。它把稀疏 MoE 模型拆成多个专家分层：GPU 存共享层和常用专家，系统 RAM 存下一层，NVMe SSD 存其余部分，并预测预取下一 token 需要的专家。它还会按实际芯片自动编译优化内核、为模型匹配推测解码草稿，并自动配置硬件，无需手动调参。提供桌面应用、无头 CLI 与 Docker，能一键接入 Pi、OpenCode、Codex、Claude Code 等 Agent。

**核心能力与机制：**
- 把模型分层存放在 GPU、RAM 和 SSD，并预测预取即将激活的专家，支持内存小于模型的运行。
- 在下载模型时自动针对具体硬件编译和优化内核，并为每个模型匹配最佳推测解码草稿。
- 自动配置机器、管理 KV 内存与共享前缀缓存，面向并发 Agent 场景设计。
- 支持 Hugging Face GGUF 模型，覆盖 Apple Silicon、NVIDIA、AMD、Intel 及纯 CPU 环境。

- **技术生态**：Rust / GGUF / Hugging Face / Apple Silicon / NVIDIA / AMD / Intel
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；也可使用 curl -fsSL https://magnitude.dev/install.sh | sh（macOS/Linux）或 PowerShell 的 irm https://magnitude.dev/install.ps1 | iex 安装 CLI。
- **适合人群**：适合希望在普通 Mac/PC 本地运行开放大模型、并接入现有 Agent 的开发者。建议重点看其分层专家流式与预取机制、硬件自动内核调优，以及官方基准与支持的模型/Agent列表。
- **客观备注**：依赖本地 GPU/RAM/SSD 性能，VRAM 至少需容纳模型激活专家；磁盘与内存不足时会降速，且需支持目标模型家族与 Agent 集成。

---

## 每周趋势 #3 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 24,776 · 本周 +5,089 · Python · Apache-2.0

**定位：** 面向社区与团队的开源 AI 机器人平台，可把 Agent、工作流、知识库接入 Discord、Telegram、飞书、微信等聊天应用。

LangBot 让 AI 助手直接进入聊天软件，用于回答问题、协助社区管理、处理团队请求和自动化常规任务。它提供可视化工作流画布、Agent、知识库与插件市场，并能连接多种聊天平台与 AI 服务；部署方式包括云端、桌面版（macOS/Windows，beta）、一键安装脚本、Docker Compose 或手动/Kubernetes 等，适合自托管或在线使用。

**核心能力与机制：**
- 可把 Dify 已有 Agent 接入 Discord、Telegram、Slack 等频道，也可连接 n8n、Langflow 等流程。
- 用知识库存放产品指南、FAQ 与价格，让机器人在微信客服或企业微信等渠道回答客户问题。
- 支持由时间或平台事件触发的提醒、活动报名与告警转发等工作流，并可在可视化画布中编排步骤。
- 官方维护 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、Lark、钉钉等适配器，另有 KOOK、Matrix、Mattermost 等社区维护适配器。

- **技术生态**：Python / Docker / Docker Compose / lbctl / LangBot CLI / Agent / Workflow / Knowledge Base / 插件市场
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器；或在 macOS/Windows 安装桌面版（beta）。也可运行 curl -fsSL https://langbot.app/install.sh | bash（Windows 用 install.ps1），完成后打开 http://localhost:5300，并用 lbctl upgrade 更新。
- **适合人群**：适合希望把 AI 放进现有聊天群、客服或团队协作的开发者与运营者；进仓库可重点看多平台适配、工作流/Agent 编排、知识库与部署文档，并自行测试不同模型和平台的接入成本。
- **客观备注**：桌面版仅在计算机开启时运行，需 24/7 服务应用云端或服务器部署；社区适配器不在官方测试覆盖范围，且可能依赖外部模型或服务 API。

---

## 每周趋势 #4 · [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · `连续上榜`

⭐ 12,418 · 本周 +4,326 · Python · MIT

**定位：** 一个 Agent 技能：把任何流程、想法或问题设计成以文件夹结构为 agent 架构的 ICM 工作区，或重组已有文件夹。

ICM（Interpretable Context Methodology）用编号文件夹表示流程顺序，用层级控制上下文范围，用纯 Markdown 保存状态，让单个 agent 按需读取正确文件，替代多 agent 编排代码。该技能提供 Build 模式（从你的描述提取阶段、校验和稳定/每运行内容，生成最小工作区）和 Restructure 模式（审计现有文件，分类为目录/合同/工厂/产品/死文件，提出迁移图供批准后迁移并校验）。工作区以 AGENTS.md 为入口，依赖通用 Agent Skills 格式，可在 Codex、Claude Code、Cursor 等支持 SKILL.md 的 agent 中使用。

**核心能力与机制：**
- 用三个原语构建：sequence（编号步骤，输出作为下一步输入）、shelf（同形文件文件夹）、catalog（指向下层的小文件），并组合出 Pipeline、Record library、Knowledge bundle、Context map、System map 等可嵌套形式。
- 每个步骤以 check 结束（人工、脚本或小模型），错误在下一步放大前被拦截；结果用 walk test 校验：无记忆的 agent 仅凭文件就能定位、行动并报告状态。
- 知识库形式可从转录和研究构建，引用会逐条与来源核对；工作区只是普通文件夹和 Markdown，AGENTS.md 作为入口，工具找不到该名字时可获一行指向，且不依赖单一厂商。
- 提供可选标准库 Python 3 脚本，用于检查链接和输入路径、生成交互式工作区图、生成索引并核对引用；无 shell 的 agent 可跳过。

- **技术生态**：Python 3（标准库脚本） / Markdown / AGENTS.md / Agent Skills / SKILL.md / MIT 许可
- **上手参考**：保留文件夹名 icm-architect，将其放入支持 Agent Skills 的 agent 技能目录（如 Codex 的 ~/.agents/skills/、Claude Code 的 ~/.claude/skills/、Gemini CLI 的 ~/.gemini/skills/ 等），然后让 agent 执行“ICM this”“structure this for agents”或“build me a workspace for X”。
- **适合人群**：适合希望用文件夹和 Markdown 组织 agent 工作流、减少编排代码的开发者和知识管理者。进仓库可重点看 SKILL.md 的路由与方法、references 细节、assets/templates 起点，以及 scripts 的校验与图生成能力，并对比现有多 agent 框架在可解释性与跨 agent 兼容性上的差异。
- **客观备注**：主要依赖 agent 读取 SKILL.md 与文件的能力，不同 agent 支持与安装方式可能不同；脚本为可选且需 shell，知识库引用核对等能力可能随实现与来源质量变化。

---

## 每周趋势 #5 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 14,011 · 本周 +4,770 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 启动并用 Docker Compose 拉起 LLM、数据库、沙箱等服务，辅助攻击与调查。

Decepticon 是一个自主红队代理，目标是让 AI 按计划执行渗透测试与攻击链，而不只是跑 nmap 写报告。开源版是 CLI 工具：安装后用 onboard 配置模型与 API key，再启动核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、沙箱），并进入终端交互；BloodHound CE、Sliver C2、REA/Ghidra 等专业工具按需启动。README 还提到自托管 Web 工作区，能在浏览器里观察 agent 使用终端、浏览器、Ghidra 和 BloodHound 的过程。项目正在全部移植到 Rust，并开发 Windows/Linux/macOS 桌面应用。

**核心能力与机制：**
- 基于 LangGraph 等构建自主代理，可按任务推进并调用工具执行渗透测试步骤，而非仅生成报告。
- CLI 内置 /plan、/mode red、/mode blue、/sessions、/resume 等命令，支持规划、模式切换与续跑。
- 可作为 MCP 服务器接入 Claude Code 或 Codex，并用 pip 安装 client SDK，路由到运行时服务。
- 自托管 Web 工作区整合终端、浏览器、Ghidra 与 BloodHound，便于在浏览器观察代理实时操作。

- **技术生态**：Python / LangGraph / LangChain / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：安装 Docker 与 Docker Compose v2；macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，然后 decepticon onboard 交互配置 provider、API key 与模型，再运行 decepticon 启动服务并进入 CLI。Windows 可用 install.ps1。
- **适合人群**：适合关注 AI 安全、自动化渗透测试与红队工作流的开发者和安全团队；建议重点看快速开始、CLI 参考，以及 MCP/SDK 集成文档，并结合授权环境测试其实际攻击链与工具调用表现。
- **客观备注**：需自备 LLM 提供商与 API key，依赖 Docker 及多种本地/按需服务；仅适合授权环境，README 未充分说明许可与商业/API 成本细节。

---

## 每周趋势 #6 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `连续上榜`

⭐ 7,126 · 本周 +3,262 · C++ · MIT

**定位：** 面向 NVIDIA Blackwell GPU 的本地大模型推理引擎，支持 MoE 专家放入系统 RAM，并兼容 OpenAI 与 Anthropic API。

Basalt 是一个本地 LLM 推理引擎，面向 NVIDIA Blackwell 显卡（sm_120），也支持 DGX Spark、RTX Spark 等集成 Blackwell 设备。它把能放进 VRAM 的模型权重加载到 GPU，放不下的 MoE 专家放到系统 RAM，必要时可跨多张 GPU；运行形态是可执行文件加本地服务端，可通过 OpenAI/Anthropic 兼容接口调用。README 列出多个模型示例，并提供 doctor 检查环境、serve 启动服务等流程。

**核心能力与机制：**
- 面向 NVIDIA Blackwell GPU 优化，支持 sm_120 及 DGX Spark、RTX Spark 的集成 Blackwell 设备。
- 将模型中放不下的 MoE 专家放到系统 RAM，并可选用更多 GPU，缓解显存容量限制。
- 服务器同时兼容 OpenAI 和 Anthropic API，便于接入现有客户端。
- 提供 basalt doctor 检查驱动、GPU、cuBLAS、Python 包等环境并给出修复提示。

- **技术生态**：C++ / NVIDIA Blackwell GPU / CUDA 13 / cuBLAS / OpenAI API / Anthropic API / CMake
- **上手参考**：从 Release 解压预构建包，进入目录用 uv sync 建立 Python 环境；或克隆源码后运行 cmake --workflow --preset release 构建。再下载模型、配置 basalt_config.json，执行 bin/basalt serve --config basalt_config.json 启动服务。
- **适合人群**：适合使用 NVIDIA Blackwell 本地部署大模型、尤其是显存不够的 MoE 模型的开发者。建议重点看平台兼容与构建文档、模型配置及 doctor/serve 启动流程，并关注实际显存与系统 RAM 分配表现。
- **客观备注**：依赖 NVIDIA Blackwell GPU、R580+ 驱动及 CUDA 13/cuBLAS；预构建 Linux 包需较新 glibc/libstdc++，部分系统需源码构建或容器。

---

## 每周趋势 #7 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 94,783 · 本周 +3,140 · TypeScript · AGPL-3.0

**定位：** 开源实时全球情报仪表盘，聚合地缘冲突、航运咽喉、市场与国家风险，提供 Web、桌面、终端与 MCP 接入。

World Monitor 把多源新闻、军事/经济/灾害/网络/气候等信号汇入统一态势界面，AI 生成新闻简报，并用 3D 地球（globe.gl）与 WebGL 平面图（deck.gl）双地图引擎展示共享图层；还提供 CII 国家不稳定指数、财经雷达、预测市场与直播电视等面板。可通过 Web、Tauri 桌面、npx 终端面板、CLI、SDK 和 MCP 服务器使用；可用 Ollama 本地运行，无需 API key。

**核心能力与机制：**
- AI 聚合全球与区域新闻并生成简报，支持多语言界面、本地语言源与 RTL 布局。
- 3D 地球与 WebGL 平面双地图引擎共用图层目录，可切换科技、财经、商品、能源等站点变体。
- 提供 31 个一级国家的实时 CII v14 分数、分段与约 24 小时变动，并做跨流信号关联。
- 支持 Docker 一键自托管（含 Redis、AIS 中继与种子数据），也可用 Ollama 本地化 AI。

- **技术生态**：TypeScript / React / Vite / globe.gl / deck.gl / Tauri 2 / Docker / Redis
- **上手参考**：可执行 `curl -fsSL https://www.worldmonitor.app/install.sh | bash` 自托管完整 Docker 栈，随后打开 localhost:3000；也可用 `npx worldmonitor` 打开终端仪表盘，或 `npm install -g worldmonitor` 安装 CLI。API key 可选。
- **适合人群**：适合关注地缘政治、市场与基础设施监控的开发者、分析师和 AI 工具集成者；建议重点看自托管文档、MCP 接口与数据源/算法说明，并核对 API 密钥与本地模型配置。
- **客观备注**：自托管需运行 Docker 栈并管理密钥与数据；实时数据依赖外部来源，MCP/SDK 接入可能涉及网络与服务配置。

---

## 每周趋势 #8 · [stablyai/orca](https://github.com/stablyai/orca) · `连续上榜`

⭐ 183,107 · 本周 +20,076 · TypeScript · MIT

**定位：** Orca 是一款开源 agent IDE，能用自有订阅运行 Claude Code、Codex 等多机器多 bot 协作，支持 Slack、手机和远程触发。

Orca 是一个把多个 AI bot 放进 agent IDE 的桌面/移动/远程运行环境：你可用自己的 Claude Code、Codex 等订阅驱动 bot，在 Slack、Linear、GitHub 里提任务，bot 修复 bug 后返回可审查的 PR；它还能编程拆分大任务、并行工作树、审查 diff 并把反馈回给 agent。核心是把 agent、终端、浏览器、diff 放在可分割的工作区，并通过 CLI、插件和移动端扩展使用。

**核心能力与机制：**
- 可在 Slack、Linear 或 GitHub 请求 bot 修 bug，运行在你自己的 Claude Code 或 Codex 上，返回已测试的 PR。
- 可在 Chat UI 或原始 CLI 运行任意 agent，并在两者间移动对话而不丢失上下文。
- 可把大任务交给一个 agent，由它拆分工作、在各自工作区启动 worker agent 并汇总结果。
- 支持远程服务器、SSH 主机或为 worktree 分配云 VM，agent 可在笔记本睡眠时继续运行。

- **技术生态**：TypeScript / Claude Code / Codex / GitHub / Linear / Slack
- **上手参考**：README 未给出具体安装命令；可从项目页面下载 Orca，或查看官方文档/移动应用安装说明。
- **适合人群**：适合希望用自有 API 订阅管理多个 AI 编码 agent、跨机器并行开发的开发者。建议重点看 bots 工作流、编排/工作树文档、远程运行与安全说明，并对比其与现有 agent IDE 的任务拆分与审查流程。
- **客观备注**：依赖你自有的 Claude Code、Codex 等订阅或服务，可能涉及多机器/云 VM 配置与 API 成本；移动端版本仍为早期（如 Android 0.0.78），功能与平台适配可能不完整。

---

## 每周趋势 #9 · [Niko1221/Strata](https://github.com/Niko1221/Strata) · `连续上榜`

⭐ 63,555 · 本周 +7,858 · C++ · MIT

**定位：** 一款面向消费级硬件的本地大模型推理引擎，支持 Windows、Linux、Mac，能在 Intel、AMD、Nvidia 与 Apple 设备上一键安装并运行 AI 模型。

Strata 是一个免费开源的本地 AI 推理引擎，目标是让普通电脑也能运行大模型，用于聊天、编程和图像相关任务。它提供桌面应用和终端两种使用方式：桌面端在一个窗口中完成聊天、文件处理与实时预览；终端端通过 strata launch 启动并按提示下载模型。安装时会按显卡自动下载引擎，支持多种量化模型包，并根据显存和内存给出不同配置建议。其核心差异是面向多厂商硬件的兼容与一键安装，降低本地部署门槛。

**核心能力与机制：**
- 支持 Intel、AMD、Nvidia 与 Apple 硬件，覆盖 RTX 20/30/40/50、Radeon 7700/7800/7900、RX 9060/9070 等显卡。
- 提供桌面应用与终端命令 strata launch，桌面端集成聊天、文件与实时预览。
- 推荐 ISTA-DASLab、Unsloth 等提供商的模型包，并给出显存与 RAM 匹配的不同尺寸配置。
- 首次启动可自动下载适配显卡的引擎，无需账号，免费开源。

- **技术生态**：C++ / 本地推理引擎 / Windows / Linux / Mac / NVIDIA / AMD / Intel / Apple 硬件 / GGUF 模型包 / 桌面应用与终端 CLI
- **上手参考**：从 GitHub Releases 下载对应系统安装包（Windows x64、Linux x86_64 AppImage、macOS arm64），安装后选择模型并开始聊天；或终端安装后运行 strata launch，按提示下载并启动模型。
- **适合人群**：适合希望在个人电脑运行大模型、使用编程工具或本地聊天的开发者与爱好者。建议重点看安装与显存适配文档、模型兼容表，以及终端启动流程。
- **客观备注**：性能与可用内存强依赖显卡和内存配置；模型包体积较大，首次下载与运行可能占用较高资源。

---

## 每周趋势 #10 · [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) · `连续上榜`

⭐ 9,078 · 本周 +3,737 · TypeScript · AGPL-3.0

**定位：** 一款免费开源的桌面 AI 工作站，集成本地聊天、图像/视频生成与编程代理，无需 Docker、终端或云端。

Locally Uncensored 是一个面向桌面端的本地 AI 工作站应用，把聊天、图像与视频生成以及编程代理整合到同一个界面中。用户安装后选择模型即可使用，本地模式下推理和生成都在本机机器上完成，无需 Docker、终端或配置文件。README 还提到可选的 LU Cloud 用于在托管 GPU 上运行更大模型，云端使用需付费，本地模式保持免费。

**核心能力与机制：**
- 一个桌面应用覆盖聊天、图像/视频生成和编程代理，适合不想用终端或 Docker 的用户。
- README 称聊天可在大多数 8 GB 内存的 PC 上运行，图像生成建议 6–8 GB VRAM，较大视频模型需 12 GB 以上。
- 提供 Windows、macOS、Linux 和 Android 安装包；macOS 与 Android 部分功能或测试状态有限。
- 可选 LU Cloud 通过同一应用的云开关运行大模型，提供一次性积分包或月付方案，本地模式仍免费。

- **技术生态**：TypeScript / 桌面应用 / 本地 AI 推理 / 图像/视频生成 / 编程代理 / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载最新版本：Windows 用 setup.exe 或 msi，Linux 用 AppImage/deb/rpm，macOS 用 dmg，Android 用 apk 安装；安装后选择模型即可开始使用。
- **适合人群**：适合希望在本机使用聊天、生成和编程代理、又不想搭 Docker/终端环境的开发者与普通用户。进仓库可重点看 Releases 与下载表、模型硬件要求，以及本地模式与 LU Cloud 的区别。
- **客观备注**：本地生成对显存和内存要求较高；macOS 与 Android 部分功能测试不完整；可选云服务需付费，且 Windows 安装器目前可能触发 SmartScreen。

---

## 每周趋势 #11 · [thesysdev/openui](https://github.com/thesysdev/openui) · `连续上榜`

⭐ 23,724 · 本周 +3,628 · TypeScript · MIT

**定位：** OpenUI 是一个开源的生成式 UI 标准与全栈框架，让 LLM 按紧凑的 OpenUI Lang 流式输出结构化界面，并在 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 等多端渲染。

OpenUI 把模型输出从纯文本扩展为可渲染的 UI：开发者先定义或复用组件库，系统据此生成提示词，LLM 输出 OpenUI Lang 流，客户端解析器逐 token 解析并交给 Renderer 实时渲染，形成“组件库→提示词→LLM→流式语言→渲染→实时 UI”的链路。它提供框架无关的核心，以及 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 等运行时，并可通过 @openuidev/channels 在 Slack、Teams、Discord、Telegram、WhatsApp 输出原生交互卡片；React 另有组件库与开箱聊天界面。

**核心能力与机制：**
- OpenUI Lang 是为模型生成 UI 设计的紧凑、流式优先语言，可边生成边解析渲染，而不是等完整文本后再处理。
- 组件库可用于生成模型提示词，限定模型可生成的组件范围，并支持图表、表单、表格、布局等内置组件。
- 同一输出可由 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 等运行时渲染，也可在 Slack、Teams、Discord、Telegram、WhatsApp 显示原生交互消息。
- README 称 OpenUI Lang 比 JSON 最多减少 67% token，适合关注 LLM 输出成本与流式体验的场景。

- **技术生态**：TypeScript / OpenUI Lang / React / Vue / Svelte / Angular
- **上手参考**：可执行 npx @openuidev/cli@latest create --name genui-chat-app，按向导生成带流式输出、内置 UI 和 OpenUI Lang 支持的示例应用；也可访问 Playground 用默认组件库实时生成 UI。
- **适合人群**：适合正在做 AI 助手、Copilot 或交互式产品、并希望用组件库约束 LLM 生成界面的开发者。建议重点看 lang-core 的解析与提示词生成、React 运行时及聊天示例，并对比 JSON 方案的 token 消耗与流式渲染表现。
- **客观备注**：依赖 LLM 服务与模型输出质量，组件库和提示词设计影响生成效果；多平台运行时与聊天平台集成可能存在适配或维护差异。

---

## 7天新星 #1 · [tiann/iDroid](https://github.com/tiann/iDroid) · `连续上榜`

⭐ 13,053 · 7天新星 · C++ · GPL-3.0

**定位：** 在普通 Android 应用内无需 root、无需刷机、无 CPU 模拟，直接在手机 arm64 上运行未修改的 iOS 系统并进入主屏与应用。

iDroid 把 iOS 系统放进一个普通 Android 应用里运行：Android 与 iPhone 同为 arm64，因此它只替换内核，用名为 ikernel 的小程序承担 Apple XNU 的职责。iOS 系统调用经 seccomp 拦截后由 ikernel 处理，每个 iOS 进程以 Linux 进程形式运行在应用沙箱内并共享内核状态；显示、触控、音量键、扬声器与传感器直接暴露给 iOS，Metal 经 reims-vgpu 与 metal2vulkan 转为 Vulkan 并使用 GPU 加速，否则回退 CPU 渲染。运行形态是普通 Android App，首次启动后从 Apple 服务器下载固件，需联网与较大存储空间。

**核心能力与机制：**
- 无需 root、无需刷机，iOS 在普通 Android 应用内运行，切后台可继续运行，强制停止或卸载会干净关闭。
- iOS 代码直接运行在手机 arm64 CPU 上，无指令翻译；初始设置完成后可在一分钟内启动到主屏。
- 支持 GPU 的设备通过 Vulkan 运行 Metal，最高可达屏幕刷新率（约 120 FPS），不支持时回退 CPU 渲染。
- 可安装未加密的 .ipa（及 .tipa）到主屏；App Store 下载的加密应用无法运行，iDroid Assistant 仅用于文件传输，不提供 TrollStore 权限。

- **技术生态**：C++ / Android / iOS / arm64 / Vulkan / Metal
- **上手参考**：从 GitHub Releases 下载最新 iDroid-*.apk 安装并打开，按首次向导检查设备、设置并下载 iOS 固件；需 arm64（LSE 原子）、Linux 4.19+（无指针认证，否则 5.13+ 或带 PAC 键控制的内核）、6 GB RAM（推荐 8 GB）和约 50 GB 空闲空间。
- **适合人群**：适合对跨系统运行、移动端虚拟化与底层内核/图形转换感兴趣的开发者与爱好者；进仓库可重点看 docs/architecture.md、gpu/README.md 与 KNOWN-ISSUES.md，核对设备/GPU 兼容性与已知限制。
- **客观备注**：仍在开发中，存在粗糙边缘与缺失功能；依赖 Apple 固件与许可、较大存储与内存，且 iOS 应用需为未加密 IPA，加密 App Store 应用无法运行。

---

## 7天新星 #2 · [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) · `连续上榜`

⭐ 6,662 · 7天新星 · Python · MIT

**定位：** 一行命令检测设备硬件，自动挑选并安装适合本地运行的无审查 LLM，配 Ollama 离线私密部署。

面向希望本地运行、无需账号且不想被云模型拒答的用户，uai 读取 GPU、内存与空闲磁盘，自动从数百个已排序的无审查模型中选出最适合的版本（并与原版并列对比），安装 Ollama 与模型，并按可用内存把上下文设为 8K 到 64K，随后用 20 个问题测试拒答表现。运行形态是终端 CLI（也可接入编码代理），手机端提供模型文件与 4 步引导。与只让用户自选的 Ollama 或只评分的 llmfit 相比，它强调自动匹配、无审查排序与上下文调优。

**核心能力与机制：**
- 读取 GPU、RAM 和免费磁盘，自动选出能运行的最强无审查模型，并并列显示最好原版模型的分数与差异。
- 安装 Ollama 与模型后生成 my-ai 环境，上下文长度按可用内存从 8K 调到 64K，减少低显存卡下长对话遗忘。
- 提供 uai test，用 20 个常见助手常拒答的无害问题检验模型拒答表现；README 给出 RTX 3060 12GB 上 Qwen3.5-9B-heretic-v2 Q4_K_M 约 38.5 到 41 tokens/s、20/20 通过的实测。

- **技术生态**：Python / Ollama / GGUF / CLI / LLM / 本地离线推理
- **上手参考**：macOS/Linux 可执行 curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash；Windows PowerShell 用 irm .../install.ps1 | iex。也可 git clone 后运行 python3 uai.py（Windows 用 python uai.py），需 Python 3.9+。
- **适合人群**：适合希望在自己设备上运行无审查模型、想省去手动比对模型与量化版本的开发者和隐私优先用户；进仓库可重点看自动硬件匹配与上下文设置逻辑、uai test 的 20 题设计，以及 README 给出的硬件实测与对比表。
- **客观备注**：README 仅测量 RTX 3060 12GB 环境，Mac、Linux 与手机尚未实测；依赖 Ollama 与本地显存/磁盘，模型与推理可能占用较高资源，且无审查模型使用需自行承担合规与安全责任。

---

## 7天新星 #3 · [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) · `连续上榜`

⭐ 4,588 · 7天新星 · Python · Other

**定位：** 一个免费开源的 Claude 交易学习课程与工具集，用 7 阶段地图、44 策略和 13 个回测脚本，系统教人设计、测试并安全运行量化交易。

它把从“什么是夏普比率”到设计、测试并带护栏地实盘系统化策略，整合进 GitHub，每个页面都能一键调用 Claude。核心是 7 阶段学习地图、30 天计划、90+ 术语表、44 条改写自公开研究的策略（含思路、规则、失效方式与原论文），以及 13 个无前视、计真实成本并留出 hold-out 的 Python 回测。另有 Claude 提示词、工作流、Claude Code 设置、MCP、skills、agents 与护栏，以及链上/加密量化（资金费、基差、AMM、MEV、预测市场），数学内容可在 hft.md 以交互 3D 查看。

**核心能力与机制：**
- 7 阶段学习地图配 30 天计划与检查点，按学习者身份（新手、程序员、交易者、面试准备、加密原生）给出入口路径。
- 44 条策略覆盖股票、跨资产、商品、货币、期权波动率、加密、微观结构/高频，并附原论文与失效方式。
- 13 个可运行 Python 回测声称无前视、含真实成本并留出 hold-out，可离线运行；另有 12 项回测陷阱与指标、风险与仓位 sizing 内容。
- Claude 集成：每页 Ask Claude 按钮打开 claude.ai 带好提示，Open in Claude Code 按钮预填任务；含 MCP、skills、agents 与护栏。

- **技术生态**：Python / GitHub / Claude / Claude Code / MCP / Backtesting / On-chain / Crypto
- **上手参考**：克隆或打开仓库，按学习者身份进入学习地图 Stage 0 或对应板块；README 称 Claude Code 可整仓读取并运行脚本，具体安装命令以仓库文档为准。
- **适合人群**：适合想用 Claude 辅助学习量化交易、需要系统课程与可运行回测的开发者和交易者；进仓库可重点看 learning-map 路线、backtesting 陷阱与指标、以及 code 与 claude 板块的实际示例。
- **客观备注**：主要是学习资源与示例，README 未提供收益保证；实盘需自行评估数据、成本、模型风险与监管要求，Claude 辅助不等于交易建议。

---

## 7天新星 #4 · [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) · `连续上榜`

⭐ 3,894 · 7天新星 · Python · MIT

**定位：** 一个用 Python 实现的量化交易数学知识库，含 10 个层级、50 条公式和 148 个已测试函数，面向量化交易者与面试准备者。

该仓库把量化交易机器人核心数学按 10 个层级、50 条公式整理，每个公式都配有通俗解释、收益算术演示、面试问答和可导入的 Python 函数。覆盖概率、统计、线性代数、优化、时间序列、随机过程、衍生品、风险、微观结构与研究等模块，依赖 numpy 与 scipy，226 条测试覆盖 152 个函数。还提供 qtmath-check 命令，输入单列日收益率 CSV 即可做 Sharpe 显著性、Deflated Sharpe、最大回撤、VaR/ES、Kelly 仓位等统计检查，并给出“边缘看似真实/有前景但未证实/无证据”的判断。另可作为 MCP 服务器接入 Claude、Cursor 或 Codex，由 AI 调用已测试函数而非自行计算。

**核心能力与机制：**
- 50 条公式逐一给出含义、收益算术步骤、面试考法和可导入的 Python 函数，便于理解与复用。
- 226 条测试覆盖 152 个函数，README 示例显示 Kelly、Black-Scholes、Sharpe t 统计、伪赢概率、VaR 等结果可复现。
- qtmath-check 可读取单列日收益率 CSV，检查 Sharpe 显著性、Probabilistic/Deflated Sharpe、回撤、VaR/ES、Kelly 规模并给出英文理由判断。
- 提供 qtmath-mcp 服务器，暴露约 150 个工具，让 Claude、Cursor 或 Codex 调用已测试函数计算量化数学。

- **技术生态**：Python / numpy / scipy / MCP / CLI / unittest
- **上手参考**：执行 pip install git+https://github.com/51bodila/quant-trading-math 后导入 qtmath 调用函数；也可安装后使用 qtmath-check my_returns.csv，或配置 qtmath-mcp 接入 AI 编辑器。
- **适合人群**：适合量化交易、回测评估和面试准备的开发者；建议重点看 10 个层级文档、qtmath-check 示例，以及 MCP 工具说明与测试覆盖。
- **客观备注**：qtmath-check 只是统计检查，不能识别前视偏差、遗漏交易成本或市场状态变化；MCP 依赖本地安装与 AI 客户端配置。

---

## 7天新星 #5 · [anshpay/simbox](https://github.com/anshpay/simbox) · `连续上榜`

⭐ 3,353 · 7天新星 · Python · MIT

**定位：** 一款 Linux 上的 Apple 生态统一编排与性能层，借助 x86sim、reims-vgpu 与 xtool 运行未修改的 ARM64 模拟器与 macOS KVM，实现无 macOS 开发。

simbox 是一个零依赖的 Python CLI，把多个后端整合到一个命令行中：用 x86sim 在 x86_64 Linux 上直接运行未修改的 ARM64 iOS/iPadOS/watchOS/tvOS/visionOS 27.2 模拟器，无需 macOS VM，并提供硬件 Metal-over-Vulkan；用 reims-vgpu + QEMU/KVM + Ambrosia 运行 macOS 26/27 虚拟机，支持 btrfs CoW 快照、SSH simctl 与端口转发。它还提供 Mac-free SwiftUI/XCTest/React Native/Flutter 构建，以及 rootless Darling 的 macOS CLI 用户land。

**核心能力与机制：**
- 用 x86sim 在 x86_64 Linux 上运行未修改的 ARM64 iOS/iPadOS/watchOS/tvOS/visionOS 27.2 模拟器，无需 macOS VM，并支持硬件 Metal-over-Vulkan。
- 用 reims-vgpu + QEMU/KVM + Ambrosia 运行 macOS 26/27 虚拟机，README 称 316 ms 中位数即时唤醒、0.00% CPU 待机，并提供 13 种内置显示预设与 btrfs CoW 快照。
- 提供 Mac-free 开发循环：3.1 GiB 九平台 Xcode 27.2 Swift SDK、1.16s 增量 SwiftUI 重建、8.30s ARM64 iOS 27.2 XCTest，以及 Swift LLDB、CocoaPods、React Native/Expo、Flutter 与发布工具。

- **技术生态**：Python / x86sim / reims-vgpu / QEMU/KVM / xtool / Darling
- **上手参考**：README 节选未给出具体安装命令；可参考仓库 Quickstart 文档按说明安装并使用 simbox CLI。
- **适合人群**：适合 Linux 上做 Apple 应用/UI 开发与测试的开发者和团队；建议重点看 Quickstart、架构与硬件支持矩阵，并核对 README 标称的基准测试与你硬件的差异。
- **客观备注**：README 警告 Apple 限制 Xcode/SDK 与 macOS 在非 Apple 主机上的使用，违规可能影响开发者计划与证书；且依赖 Apple 硬件/许可与特定 Linux 硬件支持。

---

## 7天新星 #6 · [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) · `连续上榜`

⭐ 3,317 · 7天新星 · TypeScript · AGPL-3.0

**定位：** 一款开源 WebGL2 动画与本地面捕工作台，面向 Live2D 角色与 AI 角色创作者，支持眨眼、转头、口型同步与全息卡制作。

这是一个面向二次元角色动画与表情试玩的 Web 工作台，基于 WebGL2 自研 2.5D 引擎，通过 4×4 三次贝塞尔曲面变形和 Body→Neck→Head 统一前向运动学驱动角色，并用 MediaPipe Face Landmarker（ARKit 52）在本地追踪 52 项面部信号、麦克风做音频口型。运行形态是浏览器中的 Web 应用，可本地 `npm run dev` 启动，也构建为零外部 CDN 依赖的离线静态产物并部署到 Cloudflare Workers；另有桌宠模式把角色做成无边框透明置顶浮窗。角色可从内置 17 套 AI 娘造型或自建 Live2D 角色使用，核心差异是不依赖闭源 Cubism SDK，并强调隐私模式与本地面捕。

**核心能力与机制：**
- 自研 WebGL2 2.5D 引擎：4×4 三次贝塞尔曲面变形、1D 贝塞尔路径变形，以及 Body→Neck→Head 统一前向运动学，减少大转头时的头颈错位。
- Physics3 耦合多段摆锤物理，实时驱动刘海、侧发/后发、呆毛、机械猫耳、果冻眼高光、睫毛、百褶裙和飘带等部件。
- 纯本地隐私面捕：离线打包 MediaPipe Face Landmarker（ARKit 52）、逐通道 One-Euro 自适应滤波、麦克风音频口型，并默认隐藏摄像头预览。
- 单图层独立预览：点击拆件缩略图可在灯箱中 50%–500% 缩放平移、切换底色并下载单层 PNG。

- **技术生态**：TypeScript / WebGL2 / MediaPipe / ARKit 52 / Cloudflare Workers / Nano Banana 3
- **上手参考**：克隆或下载仓库后执行 `npm install`、`npm run dev` 启动本地开发环境；首次使用相机或麦克风时按浏览器提示授权。构建离线静态产物用 `npm run build`，部署到 Cloudflare Workers 用 `npm run deploy`。
- **适合人群**：适合二次元角色动画、Live2D 创作、AI 角色与本地隐私面捕关注的开发者；进仓库可重点看 `src/engine/` 的 WebGL2 与 Physics3 实现、`src/engine/faceTracker.ts` 的面捕流程，以及 Agent Skill 文档和角色适配清单。
- **客观备注**：角色素材与语核酱形象版权归语核科技所有，部分角色采用 CC BY-NC-ND 4.0，商用或其他用途需原作者书面授权；云端朗读会发送文本与密钥，需核对接口地址。

---

## 7天新星 #7 · [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) · `连续上榜`

⭐ 3,260 · 7天新星 · 未知语言 · 未标注 License

**定位：** 用纯代码（SVG/JS）统一生成图像、文字与音频的多模态表示，浏览器直接渲染并解码声音。

Qwen-SVG 提出一种用代码书写的显式统一表示：图像用路径与渐变等 SVG 元素绘制，视频用定时变换或 CSS @keyframes 动画，文字用排版与矢量笔画，音频用量化余弦系数加噪声编码，再由 JavaScript 解码合成语音、音效与音乐。这些内容可放进同一个 SVG 文件，浏览器渲染画面、JS 解码音频，适合需要可编辑、可解释、可程序化生成多模态内容的场景。

**核心能力与机制：**
- CodeImage 用路径、基本形状、渐变和不透明度构建图形，便于定位和编辑图像的各个部件。
- CodeVideo 用定时变换或 CSS @keyframes 控制物体的移动、旋转和缩放，并用关键帧指定动作与时机。
- CodeLanguage 支持可编辑的多语言排版与用矢量路径绘制的书法/笔画。
- CodeAudio 用量化余弦系数存储音频内容、用低层噪声表示噪声，由 JavaScript 解码重建语音、音效与音乐。

- **技术生态**：SVG / JavaScript / CSS @keyframes / 矢量路径 / 浏览器渲染
- **上手参考**：README 示例提供可直接在浏览器打开的 SVG 源文件；打开后浏览器渲染画面，JavaScript 解码音频。若浏览器阻止自动播放，可点击场景试听。
- **适合人群**：适合关注多模态生成、代码驱动内容、SVG 编辑与可解释表示的开发者。建议重点看 CodeImage/CodeVideo/CodeLanguage/CodeAudio 的编码格式、SVG 结构与 JS 音频解码实现，并对比示例文件的可编辑性与渲染效果。
- **客观备注**：README 未说明许可证、依赖与成熟度；音频依赖 JavaScript 解码，浏览器自动播放可能受限，实际生成与编辑能力需自行验证。

---
