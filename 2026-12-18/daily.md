# GitHub 每日趋势总榜 · 2026-12-18

> 数据来源：GitHub 每日趋势 11 + 每周趋势 10 + 7天新星 9（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 11,232 · 今日 +1,248 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供可安装的插件模板，面向使用 Codex 的开发者，便于快速上手与二次开发。

这是一个由 OpenAI 维护的 Codex 插件示例仓库，每个插件位于 plugins/ 下，需包含 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场位于 .agents/plugins/marketplace.json，API 密钥登录用户另有 api_marketplace.json。仓库收录了 figma、notion、build-ios-apps、build-macos-apps、build-web-apps、expo、netlify、remotion、google-slides 等示例，覆盖设计、知识管理、移动与 Web 应用构建等场景。

**核心能力与机制：**
- 插件需带 .codex-plugin/plugin.json 清单，并可组合 skills、MCP 配置、agents、commands、hooks 等配套文件
- figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则
- notion 示例覆盖规划、研究、会议与知识捕捉；build-ios-apps 与 build-macos-apps 覆盖 SwiftUI/AppKit 实现、调试与打包
- build-web-apps 涉及部署、UI、支付与数据库；expo 示例涉及 Expo/React Native、SDK 升级与 EAS 工作流

- **技术生态**：JavaScript / Codex / Plugin / MCP / Skills / SwiftUI
- **适合人群**：适合使用 Codex 并希望了解插件结构、MCP/Skills 集成与具体开发工作流的开发者。建议重点看 plugins/ 下各示例的 manifest 与配套文件，并对比 figma、notion、build-ios-apps 等项目的实现差异。
- **客观备注**：仓库主要是示例与市场配置，未标注许可证；具体功能依赖 Codex 及所用 MCP/服务能力，部署与使用需自行确认环境与授权。

---

## 每日趋势 #2 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 350,844 · 今日 +1,347 · Shell · MIT

**定位：** 一套面向真实工程开发的 Agent 技能包，帮 AI 编码助理先对齐需求、控制流程，减少误解与冗余。

mattpocock/skills 是一组可组合、可适配的 Agent 技能，作者称其来自日常使用的 .agents 目录，面向 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他支持 Agent 的工具。它们针对编码代理常见失效点设计：先通过 grill-me/grill-with-docs 向代理提问澄清需求，再用领域建模、TDD、代码审查等技能推进开发，避免大型流程框架接管工程控制权。安装方式分插件与 npx 两条路，技能可随项目或代理更新，README 还提供 /setup-matt-pocock-skills 初始化，用于配置问题追踪器、标签和文档保存位置。

**核心能力与机制：**
- grill-me 与 grill-with-docs 让代理先向开发者提问澄清需求，降低需求理解偏差和误实现。
- 技能设计为小而可组合、可修改，适配不同模型与代理，作者强调不依赖单一流程框架。
- 提供 Claude Code、Codex、Copilot、Gemini CLI 及通用 npx 安装与更新方式，并含 skills-lock.json 记录提交。
- README 提及领域建模、TDD、代码审查等工程技能，用于把规范、测试和审查嵌入代理工作流。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按代理安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 后 codex plugin add mattpocock-skills@mattpocock；其他代理可用 npx skills@latest add mattpocock/skills -a。安装后在代理中运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置。
- **适合人群**：适合经常用 Claude Code、Codex 等代理做真实开发、希望减少需求误解和流程失控的开发者。建议重点看 skills 下各 SKILL.md 的触发条件与工作流，以及 /setup-matt-pocock-skills 的配置说明，并对比不同代理安装后的实际效果。
- **客观备注**：依赖具体代理插件或 npx 安装与更新机制，不同代理支持与自动更新行为可能不一致；技能内容需按项目适配，README 未覆盖全部代理细节。

---

## 每日趋势 #3 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 72,500 · 今日 +1,265 · HTML · MIT

**定位：** 面向 Claude Code 的实践手册，收集 Agents、Commands、Skills 等配置与工作流，帮开发者从 vibe coding 走向 agentic engineering。

这是一个围绕 Anthropic Claude Code 的实践资料库，主要用 HTML 页面整理概念、示例与报告，覆盖 Subagents、Commands、Skills、Workflows、Hooks、MCP、Plugins、Settings、Memory、Checkpointing、Sessions、上下文管理、CLI 标志等机制，并给出对应文件位置和官方文档链接。仓库还收录 Ultrareview、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode、Advisor 等热点功能，以及 Boris Cherny 的推文和提示库。使用者可按 How to Use 部分取用，适合想系统配置 Claude Code 并组织代理工作流的开发者。

**核心能力与机制：**
- 以 Agents、Commands、Skills 为核心，分别指向 .claude/agents/、.claude/commands/、.claude/skills//SKILL.md，便于按功能组织 Claude Code 配置。
- 覆盖 Hooks、MCP Servers、Plugins、Settings、Status Line、Memory、Checkpointing、Sessions、Context Window 和 CLI 启动标志等完整能力地图。
- 收录 Ultrareview、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode、Advisor 等热点功能及用法入口。
- 提供 Workflows 示例如 weather-orchestrator.md，并有 Skills 用于大型 monorepo 的报告，帮助把代理实践落到具体项目结构。

- **技术生态**：Claude Code / Agents / Commands / Skills / Hooks / MCP / Plugins / Markdown / HTML / Anthropic 官方文档
- **上手参考**：克隆或访问仓库，按 README 的 How to Use 部分查看；根据需要参考 .claude/agents、.claude/commands、.claude/skills、.claude/hooks、.claude/settings.json 等示例配置，并结合官方文档与 Claude Code 安装使用。
- **适合人群**：适合正在用 Claude Code 做代理编码、想系统化配置与工作流的开发者和团队；建议重点看 How to Use、Agents/Commands/Skills 目录、Hooks/MCP/Settings 配置示例，以及 monorepo Skills 与热点功能文档。
- **客观备注**：主要是文档与示例集合，功能取决于 Claude Code 版本和官方支持；部分功能可能随版本变化，且配置可能涉及权限、MCP 或外部服务依赖。

---

## 每日趋势 #4 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `新上榜`

⭐ 5,946 · 今日 +265 · Python · Apache-2.0

**定位：** 面向 Gemini API 与 SDK 的技能库，通过可安装的上下文提示，帮助 AI 助手生成更符合最新 API 实践的代码。

该仓库提供一组可安装的 Gemini 开发技能，用于补充 LLM 训练知识过期的问题，让编码助手了解 Gemini API、SDK 和模型交互的最新用法与最佳实践。技能覆盖文本生成、函数调用、结构化输出、图像/音乐/语音生成、实时音视频流、RAG 与向量检索等场景，并支持 Python 与 TypeScript SDK。用户可通过 skills CLI 或 Context7 安装到 AI 编程助手中，属于提示/上下文增强库，而非直接调用 Gemini 的运行时服务。

**核心能力与机制：**
- README 称评估中，加入该技能后代理生成符合最佳实践的正确 API 代码比例达到 Gemini 3 Flash 87%、Gemini 3.1 Pro 96%。
- gemini-api-dev 技能覆盖 Interactions API、Decisions API、函数调用、结构化输出、图像/音乐/语音生成及 Python/TypeScript SDK。
- gemini-api-cli 技能聚焦 shell 调用，支持文本与媒体生成、文件/YouTube 分析、转录、Deep Research、沙箱及 --jq/--body 脚本。
- gemini-embeddings-rag 技能覆盖 Gemini embeddings、File Search、检索设计、向量库、元数据过滤与引用。

- **技术生态**：Python / TypeScript / Gemini API / Gemini SDK / RAG / File Search / WebRTC / WebSocket
- **上手参考**：可通过 Vercel skills CLI 安装：npx skills add google-gemini/gemini-skills --skill gemini-api-dev；也可用 npx skills add ... --list 浏览，或用 Context7 skills CLI 安装。
- **适合人群**：适合使用 Gemini API 开发应用、并让 AI 编码助手遵循最新 API 实践的开发者。建议重点看各 skill 目录、评估博客，以及 gemini-api-dev 与 gemini-api-cli 的覆盖范围和安装方式。
- **客观备注**：主要依赖 Gemini API 及相关服务/模型，可能产生 API 费用；部分技能已迁移至其他仓库，且具体模型与能力以 README 所列版本为准。

