# GitHub 每日趋势总榜 · 2026-12-27

> 数据来源：GitHub 每日趋势 15 + 每周趋势 10 + 7天新星 5（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 19,601 · 今日 +1,276 · Python · MIT

**定位：** Horizon 是一款用 AI 生成每日新闻简报的个人新闻雷达，聚合多源信息并按个人偏好筛选、去重、总结，面向希望获取精选资讯的用户。

Horizon 把分散在 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等来源的资讯收集起来，经过评分、阈值过滤、话题去重和配额平衡，再用 AI 生成中英文 Markdown 简报。核心是“Processing Profiles”：为技术新闻、工程博客、财经、AI 创作者、飞行模拟等内容类型定义评分标准与输出结构，可按来源绑定或让 AI 自动选择，也可复制配置文件用 Markdown 自定义。支持 CLI 运行，也可通过 MCP 供 AI 助手调用单个阶段；结果可发布到 GitHub Pages，或发送到邮件、微信、Webhook 等渠道。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、OpenBB、GDELT、Google News 等多源聚合，部分来源可抓取评论或全文。
- 可自定义 0–10 评分规则与单项分数阈值，并按 profile 合并同一话题的重复报道，减少噪音。
- 用 Markdown 提示词和 JSON 块定义摘要、背景、解决方案或要点，并结合历史简报检索、网页背景和社区讨论补充上下文。
- 可限制总简报长度及分类或 profile 配额，避免单一热点挤占其他兴趣内容。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可参考仓库配置指南与配置文件说明，按需配置来源、profile 与推送渠道后通过 CLI 运行，或通过 MCP 集成到 AI 助手。
- **适合人群**：适合希望用 AI 整理多源新闻、并可按自己兴趣定制筛选与输出的开发者和信息爱好者。建议重点看配置指南、Processing Profiles 文档，以及来源接入、评分去重与多渠道推送的实际效果。
- **客观备注**：依赖多个来源服务与 LLM 能力，部分来源需第三方服务或额外配置；简报质量受模型、来源与规则影响，需关注成本与配置维护。

---

## 每日趋势 #2 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `连续上榜`

⭐ 8,038 · 今日 +512 · Python · MIT

**定位：** 面向 Claude Code、Codex、Grok、Antigravity 的 Agent 技能包，能把一句话请求变成 2D 游戏素材，甚至生成可在浏览器里玩的完整小游戏。

ASF 让 Agent 先生成一张主图，再为角色的每个动作生成独立视频片段，随后用确定性 Python 工具做抠图、关键帧提取、循环与时序校正、修复和打包，输出可导入 Godot、Aseprite 或网页游戏的精灵集。v1.0 还能基于这些素材构建 HD-2D 首领战、侧视关卡和俯视地图，产物是单个 HTML 文件，浏览器打开即可玩。其设计不预设自己的画风，提示只引导用户回答自己的问题。

**核心能力与机制：**
- 从一张批准的主图生成角色全部动作：每个动作一段视频，经软抠图、对齐、循环测量、重时和上色锁定处理。
- v1.0 可生成三种可玩游戏：HD-2D 首领战、带真实纵深的侧视关卡和可行走的俯视地图，均为单文件 HTML。
- 修复流程针对坏帧逐帧重绘，README 称测试中 12/12 帧完整；移动速度由脚部接触点测量，减少滑行。
- 地图与场景支持风、水、草、灯光等动态效果，并能处理行走遮挡与夜间灯光等表现。

- **技术生态**：Python / Claude Code 插件 / Codex CLI / Grok image-to-video / Godot / Aseprite / Web 游戏 / HTML
- **上手参考**：README 未给出完整安装命令；可按其面向 Claude Code（插件）、Codex、Grok 和 Antigravity 的说明，在对应 Agent 环境中使用 Agent 技能，并准备本地图像/视频生成路由与 Python 工具环境。
- **适合人群**：适合想用 Agent 批量制作像素/2D 游戏素材或快速原型的开发者与美术。建议重点看 v1.0 的游戏示例、提示与路由/提供商文档，以及抠图、修复、打包工具的实际输出和限制。
- **客观备注**：依赖外部图像/视频生成服务或本地 CLI，成本与可用性受路由影响；README 未说明完整安装、许可条款细节及所有平台兼容性。

---

## 每日趋势 #3 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 172,993 · 今日 +1,299 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，帮助开发者在多平台、多框架下生成专业级界面设计方案。

这是一个可接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等 AI 编码工具的设计技能，核心是把设计知识变成可调用的推理能力：根据项目需求分析目标、风格、配色、字体、布局与交互要点，输出针对性的设计系统建议。v2.0 强调 Design System Generator，可围绕具体业务场景生成完整设计方案；同时提供跨平台与框架的设计参考，适合在写代码前或写代码时统一视觉与交互质量。

**核心能力与机制：**
- Design System Generator 能分析项目需求，生成包含模式、风格、配色、字体、效果与避免事项的设计系统建议。
- 覆盖多个平台与框架，面向 Web、移动等 UI/UX 场景，可融入 AI 编码工作流。
- 提供设计知识与推理引擎，用于替代临时拼凑的审美判断，帮助生成更一致、可解释的界面方案。

- **技术生态**：Python / AI Skill / Claude Code / Cursor / Codex / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可按项目仓库与技能接入方式，将其作为 AI 编码工具的 skill 配置后使用。
- **适合人群**：适合经常用 AI 编码助手做前端/产品界面开发的开发者与设计协作人；建议重点看 v2.0 设计系统生成示例、支持平台与框架范围，以及输出结果的实际适配边界。
- **客观备注**：设计建议需结合真实业务、可访问性与品牌约束复核；README 示例标注部分性能与无障碍风险需自行验证。

---

## 每日趋势 #4 · [google/or-tools](https://github.com/google/or-tools) · `新上榜`

⭐ 15,311 · 今日 +207 · C++ · Apache-2.0

**定位：** Google 开源的组合优化求解器套件，提供 CP-SAT、线性规划、路由与图算法，面向运筹与优化问题的开发者。

OR-Tools 是 Google 开发的组合优化软件套件，用于求解排班、路由、资源分配等难以用简单公式处理的问题。它内置 CP* 与 CP-SAT 约束规划求解器、Glop 与 PDLP 线性规划求解器，并封装多种商业和开源混合整数求解器，同时提供装箱、背包、TSP、车辆路径及最短路径、最大流等图算法。核心用 C++ 编写，并提供 Python、C#、Java 封装，通常通过代码或示例调用，也有 Jupyter 笔记等学习材料。

**核心能力与机制：**
- 包含 CP* 与 CP-SAT 两套约束规划求解器，可处理约束和优化问题。
- 提供 Glop 与 PDLP 两个线性规划求解器，分别基于单纯形和一阶方法。
- 封装多种商业及开源混合整数求解器，并提供 MPSolver 与 MathOpt 接口。
- 内置装箱、集合覆盖、背包、TSP、车辆路径及最短路径、最小费用流、最大流、线性分配等算法。

- **技术生态**：C++ / Python / C# / Java / CMake / Bazel
- **上手参考**：README 说明可通过 CMake 或 Bazel 从源码构建，并提供二进制安装说明；也可访问 developers.google.com/optimization/introduction/installing 及入门教程。具体安装命令未在节选中给出。
- **适合人群**：适合运筹优化、调度、路由和组合问题的开发者。建议重点看开发者入门教程、Python 示例，以及 CP-SAT、线性规划和路由组件的对比与用法。
- **客观备注**：部分求解能力依赖商业或其他开源求解器；源码构建需 CMake/Bazel 及对应编译环境，具体限制以安装与文档为准。

---

## 每日趋势 #5 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 12,894 · 今日 +1,380 · Python · MIT

**定位：** 一个把任意网站逆向为类型化 API 客户端的工具：浏览或让 AI 代理操作页面，抓取网络流量并生成可用的 Python/JS/TS 等语言客户端。

它解决的痛点是手动打开 DevTools、复制 cURL 并拼接客户端的繁琐流程。使用时给出网站和目标（例如“获取 Apple 招聘列表”），浏览器会访问页面（可人工操作或由 AI 代理驱动），捕获网络请求到 HAR 文件，再由配置的模型读取流量并生成可运行的 API 客户端，输出语言包括 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C 和 PowerShell。产品形态主要是 CLI，也提供 RAE Desktop 桌面预览；支持 agent 模式（通过 Node 浏览器工具/浏览器 MCP 或 Vercel agent-browser）和 manual 模式（打开你已安装的 Chrome）。

