# GitHub 每日趋势总榜 · 2026-12-17

> 数据来源：GitHub 每日趋势 12 + 每周趋势 10 + 7天新星 8（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 10,084 · 今日 +620 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供 Figma、Notion、iOS/macOS/Web 应用等可安装插件，帮助开发者扩展 Codex 能力。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需包含 .codex-plugin/plugin.json 清单，可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场位于 .agents/plugins/marketplace.json 并指向 plugins/ 目录，API 密钥登录用户另有 .agents/plugins/api_marketplace.json。示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 开发、Web 部署与支付、Expo/React Native 等场景，属于插件示例与市场配置集合。

**核心能力与机制：**
- plugins/figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则。
- plugins/notion 示例覆盖规划、研究、会议与知识捕获。
- plugins/build-ios-apps 与 build-macos-apps 提供 SwiftUI/AppKit 实现、重构、性能、调试与打包流程。
- plugins/build-web-apps 涉及部署、UI、支付与数据库工作流；plugins/expo 覆盖 Expo/React Native、SDK 升级与 EAS 流程。

- **技术生态**：JavaScript / Codex / Plugin / MCP / Skills / SwiftUI
- **适合人群**：适合使用 Codex 并希望了解插件结构、市场配置与具体开发场景的开发者；建议重点看 plugins/ 下各示例的 manifest、skills/MCP 配置及 README 说明。
- **客观备注**：仓库为示例与市场集合，未标注许可证；实际使用需依赖 Codex 及各插件对应的服务或 MCP 环境。

---

## 每日趋势 #2 · [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) · `连续上榜`

⭐ 2,608 · 今日 +825 · Rust · MIT

**定位：** 用 Rust 编写的原生 Microsoft Teams 客户端，面向 Windows、Linux、macOS 用户，支持工作账号登录，替代网页版 Teams。

Rusty Teams 是一个非官方、用 Rust 编写的原生 Microsoft Teams 桌面客户端，面向已有工作账号的 Teams 用户，旨在提供更本地化的聊天与会议体验。它通过 Teams 网页应用使用的相同 Web API 工作，启动时从本地缓存读取数据，再通过 Teams 实时套接字同步；登录时密码不进入应用，Microsoft 会话保留在登录浏览器配置中。产品形态为桌面应用，支持聊天、频道、消息、日历、代理（MCP）等功能；会议与通话仍不稳定，重要通话建议保留网页版或官方应用。

**核心能力与机制：**
- 支持聊天与频道、置顶顺序、聊天文件夹、隐藏团队、静音与会议聊天分区，以及活动 feed、已读回执、输入状态和在线状态。
- 消息与编辑器支持发送、编辑、删除、表情回复、转发、保存、置顶、@提及、图片文件、链接预览、GIF、贴纸、自适应卡片和 Markdown 快捷输入。
- 提供离线全文搜索和 Ctrl+K 快速切换；本地 MCP 服务器默认关闭，可让代理读取用户允许的聊天并提出回复或反应，由用户发送。
- 日历可连接 Outlook 日历，并可选择合并 Google Calendar 账户；支持来宾组织切换、托盘图标、单实例和自动更新（Windows 自动，Linux 需手动启用）。

- **技术生态**：Rust / GPUI / Microsoft Teams Web API / MCP / WebView2 / Homebrew
- **上手参考**：从 Releases 下载对应平台构建并用工作账号登录；macOS 也可用 Homebrew 安装：brew tap danieldaeschle/rusty-teams https://github.com/danieldaeschle/rusty-teams 然后 brew install --cask danieldaeschle/rusty-teams/rusty-teams。
- **适合人群**：适合希望使用原生桌面客户端、已在公司租户使用 Teams 并关注聊天、日历与 MCP 代理集成的开发者。建议重点看 Roadmap、MCP 设置与会议/通话稳定性说明，并对比官方网页版或应用的功能与可靠性。
- **客观备注**：非官方且依赖 Teams 网页 API，可能随时变化；会议与通话不稳定，重要通话应保留官方应用或网页版；macOS 版本尚未公证，首次启动可能被系统拦截。

---

## 每日趋势 #3 · [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · `连续上榜`

⭐ 108,557 · 今日 +2,118 · TypeScript · Apache-2.0

**定位：** HeyGen 开源 AI 视频编辑器：用 HTML/CSS/JS 写动画，经 CLI 或 Claude Code 等 Agent 渲染确定性 MP4，支持自带素材与改写视频。

HyperFrames 是 HeyGen 推出的开源 AI 视频编辑框架（Apache 2.0），核心是把 HTML、CSS、JavaScript、媒体和可寻找动画转成确定性 MP4。用户可用浏览器 Studio 无代码创作或编辑，也可用桌面 App、hyperframes CLI，或接入 Claude Code、Codex、Cursor 等 Agent 技能；无需 React。典型流程是描述视频或导入素材，生成可逐帧调整的项目，再渲染成视频；修改标题、剪辑速度或字幕时只改对应部分。另有 Claude、ChatGPT、Grok 的 MCP 集成（beta）。

**核心能力与机制：**
- 以 HTML、CSS、JavaScript、媒体和 seekable 动画为输入，渲染为确定性 MP4，便于复现和逐帧修改。
- 提供浏览器 Studio、桌面 App、CLI 及 AI Agent 技能四种使用方式，支持无码创作与 Agent 编程。
- 可描述视频、导入自有素材或改写已有视频，并能针对标题、剪辑速度、字幕等做局部修改。
- 免费计划含 Studio 浏览器/应用及 HyperFrames agent，新网页账号首次获 20,000 额度；Pro 每月 25 美元含更多模型与 25,000 额度。

- **技术生态**：TypeScript / HTML/CSS/JavaScript / FFmpeg / Claude Code / Codex / MCP
- **上手参考**：可尝试浏览器 Studio（免费 HeyGen 账号）或下载 Mac/Windows/Linux 桌面 App；也可使用 `npx skills add heygen-com/hyperframes` 接入 Claude Code、Codex、Cursor 等 Agent，或手动用 hyperframes CLI。
- **适合人群**：适合想用代码/Agent 生成或批量编辑视频、需要可复现渲染的开发者和创作者。建议重点看 HTML 项目结构、渲染/确定性说明、Agent 技能文档，以及自带素材与改写视频的示例。
- **客观备注**：依赖 HeyGen 账号、云端模型/额度及部分 MCP 集成（beta），免费与 Pro 额度、模型和平台支持可能受限；本地渲染可能较耗资源。

---

## 每日趋势 #4 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `新上榜`

⭐ 71,284 · 今日 +753 · HTML · MIT

**定位：** 面向 Claude Code 用户的实践手册，收集 Agents、Commands、Skills 等配置与工作流，帮开发者从 vibe coding 过渡到 agentic engineering。

这是一个聚焦 Claude Code 使用实践的知识仓库，主要用 HTML 页面整理概念、命令、技能、工作流、Hooks、MCP、插件、设置、记忆、会话与上下文管理等内容。README 把功能映射到 `.claude/agents/`、`.claude/commands/`、`.claude/skills/`、`.claude/hooks/`、`.claude/settings.json`、`CLAUDE.md` 等位置，并链接 Anthropic 官方文档，适合按需查阅和复制配置。仓库以“practice makes claude perfect”为号召，强调通过实践掌握 agentic coding 工作流，而非提供一个独立运行的产品。

**核心能力与机制：**
- 以 Agents、Commands、Skills 为核心，分别指向 `.claude/agents/`、`.claude/commands/`、`.claude/skills//SKILL.md` 的实践位置。
- 覆盖 Workflows、Hooks、MCP Servers、Plugins、Settings、Status Line、Memory、Checkpointing、Sessions 等 Claude Code 机制。
- 提供 Ultrareview、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode、Advisor 等热点功能入口与文档链接。
- 包含 Best Practices、Prompt Library、Prompt Engineering 等资源，帮助把提示与工程流程结合起来。

- **技术生态**：Claude Code / HTML / Markdown / Agents / Commands / Skills / Hooks / MCP / Plugins / Anthropic 官方文档
- **上手参考**：克隆或访问仓库，阅读 README 的 How to Use 部分，按 Concepts 与 Hot 表格中的功能链接和本地 `.claude/` 配置路径查阅、复制实践内容；README 节选未给出具体安装命令。
- **适合人群**：适合正在用 Claude Code 做 agentic coding 的开发者和团队，想系统梳理配置、工作流与最佳实践。进仓库可重点看 How to Use、Concepts 映射表、reports 深入报告，以及官方文档对照。
- **客观备注**：主要是文档与配置实践集合，不含可独立运行的应用；内容依赖 Claude Code 版本与官方功能变化，复制配置前需核对兼容性与权限。

