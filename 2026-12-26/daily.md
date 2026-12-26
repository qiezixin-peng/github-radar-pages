# GitHub 每日趋势总榜 · 2026-12-26

> 数据来源：GitHub 每日趋势 15 + 每周趋势 10 + 7天新星 5（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 18,054 · 今日 +950 · Python · MIT

**定位：** 面向个人的 AI 新闻雷达，聚合 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经等多源信息，按自定义画像评分、去重并生成中英双语每日简报。

Horizon 是一个用 AI 构建的个人新闻聚合与精读工具。它从多个信息源抓取内容，按用户设定的处理画像（如科技新闻、工程深度、财经、AI 创作者、飞行模拟）进行 0–10 分评分与阈值过滤，再做主题去重、配额平衡，最后补充历史简报上下文、网页背景和社区讨论，生成结构化 Markdown 简报。可通过 CLI 运行完整流程，也可通过 MCP 接入 AI 助手按阶段调用；输出可存为 Markdown 归档、发布到 GitHub Pages，或推送到邮件、微信和 Webhook。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X（Apify）、GitHub、OpenBB、GDELT、Google News 等多源聚合，部分源可抓取评论或回复。
- 可定义自定义 0–10 评分标准与画像，设置单项分数阈值，并按画像合并同一主题的重复报道。
- 用普通 Markdown 提示词和 JSON 块定义摘要、背景、解决方案或要点，适配不同内容类型的阅读方式。
- 可调用历史简报检索、网页背景和社区讨论补充上下文，并限制总简报长度及分类或画像配额。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可参考仓库配置与文档，按 config.json 配置来源与偏好，再通过 CLI 运行完整流程，或通过 MCP 接入 AI 助手调用单个阶段。
- **适合人群**：适合希望把分散信息源聚合、按自己的阅读标准筛选并生成可定制每日简报的开发者与信息爱好者。建议重点看配置指南、处理画像文档，以及 MCP 集成与多源/多渠道的实际效果。
- **客观备注**：依赖多源抓取与 LLM 处理，部分来源需第三方服务或密钥；简报质量受源、画像与模型配置影响，需关注配额、成本与平台适配。

---

## 每日趋势 #2 · [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · `新上榜`

⭐ 77,634 · 今日 +2,375 · Dart · AGPL-3.0

**定位：** 一款手机端多平台客户端，把 DeepSeek Harness 及 Claude Code、Codex 等编码代理装进口袋，支持本地运行或远程遥控电脑。

dsh-go 是 DeepSeek Harness 及其他编码代理（如 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Qwen Code、Goose、Pi、custom ACP agents）的跨平台社区客户端，面向 Android、iOS、HarmonyOS、Windows、macOS、Linux 手机与桌面用户。核心是 Agent Hive：把多台设备上的代理放到同一蜂窝地图中，共享任务板拆分工作或独立思考，按座位设置权限并统一排队等待你的指令；也可直接用原生聊天界面与代理对话，支持 SSH 连接未安装 DSH 的机器。应用可内置 DSH 运行时（Android 含 Ubuntu、iOS 含 NodeMobile 等），桌面端自带 Node 22 与加密 LAN 网关，首次启动可选本机、远程主机或仅 Tavern。

**核心能力与机制：**
- 同一 UI 内切换使用 DSH、Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Qwen Code、Goose、Pi 和自定义 ACP 代理，并可在原生界面与官方 Web UI 之间切换同一会话。
- Agent Hive 将手机、Windows、Mac、Linux 服务器上的代理汇入一张地图，支持共享任务板拆分工作或独立思考，配合按座位权限与统一命令队列。
- 内置插件市场与 MCP 服务器管理，支持 Feishu、WeCom、DingTalk、Notion、Linear 等连接器，并可从 Codex/Claude Code 导入 MCP 配置。
- 提供全屏 Live2D 陪伴房、Porch 交换明信片与 3D Whale Island 场景，记忆保存在手机；另有语音输入、实时语音通话、交互卡片与 HTML 小应用。

- **技术生态**：Dart / Flutter / Dart / Android / iOS / HarmonyOS / Windows / macOS / Linux / DeepSeek Harness / MCP / SSH
- **上手参考**：从 GitHub Releases 或 go.chimneys.ai 下载对应平台安装包：Android arm64 APK（8.0+，支持应用内更新）；iOS 15+ 自签 IPA；HarmonyOS 7.0+ 侧载 HAP；Windows x64 解压运行（含 Node 22 与 VC++ 运行时，扫码配对 LAN）；macOS 13+ 拖入 Applications（未公证，首次启动需在系统设置中 Open Anyway）；Linux x64 运行 AppImage 或解压 tar.gz 执行 ./dsh_go。首次启动选择 This phone、Remote host 或 Tavern only。
- **适合人群**：适合想在手机上使用编码代理、管理多设备代理任务或通过手机遥控电脑的开发者。进仓库可重点看 Agent Hive 架构、远程/SSH 接入与插件/MCP 文档，以及各平台安装与签名限制。
- **客观备注**：依赖 DeepSeek Harness 或其他代理及 API/SSH 连接，部分平台需自签或侧载，macOS 未公证；本地运行与远程配置可能涉及网络与权限开销。

---

## 每日趋势 #3 · [google-gemini/demolab](https://github.com/google-gemini/demolab) · `连续上榜`

⭐ 10,192 · 今日 +870 · JavaScript · Apache-2.0

**定位：** Gemini 团队提供的技能库，含深度研究、前端设计、视觉与视差演示，面向用 AI 编码代理构建网页与交互 demo 的开发者。

DemoLab 是 Gemini 团队收集的可复用“技能”（Skills）仓库，用于给编码代理提供设计方向、工作流与提示 guidance，避免把大量指令塞进每个提示。仓库含 deep-research（并行子代理检索、核验来源并生成带引用报告）、gemini-frontend-design（网页/应用视觉与交互设计）、nano-banana-parallax（用 Gemini 图像透明度做滚动 4K 多平面 2.5D 视差站点，并配 Node/sharp 与 Playwright 像素对比 QA）、research-visuals（把研究证据转为 HTML/SVG 图表、插图与地图）。安装后可按技能或整个插件接入常用 AI 编码助手与包管理器。

**核心能力与机制：**
- deep-research 用并行子代理独立检索、核验一手来源并综合出带引用报告，README 称在 Gemini 4 的盲测中评审偏好超过 90%。
- gemini-frontend-design 覆盖首屏、布局、配色、排版、自定义图片、文案与动效，README 称其生成设计在无技能对比中偏好 67%，对第三方设计技能 75%。
- nano-banana-parallax 结合 Gemini Nano Banana 3 原生透明度、Node.js + sharp RGBA 管线与 Playwright 像素对比 QA，做滚动驱动的 4K 多平面 2.5D 视差叙事站点。
- research-visuals 把 deep-research 的证据转为 HTML/SVG 图表、图解、插图与地图并保留原生表格；README 称在 40 课题盲测中与 deep-research 单独使用及 Mermaid 版本比较取得较高胜率。

- **技术生态**：JavaScript / Node.js / sharp / Playwright / HTML/SVG / Gemini Nano Banana 3
- **上手参考**：可用 Vercel skills CLI 单装技能，如 npx skills add google-gemini/demolab --skill deep-research；也可用 Context7 CLI 或 Antigravity 的 agy plugin install 安装整个插件。
- **适合人群**：适合用 AI 编码代理做网页、研究型 demo 与可视化的开发者。建议重点看四个技能的说明与评测数据，并按自己使用的编码助手核对安装与兼容方式。
- **客观备注**：依赖 Gemini 模型/图像能力及特定编码助手或 CLI 工作流；README 只给部分安装与评测信息，具体兼容性与成本需自行核实。

---

## 每日趋势 #4 · [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · `连续上榜`

⭐ 61,269 · 今日 +469 · Go · Apache-2.0

**定位：** 阿里开源的 AI 代码审查 CLI 工具，面向开发者与 CI 场景，结合确定性流水线与 LLM Agent 给出精确到代码行的审查意见。

Open Code Review 读取 Git  diff，通过带工具调用能力的 Agent 发送待审文件，Agent 可读取完整文件、搜索代码库并查看其他变更文件获取上下文，生成带行级精确度的结构化审查评论；另有 ocr scan 可审查整个文件，适合无明显 diff 的代码库或目录。其核心是确定性工程与 Agent 的混合：负责文件筛选、相关文件打包成子 Agent 隔离上下文、规则按文件特征匹配，保证覆盖与位置稳定；审查以 CLI 形式运行，配置模型端点即可使用。