**核心能力与机制：**
- 通过浏览器访问网站并捕获网络流量到 HAR，避免手动查看 DevTools 和复制 cURL。
- 读取 HAR 后由模型生成可工作的 API 客户端，支持 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 等多种语言。
- 提供 manual、agent、engineer 三种模式：人工驱动、AI 代理自主捕获，或对已有 HAR 重新生成客户端。
- Agent 模式可通过浏览器 MCP（Playwright 或 Chrome DevTools）或 Vercel agent-browser CLI 工作，并可安装 skill 供 Claude Code、Codex、Cursor、OpenCode 等编码代理调用。

- **技术生态**：Python / HAR 网络捕获 / Node.js 浏览器自动化 / Playwright / Chrome DevTools MCP / LLM 代码生成 / CLI / Desktop
- **上手参考**：可用 `uv tool install reverse-api-engineer` 或 `pip install reverse-api-engineer` 安装；然后运行 `reverse-api-engineer`，输入类似“fetch all apple jobs from their careers page”的指令，浏览器打开后操作并关闭，生成客户端到当前目录。也可先运行 `npx skills add kalil0321/reverse-api-engineer` 让编码代理学会驱动 CLI。
- **适合人群**：适合想快速把网站数据接口或招聘、搜索等页面变成可调用客户端的开发者。建议重点看 HAR 捕获与重新生成流程、agent/manual 模式差异，以及生成客户端的示例与 README，尤其注意登录态、Cookie/Token 记录和平台支持限制。
- **客观备注**：捕获会包含所访问站点的 Cookie 和令牌，需注意敏感信息处理；依赖配置模型与浏览器/Node 环境，部分平台安装受 cryptography 依赖支持限制。

---

## 每日趋势 #6 · [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) · `新上榜`

⭐ 11,017 · 今日 +253 · TypeScript · MIT

**定位：** 一个可用于 GitHub PR 与 issue 的通用 Claude Code 动作，能回答代码问题、审查改动并实现代码变更。

它是 Anthropic 推出的 GitHub Action，接入 GitHub 工作流后，可在 PR 或 issue 中由 Claude 回答代码/架构/编程问题、审查 PR 改动并提交代码修改。触发方式包括响应 @claude 提及、issue 指派或带明确提示词的自动化任务；会根据工作流上下文智能判断激活与执行模式。动作运行在你的 GitHub runner 上，模型调用可走 Anthropic 直连 API、AWS Bedrock、Google Vertex AI 或 Microsoft Foundry，并可通过 GitHub API、文件操作等工具辅助完成任务。

**核心能力与机制：**
- 可根据 @claude 提及、issue 指派或显式提示词自动判断是否激活及选择执行模式，无需额外配置。
- 能分析 PR 变更并提出改进建议，也可实现简单修复、重构甚至新功能。
- 可在 PR 评论和评审中交互，并用带勾选的进度指示动态展示任务完成情况。
- 可输出经过校验的 JSON，并自动映射为 GitHub Action 输出，供复杂自动化使用。

- **技术生态**：TypeScript / GitHub Actions / Claude Code / Anthropic API / AWS Bedrock / Google Vertex AI
- **上手参考**：在终端运行 Claude Code，执行 /install-github-app 引导安装 GitHub App 并配置所需密钥；需仓库管理员权限，且仅适用于直接使用 Anthropic API 的用户。其他云提供商请参考文档。
- **适合人群**：适合希望在 GitHub 上自动做代码审查、问题答疑和简单实现的团队与开发者。建议重点看 Solutions Guide 中的自动 PR 审查、路径触发、外部贡献者处理等示例，以及 Setup/Security 文档。
- **客观备注**：依赖 GitHub 仓库权限与所选模型提供商服务；需管理员安装 App/配置密钥，且自动化可能产生 API 调用成本与代码变更风险。

---

## 每日趋势 #7 · [thesysdev/openui](https://github.com/thesysdev/openui) · `连续上榜`

⭐ 26,792 · 今日 +938 · TypeScript · MIT

**定位：** OpenUI 是一个开放的生成式 UI 标准与全栈框架，用紧凑流式语言让 LLM 输出可交互 UI，面向聊天与助手开发者。

OpenUI 把模型输出从纯文本扩展为结构化 UI：开发者先定义组件库，系统据此生成提示词，LLM 流式输出 OpenUI Lang，客户端解析器逐 token 渲染成真实组件。核心与运行时解耦，支持 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose，并通过 @openuidev/channels 在 Slack、Teams、Discord、Telegram、WhatsApp 渲染原生交互卡片；React 另附组件库与开箱聊天界面。

**核心能力与机制：**
- OpenUI Lang 面向流式输出设计，比 JSON 最多减少 67% token，降低长 UI 生成成本与延迟。
- 框架无关核心解析与提示生成，React/Vue/Svelte/Angular/SwiftUI/Jetpack Compose 可消费同一流式输出。
- 组件库可生成模型可用的系统提示，限定模型可生成的组件，支持图表、表单、表格、布局等。
- 可在 Slack、Teams、Discord、Telegram、WhatsApp 输出原生交互卡片，而非普通 Markdown。

- **技术生态**：TypeScript / OpenUI Lang / React / Vue / Svelte / Angular / SwiftUI / Jetpack Compose / AG-UI / LangChain / LangGraph / Slack / Microsoft Teams / Discord / Telegram / WhatsApp
- **上手参考**：执行 npx @openuidev/cli@latest create --name genui-chat-app，按向导生成带流式渲染、内置 UI 与 OpenUI Lang 支持的示例应用；也可访问 Playground 试用。
- **适合人群**：适合正在做 LLM 聊天、Copilot 或交互式产品的前端与全栈开发者，尤其希望跨框架复用生成式 UI 组件。建议重点看 OpenUI Lang 规范、组件库到提示词的生成机制，以及各框架运行时与 AG-UI 集成文档。
- **客观备注**：依赖 LLM 服务与模型输出质量，生成 UI 可能需组件库与提示词配合；跨平台运行时与聊天平台适配复杂度较高。

---

## 每日趋势 #8 · [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · `连续上榜`

⭐ 61,888 · 今日 +433 · Go · Apache-2.0

**定位：** 阿里开源的 AI 代码审查 CLI 工具，面向开发者与 CI 场景，通过确定性流水线加 LLM Agent 生成精确到代码行的审查意见。

Open Code Review 读取 Git  diff，交由具备工具调用能力的 Agent 处理：Agent 可读取完整文件、搜索代码库、查看其他改动文件获取上下文，并输出带行号精确度的结构化审查评论。其核心是“确定性工程 + Agent”混合架构：文件筛选、规则匹配、文件打包等关键步骤由工程逻辑保证，Agent 负责深层推理；相关文件被打包成审查单并以隔离上下文的子 Agent 并行处理，适合大型变更集。另有 ocr scan 可审查整个文件，适合无明显 diff 的代码库或目录。

**核心能力与机制：**
- 读取 Git diff 并调用可配置 LLM，Agent 能读全文件、搜索代码库、检查其他改动文件，生成行级精确的结构化审查意见。
- 用确定性工程做硬约束：精确筛选需审查文件、按相关性打包文件并用隔离上下文的子 Agent 并行审查，减少大变更集遗漏与位置漂移。
- 内置多语言规则集，含 NPE、线程安全、XSS、SQL injection 等检查；另有 ocr scan 可审查整个文件，适用于无明显 diff 的代码库或目录。
- 支持 OpenAI 与 Anthropic 兼容的模型端点，仅配置模型端点即可开始使用。

- **技术生态**：Go / LLM Agent / Tool Use / Git diff / OpenAI 兼容 API / Anthropic 兼容 API / CLI
- **上手参考**：README 称只需配置模型端点即可开始使用；具体安装与启动命令未在提供的节选中给出。
- **适合人群**：适合希望在 CI 或日常代码审查中获得更稳定、可并行、大变更集覆盖的团队或开发者。建议重点看确定性流水线与 Agent 协作的设计、文件打包与并行策略，以及 AACR-Bench 的 F1、精确率、召回率、耗时与 token 消耗对比。
- **客观备注**：依赖可配置的 LLM 服务，审查质量与成本受模型、token 消耗和审查时长影响；具体平台与安装细节需以完整 README 为准。

---

## 每日趋势 #9 · [google-gemini/demolab](https://github.com/google-gemini/demolab) · `连续上榜`

