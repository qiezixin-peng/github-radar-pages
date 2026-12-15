# GitHub 每日趋势总榜 · 2026-12-15

> 数据来源：GitHub 每日趋势 13 + 每周趋势 10 + 7天新星 7（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · `新上榜`

⭐ 104,328 · 今日 +1,514 · TypeScript · Apache-2.0

**定位：** HeyGen 的开源 AI 视频编辑器：用 HTML/CSS/JS 写动画，经 CLI 或 Claude Code 等 agent 生成并渲染出可逐帧修改的 MP4。

HyperFrames 是 HeyGen 推出的开源 AI 视频编辑框架（Apache 2.0），核心是把 HTML、CSS、JavaScript、媒体和可 seek 动画确定性渲染成 MP4。用户可描述视频、使用自有素材或改写已有视频，得到可编辑到单帧的项目，调整标题、剪辑速度或字幕时只改对应部分。使用方式包括浏览器或桌面版 Studio（免费计划，含内置 agent）、CLI，以及接入 Claude Code、Codex、Cursor、Gemini CLI 等 agent 的 skills；无需 React。

**核心能力与机制：**
- 以 HTML/CSS/JS 编写视频内容，通过框架渲染为确定性 MP4，适合脚本化编辑和可重复生成。
- 支持使用自有素材编辑视频，也能改写或重制已有视频，并可针对标题、剪辑节奏、字幕等做局部修改。
- 提供浏览器 Studio、桌面应用、CLI，以及面向 Claude Code、Codex、Cursor、Gemini CLI 等 agent 的 skills 接入。
- README 展示网站片头、无脸解说、卡通解说、真实 UI 动画、3D 预告、Remotion 项目迁移等多种成片示例。

- **技术生态**：TypeScript / HTML/CSS/JavaScript / FFmpeg / Claude Code / Codex / Apache-2.0
- **上手参考**：README 给出的 agent 技能安装命令为 `npx skills add heygen-com/hyperframes`；也可尝试浏览器 Studio 或下载 Mac、Windows、Linux 桌面应用（免费计划）。具体 CLI 安装与渲染命令未在节选中完整给出。
- **适合人群**：适合需要用代码生成、批量或自动化视频、并希望用 agent 编辑视频的开发者和创作者。进仓库可重点看 HTML 到 MP4 的渲染原理、CLI 命令、agent skills 文档，以及与 Remotion 等方案的迁移/对比说明。
- **客观备注**：依赖 HeyGen 账号、云端/agent 服务或付费模型与额度；本地渲染可能较耗资源，且免费与付费额度、平台支持需按实际计划确认。

---

## 每日趋势 #2 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 40,351 · 今日 +1,527 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出存入 SQLite 索引并按需检索，减少上下文占用。

它在本地沙箱中运行 Agent 的文件读取、命令执行和页面抓取，完整输出写入项目级 SQLite 索引（~/.context-mode/context.db），Agent 只获取需要的片段；Code Mode 让 Agent 写短脚本，仅脚本打印内容进入上下文。支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent，含 CLI/插件/技能等形态，安装后可离线使用，零遥测。

**核心能力与机制：**
- 工具输出先进入本地 SQLite FTS5 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，只有脚本打印内容进入上下文。
- 在 36 条 10KB 以上原始输出的测试中，中等回复比原始输出小 99.4%。
- 免费且本地运行，数据存于 ~/.context-mode，零遥测，安装后可离线使用。

- **技术生态**：JavaScript/Node.js / SQLite FTS5 / 本地沙箱 / Claude Code / Codex CLI / npm
- **上手参考**：需 Node 24.15.0+；Windows 另需 Git for Windows（Git Bash）。按 Agent 选择安装命令，npm 包与命令为 context-mode；Claude Code、Codex、Gemini CLI、Qwen Code 从 GitHub 安装。
- **适合人群**：适合使用 Claude Code、Codex 等编码 Agent、常处理大输出的开发者。建议重点看安装与兼容 Agent 文档、Code Mode 工作原理及 36 行基准测试的测试数据与方法。
- **客观备注**：源码许可为 Other，需自行确认；依赖 Node 24.15.0+ 及部分 Agent 的安装方式，Windows 需 Git for Windows；另有需账号/订阅的付费 Gateway 服务。

---

## 每日趋势 #3 · [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) · `连续上榜`

⭐ 4,985 · 今日 +768 · Go · AGPL-3.0

**定位：** 单二进制自托管客服工单系统，整合邮箱、实时聊天与 WhatsApp，替代 Intercom、Zendesk、Chatwoot。

LibreDesk 是开源自托管客户支持台，面向需要统一处理邮件、实时聊天和 WhatsApp 会话的团队。它以单个 Go 服务分发，配合 Postgres 与 Redis 运行；支持共享收件箱、团队/标签/状态/属性、可搜索多语言帮助中心，以及基于知识库的 AI 助手和客服助手（起草回复、总结会话）。另有自动分配、宏、SLA、CSAT 与分析、OIDC 登录、活动日志及 API/Webhook。

**核心能力与机制：**
- 共享收件箱把邮件、实时聊天和 WhatsApp 会话放到一个界面处理。
- AI 助手可用知识库回答实时聊天问题，并在需要时交接给人工客服。
- 客服助手可在收件箱内起草回复、总结会话并查找答案。
- 自动分配、宏、SLA 提醒、CSAT 与响应/解决率分析覆盖常见客服流程。

- **技术生态**：Go / Vue.js 3 / Shadcn UI / PostgreSQL / Redis / Docker Compose
- **上手参考**：Docker 方式：下载 docker-compose.yml 与 config.sample.toml，复制为 config.toml 并编辑，执行 docker compose up -d；然后运行 docker exec -it libredesk_app ./libredesk --set-system-user-password 设置 System 用户密码，访问 http://localhost:9000 登录。
- **适合人群**：适合需要自托管客服台、希望统一多渠道并可借助 AI 减轻人工的团队。建议重点看安装/配置文档、AI 知识库与人工交接流程，以及自动分配、SLA 与权限的实际配置。
- **客观备注**：需自行运维 Postgres、Redis 与配置；WhatsApp 依赖 Meta Cloud API，AI 与集成可能涉及外部服务或成本，且自托管责任由运营者承担。

---

## 每日趋势 #4 · [horizon-rust/horizon](https://github.com/horizon-rust/horizon) · `新上榜`

⭐ 12,946 · 今日 +85 · Rust · Other

**定位：** 用 Rust 从零重写的 Minecraft 26.3 客户端/服务器，能打开原存档和接入原版服务器，面向想换引擎体验的玩家。

Horizon 是 Minecraft 26.3 的 Rust 全新实现，主打用自有引擎重做游戏，同时兼容已有世界与服务器：生存、创造和硬核模式、各维度地形、怪物、村民和红stone均按原版逻辑呈现，存档可直接打开。它支持原版与 Horizon 服务器、LAN 及邀请码好友世界，另有自定义模组、着色器包、远距离地形、HDR、控制器与动态光等增强；还提供高性能、低内存、快速启动的专用服务器软件。需自备 Minecraft: Java Edition 并安装 26.3 启动一次，Horizon 不含任何 Minecraft 文件。

**核心能力与机制：**
- 从零用 Rust 重写 Minecraft 26.3，保留原版生存、创造、硬核及各维度的地形、怪物、村民和红stone行为。
- 可直接打开既有存档，并连接原版与 Horizon 服务器、LAN 或通过邀请码共享世界。
- 提供自研模组系统、着色器包，以及远至 1024 区块的地形、HDR、控制器支持和动态光等超越原版特性。
- 配备高性能、低内存、接近即时启动的专用服务器软件，并公开服务器基准测试。

- **技术生态**：Rust / Minecraft Java Edition 26.3 / 游戏引擎/区块世界 / 模组系统 / 着色器 / 专用服务器
- **上手参考**：从 playhorizon.dev 或官方 Releases 获取 Horizon；需自备 Minecraft: Java Edition，安装 26.3 并启动一次。支持 Windows x64/ARM64、macOS 12+、Linux x86-64。
- **适合人群**：适合关心 Minecraft 引擎性能、兼容性或自研模组/服务器的玩家与开发者。建议重点看官方安装与模组文档、服务器基准，以及与原版加速模组的对比测试。
- **客观备注**：需自备 Minecraft: Java Edition 并遵守 EULA；非 Mojang/微软官方产品，且依赖特定游戏版本与平台。