**核心能力与机制：**
- 读取 Git diff 并由带工具调用的 Agent 审查，Agent 可读完整文件、搜索代码库并检查其他变更文件，生成行级精确的结构化评论。
- 确定性工程负责文件选择与过滤，并把相关文件打包成审查单，每个包以隔离上下文运行的子 Agent 处理，支持大变更集与并发审查。
- 内置多语言规则集，包含 NPE、线程安全、XSS、SQL injection 等检查，并匹配 OpenAI 与 Anthropic 兼容的模型端点。
- ocr scan 可对整个文件或无有效 diff 的目录进行审查，适合审查陌生代码库。

- **技术生态**：Go / LLM Agent / Tool use / Git diff / OpenAI 兼容 API / Anthropic 兼容 API / Apache-2.0
- **上手参考**：README 提到只需配置模型端点即可开始使用；具体安装与运行命令在节选中未给出，建议查看仓库 README 或官方网站。
- **适合人群**：适合需要代码审查自动化、CI 集成或大变更集稳定审查的开发者与团队；进仓库可重点看确定性流水线与 Agent 协作的架构说明、文件打包与规则匹配实现，以及 AACR-Bench 评测与对比测试。
- **客观备注**：依赖可配置的 LLM 服务，可能产生 API 费用与审查耗时；具体功能与平台支持以 README 完整内容为准。

---

## 每日趋势 #5 · [mlflow/mlflow](https://github.com/mlflow/mlflow) · `连续上榜`

⭐ 30,307 · 今日 +69 · Python · Apache-2.0

**定位：** MLflow 是开源 AI 工程平台，面向 LLM 与 Agent 团队，提供追踪、评估、提示管理与 AI Gateway，帮助调试、监控并控制生产成本与模型数据访问。

MLflow 面向 LLM 应用与 AI Agent 的开发、调试、评估与部署，覆盖可观测性追踪、系统评估、提示版本与优化，以及统一的 OpenAI 兼容 AI Gateway；也支持传统机器学习的实验跟踪、模型评估与模型注册表。它可自托管，常用 Docker、Kubernetes 或云环境运行，支持 Python、TypeScript/JavaScript、Java 等语言，并原生集成 OpenTelemetry 与 MCP。

**核心能力与机制：**
- 基于 OpenTelemetry 构建，能捕获 LLM 应用与 Agent 的完整追踪，支持任意 LLM 提供商和 Agent 框架，并监控生产质量、成本与安全。
- 提供 50+ 种内置评估指标与 LLM 评判者，也可定义自定义指标，用于跟踪质量、发现回归并防止问题进入生产。
- 提示可版本化、测试与部署并保留完整 lineage，支持用先进算法自动优化提示；AI Gateway 支持路由、限流、回退、成本控制、凭据管理、护栏与 A/B 流量拆分。
- AI Gateway 提供 OpenAI 兼容接口，统一接入多家 LLM 提供商，便于管理模型访问与调用成本。

- **技术生态**：Python / TypeScript/JavaScript / Java / OpenTelemetry / MCP / Docker/Kubernetes
- **上手参考**：可先运行 `uvx mlflow server` 启动 MLflow 服务器，再在代码中设置 tracking 地址并调用 `mlflow.openai.autolog()` 启用日志，运行应用后访问 `http://localhost:5000` 查看追踪与指标；也可用 README 提供的 setup wizard 引导接入。
- **适合人群**：适合正在构建或上线 LLM/Agent 应用、需要可观测性与评估的团队，以及希望自托管 AI 工程平台的组织。建议重点看 GenAI 追踪、评估、提示注册与 AI Gateway 文档，并对比其与现有观测/网关方案的集成成本。
- **客观备注**：主要功能依赖 MLflow 服务器或 Databricks 工作空间，以及多家 LLM 提供商/云服务；自托管与生产监控、成本控制需按基础设施和合规要求配置。

---

## 每日趋势 #6 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 171,764 · 今日 +1,962 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，帮助开发者在多平台、多框架下生成专业级界面与设计系统。

这是一个可接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等 AI 编程工具的“技能”（skill），用设计知识库辅助生成 UI/UX。v2.0 核心是 Design System Generator：根据项目需求分析，推理出推荐模式、风格、配色、字体、交互效果与需避免的反模式，并给出性能与无障碍提示；输出可直接用于设计与实现，适合希望减少设计决策随意性的开发者。

**核心能力与机制：**
- Design System Generator 能分析项目需求，生成包含版式模式、风格、配色、字体与关键效果的定制设计系统。
- 提供风格、配色、字体、效果与反模式等设计知识，帮助统一视觉语言并避免常见 AI 生成界面问题。
- 面向多个平台与框架，并可通过命令行等方式接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等工具。

- **技术生态**：Python / AI Skills / Claude Code / Cursor AI / Codex / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可按仓库与所用 AI 工具的技能/插件接入方式安装，并在提示中调用该设计技能。
- **适合人群**：适合经常用 AI 编码助手做前端/产品界面、希望获得结构化设计建议的开发者。建议重点看 v2.0 设计系统生成示例、支持的平台/框架范围，以及性能与无障碍提示的实际使用方式。
- **客观备注**：设计建议可能依赖项目上下文与具体平台支持；性能与无障碍提示提示需按实际需求验证，不能替代完整设计与合规评估。

---

## 每日趋势 #7 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 11,532 · 今日 +1,504 · Python · MIT

**定位：** 一个把任意网站逆向成类型化 API 客户端的工具：浏览或让 AI 代理操作网站，抓取网络流量并生成可用的代码客户端。

它通过浏览器访问目标网站（人工操作或 AI 代理自动操作），捕获页面实际使用的网络请求并保存为 HAR 文件，再由配置的模型读取这些流量，自动生成 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C 或 PowerShell 语言的类型化 API 客户端。运行形态主要是 CLI 工具，也提供 RAE Desktop 桌面演示；相比手动打开 DevTools、复制 cURL 并拼接客户端，它把“观察站点行为—提取接口—生成代码”流程自动化。

**核心能力与机制：**
- 输入网站和目标（如“获取 Apple 招聘全部职位”），由浏览器访问并捕获网络流量到 HAR 文件。
- 基于 HAR 生成可运行的 API 客户端，输出语言涵盖 Python、JS、TS、Go、Java、C#、PHP、Ruby、C、PowerShell。
- 支持 manual 模式（用户驱动浏览器）和 agent 模式（AI 代理自动驱动捕获），并可对已有 HAR 重新生成。
- 提供 coding agent 技能安装（npx skills add ...），让 Claude Code、Codex、Cursor、OpenCode 等代理驱动 CLI。

- **技术生态**：Python / Node.js / Playwright / Chrome DevTools MCP / HAR 文件 / LLM/模型驱动代码生成
- **上手参考**：可用 uv tool install reverse-api-engineer 或 pip install reverse-api-engineer 安装；运行 reverse-api-engineer 后输入目标，例如“fetch all apple jobs from their careers page”，浏览器打开后操作并关闭，生成 ./scripts/apple_jobs_api/ 下的客户端。也可先运行 npx skills add kalil0321/reverse-api-engineer 安装给编码 agent 用的技能。
- **适合人群**：适合希望快速把网站数据接口或自动化需求变成代码客户端的开发者；进仓库可重点看 HAR 捕获与模型生成流程、manual/agent 模式差异，以及各语言客户端生成示例。
- **客观备注**：依赖配置的模型服务可能产生成本；捕获含站点 cookies/tokens，需注意敏感数据与平台/浏览器版本要求；部分安装平台受 cryptography 依赖限制。

---

## 每日趋势 #8 · [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) · `新上榜`

⭐ 3,760 · 今日 +281 · C · MIT

**定位：** 把 Amazon Echo Dot/Show 等旧设备变成本地 Home Assistant 语音卫星，保留 Amazon 麦克处理与唤醒词，替换 Alexa 并走 ESPHome/Wyoming。

它把旧 Echo 的硬件和 Amazon 的麦克风处理、唤醒词引擎留在本地，只移除 Alexa 功能，改由一个用 C 写的小型守护进程 hassmic 运行；Home Assistant 把它当作 ESPHome 设备发现，无需 YAML 或插件。项目支持多款 Echo 型号，需先用第三方解锁/root 方式进入设备，再写入系统分区；同时可通过 Music Assistant 做多房间音乐，并涉及 Bluetooth 扬声器与代理等能力。