⭐ 10,782 · 今日 +740 · JavaScript · Apache-2.0

**定位：** Google Gemini 团队维护的技能库，提供 deep-research、前端设计、Nano Banana 3 视觉与动效等可复用提示与脚本，供 AI 编码助手直接调用。

DemoLab 是一套面向 AI 编码助手的“技能”（Skills）集合，用于在任务需要时注入设计方向、工作流与工具调用指引，避免把全部内容塞进提示词。仓库内含 deep-research（并行子代理检索、核验来源并合成带引用报告）、gemini-frontend-design（网页与 Web 应用的版式、配色、排版、图像与动效指引）、nano-banana-parallax（用 Gemini Nano Banana 3 原生透明度、Node.js + sharp RGBA 管线与 Playwright 像素对比 QA 做滚动驱动的 4K 多平面 2.5D 视差站点），以及 research-visuals（把 deep-research 的证据转为 HTML/SVG 图表、图解与地图）。安装方式包括 Vercel skills CLI、Context7 skills CLI、Antigravity AGY CLI 与 Claude Code 等，形态更像可安装的插件/技能包，而非独立 Web 服务。

**核心能力与机制：**
- deep-research 用并行子代理独立检索、核验一手来源并综合出带引用报告，README 称在数百次盲评中 Gemini 4 评审更偏好该技能输出超过 90%。
- gemini-frontend-design 针对 Gemini 4 模型的设计特性整理版式、配色、排版、定制图像、文案与动效指引，README 称其前端设计在评估中优于无技能 67%、优于第三方设计技能 75%。
- nano-banana-parallax 面向 Gemini Nano Banana 3 的原生图像透明度，结合 Node.js + sharp RGBA 管线与 Playwright 像素对比 QA，做滚动驱动的 4K 多平面 2.5D 视差叙事站点。
- research-visuals 把 deep-research 的验证证据转为 HTML/SVG 图表、图解、插画与地图并保留原生表格；README 称在 40 话题盲评中与 deep-research 单独使用及 Mermaid 图比较，胜率达 97.5%。

- **技术生态**：JavaScript / Node.js / sharp / Playwright / HTML/SVG / Gemini Nano Banana 3
- **上手参考**：可用 Vercel skills CLI 单项安装，如 npx skills add google-gemini/demolab --skill deep-research；也可用 npx ctx7 skills install /google-gemini/demolab deep-research，或对 Antigravity 运行 agy plugin install https://github.com/google-gemini/demolab；Claude Code 另有注册命令（README 节选被截断）。
- **适合人群**：适合正在用 AI 编码助手做研究、网页设计或交互 demo 的开发者与团队；建议重点看各 skill 目录的说明与评估数据，并对比 deep-research 单独/搭配 research-visuals 的输出，以及 nano-banana-parallax 的视差与无障碍对比测试。
- **客观备注**：依赖 Gemini 模型与 Nano Banana 3 等特定能力，部分效果与评估以该模型为前提；安装与使用需对应 CLI/包管理器，README 节选被截断，完整安装与平台支持需以仓库文档为准。

---

## 每日趋势 #10 · [future-agi/future-agi](https://github.com/future-agi/future-agi) · `新上榜`

⭐ 6,479 · 今日 +906 · Python · Apache-2.0

**定位：** 面向 LLM 与 AI Agent 的开源端到端平台，覆盖追踪、评估、模拟、数据集、网关与护栏，可自托管。

Future AGI 把 Agent 每次运行的 trace、评估与模拟数据，串成一条围绕 Agent 的改进闭环：先逐步追踪每次运行，再评估通过与失败原因，模拟真实用户测试，定位修复并验证后再上线，最后用网关和护栏保护线上流量，新运行继续被追踪。平台提供 Python/TypeScript/Java/Go/C# 等 SDK，支持自托管 Docker 部署，也可使用免费云端；从单一能力开始用，数据与评估可复用。

**核心能力与机制：**
- 逐步追踪 Agent 每次运行，含会话、用户、实时评估、仪表盘、告警与错误反馈，便于定位问题。
- 提供 Agent、LLM 与代码评估、Jev、组合评估、数据集、实验与 CI 评估，说明通过或失败原因。
- 用围绕 Agent 构建的测试世界模拟真实用户，支持文本与语音、场景与人格，并可从真实流量生成场景。
- 通过网关统一模型 API，支持路由与回退、护栏、缓存、密钥与预算、日志分析、影子实验及 MCP/A2A。

- **技术生态**：Python / TypeScript / Java / Go / C# / Docker
- **上手参考**：克隆仓库后运行 ./bin/install（Windows 为 .inegister.ps1），安装器写入 .env、提示创建初始管理员账户，拉取约 800 MB 镜像并执行首次启动数据库迁移（通常 10–15 分钟，最低硬件可达 20 分钟）；随后在应用中获取 API 密钥，并用 pip 安装 SDK 后通过 fi-instrument 启动应用以开启自动追踪。
- **适合人群**：适合需要评估、观察和改进 LLM/Agent 应用的团队，尤其希望自托管并统一追踪、评估与护栏。建议重点看 Trace、Evaluate、Simulate、Improve 与 Gateway/Guardrails 文档，以及 CI 评估和自托管部署限制。
- **客观备注**：自托管需 Docker Compose v2.24+、2 vCPU 和 4 GB 内存，首次启动与迁移可能耗时较久；云端使用涉及账户与 API 密钥，功能与成本以实际服务为准。

---

## 每日趋势 #11 · [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · `新上榜`

⭐ 7,274 · 今日 +71 · Python · MIT

**定位：** 面向 LinkedIn 运营的 Claude Code/Codex 技能包，12 个技能帮你写帖子、评论并分析动态，发布前需人工确认。

这是一个为 Claude Code、Codex 等代理提供的 LinkedIn 内容工程技能集合，包含 12 个技能，用于撰写贴近个人语气的帖子、评论和回复、分析信息流并制定发布节奏。其核心思路是先由代理起草内容、识别并去除 AI 常见表达，再等待用户批准后再发布，避免自动发布。使用方式是把技能安装到 Claude Code/Codex、Claude Desktop、OpenClaw、Hermes Agent 或通过 skills CLI 调用，主要在终端或代理对话中使用；同一团队还提供了 X、Instagram、YouTube 等平台的对应技能包。

**核心能力与机制：**
- 12 个 Claude Code 与 Codex 技能，覆盖 LinkedIn 帖子、评论、回复撰写、信息流分析和发布节奏规划。
- 以用户语气起草内容，并主动去除 AI 常见表达，力求让文字更像人工写作。
- 设计为先草稿、再人工批准，发布前需要用户确认，降低未经审核自动发布的风险。
- 提供多平台安装路径，包括 Claude Code、Codex、Claude Desktop、OpenClaw、Hermes Agent 和通用 skills CLI。

- **技术生态**：Python / Claude Code / Codex / Claude Desktop / OpenClaw / Hermes Agent
- **上手参考**：Claude Code 可在终端执行 `/plugin marketplace add sergebulaev/linkedin-skills` 并 `/plugin install linkedin-skills@linkedin-skills`；也可克隆仓库到工作目录让技能自动加载。Codex 则用 `codex plugin marketplace add sergebulaev/linkedin-skills` 后安装插件。Claude Desktop 需在 Customize 的 Plugins 标签通过仓库添加市场并同步。
- **适合人群**：适合经常在 LinkedIn 发布内容、希望借助代理起草但又保留人工把关的个人或团队。建议重点看 12 个技能的具体任务边界、发布审批流程，以及各平台安装说明，尤其注意 Claude 付费计划与代码执行要求。
- **客观备注**：依赖 Claude/Codex 等付费计划或代理环境，部分平台安装需额外配置；技能只起草并等待批准，实际发布与内容质量仍需用户审核。

---

## 每日趋势 #12 · [meta/astryx](https://github.com/meta/astryx) · `新上榜`

⭐ 37,833 · 今日 +183 · TypeScript · MIT

**定位：** Meta 开源的 React 19 设计系统，提供 150+ 无障碍组件与主题，面向开发者和 AI 代理，减少样式锁定与搭建成本。

Astryx 是 Meta 内部八年沉淀、服务 13,000+ 应用的开源设计系统，现处 Beta。它基于 React 19+ 与 StyleX 构建，提供 150+ 无障碍组件、品牌主题、暗模式和模板；消费者只需导入预构建 CSS 和使用类型化 React 组件，无需构建插件或额外样式库。其设计强调组件可自由组合、可通过 className 用 Tailwind/CSS 模块/普通 CSS 覆盖，主题以 CSS 自定义属性覆盖实现，CLI 还能生成 AGENTS.md/CLAUDE.md 供 AI 助手参考。