---

## 每日趋势 #5 · [openai/skills](https://github.com/openai/skills) · `新上榜`

⭐ 29,884 · 今日 +95 · Python · 未标注 License

**定位：** OpenAI 的 Codex 技能目录，收集可被 AI 代理发现、加载的指令与脚本文件夹，用于把特定任务打包成可复用能力。

Agent Skills 是一类由指令、脚本和资源组成的文件夹，AI 代理可发现并用于完成特定任务，强调一次编写、到处使用。该仓库为 Codex 提供技能与分发示例，系统技能随最新 Codex 自动安装，精选或实验性技能可用内置安装器按名称或 GitHub 目录安装，安装后重启 Codex 生效。注意仓库已废弃，当前示例应转向 OpenAI Plugins 仓库及构建插件指南。

**核心能力与机制：**
- 技能由包含指令、脚本和资源的文件夹构成，AI 代理可发现并用于完成特定任务。
- 系统技能位于 .system，随最新版本 Codex 自动安装。
- 精选与实验性技能可用 $skill-installer 按名称、文件夹或 GitHub 目录 URL 安装。
- 每个技能目录内含 LICENSE.txt，单独声明许可。

- **技术生态**：Python / Codex / Agent Skills / GitHub / Shell/脚本
- **上手参考**：README 未给出通用安装命令；系统技能自动随最新 Codex 安装，精选或实验性技能可在 Codex 中用 $skill-installer 按名称或 GitHub 目录安装，安装后重启 Codex。
- **适合人群**：适合使用 Codex 并希望了解技能如何打包、分发与安装的开发者；可重点看 .system、.curated、.experimental 目录结构、安装器用法及各技能 LICENSE.txt，并注意仓库已废弃。
- **客观备注**：仓库已废弃，当前 Codex 技能与插件示例应转向 OpenAI Plugins 及官方构建插件指南；技能许可需逐目录查看。

---

## 每日趋势 #6 · [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) · `新上榜`

⭐ 80,039 · 今日 +496 · Python · Other

**定位：** 一个免费路由中间件，把 Claude Code、Codex 等 12 种编码工具接到 61 个提供商的免费/付费/本地模型上。

free-claude-code（FCC）是一个独立开源的模型路由层，不修改各编码工具本身，而是把它们的请求转发到你选择的模型提供商，从而在终端、IDE、桌面应用、手机（Discord/Telegram）或浏览器原生会话中使用。README 称其支持 12 种 harness、4 种 API 格式和 61 个提供商，并保留原生流式、工具调用与交错思考；还可用 RTK/Headroom 降低 token 用量，并提供重试、限速、并发控制、模型/提供商与多密钥自动回退。免费额度与限制由各提供商控制，且项目不属于 Anthropic。

**核心能力与机制：**
- 可把 12 种编码 harness（含 Claude Code、Codex、Aider、VS Code Chat 等）接入任意受支持提供商的模型。
- 提供 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses、Gemini generateContent 四种 API 入口。
- README 称每月免费 token 超 13 亿，并可用 RTK 与 Headroom 把 token 用量降至最高约 90%。
- 内置自动重试、可配置限速与并发控制，以及模型/提供商和多 API 密钥的自动回退。

- **技术生态**：Python / Claude Code / Codex / RTK / Headroom / NVIDIA NIM
- **上手参考**：macOS/Linux 可执行 README 给出的 curl 安装脚本；Windows 用 PowerShell 远程执行安装脚本。安装时选择至少一个编码 agent，可选启用 RTK + Headroom。随后启动 fcc-server（Windows/macOS 可从桌面或菜单图标打开），在 Admin UI 配置提供商与 API key。
- **适合人群**：适合希望用低成本或免费额度运行 Claude Code/Codex 等编码工具的开发者。进仓库可重点看 Providers 支持列表、免费额度与 ToS 说明，以及四种 API 兼容和回退/限速配置的实现。
- **客观备注**：免费额度与限制由各提供商控制且可能变化；依赖第三方 API/服务，需遵守其 ToS，集成可能被移除；配置与多密钥回退可能增加复杂度。

---

## 每日趋势 #7 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 15,057 · 今日 +3,377 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅与离线下载。

HentaiPark 是一个成人内容聚合客户端，面向成年用户，汇集本子、里番、JAV、写真、视频、小说与游戏等第三方站点资源，核心痛点是原来分散站点查找、阅读、观看和收藏不便。它通过多站搜索、链接或番号直达、作品资料浏览、榜单与图片反搜，统一到阅读、播放、收藏、追更和下载流程；手机版为 Android 7.0+，界面与体验最成熟，平板、iOS、Windows、macOS 与 Linux 处于试用、原型或自建/构建阶段，各端无自动同步。

**核心能力与机制：**
- 支持多站搜索，并可按二次元、三次元和媒体类型筛选；粘贴链接或番号可直达作品。
- 提供漫画滚动、翻页与双页阅读，视频选集、倍速与续播，小说书签、标注与朗读。
- 支持下载漫画、视频、音声、小说、帖子、文章附件与游戏资源，导入导出 CBZ 并导出完成图集章节 PDF。
- 含榜单、图片反搜、站点评论/回复/图片与部分直播间弹幕，以及翻译标题、章节、简介、标签、评论、正文、字幕和弹幕。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64, 便携 ZIP) / Web 自部署 / CBZ/PDF 导出
- **上手参考**：从 GitHub Releases 下载对应平台安装包：Android 手机装 Android 7.0+ APK（多数设备选 arm64-v8a）；iOS/iPadOS 15+ 需签名后安装；Windows 选 x64 或 ARM64 安装程序/便携 ZIP。macOS 暂无安装包，Linux 可本地构建预览，Web 可自行部署供一人使用。
- **适合人群**：适合需要在一个客户端聚合多个成人站点、并重视本地离线与隐私控制的成年用户；建议重点看 docs/PLATFORMS.md、docs/SITES.md 与站点/插件安全说明，并确认所需站点支持、登录/代理需求及备份加密方式。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异；需自行遵守当地法律与站点规则，部分站点需登录/代理，插件与备份中的凭据存在安全风险。

---

## 每日趋势 #8 · [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) · `连续上榜`

⭐ 40,770 · 今日 +547 · Rust · MIT

**定位：** 一款 Rust 编写的本地 LLM 硬件适配工具，自动检测 CPU、显存与加速器配置，推荐适合你机器运行的开源模型与量化方案。

llmfit 通过读取 CPU 核心数、系统内存、GPU 型号与显存（含统一内存）以及 CUDA、Apple Silicon、ROCm、OneAPI 等加速环境，分析模型参数量、上下文长度与 GGUF/AWQ/GPTQ/EXL2 等量化格式，估算显存占用与 tokens/s 速度，并按质量、速度、适配度和上下文维度打分。它提供默认交互式 TUI、经典 CLI 与 Web 仪表盘，另有 REST API 供编排或自动化调用；支持多 GPU、MoE 架构与动态量化选择，并可接入 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时。

**核心能力与机制：**
- 自动检测 CPU、内存、GPU/显存与统一内存，并识别 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI 等加速环境。
- 基于参数量、上下文长度和量化格式估算内存占用与 tokens/s，按质量、速度、适配度与上下文维度评分模型。
- 提供默认 TUI、经典 CLI、Web 仪表盘与 REST API；支持多 GPU、MoE、动态量化选择及多种本地运行时。
- 新版集成集群规划，可面向 Kubernetes、Ray 仪表盘或 cluster.toml 评估 GPU 空闲情况并排布模型副本。

- **技术生态**：Rust / GGUF / TUI / Web Dashboard / REST API / Ollama / llama.cpp / MLX
- **上手参考**：可通过 WinGet（winget install --exact --id AlexsJones.llmfit）或 Scoop（scoop install llmfit）安装；README 节选未给出完整安装与启动命令，安装后可使用默认 TUI 或经典 CLI 模式。
- **适合人群**：适合希望在本地机器上筛选可运行开源 LLM、并比较量化与运行时方案的开发者与爱好者；建议重点看硬件检测与模型兼容引擎、基准测量/分享流程，以及集群规划文档。
- **客观备注**：依赖本地硬件与运行时环境，速度与适配结论受 GPU、内存、量化方式影响；基准与分享涉及下载模型、服务和测量，可能耗时并占用显存/磁盘。

