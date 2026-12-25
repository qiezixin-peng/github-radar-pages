# GitHub 每日趋势总榜 · 2026-12-25

> 数据来源：GitHub 每日趋势 18 + 每周趋势 10 + 7天新星 2（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 170,018 · 今日 +1,251 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，生成专业设计系统与配色字体建议，适配多平台框架。

这是一个可接入 Claude Code、Cursor、Copilot、Codex、Antigravity 等 AI 编程工具的设计技能，主要解决开发者缺少设计经验、界面风格与规范不一致的问题。它能根据项目需求分析目标、风格、配色、字体与交互效果，输出可落地的设计系统建议；v2.0 强调 Design System Generator，结合示例给出模式、风格、颜色、排版与需避免的反模式。项目为 Python 实现，MIT 许可，适合在构建界面前先对齐设计语言。

**核心能力与机制：**
- v2.0 提供 Design System Generator，根据项目需求推理并生成完整设计系统，README 示例显示可输出模式、风格、配色、字体与效果。
- 设计建议包含目标场景、CTA 位置、分节结构、配色十六进制值、字体组合及性能与无障碍风险提示。
- 提供 Anti-patterns 建议，帮助避免亮霓虹、强动画、暗模式或 AI 紫粉等可能不合适的设计倾向。
- 面向多个平台与框架，并支持 Claude Code、Cursor、Copilot、Codex、Antigravity等 AI 工具使用。

- **技术生态**：Python / AI Skill / Claude Code / Cursor / GitHub Copilot / OpenAI Codex
- **上手参考**：README 节选未给出明确安装命令；可按仓库与所用 AI 工具的技能集成方式接入，再在界面开发任务中调用设计生成能力。
- **适合人群**：适合经常用 AI 编码助手做前端/产品界面、缺少设计规范的开发与小团队。建议重点看 Design System Generator 的输入输出示例、平台/框架兼容说明，以及性能与无障碍提示的实际校验方式。
- **客观备注**：设计建议可能包含无障碍或性能风险，需按项目实际验证；具体集成与成本取决于所用 AI 工具与平台。

---

## 每日趋势 #2 · [google-gemini/demolab](https://github.com/google-gemini/demolab) · `新上榜`

⭐ 9,386 · 今日 +560 · JavaScript · Apache-2.0

**定位：** Google Gemini 团队维护的技能库，提供深度研究、前端设计、视觉演示等可复用提示与脚本，面向 AI 编码助手，用于快速搭建高质量演示与交互应用。

DemoLab 收集了 Gemini 团队设计与测试的 Skills（可复用的创作、设计与工作流指导），让编码助手在需要时按需加载，而不是把大量指令塞进每个提示。仓库包含 deep-research（多智能体并行检索、核验来源并生成带引用报告）、gemini-frontend-design（网页与应用的布局、配色、排版、图像与动效设计）、nano-banana-parallax（用 Gemini Nano Banana 3 透明图像做滚动驱动的 4K 多平面 2.5D 视觉叙事，配合 Node.js + sharp 与 Playwright 像素对比 QA）以及 research-visuals（把研究证据转为 SVG/HTML 图表、插图与地图）。安装后可通过 skills CLI 或插件方式接入常见 AI 编码助手。

**核心能力与机制：**
- deep-research 用并行子代理独立检索、核验一手来源并综合生成带引用报告，README 称在数百次盲评中 Gemini 4 评审更偏好其输出超过 90%。
- gemini-frontend-design 覆盖开场画面、布局、配色、排版、自定义图片、文案与动效，README 称其设计在评估中优于无技能 67%、优于第三方前端设计技能 75%。
- nano-banana-parallax 利用 Nano Banana 3 原生透明度，通过 Node.js + sharp RGBA 管线生成滚动驱动的 4K 多平面 2.5D 网页，并用 Playwright 做像素对比与无遮挡/对比度 QA。
- research-visuals 把 deep-research 的验证证据转为 HTML/SVG 图表、硬件剖切、科学插图与地图并保留原生表格；README 称在 40 课题盲评中与 deep-research 单独使用及 Mermaid 图比较，胜率 97.5%。

- **技术生态**：JavaScript / Node.js / sharp / Playwright / HTML/SVG / Gemini Nano Banana 3
- **上手参考**：可用 Vercel skills CLI 按需安装，例如 npx skills add google-gemini/demolab --skill deep-research；也可用 Context7 的 npx ctx7 skills install /google-gemini/demolab deep-research，或通过 AGY CLI 安装整个插件：agy plugin install https://github.com/google-gemini/demolab。
- **适合人群**：适合正在用 AI 编码助手做研究型内容、网页设计或视觉叙事的开发者与产品团队；建议重点看各 skill 的目录说明、评估数据与安装/接入文档，并按自身助手兼容性验证实际效果。
- **客观备注**：依赖 Gemini 模型与特定 Nano Banana 3 能力，效果可能随模型/助手版本变化；部分技能面向特定创作流程，安装与使用前需确认兼容的编码助手与包管理器。

---

## 每日趋势 #3 · [google/skills](https://github.com/google/skills) · `连续上榜`

⭐ 27,443 · 今日 +267 · Python · Apache-2.0

**定位：** Google 提供的 Agent Skills 技能库，面向使用 AI 编码/代理工具的开发者，汇集 Google Cloud、Gemini、Agent Platform 等产品的可安装操作技能。

这是一个聚合 Google 产品与技术 Agent Skills 的技能仓库，主要面向希望让 AI 代理/编码助手处理 Google Cloud 认证、架构、AI/ML、Agent Platform 等任务的开发者。README 展示大量可选技能，覆盖云上手、解决方案架构、多产品 AI 系统、Agent Platform 模型/评估/检索/提示管理等；安装通过 npx skills add google/skills 完成，可选择技能、目标代理与安装范围，后续用 npx skills update 更新。

**核心能力与机制：**
- 提供可通过 npx skills add google/skills 安装的 Agent Skills，支持选择具体技能或全部技能，并配置目标代理与项目/全局范围。
- 技能覆盖 Google Cloud 认证授权、基础架构构建、云上手、解决方案架构、事件驱动、RAG、GKE/AlloyDB、Agent Platform 模型与评估等场景。
- 包含 Agent Platform 的推理、部署、模型注册、调优、提示管理、RAG 引擎、告警、审计、排障等运维与开发能力。
- 提供 Google Skill Finder 技能，帮助发现和选择 Google 相关技能。

- **技术生态**：Agent Skills / Google Cloud / Gemini API / Agent Platform / BigQuery / npx / Node.js
- **上手参考**：安装 Node.js（含 npm/npx）后运行 npx skills add google/skills；按提示选择技能、目标代理与安装范围（项目或全局）。已安装技能可用 npx skills update 更新，可选择移除过期技能。
- **适合人群**：适合正在用 AI 代理/编码助手处理 Google Cloud 或 Google AI 产品的开发者与团队；进仓库可重点看 skills 目录下具体技能的说明、安装/使用方式，以及与官方文档的差异。
- **客观备注**：技能内容依赖 Google 产品/云服务与账号权限，部分功能可能需要特定 GCP 资源或 API 配额；安装与更新依赖 Node.js/npx。

---

## 每日趋势 #4 · [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · `连续上榜`

⭐ 12,299 · 今日 +1,669 · Python · Apache-2.0

**定位：** NVIDIA 开源的计算机使用 Agent 与 CLI，面向研究者，能在隔离目标机器上运行桌面、浏览器和终端任务，并审查工具审批与执行记录。

NOCA 是一个实验性工具包，用于研究 AI Agent 安全使用计算机：在隔离目标机器上执行自然语言任务，支持桌面应用、浏览器和终端操作。Agent 运行在 NVIDIA OpenShell 沙箱中，通过 HTTPS 调用目标机器的 VM 服务控制屏幕、浏览器和终端；CLI 用 Go 编写，负责创建和管理 VM 与沙箱、路由模型请求并监控任务，沙箱外保留提供商凭据。任务状态与执行事件会保存，便于检查日志、审批和结果。