---

## 每日趋势 #5 · [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) · `连续上榜`

⭐ 3,060 · 今日 +670 · Rust · MIT

**定位：** 用 Rust 编写的原生 Microsoft Teams 客户端，面向日常办公与团队协作用户，提供本地化聊天、消息、通话与日历体验。

Rusty Teams 是一个非官方的原生 Microsoft Teams 桌面客户端，使用 Rust 并基于 GPUI 构建，支持 Windows、Linux 和 macOS。用户用工作账号登录即可使用，无需注册，可在公司租户中运行。它通过与 Teams Web 应用相同的 Web API 实现功能，包含聊天频道、消息编辑与表情、离线全文搜索、日历以及可选的 MCP 代理能力；通话与会议仍不稳定，重要通话建议保留官方或网页版。

**核心能力与机制：**
- 提供 Teams 风格的频道帖子、回复、@提及、表情、活动 feed、已读回执和在线状态等协作功能。
- 支持离线全文搜索与 Ctrl+K 快速切换，草稿在重启后保留，并支持 Markdown 快捷输入和定时发送。
- 内置本地 MCP 服务器（默认关闭），可让代理读取用户允许的聊天并提出回复或反应，由用户发送；还能从消息工具栏交给编码代理 CLI。
- 支持 1:1 与群组通话、会议加入、屏幕共享、实时字幕和组织者控制，但 README 明确称其仍不稳定。

- **技术生态**：Rust / GPUI / Microsoft Teams Web API / MCP / WebView2 / Tray/StatusNotifierItem
- **上手参考**：Linux/macOS 可执行 curl -fsSL https://rusty-teams.app/install.sh | sh；macOS 也可用 Homebrew cask 安装；Windows 从 Releases 运行安装程序。安装后用工作账号登录即可。
- **适合人群**：适合希望使用原生桌面客户端、希望在 Teams 之外获得本地搜索和代理辅助的办公用户。建议重点看通话稳定性说明、MCP 默认关闭与权限范围，以及各平台登录与更新差异。
- **客观备注**：非官方且依赖 Teams Web API，可能随时变化；通话与会议不稳定，重要通话应保留官方或网页版。macOS 尚未公证，首次启动可能被系统拦截。

---

## 每日趋势 #6 · [gofiber/fiber](https://github.com/gofiber/fiber) · `连续上榜`

⭐ 40,970 · 今日 +385 · Go · MIT

**定位：** 基于 Fasthttp 的 Go Web 框架，借鉴 Express 路由与中间件风格，面向开发者构建高性能 HTTP 服务与微服务。

Fiber 是一个用 Go 编写的 Web 框架，底层使用 Fasthttp 这一高性能 HTTP 引擎，API 设计参考 Express.js，目标是让从 Node.js 转向 Go 的开发者能用较少学习成本快速搭建服务。它提供路由、静态文件、中间件与 Next 机制，并集成或支持模板引擎、WebSocket、Socket.io、Server-Sent Events、限流等常见能力；运行形态通常是作为库引入项目，由开发者调用 app.Listen 启动 HTTP 服务器。README 强调性能与低内存，并提示 fiber.Ctx 返回的值默认可复用，handler 内应及时使用、不长期持有引用。

**核心能力与机制：**
- 基于 Fasthttp 构建，定位为 Go 中高速 HTTP 引擎上的 Express 风格 Web 框架。
- 提供路由、静态文件服务、中间件与 Next 支持，便于组织请求处理流程。
- 支持模板引擎、WebSocket、Socket.io、Server-Sent Events 与 Rate Limiter等扩展能力。
- README 强调零内存分配与性能优先，但要求 handler 内使用上下文值、不保留引用。

- **技术生态**：Go / Fasthttp / HTTP 框架 / 中间件 / WebSocket / 模板引擎
- **上手参考**：需 Go 1.26 或更高；执行 go mod init github.com/your/repo 初始化模块，再运行 go get -u github.com/gofiber/fiber/v3 安装，然后按示例调用 fiber.New()、定义 app.Get 路由并 app.Listen(":3000") 启动。
- **适合人群**：适合需要用 Go 构建高性能 HTTP 服务、并希望 Express 式开发体验的开发者。建议重点看 Fasthttp 依赖与路由/中间件文档、Zero Allocation 约束，以及 v3 迁移指南和基准测试。
- **客观备注**：依赖 Go 1.26+ 与 Fasthttp；上下文值可复用，若在 handler 外持有引用可能导致数据复用问题；v3 迁移需审查变更与测试。

---

## 每日趋势 #7 · [commaai/openpilot](https://github.com/commaai/openpilot) · `新上榜`

⭐ 65,322 · 今日 +218 · Python · MIT

**定位：** 面向汽车的开源机器人操作系统，主要升级325+款车型的驾驶辅助系统，需配合comma four硬件与车辆适配。

openpilot由comma开发，定位是机器人操作系统，当前用于升级汽车驾驶辅助系统。用户需在支持的车辆上安装comma four、车辆适配线和对应软件，通过安装URL选择release、staging、nightly等分支；也可在其他硬件上运行但非即插即用。系统含安全模型与测试，安全相关代码用C编写，并有软件/硬件在环测试。

**核心能力与机制：**
- 面向325+款支持车型升级驾驶辅助系统，需comma four、车辆适配线和对应软件。
- 提供release、staging、nightly及nightly-dev等预构建分支，按稳定性与实验功能选择安装。
- 遵循ISO26262指南，安全模型相关代码用C编写，并有软件在环与硬件在环测试。

- **技术生态**：Python / C / Linux / ISO26262 / comma four / 汽车驾驶辅助
- **上手参考**：需一台comma four、支持的车辆和车辆适配线；在comma four安装流程中输入openpilot.comma.ai安装release版本，并按comma.ai/setup完成安装。
- **适合人群**：适合关注开源自动驾驶/辅助驾驶硬件与安全工程的开发者；建议重点看CARS.md、SAFETY.md、安装与分支文档，以及安全相关代码和测试。
- **客观备注**：需支持车型、comma four硬件与适配线，非即插即用；nightly等分支不稳定，且涉及车辆安全使用。

---

## 每日趋势 #8 · [aquasecurity/trivy](https://github.com/aquasecurity/trivy) · `连续上榜`

⭐ 40,806 · 今日 +369 · Go · Apache-2.0

**定位：** Trivy 是 Aqua Security 推出的开源安全扫描器，能扫描容器镜像、文件系统、Git 仓库、Kubernetes 等，找出 CVE、配置问题、密钥和 SBOM。

Trivy 采用“扫描器+目标”架构：用户指定扫描目标（容器镜像、文件系统、远程 Git 仓库、虚拟机镜像、Kubernetes），再由扫描器检查 OS 包与依赖的已知漏洞、IaC 配置问题、敏感信息/密钥及软件许可，并生成 SBOM。它用 Go 编写，支持多种编程语言、操作系统和平台，可通过 CLI、Docker 镜像等方式使用，并集成到 GitHub Actions、Kubernetes operator、VS Code 插件等平台。

**核心能力与机制：**
- 可扫描容器镜像、文件系统、远程 Git 仓库、虚拟机镜像和 Kubernetes 等多种目标。
- 可检测 OS 包与软件依赖的已知漏洞（CVE）、IaC 问题与配置错误、敏感信息/密钥及软件许可。
- 支持生成 SBOM，并可通过 CLI、Docker 等方式使用，集成 GitHub Actions、Kubernetes operator 和 VS Code 插件。

- **技术生态**：Go / Docker / SBOM / CVE 漏洞扫描 / IaC 配置扫描 / Secrets 检测
- **上手参考**：可通过 `brew install trivy` 安装，或用 `docker run aquasec/trivy` 运行；也可从发布页下载二进制。示例：`trivy image python:3.4-alpine` 扫描容器镜像，`trivy fs --scanners vuln,secret,misconfig myproject/` 扫描项目目录。
- **适合人群**：适合容器、Kubernetes、基础设施代码和开发团队的安全/合规流程关注者；建议重点看其扫描目标与扫描器覆盖范围、集成生态，以及不同扫描场景的配置与报告方式。
- **客观备注**：主要依赖漏洞/配置/密钥等数据源与扫描策略，结果准确性和覆盖范围受数据更新与目标支持影响；商业功能可由 Aqua 付费产品补充。