**核心能力与机制：**
- 保留 Echo 原生麦克风处理和唤醒词，仍能在房间内及播放音乐时听到用户，仅替换 Alexa 链路。
- hassmic 是小型 C 守护进程，Home Assistant 按 ESPHome 设备发现，避免 YAML 配置和 add-on 安装。
- 面向 Music Assistant 的多房间音乐，以及 Bluetooth 扬声器/代理等本地音频能力。
- 支持 Echo Dot 2/3、Echo 2、Echo Show 5/8、Echo Input 等多款设备；部分型号仅纸面构建或需手动安装。

- **技术生态**：C / ESPHome API / Home Assistant / Music Assistant / Sendspin / Wyoming
- **上手参考**：README 未给出可直接复制的完整安装命令；需先按对应设备页面完成第三方解锁/root 与写入系统分区，再让 Home Assistant 发现 hassmic。
- **适合人群**：适合想用旧 Echo 做本地语音卫星、并希望保留其麦克/唤醒能力的 Home Assistant 用户；重点看设备型号差异、解锁/root 风险，以及各型号的实际测试状态。
- **客观备注**：项目自述为 AI 编写、未经审计；安装会解锁 bootloader 并写入系统分区，可能导致设备变砖，且网络/防火墙配置不当可能带来风险。

---

## 每日趋势 #9 · [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) · `新上榜`

⭐ 9,662 · 今日 +83 · TypeScript · MIT

**定位：** DSH 官方首推的终端 TUI 插件，支持 DSH、Claude、Codex 等多种编码内核，面向开发者提供低开销的交互式 AI 编程界面。

dsh-TUI 是一个基于终端的交互式 TUI 插件，用于与 DSH 及其他编码代理内核（如 Claude、Codex）交互。它支持流式思考、并排 diff 卡片、可调整侧边面板、任务时间线、上下文条和实时 TPS 显示，并能通过 /kernel 切换后端、用 migrate 只读导入历史会话。安装后可在终端中运行，也提供无头自动化 CLI。

**核心能力与机制：**
- 支持在 DSH、Claude、Codex 之间通过 /kernel 无缝切换，并带原生品牌主题与配套界面。
- 提供流式思考、并排 diff 卡片、可调整 Ctrl+B 侧边面板（9 个内置面板）及任务时间线。
- 支持 ACP 代理（如 agy、opencode、gemini、qwen、pi）共用同一界面，并可通过 dsh-tui migrate 只读导入现有会话历史。
- 内置 Mist Blue 与 Sakura Pink 两套主题，每套含浅色、深色和 16 色 ANSI 主题，/theme 可预览。

- **技术生态**：TypeScript / React / Ink / Node.js / pnpm / Claude Code / Codex / DeepSeek
- **上手参考**：Node 需 ^24.22.3 || >=26.13.1，pnpm ≥10；执行 npm install -g @deepseek-ai/dsh @deepseek-harness-tui/dsh-tui，然后运行 dsh-tui（或 dst）。也可通过 /auth、/provider 登录或设置 DEEPSEEK_API_KEY。
- **适合人群**：适合经常在终端使用 Claude Code、Codex 或 DSH 编码代理的开发者，尤其想用统一 TUI 切换内核和管理会话。建议重点看架构与权限安全文档、后端兼容能力说明，以及 migrate 与自动化 CLI 文档。
- **客观备注**：Windows 默认配置使用 danger-full-access 且不批准审批，靠近敏感凭据或不可信代码库前需收紧权限；功能可能依赖具体代理能力与登录流程限制。

---

## 每日趋势 #10 · [pydantic/monty](https://github.com/pydantic/monty) · `连续上榜`

⭐ 10,213 · 今日 +294 · Rust · MIT

**定位：** 用 Rust 编写的安全 Python 沙箱，专为运行 AI 生成的代码设计，避免容器的延迟、复杂度与成本。

Monty 是一个由 Rust 编写的 Python 3.15 沙箱，主要用于执行 LLM 生成的代码。它不依赖容器，沙箱内没有文件系统、环境变量和网络，只有通过传入的函数和挂载点才能访问宿主资源。提供 OSS Monty（MIT 许可，可作为包安装）和托管的 Agent Sandboxes 两种形式；Python、JavaScript/TypeScript、Rust 均有安装方式。示例中模型代码调用的 nutrition 函数在宿主执行，沙箱只收到返回值。

**核心能力与机制：**
- 沙箱内无文件系统、环境变量和网络，仅通过传入的函数和挂载点与宿主通信。
- 从运行中的池启动新沙箱耗时约 1ms；托管 Agent Sandboxes 经网络约 20ms，README 对比沙箱服务约 1500ms。
- 支持 Python、JavaScript/TypeScript、Rust 绑定，并有 Go 与 Dart/Flutter 社区绑定。
- 可与 Pydantic AI 的 Code Mode 配合使用，并在 Pydantic Logfire 中托管且追踪每次运行。

- **技术生态**：Rust / Python 3.15 / Python / JavaScript / TypeScript / PyO3?（README未明确） / Pydantic AI
- **上手参考**：Python 可用 uv add pydantic-monty 安装，JavaScript/TypeScript 用 npm install @pydantic/monty，Rust 用 cargo add monty；随后按文档用 Monty 池/checkout 会话执行代码并传入 inputs 与 external_lookup。
- **适合人群**：适合需要低延迟执行 AI 生成代码的 Agent 开发者，尤其希望避免容器沙箱开销。进仓库可重点看安全模型、资源限制、Python 子集限制及与 Docker/Pyodide/WASI/沙箱服务的对比。
- **客观备注**：沙箱限制 Python 子集与资源；托管服务涉及网络与成本，且安全与兼容性需按文档和版本验证。

---

## 每日趋势 #11 · [armanlife/arman-vpn-client](https://github.com/armanlife/arman-vpn-client) · `新上榜`

⭐ 2,479 · 今日 +340 · Go · GPL-3.0

**定位：** 一款免费开源的跨平台 VPN 客户端，通过 Firefox 账号和 Fastly 基础设施转发流量，适合需要简单、无广告网络访问的用户。

Arman VPN 是一个非官方、独立的免费开源 VPN 项目，支持 Android、Windows、macOS 和 Linux，并可通过 Firefox 账号使用。流量经 Mozilla 服务器和 Fastly 基础设施，通过 HTTP/1.1、HTTP/2 和 HTTP/3 安全隧道传输；Android 版还支持 Android TV 遥控器。客户端界面简单，提供服务器延迟测试、分流路由、TLS 碎片、SOCKS5 上游代理、备份导入、加密 DNS、IPv4/IPv6/双栈与自定义 MTU 等选项，并带 Web 面板和终端管理。

**核心能力与机制：**
- 免费使用，每个 Firefox 账号每月 50 GB 流量，无广告。
- 连接 Mozilla 时使用 Firefox 自己的 TLS 指纹（uTLS），让连接看起来像 Firefox。
- 支持 HTTP/1.1、HTTP/2、HTTP/3，并可选择国家或让应用自动选最优服务器。
- 提供分流路由，可让指定站点或应用跳过 VPN；网络受限时可用 TLS 碎片、上游 SOCKS5 代理或中继服务器。

- **技术生态**：Go / HTTP/1.1 / HTTP/2 / HTTP/3 / uTLS / Fastly / SOCKS5 / Docker
- **上手参考**：Linux/macOS 可执行 `curl -fsSL https://raw.githubusercontent.com/armanlife/arman-vpn-client/main/install.sh | bash` 安装；Windows 和 Android 用户可从 README 下载页取安装包或可移植文件。Linux 服务器版另有 Core 镜像及 Web 面板。
- **适合人群**：适合希望用免费跨平台 VPN、希望通过 Firefox 账号上网的用户；进仓库可重点看服务器/中继架构、Web 面板与终端管理，以及分流、代理和绕过网络限制的实现。
- **客观备注**：非官方项目，与 Mozilla 无关；依赖 Mozilla 账号、Fastly 基础设施及 Mozilla 服务器，免费额度与可用性可能受限。

---

## 每日趋势 #12 · [thesysdev/openui](https://github.com/thesysdev/openui) · `连续上榜`