**核心能力与机制：**
- Agent 提供计算机、浏览器和终端工具，用于规划、工具执行与结果评估。
- CLI 创建和管理 VM 及 OpenShell 沙箱，路由模型请求并启动、监控任务。
- 目标机器与 Agent 沙箱分离，控制器通过目标用户会话操作，并支持工具审批与事件记录。
- README 报告 OSWorld 1.0 上 Claude Opus 5.5 完成 360 项任务的全成功率 88.1%（含部分得分 90.8%）。

- **技术生态**：Python / Go / OpenShell / Multipass / SSH / HTTPS
- **上手参考**：按 README 快速开始文档设置 NOCA，运行首个任务，并检查其答案与记录的动作；随后可从可重复示例中选择任务。
- **适合人群**：适合关注 AI 计算机使用、Agent 安全与沙箱隔离的研究者和开发者；建议重点看架构文档、CLI 参考、VM 服务用法及基准测试与示例运行记录。
- **客观备注**：README 标注为实验性研究工具，依赖 OpenShell 沙箱、目标 VM/SSH 环境及模型服务；基准结果特定于所用模型与任务集。

---

## 每日趋势 #5 · [earendil-works/pi](https://github.com/earendil-works/pi) · `连续上榜`

⭐ 129,393 · 今日 +422 · TypeScript · MIT

**定位：** 一个极简可扩展的 AI agent 工具包，提供统一 LLM API、agent 循环、TUI 与编码代理 CLI，适配你的工作流。

Pi 是一个最小化、可扩展的 agent harness：核心由 pi-ai 提供多提供商统一 LLM API，pi-agent-core 负责带工具调用与状态管理的 agent 运行时，pi-coding-agent 交互式编码 CLI 搭配 pi-tui 差分渲染终端界面。它支持交互、print/JSON 自动化、RPC 控制或用 TypeScript SDK 构建应用，并可通过扩展、技能、提示模板、主题打包为 npm/git 分享的包；刻意不内置子代理与计划模式，用户可让 Pi 构建或安装包补齐。

**核心能力与机制：**
- 统一多提供商 LLM API（OpenAI、Anthropic、Google 等），并带有 agent 运行时的工具调用与状态管理。
- 编码 CLI 支持交互使用，以及 print/JSON 模式自动化和 RPC 控制，也可用 TypeScript SDK 构建应用。
- 可通过扩展、技能、提示模板与主题定制，并打包为 Pi packages 经 npm 或 git 分享；内置默认但省略子代理与计划模式。

- **技术生态**：TypeScript / Node.js 22.19+ / Terminal UI (TUI) / npm / Nix / LLM API 集成
- **上手参考**：执行 curl -fsSL https://pi.dev/install.sh | sh 安装 CLI（Windows 用 PowerShell 安装脚本），需 Node.js 22.19+；进入目标目录运行 pi，输入 /login 连接提供商订阅或 API Key 后给任务。
- **适合人群**：适合希望自定义编码代理工作流的开发者；建议重点看 coding-agent 的扩展、技能、CLI/RPC/SDK 文档，并对比其省略子代理与计划模式后的定制方式。
- **客观备注**：无内置权限系统，默认以启动用户和进程权限运行文件、进程、网络与凭据访问；需自行容器化或沙箱。依赖外部模型服务与 API 密钥/订阅。

---

## 每日趋势 #6 · [stablyai/orca](https://github.com/stablyai/orca) · `连续上榜`

⭐ 210,767 · 今日 +3,035 · TypeScript · MIT

**定位：** Orca 是一款开源 AI 代理 IDE，能在你的编辑器内运行多机器人，借用你自己的 Claude Code、Codex 等订阅，支持桌面、移动端和远程运行。

Orca 把 AI 代理放进你的 ADE（开发环境）里：你可用自己的 Claude Code、Codex 等模型/订阅运行机器人，也可在 Slack、Linear、GitHub 里触发任务，返回已测试的 PR。它支持聊天 UI 与原始 CLI 切换上下文、编排一个代理拆分任务并启动多个工作区代理、远程服务器/SSH/云 VM 运行，以及并行 worktree、diff 评审与 Git 集成。产品形态上有桌面应用、移动 App 和 Orca CLI，社区可插件扩展。

**核心能力与机制：**
- 可在 Slack、Linear 或 GitHub 让机器人修 bug，返回已测试的 PR，并在 Orca 中审查或介入。
- 一个大任务可由一个代理拆分，启动多个工作区代理并汇总结果，支持并行 worktree 隔离。
- 聊天 UI 与原始 CLI 可无损切换对话；Orca CLI 还能创建 worktree、启动 worker、驱动浏览器/桌面并定时自动化。
- 支持远程 Orca Server、SSH 主机或云 VM，代理可在笔记本睡眠时继续运行；移动 App 可提醒、回复并继续操作。

- **技术生态**：TypeScript / Claude Code / Codex / GitHub / Linear / Jira
- **上手参考**：README 提供下载与探索机器人的入口；具体安装命令未在节选中显示。可先下载 Orca 桌面版，配置你自己的 Claude Code/Codex 等代理，再通过桌面、移动 App 或远程服务器/SSH 使用。
- **适合人群**：适合希望用自有订阅运行多代理、在 Slack/手机上协作并审查代码的开发者与团队。建议重点看 Orca Bots、编排、远程运行、worktree 与 Git/评审文档，以及安全与 Bot Memory 说明。
- **客观备注**：依赖你自有订阅或 API/账号，多代理与远程/云资源可能带来成本与维护复杂度；移动 App 版本较早（如 0.0.82），平台与功能可用性需关注。

---

## 每日趋势 #7 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 9,993 · 今日 +986 · Python · MIT

**定位：** 把任意网站逆向为类型化 API 客户端：浏览或让 AI 代理操作网站，抓取网络请求并生成可直接使用的代码。

它面向想快速获取网站数据、避免手动打开 DevTools 复制 cURL 并拼接客户端的开发者。使用时给出网站与目标（如“获取 Apple 招聘列表”），浏览器会访问页面，网络流量保存为 HAR 文件，再由配置的模型分析 HAR 并生成 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C 或 PowerShell 客户端。支持 agent 模式（AI 代理驱动浏览器）和 manual 模式（用户操作浏览器），也可对已有 HAR 重新生成；输出包含 api_client.py、README 和示例用法。

**核心能力与机制：**
- 通过浏览器访问网站并捕获网络流量到 HAR，再用模型分析生成可工作的 API 客户端。
- 支持 agent 模式由 AI 代理自动操作浏览器，也支持 manual 模式由用户驱动。
- 可生成 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 等多语言客户端。
- 可对之前的 HAR 重新生成客户端，适合迭代修正接口定义。

- **技术生态**：Python / Node.js / Playwright / Chrome DevTools MCP / HAR 文件 / AI 模型
- **上手参考**：用 uv tool install reverse-api-engineer（或 pip 安装）；agent 模式默认通过 Node.js 浏览器工具捕获，manual 模式需已安装 Google Chrome，可用 [manual] extra 安装 Playwright 浏览器。安装 skill：npx skills add kalil0321/reverse-api-engineer，然后运行 reverse-api-engineer 并提出目标。
- **适合人群**：适合需要快速调用网站内部接口、想省去手动抓包和客户端拼接的开发者。建议重点看 HAR 捕获与模型生成流程、不同浏览器/代理模式的配置，以及生成代码的示例与限制。
- **客观备注**：依赖配置的 AI 模型与浏览器/Node 环境，捕获可能包含站点 cookies 和 tokens；部分平台安装受 cryptography 依赖限制，且生成代码质量可能需人工验证。

---

## 每日趋势 #8 · [f/prompts.chat](https://github.com/f/prompts.chat) · `新上榜`

⭐ 181,110 · 今日 +127 · MDX · Other

**定位：** 面向AI聊天模型的开源提示词库与社区，汇集大量可复用提示，支持自托管并集成到Claude Code、MCP等工具。