---

## 每日趋势 #5 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 349,594 · 今日 +1,313 · Shell · MIT

**定位：** 一套面向真实工程开发的 AI 编码 Agent 技能包，通过小型可组合的提示流程对齐需求、控制实现与文档，减少 Agent 误解与冗余。

这是 Matt Pocock 每日使用的 Agent 技能集合，主打“真实工程”而非 Vibe Coding。与 GSD、BMAD、Spec-Kit 试图接管全流程不同，这些技能更小、易适配、可组合，并兼容多种模型与 Agent 平台。典型使用方式是在 Claude Code、Codex、GitHub Copilot、Gemini CLI 或其他支持 Agent 的编辑器/终端中安装插件或技能文件，再在仓库里运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置；随后可用 /grill-me、/grill-with-docs 等技能先审讯需求，再用领域建模、实现与审查类技能推进开发。README 还提到 /triage 按标签处理工单，以及与文档、领域模型相关的技能，具体清单以仓库为准。

**核心能力与机制：**
- 以小型、可组合、可修改的技能形式工作，面向多模型和多 Agent 平台，强调开发者保持控制。
- /grill-me 与 /grill-with-docs 通过让 Agent 先向开发者提问来对齐需求，降低需求理解偏差。
- 提供 /setup-matt-pocock-skills 初始化，按仓库配置问题追踪器、工单标签和文档保存位置。
- 安装方式覆盖 Claude Code、Codex、GitHub Copilot、Gemini CLI，以及通过 npx skills 安装到其他 Agent。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按 Agent 安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 codex plugin add mattpocock-skills@mattpocock；其他 Agent 可用 npx skills@latest add mattpocock/skills -a。安装后在 Agent 中运行 /setup-matt-pocock-skills 配置。
- **适合人群**：适合经常用 Claude Code、Codex 等 Agent 做真实项目开发、希望减少需求对齐和流程失控的开发者。建议重点看 skills 目录下各 SKILL.md 的触发条件与工作流，并对比 /grill-me、/grill-with-docs 在实际需求澄清中的表现。
- **客观备注**：依赖各 Agent 插件/市场机制与安装命令差异，部分平台需手动配置或更新；技能内容需开发者适配，README 未提供完整功能清单与效果数据。

---

## 每日趋势 #6 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 17,934 · 今日 +2,614 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 启动并用 Docker Compose 拉起 LLM、数据库、沙箱等服务，辅助攻击与报告流程。

Decepticon 是一个自主红队攻击 Agent，核心目标是让 AI 按计划执行渗透测试环节并生成结果，而不是只跑 nmap 写报告。当前 OSS 版是 CLI 工具：安装后用 onboard 配置模型与 API key，再启动核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、沙箱），并进入终端交互；BloodHound CE、Sliver C2、REA/Ghidra 等专业工具按需启动。README 还提到自托管 Web 工作区，能在浏览器里观察 Agent 使用终端、浏览器、Ghidra 和 BloodHound 的过程，并提供 MCP 接入 Claude Code/Codex 及 pip SDK。项目正在迁移到 Rust并开发桌面应用。

**核心能力与机制：**
- 自主红队 Agent：按任务推进渗透测试动作，并结合沙箱执行与 LLM 调用，区别于只运行基础扫描的工具。
- 本地核心栈：Docker Compose 启动 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱，专业组件按需启动。
- 交互 CLI 与多模式：支持 /plan、/mode red、/mode blue、会话恢复与排队等操作，便于组织攻防流程。
- 可接入外部 Agent：通过 MCP server 供 Claude Code/Codex 使用，并提供 pip SDK 构建自定义编排。

- **技术生态**：Python / LangGraph / LangChain / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：先装 Docker 与 Docker Compose v2；macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置 provider、API key 与模型，最后运行 decepticon 启动服务并进入 CLI。Windows 可用 install.ps1。
- **适合人群**：适合红队、渗透测试与 AI Agent 研究者关注，适合想自托管试验自主攻击流程的团队。进仓库可重点看 docs/getting-started.md、setup-guide.md、CLI 参考与 MCP/SDK 集成文档，并核对授权与沙箱隔离。
- **客观备注**：依赖商业 LLM API 与本地 Docker 资源，需合法授权目标；README 称正在迁移到 Rust并开发桌面应用，当前 OSS 版以 CLI/自托管服务为主。

---

## 每日趋势 #7 · [Zaneris/passenger](https://github.com/Zaneris/passenger) · `新上榜`

⭐ 1,890 · 今日 +523 · C# · MIT

**定位：** 一款免费开源的 C#/.NET IDE，内置调试、性能分析、Hot Reload、数据库工具与 MCP 服务器，面向开发者与 AI 编码代理。

Passenger 是基于 Avalonia 与 .NET 11 构建的跨平台 C#/.NET IDE，支持 Windows、macOS 和 Linux。它把调试、CPU/内存性能分析、Hot Reload、XAML 设计预览、数据库浏览查询、测试与覆盖率等功能集成在同一套 IDE 中，并提供 MCP 服务器，让 Claude Code、Codex、GitHub Copilot 等编码代理能构建、测试、调试和性能分析项目。其调试器可记录运行过程并支持从任意断点回溯调用与值，性能分析提供调用树、火焰图和堆快照比较；数据库工具覆盖 SQLite、PostgreSQL、SQL Server、MySQL、MongoDB、Redis、DynamoDB 等。IDE 无账号、无许可证密钥、无遥测，MIT 许可。

**核心能力与机制：**
- 调试器记录程序运行过程，可从任意停止点（包括未处理异常）回溯导致该停止的调用链并查看值，以及查看哪些代码不会执行。
- 内置 CPU 与内存性能分析，提供调用树、火焰图和堆快照比较，帮助定位时间与内存消耗。
- DB Deck 可浏览并查询 SQLite、PostgreSQL、SQL Server、MySQL、MongoDB、Redis、DynamoDB 等数据库，基于实时模式补全并在一个事务中编辑。
- 支持 Avalonia、WPF、.NET MAUI 的 XAML 输入预览、运行时可视树、WinUI 以及 XAML Hot Reload，并提供 Windows Forms 设计器。

- **技术生态**：C# / .NET 11 / C# 15 / Avalonia / Roslyn / MCP
- **上手参考**：README 提到可从项目网站下载并安装，支持 Windows、macOS 和 Linux；具体安装命令在节选中未给出。
- **适合人群**：适合使用 C#/.NET、需要免费一体化调试与性能分析，或希望让 AI 编码代理操作 IDE 的开发者。建议重点看其调试回溯、Hot Reload、性能分析、DB Deck 与 MCP 服务器的文档及示例，并关注 .NET 11/C# 15 支持与跨平台适配。
- **客观备注**：依赖 .NET 11 运行时与特定平台/工具链支持；MCP 代理能力可能涉及外部 AI 服务或授权配置，且部分功能可能随版本与平台逐步完善。

---

## 每日趋势 #8 · [horizon-rust/horizon](https://github.com/horizon-rust/horizon) · `连续上榜`

⭐ 14,813 · 今日 +1,040 · Rust · Other

**定位：** 用 Rust 从零重写的 Minecraft 26.3 客户端与服务器，可打开原存档和接入现有服务器，面向想体验更高性能 Java 版的玩家。

Horizon 是 Minecraft 26.3 的全新 Rust 实现，主打“从零重写”：保留生存、创造、硬核等玩法、生物、村民与红stone，并能读取原有存档、连接 vanilla 或 Horizon 服务器、LAN 好友邀请码。运行形态是桌面客户端，也可自建专用服务器；它不附带 Minecraft 文件，需用户自备 Java 版 26.3 并启动一次，由 Horizon 构建所需游戏内容。官方还提供社区 SMP。

**核心能力与机制：**
- 从零用 Rust 重写 Minecraft 26.3，支持原存档打开，并可连接 vanilla 与 Horizon 服务器或 LAN。
- 提供 Horizon 自有模组系统、shader packs、调色板与动态光等超越原版的特性。
- 专用服务器主打高性能、低内存和近乎即时的启动，并公开服务器基准测试。
- 在 Ryzen 7 9800X3D + RTX 5080 上，搭配 Sodium、Lithium、FerriteCore 与 ImmediatelyFast 进行对比基准。