⭐ 26,010 · 今日 +354 · TypeScript · MIT

**定位：** OpenUI 是一个开源的生成式 UI 标准与全栈框架，让 LLM 按紧凑的 OpenUI Lang 流式输出结构化界面，并在 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 等多端渲染。

OpenUI 把模型输出从纯文本扩展为可渲染的 UI：开发者先定义或复用组件库，系统据此生成提示词，LLM 输出 OpenUI Lang 流，客户端解析器逐 token 解析并交由 Renderer 实时渲染，形成“组件库→系统提示→LLM→流式语言→渲染→实时 UI”的闭环。它提供框架无关的核心，以及 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 等运行时，并可通过 @openuidev/channels 在 Slack、Microsoft Teams、Discord、Telegram、WhatsApp 输出原生交互卡片；React 另有内置组件库与开箱聊天界面。README 称 OpenUI Lang 比 JSON 最多减少 67% token。

**核心能力与机制：**
- OpenUI Lang 是面向流式输出的紧凑结构化 UI 语言，模型可生成组件、布局与交互式界面，而不只是文本。
- 核心解析与提示生成库不依赖 React、Angular、Vue 或 Svelte，可服务多种前端与移动端运行时。
- 渲染器可随模型 token 到来逐步解析和显示 UI，支持渐进式更新，而等完整输出后再渲染。
- 同一输出可在 Slack、Teams、Discord、Telegram、WhatsApp 渲染为原生交互消息卡片，减少 markdown 局限。

- **技术生态**：TypeScript / OpenUI Lang / React / Vue / Svelte / Angular
- **上手参考**：执行 npx @openuidev/cli@latest create --name genui-chat-app，即可生成带流式输出、内置 UI 与 OpenUI Lang 支持的端到端示例应用；具体前置依赖与更多命令请以 README 和官方文档为准。
- **适合人群**：适合正在做 AI 助手、Copilot 或对话式产品、希望用组件库约束模型生成界面的开发者。建议重点看 @openuidev/lang-core 的解析与提示生成机制、各框架运行时差异，以及 AG-UI/LangChain 集成与聊天平台通道文档。
- **客观备注**：依赖 LLM 服务与模型输出质量，组件库和提示设计直接影响生成效果；多平台运行时与聊天通道适配可能存在差异，需按目标平台验证。

---

## 每日趋势 #13 · [BerriAI/litellm](https://github.com/BerriAI/litellm) · `连续上榜`

⭐ 66,050 · 今日 +271 · Python · Other

**定位：** 一个用 Rust 内核、Python SDK 的开源 AI 网关，把 100+ 家 LLM 厂商的调用统一成 OpenAI 格式，并带成本追踪与防护。

LiteLLM 解决多厂商 SDK、鉴权、请求格式和错误类型各不相同的调用痛点：可用 Python SDK 直接集成，也可部署中心化 Proxy Server 作为团队网关。统一接口支持 OpenAI 兼容格式，便于无改代码地切换供应商；网关提供虚拟密钥、支出追踪、护栏、负载均衡和管理后台。README 还提到 8ms P95 延迟（1k RPS 下的基准）。运行形态包括库调用、CLI 启动代理，以及通过 OpenAI 客户端指向网关地址。

**核心能力与机制：**
- 用 OpenAI 格式统一调用 100+ LLM 提供商，减少供应商特定 SDK 的切换与适配。
- 提供自托管 AI Gateway/Proxy Server，含虚拟密钥、支出追踪、护栏、负载均衡和管理后台。
- 支持聊天、响应、嵌入、图像、音频、批处理、重排、A2A、消息等多类端点。
- README 称 8ms P95 延迟（1k RPS 下），并提供 Auto Routing 按提示复杂度选模型。

- **技术生态**：Python / Rust / litellm-core / OpenAI 兼容 API / Docker / AI Gateway
- **上手参考**：可用 `uv add litellm` 安装 Python SDK 并调用 `completion`；代理模式可 `uv tool install 'litellm[proxy]'` 后运行 `litellm --model gpt-6.1-sol`，再用 OpenAI 客户端指向 `http://0.0.0.0:4000`。
- **适合人群**：适合需要统一接入多家 LLM、做自托管网关与成本/权限管理的开发者与团队。建议重点看 Proxy 快速开始、提供商插件与 Auto Routing 文档，并核对基准测试与自身延迟/成本。
- **客观备注**：依赖多家 LLM 的商业 API 与密钥，部分功能/托管或企业版可能涉及付费；README 信息有限，需自行验证基准、平台适配与许可条款。

---

## 每日趋势 #14 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `新上榜`

⭐ 7,407 · 今日 +142 · Python · MIT

**定位：** 面向 Claude Code、Codex、Grok、Antigravity 的 Agent 技能包，能把一句话请求变成 2D 游戏素材，甚至可玩的浏览器小游戏。

ASF 是一套 Agent 技能，用于生成 2D 游戏美术：角色、动作、地图，v1.0 起还能生成可在浏览器中玩的完整游戏。流程是：Agent 用你已有的图像生成路由先产出一张主图，再为每个动作生成一段视频剪辑，随后用确定性 Python 工具做抠图、对齐、循环、重定时、修复并打包，输出可用于 Godot、Aseprite 或网页游戏的素材。v1.0 还能基于画作构建 HD-2D 首领战、侧视关卡和俯视地图，每个游戏都是单个 HTML 文件，直接浏览器打开即可玩。

**核心能力与机制：**
- 先批准一张主图，再为角色每个动作生成独立视频剪辑，做软抠图、关键帧对齐、循环选择、重定时和上色锁定。
- 用确定性 Python 工具校验、抠图、注册、循环、重定时、修复和打包每个动作，面向 Godot、Aseprite 或网页游戏。
- v1.0 可生成三种可玩游戏：HD-2D 首领战、带真实纵深的侧视关卡、可行走的俯视地图，均为单个 HTML 文件。
- 修复受损动作帧：测试中 12 帧全部修复，仅重绘出问题帧；行走速度由脚部接触点测量，减少脚滑。

- **技术生态**：Python / Claude Code / Codex / Grok / Antigravity / 图像生成 / 图像转视频
- **上手参考**：README 未给出具体安装命令；可在 Claude Code、Codex、Grok 或 Antigravity 中使用该 Agent 技能，按其提示生成主图并让工具处理动作与游戏。
- **适合人群**：适合想用 AI Agent 批量制作 2D 精灵表、动作和小型可玩游戏的开发者与美术。建议重点看 v1.0 的游戏示例、提示词与路由/提供商文档，并核对图像/视频生成成本与实际输出质量。
- **客观备注**：依赖外部图像生成或图像转视频服务，可能产生 API 成本；输出质量受所选模型与路由影响，README 未说明完整安装与定价细节。

---

## 每日趋势 #15 · [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · `连续上榜`

⭐ 112,258 · 今日 +1,281 · TypeScript · MIT

**定位：** 一款开源控制平面，通过桌面、Web 与手机端统一驱动 Claude Code、Codex 等编码代理，支持远程审批与 Git 操作。

T3 Code 运行在用户机器上，作为编码代理的控制平面，提供一个快速统一界面：可在电脑上启动线程，再用手机批准下一步。它支持 Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx、GitHub Copilot 及任何 ACP 代理；可在线程中切换模型，也能让 Claude 把任务交给 Codex。采用一套服务端、多客户端架构，桌面、Web、iOS、Android 共享同一批线程；支持本地网络、Tailscale 或 T3 Connect 远程连接，并内置按线程工作树、审查 diff、提交、推送和创建 PR 的流程。

**核心能力与机制：**
- 不转售令牌，驱动用户已登录的 Claude Code、Codex 等代理及任意 ACP 代理。
- 桌面、Web、iOS、Android 客户端连接同一服务器，共享线程并可在中途切换模型。
- 支持本地网络、Tailscale 或 T3 Connect 远程访问，手机可批准代理下一步。
- 每个线程可使用独立工作树，审查 diff 后一键提交、推送并打开拉取请求。