---

## 每日趋势 #9 · [Zaneris/passenger](https://github.com/Zaneris/passenger) · `连续上榜`

⭐ 2,152 · 今日 +386 · C# · MIT

**定位：** 一款免费开源的 C#/.NET IDE，内置回溯调试、Hot Reload、CPU/内存性能分析、数据库工具与 AI 代理驱动能力，跨 Windows、macOS、Linux。

Passenger 是一个免费开源的 C#/.NET IDE，面向个人与商业开发者，替代付费 IDE 的调试、性能分析与数据库工具。其核心是运行时记录：调试时程序边跑边记录，任意停止点（含未捕获异常）可回溯调用链与变量值，并预览后续未执行代码；同时支持 Hot Reload、CPU/内存调用树与火焰图、堆快照对比、DB Deck 查询编辑数据库、XAML/WinForms 设计与实时树、覆盖率与持续测试，以及容器/Aspire/Blazor WASM 与 Godot 场景调试。运行形态是桌面 IDE，内置 .NET 11 运行时，可读取 C# 15，项目可面向 .NET 8 或更高；AI 编码代理可通过 MCP 调用构建、测试、调试与性能分析能力。

**核心能力与机制：**
- 调试时持续记录运行轨迹，可从任意停止点（含未捕获异常）回溯到导致该点的调用链并查看各帧值。
- 内置 CPU 与内存性能分析，提供调用树、火焰图，并支持比较堆快照。
- DB Deck 可浏览并查询 SQLite、PostgreSQL、SQL Server、MySQL、MongoDB、Redis、DynamoDB 等数据库，基于实时模式补全并在单事务中编辑。
- AI 编码代理可通过 MCP 驱动 Passenger 构建、测试、调试、性能分析，并尝试其构建的应用或游戏。

- **技术生态**：C# / .NET 11 / C# 15 / Avalonia / MCP / Roslyn
- **上手参考**：README 提到可从项目网站下载安装，支持 Windows、macOS 与 Linux；具体安装命令未在所给节选中列出。
- **适合人群**：适合使用 C#/.NET、需要免费替代付费 IDE 调试与分析能力的开发者，以及希望让 AI 编码代理直接操作 IDE 的团队。建议重点看其调试回溯、Hot Reload、性能分析与 MCP 代理集成的文档及示例项目。
- **客观备注**：主要面向 .NET/C# 生态，部分功能依赖特定运行时、数据库或游戏/UI 框架；README 未说明商业 API 收费与完整平台适配细节。

---

## 每日趋势 #10 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 19,179 · 今日 +1,419 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 运行，能编排攻击流程并生成报告，适合安全研究与授权测试。

Decepticon 是一个自主红队攻击 Agent，核心是用 LLM 驱动的多 Agent 编排来执行渗透测试任务，而不是只跑 nmap 写报告。当前 OSS 版本是终端 CLI，通过 Docker Compose 拉起本地核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、沙箱），专项工具如 BloodHound CE、Sliver C2、REA/Ghidra 按需启动；也提供 pip SDK 和 MCP 接入 Claude Code/Codex。桌面端与自托管 Web 工作区尚未纳入当前 OSS 安装器。

**核心能力与机制：**
- 基于 LangGraph 等编排自主执行红队任务，默认启动 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 与沙箱等本地核心服务。
- 提供终端 CLI 与交互式 slash 命令（如 /plan、/mode red、/sessions、/resume），支持会话保存与恢复。
- 可作为 MCP 服务器接入 Claude Code 或 Codex，并用 decepticon skill install 提供操作指南；另提供 pip 安装的 SDK。
- README 提到 Web 工作区可把终端、浏览器、Ghidra 与 BloodHound 集中到浏览器观察 Agent 实时操作，但该体验为交互预览，非当前 OSS 安装器内容。

- **技术生态**：Python / LangGraph / LangChain / Docker Compose / PostgreSQL / Neo4j
- **上手参考**：安装 Docker 与 Docker Compose v2；在 macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置提供商与 API key，最后运行 decepticon 启动核心栈并进入终端 CLI。
- **适合人群**：适合关注 AI 安全、自动化渗透测试与 Agent 编排的开发者和红队从业者；建议重点看 docs/getting-started.md、setup-guide.md、CLI 参考与 MCP/外部 Agent 集成文档，并核对授权与测试范围。
- **客观备注**：当前 OSS 仅为终端 CLI，桌面端与 Web 工作区未纳入安装；依赖商业 LLM API，需合法授权目标并注意 Docker 与平台兼容性。

---

## 每日趋势 #11 · [obra/superpowers](https://github.com/obra/superpowers) · `连续上榜`

⭐ 339,782 · 今日 +571 · Shell · MIT

**定位：** 面向编码 Agent 的软件开发方法论框架：用可组合技能引导 Agent 先澄清需求、设计、TDD 实现与审查，减少直接写代码的低质量。

Superpowers 是一套给编码 Agent 使用的开发流程与技能库，核心是让 Agent 在动手写代码前先引导需求澄清、分段展示设计并等待确认，再生成可执行的实现计划，随后用子代理驱动逐任务开发、检查与审查。README 强调真实红绿 TDD、YAGNI 与 DRY，并称技能可自动触发，安装后 Agent 即按流程工作。主要面向 Claude Code、Codex、Cursor、Gemini CLI 等多种编码 Agent 环境，安装方式因 harness 不同而分别配置。

**核心能力与机制：**
- Agent 开始构建前先询问真实目标，并从对话中提炼规范，分成短段展示给用户确认。
- 设计确认后生成实现计划，强调红绿 TDD、YAGNI 和 DRY，便于 Agent 按计划执行。
- 使用子代理驱动开发，让代理逐任务完成、检查审查并继续推进，README 称可自主运行数小时。
- 以可组合技能和初始指令构成，目标是让编码 Agent在不同开发场景中自动使用这些方法。

- **技术生态**：Shell / Claude Code / Codex / Cursor / GitHub Copilot CLI / Skills
- **上手参考**：按所用 Agent 安装：Claude Code 可用官方插件市场执行 /plugin install superpowers@claude-plugins-official；Antigravity 可运行 agy plugin install https://github.com/obra/superpowers；其他平台有各自插件或市场安装步骤。
- **适合人群**：适合希望让编码 Agent按规范流程工作的开发者和团队；建议重点看 How it works、The Basic Workflow、What's Inside，以及各 Agent 安装与更新文档，并结合实际项目验证流程是否增加过多交互。
- **客观备注**：依赖具体编码 Agent/插件平台支持，安装与更新方式因 harness 不同；流程可能增加澄清与审查开销，README 未说明所有平台兼容性与成本。

---

## 每周趋势 #2 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 19,244 · 本周 +13,305 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅追更与离线下载。

HentaiPark 是一个成人内容聚合客户端，面向 18+ 用户，用于发现、阅读、观看与收藏多来源的二次元、三次元及媒体资源。它通过第三方站点插件/站点接入进行跨站检索，粘贴链接或番号可直达作品，并在应用内完成漫画滚动/翻页/双页阅读、视频选集与倍速续播、小说书签标注与朗读，以及在线游戏游玩。当前唯一推荐日常使用的是 Android 手机版（Android 7.0+，多数设备选 arm64-v8a）；iOS/iPadOS 15+ 可试用但 IPA 需签名，Windows 提供 x64/ARM64 安装程序或便携 ZIP，macOS 原生客户端仍在开发且暂无安装包，Linux 需本地构建预览，Web 可自行部署供一人使用；各端无自动同步。内容来自第三方站点，应用不托管原站内容。