**核心能力与机制：**
- 导出底层构建块，支持任意层级组合；swizzle 可把组件完整源码 eject 到项目中自主拥有。
- StyleX 仅用于作者样式，消费者可用 className 混入 Tailwind、CSS 模块或普通 CSS，避免样式锁定。
- 主题由 CSS 自定义属性覆盖组成，可在不 fork 或包裹组件源码的情况下定制外观。
- CLI 提供组件文档、模板、脚手架、主题和 codemods，并可写入 AGENTS.md/CLAUDE.md 辅助 AI 编码。

- **技术生态**：React 19+ / TypeScript / StyleX / CSS 自定义属性 / CLI / Tailwind/CSS 模块/普通 CSS
- **上手参考**：安装 @astryxdesign/core、@astryxdesign/theme-neutral、@stylexjs/stylex，并安装 CLI；运行 npx @astryxdesign/cli init 完成一次设置，按提示导入样式与主题。
- **适合人群**：适合使用 React 的团队及希望 AI 辅助构建一致 UI 的开发者；可重点看核心组件与主题文档、CLI 命令，以及与现有 Tailwind/样式方案的集成方式。
- **客观备注**：目前处于 Beta 阶段，依赖 React 19+ 及 StyleX 相关包；CLI 全局/项目安装方式需按项目选择，具体兼容性与稳定性需自行验证。

---

## 每日趋势 #13 · [RxinnotRstar/Rxinns-video-museum](https://github.com/RxinnotRstar/Rxinns-video-museum) · `新上榜`

⭐ 6,320 · 今日 +930 · JavaScript · 未标注 License

**定位：** 一个收录互联网失传梗视频的 GitHub 仓库，面向怀旧与网络文化爱好者，提供网页目录按需播放。

该仓库自2021年起收录一些曾在互联网走红、如今难以找到的“失传”视频，收录标准包括曾成为梗、因故难以获取、不涉及法律政治红线，且所有者认为可收录。用户可通过 GitHub Pages 打开视频博物馆，从目录选择视频；构建产物只含网页与目录索引，视频按需从仓库读取。因 GitHub 不允许上传大文件，部分视频以分卷压缩包形式存放。

**核心能力与机制：**
- 收录曾互联网走红、成为梗但如今难以轻易找到的视频，纪念十年前那个“狠活”的时代。
- 提供 GitHub Pages 视频博物馆，通过目录选择视频播放，移动、改名、删除后由 GitHub Actions 更新目录。
- 视频文件不随构建产物发布，选择后才从仓库按需读取原片；大文件用分卷压缩包规避 GitHub 上传限制。

- **技术生态**：JavaScript / GitHub Pages / GitHub Actions / GitHub 仓库 / 视频文件
- **上手参考**：打开 README 提供的 GitHub Pages 视频博物馆链接，从目录选择视频即可播放；如需下载，需获取同名全部分卷压缩包并解压任意一个分卷。
- **适合人群**：适合对网络梗、失传视频和怀旧互联网文化感兴趣的用户；建议重点看仓库目录结构、视频提交与 GitHub Actions 自动更新逻辑，以及分卷压缩包的下载与解压说明。
- **客观备注**：视频可能因格式编码不被浏览器支持而无法直接播放；GitHub 可能被部分屏蔽，镜像不保证稳定，且不应在镜像站登录账号。

---

## 每日趋势 #14 · [opendatalab/MinerU](https://github.com/opendatalab/MinerU) · `新上榜`

⭐ 86,312 · 今日 +71 · Python · Other

**定位：** MinerU 能把 PDF、扫描件和 Office 文档转成 LLM 友好的 Markdown 或结构化 JSON，适合 Agent 读取长文档并保留表格、公式、图表与页码引用。

MinerU 面向文档解析与数据提取，处理 PDF、图片和 Office 文件，支持 OCR、布局分析、表格与公式识别，并输出 Markdown 或结构化 JSON。它提供 Web 试用、本地 CLI、Agent Skill 与可选 WebUI/Doclib 服务形态；CLI 可用 mineru-kit parse 转换文档，也可通过 mineru parse/read/search 配合缓存与检索。新版 4.5 强调更宽的文档覆盖、扫描件倾斜与透视校正，以及不同解析层级在质量、速度与模型大小上的权衡。

**核心能力与机制：**
- 支持超高、超宽和展开类文档，并自动校正扫描件或照片中的倾斜与透视失真。
- 在 OmniDocBench 1.6 得 95.71，并在 Real5-OmniDocBench 得 95.07、Wild-OmniDocBench 得 91.85。
- Basic 版以更小模型和更快 GPU 解析速度实现更强表格解析，默认包在 Windows/Linux ONNX GPU 上约快 3 倍。
- 核心包精简至 1.1 MB，WebUI 拆为可选 mineru-webui 包，并提供多格式离线预览与 Doclib 多语言全文搜索。

- **技术生态**：Python / PDF / Office 文档解析 / OCR / 布局分析 / Markdown / JSON 输出 / ONNX / Torch
- **上手参考**：可先用网页 demo 试用；本地使用可安装 MinerU Skill 或 CLI，运行 mineru-kit parse report.pdf -o report.md 导出 Markdown，或加 -f middle_json 导出 JSON。首次运行可能下载模型。
- **适合人群**：适合需要批量解析 PDF、扫描件和 Office 文档、并把内容交给 AI Agent 的开发者与研究者。建议重点看 4.x 解析层级指南、CLI 命令、Doclib 服务及 OmniDocBench/Real5/Wild 测试对比。
- **客观备注**：依赖模型下载与计算资源，解析速度和成本随文档复杂度、层级与硬件变化；远程服务可能涉及文档上传，需注意隐私与授权。

---

## 每日趋势 #15 · [agegr/pi-web](https://github.com/agegr/pi-web) · `新上榜`

⭐ 9,299 · 今日 +157 · TypeScript · MIT

**定位：** Pi Web 是 pi 编码代理的本地浏览器界面，面向开发者，能在浏览器中会话、运行代理、配置模型并查看项目文件。

Pi Web 是 pi 编码代理的本地浏览器 UI，复用 pi 的本地配置与会话文件，可在浏览器中浏览、恢复、重命名、导出和删除对话，运行代理回合，配置模型与资源，并检查项目文件。它提供按项目分组的会话工作区、两种分支方式、引用其他会话、项目文件浏览与上传、Git 差异查看、文件预览、Git worktree 切换，以及 Web 端模型与插件配置。运行形态是本地 Web 服务，可通过 npm 或桌面应用启动，默认绑定 127.0.0.1:30141。

**核心能力与机制：**
- 会话按项目分组，支持浏览、恢复、重命名、导出、删除，并显示运行状态、上下文用量、成本和压缩详情。
- 可从早期消息新建独立会话，也可在当前会话内编辑分支；Composer 输入 # 可引用其他会话的有限历史。
- 可浏览上传项目文件、查看 Git 差异，预览源码、Markdown、图片、音频、PDF 和 DOCX，并自动刷新。
- 可在 Web 端管理提供商登录、API 密钥、模型、模型测试、插件包和技能；支持多种语言界面。

- **技术生态**：TypeScript / Node.js 22.19.0+ / npm / Web UI / PWA / Git
- **上手参考**：Node.js 22.19.0 或更新。运行 npx @agegr/pi-web@latest，若浏览器未自动打开，访问 http://127.0.0.1:30141；也可全局安装后执行 pi-web。
- **适合人群**：适合希望在浏览器中使用 pi 编码代理、管理会话与项目文件的开发者。建议重点看会话与分支机制、Git/worktree 支持，以及 Web 配置与模型测试文档。
- **客观备注**：依赖本地 pi 配置与会话文件；默认仅绑定本地回环地址，公开访问需注意密码、主机与 iframe 安全设置。

---

## 每周趋势 #1 · [google/GNM](https://github.com/google/GNM) · `连续上榜`

⭐ 10,183 · 本周 +7,764 · Python · Apache-2.0

**定位：** Google 开源的 3D 人体参数化模型生态，提供高保真头部模型与单目图像/视频拟合工具，面向计算机视觉与图形开发者。