- **技术生态**：Rust / Minecraft Java Edition 26.3 / 游戏引擎/方块世界 / Linux / Windows / macOS / 模组与 shader 支持 / 专用服务器
- **上手参考**：从 playhorizon.dev 或官方 Releases 获取 Horizon；需自备 Minecraft: Java Edition 26.3 并启动一次。支持 Windows x64/ARM64、macOS 12+、Linux x86-64；也可加入官方 SMP 或自建服务器。
- **适合人群**：适合 Minecraft Java 版玩家、模组/服务器运营者与 Rust 游戏引擎关注者。建议重点看性能基准、服务器托管与模组文档，并核对自身硬件、系统与 Minecraft 版本兼容性。
- **客观备注**：需自备 Minecraft Java 版并遵守 EULA；非 Mojang 官方产品，许可为 LGPL-3.0+，依赖及平台适配需自行确认。

---

## 每日趋势 #9 · [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) · `新上榜`

⭐ 10,891 · 今日 +173 · Python · MIT

**定位：** 一个面向学习者的 arXiv 论文研究助手课程，通过 Docker、FastAPI、PostgreSQL、OpenSearch、LangGraph 等逐步构建可生产级 RAG 系统。

该课程带你从零搭建一个自动抓取、解析 arXiv 论文并回答研究问题的系统。按周推进：先用 Docker、FastAPI、PostgreSQL、OpenSearch、Airflow 搭基础设施，再做 arXiv 数据管道、BM25 关键词检索、分块与混合检索，最后接入本地 LLM、流式响应、Gradio 界面、Langfuse 追踪、Redis 缓存，并用 LangGraph 实现 Agentic RAG，通过 Telegram 提供移动端访问。强调先打牢搜索基础，再叠加向量与语义能力，而不是一上来只做向量搜索。

**核心能力与机制：**
- 按 7 周递进：先建 Docker/FastAPI/PostgreSQL/OpenSearch/Airflow 基础设施，再实现 arXiv 论文抓取解析与数据管道。
- 先做生产 BM25 关键词检索及过滤与相关性评分，再结合分块与语义向量做混合检索。
- Week 7 用 LangGraph 实现 Agentic RAG，包含查询改写、文档相关性评分、自适应检索、域外护栏与推理步骤追踪，并提供 Telegram Bot 移动端访问。
- Week 6 加入 Langfuse 追踪与 Redis 缓存，用于监控和性能优化；Week 5 提供本地 LLM、流式响应与 Gradio 界面。

- **技术生态**：Python 3.12+ / Docker / Docker Compose / FastAPI / PostgreSQL / OpenSearch / Airflow
- **上手参考**：克隆仓库后复制 .env.example 为 .env 并配置 Jina embeddings 与 Langfuse 等密钥（默认配置可开箱即用），用 uv sync 安装依赖，再执行 docker compose up --build -d 启动服务，最后用 curl http://localhost:8000/api/v1/health 验证。需 Docker Desktop、Python 3.12+、UV、8GB+ RAM 和 20GB+ 磁盘空间。
- **适合人群**：适合想系统理解生产级 RAG、检索基础与 Agentic RAG 的开发者。建议重点看周次代码发布、架构与 LangGraph 工作流说明，以及混合检索、监控缓存和 Telegram 集成的实现与对比。
- **客观备注**：依赖外部 API（如 Jina 嵌入、Langfuse）可能产生成本或需配置密钥；本地 LLM 与多服务栈对硬件和部署有要求，课程为学习导向，生产使用需自行评估。

---

## 每日趋势 #10 · [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) · `新上榜`

⭐ 3,362 · 今日 +6 · Python · Apache-2.0

**定位：** vLLM 的 Ascend NPU 硬件插件，让主流开源 LLM、MoE、Embedding 与多模态模型能在华为 Ascend 芯片上无缝运行。

vllm-ascend 是 vLLM 社区维护的硬件插件，用于在华为 Ascend NPU 上运行 vLLM。它遵循“硬件可插拔”思路，把 Ascend 后端与 vLLM 核心解耦，成为 vLLM 社区支持 Ascend 后端的推荐方式。用户可按官方指南安装并启动，常见开源模型可在 Ascend 上推理；项目提供支持矩阵，覆盖模型与功能。

**核心能力与机制：**
- 作为 vLLM 硬件插件集成 Ascend NPU，通过硬件可插拔接口解耦 Ascend 与 vLLM 核心。
- 支持 Transformer 类模型、MoE、Embedding 及多模态 LLM 在 Ascend NPU 上运行。
- 提供支持矩阵，用于查阅模型与功能兼容情况，并配套官方文档与版本发布。

- **技术生态**：Python / vLLM / Huawei Ascend NPU / LLM 推理 / Apache-2.0
- **上手参考**：按 README 链接的官方指南安装 vLLM Ascend Plugin 并在 Ascend 环境上启动 vLLM；具体命令与版本要求以官方文档为准。
- **适合人群**：适合使用 Ascend NPU 做 LLM 推理/部署的开发者与团队；建议重点看 Support Matrix、官方安装指南及版本发布说明，确认模型与功能兼容性。
- **客观备注**：主要依赖 Ascend NPU 硬件与 vLLM/Ascend 版本匹配；具体模型、功能与部署支持需以支持矩阵和官方文档核实。

---

## 每日趋势 #11 · [aquasecurity/trivy](https://github.com/aquasecurity/trivy) · `新上榜`

⭐ 40,483 · 今日 +48 · Go · Apache-2.0

**定位：** Trivy 是 Aqua Security 开发的通用安全扫描器，能扫描容器镜像、文件系统、Git 仓库、Kubernetes 等，找出 CVE、配置问题、密钥和 SBOM。

Trivy 采用“扫描器+目标”架构：用户指定扫描目标（容器镜像、文件系统、远程 Git 仓库、虚拟机镜像、Kubernetes），再由多个扫描器检查 OS 包与依赖的已知漏洞、IaC 配置问题、敏感信息/密钥及软件许可，并生成 SBOM。它支持多种编程语言、操作系统和平台，提供 CLI 并集成到 GitHub Actions、Kubernetes operator、VS Code 插件等平台，适合在 CI/CD 和日常开发中做安全与合规检查。

**核心能力与机制：**
- 可扫描容器镜像、文件系统、远程 Git 仓库、虚拟机镜像和 Kubernetes 等多种目标。
- 可检测 OS 包与软件依赖的已知漏洞（CVE）、IaC 问题与配置错误、敏感信息和软件许可。
- 支持生成 SBOM，并可通过 --scanners 选择漏洞、密钥、配置等扫描类型。
- 提供 CLI、Docker 镜像及二进制等安装方式，并接入 GitHub Actions、Kubernetes operator、VS Code 插件等生态。

- **技术生态**：Go / CLI / Docker / SBOM / CVE 漏洞扫描 / IaC 配置扫描
- **上手参考**：可通过 brew install trivy 安装，或运行 docker run aquasec/trivy；也可从发布页下载二进制。常用命令如 trivy image python:3.4-alpine 扫描镜像，trivy fs --scanners vuln,secret,misconfig myproject/ 扫描项目目录。
- **适合人群**：适合容器、Kubernetes、CI/CD 和 DevSecOps 团队，用于在构建与部署前发现漏洞、配置问题和密钥。建议重点看官方扫描覆盖范围、安装与集成文档，以及结合实际项目试验不同扫描器和报告输出。
- **客观备注**：主要依赖漏洞、配置与密钥数据源及社区/商业服务，扫描范围与结果准确性受数据覆盖影响；CI 中可能增加耗时，并需注意密钥扫描的误报与合规要求。

---

## 每日趋势 #12 · [gofiber/fiber](https://github.com/gofiber/fiber) · `新上榜`

⭐ 40,680 · 今日 +33 · Go · MIT

**定位：** 基于 Fasthttp 的 Go Web 框架，借鉴 Express 路由与中间件模型，面向需要高性能、低内存占用的 HTTP 服务与微服务开发者。