**核心能力与机制：**
- 跨站检索：可按二次元、三次元和媒体类型筛选，多站搜索，并支持粘贴链接或番号直达作品。
- 阅读与观看：漫画支持滚动、翻页与双页阅读；视频支持选集、倍速与续播；小说支持书签、标注与朗读。
- 收藏追更与离线：可分组收藏、保留阅读进度、订阅作者/频道/关键词并查看新章节；可下载漫画、视频、音声、小说、帖子/文章附件及游戏资源，导入导出 CBZ 并导出完成图集章节 PDF。
- 榜单与反搜：浏览本子、里番与 JAV 榜单，并用图片查找作品线索；图片反搜会将图片发送至所选服务。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载稳定版 v0.15.6 或体验版 v0.17.2，按平台安装（Android 手机版为推荐日常使用版本）；打开「发现」选分类/搜索作品、标签、链接或番号，打开作品阅读或播放，加入收藏并按需下载；需登录或代理的站点可在「我的 → 站点」与「我的 → 网络」设置。
- **适合人群**：适合希望用一个客户端聚合多个成人内容站点并进行搜索、阅读、播放、收藏与离线下载的成年用户；建议优先关注 Android 手机版文档、站点/插件支持列表、隐私与备份（.parkbak）说明，以及各站点阅读/播放/下载能力差异。
- **客观备注**：内容来自第三方站点且仅限成年人在当地法律允许范围使用；不同站点能力与可用性不同，部分地区需 VPN/代理，站点更新可能要求升级应用；在线搜索联想、图片反搜等可能向站点/服务发送信息，备份与凭据需妥善保护。

---

## 每周趋势 #3 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 42,128 · 本周 +6,461 · JavaScript · Other

**定位：** 面向 Claude Code 等 11 款编码 Agent 的本地免费插件，把工具输出存入本地 SQLite 并按需检索，减少上下文占用。

它在编码 Agent 运行文件读取、命令执行和网页抓取时，把完整输出放到本地沙箱处理，全文索引进用户机器上的 SQLite（每项目一个 context.db），Agent 只拿到自己请求的片段；Code Mode 让 Agent 写短脚本，脚本打印内容才进入上下文。插件以本地进程/钩子形式运行，免费且源码开放，数据不出机器、零遥测，安装后可离线使用；另有独立的付费 Gateway 服务扩展会话检索与跨会话记忆。

**核心能力与机制：**
- 工具输出先进入本地沙箱和 SQLite 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本，仅脚本打印结果进入上下文，减少无关数据。
- 在 36 条原始输出不小于 10 KB 的测试行中，中等回复较原始输出小 99.4%。
- 支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 款 Agent，零遥测。

- **技术生态**：JavaScript/TypeScript 插件 / Node.js 24.15+ / SQLite FTS5 / 本地沙箱 / Claude Code / Codex 等 Agent 钩子与插件
- **上手参考**：从 README 按所用 Agent 复制对应安装命令（如 Claude Code、Codex 等），需 Node 24.15.0 或更高；Windows 另需 Git for Windows 提供 Git Bash。安装后可离线运行，数据存于 ~/.context-mode。
- **适合人群**：适合希望降低编码 Agent 上下文消耗、保留本地数据隐私的开发者。进仓库可重点看安装与各 Agent 兼容文档、How it works 及 Code Mode 机制，并自行按工作负载验证压缩效果与开销。
- **客观备注**：依赖 Node 24.15+ 及部分 Agent 的钩子/插件机制，Windows 需 Git Bash；压缩收益可能随输出与任务变化，且另有独立付费 Gateway 服务。

---

## 每周趋势 #4 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 25,585 · 本周 +4,378 · Python · Apache-2.0

**定位：** 面向社区与团队的开源 AI 机器人平台，把 Agent、Workflow、知识库和插件接入 Discord、Telegram、微信、飞书等聊天应用。

LangBot 让 AI 助手直接进入聊天应用，用于社区答疑、团队内部文档检索与摘要、客服问答和定时/事件触发的自动化。它提供可视化工作流画布、Agent 与知识库能力，并能连接 Dify、n8n、Langflow、Coze 等外部系统；部署上有云端、桌面版（macOS/Windows，beta）、一键脚本和 Docker Compose 等方式，运行形态可为本地服务或云端服务。

**核心能力与机制：**
- 可把已有 Dify Agent 接入 Discord、Telegram、Slack 等频道，复用已有 Agent 工作流。
- 用知识库存放产品指南、FAQ 与价格，让机器人在企业微信客服或微信公众号中回答常见问题。
- 支持由时间或平台事件触发的提醒、活动报名和告警转发，也可连接现有 n8n 流程或在可视化画布中编排步骤。
- 官方维护 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、Lark、钉钉等适配器，覆盖多平台聊天接入。

- **技术生态**：Python / Docker Compose / lbctl / LangBot CLI / Dify / n8n / Langflow
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器；也可下载 macOS/Windows 桌面版（beta）。自托管可执行 curl -fsSL https://langbot.app/install.sh | bash（macOS/Linux）或 PowerShell 中的 irm https://langbot.app/install.ps1 | iex，完成后打开 http://localhost:5300。
- **适合人群**：适合希望把 AI 客服、社区答疑或团队自动化接入现有聊天平台的开发者和运维者；建议重点看多平台适配器、Workflow/Agent 与知识库文档，以及与 Dify/n8n 的集成对照。
- **客观备注**：桌面版仅在计算机开启时运行，需 24/7 服务应使用云端或服务器部署；部分集成依赖外部服务或 API，具体成本与平台适配以文档为准。

---

## 每周趋势 #5 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 21,774 · 本周 +5,835 · Rust · Apache-2.0

**定位：** 一款可把模型拆分并放进 GPU、内存和 SSD 的开源推理引擎，让普通 Mac 与电脑也能运行大模型。

Magnitude 是一个开源本地推理引擎，面向已有硬件的 Mac 与 PC 用户，核心是把稀疏 MoE 模型分层放到 GPU 显存、系统内存和 NVMe SSD 中：GPU 存共享层和常用专家，内存存下一批常用专家，SSD 存其余部分，并在生成每个 token 时预测并预取后续专家。它还会按实际芯片自动编译优化内核、为模型匹配推测解码草稿，并配置并发代理所需的 KV 内存与前缀缓存。使用桌面应用、无头 CLI 或 Docker，能一键接入 Pi、OpenCode、Hermes、Codex、Claude Code 等代理。

**核心能力与机制：**
- 把模型分层放进 GPU 显存、系统 RAM 和 NVMe SSD，预测并预取 token 需要的专家，支持内存放不下的大模型。
- 在下载模型时自动针对具体硬件编译和优化内核，并为每个模型匹配最佳推测解码草稿。
- 面向并发代理设计，灵活调整 KV 内存并使用共享前缀缓存；一键连接 Pi、OpenCode、Hermes、Codex、Claude Code 等代理。
- 支持 Apple Silicon、NVIDIA、AMD、Intel 及纯 CPU，运行于 macOS、Linux、Windows，桌面应用、CLI 或 Docker 均可。

- **技术生态**：Rust / GGUF / Hugging Face / MoE 专家流式传输 / 推测解码 / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；仅需服务器/CLI 时，可在 macOS/Linux 执行 curl -fsSL https://magnitude.dev/install.sh | sh，或在 Windows PowerShell 执行 irm https://magnitude.dev/install.ps1 | iex。
- **适合人群**：适合想在普通 Mac/PC 本地运行开源大模型、并接入现有 AI 代理的开发者。进仓库可重点看模型与硬件兼容说明、推理性能基准，以及 CLI/Docker 部署文档。
- **客观备注**：依赖 GPU/内存/SSD 容量与速度，VRAM 至少需容纳模型激活专家；模型、代理和平台支持可能有限，且自动内核调优可能耗时。

---

## 每周趋势 #6 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 95,417 · 本周 +3,418 · TypeScript · AGPL-3.0

**定位：** 一个开源实时全球态势感知仪表盘，聚合新闻、冲突、航运与市场数据，面向需要一屏看懂全球动态的分析者与运维者。

World Monitor 把来自多个有来源标注的新闻与 OSINT 源、实时冲突、海运航线、航空、市场、网络与气候等层叠成一张单一地图，用于统一态势感知。它提供 Web 免费仪表盘、Tauri 桌面端、终端仪表盘（npx worldmonitor）与 CLI，并内置 MCP 服务器与 REST API 接口；自托管可用 Docker 运行，数据与本地 AI 依赖你自己的密钥或 Ollama 等兼容端点。免费版与 Pro 的差异主要体现在层级、自定义看板、告警与 MCP 调用额度。

**核心能力与机制：**
- 以单一实时地图整合新闻与 OSINT、冲突、海运、航空、市场、网络与气候等多层数据。
- 提供 Web、Tauri 桌面端、终端仪表盘与 CLI 多种使用形态，并内置 MCP 服务器。
- 自托管可用 Docker 部署，可用 Ollama 或 OpenAI 兼容端点接本地 AI；免费版含缓存摘要与浏览器端 Transformers.js。