GNM（Generative aNthropometric Model，读作 genome）是一个 3D 人体参数化模型生态，核心是 3D 形变模型（3DMM）家族：用统计参数描述人体/头部几何与外观，支持语义参数采样。当前开源包含 GNM Shape（GNM Head 头部/面部模型，含皮肤、眼球、牙齿、舌头等可控部位；GNM Body 预览版覆盖全身、头部和手部）与 GNM Head Prediction（把无约束 RGB 图像和单目视频拟合/重建为表达性 3D 头部网格）。形态库支持 NumPy、JAX、PyTorch、TensorFlow 多后端；预测与渲染依赖 Mitsuba 等。形态与预测分包，适合研究与应用开发。

**核心能力与机制：**
- GNM Head 是高保真人类头部统计 3D 模型，覆盖头部/面部几何，并可控皮肤、眼球、牙齿、舌头等部位。
- GNM Body 预览提供统一全身、头部和手部几何，解耦骨架与软组织身份、面部表情与关节姿态。
- GNM Head Prediction 可将无约束 RGB 图像和单目视频转换为表达性 3D GNM Head 网格。
- GNM Shape 支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端，便于集成到不同流程。

- **技术生态**：Python 3.12+ / 3D Morphable Models (3DMM) / NumPy / JAX / PyTorch / TensorFlow / Mitsuba / LLVM / ffmpeg / Apache-2.0
- **上手参考**：README 要求 Python 3.12+，先用 mamba/conda/venv/uv 等创建干净虚拟环境；安装前需准备 LLVM 与 ffmpeg 等运行依赖（Mitsuba 渲染默认用 CPU 的 llvm_ad_rgb，NVIDIA CUDA 可选 GPU）。具体安装命令在 README 安装节，截断内容未完整给出。
- **适合人群**：适合做 3D 人体/头部重建、数字人、计算机视觉与图形的研究者和开发者。建议重点看 GNM Shape 与 GNM Head Prediction 的 README、技术报告，以及多框架后端和渲染/拟合示例，按需评估 LLVM/ffmpeg 等依赖与 GPU 配置。
- **客观备注**：预测与渲染依赖 Mitsuba、LLVM、ffmpeg 等外部组件，配置较繁琐；GNM Body 仍为预览版，功能与稳定性可能不完整。

---

## 每周趋势 #2 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 13,726 · 本周 +8,807 · TypeScript · MIT

**定位：** 面向编码代理的电影化发布片与动画设计技能：用自然语言需求生成可编辑的 Remotion 动画代码，并导出成片。

Cinetic Studio 是一个给编码代理用的动画/电影设计技能：你提供发布片、功能演示、产品更新或解说的简报，代理负责写脚本、制作画面、配乐剪辑并检查导出，最终交付成片以及可修改的源码。它基于 Remotion 工作流，适合在 Claude Code、Codex 等代理环境中使用；新片用 Cinetic Studio，已有项目可继续用 cinetic。README 还提到 3.1 版支持把动态镜头放进单词、沿路径变形文字，并按语音为词语分配时间。

**核心能力与机制：**
- 代理根据发布、功能演示、产品更新或解说简报，撰写脚本、制作动画、配乐剪辑并检查导出。
- 输出电影成片以及可编辑源码，便于后续改文案、配色、镜头和结构。
- 3.1 支持把动态镜头放进单词、沿路径变形文字，并用录音语音为词语逐字计时。
- 提供示例与编辑地图，可改单词、逐帧检查切分，也可试四秒循环等片段。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex / FFmpeg / Python
- **上手参考**：可在终端运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio；也可把 skills/cinetic-studio 目录复制进代理的 skills 目录。Claude Code 还可用 /plugin marketplace add Leonxlnx/cinetic 后 /plugin install cinetic@cinetic。
- **适合人群**：适合想用代码制作产品发布片、功能演示或解释性动画的开发者和产品团队。进仓库可重点看 Cinetic Studio 技能说明、Remotion 套件、示例项目与编辑/导出流程，并对比自己已有动画工作流。
- **客观备注**：依赖编码代理与本地渲染工具链；README 提到本地工具需 Python 3.10+、FFmpeg，逐帧 Canvas 导出还需 Playwright 和 Chromium，具体成本与平台适配需自行确认。

---

## 每周趋势 #4 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `连续上榜`

⭐ 12,887 · 本周 +2,021 · C++ · MIT

**定位：** 面向 AI 训练与推理的高性能分布式文件系统，借助 SSD、RDMA 与强一致协议，提供共享存储层。

3FS（Fire-Flyer File System）面向 AI 训练和推理的海量数据与 checkpoint 需求，采用 disaggregated 架构，把数千块 SSD 和数百个存储节点的吞吐与带宽整合为共享存储，应用按普通文件接口访问，无需学习新存储 API。它用 stateless 元数据服务加事务性 KV 存储（如 FoundationDB）实现元数据，并通过 CRAQ 提供强一致；I/O 方面提供 FUSE、USRBIO（用户态环形 I/O）以及原生文件系统/blob 客户端。vnext 分支新增 erasure coding 与专用 KVCache client，后者经 chunk API 直连存储服务，替代把 KVCache 存为普通文件的方式。

**核心能力与机制：**
- disaggregated 架构汇聚大量 SSD 与存储节点网络带宽，应用以 locality-oblivious 方式访问存储资源。
- 用 Chain Replication with Apportioned Queries（CRAQ）实现强一致，简化分布式应用代码。
- 提供 FUSE、USRBIO 以及原生文件系统/blob 客户端，支持无 FUSE 挂载的直接访问。
- 为推理提供 KVCache 存储：用 300 节点实例缓存约 100 PiB，报告日均读 6.3 TiB/s、峰值 10.8 TiB/s，并维持较高命中率与较长 TTL。

- **技术生态**：C++ / RDMA / SSD / FUSE / USRBIO / FoundationDB
- **上手参考**：克隆后执行 git submodule update --init --recursive 更新子模块；目标主机需 x86_64 的 SSE4.2/AVX2，或 ARM64 的 ARMv8-A 且 LSE。仓库提供 Docker 构建环境（推荐），并有 docker/README.md 运行容器文档。
- **适合人群**：适合构建大规模训练数据准备、dataloader 随机访问、并行 checkpoint 与推理 KVCache 共享存储的团队。建议重点看 vnext 的 EC 与 KVCache client 文档、native filesystem/blob 客户端，以及 fio USRBIO 基准与生产集群性能数据。
- **客观备注**：依赖 RDMA 网络与 SSD 等硬件，部署和调参复杂；性能数据来自特定生产集群，需自建环境验证；vnext 功能可能与主干不一致。

---

## 每周趋势 #5 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 14,668 · 本周 +3,827 · Rust · MIT

**定位：** 一款本地优先、无需机器人加入会议的开源 AI 笔记本，支持私密会议记录、本地转写与 SQLite 存储。

anarlog 是一个面向会议的开源 AI 笔记本，定位为 Granola 的替代方案。它不向会议发起机器人加入，而是监听本机设备音频，可在本地完成转写，并把笔记保存在本地 SQLite 数据库中，强调隐私与 BYOK（自带密钥）。它是用 Rust 编写的原生桌面应用，基于 GPUI 构建，提供桌面安装与使用形态；macOS 15+ 支持，Windows 与 Linux 仍为 beta。

**核心能力与机制：**
- 无需机器人加入会议，直接监听设备音频来记录与转写，避免占用会议参与者名额。
- 支持本地转写：Apple Silicon 上可用 Soniqo/Apple Speech 实时转写，内置 Whisper 模型也可在设备上批量转写。
- 笔记与数据保存在本地 SQLite 数据库，配合 BYOK 让用户自行选择或管理模型/密钥。
- Rust + GPUI 原生桌面应用，面向桌面会议场景，提供 macOS、Windows、Linux 安装渠道（后两者为 beta）。

- **技术生态**：Rust / GPUI / SQLite / 本地转写（Whisper / Soniqo / Apple Speech） / BYOK / MCP
- **上手参考**：macOS 15+ 可执行 `brew install --cask anarlog`；Windows 10/11 x64 先安装 VC++ 运行时再用 winget 安装；Linux 按 Debian/Ubuntu APT、Arch PKGBUILD 或 AppImage 等方式安装（Windows/Linux 为 beta）。
- **适合人群**：适合希望本地记录会议、减少对云服务依赖的开发者与职场用户。建议重点看本地转写能力与平台支持矩阵、BYOK 配置，以及 SQLite 数据与隐私/合规文档。
- **客观备注**：Windows/Linux 仍为 beta，平台与硬件支持有限；本地实时转写依赖 Apple Silicon 等条件，部分场景需本地服务器或自选提供商。