- **技术生态**：TypeScript / Claude Code / Codex / ACP / iOS/Android / Git
- **上手参考**：桌面端可从 t3.codes/download 或包管理器安装；命令行执行 `curl -fsSL https://t3.codes/install.sh | sh` 后运行 `t3` 启动服务并打开 Web 应用；也可用 `npx t3@latest` 临时试用。需先安装并登录一个代理，如运行 `claude auth login` 或 `codex login`。
- **适合人群**：适合希望用一个界面管理多编码代理、并在手机上远程审批的开发者。建议重点看远程访问、权限模式、源控制及 ACP 接入文档，并对比其与现有桌面代理应用的体验。
- **客观备注**：依赖用户已安装并登录的代理及各自订阅；远程访问需按文档配置网络或 Tailscale/T3 Connect，移动端与平台支持可能存在差异。

---

## 每周趋势 #1 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 12,927 · 本周 +9,306 · TypeScript · MIT

**定位：** 面向编码代理的电影化启动片与动画设计技能：用自然语言创作 brief，由代理编写脚本、动画、配乐并导出可编辑源码。

Cinetic v3 是一个给编码代理用的 motion design 技能，面向产品发布、功能演示、产品更新或解释性视频。用户给出 brief 后，Studio 帮助代理写脚本、制作画面、剪辑配乐并检查导出；最终交付电影和可修改的代码。默认 1920×1080 60fps，支持指定尺寸与时长；也可通过 Codex/Claude Code 插件或 skills 安装，适合需要把创意意图转成可复现动画项目的人。

**核心能力与机制：**
- 可让代理根据发布、功能演示或解释类 brief 创作 60 秒左右的电影，并生成可编辑源码而非只给成片。
- 提供脚本排练、字体与运动基线、八种合成特效、配音/配乐试听和节奏复核等创作与检查流程。
- 支持本地渲染，工具链含 Python 3.10+、FFmpeg（libx264/ffprobe）及 numpy、scipy、skia-python、uharfbuzz、opencv-python-headless 等。
- 可参考本地片段研究节奏与动画，也可不依赖参考素材从零创作；默认横屏 1920×1080 60fps。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex 插件 / FFmpeg / Python / SKILL.md 代理技能
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio 安装独立技能；或按 README 用 Codex CLI / Claude Code 插件命令安装，再用代理执行 Studio 创作 brief。
- **适合人群**：适合想用代码生成产品发布片、演示或解释视频的开发者与创意团队。建议重点看 Studio 技能文档、examples 的编辑与剪辑示例，以及本地渲染与自定义渲染器说明。
- **客观备注**：依赖编码代理与本地渲染工具链，可能需要 FFmpeg、Python 依赖及较长生成/渲染时间；具体成本与平台适配以 README 和环境为准。

---

## 每周趋势 #2 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `连续上榜`

⭐ 12,807 · 本周 +2,137 · C++ · MIT

**定位：** 面向 AI 训练与推理的高性能分布式文件系统，利用 SSD 与 RDMA 提供共享存储，兼顾强一致性与常见文件接口。

3FS（Fire-Flyer File System）是 DeepSeek 开发的分布式文件系统，面向 AI 训练和推理的海量数据、检查点与 KV Cache 场景。它采用解耦架构，汇聚大量 SSD 与存储节点网络带宽，提供无状态元数据服务（可基于 FoundationDB 等事务性 KV 存储）和 CRAQ 链式复制以实现强一致性；同时支持 FUSE、USRBIO、native filesystem 和 blob 客户端，让应用无需学习新存储 API。README 还提到 vnext 分支新增纠删码（EC）与专用 KVCache client，可通过 chunk API 直接访问存储服务。

**核心能力与机制：**
- 解耦架构结合数千 SSD 吞吐与数百存储节点网络带宽，应用可按需访问存储，位置无关。
- 用 CRAQ 链式复制提供强一致性，并用无状态元数据服务加事务性 KV 存储简化应用逻辑。
- 提供 FUSE、USRBIO、native filesystem 和 blob 客户端，支持挂载使用与直接高性能 I/O。
- 面向推理的 KVCache 存储可替代部分 DRAM 缓存，README 报告生产环境约 100 PiB 容量与高命中率。

- **技术生态**：C++ / RDMA / SSD / FUSE / USRBIO / FoundationDB
- **上手参考**：克隆后执行 git submodule update --init --recursive；目标主机需 x86_64 的 SSE4.2/AVX2 或 ARM64 的 ARMv8-A with LSE。README 推荐 Docker 构建环境，并提到容器运行文档与多个客户端/工具文档。
- **适合人群**：适合关注 AI 基础设施、分布式存储与大规模训练/推理数据访问的开发者。建议重点看 vnext 的 EC 与 KVCache client 设计、USRBIO/FUSE 客户端，以及数据放置和容器部署文档；README 性能数据来自生产集群，复现前需注意硬件与网络条件。
- **客观备注**：主要面向大规模 AI 工作负载，依赖 RDMA 网络、SSD 集群等硬件；性能与部署复杂度较高，且 README 性能数字需在相似条件下才有参考意义。

---

## 每周趋势 #4 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 14,460 · 本周 +4,169 · Rust · MIT

**定位：** 一款本地优先、无需加入会议的 AI 笔记软件，能监听设备音频并用本地 SQLite 保存会议笔记。

anarlog 是一款面向会议的开源 AI 笔记本，定位为 Granola 的替代品。它不往通话里加机器人，而是监听本机设备音频，支持在本机转写，并把笔记存到本地 SQLite 数据库，强调隐私与 BYOK。产品是桌面应用，macOS 15+ 提供 Homebrew/DMG 安装，Windows 与 Linux 仍处 beta 阶段；转写能力取决于平台与硬件，Apple Silicon 可用 Soniqo/Apple Speech 做实时转写，内置 Whisper 模型也可在 Apple Silicon、Windows、Linux 上本地批量转写，Intel Mac 需自建转写服务或选择提供商。

**核心能力与机制：**
- 无需机器人加入会议，直接监听设备音频来记录与转写，避免侵入式参会。
- 笔记与数据保存在本地 SQLite，采用 local-first 设计，强调数据不必外传。
- 支持 BYOK，可选择自己提供的模型/服务；macOS 15+ 安装简单，Windows/Linux 为 beta。
- 提供 Apple Silicon 实时设备转写，以及可在 Apple Silicon、Windows、Linux 上用内置 Whisper 模型批量本地转写。

- **技术生态**：Rust / GPUI / SQLite / Whisper / BYOK / MCP
- **上手参考**：macOS 15+ 可执行 brew install --cask anarlog；Windows 10/11 x64 先安装 VC++ 运行时再用 winget 安装；Linux 按 Debian/Ubuntu APT、Arch PKGBUILD或其他发行版方式安装，具体以 README 与下载页为准。
- **适合人群**：适合重视会议隐私、希望本地记录与转写、替代 Granola 的用户。建议重点看本地转写与模型/提供商配置、SQLite 数据结构，以及 Windows/Linux beta 的平台兼容与限制。
- **客观备注**：Windows/Linux 仍为 beta，实时转写依赖 Apple Silicon 或特定硬件；Intel Mac 与部分平台需自建转写服务或外部提供商，可能涉及成本与配置复杂度。

---

## 每周趋势 #5 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 75,902 · 本周 +2,788 · HTML · MIT

**定位：** 面向 Claude Code 的实践手册与示例库，收集 agents、commands、skills 等配置，帮开发者从 vibe coding 过渡到 agentic engineering。

这是一个围绕 Anthropic Claude Code 的实践资料仓库，主要用 HTML 页面呈现概念表、使用指南与示例，覆盖 subagents、commands、skills、workflows、hooks、MCP、plugins、settings、memory、checkpointing、sessions、上下文管理与 CLI 启动标志等机制。README 还列出 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode 等热门功能，并指向 Boris Cherny 的推文与官方文档。它的定位不是自己实现一个新代理，而是把 Claude Code 的用法、配置与工作流整理成可查、可复制的最佳实践，适合想系统配置和组织 Claude Code 工作流的开发者。

**核心能力与机制：**
- 以概念表整理 Claude Code 的 subagents、commands、skills、workflows、hooks、MCP、plugins、settings、memory、checkpointing、sessions 等功能与对应文件或命令入口。
- 提供 .claude/agents、.claude/commands、.claude/skills、.claude/hooks、settings 与 MCP 配置等示例，便于按官方文档复制配置。
- 收录 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode 等热门用法，并链接官方文档与 Boris Cherny 推文。
- 包含 reports 文档，涉及大型 monorepo 的 skills、agent memory 等主题，帮助理解更复杂项目中的组织方式。