- **技术生态**：TypeScript / Docker / MCP / REST API / Ollama / Transformers.js
- **上手参考**：可直接打开 worldmonitor.app 免费使用（无需注册）；也可运行 npx worldmonitor 查看终端仪表盘，或用 Docker 自托管并配置你自己的数据与 LLM 密钥。
- **适合人群**：适合地缘政治、市场与基础设施监控爱好者、分析师及需要自托管数据与 AI 的团队；建议重点看自托管 Docker 配置、数据源/密钥要求，以及免费版与 Pro 的 MCP 与 AI 额度差异。
- **客观备注**：免费与自托管的 AI、告警与 MCP 能力受限，商业/API 调用需付费；自托管需自备数据源与 LLM 密钥，AGPL-3.0 也需遵守相关条款。

---

## 每周趋势 #8 · [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) · `连续上榜`

⭐ 3,764 · 本周 +940 · TypeScript · MIT

**定位：** MiniMax 的开源 agentic coding harness 与本地运行时，提供终端 TUI、无头 CLI、TypeScript/Python SDK 与 ACP 服务器，面向开发者在低 token 与注意力成本下完成编码任务。

MiniMax Code（mcode，v0.8.5）把交互式终端编码代理与进程内 agentic 运行时结合：可交互终端 TUI、CI 用 `mcode exec` / `exec review` 无头模式，以及 Node.js、Python SDK 与 ACP 编辑器服务器。它支持 MiniMax Token Plan 或自带 API key（OpenAI、Anthropic、Gemini 四协议），并提供 Bunny 多工作行协调器、QuickJS WebAssembly 工具编排与上下文压缩等机制，目标是用更少 token 完成同等质量的编码工作。

**核心能力与机制：**
- 默认开启 QuickJS WebAssembly 沙箱中的 `run_code`，让 agent 批量并行调用 read、grep、glob、web_fetch，过滤大输出后返回紧凑结构化结果，减少逐工具调用往返。
- Token 预算自动压缩与 BYOK 提示缓存前缀复用，保留可复制命令与已排除死路；`/context`、`/compact`、`/fork`、`/rewind` 可检查和重塑历史。
- Bunny 协调器用 SQLite 工作状态台账、分段压缩和并行 Spaces、委派 Assignments、`/library` 交付物浏览器，支持多工作线协作。
- 报告称在 230 个任务、八种编码 harness 对比中，MiniMax Code 以约 57% 更少 token 达到 Claude Code 前沿质量，且无 harness 在更少 token 下得分更高。

- **技术生态**：TypeScript / Python / QuickJS WebAssembly / SQLite / MCP / ACP
- **上手参考**：README 提到可下载 MCode 或安装 CLI，并使用 MiniMax 账号/Token Plan 或自带 API key 运行；具体安装命令在截取的 README 中未给出。
- **适合人群**：适合关注编码代理成本、CI 自动化与多编辑器集成的开发者；建议重点看运行时架构、PTC/上下文工程文档，以及 230 任务与八 harness 的 token 成本对比测试。
- **客观备注**：依赖 MiniMax 账号/Token Plan 或第三方 API，token 与推理成本可能随任务变化；Bunny 仍为 Preview，功能与平台适配可能不完整。

---

## 每周趋势 #9 · [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) · `连续上榜`

⭐ 24,099 · 本周 +952 · Python · MIT

**定位：** 卡兹克开源的 AI Skills 合集，面向 Claude Code、Codex 等 40+ 支持 Agent Skills 标准的 Agent，提供多模型协作、目标定义、磁盘清理、资讯查询等可直接加载的结构化指令。

这是一个把作者日常用到的七个 AI Skill 打包开源的仓库，每个 Skill 都是遵循 Agent Skills 开放标准的结构化指令集，配套脚本与资料，Agent 能直接加载使用。覆盖多模型协作（agent-cast）、把模糊想法定义成可长程执行的目标（leader）、整机磁盘扫描与清理建议（storage-analyzer）、查询 AI HOT 资讯（aihot）、对齐项目文档与规则审计（neat-freak）、产品/公司/概念研究报告（hv-analysis）、模仿作者口吻写作（khazix-writer）。安装后可按需调用，运行形态为在 Claude Code、Codex 等 Agent 里通过自然语言触发，部分能力依赖 Agent 的读写与联网权限。

**核心能力与机制：**
- agent-cast 让主助手随时调用本机其他 AI 工具独立出方案、审改动或在独立目录干活，默认零外部依赖，仅需 Python 3.9+
- 内置 15 个工具的自动识别与调用，包括 Codex、Claude Code、Gemini CLI、Kimi Code、CodeBuddy 等，首次自动扫描已装命令行工具
- leader 把模糊需求变成目标任务书并粘进 /goal，让 AI 自己拆任务、调工具、验证与重试，跑数小时到整夜
- storage-analyzer 一句话扫描 Mac/Windows/Linux 整机磁盘，三色分级给清理决策，网页一键移废纸篓

- **技术生态**：Python 3.9+ / Agent Skills 开放标准 (agentskills.io) / Claude Code / Codex / Gemini CLI / Cursor 等 40+ Agent / MCP/ACP 协议（agent-cast 通过 ACP 接入部分工具） / Claude Code 插件市场 / Codex 插件 / MIT 许可
- **上手参考**：在支持 Agent Skills 的工具中直接说：帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast（把路径换成想装的 Skill），Agent 会自行 clone 到对应目录；也可按 Claude Code /plugin marketplace add KKKKhazix/khazix-skills 后 /plugin install，或用 codex plugin marketplace add 安装。
- **适合人群**：适合常用 Claude Code、Codex 等 Agent 做编程与长程任务的开发者，尤其想让多模型互审、把目标交给 AI 跑数小时。进仓库可重点看 agent-cast 的工具识别与隔离说明、leader 的目标七问与 /goal 配合，以及各 Skill 的 README 与配套脚本。
- **客观备注**：agent-cast 只读场景靠提示约束加事后比对目录，非系统级硬隔离，别用于审来历不明的外部代码；扫盘、联网调研、生成文件需 Agent 具备读写与上网权限，纯网页聊天框不可用。

---

## 每周趋势 #11 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 273,942 · 本周 +4,257 · Python · Other

**定位：** Nous Research 推出的自我改进 AI 代理，能从经验创建并优化技能，跨会话记忆与用户建模，适合终端与多平台使用。

Hermes Agent 是 Nous Research 开发的自主 AI 代理，核心是闭环学习：完成复杂任务后自主生成技能，技能在使用中自我改进，并通过定期提示维持记忆；它用 FTS5 会话检索加 LLM 摘要实现跨会话回忆，用 Honcho 进行对话式用户建模。运行形态上提供带多行编辑、斜杠命令补全与流式工具输出的终端 TUI，也可经单个网关进程接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台，并内置 cron 调度、自委托子代理与多终端后端。模型可切换至 Nous Portal、OpenRouter、OpenAI 或自定义端点，不改代码。

**核心能力与机制：**
- 内置学习循环：复杂任务后自主创建技能，技能在使用中自我改进，并主动积累与持久化知识。
- 支持 Telegram、Discord、Slack、WhatsApp、Signal 与 CLI，统一由单个网关进程处理，含语音备忘录转写与跨平台会话延续。
- 提供本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等六种终端后端，可隔离子代理并行处理工作流。
- 内置自然语言 cron 调度，可向任意平台交付每日报告、夜间备份与周度审计等无人值守任务。

- **技术生态**：Python / Terminal TUI / FTS5 / Docker / SSH / Telegram/Discord/Slack/WhatsApp/Signal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermes-agent.nousresearch.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天。
- **适合人群**：适合希望在服务器或云环境运行长期代理、并希望代理随使用积累技能与上下文的开发者。建议重点查看学习循环与记忆机制文档、六种终端后端的差异，以及模型与子代理配置。
- **客观备注**：依赖第三方模型服务或自定义端点，成本与可用性受模型与基础设施影响；多平台与沙箱后端配置复杂，README 未说明全部功能的成熟度与许可细节。

---

## 每周趋势 #12 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `连续上榜`

⭐ 8,025 · 本周 +2,461 · C++ · MIT