---

## 每周趋势 #6 · [NVIDIA/garak](https://github.com/NVIDIA/garak) · `连续上榜`

⭐ 13,366 · 本周 +2,811 · Python · Apache-2.0

**定位：** NVIDIA 出品的 LLM 漏洞扫描器 garak，面向红队与开发者，用 190+ 探针测试模型或应用是否存在幻觉、数据泄露、提示注入、越狱等风险。

garak 是一个命令行工具，用于检查 LLM 支持的应用是否会以不可控方式失败。它由生成器、探针、检测器、buff、harness 与评估器等插件组成：生成器连接待测目标，探针发送诱发失败的提示，检测器判断响应是否命中问题，buff 可对提示做编码、改写或翻译，harness 与评估器负责运行与打分。它可扫描从裸模型到带护栏和工具的完整应用，支持本地模型与多种模型 API、框架及 REST/WebSocket 端点。

**核心能力与机制：**
- 内置 190 多个探针，覆盖幻觉、数据泄露、提示注入、错误信息、毒性生成、越狱等多类弱点。
- 采用生成器、探针、检测器、buff、harness 与评估器插件架构，可组合运行并自定义测试流程。
- 支持 Hugging Face、Ollama、llama.cpp/GGUF，以及 OpenAI 兼容 API、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、watsonx、Replicate 等。
- 可测试裸模型，也可测试带护栏和工具的应用，兼容 REST/WebSocket、LangChain Serve、Python 函数等目标。

- **技术生态**：Python / LLM 评估与安全扫描 / Hugging Face / Ollama / OpenAI 兼容 API / CLI 工具
- **上手参考**：可通过 python -m pip install -U garak 安装，然后作为命令行工具运行；需指定待测目标与生成器，部分模型/服务需配置 API 环境变量。README 也提供从 GitHub 安装开发版及 Conda 环境的说明。
- **适合人群**：适合做 LLM 安全评估、红队测试和模型/应用上线前风险检查的开发者与安全团队。建议重点看生成器与探针/检测器插件文档，以及如何按目标类型和探针家族配置扫描。
- **客观备注**：扫描结果依赖所选探针、检测器与目标配置，部分服务需 API Key 并可能产生调用成本；README 未说明全部探针的误差与误报情况。

---

## 每周趋势 #7 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `连续上榜`

⭐ 43,967 · 本周 +3,586 · Python · MIT

**定位：** 一个用一行命令就能赋能 Agent 进行全面交易能力的个人交易 Agent，面向量化与算法交易用户，覆盖回测、研究与模拟盘。

Vibe-Trading 是一个面向个人的交易 Agent 工具，主打“一命令”让 Agent 获得完整交易能力：它结合 LLM 与多 Agent、MCP 接口，支持行情与新闻查询、公司与量化研究、策略回测、纸账户模拟以及报告导出等流程。README 显示其提供 Web、CLI、API/MCP 等使用形态，并强调回测与研究的可追溯、可比较，例如用当时可得的指数成员与经济数据复现策略、检查缺失价格与前视偏差、比较策略版本与样本外测试。核心价值是把研究、回测与模拟交易串进一个可交互工作流，而不是只做单一信号回测。

**核心能力与机制：**
- 支持用历史指数成员与当时经济数据复现已公开策略，并测试新因子，帮助减少未来信息泄漏。
- 回测可按估值折价做仓位规模，支持策略版本比较、样本外测试与纸账户模拟。
- 提供 Research workspace：可在图表上提问、拖面板对比，并用 Whisper 进行语音输入/新闻朗读等能力。
- 可比较 AI 分析师与团队、评分事件预测、设置价格提醒、定时研究并跟踪持仓。

- **技术生态**：Python / LLM / Multi-Agent / MCP / Backtesting / Web/Desktop
- **上手参考**：README 节选未给出具体安装命令；可按仓库 Quick Start / Docs 页面获取一命令启动方式与前置依赖。
- **适合人群**：适合关注 AI Agent 做量化交易、回测与研究的开发者与交易员；进仓库可重点看 Quick Start、Features、Shadow Account 与回测/研究文档，并对比其样本外与前视偏差检查能力。
- **客观备注**：依赖市场数据、LLM/外部服务与账户或模拟环境，回测结果受数据与假设影响；README 未充分披露成本、许可边界与生产合规要求。

---

## 每周趋势 #8 · [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) · `连续上榜`

⭐ 55,221 · 本周 +3,392 · Python · MIT

**定位：** 一个含 3,978+ 可安装 AI 代理技能的技能库，面向 Claude Code、Codex、Cursor 等编码代理，通过 SKILL.md 让代理按可重复流程处理任务。

AAS 是一个可安装 AI 代理技能库，每个 SKILL.md 定义一个可复用任务流程，从审查 PR 到规划数据库迁移。AAS Core 增加本地目录发现、由代理自主选择技能、栈校验和计划预览，支持 CLI、MCP 和插件；可在 Codex/Claude Code 本地运行，也通过远程 MCP 只读访问全量目录。适合希望给编码代理补充具体工作流的用户。

**核心能力与机制：**
- 3,978+ 按 SKILL.md 组织的可安装技能，覆盖 PR 审查、数据库迁移规划等可重复任务。
- AAS Core 提供本地目录发现、代理自主选择、栈校验和计划预览，便于在执行前确认技能与方案。
- 支持 CLI、MCP 和插件，并可通过远程 MCP 只读访问全量目录，适配多款 AI 编码工具。

- **技术生态**：Python / SKILL.md / MCP / CLI / GitHub CLI / Claude Code / Codex / Cursor / Gemini CLI
- **上手参考**：README 提到可用 GitHub CLI 安装单个技能并固定到发布版本；也可运行 AAS Core 并用 Codex 或 Claude Code 本地连接，或通过远程 MCP 客户端只读访问目录。具体命令以 README 链接文档为准。
- **适合人群**：适合使用 Claude Code、Codex、Cursor、Gemini CLI 等代理、希望快速借用成熟编码工作流的开发者。建议重点看 AAS Core 的本地 MCP/信任边界、技能选择与计划预览文档，以及稳定技能清单。
- **客观备注**：AAS Core 的应用与恢复仍处实验阶段；npm 发布已永久禁用，自动更新检查默认关闭且更新需批准。

---

## 每周趋势 #10 · [immich-app/immich](https://github.com/immich-app/immich) · `连续上榜`

⭐ 124,306 · 本周 +2,331 · TypeScript · AGPL-3.0

**定位：** 自托管照片视频管理方案，替代 Google Photos，支持多用户、相册、面部识别与搜索，提供 Web 与移动端。

Immich 是一款高性能自托管照片和视频管理服务，面向希望本地保存、备份和浏览相片的用户与家庭。它提供 Web 管理界面和移动端自动备份，支持上传、查看、去重、相册、分享、EXIF/地图、面部识别与聚类，以及按元数据、对象、面部和 CLIP 检索；后端使用 NestJS/Node.js，移动端为 Flutter，仓库主要语言为 TypeScript。部署通常通过文档中的安装方式进行，适合需要自建照片库并希望类 Google Photos 体验的用户。

**核心能力与机制：**
- 移动端支持在应用打开时自动备份，并可选择备份相册，背景备份也在移动端列出。
- Web 与移动端均支持上传查看照片视频、去重、相册/共享相册、离线支持（移动端）和虚拟滚动。
- 搜索覆盖元数据、对象、面部和 CLIP，并提供面部识别与聚类、全局地图、回忆、LivePhoto/MotionPhoto 播放等功能。
- 支持原始格式、EXIF 与地图查看、用户自定义存储结构、公共/合作伙伴分享、归档与收藏、文件夹视图等。

- **技术生态**：TypeScript / Node.js / NestJS / Flutter / Web / 移动端 App
- **上手参考**：README 未给出具体安装命令；请参考官方文档 https://docs.immich.app/ 的安装与要求页面部署，并可访问 https://demo.immich.app 试用（账号 demo@immich.app / demo）。
- **适合人群**：适合关注自托管照片备份、Google Photos 替代方案和多用户家庭相册的开发者/管理员；建议重点看安装要求、功能对照表、移动端备份与搜索/面部识别相关文档。
- **客观备注**：照片视频珍贵，README 强调必须遵循 3-2-1 备份策略；自托管需按文档准备环境并关注数据与权限安全。