---

## 每日趋势 #9 · [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) · `连续上榜`

⭐ 54,090 · 今日 +673 · TypeScript · AGPL-3.0

**定位：** Shannon 是 Keygraph 开发的自主 AI 渗透测试工具，面向 Web 应用与 API，通过源码分析和真实漏洞利用验证，帮助团队在生产前发现问题。

Shannon 把源码分析与浏览器自动化、命令行工具结合：先分析 Web 应用源码识别潜在攻击路径，再对运行中的应用和 API 执行真实利用，只有能证明的漏洞才进入报告。它以 CLI 形式本地运行，通过交互式启动器引导配置与首次渗透测试，定位是补充人工渗透测试、按构建或发布频繁执行的自动化安全测试；README 称其不替代专业人员。

**核心能力与机制：**
- 结合源码分析与浏览器自动化、命令行工具，识别攻击路径并对运行中的 Web 应用和 API 执行真实利用。
- 只将有可用证明概念的漏洞纳入最终报告，强调“No exploit, no report”。
- 可按构建或发布触发，用于缩小人工渗透测试频率低造成的安全缺口；README 还提到 CI/CD 集成与 GitHub Actions。

- **技术生态**：TypeScript / AI Agent / LLM/OpenAI / 浏览器自动化 / CLI / GitHub Actions
- **上手参考**：执行 npx @keygraph/shannon@latest，交互式启动器会引导完成设置并运行首次渗透测试；README 还列出先决条件与运行步骤。
- **适合人群**：适合希望在 CI/CD 中做自动化 Web/API 安全测试、并关注 AI 代理与真实利用的开发者与安全团队；建议重点看架构、安全范围与限制、AI 提供商/本地模型及 BYOK 说明，并核对利用场景与成本。
- **客观备注**：需自行运行并配置模型/密钥，可能依赖商业 API 与计算成本；README 提示需处理 OpenAI 访问检查、运行限制与 Git worktree 扫描等约束，且不替代人工渗透测试。

---

## 每日趋势 #10 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 272,321 · 今日 +671 · Python · Other

**定位：** Nous Research 推出的自我改进 AI 代理，能从经验创建并优化技能，跨会话记忆与用户建模，适合终端与多平台使用。

Hermes Agent 是 Nous Research 开发的自主 AI 代理，核心是闭环学习：完成复杂任务后自主生成技能，技能在使用中自我改进，并用 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，同时用 Honcho 进行对话式用户建模。它提供完整 TUI，也通过单个网关接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台，并内置 cron 定时自动化、子代理并行委派，以及本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等终端后端。可接入多种模型并用 `hermes model` 切换，运行形态上可在本地、VPS、服务器或无服务器环境使用。

**核心能力与机制：**
- 内置学习循环：从复杂任务自主创建技能，技能在使用中改进，并持续积累与用户相关的知识。
- 支持 FTS5 会话搜索，结合 LLM 摘要检索过去对话，实现跨会话回忆。
- 通过单网关接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，并支持语音备忘录转写。
- 内置 cron 调度器，可用自然语言创建每日报告、夜间备份和每日审计等无人值守任务。

- **技术生态**：Python / TUI / FTS5 / LLM / Docker / Telegram/Discord/Slack/WhatsApp/Signal
- **上手参考**：Linux、macOS 或 WSL2 可执行 `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash` 安装；Windows PowerShell 可执行 `iex (irm https://hermes-agent.nousresearch.com/install.ps1)`。安装后重新加载 shell 并运行 `hermes` 开始聊天。
- **适合人群**：适合希望用 AI 代理处理长期任务、定时自动化并跨聊天平台使用的开发者和个人用户。建议重点看学习循环与技能机制、会话记忆/搜索、子代理与终端后端的文档，以及不同模型接入和成本说明。
- **客观备注**：依赖外部模型服务与多平台/基础设施配置，成本和可用性随模型、环境及调用量变化；README 未充分说明许可细节与部分平台成熟度。

---

## 每日趋势 #11 · [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent) · `新上榜`

⭐ 42,618 · 今日 +45 · C++ · Other

**定位：** 基于 C++/Qt 与 libtorrent 的跨平台 BitTorrent 客户端，面向需要稳定下载器的用户，提供功能丰富的种子管理与网络下载能力。

qBittorrent 是一个用 C++/Qt 编写的 BitTorrent 客户端，底层依赖 libtorrent（libtorrent-rasterbar）处理种子与磁力链下载。它面向普通与进阶下载用户，目标是成为其他 BitTorrent 客户端的实用替代品，主打快速、稳定，并支持 Unicode 及多种功能。程序以桌面客户端形式运行，具体安装与构建方式见仓库 INSTALL 文件；README 未展开详细架构或命令。

**核心能力与机制：**
- 使用 C++/Qt 开发，并基于 libtorrent 库实现 BitTorrent 客户端核心下载能力。
- 定位为其他 BitTorrent 客户端的良好替代品，强调快速、稳定并提供丰富功能。
- 支持 Unicode 显示/处理，并使用 DB-IP 的 IP to Country Lite 数据库解析 peer 所属国家。
- 从 v3.3.4 起源码 tarball 与二进制文件签名，提供 PGP 公钥以校验发布包。

- **技术生态**：C++ / Qt / libtorrent / BitTorrent / 跨平台
- **适合人群**：适合关注开源 BitTorrent 客户端或跨平台桌面下载工具的开发者与用户。建议重点看 INSTALL 构建/安装步骤、COPYING 许可证，以及与其他客户端的功能差异与平台适配。
- **客观备注**：README 未提供详细功能清单、系统要求或使用限制；下载 BitTorrent 内容可能受当地法律与网络策略约束，需自行合法使用。

---

## 每日趋势 #12 · [openai/openai-cookbook](https://github.com/openai/openai-cookbook) · `新上榜`

⭐ 78,142 · 今日 +61 · Jupyter Notebook · MIT

**定位：** OpenAI 官方 API 示例与指南合集，面向开发者，提供用 Python 调用 GPT 等模型完成常见任务的代码。

这是 OpenAI 官方维护的 API 使用示例与教程仓库，主要用 Jupyter Notebook 编写，演示如何用 OpenAI API 完成常见任务。运行示例需 OpenAI 账号和 API key，并把 key 放入环境变量 OPENAI_API_KEY 或 IDE 根目录的 .env 文件；多数示例用 Python，但概念可迁移到其他语言。仓库同时提供在线 cookbook 导航与相关资源链接，适合查阅调用范式和官方用法。

**核心能力与机制：**
- 提供使用 OpenAI API 完成常见任务的示例代码与指南，便于快速参考官方调用方式。
- 示例主要用 Python 和 Jupyter Notebook 编写，贴合数据分析与原型验证流程。
- 运行前需 OpenAI 账号及 API key，通过 OPENAI_API_KEY 环境变量或 .env 配置。
- 仓库附带在线 cookbook 与相关资源入口，方便按主题查找指南和工具。

- **技术生态**：Python / Jupyter Notebook / OpenAI API / OpenAI API Key / MIT License
- **上手参考**：注册 OpenAI 账号并获取 API key，设置环境变量 OPENAI_API_KEY（或在仓库根目录创建含 OPENAI_API_KEY=... 的 .env），然后直接运行仓库中的 Jupyter Notebook 示例。
- **适合人群**：适合刚接入 OpenAI API 或想查官方调用范式的开发者；建议重点看按任务分类的 Notebook 示例、API 版本与参数说明，并对比自己业务场景中的输入输出。
- **客观备注**：需 OpenAI API key 并可能产生 API 费用；示例主要面向 Python，其他语言需自行迁移。

---

## 每日趋势 #13 · [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) · `新上榜`

⭐ 157,831 · 今日 +174 · C · Apache-2.0

**定位：** 一款免root、无需安装App的Android屏幕镜像与控制工具，通过USB或TCP/IP连接，用电脑键鼠实时查看并操作手机屏幕。