**定位：** 面向 NVIDIA Blackwell GPU 的本地大模型推理引擎，支持 MoE 专家放入系统 RAM，并兼容 OpenAI 与 Anthropic API。

Basalt 是面向 NVIDIA Blackwell（sm_120，含 DGX Spark/RTX Spark 的 sm_121）本地运行的大语言模型推理引擎，支持 Linux x86-64 与 Windows x64，以及 Arm64 设备。模型权重可放入 GPU 显存，放不下的 MoE 专家可放系统 RAM，甚至可跨多张 GPU。它提供服务器形态，兼容 OpenAI 和 Anthropic API，并附带 doctor 诊断、serve 启动与 benchmark、vision 等工具。

**核心能力与机制：**
- 面向 Blackwell GPU 优化的本地推理引擎，可在 Linux x86-64、Windows x64 以及 DGX Spark/RTX Spark 的 Arm64 集成 Blackwell 上运行。
- 支持将模型中放不进 VRAM 的 MoE 专家放到系统 RAM，并可选用更多 GPU，适合大模型本地部署。
- 服务器同时兼容 OpenAI 和 Anthropic API，便于接入现有客户端；README 还列出多个模型与量化/配置示例。
- 提供 basalt doctor 诊断驱动、GPU、cuBLAS、Python 包等缺失项及修复提示，serve 启动前也会做同类检查。

- **技术生态**：C++ / NVIDIA Blackwell GPU / CUDA 13 / cuBLAS / OpenAI API / Anthropic API / CMake / Ninja / uv
- **上手参考**：从 Release 解压预构建包，进入目录用 uv sync 建立 Python 环境；或克隆源码后运行 cmake --workflow --preset release 构建。然后用 basalt doctor 检查环境，再用 basalt serve --config basalt_config.json 启动服务。
- **适合人群**：适合需要在本地 Blackwell GPU 上运行大模型、尤其是 MoE 模型的开发者和爱好者。建议重点看平台兼容与构建文档、模型量化包配置，以及 doctor/serve 的实际表现。
- **客观备注**：仅支持 NVIDIA Blackwell 及特定 CUDA/驱动环境；预构建 Linux 包要求较新 glibc/libstdc++，部分系统需源码构建或容器；依赖 CUDA 13/cuBLAS 运行环境。

---

## 每周趋势 #13 · [hindsightai/hindsight](https://github.com/hindsightai/hindsight) · `连续上榜`

⭐ 74,537 · 本周 +6,103 · Python · MIT

**定位：** 面向 AI Agent 的记忆系统，让智能体随时间学习而非只回忆对话，替代 RAG 与知识图谱的记忆方案。

Hindsight 是一个面向 AI Agent 的记忆系统，核心目标是让智能体随时间学习，而不只是回忆对话历史。它区别于以对话回放为主的记忆方案，也试图弥补 RAG 和知识图谱的不足，主打长期记忆任务表现。产品可作为服务端运行（Docker 启动 API 与 UI 端口），也提供 Python 嵌入式模式、LLM 包装器、MCP 服务器及多平台集成，便于接入现有 Agent 与编码助手。

**核心能力与机制：**
- 定位为让 Agent 学习的记忆系统，强调长期记忆与随时间积累，而非单纯对话历史回放。
- README 称其在 LongMemEval 长期记忆基准上达到最先进性能，并称基准结果经弗吉尼亚理工与华盛顿邮报等复现。
- 支持 25+ LLM 提供商与本地/网关/订阅接入，可通过 Docker 运行 API 与 UI，也支持 Python 嵌入式无服务器模式。
- 提供 retain / recall / reflect 三类操作、observations、mental models 与 pages、decision models、banks 等记忆概念，便于构建分层记忆。

- **技术生态**：Python / Docker / PostgreSQL / LLM 集成 / MCP / MIT 许可
- **上手参考**：导出 OPENAI_API_KEY，运行 docker run 镜像 images.hindsight.ai/hindsight:latest 并映射 8888 与 9999 端口；API 见 localhost:8888，UI 见 localhost:9999。也可按 README 使用外部 PostgreSQL compose 或 Python 嵌入式方式。
- **适合人群**：适合正在给 Agent 补充长期记忆的开发者与团队，尤其关注对话历史之外的学习与知识组织。建议重点看 LongMemEval 基准与实测延迟/成本、存储与部署文档，以及与 RAG/知识图谱的对比说明。
- **客观备注**：README 称多数分数为自报、仅部分经第三方复现；使用外部 LLM 可能带来 API 成本与供应商依赖，部署与存储配置较复杂。

---

## 7天新星 #1 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `连续上榜`

⭐ 25,859 · 7天新星 · Python · MIT

**定位：** 一款免费开源的语音+屏幕桌面代理，支持 macOS、Windows、Linux，可接任意 LLM 模型，边说边操作。

Freefall 是一个语音与屏幕驱动的桌面代理：它实时流式传输屏幕与语音，边说边开始操作，并把快速判断交给快速决策模型，复杂规划交给大模型。它可接 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地模型，macOS 版成熟，Windows/Linux 处预览阶段；macOS 需 14+ 且 Apple silicon，Intel Mac 不支持。

**核心能力与机制：**
- 实时流式传输屏幕与语音，边说边行动，快速判断交给快速决策模型，复杂规划交给大模型。
- 支持 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地机器上的模型，模型可自由选择。
- 首次打开提供无模型、无密钥的 dry run，先在真实屏幕上规划步骤并显示将在哪里操作，不实际点击；Demo 脚本模型无需密钥和网络。
- macOS 安装前用一行脚本校验 SHA-256 再安装，无需 sudo；未签名，首次打开需在系统设置中点 Open Anyway。

- **技术生态**：Python / macOS / Windows / Linux / OpenAI / Anthropic
- **上手参考**：macOS 可执行：curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh（会校验 SHA-256 并安装，无需 sudo）。也可从源码克隆、安装 Command Line Tools 与 Python 3.11+/uv，运行 make app 并打开 app/build/Freefall.app。
- **适合人群**：适合想用语音控制电脑、希望接入任意 LLM 且重视开源与隐私可控的开发者。进仓库可重点看安装与权限流程、模型/密钥与数据外发说明，以及 macOS 权限与 readiness.json 诊断。
- **客观备注**：Windows/Linux 仅预览；macOS 未签名，首次打开需手动允许；依赖所选模型 API 或本地服务，密钥与屏幕/语音数据外发需自行审查。

---

## 7天新星 #2 · [saadkamal/opensky](https://github.com/saadkamal/opensky) · `连续上榜`

⭐ 4,811 · 7天新星 · JavaScript · MIT

**定位：** 一款免费开源的 AI 桌面代理，支持 macOS、Windows、Linux，能用语音或文本操控电脑打开应用、点击、滚动与输入。

Opensky 是一个桌面端 AI 代理，基于 Electron 构建，面向普通用户和开发者，用自然语言或语音控制桌面：可打开应用、定位按钮、点击、滚动并跨窗口输入。它支持 ChatGPT、Gemini Live，也可用自有 API 键；可选本地模式，用 Ollama 和 Whisper 离线运行。macOS 与 Windows 安装后语音可用，Linux 需自行配置 Whisper。相比 OpenAI Skydive，它主打开源、免费与隐私可控。

**核心能力与机制：**
- 用自然语言或语音指令控制桌面，可打开应用、点击按钮、滚动并跨窗口输入文字。
- 支持 ChatGPT、Gemini Live，也可使用自有 API 键；可选 Ollama 加 Whisper 的本地离线模式。
- macOS 与 Windows 安装后语音可用，默认语音转文字在本机处理；提供 74 语言支持。
- 无需账号或 API 键也能试用：选“Decide later”后输入 label 或 open 等命令即可在本机执行。

- **技术生态**：Electron / JavaScript / ChatGPT / Gemini Live / Ollama / Whisper
- **上手参考**：从 GitHub Releases 下载 macOS、Windows 或 Linux 的安装包/AppImage，按首次启动向导设置；也可从源码构建。若不想用 AI，选“Decide later”，输入 label Hello 或 open downloads 试试。
- **适合人群**：适合想用自然语言自动化桌面操作、关注隐私与本地模型的用户。建议重点看本地模式文档、语音数据流设置，以及与 Skydive 的对比与功能边界。
- **客观备注**：语音与 AI 调用可能依赖云服务，需留意设置中谁能听到你；Linux 语音需自行配置 Whisper，且具体平台兼容与权限可能受影响。