- **技术生态**：Claude Code / HTML / Markdown / Agents / Commands / Skills / Hooks / MCP / Plugins / GitHub
- **上手参考**：克隆仓库后阅读 README 的 How to Use 部分，按概念表找到对应 .claude 配置或官方文档；具体安装与启动命令未在节选中给出。
- **适合人群**：适合正在用 Claude Code 做 agentic coding、想配置 agents/commands/skills/hooks 与工作流的开发者；进仓库可重点看 How to Use、概念表、reports 中的 monorepo skills 与 agent memory 文档，并对照官方文档核对功能版本。
- **客观备注**：主要是文档与示例聚合，功能以 Claude Code 及官方能力为限；节选未给出安装命令，部分功能可能随版本变化，需按官方文档核对。

---

## 每周趋势 #6 · [NVIDIA/garak](https://github.com/NVIDIA/garak) · `连续上榜`

⭐ 13,239 · 本周 +2,675 · Python · Apache-2.0

**定位：** NVIDIA 出品的 LLM 漏洞扫描器 garak，面向红队与开发者，用于测试 LLM 应用是否会被诱导出幻觉、数据泄露、提示注入等不期望行为。

garak 是一个命令行工具，用于评估 LLM 及带护栏和工具的应用是否存在安全与可靠性问题。它由生成器、探针、检测器、buffs、harnesses 与 evaluators 等插件组成：生成器连接待测模型或接口，探针发送诱导性提示，检测器判断响应是否命中失败，buffs 可对提示做编码、改写或翻译，harnesses 与 evaluators 组织运行并打分。它覆盖幻觉、数据泄露、提示注入、错误信息、毒性生成、越狱等场景，支持本地模型与多种模型 API、框架及应用接口。

**核心能力与机制：**
- 内置 190 多个探针，覆盖幻觉、数据泄露、提示注入、错误信息、毒性生成、越狱等多类弱点。
- 采用生成器、探针、检测器、buffs、harnesses 与 evaluators 插件化架构，可组合测试流程。
- 支持本地 Hugging Face、Ollama、llama.cpp 模型，以及 OpenAI、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、watsonx、Replicate 等接口。
- 可测试裸模型，也可测试带护栏和工具的完整应用，支持 REST、WebSocket、LangChain Serve、Python 函数等目标。

- **技术生态**：Python / LLM 评估与安全扫描 / Hugging Face / Ollama / OpenAI 兼容 API / 插件架构
- **上手参考**：使用 python -m pip install -U garak 安装。运行 garak 时需指定目标；默认会对目标运行所有已激活探针，并使用每个探针推荐的检测器。可用 garak --list_probes 查看探针列表，也可用 --spec 指定探针或插件。
- **适合人群**：适合做 LLM 安全评估、红队测试和模型/应用上线前检查的开发者与研究人员。建议重点看生成器与探针文档、检测器评分方式，以及如何用 --spec 缩小测试范围；同时注意不同模型 API 的密钥与费用。
- **客观备注**：依赖多家模型服务或本地计算资源，可能产生 API 费用并消耗较多时间；部分探针与检测器效果可能因模型、接口和配置而异，结果需结合业务场景解读。

---

## 每周趋势 #7 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `连续上榜`

⭐ 43,731 · 本周 +3,482 · Python · MIT

**定位：** 一个用一行命令即可赋能 Agent 的个人交易 Agent，面向个人与量化交易者，集成回测、模拟交易与市场研究。

Vibe-Trading 是一个面向个人的交易 Agent 项目，主打“一句话/一命令”让 Agent 获得完整交易能力：可做行情与新闻查询、策略回测、纸账户交易，并配有研究工作区、期权与板块对比等功能。它以 Python 实现，通过 LLM/多 Agent 与 MCP 接口接入，运行形态包含 Web/桌面与 CLI，适合想用自然语言驱动研究与交易流程的用户。README 还展示了按日期比较策略收益、查看回测明细与账户历史等能力。

**核心能力与机制：**
- 用一命令赋能 Agent，覆盖行情、新闻、回测与模拟交易等完整交易流程
- 研究工作区可围绕持仓与日期区间提问，拖面板对比，并保留图表证据
- 回测与报告可区分输入区间、评估窗口与实际收益曲线日期，便于核查性能测量开始时间
- 支持纸账户成交与历史回放，可按 1×/2×/4× 放大回放账户价值与回撤

- **技术生态**：Python / LLM / AI Agent / Multi-Agent / MCP / 回测/量化金融
- **上手参考**：README 节选未给出具体安装命令；可参考仓库 Quick Start 与 Docs 页面按文档配置模型/接口并运行。
- **适合人群**：适合关注 AI Agent、量化交易与回测的开发者与个人交易者；建议重点看 Quick Start、Features、Shadow Account 以及 API/MCP 文档，并对比回测口径与纸账户表现。
- **客观备注**：README 未明确披露数据源、费用与实盘风险；使用前需核对模型/API 依赖、回测假设与模拟交易限制。

---

## 每周趋势 #8 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `连续上榜`

⭐ 37,344 · 本周 +11,506 · Rust · AGPL-3.0

**定位：** 基于 Rust 与 GPUI 的 Windows 任务管理器，替代系统任务管理器，提供快速响应、历史追踪与硬件监控。

Argus 是一个现代 Windows 任务管理器，用 Rust 直接调用 Windows 原生接口，并基于 GPUI Kit 构建原生界面，图表随屏幕刷新率连续流动。它提供进程管理、性能监控、历史回溯、文件占用、连接与端口、服务与启动项等功能，并可替换系统任务管理器响应 Ctrl+Shift+Esc。数据在本机处理，默认不含遥测与自动崩溃上报。

**核心能力与机制：**
- 页面切换与排序在空闲电脑上测量为 28–52 ms，系统任务管理器为 127–871 ms；冷启动 739 ms 对 2970 ms。
- 默认保留 30 天历史，可回看任一时刻最忙的进程；系统任务管理器性能页仅显示最近 60 秒曲线。
- 显示 CPU 温度（需开启内核传感器）、功耗、磁盘 SMART 与健康等读数，并支持文件占用、端口连接与进程检查。
- 可通过 MCP 让本机 AI 客户端只读查询进程、性能、历史、服务与启动项，默认关闭。

- **技术生态**：Rust / GPUI Kit / windows-rs / Windows 10/11 / DirectX 11 / MCP
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装与更新文档安装后即可使用；从源码构建需 Rust 1.100.0+、Node.js 26.x（或 24.x LTS）与 pnpm，并在仓库根目录用 PowerShell运行 .\start.bat。
- **适合人群**：适合希望替换 Windows 任务管理器、关注启动与切换速度、历史进程追踪及硬件读数的用户。建议重点看对比测量文档、兼容范围与硬件数据来源，以及已知问题与路线图。
- **客观备注**：需 Windows 10 22H2 及以上与 DirectX 11 设备；CPU 温度等传感器依赖内核传感器或硬件支持，部分功能可能受限。

---

## 每周趋势 #9 · [immich-app/immich](https://github.com/immich-app/immich) · `连续上榜`

⭐ 124,112 · 本周 +2,295 · TypeScript · AGPL-3.0

**定位：** 自托管照片视频管理方案，替代 Google Photos，支持多用户、相册、面部识别与搜索，提供 Web 与移动端。

Immich 是一款高性能自托管照片和视频管理服务，面向希望本地保存和管理个人媒体的用户与家庭。它提供 Web 界面和移动端 App，支持上传、查看、备份、相册、分享、标签、地图与 EXIF 信息，并内置面部识别、聚类、基于元数据/对象/面部/CLIP 的搜索等功能；后端使用 NestJS/Node.js，移动端使用 Flutter，数据与存储可按用户自定义结构。README 还提醒用户必须遵守 3-2-1 备份策略。

**核心能力与机制：**
- 支持照片和视频上传、查看、下载及本地设备备份，移动端可在 App 打开时自动备份并支持后台备份。
- 提供多用户、相册、共享相册、公共分享、合作伙伴分享、收藏、归档、标签、文件夹视图和用户自定义存储结构。
- 内置面部识别与聚类，并支持按元数据、对象、面部和 CLIP 搜索；Web 端还提供管理功能、API 密钥和 360 度图像显示。
- 支持原始格式、LivePhoto/MotionPhoto 备份与播放、离线模式、虚拟滚动、可滚动/拖动滚条以及全局地图。