scrcpy 通过ADB连接Android设备，实时传输屏幕视频（及Android 11+的音频）到电脑，并反向注入键鼠输入来控制设备，无需root或设备端应用，仅在电脑端运行。它支持Linux、Windows、macOS，强调低延迟（约35~70ms）、快速启动（约1秒显示首帧）和高分辨率（1920×1080以上），并提供录屏、虚拟显示、摄像头镜像、HID模拟、OTG模式等扩展能力。

**核心能力与机制：**
- 无需root且不在设备上安装任何应用，仅通过USB或TCP/IP连接即可镜像并控制Android屏幕。
- 支持音频转发（Android 11+）、屏幕录制、虚拟显示、屏幕关闭时仍镜像，以及双向剪贴板。
- 可模拟物理键盘/鼠标（HID）与游戏手柄，Linux下还能将摄像头或屏幕输出为V4L2网络摄像头。
- 性能与质量可调：30~120fps、1920×1080以上，支持H.265等编码并限幅限帧以优化性能。

- **技术生态**：C / Android ADB / FFmpeg / libav / H.264/H.265 视频编码 / Linux V4L2 / USB / TCP/IP
- **上手参考**：从官方GitHub仓库获取发布或源码（勿从随机网站下载），在Android上启用USB调试，按平台文档安装依赖后运行 scrcpy 即可连接设备镜像与控制；具体命令见README与文档。
- **适合人群**：适合需要把Android设备当大屏使用、远程演示或自动化测试的开发者与运维。建议重点看ADB/USB调试配置、视频编解码与分辨率/帧率调优文档，以及Linux V4L2摄像头暴露的用法。
- **客观备注**：依赖Android USB调试（OTG模式除外）及平台特定依赖；部分设备需额外开启安全设置权限；音频与摄像头功能有Android版本要求。

---

## 每周趋势 #1 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 19,667 · 本周 +8,440 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac 和 PC 也能跑大模型。

Magnitude 是一个开源本地推理引擎，面向已有硬件的开发者和个人用户，解决显存不够装下大模型的问题。它把稀疏 MoE 模型拆成专家分层：GPU 存共享层和常用专家，系统 RAM 存下一层，NVMe SSD 存其余部分，并预测预取下一 token 需要的专家。它还会在下载模型时自动编译优化内核、匹配推测解码草稿，并配置机器，无需手动调参；桌面应用、headless CLI 和 Docker 均可使用，可一键接入多个编码 agent。

**核心能力与机制：**
- 把模型分层放进 GPU、RAM 和 SSD，流式加载专家，让显存小于完整模型的机器也能运行。
- 按具体芯片自动编译和优化内核，并为每个模型匹配最佳推测解码草稿。
- 面向并发 agent 设计，灵活使用 KV 内存和共享前缀缓存。
- 支持 Hugging Face GGUF 模型，覆盖主流开放权重家族，包括可从 RAM/SSD 流式传输的稀疏 MoE。

- **技术生态**：Rust / GGUF / Hugging Face / Apple Silicon / NVIDIA/AMD/Intel GPU / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；或使用 curl -fsSL https://magnitude.dev/install.sh | sh（macOS/Linux）安装 CLI，也可按文档使用 Docker。
- **适合人群**：适合想在普通 Mac/PC 本地运行开放大模型、并给编码 agent 提供本地推理的开发者。建议重点看模型分层与专家预取机制、硬件兼容与基准测试，以及各 agent 一键接入文档。
- **客观备注**：性能依赖 GPU、RAM、SSD 和模型；VRAM 至少需容纳当前激活专家，较大模型可能依赖较快 NVMe。需使用支持的 GGUF 模型家族，且 agent 接入能力可能随版本变化。

---

## 每周趋势 #3 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 24,772 · 本周 +5,089 · Python · Apache-2.0

**定位：** 让 AI 助手进入 Slack、Discord、Telegram、微信等聊天平台，通过工作流、Agent、知识库和插件处理社区、团队与客服任务。

LangBot 是一个开源 AI 机器人平台，把大模型能力接入常见聊天应用。你可选择聊天平台、接入模型或已有 Dify/n8n/Langflow/Coze 等工作流，再用可视化画布配置流程或 Agent，让机器人在群聊里答疑、摘要讨论、处理常规请求、定时提醒或转发告警，也能基于知识库回答客户问题。部署上有云端、桌面版（macOS/Windows，beta）、一键安装脚本、Docker Compose 等方式；核心是 Python 实现，面向社区维护、团队协作与客服场景。

**核心能力与机制：**
- 可接入 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉等平台，社区维护适配还包括 KOOK、Matrix、Mattermost、Satori 等。
- 支持工作流、Agent、知识库与插件，可用可视化画布编排时间或平台事件触发的提醒、报名、告警转发等任务。
- 可连接 ChatGPT、DeepSeek、Claude、Gemini、GLM、Ollama、Kimi 等模型及 Dify、n8n、Langflow、Coze 等现有工作流，便于复用已有 Agent 流程。
- 提供云端、桌面版、一键安装和 Docker Compose 等部署方式；云端免费额度含 LangBot Models，桌面版无需自装 Python/Docker，但仅在本机开启时运行。

- **技术生态**：Python / Docker / Docker Compose / lbctl / LangBot CLI / 可视化工作流画布 / LLM/聊天平台适配器
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器。也可下载 macOS/Windows 桌面版（beta）；或在 macOS/Linux 运行 curl -fsSL https://langbot.app/install.sh | bash，Windows 用 PowerShell 的 irm ... | iex，完成后打开 http://localhost:5300，并用 lbctl upgrade 更新。
- **适合人群**：适合希望把 AI 放进即时通讯和客服场景、又希望自托管或接入现有 Dify/n8n 流程的开发者与团队。建议重点看平台适配器、工作流/Agent 编排文档，以及云端、桌面版与自托管部署的差异。
- **客观备注**：桌面版仅在本机开启时运行，需 24/7 服务应用云端或服务器部署；社区维护适配不在官方测试覆盖内，且自托管需按环境配置模型与平台。

---

## 每周趋势 #4 · [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · `连续上榜`

⭐ 12,415 · 本周 +4,326 · Python · MIT

**定位：** 一个 Agent 技能：把任何流程、想法或问题设计成以文件夹结构为 agent 架构的 ICM 工作区，或重组已有文件夹。

ICM（Interpretable Context Methodology）用编号文件夹表示流程顺序，用层级控制上下文范围，用普通 Markdown 保存状态，让一个 agent 按需读取正确文件，替代多 agent 编排代码。技能提供 Build 模式：从你描述的工作中提取阶段、校验和稳定/每运行内容，生成最小工作区；Restructure 模式：审计现有文件夹，分类文件并提出迁移图，经批准后迁移并校验。工作区以 AGENTS.md 为入口，依赖通用 Agent Skills 格式，可在 Codex、Claude Code、Cursor 等支持 SKILL.md 的 agent 中使用。

**核心能力与机制：**
- 用三个原语构建工作区：编号 sequence 串联步骤，shelf 存放同形文件，catalog 指向下层；Pipeline、Record library、Knowledge bundle、Context map、System map 等形式可嵌套。
- 每个步骤以 check 结束（人、脚本或小模型），错误在下一步放大前被捕捉；walk test 要求无记忆的 agent 仅凭文件完成定位、行动和状态报告。
- 工作区是普通文件夹和 Markdown，AGENTS.md 作为入口，工具找不到该名字时可获一行指向；不依赖单一厂商，附带可选标准库 Python 脚本用于链接检查、图形、索引和引文核对。
- 支持 Build 与 Restructure 两种模式：后者可分类文件为 catalog/contract/factory/product/dead，发现引用关系，提出迁移图并批准后执行验证。

- **技术生态**：Python 3（标准库脚本） / Agent Skills / SKILL.md / Markdown / AGENTS.md / 文件夹工作区
- **上手参考**：保留文件夹名 icm-architect，将其放入支持 Agent Skills 的 agent 技能目录（如 Codex 的 ~/.agents/skills/、Claude Code 的 ~/.claude/skills/、Gemini CLI 的 ~/.gemini/skills/ 等），然后让 agent 执行“ICM this”“structure this for agents”或“build me a workspace for X”。
- **适合人群**：适合希望用文件夹和 Markdown 组织 agent 工作流、减少编排代码的开发者与知识管理者。进仓库可重点看 SKILL.md 的路由与方法、references 的模式细节，以及 scripts 的校验/图形/索引/引文核对能力。
- **客观备注**：依赖 agent 读取 SKILL.md 与文件夹的能力；脚本为可选且需 shell，未提供具体安装或性能数据，迁移需用户批准并验证。