prompts.chat（原Awesome ChatGPT Prompts）是一个社区驱动的提示词集合，覆盖ChatGPT、Claude、Gemini、Llama、Mistral等现代AI助手，提供浏览页面、CSV/MDX数据与Hugging Face数据集。除提示词外，还提供交互式提示工程书（31+章，17种语言）和面向8-14岁儿童的游戏化学习。平台还支持常驻AI机器人与机器人团队，并可自托管私有库，配定制品牌、主题与认证。

**核心能力与机制：**
- 提示词可通过prompts.chat/prompts浏览，也导出为prompts.csv、PROMPTS.md和Hugging Face数据集，便于离线或程序化使用。
- 贡献入口为prompts.chat/prompts/new，提交的提示会自动同步到GitHub仓库，社区协作流程清晰。
- 提供CLI（npx prompts.chat）、Claude Code插件和MCP服务器，能把提示与技能接入AI工具；另有机器人与机器人团队浏览及安装。
- 自托管支持自定义品牌、主题和认证（GitHub/Google/Azure AD），推荐PostgreSQL数据库，适合组织隐私需求。

- **技术生态**：MDX / Next.js / PostgreSQL / Docker / MCP / Claude Code
- **上手参考**：自托管可执行 npx prompts.chat new my-prompt-library，再进入目录运行；也可 git clone 后 npm install && npm run setup，由向导配置品牌、主题与认证。CLI 则直接运行 npx prompts.chat。
- **适合人群**：适合经常使用AI聊天、希望复用提示词或希望组织私有提示库的开发者与团队。建议重点看自托管指南、Docker部署、MCP/Claude Code插件文档，以及提示数据格式与贡献流程。
- **客观备注**：自托管需配置数据库（推荐PostgreSQL）并维护部署；部分功能依赖外部AI服务或平台集成，具体成本与兼容性需按使用场景确认。

---

## 每日趋势 #9 · [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) · `连续上榜`

⭐ 101,894 · 今日 +450 · Python · AGPL-3.0

**定位：** 一款用单张图片即可实时换脸和生成视频深度伪造的 Python 工具，面向内容创作者与演示者。

Deep-Live-Cam 是一个基于 Python 的实时面部交换与视频深度伪造工具，只需一张目标脸图片即可通过摄像头实时替换面部，也可导出图片或视频。README 提到支持前额遮挡调整、保留原始嘴部动作的 Mouth Mask、多人同时使用不同脸，以及简单视图下的 Preview/Live 操作；手动安装需要 Python、pip、git、ffmpeg 等依赖并下载模型文件，README 还提到面向硬件优化的预构建版本。

**核心能力与机制：**
- 仅凭一张图片即可实时进行摄像头面部交换，并支持图片与视频导出。
- 提供 Face Masking 中的前额调整，0% 保持原换脸，100% 向眉毛处渐显，并保存设置。
- 提供 Mouth Mask 保留原始嘴部动作，以及 Face Mapping 让多个主体同时使用不同脸。
- README 称其支持实时观看电影、Live 表演、表情包和 Omegle 等用途。

- **技术生态**：Python / pip / git / ffmpeg / ONNX 模型 / Windows / macOS / Linux
- **上手参考**：README 的手动安装面向有技术经验者：克隆仓库、在 models 目录放置 gfpgan-1024.onnx 与 inswapper_128_fp16.onnx，再用 venv 安装 requirements.txt；也可考虑 README 提到的预构建快速启动版本。
- **适合人群**：适合关注实时换脸、内容创作和本地深度伪造工具的开发者；进仓库可重点看模型依赖、安装与运行脚本，以及 README 列出的功能实现与限制。
- **客观备注**：README 强调须合法合规并取得真人面部同意、输出应标注深度伪造；内置内容检查可能限制部分媒体，且依赖第三方模型与硬件/平台环境。

---

## 每日趋势 #10 · [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · `连续上榜`

⭐ 60,842 · 今日 +444 · Go · Apache-2.0

**定位：** 阿里开源的 AI 代码审查 CLI 工具，面向开发者与 CI 场景，用确定性流水线加 LLM Agent 生成精确到代码行的审查意见。

Open Code Review 源自阿里内部两年使用的 AI 代码审查助手，读取 Git diff，通过带工具调用的 Agent 发送变更文件给可配置的 LLM，Agent 可读取完整文件、搜索代码库并查看其他改动文件获取上下文，输出带行号精确度的结构化审查评论。除 diff 审查外，ocr scan 可审查整个文件，适合审查陌生代码库或无有效 diff 的目录。核心是确定性工程与 Agent 混合：文件选择与过滤、相关文件打包成子 Agent 隔离上下文、规则模板匹配，保证大改动集稳定并支持并发审查。

**核心能力与机制：**
- 读取 Git diff 并由带工具调用的 Agent 审查变更文件，Agent 可读完整文件、搜索代码库并检查其他改动文件获取上下文。
- 确定性环节负责文件选择与过滤、相关文件打包（如中英文消息文件）并以子 Agent 隔离上下文，支持大改动集稳定与并发审查。
- 内置多语言规则集，含 NPE、线程安全、XSS、SQL injection 等检查，并支持 OpenAI 与 Anthropic 兼容的模型端点。
- ocr scan 可对整个文件或无有效 diff 的目录做审查，适合审查陌生代码库；README 提及 AACR-Bench 评测并公开排行榜。

- **技术生态**：Go / LLM Agent / Tool-use / OpenAI 兼容 API / Anthropic 兼容 API / Git diff / CLI
- **上手参考**：README 称只需配置模型端点即可开始使用；具体安装命令在节选中未给出，需参考仓库文档。
- **适合人群**：适合希望在 CI 或本地用 AI 做代码审查、关注低误报与大改动稳定性的开发者与团队；进仓库可重点看确定性流水线与 Agent 协作的架构说明、规则匹配与并发审查实现，以及 AACR-Bench 评测细节。
- **客观备注**：依赖可配置的 LLM 服务，可能产生 API 费用与审查耗时；规则与模型配置影响效果，README 未说明全部限制。

---

## 每日趋势 #11 · [BerriAI/litellm](https://github.com/BerriAI/litellm) · `新上榜`

⭐ 65,773 · 今日 +75 · Python · Other

**定位：** 一个开源 AI 网关，用 OpenAI 兼容格式统一调用 100+ 家 LLM 提供商，支持成本追踪、护栏、负载均衡与日志。

LiteLLM 把不同厂商的 SDK、鉴权、请求格式与错误类型统一到一个接口：Python SDK 可直接调用，亦可部署自托管的 Proxy Server 作为团队网关。核心能力包括虚拟密钥、花费追踪、护栏、负载均衡和管理后台；README 还称其在 1k RPS 下 P95 延迟约 8ms，并支持 Bedrock、Azure、VertexAI、vLLM、Nvidia NIM 等。

**核心能力与机制：**
- 用 OpenAI 兼容格式调用 100+ LLM 提供商，减少厂商特定 SDK 的切换与代码改动。
- 提供自托管 AI Gateway/Proxy Server，含虚拟密钥、花费追踪、护栏、负载均衡和管理后台。
- 支持聊天、响应、嵌入、图像、音频、批处理、重排、A2A 与 Messages 等多类端点。
- README 称 8ms P95 延迟（1k RPS 下），并提供 Auto Routing 按提示复杂度选择模型。

- **技术生态**：Python / Rust / litellm-core / OpenAI 兼容 API / Docker / LLM 网关
- **上手参考**：README 给出两条路径：SDK 用 `uv add litellm` 后调用 `litellm.completion`；网关用 `uv tool install 'litellm[proxy]'` 并运行 `litellm --model gpt-6.1-sol`，再用 OpenAI 客户端指向 `http://0.0.0.0:4000`。
- **适合人群**：适合需要统一接入多家 LLM 并做成本、密钥与流量管理的团队与开发者。建议重点看 Proxy 部署与虚拟键/花费/护栏文档，以及 Auto Routing 与提供商插件支持。
- **客观备注**：README 称 8ms P95 仅在特定基准条件下；自托管运维、许可证与商业/托管服务选择需另行核实，且依赖多家提供商 API。

---

## 每日趋势 #12 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 14,172 · 今日 +373 · Rust · MIT

**定位：** 一款开源、本地优先的 AI 会议笔记本，替代 Granola：无需加入会议的机器人，设备端录音转写并存入 SQLite。