---

## 7天新星 #3 · [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) · `连续上榜`

⭐ 3,793 · 7天新星 · Python · Apache-2.0

**定位：** ACE Music V1 Flash 是一款可在本地电脑上运行的歌曲生成工具，用一句话描述就能生成最多 10 分钟 48 kHz 立体声歌曲，并比播放更快地流式输出。

ACE Music V1 Flash 是 ACE Music v1 中面向本地推理的版本，主打本地运行与快速生成。它基于 Qwen3.5 2B 改造为 looped transformer，并结合 DiT 与音频解码器，支持 MLX、PyTorch/vLLM 和 C++ 后端。用户可用文字和可选歌词生成歌曲，也可先生成 ABC 记谱的旋律与和弦，再编辑后续生成或覆盖已有歌曲；程序可作为桌面应用、网页、命令行、带 HTTP API 的后台服务或 agent skill 使用。

**核心能力与机制：**
- 单个提示词可生成最多 10 分钟、48 kHz 立体声歌曲，支持 30 种语言演唱或纯器乐，并可附加歌词。
- 首段音频可在 RTX 5090 上 4.4 秒、M5 Max 上 10.7 秒出现；3 分 40 秒歌曲可在 55 秒完成。
- 可先生成并编辑 ABC 记谱的旋律与和弦，调整音域、移调或覆盖指定歌曲；还能预览并编辑包含描述、语言、速度、调、拍号和时长的 JSON 计划。
- 支持 Apple silicon、NVIDIA、AMD、Vulkan 和 CPU，最低可用 8 GB 笔记本 GPU；同一程序同时提供桌面、网页、CLI、HTTP API 与 agent skill 形态。

- **技术生态**：Python / Qwen3.5 2B / looped transformer / DiT / audio decoder / MLX
- **上手参考**：从 GitHub Releases 下载 macOS、Windows 或 Linux 安装包，首次启动会按 GPU 选择配置并下载模型；也可在 macOS/Linux 用 curl 运行 install.sh，或在 Windows 用 PowerShell 运行 install.ps1，然后执行 acemusic run --example 009 -o duet.flac 或传入歌曲描述与歌词文件生成音频。
- **适合人群**：适合希望在本地生成、编辑和覆盖歌曲的音乐创作者、开发者和本地 AI 爱好者；建议重点看安装与硬件要求、架构说明、评测结果，以及 CLI/HTTP API 与桌面应用之间的差异。
- **客观备注**：本地生成需较大磁盘与 GPU 内存，首次启动需下载模型；性能与首字时长受硬件、后端和精度影响，且依赖开放模型与本地推理环境。

---

## 7天新星 #4 · [anomalyco/blood](https://github.com/anomalyco/blood) · `连续上榜`

⭐ 2,388 · 7天新星 · 未知语言 · MIT

**定位：** Blood 是一门零 unsafe 的系统编程语言，带类型化效果与值语义，并自举编译器；目前先提供五款纯 Blood 实现的 CLI 工具。

Blood 面向系统编程，主打零 unsafe、类型化效果（needs/fails 声明所需服务与可能失败）以及词法所有权与值语义，目标是生成无 GC 的快速原生二进制。其编译器采用增量、按定义寻址的设计，类型检查、所有权验证与受影响测试可在毫秒级重跑。README 显示完整编译器与标准库源码尚待发布；当前可用的是一批 macOS/Linux（Windows 通过官网）的纯 Blood CLI 替代品：bgrep、bfd、bdu、bjq、bawk。

**核心能力与机制：**
- 零 unsafe：编译器、标准库及五款 CLI 工具均用无 unsafe 块的 Blood 编写。
- 类型化效果与能力：函数用 needs/fails 声明所需服务（如 Fs、Net、Tasks、Arena）与可抛错误。
- 值语义与词法所有权：无垃圾回收，内存使用可预测，生成原生二进制。
- 增量按定义寻址编译器：程序按定义存储，类型检查、所有权验证与受影响测试可毫秒级重跑。

- **技术生态**：Blood 编程语言 / 系统编程 / CLI 工具 / 自举编译器 / 类型化效果 / MIT 许可
- **上手参考**：可用 Homebrew 安装全部工具：brew install anomalyco/tap/blood-tools（macOS arm64 与 Linux）；也可单独安装，如 brew install anomalyco/tap/bgrep。README 另提供各工具的 curl 安装脚本。
- **适合人群**：适合关注系统编程语言、零 unsafe 与效果类型，以及 CLI 性能/内存优化的开发者。进仓库可重点看编译器与标准库源码发布计划、五款工具的对比基准与安装/兼容性文档。
- **客观备注**：完整编译器与标准库源码尚未发布，当前主要依赖官网提供的预构建 CLI 工具；性能数字来自 README 对比，需自行验证平台与场景。

---

## 7天新星 #5 · [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) · `连续上榜`

⭐ 2,309 · 7天新星 · Objective-C · GPL-3.0

**定位：** Hotd0g 是 iOS 15.0 至 27.3（RC）的沙箱逃逸 0day，能读取/写入移动应用容器下的指定目录，绕过沙箱限制访问系统文件。

Hotd0g 利用 iOS 沙箱与 FileProvider 书签解析机制的缺陷：通过 `siriactionsd` 的 `VCVoiceShortcutManagerAccessWrapper resolveBookmarkData:completion:` 解析调用方提供的书签数据，该方法未使用其他接口的 VCAccessSpecifier 访问检查，导致可解析指向任意路径的书签并获得沙箱扩展。作者将其与 `PhotosFileProvider` 的另一个漏洞链式利用，提升了影响范围，可访问 `/private/var/mobile/Containers`、`/private/var/mobile/Media`、`/private/var/mobile/Library` 及其下移动应用数据，但排除 Keychain、TCC 和实时 Health。README 称其为 0day，待修复后会更新。

**核心能力与机制：**
- 利用 `siriactionsd` 的 `resolveBookmarkData:completion:` 解析书签并返回 `FPSandboxingURLWrapper`，该路径缺少 `allowFileBookmarksAccess` 检查。
- 书签中的 FileProvider 标识可指定提供方、域和文件，作者据此指向目标路径，结合沙箱扩展访问文件。
- 与 `PhotosFileProvider` 的另一个漏洞链式利用，显著扩大可读写范围，覆盖移动应用容器、Media 和 Library 下数据。
- README 说明其为 iOS 15.0 至 27.3（RC）的 0day，且排除 Keychain、TCC 和 live Health。

- **技术生态**：Objective-C / iOS / 沙箱逃逸 / FileProvider / NSURL bookmark / XPC
- **适合人群**：适合关注 iOS 安全、漏洞链与系统沙箱机制的研究者和开发者；建议重点看 README 中 `siriactionsd` 书签解析流程、`PhotosFileProvider` 漏洞如何链式，以及受限目录与排除项的说明。
- **客观备注**：README 称其为 0day，可能仅限特定 iOS 版本且依赖系统组件；利用涉及沙箱逃逸，存在合法性与安全风险，且 README 信息不完整。

---

## 7天新星 #6 · [lymvista/DeskDive](https://github.com/lymvista/DeskDive) · `新上榜`

⭐ 2,271 · 7天新星 · Rust · Apache-2.0

**定位：** 一款约17MB的Rust桌面自动化工具，用本地毫秒级屏幕捕捉和点击，配合DeepSeek、Gemini Live、Ollama或任意OpenAI兼容模型，实现跨平台GUI操作。

DeskDive是一个开源桌面代理，通过本地X11/Wayland屏幕捕捉和输入模拟，让AI模型查看屏幕并执行点击、表单填写等操作。它编译为单一约17MB Rust二进制，无Electron或Chromium壳，捕捉与点击延迟很低；支持语音或文本指令，也可通过MCP接入Claude Code、Codex、Cursor、OpenCode。提供本地确认按钮和随时人工接管，适合跨应用桌面任务与浏览器调试。