---

## 每周趋势 #5 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 13,995 · 本周 +4,770 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，基于 LLM 编排攻击流程，CLI 与自托管 Web 工作区一体。

Decepticon 是一个自主红队代理，目标是让 AI 按计划执行渗透测试任务，而不只是运行 nmap 后写报告。它用 LangGraph 编排多 Agent 工作流，默认本地拉起 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 与沙箱等服务，专项工具（BloodHound CE、Sliver C2、REA/Ghidra）按需启动；用户可在终端 CLI 中交互，也可通过自托管 Docker 网页工作区观察 Agent 使用浏览器、Ghidra、BloodHound 的过程。README 称正在全部移植到 Rust 并开发桌面应用，当前为开源 CLI 演示与自托管 Web 体验。

**核心能力与机制：**
- 基于 LangGraph 的多 Agent 编排，配合 LLM 代理与沙箱执行，用于自主渗透测试。
- 提供终端 CLI，支持 /plan、/mode red-blue、/sessions、/resume 等会话与任务控制。
- 可通过 MCP 接入 Claude Code 或 Codex，并用 pip 安装 client SDK 构建自定义编排。
- 自托管 Docker Web 工作区可集中查看终端、浏览器、Ghidra 与 BloodHound及 Agent 实时操作。

- **技术生态**：Python / LangGraph / LangChain / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：安装 Docker 与 Docker Compose v2；macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置提供商与 API key，最后 decepticon 启动服务并进入 CLI；Windows 可用 install.ps1。
- **适合人群**：适合红队、AI 安全与自动化渗透测试关注者，适合想自托管试验 Agent 工作流的团队。建议重点看攻击链编排、沙箱隔离、MCP/SDK 集成及与传统工具的对比，并确认授权与合规边界。
- **客观备注**：依赖商业 LLM API 与多服务，需自行配置密钥并承担成本；README 称正移植 Rust、桌面应用未完成，当前以 CLI/自托管 Web 为主。

---

## 每周趋势 #6 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `连续上榜`

⭐ 7,124 · 本周 +3,262 · C++ · MIT

**定位：** 面向 NVIDIA Blackwell GPU 的本地大模型推理引擎，支持 Qwen、DeepSeek 等模型，能把超出显存的 MoE 专家放到系统内存，并提供 OpenAI/Anthropic 兼容服务。

Basalt 是一个本地 LLM 推理引擎，面向 NVIDIA Blackwell 显卡（sm_120），也支持 DGX Spark、RTX Spark 等集成 Blackwell 的 Arm64 设备。它把模型权重放到 GPU 上运行，放不下的混合专家模型专家可放到系统 RAM，并可跨多张 GPU。服务端同时兼容 OpenAI 和 Anthropic API，适合本地部署和调用。README 列出的模型包括 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen3.8-27B、Qwen4-35B-A3B 等。

**核心能力与机制：**
- 面向 NVIDIA Blackwell GPU（sm_120）优化，支持 Linux x86-64 与 Windows x64，以及 DGX Spark/RTX Spark 的 Arm64 集成 Blackwell（sm_121）。
- 支持将放不进显存的 MoE 专家放到系统 RAM，并可使用更多 GPU，适合大模型本地运行。
- 服务器兼容 OpenAI 和 Anthropic API，可用 basalt doctor 检查驱动、GPU、cuBLAS 和 Python 依赖，并在启动前做同类检查。
- 提供预构建压缩包和源码构建；源码构建使用 CMake 3.30+、Ninja、GCC 13+（Linux）或 Visual Studio 2022+（Windows）。

- **技术生态**：C++ / NVIDIA Blackwell GPU / CUDA 13 / cuBLAS / CMake / Ninja / OpenAI/Anthropic API
- **上手参考**：从 Releases 解压预构建包，进入目录用 uv sync 建立 Python 环境；或克隆源码后运行 cmake --workflow --preset release 构建。然后运行 bin/basalt doctor 检查环境，再用 basalt serve --config basalt_config.json 启动服务。
- **适合人群**：适合有 NVIDIA Blackwell 显卡、想在本地跑大模型并兼容 OpenAI/Anthropic 格式的开发者或爱好者。建议重点看 docs/platforms.md、模型配置与 basalt doctor 的兼容性说明，以及 MoE 专家放系统内存的实际表现。
- **客观备注**：仅支持 NVIDIA Blackwell 及特定 Arm64 设备，需 R580+ 驱动和 CUDA 13/cuBLAS；预构建 Linux 包要求 glibc 2.38，Ubuntu 22.04 可能无法直接运行。

---

## 每周趋势 #7 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 94,778 · 本周 +3,140 · TypeScript · AGPL-3.0

**定位：** 开源实时全球情报仪表盘，聚合地缘冲突、航运咽喉、市场与国家风险数据，面向需要一屏掌控世界态势的分析者与开发者。

World Monitor 把多源新闻、军事/经济/灾害/网络/气候等信号统一到一个态势感知界面，支持 AI 汇总新闻与跨流相关性判断，并提供 3D 地球与 WebGL 平面双地图引擎。它既有 Web 应用，也有 Tauri 桌面端、终端仪表盘与 CLI，另提供 REST API 与 MCP server；可用 Ollama 做本地 AI，亦可接入 API 密钥。单一代码库生成 world/tech/finance/commodity/happy/energy 等站点变体。

**核心能力与机制：**
- AI 聚合全球与区域新闻并生成简报，支持本地 Ollama 运行且无需 API 密钥
- 3D 地球（globe.gl）与 WebGL 平面（deck.gl）双地图引擎，共享地图层目录
- 提供 Country Instability Index，覆盖 31 个一级国家的实时评分、分段与约 24 小时变动
- 终端仪表盘可在 shell 中查看地图、新闻、市场、冲突、军事航班、网络、气候、预测市场与直播电视，支持鼠标与配色主题

- **技术生态**：TypeScript / React / globe.gl / deck.gl / Tauri 2 / Docker
- **上手参考**：可执行 curl -fsSL https://www.worldmonitor.app/install.sh | bash 自举 Docker 栈（含 dashboard、Redis、AIS relay 与种子数据），随后打开 localhost:3000；也可用 npx worldmonitor 运行终端仪表盘，或 npm install -g worldmonitor / brew install worldmonitor 安装 CLI。API 密钥可选。
- **适合人群**：适合地缘政治、市场与基础设施监控爱好者，以及需要把全球数据接入 AI 代理的开发者；建议重点看文档中的数据源、架构与自托管说明，并核对 MCP/REST API 能力与本地 Ollama 配置。
- **客观备注**：自托管需 Docker 等运行环境并可能消耗资源；部分数据依赖外部服务，本地 Ollama 性能与硬件相关，且需遵守 AGPL-3.0 与官方品牌/站点标识规则。

---

## 每周趋势 #8 · [stablyai/orca](https://github.com/stablyai/orca) · `连续上榜`

⭐ 183,054 · 本周 +20,076 · TypeScript · MIT

**定位：** Orca 是一款开源 agent IDE，能用自有订阅运行 Claude Code、Codex 等机器人，支持桌面、移动端和远程运行。

Orca 把多个 AI 代理放进同一个 agent IDE：可在 Slack、Linear、GitHub 发任务，让代理用你自己的 Claude Code 或 Codex 修复 bug 并生成可审查的 PR；也可在聊天界面或原始 CLI 中运行代理，并在两者间不丢上下文切换。它支持编程代理拆分任务、并行工作树、远程服务器/SSH/云 VM，以及移动端提醒与回复，核心是把代理、终端、浏览器、diff 和 Git 流程放在同一工作区。

**核心能力与机制：**
- 可在 Slack、Linear 或 GitHub 请求代理修复 bug，返回已测试的 PR，并可在 Orca 中审查或介入。
- 可在 Chat UI 或原始 CLI 运行任何代理，并在两者间移动对话而不丢失上下文。
- 可由一个代理拆分大任务、在各自工作区启动工作代理并汇总结果；也可用工作树让多个代理并行且互不干扰。
- 支持远程 Orca Server、SSH 主机或为工作树分配云 VM，代理可在笔记本睡眠时继续运行；移动端可在代理需要时被提醒、回复并继续工作。