---

## 每周趋势 #11 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 76,159 · 本周 +2,180 · HTML · MIT

**定位：** 面向 Claude Code 用户的实践手册，收集 Agents、Commands、Skills 等配置与工作流，帮开发者从 vibe coding 过渡到 agentic engineering。

这是一个围绕 Claude Code 的实践资料库，主要用 HTML 页面整理概念、命令、技能、工作流、Hooks、MCP、插件、设置、记忆、会话与上下文管理等用法，并给出对应文件位置与官方文档链接。README 还列出 Ultrareview、Eval Builder、Devcontainers、Channels、Auto Mode、Fast Mode 等热门功能，适合按功能查阅和复制配置，而不是提供一个可直接运行的应用。

**核心能力与机制：**
- 以 Agents、Commands、Skills 为核心，分别指向 .claude/agents、.claude/commands 与 .claude/skills/<name>/SKILL.md 的实践文件。
- 覆盖 Hooks、MCP Servers、Plugins、Settings、Status Line、Memory、Checkpointing、Sessions、Context Window 等 Claude Code 机制。
- 提供 Workflows 示例如 weather-orchestrator.md，并整理 Skills 用于大型 monorepo 的报告，便于按项目规模组织提示与自动化。
- 收录 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode 等热点功能与入口命令。

- **技术生态**：Claude Code / HTML / Markdown / Agents / Commands / Skills / Hooks / MCP / Plugins / GitHub 文档与报告
- **上手参考**：克隆或访问仓库，阅读 README 的 How to Use 部分，按需查看 .claude/agents、.claude/commands、.claude/skills 等示例与官方文档；README 未给出具体安装命令。
- **适合人群**：适合正在用 Claude Code 做 agentic coding 的开发者与团队，适合查配置、复制工作流并对照官方文档；进仓库可重点看 How to Use、功能示例与 reports 中的 monorepo Skills、Agent Memory 等深入报告。
- **客观备注**：主要是文档与示例聚合，功能以 Claude Code 及相关服务/插件支持为限；具体命令与配置可能随版本变化，需按官方文档核对。

---

## 每周趋势 #12 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `连续上榜`

⭐ 38,683 · 本周 +11,333 · Rust · AGPL-3.0

**定位：** 一款用 Rust 与 GPUI 构建的现代 Windows 任务管理器，替换系统任务管理器，提供更快响应、历史追踪与硬件读数。

Argus 直接用 Rust 调用 Windows 原生接口，基于 GPUI Kit 搭建原生桌面界面，图表随屏幕刷新率连续流动。它面向日常管理 Windows 进程、性能与启动项的用户，核心痛点是系统任务管理器切换慢、历史只看最近 60 秒、缺少 CPU 温度与磁盘健康等读数。运行形态是 Windows 桌面应用，可替换系统任务管理器并响应 Ctrl+Shift+Esc，支持托盘与桌面/任务栏常驻监控；标准权限即可查看全部进程，特权服务与管理员运行可按需开启。

**核心能力与机制：**
- 页面切换与排序中位数 28–52 ms，冷启动 739 ms，均低于系统任务管理器；繁忙时排序仍在 100 ms 以内。
- 默认保留 30 天历史，选时间范围后点击曲线任意时刻可查看当时最忙的进程。
- 进程页支持搜索排序、结束进程树、批量结束、调优先级与 CPU 核心，并检查句柄、模块、线程。
- 性能页给出每核心 CPU、频率、温度与功耗、网络、内存、磁盘 SMART 与显卡详情；文件拖入可列出占用进程，端口可查并断开。

- **技术生态**：Rust / GPUI Kit / windows-rs / Windows 10/11（x64/ARM64） / DirectX 11 / MCP
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装与更新文档安装后即可使用；从源码构建需 Rust 1.100.0+（MSVC x86_64/aarch64）、Node.js 26.x 或 24.x LTS、pnpm 12.30.1 与 Visual Studio C++ 桌面开发工作负载，并在仓库根目录用 PowerShell运行 .
start.bat。
- **适合人群**：适合重视 Windows 系统管理速度、进程排查与硬件信息的桌面用户，尤其想替换系统任务管理器者。进仓库可重点读 docs/start/comparison.md 核对测量条件，以及 docs/architecture/README.md 与 docs/guide/hardware-data.md 理解架构与硬件数据限制。
- **客观备注**：仅面向 Windows 10 22H2+ 且支持 DirectX 11 的设备；CPU 温度需开启内核传感器，硬件传感器覆盖仍在扩展；AGPL-3.0 许可与自动更新/外部服务数据处理需遵循隐私政策。

---

## 7天新星 #1 · [fursonek/smooth](https://github.com/fursonek/smooth) · `连续上榜`

⭐ 6,255 · 7天新星 · Rust · GPL-3.0

**定位：** 一款用 Rust 编写的 Windows 11 桌面外壳，替代任务栏、开始菜单、Alt+Tab 与快速设置，提供玻璃质感浮动条与可展开的胶囊面板。

Smooth 是一个原生 Windows 11 桌面外壳，用 Rust 编写并由 Windows 自己的合成器绘制，取代任务栏、开始菜单、Alt+Tab 和快速设置。主栏为每个功能设一个可拖动岛（应用、日期天气、内存、处理器、磁盘、网络、AI 计划限额、GitHub 活动、屏幕时间、壁纸等），悬停图标放大、窗口显示可拖拽预览；中间胶囊显示音乐、计时器、下日程、通知、音量、麦克风/摄像头使用等，点击展开主面板，含播放器、剪贴板历史、待办、日历与截图暂存。它还提供 Win+V 剪贴板、开始与搜索、Alt+Tab 窗口切换，并支持触控反馈、壁纸配色、多语言与屏幕阅读器。当前版本 0.6 处于早期阶段，`smooth --try` 可在正常任务栏旁试用且不改动系统。

**核心能力与机制：**
- 主栏为每个功能设独立岛，可拖动重排，支持应用、系统状态、AI 计划限额、GitHub 活动、屏幕时间等，并可在屏幕底部或顶部居中显示、自动隐藏。
- 中间胶囊聚焦当前信息：音乐实时音波、计时器、下日程、通知、音量、麦克风/摄像头使用或登录码；点击进入主面板，含可拖拽播放、剪贴板、待办、日历与截图暂存。
- Win+V 剪贴板可搜索文本、链接、颜色、文件和图片，Enter 直接插入常用内容；截图先进入胶囊等待几秒，可拖入聊天或文件夹，或标注后自动消失并留在列表。
- Alt+Tab 显示实时窗口，支持输入筛选、数字跳转与 Delete 关闭；开始与搜索覆盖应用、Steam 游戏、设置、文件、计算、简单命令与网页，右键可固定、管理员运行、定位文件或卸载。

- **技术生态**：Rust / Windows 11 / Windows 合成器/DWM / CLI / GitHub
- **上手参考**：从 GitHub Releases 下载 Smooth 并运行；可用 `smooth --try` 在正常任务栏旁试用，改动系统设置。README 节选未列详细安装步骤。
- **适合人群**：适合希望用自定义桌面外壳替代 Windows 11 任务栏与开始菜单的用户。进仓库可重点看 0.6 早期阶段的已知问题、任务栏兼容性、AI 计划限额数据来源及各功能设置。
- **客观备注**：版本 0.6 早期，可能存在粗糙边缘与兼容性问题；依赖 Windows 11 及部分第三方程序或文件提供 AI 计划限额数据，需自行配置。

---

## 7天新星 #2 · [yetone/alma](https://github.com/yetone/alma) · `连续上榜`

⭐ 6,143 · 7天新星 · Go · MIT

**定位：** Alma 是 herdr 的 AI agent 桌面与移动 GUI 客户端，把 Claude Code、Codex、pi 等 agent 统一成聊天界面，并支持手机远程答复。

Alma 是一个 AI agent harness 及 herdr 的 GUI 客户端，面向 macOS、Windows、Linux、iPhone 与 Android。它把多个 Claude Code、Codex、pi agent 显示为聊天，并提示哪个需要你，便于在电脑或手机上回答。它还自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地内存。桌面端为 Go + Mygo 原生窗口；alma-server 是 Node.js 无头后端，提供 REST + WebSocket、SQLite（Drizzle）、AI SDK providers、channels、relay 和 push；server-go 是 Go 端口，暂未移植部分由 Node 子进程承担。移动端有 Swift/SwiftUI iOS 应用与 Kotlin/Jetpack Compose Android 应用，通过端到端加密 relay 连接手机与桌面。