**核心能力与机制：**
- 单一约17MB Rust原生二进制，无Electron或Chromium壳，Linux、Windows与macOS均可运行。
- README称1080p捕捉p50为5.74ms、实桌面点击与紧急停止约10.74ms，完整桌面控制循环约49ms/步。
- 支持DeepSeek、Gemini 4 Live、Ollama、本地GPU模型及任意OpenAI兼容API，并可通过deskdive mcp接入编码代理。
- 可离线运行Ollama与本地Whisper STT，屏幕帧与音频不离开机器；破坏性点击可置于本地Confirm门控，并可随时用鼠标键盘暂停。

- **技术生态**：Rust / MCP / Ollama / DeepSeek / Gemini Live / OpenAI-compatible API
- **上手参考**：可直接运行安装脚本：Linux/macOS用curl .../install.sh | sh，Windows用PowerShell的irm .../install.ps1 | iex；也可从源码用Rust 1.89+执行cargo install --locked --git https://github.com/lymvista/DeskDive，或下载v0.3.0发布包。
- **适合人群**：适合需要让AI操作桌面、浏览器或跨应用表单的开发者与自动化用户。建议重点看MCP接入、离线模型配置、Linux X11/Wayland与macOS权限文档，以及README中的基准测试与安全门控设计。
- **客观备注**：README未提及商业定价与完整平台成熟度；Windows首次运行未经Authenticode签名，可能触发SmartScreen，需校验SHA256或选择运行。Linux主要测试X11，Wayland与macOS权限配置需按文档处理。

---

## 7天新星 #7 · [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) · `连续上榜`

⭐ 2,197 · 7天新星 · C++ · MIT

**定位：** 一个 C++ 3D 动画风格库：630 个短片与 15 部长片，提供可编辑代码与配方，供开发者或 AI 代理快速生成、改写 3D 场景。

该项目把 3D 动画场景写成 C++ 代码，每个风格附带六秒短片、视觉配方与生成代码；更长的 15 部电影则包含多镜头、摄像机与配乐。用户可在在线浏览器或离线库中找样式，复制配方交给 AI 代理，再让代理改写 C++、渲染预览、组合成 MP4 并返回可编辑源码。核心价值是“场景即代码”，便于调整单个动作时保留其余镜头。

**核心能力与机制：**
- 收录 630 个动画风格，每个风格含六秒短片、短配方与生成该效果的 C++ 代码。
- 提供 15 部更长电影，含多镜头、摄像机移动与配乐；如《Night Shift》合计 23 分 44 秒。
- 配套 Code to Video (C++) 技能与风格库，代理可选风格、改写场景、渲染预览并输出 MP4 与可编辑 C++。
- 支持从现有片段复制配方，或基于已有风格代码改编到新故事；README 示例包括夜市、渡轮倒影等场景。

- **技术生态**：C++ / 3D 渲染 / 动画 / AI Agent / 编程代理 / MP4 视频输出 / MIT 许可
- **上手参考**：克隆或访问仓库，阅读 AGENTS.md 与 skills/code-to-video-cpp/SKILL.md；可用 README 提示词让代理选风格、改编 C++、渲染并生成 MP4。也可在线浏览器复制配方，或下载离线库（1.1 GB）与技能包（33 MB）。
- **适合人群**：适合想用 C++ 做程序化 3D 短片、或让 AI 代理生成动画的开发者与创作者。建议重点看 AGENTS.md、Code to Video 技能、风格配方与多镜头电影的代码/渲染流程，并对比不同风格的可编辑性与渲染成本。
- **客观备注**：依赖本地 C++ 渲染与代理工作流，README 未给出具体运行时、硬件或耗时要求；部分素材含第三方版权材料，分发需注意许可与排除条款。

---

## 7天新星 #8 · [azakhary/humanoit](https://github.com/azakhary/humanoit) · `新上榜`

⭐ 1,612 · 7天新星 · JavaScript · MIT

**定位：** 面向3D角色创作者的开源浏览器编辑器，集成人脸身体雕刻、strand发型修剪与布料服装设计，解决多App切换的创作流程。

Humanoit 是一个在浏览器中运行的开源3D角色编辑器，把MetaHuman式人脸身体控制、Ornatrix式发丝修剪和Marvelous Designer式图案服装设计整合到一个项目里。用户可在Chrome/Edge中雕刻表情、修剪单根发丝、绘制2D图案并模拟布料垂坠，再调整比例复核合身度。运行需Humanoit Companion辅助准备角色文件并可选运行布模拟，编辑器本地启动，项目可导出为GLB、OBJ、CSV等。

**核心能力与机制：**
- 在Face → Sculpt中开启Markers，拖动鼻尖并按Shift调整深度，可直接雕刻面部表情。
- 在Hair → Hairstyle选择发型，进入Strands → Tint给发丝上色，点击单根发添加彩色条纹。
- 在Clothing → Library添加衣物，编辑服装面板图案并模拟布料垂坠，随后调整角色比例复核合身度。
- 支持导出可编辑项目、绑定角色GLB、动画rig、中性GLB、OBJ、测量CSV和视口PNG。

- **技术生态**：JavaScript / Node.js 22.12+ / 浏览器编辑器 / Humanoit Companion / GLB/OBJ导出 / 布料模拟
- **上手参考**：需Node.js 22.12或更新；在仓库根目录执行 npm ci 和 npm run dev，打开 localhost:5848/editor。首次启动需运行Humanoit Companion并连接、下载首批文件（约186MB），无需AI账户。
- **适合人群**：适合需要在浏览器内完成角色造型、发型和服装设计的3D创作者与开发者。建议重点看docs/editor.md的编辑指南、docs/companion.md的本地运行说明，以及导出格式与资产许可。
- **客观备注**：需Humanoit Companion支持且仅在桌面Chrome/Edge运行；首次下载约186MB文件及可能缺失工具，布料模拟等功能依赖可选模型与求解器。

---

## 7天新星 #9 · [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) · `新上榜`

⭐ 1,524 · 7天新星 · JavaScript · MIT

**定位：** 一款 iOS 代理工具模块，把 Siri 的问答与画图接管到你自己的大模型，无需自建服务器。

它通过 Surge、Loon、Quantumult X、Stash、Shadowrocket 等 iOS 网络代理工具的模块/插件/远程重写/覆写，拦截并改写 Siri 的通用问答与画图请求，转发到你配置的模型与密钥。写作工具的「撰写」和视觉智能也可单独开关，关闭时交给千问。支持 Grok、Claude、GPT、Gemini、DeepSeek，以及 OpenAI 兼容和 Claude 格式中转，还能自定义服务商；部分模型可联网搜索并附来源卡片，Gemini、ChatGPT、Grok 可基于照片或已生成图片改图。配置在 iOS 设置 → 千问 → 反馈与申诉 打开的浏览器面板中修改。

**核心能力与机制：**
- 无需服务器：通过 iOS 代理工具的模块/插件/远程重写/覆写，把 Siri 问答和画图请求转发到用户自己的大模型与密钥。
- 多模型与格式：支持 Grok、Claude、GPT、Gemini、DeepSeek，以及 OpenAI 兼容和 Claude 格式中转，并可添加自定义服务商。
- 联网搜索与改图：Grok、ChatGPT、Gemini、Claude、DeepSeek 等可开启联网搜索并显示来源卡片；Gemini、ChatGPT、Grok 可基于照片或刚画的图改图。
- 可拆分功能：写作工具「撰写」和视觉智能可单独开关，关闭时原样交给千问。

- **技术生态**：JavaScript / iOS 代理工具（Surge / Loon / Quantumult X / Stash / Shadowrocket） / MITM 与证书信任 / OpenAI 兼容 API / Claude 格式 API / WebView 引擎
- **上手参考**：先开启 MITM 并信任证书，再按工具安装：Surge/Egern 装 .sgmodule、Loon 装 .lpx、Quantumult X 导入 .conf、Stash 装覆写（需 5.0+）、Shadowrocket 装模块（需 2.2.78+）。然后打开 iOS 设置 → 千问 → 反馈与申诉，浏览器打开设置面板配置模型、密钥、提示词与开关。
- **适合人群**：适合希望用自家大模型替代 Siri 问答/画图、并配置多模型与中转的 iOS 用户。进仓库可重点看 docs/USAGE.md 的参数、画图与自定义服务商说明，以及各代理工具的模块/覆写写法和真机测试记录。
- **客观备注**：依赖用户自行配置的 MITM、证书与各代理工具版本；需自备模型服务或 API 密钥，部分平台/工具真机验证不完整，且仅供学习交流。

---