- **技术生态**：TypeScript / Claude Code / Codex / GitHub / Linear / Slack
- **上手参考**：README 未给出具体安装命令；可从项目页面下载 Orca，或查看官方文档/移动应用商店安装桌面、移动端版本，并按文档配置自有 Claude Code、Codex 等订阅与运行环境。
- **适合人群**：适合希望用自有 API/订阅驱动多代理、并在 IDE 中审查与协作的开发者。建议重点看 Bots、Orchestration、Run Anywhere、Review 与 Git Integration 文档，以及自有模型/订阅、远程运行和安全边界的相关说明。
- **客观备注**：依赖你自有的 Claude Code、Codex 等订阅或服务，可能产生 API/订阅成本；远程、移动与云 VM 配置较复杂，且具体功能与平台支持以 README 及官方文档为准。

---

## 每周趋势 #9 · [Niko1221/Strata](https://github.com/Niko1221/Strata) · `连续上榜`

⭐ 63,549 · 本周 +7,858 · C++ · MIT

**定位：** 一款免费开源的本地大模型推理引擎，面向个人用户，支持 Windows、Linux、Mac 一键安装，可在消费级显卡上运行 AI 模型。

Strata 是一个免费开源的本地 AI 推理引擎，主张在普通消费级硬件上运行大模型，支持聊天、编程和图像处理，无需账号。它提供桌面应用和终端应用两种形态：桌面端集成聊天、文件与实时预览，终端端通过 strata launch 启动；首次启动会按显卡下载引擎。核心卖点是兼容 Intel、AMD、Nvidia 与 Apple 硬件，并提供多种模型与量化打包（pack），按显存/内存从 6 GiB 显卡或 16 GiB Mac 起步，内存越大越快。README 还列出 ISTA-DASLab、Unsloth、Gyro 等模型提供方与量化格式，但未展开底层加速架构细节。

**核心能力与机制：**
- 支持 Intel、AMD、Nvidia 与 Apple 硬件，面向消费级显卡和内存运行本地大模型。
- 提供桌面端与终端端：桌面端聊天、文件与实时预览在同一窗口；终端端运行 strata launch。
- 首次启动自动下载适配显卡的引擎，并按显存/内存推荐模型打包，从 6 GiB 显卡或 16 GiB Mac 可起步。
- 模型与量化选择丰富，含 ISTA-DASLab、Unsloth、Gyro 等提供方，以及多种 GGUF/量化格式与编码/编程选项。

- **技术生态**：C++ / Windows / Linux / Mac / NVIDIA / AMD / Intel / Apple 硬件 / GGUF / Hugging Face / Docker
- **上手参考**：从 GitHub Releases 下载桌面安装包（Windows/Linux/Mac），安装后选择模型并开始聊天；首次启动会下载适配显卡的引擎。也可终端安装后运行 strata launch。
- **适合人群**：适合希望在个人电脑/显卡上本地运行 AI 模型、避免云账号与网络依赖的开发者和爱好者。进仓库可重点看 docs/INSTALL.md、docs/MODELS.md 与硬件兼容/安装文档，核对自己显存与模型打包的匹配。
- **客观备注**：性能与可用性强依赖显卡/内存型号与模型量化；README 未展开底层加速细节，部分模型/格式兼容需自行核对。

---

## 每周趋势 #10 · [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) · `连续上榜`

⭐ 9,076 · 本周 +3,737 · TypeScript · AGPL-3.0

**定位：** 一款免费开源的桌面 AI 工作站，集成聊天、图像/视频生成与编程代理，无需 Docker、终端或云端即可本地运行。

Locally Uncensored 是一个面向桌面端的本地 AI 套件，把聊天、图像与视频生成以及编程代理整合进同一个应用。用户安装桌面安装包后选择模型即可使用，核心流程无需 Docker、终端或配置文件；本地模式下计算由本机硬件完成，聊天适配 8GB 内存的 PC，图像生成建议 6–8GB VRAM 的显卡，较大视频模型需 12GB 以上。应用同时提供可选的 LU Cloud 托管大模型，用于本地硬件不足的场景。

**核心能力与机制：**
- 一个桌面应用覆盖聊天、图像/视频生成和编程代理，面向不想使用终端或 Docker 的本地 AI 用户。
- 本地模式默认在本机运行模型，无需账号；可选 LU Cloud 通过同一应用的云开关使用托管 GPU。
- 提供 Windows、Linux、macOS Apple Silicon 和 Android 安装包；Windows 安装包经 GitHub Actions 从公开源码构建并支持签名更新。
- 编程代理在展示改动前先显示 diff，并可代理执行任务，适合代码修改与自动化操作场景。

- **技术生态**：TypeScript / Electron 桌面应用 / 本地大模型推理 / 图像/视频生成 / Coding Agent / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载最新版本：Windows 选 setup.exe，Linux 选 AppImage/deb/rpm，macOS Apple Silicon 选 dmg，Android 选 apk；安装后打开应用选择模型即可开始本地使用。
- **适合人群**：适合希望在本机使用聊天、生成图像/视频并辅助编程、又不想搭 Docker/终端环境的开发者与日常用户；可重点看 Releases 安装包与平台兼容性、模型硬件要求，以及本地模式与 LU Cloud 的区别。
- **客观备注**：本地图像/视频生成对显卡与内存要求较高；macOS 与 Android 仍处测试或非应用商店分发阶段，且可选云服务需付费。

---

## 每周趋势 #11 · [thesysdev/openui](https://github.com/thesysdev/openui) · `连续上榜`

⭐ 23,717 · 本周 +3,628 · TypeScript · MIT

**定位：** 面向 AI 应用的 Generative UI 开源框架，用紧凑流式语言让模型生成可交互 UI，并支持多框架与聊天平台。

OpenUI 是一个全栈、框架无关的 Generative UI 框架，核心是 OpenUI Lang：用紧凑、面向流式输出的结构化语言，让模型生成 UI 而不只是文本。开发者先定义组件库，据此生成提示词，再把模型流式返回的 OpenUI Lang 交给 Renderer 逐步解析渲染。React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 均有一线运行时，@openuidev/channels 还能在 Slack、Teams、Discord、Telegram、WhatsApp 渲染原生交互卡片；React 另有组件库与开箱聊天界面。

**核心能力与机制：**
- OpenUI Lang 专为模型流式输出设计，可边到边解析边渲染，UI 随 token 增量逐步出现。
- 从组件库自动生成模型提示词，限定模型可生成的组件范围，降低输出不可控。
- 提供 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 等运行时，跨前端与移动端。
- @openuidev/channels 可在 Slack、Microsoft Teams、Discord、Telegram、WhatsApp 输出原生交互消息卡片。

- **技术生态**：TypeScript / React / Vue / Svelte / Angular / SwiftUI / Jetpack Compose
- **上手参考**：执行 npx @openuidev/cli@latest create --name genui-chat-app，按向导生成带流式渲染、内置 UI 和 OpenUI Lang 支持的示例应用；也可打开 Playground 试用。
- **适合人群**：适合正在做 AI 助手、Copilot 或生成式界面的开发者，尤其希望模型输出结构化 UI 并跨框架复用。建议重点看 OpenUI Lang 规范、组件库与提示词生成，以及各框架 Renderer 的实现和流式解析效果。
- **客观备注**：依赖 LLM 服务与模型输出质量，框架/平台适配与原生卡片能力可能存在差异；README 未说明具体成本、许可证细节或生产成熟度。

---

## 7天新星 #1 · [tiann/iDroid](https://github.com/tiann/iDroid) · `连续上榜`

⭐ 13,043 · 7天新星 · C++ · GPL-3.0

**定位：** 在普通 Android 应用内无需 root、无需刷机、无 CPU 模拟，直接在手机 arm64 上运行未修改的 iOS 系统并进入主屏与应用。

iDroid 把 iOS 系统放进一个普通 Android 应用里运行：Android 与 iPhone 同为 arm64，因此它只替换内核。一个名为 ikernel 的小程序承担 Apple XNU 的角色，通过 seccomp 拦截 iOS 系统调用并用 BSD 调用、Mach IPC、IOKit 等方式回答；每个 iOS 进程以 Linux 进程形式运行在应用沙箱内，共享内核状态。图形方面，支持的 GPU 上把 Metal 经由 reims-vgpu 与 metal2vulkan 转成 Vulkan 并加速渲染，否则回退 CPU 渲染。显示、触控、音量键、扬声器与运动传感器直接暴露给 iOS。