anarlog 是一款面向会议的本地优先 AI 笔记本，开源替代 Granola。它不向会议发起加入的 bot，而是监听设备音频，可在本机完成转写，笔记存入本地 SQLite 数据库，强调隐私与数据自主。macOS 15+ 提供 Homebrew/DMG 安装，Windows 与 Linux 仍为 beta，支持 Apple Silicon、x86-64 等平台；转写可用 Soniqo/Apple Speech 或内置 Whisper 模型，Intel Mac 需本地转写服务器或自选提供方。

**核心能力与机制：**
- 无需机器人加入会议，直接监听设备音频，避免占用会议参与名额。
- 支持设备端转写：Apple Silicon 上可用 Soniqo/Apple Speech 实时转写，内置 Whisper 模型可在 Apple Silicon、Windows、Linux 上批量转写。
- 笔记与数据保存在本地 SQLite 数据库，配合 BYOK 思路，减少对云服务的依赖。
- 用 Rust 与 GPUI 构建原生桌面应用，定位为 Granola 的开源替代。

- **技术生态**：Rust / GPUI / SQLite / Whisper / macOS / Windows / Linux / BYOK
- **上手参考**：macOS 15+ 可执行 brew install --cask anarlog；Windows 10/11 x64 先安装 VC++ 运行时再通过 Microsoft Store 或 WinGet 安装（beta）；Linux 为 beta，按 Debian/Ubuntu APT、Arch PKGBUILD 或 AppImage 等方式安装，具体命令见 README 与下载页。
- **适合人群**：适合重视会议隐私、希望本地转写和存笔记、或想替代 Granola 的用户。进仓库可重点看桌面安装与平台兼容文档、转写后端（Apple Speech/Soniqo/Whisper）与 BYOK/本地 SQLite 设计，以及 Windows/Linux beta 阶段的限制。
- **客观备注**：Windows/Linux 为 beta，平台与硬件支持有限；实时转写需支持的 Apple Silicon Mac，Intel Mac 需本地服务器或自选提供方，可能涉及本地计算成本与配置复杂度。

---

## 每日趋势 #13 · [anthropics/skills](https://github.com/anthropics/skills) · `新上榜`

⭐ 211,884 · 今日 +414 · Python · 未标注 License

**定位：** Anthropic 开源的 Agent Skills 示例与规范仓库，提供可加载的技能文件夹，帮 Claude 按固定流程完成文档、设计、测试等专项任务。

Skills 是一组自包含文件夹，内含 SKILL.md 说明、脚本与资源，Claude 按需动态加载以提升专项任务表现，适合品牌文档、数据分析、网页测试、MCP 服务器生成等场景。仓库含示例技能、Agent Skills 规范与模板；文档类技能（docx/pdf/pptx/xlsx）也开源，可用于 Claude 文档创建与编辑。主要面向 Claude Code、Claude.ai 与 API 用户，开发者可参考其结构创建自定义技能。

**核心能力与机制：**
- 每个技能独立成文件夹，通过 SKILL.md 携带说明与元数据，Claude 按需动态加载。
- 覆盖创意设计、开发技术、企业沟通与文档等多类示例，便于学习模式与构思自定义技能。
- 提供 Claude Code 插件市场安装方式、Claude.ai 使用与 Claude API 技能上传等接入路径。
- docx、pdf、pptx、xlsx 等文档技能开源，可作为生产级复杂技能的参考。

- **技术生态**：Python / SKILL.md / Agent Skills 规范 / Claude Code / Claude API / MCP
- **上手参考**：在 Claude Code 运行 /plugin marketplace add anthropics/skills，选择 Browse and install plugins，进入 anthropic-agent-skills，选 document-skills 或 example-skills 后安装；也可直接用 /plugin install document-skills@anthropic-agent-skills 或 example-skills@anthropic-agent-skills。
- **适合人群**：适合使用 Claude 并希望给 Agent 配置专项任务流程的开发者与团队；建议重点看 skills 目录下各技能的 SKILL.md 结构、spec 规范与 template，以及文档类技能的实现参考。
- **客观备注**：仓库说明技能仅用于演示与教育，实际行为可能与 Claude 当前能力不同；使用前应在自己环境充分测试，关键任务勿直接依赖。

---

## 每日趋势 #14 · [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · `新上榜`

⭐ 111,003 · 今日 +1,051 · TypeScript · MIT

**定位：** 一款开源的编程 Agent 控制面板，可在电脑和手机上统一驱动 Claude Code、Codex 等多种编码 Agent。

T3 Code 是一个开源控制平面，负责在本地机器上运行 Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx、GitHub Copilot 以及兼容 ACP 的 Agent，并提供统一界面。你可以在桌面上启动线程，然后用手机批准下一步；它支持桌面、Web、iOS 和 Android 客户端，通过本地网络、Tailscale 或 T3 Connect 远程连接。每个线程可使用独立 Git worktree，审查差异后可一键提交、推送并创建拉取请求。它不转售令牌，而是驱动你已登录的 Agent 订阅。

**核心能力与机制：**
- 支持 Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx、GitHub Copilot 及任何 ACP agent，并可在线程中切换模型或让一个 Agent 交接任务给另一个。
- 一个服务器为桌面、Web、iOS 和 Android 客户端提供相同线程，支持本地网络、Tailscale 或 T3 Connect 远程访问。
- 内置 Git 工作流：每个线程可使用独立 worktree，审查 diff 后可一键提交、推送并打开拉取请求。
- MIT 开源，可 fork 并自行品牌；性能被当作功能，README 称丢帧视为 bug。

- **技术生态**：TypeScript / Claude Code / Codex / ACP / Git / iOS/Android/Web
- **上手参考**：桌面端可从 t3.codes/download 或包管理器安装；命令行可用 `curl -fsSL https://t3.codes/install.sh | sh` 安装 `t3`，运行 `t3` 启动服务器并打开 Web 应用；也可用 `npx t3@latest` 临时试用。需先安装并登录一个 Agent，例如运行 `claude auth login` 或 `codex login`。
- **适合人群**：适合希望用一个界面管理多种编码 Agent、并在手机上审批/远程操作的开发者。建议重点看远程访问、权限模式、源控制与 ACP 接入文档，以及不同 Agent 组合下的实际表现。
- **客观备注**：依赖你已安装并登录的 Agent 及各自订阅/配额；远程访问需按文档配置网络或 Tailscale/T3 Connect，移动端与平台适配可能存在差异。

---

## 每日趋势 #15 · [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) · `新上榜`

⭐ 8,361 · 今日 +435 · TypeScript · Apache-2.0

**定位：** Anthropic 推出的轻量沙箱工具，借助 macOS sandbox-exec、Linux bubblewrap 等 OS 原语，在无需容器的情况下限制任意进程的文件与网络访问。

srt 面向 AI 代理、本地 MCP 服务器、bash 命令和普通进程，提供默认最小权限的沙箱：进程启动时访问受限，用户再按需放行。网络层用代理过滤，文件层用 deny-then-allow 规则控制读写，Unix 套接字也可受控；macOS 可实时监听沙箱违规日志。它既可作 CLI，也可作库，适合给代理或 MCP 工具加一层执行隔离。

**核心能力与机制：**
- 基于 macOS sandbox-exec 与 Linux bubblewrap 等 OS 原语，限制对整个进程树的文件和网络访问，无需容器。
- 网络可按主机/域名和协议做 allowlist 或 deny 规则，示例中 curl anthropic.com 成功、example.com 被网络白名单拦截。
- 文件采用默认可读、再 deny 宽区域并 allow 具体路径的 deny-then-allow 模式，可阻止读取 ~/.ssh/id_rsa 或写入敏感目录。
- 可围绕 MCP 服务器配置沙箱，示例中把 filesystem MCP 服务器包进 srt，并用 ~/.srt-settings.json 限制写入路径。