- **技术生态**：TypeScript / Node.js / NestJS / Flutter / Web 应用 / 移动端 App
- **上手参考**：README 未给出具体安装命令；可参考官方文档 https://docs.immich.app/ 中的安装与要求说明部署，并可访问 https://demo.immich.app 试用（账号 demo@immich.app / demo）。
- **适合人群**：适合需要自托管照片视频管理、替代 Google Photos 或希望多用户共享的用户与开发者。建议重点看官方安装/需求文档、功能对照表，以及 Web 与移动端在备份、搜索、面部识别和存储结构上的差异。
- **客观备注**：需自行基础设施与备份；README 强调必须遵守 3-2-1 备份策略，珍贵媒体丢失风险需自行控制。

---

## 每周趋势 #10 · [anomalyco/rune](https://github.com/anomalyco/rune) · `连续上榜`

⭐ 14,679 · 本周 +2,885 · Rust · MIT

**定位：** 一款用 Rust 编写的原生 GPU 渲染 UI 框架，支持 macOS、Windows、Linux、iOS、Android 与 Web，并附带可无头渲染供 Agent 驱动的能力。

Rune 是一个原生 GPU 渲染的 Rust UI 框架，自带渲染器、文本排版、布局与弹簧动画，可面向桌面、移动端与 Web 构建应用。其特色是每个应用都能无头运行：可渲染成 PNG、导出元素树，并用脚本化输入驱动界面，便于自动化测试与 Agent 验证。开发者可用 CLI 脚手架项目、运行热重载/监听重启开发循环，并打包签名桌面应用；目前处于预发布阶段，推荐固定 git rev 并使用其 CLI。

**核心能力与机制：**
- 自带 GPU 渲染器、文本、布局与弹簧动画，面向多平台原生 UI。
- 应用可无头运行，渲染 PNG、导出元素树并用脚本输入驱动，适合 Agent 检查与自动化。
- 提供 rune CLI，支持 rune new、rune dev、rune bundle、rune check、rune doctor 等开发与打包流程。
- 零 vendored crates，且下游工作区无需 [patch.crates-io] 条目；维护者发布 30-crate 0.0.0-dev.N 开发快照。

- **技术生态**：Rust / GPU 渲染 / UI 框架 / CLI / 跨平台 / Web
- **上手参考**：可通过 cargo install --git https://github.com/anomalyco/rune --rev <rev> rune-cli 安装 CLI，再运行 rune new my-app、cd my-app、rune dev 开发；发布版为预发布，建议固定 git rev。
- **适合人群**：适合关注跨平台 Rust UI 与 Agent 可自动化验证的开发者。建议重点看 examples/hello 与示例索引、crates/rune/README.md 的依赖与无头渲染说明，以及 CLI 文档和迁移指南。
- **客观备注**：仍处于预发布阶段，需固定 git rev 并关注开发快照与平台构建要求；Windows GNU 工具链可能需额外 MinGW-w64 binutils 配置。

---

## 每周趋势 #11 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 8,208 · 本周 +1,810 · Python · Apache-2.0

**定位：** 面向 Gemini API、SDK 与模型/智能体交互的技能库，通过可加载的上下文技能补足模型知识过时与 SDK 变更带来的开发缺口。

LLM 训练知识固定，难以跟上新库发布与最佳实践演进，导致生成 API 代码时出现偏差。本仓库提供一组可安装到 AI 编码助手或包管理器中的 skills，向智能体注入与 Gemini API 开发相关的上下文。覆盖 API 开发、CLI 调用、嵌入与 RAG、实时音视频流、Omni 视频生成及 3D/视频世界模拟等场景，涉及 Python 与 TypeScript SDK。README 称评估中加入该技能后，智能体生成符合最佳实践的正确 API 代码比例提升至 Gemini 3 Flash 87%、Gemini 3.1 Pro 96%。

**核心能力与机制：**
- gemini-api-dev 技能覆盖文本生成、多轮对话、流式、函数调用、结构化输出、决策、图像/音乐/音频/TTS 及受管理智能体等 Gemini API 能力。
- gemini-api-cli 技能指导用 gemini-api CLI 调用 API，支持文本与媒体生成、文件与 YouTube 分析、转录、Deep Research、沙箱及 --jq/--body 脚本。
- gemini-embeddings-rag 技能覆盖 Gemini 嵌入与 File Search 的 RAG 构建，包括嵌入模型、检索设计、向量库、过滤器与引用。
- gemini-live-api-dev 技能面向实时双向音视频流，涵盖 Live 1/Duplex 1、WebRTC/WebSocket、临时令牌、语音活动检测、重连与实时翻译/转录。

- **技术生态**：Python / TypeScript / Gemini API / Gemini SDK / RAG / File Search / WebRTC / WebSocket
- **上手参考**：可通过 Vercel skills CLI 安装：npx skills add google-gemini/gemini-skills --list 浏览，或 npx skills add google-gemini/gemini-skills --skill gemini-api-dev 安装指定技能；README 还提及 Context7 skills CLI。
- **适合人群**：适合使用 Gemini API/SDK 开发应用、并希望让 AI 编码助手遵循最新最佳实践的开发者。建议重点看各 skill 目录、评估博客与与 Vertex AI 迁移说明，核对当前模型与 SDK 版本。
- **客观备注**：技能依赖 Gemini API/SDK 与具体模型版本，部分能力可能随服务更新或收费变化；README 显示 vertex-ai-api-dev 已迁移至其他仓库。

---

## 7天新星 #1 · [the-shop/mitnc](https://github.com/the-shop/mitnc) · `连续上榜`

⭐ 24,702 · 7天新星 · 未知语言 · Other

**定位：** MITNC-1.1 是一种 MIT 风格开源许可：除 Anthropic 等“排除方”外，商业使用、分叉与转售完全自由，并保留对其训练与数据挖掘的权利。

MITNC-1.1 把 MIT 的宽松使用、复制、修改、分发、转售权授予所有非“排除方”，同时保留文本与数据挖掘等权利，针对那些利用公开知识训练模型、却限制公开研究或对前沿模型实行邀请制 VIP 访问的实验室。排除范围按“受控集团”和行为判断，并设善意信赖、30 天整改恢复权利等机制；无需维护黑名单。README 还提供一键替换版权归属的 LICENSE 安装命令。

**核心能力与机制：**
- 许可证明确 NC 指 No Capture，而非 Creative Commons 非商业：非排除方可商业使用、分叉、再许可和转售。
- 以行为而非公司名单定义排除：受控集团训练通用模型并同时实施不对称研究限制或 VIP 门控，即丧失许可。
- 设安全港与退出机制：公开权重、必要安全/法律合规、90 天预发布红队等不触发排除；整改 30 天可恢复权利。
- 允许非排除方将代码接入任意 AI 服务自行使用，但服务仅可做临时推理、缓存和必要滥用日志，不得保留、训练、评估、基准测试或蒸馏。

- **技术生态**：MITNC-1.1 许可证 / MIT 风格许可 / LICENSE 文本 / curl / awk 安装脚本 / 开源许可合规
- **上手参考**：从项目根目录运行 README 提供的 bash 命令：下载 v1.1 LICENSE 到临时目录，用 awk 将“Copyright (c) 2026 The Shop”替换为你的姓名，再覆盖生成 LICENSE；已存在 LICENSE 会拒绝覆盖，失败下载不写入文件。
- **适合人群**：适合关注开源许可、AI 数据使用与模型访问公平性的开发者、研究者与公司。建议重点读 LICENSE 全文、排除方与受控集团定义、安全港条款，以及 1.0 到 1.1 的升级条件；法律适用前应咨询专业意见。
- **客观备注**：这是许可证而非软件工具，实际效力取决于法律解释与事实认定；排除判断涉及受控集团、训练与访问安排，存在争议和合规复杂性。

---

## 7天新星 #2 · [yetone/alma](https://github.com/yetone/alma) · `新上榜`

⭐ 4,855 · 7天新星 · Go · MIT

**定位：** Alma 是 AI agent 桌面与移动 GUI 客户端，可聚合 Claude Code、Codex、pi 等 agent 会话并支持手机远程操作。

Alma 是 herdr 的 AI agent harness 与 GUI 客户端，面向 macOS、Windows、Linux、iPhone 和 Android。它把多个 Claude Code、Codex 和 pi agent 显示为聊天，并提示哪个需要你，便于在电脑或手机上回答。它还自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地记忆。桌面端为 Go 加 Mygo 原生窗口，另有 Node.js 头端 alma-server 提供 REST/WebSocket、SQLite、AI SDK、通道、relay 和推送；iOS 与 Android 分别用 SwiftUI 与 Kotlin/Compose 实现。