Fiber 是一个用 Go 编写的 Web 框架，底层使用 Fasthttp 这一高性能 HTTP 引擎，API 风格模仿 Node.js 的 Express，便于有 Express 经验的开发者快速上手。它提供路由、静态文件服务、中间件与 Next 机制，并集成或支持模板引擎、WebSocket、Socket.io、Server-Sent Events、限流等常见能力。README 强调极致性能、低内存占用以及“零内存分配”优化；但需注意，fiber.Ctx 返回的值默认可复用，处理器内应只在本次请求中使用，不要长期持有引用。项目以 Go 1.26+ 为运行要求，通过 go get 安装并用 app.Listen 启动服务。

**核心能力与机制：**
- 基于 Fasthttp 构建，定位为 Go 中最快的 HTTP 引擎之一，面向高性能与低内存占用。
- API 模仿 Express，提供路由、中间件、Next 支持，降低 Express 开发者迁移成本。
- 支持静态文件、模板引擎、WebSocket、Socket.io、Server-Sent Events 与限流等常见 Web 能力。
- README 提到零内存分配优化，但明确 fiber.Ctx 值默认可复用，处理器不得长期持有上下文引用。

- **技术生态**：Go / Fasthttp / HTTP 框架 / 中间件 / WebSocket / 模板引擎
- **上手参考**：要求 Go 1.26 或更高；执行 go mod init github.com/your/repo 初始化模块，再运行 go get -u github.com/gofiber/fiber/v3 安装。按示例创建 app := fiber.New()、定义 app.Get("/", ...) 并调用 app.Listen(":3000") 启动服务。
- **适合人群**：适合正在用 Go 构建高性能 HTTP API、微服务或想从 Express 迁移的开发者。建议重点看 Fasthttp 依赖与路由/中间件模型、零内存分配的上下文复用规则，以及 v3 迁移指南和基准测试。
- **客观备注**：依赖 Fasthttp 与 Go 1.26+，零内存分配设计要求开发者严格遵守上下文使用规则，否则可能引发请求间数据复用问题；README 未覆盖全部生产部署与安全细节。

---

## 每周趋势 #1 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 41,763 · 本周 +6,499 · JavaScript · Other

**定位：** 面向编码 Agent 的本地插件，把工具输出存入 SQLite 索引并按需检索，减少上下文占用。

它在本地沙箱中运行 Agent 的文件读取、命令执行和网页抓取，完整输出写入机器上的 SQLite 索引（每项目一个 context.db），再只把 Agent 请求的相关片段交给上下文。支持 Code Mode：Agent 写短脚本处理数据，仅脚本打印内容进入上下文。适配 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent，免费、零遥测，安装后可离线使用。

**核心能力与机制：**
- 工具输出先落本地 SQLite 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，仅脚本打印内容进入上下文。
- 在 36 条 10KB 以上原始输出的测试中，中等回复较原始输出小 99.4%。
- 支持 11 款编码 Agent，含 Claude Code、Codex、Gemini CLI、Copilot CLI 等。

- **技术生态**：JavaScript/TypeScript / Node.js 24.15.0+ / SQLite FTS5 / 本地沙箱 / Claude Code / Codex / Gemini CLI 等 Agent 插件
- **上手参考**：需 Node 24.15.0 或更高；Windows 另需 Git for Windows（Git Bash）。按所用 Agent 复制 README 对应安装命令，安装为 npm 包与 `context-mode` 命令。
- **适合人群**：适合使用 Claude Code、Codex 等编码 Agent、希望降低上下文消耗的开发者。可重点看安装与兼容 Agent 文档、Code Mode 工作原理，以及 36 条基准测试的原始数据与方法。
- **客观备注**：依赖 Node 24.15+ 及部分 Agent 的插件/钩子机制；Windows 需 Git for Windows。另有独立付费的 Context Mode Gateway 服务，与本免费本地插件不同。

---

## 每周趋势 #3 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 18,574 · 本周 +12,710 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，统一搜索、阅读播放、订阅与离线下载。

HentaiPark 是一个成人内容聚合客户端，连接多个第三方站点，按二次元、三次元和媒体类型筛选并跨站搜索，也能粘贴链接或番号直达作品。它提供漫画滚动/翻页/双页阅读、视频选集与倍速续播、小说书签标注与朗读，以及收藏分组、追更订阅和离线下载；下载漫画、视频、音声、小说、帖子附件与游戏资源，支持 CBZ 导入导出和完成图集导出 PDF。目前唯一推荐日常使用的是 Android 手机版，平板与其他端多为原型或受限状态；各端无自动同步。

**核心能力与机制：**
- 跨站检索：可按二次元、三次元和媒体类型筛选，搜索作品、标签、链接与番号，并粘贴链接或番号直达作品。
- 阅读与播放：支持漫画滚动、翻页与双页阅读，视频选集、倍速和续播，小说书签、标注与朗读。
- 收藏与追更：可分组整理收藏、保留阅读进度、查看新章节，并订阅作者、频道与关键词。
- 离线与资料：下载漫画、视频、音声、小说、帖子附件和游戏资源，支持 CBZ 导入导出、完成图集导出 PDF，以及图片反搜。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载 Android 7.0+ 手机版 APK（多数设备选 arm64-v8a）并安装；也可试用 iOS 15+ IPA、Windows 安装程序/便携 ZIP，或自行部署 Web。安装后在“发现”分类浏览或搜索，打开作品阅读/播放，收藏并按需下载。
- **适合人群**：适合需要在一个客户端聚合多个成人站点、进行跨站搜索、阅读播放和离线下载的成年用户。建议重点看 docs/SITES.md 的站点与能力清单、docs/PLATFORMS.md 的平台限制，并自行评估第三方插件安全性。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异；需遵守当地法律及站点规则。部分站点需登录/代理，备份可能含凭据，应加密保管；Web 备份默认含模型连接设置，导出 API 密钥需明确勾选并加密。

---

## 每周趋势 #4 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 25,302 · 本周 +5,035 · Python · Apache-2.0

**定位：** 面向聊天平台的开源 AI 机器人框架，把 Agent、工作流、知识库和插件接入 Discord、Telegram、飞书、微信等频道，让 AI 在对话里干活。

LangBot 是一个可自托管的开源 AI 机器人平台，核心是把聊天平台适配、Agent/工作流编排、知识库问答和插件市场组合在同一套系统中：用户在 Slack、Discord、Telegram、微信、飞书、钉钉等频道里对话，Bot 调用模型或已有 Dify/n8n/Langflow 流程处理请求，支持定时与事件触发的自动化。运行形态包括云端、桌面应用（macOS/Windows，beta）、一键安装脚本、Docker Compose 及 Kubernetes 等部署方式；Python 实现，Apache-2.0 许可。

**核心能力与机制：**
- 可接入 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉等聊天平台，社区群问答与客服场景可直接使用
- 支持 Workflow、Agent、Knowledge 与 Plugins，知识库可放入产品指南、FAQ 和价格信息供机器人回答
- 可连接 ChatGPT、DeepSeek、Claude、Gemini、Ollama、Dify、n8n、Langflow、Coze 等模型或流程服务
- 提供 Cloud、桌面应用、一键安装、Docker Compose、Kubernetes 等多种部署与启动方式

- **技术生态**：Python / Agent / Workflow / 知识库 / 插件市场 / Docker / LLM 集成
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器；也可下载 macOS/Windows 桌面应用（beta）。自托管可执行 curl -fsSL https://langbot.app/install.sh | bash（macOS/Linux）或 PowerShell install.ps1，随后打开 http://localhost:5300；也可用 Docker Compose 启动。
- **适合人群**：适合希望在聊天群或客服场景部署 AI 助手、并能自托管或接入现有 Dify/n8n 流程的开发者与团队运营者；建议重点看平台适配器、工作流/Agent 编排、知识库与插件文档，以及不同部署方式的对比。
- **客观备注**：桌面应用仅在计算机开启时运行，需 24/7 服务应用云端或服务器部署；自托管需维护服务与模型/平台密钥，具体功能与适配以文档和版本为准。

---

## 每周趋势 #5 · [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) · `新上榜`

⭐ 3,688 · 本周 +1,071 · TypeScript · MIT

**定位：** MiniMax 的开源 agentic coding harness，提供终端 TUI、headless CLI 与 SDK，面向开发者以更低 token 成本完成编码任务。