- **技术生态**：TypeScript / Node.js / npm / macOS sandbox-exec / Seatbelt / Linux bubblewrap / network namespace / Windows Filtering Platform / Apache-2.0
- **上手参考**：执行 npm install -g @anthropic-ai/sandbox-runtime 安装后，可用 srt "curl anthropic.com" 测试网络限制，或用 srt "cat README.md" 测试文件访问；也可作为库调用，并按需配置 ~/.srt-settings.json。
- **适合人群**：适合关注 AI  agent 安全、本地 MCP 服务器和开发者命令隔离的开发者。建议重点看配置格式、文件读写与网络规则的 deny-then-allow 逻辑，以及 macOS/Linux/Windows 差异和违规监控文档。
- **客观备注**：处于 Beta 研究预览，API 与配置格式可能变化；依赖 macOS、Linux、Windows 的不同 OS 机制，跨平台行为与适配需按平台验证。

---

## 每日趋势 #16 · [pydantic/monty](https://github.com/pydantic/monty) · `新上榜`

⭐ 9,858 · 今日 +118 · Rust · MIT

**定位：** 用 Rust 编写的安全 Python 沙箱，专门运行 AI 生成的代码，避免容器开销，通过宿主函数和挂载受控访问外部资源。

Monty 是一个由 Rust 编写的 Python 3.15 沙箱，主要用于安全执行 LLM 生成的代码。它不依赖容器，启动延迟低：从运行中的池取沙箱约 1ms（托管版经网络约 20ms），而传统沙箱服务约 1500ms。沙箱内没有文件系统、环境变量和网络，宿主只能通过传入的函数和挂载交互。提供 OSS 版本（MIT 许可，可安装为 Python 包）和 Pydantic Logfire 托管的 Agent Sandboxes，支持 Python、JavaScript/TypeScript 和 Rust 使用。

**核心能力与机制：**
- 沙箱内无文件系统、环境变量和网络，仅通过传入的函数和挂载访问宿主，示例中 nutrition 函数在宿主执行，沙箱只收到返回值。
- 从运行中的池取新沙箱约 1ms（托管版约 20ms），对比传统沙箱服务约 1500ms，显著降低延迟。
- 支持 Python、JavaScript/TypeScript 和 Rust 调用；有 OSS 包和 Pydantic Logfire 托管两种形态，并提供资源限制、快照等文档。

- **技术生态**：Rust / Python 3.15 / JavaScript / TypeScript / pydantic-monty / Monty / Agent Sandboxes
- **上手参考**：Python: uv add pydantic-monty；JavaScript/TypeScript: npm install @pydantic/monty；Rust: cargo add monty。然后用 Monty 池 checkout 会话，feed_run 代码、inputs 和 external_lookup 执行。
- **适合人群**：适合需要安全执行 AI 生成代码的开发者和 AI Agent 框架用户。建议重点看安全模型、资源限制、Python 子集限制及与 Docker/Pyodide/WASI/沙箱服务的对比文档。
- **客观备注**：沙箱仅支持受限的 Python 子集，功能与标准 Python 可能不完全一致；托管版依赖 Pydantic Logfire 服务，OSS 版需自行管理池和资源限制。

---

## 每日趋势 #17 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `新上榜`

⭐ 16,926 · 今日 +361 · Python · MIT

**定位：** 一款用 AI 聚合 RSS、Hacker News、Reddit、Telegram 等多源信息，按个人偏好打分、去重并生成中英双语每日新闻简报的工具。

Horizon 把分散在信息流、论坛和时间线上的好文章收集起来，经过来源采集、0–10 分评分、阈值过滤、话题去重与配额平衡，再用 Markdown 提示词生成带背景、影响和社区讨论的本地化简报。它支持 CLI 运行完整流程，也可通过 MCP 让 AI 助手调用单个阶段；结果可写成 Markdown 归档、发布到 GitHub Pages，或推送到邮件、微信和 Webhook。核心是可复用的 Processing Profiles，让技术新闻、工程深度、财经、AI 创作者等内容使用不同评分标准与输出结构。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、OpenBB、GDELT 和 Google News 等来源，并可抓取评论或回复。
- 可自定义 0–10 评分规则与单项分数阈值，按 Profile 合并同一话题的重复报道，减少噪音。
- 用 Markdown 提示词和 JSON 块定义摘要、背景、解决方案或要点，并可结合历史简报检索、网页背景和社区讨论增强内容。
- 可限制总简报长度及分类或 Profile 配额，避免一个热点挤占其他兴趣；支持中英双语输出与多种投递渠道。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可按仓库配置指南准备配置与来源，通过 CLI 运行完整流程，或用 MCP 集成到 AI 助手后调用单个阶段。
- **适合人群**：适合希望把多源信息聚合成可定制每日简报的个人用户或 AI 助手开发者。建议重点看 Processing Profiles 文档、config.json 配置示例，以及来源与投递渠道的接入方式。
- **客观备注**：依赖多种外部数据源与 LLM 服务，可能产生 API 费用或调用限制；X 需 Apify 等第三方接入，平台适配与配置复杂度需自行评估。

---

## 每日趋势 #18 · [x119/OpenIHU](https://github.com/x119/OpenIHU) · `新上榜`

⭐ 228 · 今日 +37 · Python · 未标注 License

**定位：** 面向沃尔夫SPA/CMA车型Sensus中控的开源开发社区，提供SDK与CarPlay全屏等改造方案，替代已下线的车载应用。

OpenIHU 是一个非商业开源社区，旨在为沃尔夫SPA/CMA平台车辆的 Sensus 信息娱乐系统开发新应用。背景是 Volvo 已停用 Local Search、Weather、Wikilocation、Yelp、Internet Maps 等依赖 HERE 服务的应用，且无替代方案。仓库提供 OpenIHU SDK（工具链、库与示例应用，基于 sensus-sdk），以及全屏原生 CarPlay（748×840）的指南与补丁脚本，用于在自车文件上实现全屏 CarPlay 和 DIM 车机导航。运行形态主要是开发/改造工具，需自有车辆文件，SDK 示例目前仅在模拟器运行，未在真车测试。

**核心能力与机制：**
- 提供 OpenIHU SDK：工具链、库和示例应用，用于构建 Sensus 应用，基于 sensus-sdk 构建。
- 全屏原生 CarPlay 支持：748×840 竖屏中控显示，替代小窗口模式，含指南与补丁脚本。
- 已实现车机导航到 DIM（方向盘后驾驶员显示），并致力于替换下线应用与新增 Sensus 应用。
- 强调不分发任何 Volvo 文件；需使用自己车辆的软件文件，并提示改动可能需 dealer 恢复。

- **技术生态**：Python / Sensus SDK / sensus-sdk / CarPlay / Android Auto / SPA/CMA 车辆平台 / 模拟器
- **上手参考**：README 未给出具体安装命令；可访问 openihu.com 或克隆仓库，查看 sdk/ 与 docs/carplay-fullscreen/ 指南。使用 SDK 需自有 Volvo 软件文件，示例目前仅在模拟器运行，未在真车测试。
- **适合人群**：适合沃尔夫 SPA/CMA 车主、逆向工程与 Sensus 应用开发者。建议重点看 sdk/ 工具链与示例、docs/carplay-fullscreen/ 的补丁脚本与兼容性说明，并关注真车测试进展。
- **客观备注**：需自有 Volvo 文件且无分发；改动中控可能导致需 dealer 恢复，需保留原文件。SDK 示例未真车测试，CarPlay 仅支持且 Android Auto 未测。

---

## 每周趋势 #1 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 12,318 · 本周 +9,476 · TypeScript · MIT

**定位：** 面向编码代理的电影级开场片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 视频源码与成片。

Cinetic v3 是一个给编码代理用的 motion design 技能，适合制作发布片、功能演示、产品更新或解说视频。代理先写脚本和时间轴，再用代码绘制与合成画面、配乐剪辑并检查导出；用户拿到成片，也能修改源码重新渲染。默认 1920×1080、60fps，支持指定尺寸与时长，Studio 也可无参考素材启动。