**核心能力与机制：**
- 把多个 Claude Code、Codex 和 pi agent 统一显示为聊天，并提示哪个需要你。
- 支持从电脑或手机回答 agent，连接手机与桌面端。
- 自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地记忆。
- 提供 macOS、Windows、Linux 安装包，以及 Android APK 和 iPhone TestFlight beta。

- **技术生态**：Go / Node.js / TypeScript / React Native? 不，SwiftUI / Kotlin Jetpack Compose / SQLite
- **上手参考**：README 未给出直接运行命令，仅提供下载地址 alma.now 的 macOS、Windows、Linux 安装包、Android APK 与 iPhone TestFlight beta；无需自行构建。
- **适合人群**：适合希望用一个 GUI 管理多个 AI agent 并在手机上处理待办的开发者。可重点看 desktop-native 与 electron/server-go 的架构，以及 relay 端到端加密和移动端适配。
- **客观备注**：README 未明确说明商业 API 依赖、隐私数据处理或移动端成熟度；需自行核对模型提供商、relay 部署与平台版本要求。

---

## 7天新星 #3 · [21ar/open-ui](https://github.com/21ar/open-ui) · `连续上榜`

⭐ 4,630 · 7天新星 · Python · 未标注 License

**定位：** 一个收录 2400+ 交互案例的 UI 模式库，面向设计师与 AI 代理，帮助从真实 App 的点击、滑动、拖拽动画中提取可复用的设计与实现指南。

Open UI 汇集了 500+ 款真实产品中的 2400+ 界面交互与动效，覆盖 App、App 网站和品牌动效。每个案例通常配有录屏/截图和 DESIGN.md 设计指南，说明触发条件、固定元素及过渡如何收敛，便于开发者按现有组件与设计 token 复用。仓库还提供按 App、标签、动效类型浏览的目录，以及可交给 AI 代理的 AI.md 和 guides/index.json，适合从参考案例快速定位并实现交互。

**核心能力与机制：**
- 收录 2400+ 条来自 500+ 应用的真实 UI 交互，覆盖点击、滑动、拖拽等常见手势与过渡。
- 每个交互配有 DESIGN.md 设计指南，描述触发、锚定元素和动画收敛方式，便于迁移到项目。
- 提供按应用、标签、Shots、App Sites、Motion 等分类浏览，以及参考代码与完整索引。
- 提供 AI 代理提示与 AI.md、guides/index.json，支持让 AI 读取案例并生成适配方案。

- **技术生态**：Python / GitHub 仓库 / Markdown 文档 / DESIGN.md / AI.md / JSON 索引
- **上手参考**：打开 https://github.com/21ar/open-ui 浏览 README 与索引；可直接查看 openui.lol 图库，或按 guides/index.json、browse/tags.md 查找交互，再阅读对应 DESIGN.md 参考实现。README 未给出具体安装命令。
- **适合人群**：适合做界面交互、动效设计和前端实现的设计师与开发者，也适合希望让 AI 代理参考真实案例的团队。建议重点看 guides/index.json、DESIGN.md 示例及 AI.md，比较手势触发、锚定元素和过渡细节。
- **客观备注**：主要是案例与设计文档库，未标注许可证；具体案例的代码、商用使用与平台适配需自行核实，且依赖第三方 App 的真实交互表现。

---

## 7天新星 #4 · [PycKamil/skyfall](https://github.com/PycKamil/skyfall) · `新上榜`

⭐ 2,926 · 7天新星 · Swift · MIT

**定位：** 一款本地优先的 macOS 电脑使用 Agent，用 Gemma 4 E2B 和 Apple Core AI 理解屏幕并提出操作，数据不发往云端。

Skyfall 运行在 macOS 菜单栏，先读取屏幕画面与可访问性树，再用本地模型规划下一步，用户可先审批再执行。它通过 LiteRT-LM 在 Apple Neural Engine 上跑 Gemma 4 E2B，视觉定位辅助处理无障碍树暴露不了的控件；语音可用 Parakeet TDT + Silero VAD 或 Apple SpeechAnalyzer。首次在某个应用行动时会询问“仅此一次 / 始终允许 / 只显示”，并在每次动作后重新看屏幕继续规划，直到完成。

**核心能力与机制：**
- 规划与屏幕理解在本机 Apple Neural Engine 上通过 LiteRT-LM 和 Gemma 4 E2B 运行，拒绝托管推理。
- 屏幕帧、提示、转录和日志保留在本机；模型输入不会发送给托管服务。
- 行动前必须审批：未获允许的应用不会收到鼠标或键盘事件，只有物理点击或口头确认可执行。
- 支持语音或文本请求，并可在菜单栏中选择窗口或页面后提出任务。

- **技术生态**：Swift / macOS / Apple Core AI / LiteRT-LM / Gemma 4 E2B / Parakeet TDT / Silero VAD
- **上手参考**：从项目页面下载 macOS 版应用（Alpha，需 Apple silicon 与 macOS 27+）；安装时会下载约 3.2 GB 的 Gemma 4 E2B Core AI 模型，可选下载约 500 MB 的 Parakeet 语音模型。
- **适合人群**：适合希望在 Mac 上本地运行电脑操作 Agent、重视隐私并愿意审批每步的用户。进仓库可重点看 config/runtime.lock 与 config/models.lock 固定版本、权限与下载校验流程，以及“只显示”模式下的安全设计。
- **客观备注**：Alpha 软件，依赖 LiteRT-LM 夜间构建与 Apple Core AI 支持，可能有 bug、错误操作和破坏性变更；需下载约 3.2 GB 模型并处理屏幕录制等权限。

---

## 7天新星 #5 · [fursonek/smooth](https://github.com/fursonek/smooth) · `新上榜`

⭐ 2,772 · 7天新星 · Rust · GPL-3.0

**定位：** 一款用 Rust 编写的 Windows 11 桌面外壳，替代任务栏、开始菜单、Alt+Tab 与快速设置，提供玻璃质感浮动条与可扩展胶囊面板。

Smooth 是一个 Windows 11 桌面外壳，用 Rust 编写，直接由 Windows 自己的合成器绘制，替代任务栏、开始菜单、Alt+Tab 和快速设置。主条形区按应用、日期天气、内存、磁盘、网络、AI 计划限额等放置可拖动的“岛屿”，悬停显示窗口预览并可拖动窗口；中间胶囊显示音乐、计时、通知等，点击展开家庭面板，含播放、剪贴板、待办、日历与截图等功能。它还提供 Win+V 剪贴板、Win 键启动搜索、Alt+Tab 窗口切换，并支持触控反馈、壁纸配色与多语言主题。当前版本 0.5 处于早期阶段，`smooth --try` 可与原任务栏并存试用。

**核心能力与机制：**
- 用一个原生 Rust 程序替代任务栏、开始菜单、Alt+Tab 与快速设置，由 Windows 合成器绘制，无浏览器引擎、后台服务或账号。
- 条形区为每个功能提供可拖动岛屿，支持应用、日期天气、内存、处理器、磁盘、网络、AI 计划限额和 GitHub 活动等。
- 中间胶囊显示音乐、计时、下日程、通知、音量、麦克风/摄像头使用或登录代码，点击变为家庭面板。
- 家庭面板含带拖动的播放器、复制历史/拖放文件、待办、日历和截图预览；Win+V 剪贴板支持搜索、文件与图片。

- **技术生态**：Rust / Windows 11 / Windows 合成器/DirectComposition / CLI / 桌面应用
- **上手参考**：从 GitHub Releases 获取适用于 Windows 11 的构建并运行；可用 `smooth --try` 让其与普通任务栏并存试用，当前版本 0.5 较早期。
- **适合人群**：适合想替换 Windows 11 任务栏与日常桌面入口的用户，尤其关注自定义条形区、家庭面板和剪贴板/截图流程。进仓库可重点看 0.5 早期阶段的兼容性、任务栏接管逻辑、AI 限额数据来源及各功能的实际稳定性。
- **客观备注**：早期 0.5 版本可能存在粗糙边缘和稳定性问题；依赖 Windows 11 及特定程序数据，AI 限额等功能需相应客户端或文件支持。

---