MiniMax Code（mcode，v0.8.5）是一个开源 agentic coding harness 与本地运行时，集成交互式终端 TUI、CI 用 headless CLI（mcode exec / exec review）、TypeScript 与 Python SDK、ACP 编辑器服务器，以及多工作线协调器 Bunny。它可配 MiniMax Token Plan 或自带 API key（OpenAI、Anthropic、Gemini 协议）使用。核心机制包括默认开启的 QuickJS WebAssembly 工具编排（run_code），用沙箱脚本批量并行调用 read、grep、glob、web_fetch 并本地筛选输出，减少逐工具调用往返；另有缓存友好的自动上下文压缩、重试与流恢复，以及 OS 沙箱与 MCP 支持。README 称其在相同质量门槛下比 Claude Code 少用约 57% token。

**核心能力与机制：**
- 默认开启 QuickJS WebAssembly 沙箱工具编排：用 run_code 批量并行执行 read、grep、glob、web_fetch，过滤大输出并返回紧凑结构化结果，减少模型上下文往返。
- 缓存友好的自动压缩与会话状态管理：按 token 预算压缩长轨迹，保留可复制命令与已排除死路，并用 /context、/compact、/fork、/rewind 检查与调整历史。
- 多表面运行与协作：提供终端 TUI、headless CI 执行、TypeScript/Python SDK 与 ACP 服务器；Bunny 预览版用 SQLite 工作状态、分段压缩、并行 Spaces 与委派 Assignments 做多工作线协调。
- 开放模型与工具扩展：支持 MiniMax Token Plan 或 OpenAI/Anthropic/Gemini 四协议 BYOK，含远程 MCP OAuth、tool_search、Plugin V1、Hooks、headless Chrome run_script 与 OS 沙箱。

- **技术生态**：TypeScript / Python / QuickJS WebAssembly / SQLite / MCP / ACP
- **上手参考**：README 提到可下载 MCode 或安装 CLI，并使用 MiniMax 账号/Token Plan 或自带 API key 运行；具体安装命令在截断内容中未给出，需参考仓库安装文档。
- **适合人群**：适合关注终端编码代理、CI 自动化与低 token 成本的开发者；建议重点看运行时架构、PTC/上下文工程文档，以及与其他编码 harness 的 token 成本与任务表现对比。
- **客观备注**：依赖 MiniMax 账号/Token Plan 或第三方 API 服务，可能产生 API 费用；部分能力如 Bunny 仍为预览版，且需自行评估沙箱与 MCP 安全配置。

---

## 每周趋势 #6 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 21,213 · 本周 +6,972 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac 和 PC 也能运行大模型。

Magnitude 是一个开源本地推理引擎，面向已有硬件的开发者和个人用户，解决显存不够装下大模型的问题。它把稀疏 MoE 模型拆成多个专家分层：GPU 存共享层和常用专家，系统 RAM 存下一层，NVMe SSD 存其余部分，并预测预取下一 token 需要的专家。它还会在下载模型时自动编译优化内核、匹配推测解码草稿，并自动配置硬件，无需手动调参。提供桌面应用、无头 CLI 和 Docker 安装，可一键接入 Pi、OpenCode、Codex、Claude Code 等 agent。

**核心能力与机制：**
- 把模型分层放进 GPU、RAM 和 SSD，流式加载专家，让显存小于模型整体的机器也能运行。
- 按实际芯片自动编译和优化内核，并为每个模型匹配最佳推测解码草稿，减少手动调参。
- 面向并发 agent 设计，灵活使用 KV 内存和共享前缀缓存，支持多 agent 同时使用。
- 支持 Hugging Face GGUF 模型，覆盖主流开放权重家族，包括可从 RAM/SSD 流式加载的稀疏 MoE。

- **技术生态**：Rust / GGUF / Hugging Face / Apple Silicon / NVIDIA/AMD/Intel GPU / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；也可用 curl -fsSL https://magnitude.dev/install.sh | sh（macOS/Linux）或 PowerShell 的 irm https://magnitude.dev/install.ps1 | iex 安装 CLI，Docker 安装见文档。
- **适合人群**：适合想在普通 Mac/PC 本地运行开放大模型、并给现有 agent 接入本地推理的开发者。进仓库可重点看模型分层与专家预取的架构说明，以及不同硬件上的基准测试和支持的 GGUF 模型家族。
- **客观备注**：依赖本地 GPU/RAM/SSD 性能，VRAM 至少需容纳模型激活专家；磁盘读写和模型下载可能影响速度，且需支持目标模型家族。

---

## 每周趋势 #7 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 95,222 · 本周 +3,507 · TypeScript · AGPL-3.0

**定位：** 一款开源实时全球情报仪表盘，用 AI 聚合新闻与地缘、航运、市场、网络等数据，面向需要单一态势感知界面的用户。

World Monitor 把来自多个有来源标注的新闻与 OSINT 源、冲突、海运航线、航空、市场、网络与气候等层叠成一张实时地图，提供统一态势感知界面。它有 Web 免费版、Tauri 桌面版、终端仪表盘（npx worldmonitor）与 CLI，并提供 MCP 服务器与 REST API；自托管可用 Docker 运行，可用 Ollama 或自建 OpenAI 兼容端点做本地 AI。免费版与 Pro 版在数据层、AI 功能与 MCP 调用额度上有差异，核心地图不因付费而隐藏。

**核心能力与机制：**
- 聚合多源新闻与 OSINT 数据，并叠加冲突、海运、航空、市场、网络与气候等实时层，形成单一地图界面。
- 提供 Web、Tauri 桌面、终端仪表盘与 CLI 多种使用形态，并内置 MCP 服务器与 REST API 接入。
- 自托管可用 Docker 部署，支持本地 Ollama 或自建 OpenAI 兼容端点使用 AI；免费版含缓存摘要与浏览器端 Transformers.js。
- Pro 版提供 AI 分析师、场景引擎、路线探索与自定义小组件构建等功能，并支持 Slack、Teams、Discord、Telegram、Notion、邮件、Web Push 与 Webhook 通知。

- **技术生态**：TypeScript / Docker / MCP / REST API / Ollama / Transformers.js
- **上手参考**：可直接打开 worldmonitor.app 免费使用；终端仪表盘执行 npx worldmonitor；CLI 可用 npm install -g worldmonitor 或 brew install worldmonitor；自托管按 README 的 Docker 方式部署并配置你自己的数据与 LLM 密钥。
- **适合人群**：适合地缘政治、航运、市场与网络态势监控用户、研究人员及需要自托管数据与 AI 层的团队。建议重点看 Docker 自托管文档、MCP/REST API 额度与免费/Pro 功能差异，并对比免费版与自托管在数据刷新与 AI 能力上的实际表现。
- **客观备注**：免费版与 Pro 版在数据层、AI 功能与 MCP 调用额度上有明确限制；自托管需自行提供数据与 LLM 密钥并维护基础设施，AGPL-3.0 也需遵守相关条款。

---

## 每周趋势 #8 · [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) · `连续上榜`

⭐ 9,628 · 本周 +3,813 · TypeScript · AGPL-3.0

**定位：** 一款免费开源的桌面本地 AI 工作站，集成聊天、图像/视频生成与编码代理，无需 Docker、终端或云端。

Locally Uncensored 是一个桌面应用，把本地 AI 能力集中到一个界面：对话聊天、图像与视频生成，以及可执行任务的编码代理。用户安装后选择模型即可使用，聊天在大多数 8GB 内存的 PC 上可运行，图像生成建议 6–8GB VRAM 显卡，更大视频模型需 12GB 以上。提供 Windows、macOS（Apple Silicon，Beta）、Linux 与 Android 安装包；本地模式免费，另有可选 LU Cloud 托管大模型服务。

**核心能力与机制：**
- 集成聊天、图像/视频生成与编码代理于单一桌面应用，支持本地运行，无需 Docker、终端或配置文件。
- 编码代理会先展示代码差异，再在 Agent 模式下执行任务，便于审查代理改动。
- 提供 Windows、Linux、macOS Apple Silicon 与 Android 安装包；本地模式免费，LU Cloud 为可选付费托管。

- **技术生态**：TypeScript / 桌面应用 / 本地大模型 / 图像生成 / 视频生成 / 编码代理
- **上手参考**：从 GitHub Releases 下载最新版本：Windows 用 setup.exe，Linux 用 AppImage/deb/rpm，macOS Apple Silicon 用 dmg，Android 用 apk；安装后选择模型并开始使用。README 未给出具体命令行步骤。
- **适合人群**：适合希望在本机运行聊天、生成图像/视频并辅助编码、又不想用终端或 Docker 的用户。可重点看 Releases 与平台兼容性、模型硬件要求，以及本地模式与 LU Cloud 的区别。
- **客观备注**：图像/视频生成依赖较强显卡（VRAM 6–12GB+），macOS 与 Android 功能或更新仍不完全成熟；本地模式免费，云端大模型需付费。