**核心能力与机制：**
- 代理可根据发布、功能演示或解释类 brief，撰写脚本、设计动画、配乐剪辑并检查导出。
- 输出可编辑的视频代码而非固定文件，改文案、配色、时序后可重新渲染。
- 提供 launch direction、文字与运动、八种合成特效、本地试听与节奏复核等创作流程。
- 支持 Codex CLI 与 Claude Code 插件，也可用 npx skills 安装 standalone skill。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex CLI / FFmpeg / Python
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio 安装 standalone skill；或按 README 用 Codex CLI / Claude Code 插件命令安装，再让代理使用 $cinetic-studio 并给出片段时长、尺寸与创作需求。
- **适合人群**：适合想用代码制作产品发布片、演示或解释视频的开发者与设计团队。建议重点看 SKILL.md、launch/type-and-vfx/effects 参考、examples 的编辑地图与单词改色示例，并对比代理生成的可编辑源码与成片。
- **客观备注**：依赖编码代理、Remotion/渲染工具与 FFmpeg 等环境，本地渲染可能较耗时；具体成本与平台适配以 README 说明为准。

---

## 每周趋势 #2 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `连续上榜`

⭐ 12,696 · 本周 +2,094 · C++ · MIT

**定位：** 3FS 是面向 AI 训练与推理的高性能分布式文件系统，利用 SSD 与 RDMA 提供共享存储，兼容常用文件接口。

3FS（Fire-Flyer File System）由 DeepSeek 开发，面向 AI 训练和推理的海量数据与 checkpoint 需求。它采用 disaggregated 架构，把数千块 SSD 和数百个存储节点的吞吐与网络带宽结合，应用以位置无关方式访问存储；元数据服务无状态，基于事务型 KV 存储（如 FoundationDB）实现，并用 CRAQ 提供强一致性。接口上提供 FUSE、USRBIO（用户态环形 I/O）以及原生文件系统/blob 客户端，无需学习新存储 API。运行形态上可挂载为文件系统，也可直接用客户端访问，另有 KVCache 专用客户端，推理时可把 KV cache 放到存储服务而非 DRAM。

**核心能力与机制：**
- disaggregated 架构汇聚大量 SSD 与存储节点网络带宽，应用以 locality-oblivious 方式访问共享存储。
- 用 CRAQ（Chain Replication with Apportioned Queries）实现强一致性，简化应用逻辑。
- 提供 FUSE、USRBIO 以及原生文件系统/blob 客户端，支持无 FUSE 挂载的直接访问。
- KVCache 专用客户端可经 chunk API 直连存储服务，替代以往把 KV cache 存为普通文件的方式。

- **技术生态**：C++ / Distributed File System / Erasure Coding / RDMA / SSD / FoundationDB
- **上手参考**：README 仅展示克隆后初始化子模块的命令：git submodule update --init --recursive；目标主机需 x86_64 的 SSE4.2/AVX2，或 ARM64 的 ARMv8-A with LSE。完整安装与运行见仓库文档与 Docker 环境说明。
- **适合人群**：适合关注 AI 基础设施、分布式存储与大模型推理 KV cache 的开发者。建议重点看 disaggregated 架构与 CRAQ 一致性设计、FUSE/USRBIO 与原生客户端文档，以及 KVCache client 和 benchmark 数据。
- **客观备注**：部署复杂，依赖 RDMA 网络、SSD 与特定 CPU 指令集；README 未给出完整安装与运维细节，生产使用需自行评估。

---

## 每周趋势 #4 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 75,676 · 本周 +3,798 · HTML · MIT

**定位：** 面向 Claude Code 用户的实践手册，收集 Agents、Commands、Skills 等配置与工作流，帮开发者从 vibe coding 过渡到 agentic engineering。

这是一个聚焦 Claude Code 的实践仓库，用 Markdown 文档和示例配置整理如何使用 Agents、Commands、Skills、Workflows、Hooks、MCP、Plugins、Settings、Memory、Checkpointing、Sessions 等功能。README 按概念和热门功能分类，给出文件位置与官方文档链接，并提供 How to Use 入口，适合按需查阅和复制配置；仓库主要语言为 HTML，内容以文档和示例为主。

**核心能力与机制：**
- 把 Subagents、Commands、Skills、Workflows、Hooks、MCP、Plugins 等 Claude Code 能力集中到可浏览的概念表中，便于按功能查找。
- 提供 Memory 相关说明，覆盖 CLAUDE.md、AGENTS.md、.claude/rules/ 等文件及 Auto Memory、Rules 等组织方式。
- 收录 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode 等热门功能与用法入口。

- **技术生态**：Claude Code / Markdown / HTML / Agents/Commands/Skills / MCP / Hooks
- **上手参考**：访问仓库的 How to Use 部分，按 README 概念表查看 Agents、Commands、Skills、Hooks、MCP、Plugins 等配置与文档链接，再按需复制到项目 .claude 目录使用。
- **适合人群**：适合正在用 Claude Code 做 agentic coding 的开发者或团队，想系统查配置与工作流；进仓库可重点看 How to Use、概念表、reports 深入文档及各功能示例。
- **客观备注**：主要是文档与示例集合，具体功能取决于 Claude Code 版本和配置；部分能力可能需官方支持或付费/API 配合。

---

## 每周趋势 #6 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 8,055 · 本周 +2,406 · Python · Apache-2.0

**定位：** 面向 Gemini API 与 SDK 的技能库，通过可安装的上下文包补足模型知识缺口，提升生成正确 API 代码的能力。

该库提供一组可安装的“skills”，用于给 AI 编码代理补充 Gemini API 相关知识，解决模型训练时点过早、无法及时了解 SDK 变更和最佳实践的问题。覆盖 Gemini API 开发、CLI 调用、嵌入与 RAG、实时音视频流、Omni 视频生成及 3D 世界模拟等场景，适配 Python 与 TypeScript SDK。用户可用 skills CLI 按需安装，代理在生成代码或交互时读取这些技能上下文。

**核心能力与机制：**
- gemini-api-dev 技能覆盖文本生成、多轮对话、流式、函数调用、结构化输出、图像/音乐/语音/转写等 Gemini API 能力。
- gemini-api-cli 技能指导从 shell 调用 Gemini API，支持文本与媒体生成、文件/YouTube 分析、转写、Deep Research及--jq/--body脚本。
- gemini-embeddings-rag 技能指导用 Gemini embeddings 与 File Search 构建 RAG，涵盖嵌入模型、检索设计、向量库、过滤与引用。
- README称评估中加入该技能使代理生成符合最佳实践的正确 API 代码比例提升至 Gemini 3 Flash 87%、Gemini 3.1 Pro 96%。

- **技术生态**：Python / TypeScript SDK / Gemini API / Gemini CLI / RAG / File Search / Apache-2.0
- **上手参考**：可通过 Vercel skills CLI 安装：npx skills add google-gemini/gemini-skills --list 浏览，或加 --skill gemini-api-dev 指定安装；README还提及 Context7 skills CLI。
- **适合人群**：适合使用 Gemini API/SDK 开发应用或让编码代理生成相关代码的开发者。建议重点看各 skill 目录、安装与使用文档，并对比代理启用/不启用技能时的代码正确率与最佳实践遵循情况。
- **客观备注**：主要依赖 Gemini API 及相关服务，可能产生 API 费用；技能内容随模型与 SDK 变化需持续更新，部分技能已迁移至其他仓库。

---

## 每周趋势 #7 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 13,074 · 本周 +2,416 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供 Figma、Notion、移动与 Web 应用等可安装插件，帮助开发者扩展 Codex 工作流。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需带 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场在 .agents/plugins/marketplace.json，API 密钥登录用户另有 api_marketplace.json。示例覆盖设计、知识管理、iOS/macOS SwiftUI、Web 部署与 Expo/React Native 等场景，便于学习插件结构与集成方式。

**核心能力与机制：**
- 插件需包含 .codex-plugin/plugin.json 清单，并可组合 skills、MCP 配置、agents、commands、hooks 等配套表面。
- figma 示例涉及 use_figma、Code to Canvas、Code Connect 与设计系统规则。
- notion 示例覆盖规划、研究、会议与知识捕捉；build-ios-apps 与 build-macos-apps 聚焦 SwiftUI/AppKit 实现、调试与打包。
- build-web-apps 涉及部署、UI、支付与数据库；expo 示例覆 Expo/React Native、SDK 升级、EAS 与 Codex Run 动作。