**核心能力与机制：**
- 无需 root 或刷机，Android 系统与数据不受影响；切走后 iOS 继续后台运行，强制停止或卸载应用会干净关闭它。
- iOS 代码直接在手机 CPU 上执行，无指令翻译；初始设置完成后可在一分钟内启动到主屏。
- 支持的 GPU 上通过 Vulkan 运行 Metal，最高可达屏幕刷新率（最高 120 FPS），否则使用 CPU 渲染。
- 可安装未加密的 .ipa（及 .tipa）到主屏；App Store 下载的加密应用无法运行，iDroid Assistant 仅用于 iOS 内下载文件分发，不提供 TrollStore 权限。

- **技术生态**：C++ / Android / iOS / arm64 / Vulkan / Metal
- **上手参考**：从 Releases 下载最新 iDroid-*.apk 并安装打开，按首次向导检查设备、设置并从 Apple 服务器下载固件（iOS 27.2.1，iPhone 14）；也可在设置中开启 Beta builds 获取每次变更的测试构建。
- **适合人群**：适合对跨系统实验、移动端虚拟化与底层内核/图形移植感兴趣的开发者与爱好者；建议重点读 docs/architecture.md、gpu/README.md 与 KNOWN-ISSUES.md，核对设备、GPU、内存与存储兼容性。
- **客观备注**：仍处于工作进展中，存在粗糙边缘与缺失功能；需 arm64/LSE、Linux 4.19+（无指针认证，否则 5.13+ 或补丁内核）、6 GB RAM（8 GB 推荐）与约 50 GB 存储，固件受 Apple 许可约束。

---

## 7天新星 #2 · [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) · `连续上榜`

⭐ 6,656 · 7天新星 · Python · MIT

**定位：** 一行命令检测设备硬件，自动从数百个未审查模型中挑选并安装调优，免费离线私有运行本地 AI。

面向希望本地运行、无需账号且不想被云模型拒答的用户，uai 通过 Python 脚本读取 GPU、内存与空闲磁盘，自动安装 Ollama 并匹配能运行的未审查模型（与原版并列展示评分），再按可用内存把上下文设为 8K 到 64K，最后用 20 个问题测试拒答表现。运行形态是终端 CLI（也可接入编码代理），手机端提供模型文件与 4 步引导。与直接用 Ollama 相比，它省去手动比对模型与量化版本、调整上下文长度的步骤。

**核心能力与机制：**
- 自动读取 GPU、RAM 和空闲磁盘，挑选能运行的最强未审查模型，或检查用户指定模型是否可用。
- 安装 Ollama 与模型后生成 my-ai 环境，上下文长度按可用内存从 8K 调到 64K。
- uai test 用 20 个常见助手常拒答的无害问题测试模型拒答行为。
- 在 RTX 3060 12GB、Windows 11 与 Ollama 0.40.21 上，Qwen3.5-9B-heretic-v2 Q4_K_M 以 32K 上下文测得 38.5 至 41 tokens/s，并答对 20/20 测试题。

- **技术生态**：Python / Ollama / GGUF / CLI / LLM / 本地推理
- **上手参考**：macOS/Linux 执行 curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash；Windows PowerShell 执行 irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex。也可克隆后运行 python3 uai.py（需 Python 3.9+）。
- **适合人群**：适合希望本地部署未审查模型、愿意在终端配置并关注硬件匹配的开发者与隐私优先用户；建议重点看硬件匹配与模型排名逻辑、uai test 测试集，以及 my-ai 的上下文配置实现。
- **客观备注**：README 仅测量 RTX 3060 环境，Mac、Linux 与手机尚未测量；依赖 Ollama 与本地硬件性能，未审查模型可能带来使用与合规风险。

---

## 7天新星 #3 · [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) · `连续上榜`

⭐ 4,587 · 7天新星 · Python · Other

**定位：** 一个免费开源的 Claude 交易课程与工具集，用 7 阶段学习地图、44 条策略和 13 个回测脚本，系统教人设计、测试并安全运行量化交易。

它把量化交易学习拆成 7 个阶段（从基础数学、市场数据到策略、防骗回测、风险仓位与 Claude Code 研究台），并配 30 天计划与检查点。内容包括 44 条改写自公开研究的策略（含思路、规则、失效方式与原论文）、13 个无前视、计真实成本并留出 hold-out 的 Python 回测，以及 Claude 提示词、工作流、Claude Code 设置、MCP、skills、agents 与护栏。页面内置 Ask Claude 按钮，可一键打开 claude.ai 带好提示；Open in Claude Code 按钮可在 Claude Code 中预填任务。另有交互式 3D 数学站点 hft.md 按需链接。

**核心能力与机制：**
- 7 阶段学习地图配 30 天计划与检查点，按学习者身份（初学者、程序员、交易者、Claude 方向、面试准备、加密原生）给出入口。
- 44 条策略覆盖股票、跨资产、商品、货币、期权波动率、加密、微观结构与 HFT，并说明想法、原因、规则、失效方式与原论文。
- 13 个可运行 Python 回测声称无前视、含真实成本并留出 hold-out，可离线运行；另有 12 项回测陷阱、指标与预检清单。
- Claude 部分提供提示词、工作流、Claude Code 设置、MCP 服务器、skills、agents 与护栏；Ask Claude 按钮可带好提示打开 claude.ai。

- **技术生态**：Python / Claude / Claude Code / MCP / GitHub / hft.md / 回测
- **上手参考**：克隆或打开仓库，按学习者身份进入对应入口：新手从 learning-map Stage 0 与 30-day-plan 开始；程序员从 foundations 到 code/README 运行首个回测；Claude 方向从 claude/README 与 getting-started 开始。README 未给出具体安装命令。
- **适合人群**：适合想用 Claude 辅助学习量化交易、需要系统路线和可运行回测的开发者与交易者。进仓库可重点看 learning-map 路线、backtesting/pitfalls 与 metrics，以及 strategies 与 code 的对应关系，并对比回测假设与成本。
- **客观备注**：主要是课程与资源清单，回测不保证实盘收益；涉及 Claude/Claude Code 与外部服务，需自行配置并注意成本、提示与护栏。

---

## 7天新星 #4 · [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) · `连续上榜`

⭐ 3,894 · 7天新星 · Python · MIT

**定位：** 一个把量化交易核心数学（10 层、50 公式、148 已测试 Python 函数）打包成可导入库与 MCP 服务器的仓库，帮助量化研究者与 AI 辅助开发者正确计算与验证策略。

该仓库系统化整理量化交易机器人所需的数学知识，按 10 个层级覆盖概率、统计、线性代数、优化、时间序列、随机过程、衍生品、风险、微观结构与研究等主题；每个公式都配有通俗解释、收益算术拆解、面试问答以及可导入的 Python 函数。代码以 numpy + scipy 为主要依赖，README 称有 152 个函数和 226 个测试，并提供 qtmath-check 命令，用日收益率 CSV 做夏普显著性、Deflated Sharpe、最大回撤、VaR/ES、Kelly 仓位等统计检查。还可作为 MCP 服务器接入 Claude、Cursor 或 Codex，让 AI 调用已测试函数而非心算。

**核心能力与机制：**
- 提供 10 个学习层级和 50 个公式，每个公式含一句话含义、逐步收益算术、面试问答与可导入的 Python 函数。
- 核心示例包括 Kelly 比例、Black-Scholes 调用价、夏普 t 统计、至少一次假阳性概率、参数化 VaR 与期望最大夏普等。
- qtmath-check 可读取单列日收益率 CSV，输出夏普显著性、Probabilistic/Deflated Sharpe、所需数据年限、最大回撤、VaR/ES、Kelly 规模和三种结论。
- 通过 qtmath-mcp 向 Claude、Cursor 或 Codex 暴露约 150 个工具，AI 可调用已测试函数计算期权、Kelly 等结果。