**核心能力与机制：**
- 把多个 Claude Code、Codex 和 pi agent 统一显示为聊天，并提示哪个需要用户处理。
- 支持在电脑或手机上回答 agent，手机通过端到端加密 relay 连接到桌面。
- 自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地内存。
- 桌面端为 Go + Mygo 原生窗口，移动端分别使用 Swift/SwiftUI 与 Kotlin/Jetpack Compose。

- **技术生态**：Go / Node.js / TypeScript / SQLite / Drizzle / SwiftUI
- **上手参考**：README 未提供直接运行命令；仅说明下载 macOS、Windows、Linux 安装包、Android APK 和 iPhone TestFlight 测试版，无需构建。从源码构建需 Go、Node.js 22+、pnpm 10，执行 pnpm install、pnpm build:server，再进入 desktop-native 运行 go run .。
- **适合人群**：适合希望用一个 GUI 管理多个 AI agent 并在手机上处理待办的开发者。建议重点看 herdr 集成、alma-server 的 REST/WebSocket 与 SQLite 架构，以及 relay 的端到端加密设计。
- **客观备注**：依赖 Node.js 22+ 与 pnpm 10 构建；server-go 尚未完全移植，部分功能由 Node 子进程运行；移动端分发涉及 TestFlight/APK 与 relay 部署。

---

## 7天新星 #3 · [21ar/open-ui](https://github.com/21ar/open-ui) · `连续上榜`

⭐ 4,982 · 7天新星 · Python · 未标注 License

**定位：** 一个收集 2400+ 款真实 UI 交互与 500+ 应用的设计库，帮助设计师和 AI agent 学习并复用界面动效与设计规范。

Open UI 是一个真实界面交互与动效的资料库，覆盖 2400+ 项来自 500+ 应用的交互模式。用户可在在线画廊观看点击、滑动、拖拽等触发下的界面反应，并配套 DESIGN.md 说明如何把模式适配到自己的项目。仓库还提供按应用、标签、动效分类的浏览入口，以及面向 AI agent 的指南和示例索引，便于从记录到实现。

**核心能力与机制：**
- 收录 2400+ 项真实 UI 交互，来自 500+ 应用，覆盖点击、滑动、拖拽等常见触发与过渡。
- 每个交互配有 DESIGN.md 设计指南，说明触发、锚定元素和过渡落点，便于迁移到既有组件与设计 token。
- 提供在线画廊、应用目录、标签浏览、Shots、App Sites 与 Motion 等分类，方便按场景查找。
- 附带 AI agent 使用提示，引导读取 AI.md 和 guides/index.json，比较两个相关示例并测试触摸、键盘与减少动态。

- **技术生态**：Python / GitHub / DESIGN.md / AI.md / guides/index.json / 在线画廊
- **上手参考**：可访问 openui.lol 打开画廊浏览交互；或克隆 21ar/open-ui 后阅读 AI.md、guides/index.json、DESIGN.md 与参考代码索引，再按目标组件和设计 token 适配。
- **适合人群**：适合需要参考真实界面动效的设计师、前端开发者和使用 AI 辅助构建 UI 的团队。建议重点看 AI.md、guides/index.json、DESIGN.md 示例及参考代码索引，比较交互触发与过渡细节。
- **客观备注**：主要是交互与设计资料库，未标注许可证；使用具体案例代码或设计内容前应自行核实许可与来源约束。

---

## 7天新星 #4 · [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) · `新上榜`

⭐ 2,933 · 7天新星 · C · MIT

**定位：** 用代码写电影的创作工具，把3D建模、路径追踪、模拟、2D合成、剪辑和音频混音整合到一个代码库，输出单个原生二进制。

Bloodshot 是一个用 Blood 语言编写的“代码优先电影工作室”，面向希望用代码而非点击多个应用制作影视内容的创作者。它把3D建模与纹理、路径追踪与着色、仿真特效、2D动画与合成、时间线编辑与导出、声音合成与混音整合在同一代码库中；每部电影编译成约5MB的原生二进制，无第三方运行时库，每个帧独立渲染且结果确定，可预览、校验或跨机器拆分渲染。提供CLI、project命令和示例，适合脚本化批量生成与迭代。

**核心能力与机制：**
- 用代码构建3D网格，支持拉丝、扫掠、挤出、样条、细分和并行稀疏SDF雕刻与布尔运算（最高1024³），并可烘焙16位程序化PBR纹理与HDR环境，导入导出glTF/GLB。
- 支持MetalRT硬件加速（Apple Silicon）及无头Linux CPU/WGSL路径追踪，含OpenPBR材质、色散、次表面散射、湿度、毛发纤维、物理相机（景深与快门运动模糊）、AgX/OCIO胶片评级和可选Open Image Denoise。
- 提供流体、火花、浅水、火焰/烟雾、断裂、毛发修剪、程序化树木/植被、粒子、电弧、角色绑定与唇形同步等仿真特效，以及2D动画、遮罩/遮蔽、平面/点跟踪、自定义GPU着色器和线性EXR素材。
- 多轨时间线与project CLI支持剪辑、速度渐变、LUT和H.264/HEVC/ProRes/EXR导出；声音可合成foley与音乐、触发样本包、对话下混音乐并按BS.1770-4目标响度母带。

- **技术生态**：Blood / C / MetalRT / WGSL / OpenPBR / glTF/GLB
- **上手参考**：可使用安装脚本 curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh（macOS arm64/Linux x86_64），或 brew install anomalyco/tap/bloodshot、yay -S bloodshot-bin；也可从源码构建，需对应平台工具链并运行 ./scripts/bloodshot setup 与 ./scripts/bloodshot build celadon。
- **适合人群**：适合喜欢用代码制作影视、需要可重复渲染与自动化流程的创作者和开发者；进仓库可重点看 first-film 指南、示例电影（celadon/copper_relay）与 CLI/QA 文档，并对比其确定性渲染与导出流程。
- **客观备注**：版本0.1.0，早期且会频繁变更，1.0前不保证向后兼容；仅明确支持Blood 0.0.23，Windows为实验性，依赖特定平台与硬件加速能力。

---

## 7天新星 #5 · [arezoumarita2-spec/ai-image-video-generators-no-filter](https://github.com/arezoumarita2-spec/ai-image-video-generators-no-filter) · `新上榜`

⭐ 2,090 · 7天新星 · 未知语言 · 未标注 License

**定位：** 一个对比 AI 图像与视频生成工具的指南仓库，提供可下载的比较表格和可重复测试方法，帮助用户按质量、一致性与每次结果成本选工具。

该仓库不托管任何生成模型，只提供一份 comparison.csv 比较工作表和一套可重复的测试流程，用于横向比较不同 AI 图像与视频生成服务。测试使用同一虚构成人角色与相同宽高比，分别检查肖像细节、只改围巾后的编辑一致性，以及把肖像动画成五秒视频时的身份与构图稳定性，并统计每次可用输出的成本、成功率和每可用秒成本。README 还提醒“no filter”标签不保证特定功能或绕过提供商内容规则，链接目录含联盟链接。

**核心能力与机制：**
- 提供 downloadable comparison.csv 工作表，按图像与视频分行记录，便于统一比较不同生成工具。
- 给出三项可复现测试：肖像生成、只改围巾的编辑一致性、五秒视频动画，并检查首中末帧。
- 用每次可用输出成本、成功率和每可用秒成本计算，要求相同尝试次数并记录付费重试、升级与导出费用。
- 提醒检查免费额度是否覆盖导出、未使用额度是否过期、取消后文件是否仍可访问，并仅使用有权限的素材。

- **技术生态**：comparison.csv / spreadsheet / AI image generators / AI video generators / affiliate links
- **上手参考**：打开仓库中的 comparison.csv，用电子表格查看并替换示例行；按 README 的同一角色、相同宽高比和相同尝试次数做测试，再按公式计算成本与成功率。
- **适合人群**：适合正在比较 AI 图像/视频生成工具成本与质量的用户，进仓库可重点看 comparison.csv 字段、测试表格与 Review methodology，核对其评分口径和成本示例。
- **客观备注**：不提供生成模型或实际生成服务，主要依赖外部工具与联盟链接；“no filter”不代表可绕过提供商内容规则，且测试需人工复核与付费可能。

---