---

## 每周趋势 #9 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `连续上榜`

⭐ 7,719 · 本周 +2,714 · C++ · MIT

**定位：** 面向 NVIDIA Blackwell GPU 的本地大模型推理引擎，支持 MoE 专家放入系统 RAM，并兼容 OpenAI 与 Anthropic API。

Basalt 是面向 NVIDIA Blackwell 显卡（sm_120，另支持 DGX Spark/RTX Spark 的 sm_121）的本地 LLM 推理引擎，Linux x86-64 与 Windows x64 均可运行。它把能放进 VRAM 的模型权重加载到 GPU，无法放下的 MoE 专家可放到系统 RAM，必要时再用多张 GPU；服务端同时提供 OpenAI 和 Anthropic 兼容接口，便于接入现有客户端。README 列出的示例模型包括 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen3.8-27B、Qwen4-35B-A3B 等。

**核心能力与机制：**
- 面向 Blackwell GPU 的本地推理，支持模型部分放入 VRAM、MoE 专家放入系统 RAM，并可选使用更多 GPU。
- 服务端兼容 OpenAI 和 Anthropic API，可用 /v1/chat/completions 等既有客户端访问。
- 提供 basalt doctor 检查驱动、GPU、cuBLAS、Python 包等环境并给出修复提示，serve 启动前也会做同类检查。
- 支持 Linux x86-64 与 Windows x64，以及 DGX Spark/RTX Spark 的 Arm64 集成 Blackwell 环境。

- **技术生态**：C++ / NVIDIA Blackwell GPU / CUDA 13 / cuBLAS / CMake / Ninja / Python / uv
- **上手参考**：从 Releases 解压预构建包，进入目录用 uv sync 建立 Python 环境；或克隆源码后运行 cmake --workflow --preset release 构建。然后用 basalt doctor 检查环境，再配置 basalt_config.json 并执行 bin/basalt serve --config basalt_config.json 启动服务。
- **适合人群**：适合使用 NVIDIA Blackwell 本地 GPU 运行大模型、尤其是 MoE 模型并希望兼容 OpenAI/Anthropic 客户端的开发者。建议重点看平台与构建文档、模型量化包说明，以及 doctor 与 serve 的启动检查流程。
- **客观备注**：要求 NVIDIA Blackwell GPU、R580+ 驱动及 CUDA 13/cuBLAS，预构建 Linux 包还需较新 glibc/libstdc++；模型与系统 RAM 需求较高。

---

## 每周趋势 #10 · [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) · `新上榜`

⭐ 23,965 · 本周 +1,082 · Python · MIT

**定位：** 数字生命卡兹克开源的 AI Skills 合集，面向 Claude Code、Codex 等 40+ 支持 Agent Skills 标准的 Agent，提供多模型协作、目标定义、磁盘清理、资讯查询等实用技能。

这是一个把作者日常用到的 AI 技能打包成可加载结构化指令集的仓库，遵循 Agent Skills 开放标准，装进 Claude Code、Codex、Cursor 等 40+ 兼容 Agent 后即可调用。内容涵盖 agent-cast 多模型协作、leader 把模糊想法定义成可长程执行的目标、storage-analyzer 扫描整机磁盘并给出三色清理决策、aihot 查询 AI HOT 资讯、neat-freak 对齐项目文档与审计规则、hv-analysis 生成研究报告、khazix-writer 模仿特定口吻写作。安装时需把整个 Skill 文件夹（含脚本与资料）放入 Agent 的 skills 目录，扫盘、联网、生成文件等能力依赖 Agent 的读写与上网权限，纯网页聊天框不可用。

**核心能力与机制：**
- agent-cast 让主助手随时调用本机其他 AI 工具独立出方案、审改动或在独立目录干活，默认零外部依赖，仅需 Python 3.9+，内置 15 个工具的自动识别
- leader 只解决目标定义，把模糊需求变成目标任务书并粘进 Claude Code / Codex 的 /goal，让 AI 自己拆任务、调工具、验证与重试，跑数小时甚至一整夜
- storage-analyzer 一句话扫描 Mac / Windows / Linux 整机磁盘，三色分级给出清理决策，并在网页上一键移废纸篓
- aihot 让 Agent 用一句话获取 aihot.news 每日 AI HOT 日报与全部 AI 动态，无需 API Key

- **技术生态**：Python 3.9+ / Agent Skills 开放标准 (agentskills.io) / Claude Code / Codex / Cursor 等 40+ Agent / Claude Code / Codex 插件市场 (plugin marketplace) / MCP/ACP 协议（agent-cast 通过 ACP 接入部分工具） / MIT 许可
- **上手参考**：在支持 Agent Skills 的工具中直接说：帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast（把路径换成想装的技能），Agent 会自动 clone 到对应目录；也可手动整目录放入 ~/.claude/skills/ 或 ~/.agents/skills/，或用 /plugin marketplace add KKKKhazix/khazix-skills 后 /plugin install 装全部七个。
- **适合人群**：适合经常让 AI 长程编码、要多模型交叉验证或想整理个人 Agent 工作流的开发者；进仓库可重点看 agent-cast 的 README 与 extend.md（多工具识别与只读限制）、leader 的目标七问，以及各技能的 SKILL.md 与配套脚本。
- **客观备注**：agent-cast 只读场景靠提示约束加事后比对目录，非系统级硬隔离，不宜审来历不明的外部代码；调用的第三方工具需先装好命令行版并登录，扫盘、联网等需 Agent 读写与上网权限，可能消耗额度与时间。

---

## 每周趋势 #11 · [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) · `连续上榜`

⭐ 1,721 · 本周 +483 · Python · Apache-2.0

**定位：** Salesforce 提供的 Agent 技能与插件库，面向用 AI 工具构建 Lightning、Flow、Apex 等应用，覆盖从自然语言请求到部署的开发流程。

该仓库汇集 Salesforce 与社区贡献的 agent skills、builder 插件和示例应用，覆盖 Agentforce 代理、Lightning 应用、Flow、Apex、SOQL、LWC、UI 包、对象字段与权限集等开发场景。技能以目录形式组织，可被支持 skills 的 AI 工具加载；builder 插件进一步打包代理、钩子、命令和 MCP 服务器，并由各客户端按插件清单加载。README 展示了 Claude Code、Codex CLI 生成 Lightning 应用或 React 应用的短演示，强调从自然语言请求到已部署应用的工作流。

**核心能力与机制：**
- 技能覆盖 Apex 生成、自定义对象、Flow 自动化等 Salesforce 开发任务，可被支持 skills 的 AI 工具加载。
- builder 插件把技能与代理、钩子、命令和 MCP 服务器打包，由客户端安装并按清单加载。
- 提供 Salesforce Development 插件，用于构建、测试和部署 Salesforce 平台，并含客户端特定命令与配置。
- README 录制了 Claude Code 与 Codex CLI 生成 Lightning 应用、内部 React 应用的 30 秒左右工作流演示。

- **技术生态**：Python / Salesforce / Agentforce / Lightning Web Components (LWC) / Apex / Model Context Protocol (MCP)
- **上手参考**：README 提到可通过 `npx skills add forcedotcom/sf-skills` 为支持 standalone skills 的工具（如 OpenCode、Claude Code、Codex、Cursor 等）安装技能；Claude Code 或 Codex 则可按 Salesforce Development 插件安装指引使用。
- **适合人群**：适合正在用 AI 编码工具开发 Salesforce 应用的开发者，尤其想了解技能、插件与 MCP 如何组织开发流程。建议重点看 plugins/builder/salesforce-development 的 README 与文档，并对照 Claude Code、Codex 的安装与使用说明。
- **客观备注**：README 警告库变化频繁，技能和插件可能被重命名、重构或移除，且不享有 GA API 相同的稳定性承诺；fork 或同步时可能与上游冲突。

---

## 7天新星 #1 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `连续上榜`

⭐ 18,361 · 7天新星 · Python · MIT

**定位：** macOS 语音+屏幕代理，边说边操作，支持任意模型，替代 OpenAI Skydive。