- **技术生态**：Python / numpy / scipy / MCP / pip / 单元测试
- **上手参考**：执行 pip install git+https://github.com/51bodila/quant-trading-math 后导入 qtmath 调用函数；也可安装后使用 qtmath-check 传入单列日收益率 CSV，或按 README 配置 qtmath-mcp 接入 Claude Code、Codex CLI、Claude Desktop 或 Cursor。
- **适合人群**：适合量化面试准备、回测策略校验及希望让 AI 准确计算量化公式的开发者。建议重点看 10 个层级文档、qtmath-check 的完整示例，以及 MCP 工具说明与测试覆盖。
- **客观备注**：qtmath-check 只是统计检查，不能识别前视偏差、遗漏交易成本或市场状态变化；MCP 依赖本地安装与客户端配置，且部分结论可能随数据与试验次数变化。

---

## 7天新星 #5 · [anshpay/simbox](https://github.com/anshpay/simbox) · `连续上榜`

⭐ 3,350 · 7天新星 · Python · MIT

**定位：** 一款 Linux 上的 Apple 生态统一编排与性能层，零 macOS VM 运行 iOS/iPadOS/watchOS/tvOS/visionOS 27.2 模拟器，并提供 Mac-free SwiftUI/XCTest 开发与 macOS KVM 即时唤醒。

simbox 是一个零依赖的 Python CLI，把 x86sim、reims-vgpu 和 xtool 整合到一个工具里：用 x86sim 在 x86_64 Linux 上直接运行未修改的 ARM64 Apple 模拟器，配合硬件 Metal-over-Vulkan；用 QEMU/KVM 与 reims-vgpu/Ambrosia 提供 macOS 26/27 虚拟机，并支持 btrfs CoW 快照、SSH simctl 与端口转发。它还提供精简 Xcode 27.2 Swift SDK、SwiftUI 增量重建、XCTest、LLDB、CocoaPods、React Native/Expo、Flutter 等 Mac-free 开发流程，以及 rootless Darling 的 macOS CLI 用户land。

**核心能力与机制：**
- 在 x86_64 Linux 上零 macOS VM 运行未修改 ARM64 的 iOS/iPadOS/watchOS/tvOS/visionOS 27.2 模拟器，并支持 iPhone 18 Pro、折叠 iPhone Duo、iPad Pro、Watch Ultra 4、Apple TV 4K 与 Vision Pro 等设备。
- 通过 x86sim 提供硬件 Metal-over-Vulkan，并配合 3.1 GiB 9 平台 Xcode 27.2 Swift SDK，声称 1.16s 增量 SwiftUI 重建、8.30s 真实 ARM64 iOS 27.2 XCTest 及 Swift LLDB、CocoaPods、React Native/Expo、Flutter 支持。
- 用 reims-vgpu + QEMU/KVM + Ambrosia 提供 macOS 26/27 虚拟机：macOS 26.7.3 报告 16.2s 冷启动、316ms 中位数即时唤醒、0.00% CPU 待机和 60fps Metal，并有 13 种显示预设、btrfs CoW 快照与 SSH simctl/端口转发。

- **技术生态**：Python CLI / QEMU/KVM / x86sim / reims-vgpu / xtool / Darling
- **上手参考**：README 节选未给出具体安装命令；可按仓库 Quickstart 文档安装并使用 simbox CLI，运行前需 Linux 环境及所需 KVM/硬件虚拟化支持。
- **适合人群**：适合 Linux 上做 Apple 应用开发/测试、希望减少 macOS 依赖的开发者与团队；进仓库可重点看 Quickstart、Architecture、Hardware Support、Full Matrix 及 Benchmarks，核对设备、宿主硬件与许可风险。
- **客观备注**：README 警告 Apple 限制 Xcode/SDK 与 macOS 在非 Apple 硬件使用，违规可能影响开发者项目会员、证书或 App 上线；并依赖 Apple 生态、KVM/硬件与第三方后端。

---

## 7天新星 #6 · [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) · `新上榜`

⭐ 3,316 · 7天新星 · TypeScript · AGPL-3.0

**定位：** 面向动画与虚拟角色爱好者的开源 WebGL2 工作台，用本地面捕实现眨眼、转头和口型同步，并可导出全息卡。

这是一个基于浏览器的 Live2D 动画与面捕工作台，面向二次元角色、桌宠和语音同步场景。核心是自研 WebGL2 2.5D 引擎，支持网格变形与前向运动学；MediaPipe Face Landmarker（ARKit 52）在本地追踪 52 项面部信号，麦克风驱动口型。界面提供角色切换、表情、参数、图层、物理和面捕面板，支持快照、导出造型、分享链接与离线 HTML 全息卡。角色可通过 Nano Banana 3 拆件流程制作，仓库还附带可复用的 Agent Skill。

**核心能力与机制：**
- 自研 WebGL2 2.5D 引擎，不依赖闭源 Cubism SDK，实现 4×4 三次贝塞尔曲面变形、1D 贝塞尔路径变形和 Body→Neck→Head 统一前向运动学。
- Physics3 耦合多段摆锤物理实时驱动刘海、侧发/后发、呆毛、机械猫耳、果冻眼高光、睫毛、百褶裙和飘带等 10 组动作。
- 纯本地隐私面捕：离线打包 MediaPipe Face Landmarker（ARKit 52），加 One-Euro 自适应滤波和麦克风口型；隐私模式默认开启，仅渲染暗色面部捕捉点云。
- 单图层独立预览：点击拆件缩略图可在灯箱中 50%–500% 缩放平移、切换底色并下载单层 PNG。

- **技术生态**：TypeScript / WebGL2 / MediaPipe Face Landmarker / ARKit 52 / Cloudflare Workers / Nano Banana 3
- **上手参考**：克隆或下载仓库后执行 npm install 再运行 npm run dev 启动本地开发服务；首次使用相机或麦克风时按浏览器提示授权。构建离线静态产物可用 npm run build，部署到 Cloudflare Workers 可用 npm run deploy。
- **适合人群**：适合二次元角色、桌宠、面捕动画和 AI 角色生成的开发者或创作者。进仓库可重点看自研 WebGL2 引擎、Physics3 物理、面捕隐私模式，以及角色拆件与 Agent Skill 文档。
- **客观备注**：角色素材与语核酱形象版权归语核科技，部分角色采用 CC BY-NC-ND 4.0，商用需原作者书面授权；云端朗读会发送文本和密钥。

---

## 7天新星 #7 · [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) · `连续上榜`

⭐ 3,258 · 7天新星 · 未知语言 · 未标注 License

**定位：** 用纯代码（SVG）统一表达视觉、语言与音频的生成与表示，浏览器即可渲染动画、文字并解码声音。

Qwen-SVG 提出一种以代码为中心的统一表示：图像用路径与渐变等 SVG 元素绘制，视频用定时变换或 CSS @keyframes 驱动，文本用排版与矢量字形描述，音频用量化余弦系数加噪声编码，再由 JavaScript 解码合成。这些内容可放进同一个 SVG 文件，浏览器直接渲染画面与动画，JS 还原语音、音效与音乐，目标是让跨模态语义更显式、可解释、易编辑。

**核心能力与机制：**
- CodeImage 用路径、基本形状、渐变和不透明度组合对象与材质，便于定位和编辑图像的各个部件。
- CodeVideo 通过定时变换或 CSS @keyframes 让静态场景中的对象移动、旋转、缩放，并用关键帧控制节奏与姿态。
- CodeLanguage 编码文本与字符形状，支持可编辑的多语言排版与用矢量路径绘制的书法/笔画。
- CodeAudio 用量化余弦系数存储声音结构、用低层噪声表示细节，经 JavaScript 解码后可重建语音、音效与音乐。

- **技术生态**：SVG / JavaScript / CSS @keyframes / 向量路径 / 浏览器渲染
- **上手参考**：README 提供示例 SVG 与渲染视频/音频的下载链接；可将示例 SVG 放入浏览器打开查看场景、动画与音频（若自动播放受阻，可点击场景试听）。
- **适合人群**：适合关注多模态生成、可解释表示与代码驱动内容创作的开发者与研究者；建议重点看 CodeImage/CodeVideo/CodeLanguage/CodeAudio 的编码结构、SVG 示例以及音频 JavaScript 解码实现，并对比其编辑性与渲染效果。
- **客观备注**：README 未说明许可、依赖与成熟度；音频依赖 JavaScript 解码与浏览器自动播放策略，实际使用成本与兼容性需自行验证。

---