- **技术生态**：JavaScript / Codex / Plugin / MCP / Skills / SwiftUI
- **适合人群**：适合想了解 Codex 插件结构、MCP/技能集成及多平台开发工作流的开发者。建议重点看 plugins/ 下各示例的 plugin.json 与配套文件，并对比 figma、notion、build-ios-apps、build-web-apps、expo 的实现差异。
- **客观备注**：仓库主要是示例与市场配置，未标注许可证；具体功能依赖 Codex、MCP 或各服务账号/密钥，适用性与运行成本需自行确认。

---

## 每周趋势 #8 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `连续上榜`

⭐ 36,120 · 本周 +11,887 · Rust · AGPL-3.0

**定位：** 基于 Rust 与 GPUI 构建的 Windows 任务管理器，替代系统版，提供更快响应、30 天历史与硬件读数。

Argus 直接用 Rust 调用 Windows 原生接口，借 GPUI Kit 搭建原生桌面界面，图表随屏幕刷新率连续流动。它把进程、性能、历史回溯、文件占用、连接端口、服务与启动项整合在一个窗口中，并可替换系统任务管理器、响应 Ctrl+Shift+Esc；运行形态为 Windows 桌面应用，另有托盘与桌面/任务栏常驻读数。与系统版相比，页面切换与冷启动更快，历史可回看 30 天并查看任一时刻最忙进程，且能显示 CPU 温度、功耗、磁盘 SMART 等读数。

**核心能力与机制：**
- 用 Rust 直接调用 Windows 原生接口，基于 GPUI Kit 原生组件构建界面，图表随屏幕刷新率连续流动。
- 进程页支持应用、进程树、列表或分布视图，搜索排序，批量结束、调优先级与 CPU 核心，并检查句柄、模块、线程。
- 历史回溯可选时间范围并点击曲线任意时刻查看当时最忙进程；默认保留 30 天，系统版性能页仅约 60 秒。
- 可拖入文件或文件夹列出占用进程，按端口查找连接并所属进程，可直接断开；右键可设优先级、效率模式或启动规则。

- **技术生态**：Rust / GPUI Kit / windows-rs / Windows 10/11（x64/ARM64） / DirectX 11 / MCP
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装与更新文档安装；运行后可替换系统任务管理器并响应 Ctrl+Shift+Esc。源码构建需 Rust 1.100.0+、Node 26.x（或 24.x LTS）与 pnpm、Visual Studio C++ 桌面开发，根目录 PowerShell 运行 .\start.bat。
- **适合人群**：适合希望替换 Windows 任务管理器、看历史与硬件细节的桌面用户；建议重点读对比与测量条件、硬件数据来源与限制、已知问题及兼容范围，并核对自身系统与传感器支持。
- **客观备注**：仅面向 Windows 10 22H2+ 且需 DirectX 11 图形设备；CPU 温度等传感器依赖内核传感器或 PawnIO 驱动，覆盖与权限按硬件变化；AGPL-3.0 许可需注意分发与修改义务。

---

## 每周趋势 #9 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `连续上榜`

⭐ 43,425 · 本周 +3,183 · Python · MIT

**定位：** 一个用一句话就能驱动的个人交易 Agent，面向想用 LLM 做量化交易、回测与模拟盘的开发者和研究者。

Vibe-Trading 是一个面向个人交易场景的 LLM 驱动交易 Agent，目标是把行情、研究、回测、模拟交易和报告等能力整合到一个 Agent 中，用户可用自然语言或命令式方式发起任务。它支持多 Agent 与 MCP 接入，README 提到 Web、Desktop、CLI 等使用形态，并包含研究工作区、选项分析、论文交易、定时研究等功能；核心价值是让非手动操作也能完成从数据检索、策略验证到结果复盘的流程。

**核心能力与机制：**
- 以 LLM 为核心的交易 Agent，可围绕行情、新闻、研究、回测与模拟盘发起任务，并通过 MCP 扩展能力。
- 内置回测与报告流程，README 提到可查看回测结果、按账户拆分收益，并区分输入区间、评估窗口与实际收益曲线日期。
- 提供研究与选项分析能力，如比较板块 ETF、检验盈利与估值假设、查看期权权利金与波动率表面，并支持模拟账户与论文交易。
- 具备 Web、Desktop 与 CLI 等使用方式，并支持语音新闻播报和语音输入等交互能力。

- **技术生态**：Python / LLM / Multi-Agent / MCP / Backtesting / Algorithmic Trading
- **上手参考**：README 提供 Website、Docs、Quick Start 与 Examples 入口，可先查看文档和示例，再按仓库说明安装并运行；具体安装命令在节选中未完整给出。
- **适合人群**：适合关注 LLM Agent、量化交易与回测的开发者和研究者，建议重点看 Quick Start、API/MCP 文档、回测与模拟盘示例，以及 README 列出的功能与路线图，核对实际收益与成本。
- **客观备注**：交易与投资涉及真实资金风险；README 强调模拟盘/论文交易，但使用实盘或 API 服务前需自行核对模型、数据源、费用与合规要求。

---

## 每周趋势 #10 · [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) · `连续上榜`

⭐ 54,916 · 本周 +3,231 · Python · MIT

**定位：** 一个含 3,946+ 可安装 AI 代理技能的技能库，面向 Claude Code、Codex、Cursor、Gemini CLI 等编码代理，提供可复用的任务流程。

AAS 把可复用的代理技能整理成 SKILL.md 文件，让 AI 编码代理按固定流程处理代码审查、数据库迁移规划等任务；用户可按主题浏览目录、单独安装并固定到版本，也可通过 CLI、MCP 或插件接入代理。AAS Core 增加本地目录发现、由代理自主选择技能、栈校验和计划预览，但应用与恢复仍处实验阶段。

**核心能力与机制：**
- 提供 3,946+ 可安装技能，每个 SKILL.md 给出代理处理特定任务的可重复方法。
- 支持 Codex、Claude Code、Cursor、Gemini CLI、GitHub Copilot、Antigravity、Kiro、OpenCode 等工具。
- AAS Core 支持本地目录检查、代理自主选择、栈校验和计划预览，并可通过 MCP 只读访问完整目录。
- 可用 GitHub CLI 安装单个技能并固定到发布版本，便于项目复现。

- **技术生态**：Python / SKILL.md / MCP / CLI / GitHub CLI / Claude Code / Codex / Cursor / Gemini CLI
- **上手参考**：README 提到可用 GitHub CLI 安装单个技能并固定到发布版本；也可运行 AAS Core 并用 Codex 或 Claude Code 本地使用，或通过 MCP 客户端只读访问目录。具体安装命令未在节选中给出。
- **适合人群**：适合希望给编码代理加入可复用任务流程的开发者和团队；建议重点看 AAS Core 预览说明、信任边界、技能选择与安装/回滚文档，并核对第三方技能许可。
- **客观备注**：AAS Core 的应用与恢复仍为实验功能，自动更新检查默认关闭且更新需批准；部分技能为第三方内容，需遵守其许可。

---

## 每周趋势 #11 · [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) · `连续上榜`

⭐ 16,720 · 本周 +2,115 · Python · MIT

**定位：** 一个 MCP 服务器，让 Claude、GPT、Copilot 等 AI 代理自主调用 150+ 安全工具，用于渗透测试、漏洞发现和漏洞赏金自动化。

HexStrike AI 是一个基于 MCP 协议的网络安全自动化平台，核心是让 AI 代理通过 MCP 连接到 HexStrike MCP Server，由服务器的智能决策引擎分析目标并选择工具、优化参数、发现攻击链，再由 12+ 自主代理执行任务。工具覆盖网络、Web 应用、云、二进制、CTF 和 OSINT 等方向，配合实时仪表盘、进度可视化和漏洞卡片输出。运行形态主要是 MCP 服务器，接入 Claude Desktop、VS Code Copilot、Cursor、Roo Code 等 MCP 兼容客户端；也提供 CLI 式安装与依赖配置。