Freefall 是面向 macOS 的语音与屏幕代理：实时流式传输屏幕变化与语音，边说边启动行动，并用快速决策模型判断是否完成或风险高，仅让大模型规划。其架构为屏幕流与语音部分转写进入决策模型，规划模型每行输出一个命令，经安全门（规则、风险、确认）后由执行器控制鼠标键盘作用于本机。提供原生菜单栏应用，含推送说话、行动预览及 Dry-run、Background、Drive、Guide 四种模式；回复默认不朗读。

**核心能力与机制：**
- 支持 OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或任意 OpenAI 兼容服务器，也可用已登录的 Codex CLI 且无需 API key。
- 屏幕变更门控并带时间戳的流式传输，语音部分转写实时进入决策，规划模型一边写一边把命令交给执行。
- 安全门含规则、风险与确认，用户可用 Esc 两次或鼠标/键盘停止或暂停；Dry-run 只在真实屏幕上规划并显示将在何处操作，不点击。
- 提供四种输入模式：Dry-run、Background（在其他应用内运行、指针不动）、Drive、Guide（解释、指向并绘制，永不行动）。

- **技术生态**：Python / macOS / LLM / OpenAI-compatible API / Ollama / Keychain
- **上手参考**：macOS 14+ Apple silicon：执行 curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh（会先校验 SHA-256，无需 sudo）。首次打开未签名应用需在系统设置隐私与安全点 Open Anyway。也可从源码克隆后运行 make app 并打开 app/build/Freefall.app；需 Command Line Tools 与 Python 3.11+ 或 uv。
- **适合人群**：适合想用语音操控 macOS、希望换用自己模型或避免特定厂商锁定的开发者与高级用户。建议重点看“How it works”架构图、安全门与确认机制，以及 What leaves your computer 与 provider 计费/测试说明。
- **客观备注**：仅 macOS 14+ Apple silicon 正式支持，Intel 不支持；Windows/Linux 仅预览且 Windows 安装包未签名。依赖所选模型 API，doctor --ping 可能产生费用；未签名首次打开需用户手动允许。

---

## 7天新星 #2 · [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) · `连续上榜`

⭐ 7,165 · 7天新星 · Python · MIT

**定位：** 一行命令检测设备硬件，自动从数百个未审查模型中挑选并安装调优到 Ollama，免费离线私有运行本地 AI。

面向希望本地运行、无需账号且不想被云模型拒答的用户，uai 通过 Python 脚本读取 GPU、内存和磁盘空间，自动匹配最适合配置的未审查模型（并与原版模型并列对比），安装 Ollama 与模型，并按空余内存把上下文设为 8K 到 64K；随后用 20 个无害问题测试拒答表现。运行形态为终端 CLI（也可接入编码代理或 GrokBot 桥接），手机端则指向免费 PocketPal AI 应用提供具体模型文件与步骤。

**核心能力与机制：**
- 自动读取 GPU、RAM 和可用磁盘，挑选能运行的最强未审查模型，并并列展示原版模型的分数与差异
- 安装 Ollama 与模型后生成 my-ai 环境，上下文长度按可用内存从 8K 调到 64K，缓解低显存卡默认 4K 上下文导致的遗忘
- 提供 uai test，用 20 个主流助手常拒答的无害问题检验模型回复；README 实测 RTX 3060 12GB 上 Qwen3.5-9B-heretic-v2 Q4_K_M 约 38.5-41 tokens/s，20/20 通过

- **技术生态**：Python / Ollama / GGUF / CLI / LLM / 本地/离线 AI
- **上手参考**：macOS/Linux 执行 curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash；Windows PowerShell 执行 irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex。也可克隆后运行 python3 uai.py（需 Python 3.9+）。
- **适合人群**：适合希望本地部署未审查模型、想省去手动选模型和调上下文的开发者与隐私优先用户；进仓库可重点看硬件匹配逻辑、模型排名与 uai test 实现，并注意 README 仅测量 RTX 3060 环境，Mac/Linux/手机尚未实测。
- **客观备注**：依赖 Ollama 与本地显存/磁盘资源，模型与吞吐随硬件变化；README 仅公布 RTX 3060 实测，Mac、Linux 与手机性能未测，且未审查模型可能包含不安全内容。

---

## 7天新星 #3 · [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) · `连续上榜`

⭐ 3,042 · 7天新星 · Python · Other

**定位：** 一个手工核验的免费 AI API 聚合清单，收录 89 个提供商、458 条免费模型路线，附基础 URL、模型 ID、限额与代码示例。

它面向想省掉 API 费用但又需要真可用模型的开发者，提供按提供商和模型拆分的免费额度信息，并给出 Claude Code、Cursor、Codex 等工具的接入指南。核心内容是提供商页与模型页，包含免费范围、限制、注册摩擦、base URL、模型 ID，以及 curl、Python 和 Claude Code 片段；另有可轮换的 429 故障转移路由、本地/自托管入口和已失效免费额度记录，帮助用户避开过期信息。

**核心能力与机制：**
- 收录 89 个提供商：32 个永久免费层、29 个可续期额度、28 个一次性试用，其中 82 个无需信用卡。
- 提供 458 条免费模型路线，覆盖 263 个不同模型，含聊天、推理、编码、视觉、嵌入、语音、图像和视频。
- 10 个提供商兼容 Anthropic API，可直接接入 Claude Code；同一模型最多可在 15 个宿主免费使用，并附可运行路由器处理 429。
- 记录 259 条变更并维护 26 个已结束免费层的墓地，降低过期信息带来的误用。

- **技术生态**：Python / Claude Code / Anthropic API / OpenRouter / Groq / Google AI Studio
- **上手参考**：从 Google AI Studio、Groq 或 OpenRouter 获取无需信用卡的免费密钥（约 2 分钟），再运行 examples/python/basic.py；也可直接使用 Kilo AI Gateway 或 BlockRun，无需账号。
- **适合人群**：适合希望用免费额度跑聊天、编码、嵌入或代理应用的开发者；进仓库可重点看 providers/ 与 models/ 的逐提供商页，以及 guides/failover-and-rate-limits.md 和 graveyard.md，核对额度、限制与失效记录。
- **客观备注**：免费额度与模型可能随时变化或失效，需自行核验限额、注册要求与商业/隐私条款；部分提供商需手机验证或邮箱注册。

---

## 7天新星 #4 · [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) · `连续上榜`

⭐ 2,940 · 7天新星 · Python · Apache-2.0

**定位：** ACE Music V1 Flash 是一款可在本地电脑上运行的歌曲生成工具，用一句话或歌词生成整首歌，并比播放更快地流式输出。

ACE Music V1 Flash 是面向本地推理的 ACE Music v1 版本，基于 Qwen3.5 2B 改造为 looped transformer，并结合 DiT 与音频解码器，支持 MLX、PyTorch/vLLM 和 C++ 后端。它可从描述和可选歌词生成最长 10 分钟、48 kHz 立体声歌曲，支持 30 种语言演唱或纯乐曲；桌面应用、网页、CLI、HTTP 服务和 agent skill 共用同一套能力，计划可用 JSON 预览并编辑。

**核心能力与机制：**
- 用一个提示生成整首歌：最长 10 分钟、48 kHz 立体声，30 种语言演唱或纯乐曲，可附可选歌词。
- 边生成边播放：RTX 5090 上首段音频 4.4 秒、M5 Max 上 10.7 秒；3 分 40 秒歌曲约 55 秒完成。
- 可编辑谱面并改写歌曲：先用 ABC 记谱生成旋律和和弦，按修改跟随，也可覆盖给定歌曲、移调或改变音域。
- 硬件门槛较低：支持 Apple silicon、NVIDIA、AMD、Vulkan 或 CPU，8 GB 笔记本 GPU 即可运行。

- **技术生态**：Python / llama.cpp / MLX / PyTorch/vLLM / C++ / looped transformer
- **上手参考**：下载桌面安装包后首次启动会自动选择 GPU 配置并下载模型；也可用 curl | sh 或 irm | iex 一行安装，然后运行 acemusic run --example 009 -o duet.flac，或用 acemusic run "描述" --lyrics-file lyrics.txt -o song.flac。
- **适合人群**：适合想在本地做歌曲、歌词演唱和歌曲改编的开发者与音乐创作者。建议重点看安装与硬件要求、模型与后端支持，以及 WildSongBench/ASB 评测与流式生成表现。
- **客观备注**：首次运行需下载模型并占用约 13 GB 磁盘、至少 8 GB GPU 内存；生成与模型下载可能较慢，且依赖本地硬件和所选后端。

---

## 7天新星 #5 · [saadkamal/opensky](https://github.com/saadkamal/opensky) · `新上榜`

⭐ 2,906 · 7天新星 · JavaScript · MIT

**定位：** 一款免费开源的桌面 AI 代理，支持 macOS、Windows、Linux，能用语音或文本控制电脑操作，替代 OpenAI Skydive。

Opensky 是一款桌面 AI 代理，基于 Electron 构建，可在 macOS、Windows、Linux 上运行。用户可用语音或文本下达指令，它能打开应用、点击按钮、滚动和输入文字，跨窗口操作。支持接入 ChatGPT/Codex、Gemini Live 流式屏幕体验，也可离线用 Ollama 加 Whisper 运行；README 还提到 74 种语言界面。

**核心能力与机制：**
- 可用语音或文本控制桌面，可打开应用、点击按钮、滚动并跨窗口输入文字
- 支持 ChatGPT/Codex 与 Gemini Live 流式屏幕，也可离线用 Ollama 和 Whisper 运行
- 提供 0.8.0 桌面安装包，macOS/Windows 已签名且 macOS 经 Apple 公证
- 无需账号或 API Key 也可试用，输入 label Hello 或 open downloads 等本地命令

- **技术生态**：Electron / JavaScript / ChatGPT/Codex / Gemini Live / Ollama / Whisper
- **上手参考**：下载 0.8.0 桌面安装包并安装；首次启动可选 Skip for now，输入 label Hello 测试，再输入 open downloads 打开下载文件夹；语音模式需在设置中授权麦克风并选择 Voice/Live 模型。
- **适合人群**：适合想用自然语言操控桌面、关注开源替代方案的开发者与日常用户；进仓库可重点看本地离线运行文档、Linux 桌面环境配置（Wayland/Hyprland/niri/Sway）以及与 Skydive 的对比。
- **客观备注**：语音与屏幕理解依赖云或本地模型，离线方案需自行配置 Ollama/Whisper；Linux 部分桌面环境支持仍有实验性限制。

---

## 7天新星 #6 · [anomalyco/blood](https://github.com/anomalyco/blood) · `连续上榜`

⭐ 2,269 · 7天新星 · 未知语言 · MIT

**定位：** Blood 是一门零 unsafe 的系统编程语言，支持类型化效果与值语义，并自举编译器；目前先提供五款纯 Blood 实现的 CLI 工具。

Blood 面向系统编程，主打零 unsafe、类型化效果（needs/fails 声明所需服务与可能错误）、值语义与词法所有权，并称无垃圾回收、可生成原生二进制。其编译器采用增量、按定义寻址的设计，称类型检查、所有权验证与受影响测试可在毫秒级重跑。截至 README 所述，完整编译器与标准库源码尚待发布；当前可用的是一批 macOS/Linux（Windows 见官网）的纯 Blood CLI 替代品：bgrep 对应 rg、bfd 对应 fd、bdu 对应 du/dua/dust、bjq 对应 jq/jaq、bawk 对应 gawk/mawk。

**核心能力与机制：**
- 零 unsafe：编译器、标准库及五款 CLI 工具均用无 unsafe 块的 Blood 编写。
- 类型化效果与能力：函数用 needs/fails 声明所需服务（如 Fs、Net、Tasks、Arena）及可抛错误。
- 值语义与词法所有权：主张无 GC、内存使用可预测，并生成原生二进制。
- 增量按定义寻址编译器：以定义存储程序，称类型检查、所有权验证与受影响测试可毫秒级重跑。

- **技术生态**：Blood 编程语言 / 系统编程 / 类型化效果 / 能力 / 所有权与值语义 / 自举编译器 / CLI 工具
- **上手参考**：README 提供 Homebrew 安装：brew install anomalyco/tap/blood-tools（macOS arm64 与 Linux），或单独安装 bgrep/bfd/bdu/bjq/bawk；也可用官网 curl 脚本安装。
- **适合人群**：适合关注安全系统语言、CLI 性能与零 unsafe 实践的开发者。进仓库可重点看完整编译器/标准库源码发布后的架构、效果与所有权验证，以及五款工具的基准测试与兼容性边界。
- **客观备注**：完整编译器与标准库源码尚待发布，当前主要依赖官网发布的预构建 CLI；性能数字来自 README 对比，平台与功能兼容性需自行验证。

---

## 7天新星 #7 · [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) · `连续上榜`

⭐ 2,104 · 7天新星 · C++ · MIT

**定位：** 一个 C++ 3D 动画风格库，提供 630 种短片和 15 部长片，方便开发者查找视觉风格并改写代码生成新场景。

该项目把 3D 动画场景写成 C++ 代码，每个风格附带六秒短片、视觉说明和可运行源码。用户可在在线浏览器中浏览 630 种风格和 15 部长片，挑选镜头后复制配方或改写 C++，再由编程代理渲染、组合成 MP4 并保留可编辑代码。核心思路是场景全部由代码驱动，调整某段动画时间或角色位置时不必重做整段镜头。

**核心能力与机制：**
- 收录 630 种动画风格，每种配有六秒短片、简短视觉说明和生成该效果的 C++ 代码。
- 提供 15 部更长电影，如《Night Shift》共 13 部、时长 23 分 44 秒，可下载 MP4 并定位对应镜头的源码与配乐。
- 附带 Code to Video (C++) 技能和 AGENTS.md，指导代理选择风格、改写场景、测试动态预览、渲染成片并返回可编辑代码。
- 支持从在线观看库复制风格配方，也可离线下载约 1.1 GB 的电影、技能和源码库。

- **技术生态**：C++ / 3D 渲染 / 动画 / MP4 输出 / Code to Video 代理技能 / MIT 许可
- **上手参考**：克隆或访问仓库，阅读 AGENTS.md 并按 Code to Video (C++) 技能使用代理；也可在线浏览风格库复制配方，或下载离线库与技能包。README 未给出具体编译命令。
- **适合人群**：适合想用 C++ 制作 3D 短片、或让 AI 代理生成并改写动画场景的开发者与创作者。建议重点看风格库的配方、AGENTS.md 与技能说明，并比较同一场景在不同风格代码下的渲染效果。
- **客观备注**：依赖 C++ 渲染环境与代理工作流，离线库约 1.1 GB；部分素材含第三方版权材料，分发时需遵守许可与第三方限制。

---

## 7天新星 #8 · [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) · `新上榜`

⭐ 1,994 · 7天新星 · Objective-C · GPL-3.0

**定位：** iOS 15.0 至 27.3（RC）的沙箱逃逸 0day，借助 siriactionsd 解析书签绕过访问限制，读取/写入移动端受限目录。

Hotd0g 是一个针对 iOS 15.0 至 27.3（RC）的沙箱逃逸漏洞利用，作者发现 siriactionsd 提供的 VCVoiceShortcutManagerAccessWrapper.resolveBookmarkData:completion: 未使用 VCAccessSpecifier 的 allowFileBookmarksAccess 检查，能解析任意 NSURL 书签并返回带沙箱扩展的 FPSandboxingURLWrapper；再结合 PhotosFileProvider 的另一漏洞提升影响，最终可访问 /private/var/mobile/Containers、Media、Library 及其中移动应用数据（不含 Keychain、TCC、实时 Health）。README 称其为 0day，修复前有效。

**核心能力与机制：**
- 利用 siriactionsd 的 XPC 接口 resolveBookmarkData:completion: 解析书签数据，绕过常规文件书签访问权限检查。
- 解析后调用 startAccessingSecurityScopedResource 并通过 NSFileCoordinator 读取，返回 FPSandboxingURLWrapper 封装的 URL。
- 结合 PhotosFileProvider 的另一 bug 扩大影响，可访问移动容器、媒体和库目录等受限路径。
- README 说明其为 iOS 15.0 至 27.3（RC）的 0day，且可读写指定根目录下移动应用数据。

- **技术生态**：Objective-C / iOS / XPC / NSURL bookmark / sandbox escape / GPL-3.0
- **适合人群**：适合关注 iOS 漏洞、沙箱与系统服务安全的研究者与开发者；建议重点看 siriactionsd 的 VoiceShortcuts XPC 接口、书签解析流程，以及与 PhotosFileProvider 漏洞的组合利用与修复状态。
- **客观备注**：仅适合授权研究与防御场景；依赖 iOS 版本与系统服务行为，可能随系统更新失效，且涉及未修复 0day，滥用可能违法。

---