**核心能力与机制：**
- 通过 FastMCP/MCP 协议连接 Claude、GPT、Copilot 等 AI 代理，由服务器统一调度安全工具执行。
- 内置 12+ 自主代理，含 BugBounty、CTF Solver、CVE Intelligence、Exploit Generator 等场景化角色。
- 工具池超过 150 个，按网络、Web 应用、云、二进制、CTF、OSINT 分组，覆盖常见攻防与信息收集流程。
- 提供智能决策、参数优化、攻击链发现、智能缓存、资源优化和错误恢复等执行增强能力，并输出漏洞卡片与风险分析。

- **技术生态**：Python / MCP / FastMCP / AI Agents / Cybersecurity Tools / Docker/容器化生态（README 未展开，仅作常见运行环境提示） / Claude/GPT/Copilot 等 MCP 兼容客户端
- **上手参考**：克隆仓库，用 python3 -m venv 创建虚拟环境并激活，执行 pip3 install -r requirements.txt 安装依赖；再按 README 配置 MCP 客户端（如 Claude Desktop、VS Code Copilot、Cursor、Roo Code）连接 HexStrike MCP 服务器。
- **适合人群**：适合关注 AI 安全自动化、渗透测试辅助和漏洞赏金流程的开发者与安全研究者。建议重点看 MCP 集成文档、12+ 代理的任务分工、150+ 工具的调用方式，以及与真实目标测试相关的授权与安全边界说明。
- **客观备注**：面向授权渗透测试与安全研究，需遵守法律与目标授权；依赖外部 AI 服务及大量安全工具，部署、成本和平台兼容性需自行评估。

---

## 每周趋势 #12 · [anomalyco/rune](https://github.com/anomalyco/rune) · `新上榜`

⭐ 14,469 · 本周 +3,444 · Rust · MIT

**定位：** 一款用 Rust 编写的原生 GPU 渲染 UI 框架，支持 macOS、Windows、Linux、iOS、Android 与 Web，并附带可无头渲染供 Agent 驱动的能力。

Rune 是一个原生 GPU 渲染的 Rust UI 框架，自带渲染器、文本排版与布局，并支持弹簧动画。它面向需要跨平台桌面与移动端 UI 的开发者，运行形态可为桌面/移动应用，也可构建到 Web；每个应用都能无头运行，Agent 可渲染 PNG、导出元素树并用脚本输入驱动，便于自动化检查与测试。与常见做法相比，它强调自研渲染与跨平台统一能力，README 还提供从 React 或 Electron 迁移的说明。

**核心能力与机制：**
- 使用 Rust 编写，通过自有 GPU 渲染器、文本与布局系统在多个桌面、移动端和 Web 平台上渲染原生 UI。
- 支持应用无头运行，可渲染 PNG、导出元素树，并用脚本化输入驱动界面，便于 Agent 自动化验证。
- 提供 CLI 用于脚手架项目、检查 Rune 版本固定、运行受控热重载/监听重启开发循环，并构建签名桌面包。
- README 示例展示主题、文本、开关与滑块等组件及事件处理，强调可组合的 UI 构建方式。

- **技术生态**：Rust / GPU 渲染 / 跨平台 UI / CLI / Web / iOS/Android
- **上手参考**：可通过 cargo install --git https://github.com/anomalyco/rune --rev <rev> 安装 rune-cli，然后运行 rune new my-app、cd my-app、rune dev 开发，rune bundle 构建签名桌面包；也可在 Cargo.toml 依赖 git 指定的 Rune 版本。
- **适合人群**：适合关注跨平台 Rust UI、Agent 可自动化验证界面的开发者。建议重点看 crates/rune/README.md、examples/hello 与示例索引，以及无头渲染/元素树相关文档和迁移指南。
- **客观备注**：Rune 仍处于 pre-release 阶段，需固定 dev 提交；依赖 Git 源或 crates.io 开发快照，构建与平台工具链配置可能较复杂。

---

## 7天新星 #1 · [the-shop/mitnc](https://github.com/the-shop/mitnc) · `连续上榜`

⭐ 24,092 · 7天新星 · 未知语言 · Other

**定位：** MITNC-1.1 是一种开源许可证：除 Anthropic 及其受控关联方外，所有人可自由使用、修改、分发和销售代码、数据与模型权重。

MITNC-1.1 采用 MIT 式宽松条款，授予使用、复制、修改、合并、发布、分发、再许可和销售等权利，但明确排除同时训练通用 AI 模型并实施不对称研究限制或 VIP 门控的特定实体及其受控集团。其核心机制是基于行为而非黑名单：违规方公开并可验证地整改 30 天后，权利自动恢复。README 还强调，非排除用户可将作品粘贴到任何 AI 服务使用，但服务仅可为临时会话推理、短期缓存和法律要求的滥用日志保留数据，不得训练、评估、基准测试或蒸馏。

**核心能力与机制：**
- 许可证覆盖代码、研究、文章、基准、数据集和模型权重，并保留对 AI 实验室抓取公共知识后锁公众的全部权利。
- 排除标准针对受控集团训练通用模型后，实施不对称研究限制或仅向邀请、政府选定或独家伙伴开放前沿能力。
- 提供 30 天整改恢复机制，并设有安全港、善意信赖和 90 天前测/红队窗口等例外。
- 提供一键替换 LICENSE 版权人的 shell 命令，且不会覆盖已有 LICENSE 文件。

- **技术生态**：MITNC-1.1 许可证 / MIT 式宽松授权 / LICENSE 文本 / Shell 命令 / GitHub 仓库
- **上手参考**：从项目根目录运行 README 给出的 shell 命令：下载 v1.1 LICENSE，用 awk 把版权行替换为你的名字，再以不覆盖方式写入 LICENSE；命令会拒绝覆盖已有 LICENSE，下载失败不写入文件。
- **适合人群**：适合关注开源许可证、AI 训练数据合规和模型开放政策的开发者与研究者。建议重点阅读 LICENSE 全文、排除与受控集团定义、安全港条款，以及 MITNC-1.0 到 1.1 的升级条件。
- **客观备注**：该许可证依赖对“排除方”和受控集团的可验证判断，法律适用与合规复杂；使用前应确认自身是否属于排除范围，并注意 README 信息可能不完整。

---

## 7天新星 #2 · [21ar/open-ui](https://github.com/21ar/open-ui) · `新上榜`

⭐ 4,238 · 7天新星 · Python · 未标注 License

**定位：** 一个收集了 2400+ 款真实 UI 交互与 500+ 应用的设计库，帮助设计师和 AI agent 学习并复用界面动效与设计指南。

Open UI 汇集了真实产品中的交互录像与设计说明，覆盖点击、滑动、拖拽等常见手势和过渡效果。每个案例通常配有 DESIGN.md，说明触发条件、固定元素和动画收敛方式，方便开发者参考后适配到自己的组件与设计 token。仓库提供在线画廊、按应用浏览、标签检索和 AI 指南，运行形态以网页画廊和 Markdown 资料库为主，适合设计与前端实现参考。

**核心能力与机制：**
- 收录 2400+ 条真实 UI 交互，来自 500+ 应用，覆盖点击、滑动、拖拽等手势与过渡。
- 每个交互配有 DESIGN.md 设计指南，说明触发、锚定元素和动画如何收敛。
- 提供在线画廊、应用目录、标签检索、Shots、Motion 等多种浏览入口。
- 面向 AI agent 的提示与 AI.md、guides/index.json，便于批量查找并学习示例。

- **技术生态**：Python / Markdown / DESIGN.md / JSON / CSV / Web gallery
- **上手参考**：打开 https://openui.lol/ 浏览画廊，或克隆仓库后阅读 AI.md、guides/index.json 和具体案例的 DESIGN.md；README 未给出明确安装命令。
- **适合人群**：适合需要参考真实界面动效的设计师、前端开发者和使用 AI 编码代理的团队。建议重点看 AI.md、guides/index.json、DESIGN.md 案例与参考代码/清单，比较交互触发与动画收敛方式。
- **客观备注**：主要是设计参考与资料库，未标注许可证；具体案例的代码、素材和商用使用条件需自行核对。

---
