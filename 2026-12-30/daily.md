# GitHub 每日趋势总榜 · 2026-12-30

> 数据来源：GitHub 每日趋势 11 + 每周趋势 10 + 7天新星 9（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `连续上榜`

⭐ 13,018 · 今日 +2,086 · Python · MIT

**定位：** 面向 AI 编程助手的像素游戏素材技能包，用自然语言生成角色、动作、地图与可在浏览器游玩的 2D 游戏。

Agent Sprite Forge（ASF）是一套可被 Claude Code、Codex、Grok、Antigravity 等 AI 编程工具调用的“agent skills”，把一句游戏/角色描述转成 2D 像素素材：角色、动作、道具、地图，甚至整场可浏览器游玩的小游戏。它不提供自己的绘图模型，而是指导 AI 按提示生成逐帧图像并拼接成动画/游戏；README 称单个 AI 订阅即可使用、无需 API key，典型流程由一个模型“指挥”、另一个或同模型负责绘制/生成视频片段。运行形态主要是面向 CLI/编码代理的技能与提示工作流，产物可用于网页游戏；其自有游戏 HUNDRED BONES 的代码与艺术不属于本仓库及许可证。

**核心能力与机制：**
- 把自然语言请求拆成角色、动作、地图等 2D 游戏素材，并可扩展为可在浏览器游玩的完整游戏。
- 面向多款 AI 编程/生成工具提供技能与指南；README 对比了 Codex、Grok、Antigravity 以及 Claude Code 搭配其他工具的生成流程与耗时。
- 强调逐帧绘制与动作拼接：README 描述 AI 逐帧绘制动作、组合武器/角色/特效，并给出多角色同步待机等示例。
- 声称一个 AI 订阅足够、无需额外 API key，并提供免费试用游戏（含两个 Boss，英文/中文）。

- **技术生态**：Python / Claude Code / Codex / Grok / Antigravity / MIT
- **上手参考**：README 节选未给出完整安装命令；可按仓库 Quickstart/提示文档，在 Claude Code、Codex、Grok 或 Antigravity 中使用 ASF 技能，并用自然语言描述角色/动作/游戏。
- **适合人群**：适合想用 AI 快速制作像素精灵、动作与小型网页游戏的开发者/创作者。建议重点看 README 的 Quickstart、Which AI 工具对比、Prompts 与 Games 页面，并核对自己所用工具的支持与生成成本。
- **客观备注**：生成流程依赖所选 AI 工具/订阅及配额，README 示例显示耗时与图片/视频片段数量差异较大；自有游戏代码与艺术不在本仓库或 MIT 许可范围内。

---

## 每日趋势 #2 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 30,394 · 今日 +2,508 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 驱动，配 Docker Compose 运行，辅助自动化攻击与防御交互。

Decepticon 是一个自主红队 Agent，面向安全研究与红队人员，用于开展渗透测试与攻击性任务。当前可安装的 OSS 版本是终端 CLI 加 Docker Compose 栈：onboard 配置模型与 API 后，decepticon 启动交互式会话，用户可发起任务、切换 red/blue 模式、管理会话与计划。README 称其定位为“自主黑客”式 Agent，但明确说明当前 OSS 运行不提供桌面或移动端；桌面版处于早期访问等待名单，移动版尚未开始。技术上，发布版 v2.2.2 使用 decepticon-langgraph 与 langgraph dev，实源 Compose 则启动 decepticon-quantum-agent 与 decepticon-quantum-server，并计划迁移到 Rust 与 Quantum Agent。

**核心能力与机制：**
- 以终端 CLI 为主，通过 onboard 配置模型与 API key，再用 decepticon 进入交互式渗透测试会话。
- 支持 /plan 计划模式、/mode red 与 /mode blue 切换，以及 /sessions、/resume 管理保存与暂停的工作。
- README 提到可与 AutoBot 集成，形成持续攻防交互；仅在启用 Blue 模型等条件下注册 autobot 图，且该集成仍处预览/待验证状态。

- **技术生态**：Python / LangGraph / Docker Compose / CLI / LLM API / Rust（规划中）
- **上手参考**：需已安装 Docker 及 Compose v2。macOS/Linux/WSL2 可执行 curl -fsSL https://decepticon.red/install | bash，然后 decepticon onboard 配置模型与 API key，最后 decepticon 启动；Windows PowerShell 使用 install.ps1 并执行同样命令。
- **适合人群**：适合关注 AI 安全、自动化渗透测试与红队工具的开发者和研究者。进仓库可重点看安装与 setup 文档、v2.2.2 与实源 Quantum/LangGraph 运行差异，以及 AutoBot 集成与 v3.0.0 兼容性门禁相关文档。
- **客观备注**：依赖 Docker/Compose 与外部模型 API，配置与调用可能产生成本；当前 OSS 无桌面/移动端，AutoBot 集成与 Rust/Quantum 迁移仍处进行或待验证阶段。

---

## 每日趋势 #3 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 23,779 · 今日 +1,197 · Python · MIT

**定位：** 用 AI 聚合 RSS、Hacker News、Reddit、Telegram、X、GitHub 等源，按个人偏好筛选去重，生成中英文每日新闻简报。

Horizon 是一个个人 AI 新闻雷达，面向信息过载的读者：它把多个信息源收集进来，按自定义 0–10 评分标准筛选、合并重复报道并控制篇幅，再用 Markdown 生成带背景、影响和社区讨论的中英文简报。可通过 CLI 运行完整流程，也可通过 MCP 让 AI 助手调用单个阶段；支持发布到 GitHub Pages、邮件、微信和 Webhook 等投递方式。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等多源聚合，并可抓取评论等上下文。
- 可为技术、博客、财经、AI 创作、飞行模拟、科研等内容定义 Processing Profiles，分别设置评分标准、输出结构和分数阈值。
- 在评分、阈值过滤、话题去重和配额平衡后生成简报，并可结合历史简报检索、网页背景和社区讨论补充上下文。
- 支持中英文多语言 Markdown 输出，可发布到 GitHub Pages，或推送到邮件、微信和 Webhook。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可参考仓库配置指南和 MCP 集成文档，按需配置源与处理 Profile 后运行。
- **适合人群**：适合希望把多源信息聚合成可定制每日简报的开发者和信息爱好者；建议重点看 Processing Profiles 配置、来源支持与 MCP 集成文档，并对比不同评分规则下的筛选效果。
- **客观备注**：依赖多种外部数据源与 AI 处理，部分来源可能需第三方服务或额外配置；具体成本、稳定性和平台适配需自行确认。

---

## 每日趋势 #4 · [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) · `连续上榜`

⭐ 5,126 · 今日 +1,877 · Rust · MIT

**定位：** 一款开源微信客户端替代品，支持桌面端、CLI、HTTP API 与 OpenClaw AI 智能体，无需运行官方微信。

Agent WeChat 是一个用 Rust 编写的开源微信客户端替代方案，基于官方 WeChat for Linux 实现，可直接与微信通信，无需 GUI 点击、无 RPA 或 VNC 容器。它提供桌面应用、wx 命令行、HTTP/WebSocket API 和 OpenClaw 插件，共用一个后端，覆盖私聊、群聊、媒体、语音/视频通话、朋友圈、收藏、转账等功能；也可读取/写入官方 Linux 微信配置文件，或独立运行，并提供可嵌入 Rust、WebAssembly 和 Node.js 的 wechat-protocol crate。

**核心能力与机制：**
- 用 Rust 直接与微信通信，避免 GUI 点击、无障碍抓取、VNC 容器及 Windows DLL/内存钩子，减少因客户端更新导致的失效。
- 桌面端、wx CLI、HTTP/WebSocket API 与 OpenClaw 插件共用一个后端，支持 JSON CLI、事件流、作用域 API 令牌、无头媒体调用和离线资料读取。
- OpenClaw 集成提供 21 个结构化工具，涵盖历史、搜索、媒体、转发、联系人、官方账号、表情、通话等，并支持多模态文本、图片、语音转写、视频/文件、表情、通话及 @提及门控。
- 支持私聊与群聊的文本、引用、@提及、卡片、位置、群接龙、拍一拍、撤回、Markdown 文章、小程序查询与包下载、转发（1–100 条或聊天记录）等功能。

- **技术生态**：Rust / WebAssembly / wasm32 / Node.js / HTTP/WebSocket API / OpenClaw / FFmpeg
- **上手参考**：从 GitHub Releases 下载桌面安装包（含 UI、wx CLI 与 FFmpeg），选择本地或连接其他 hub，添加微信配置并在手机上确认登录。也可执行 npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli 后运行 wx serve，再用 wx auth login 登录。
- **适合人群**：适合希望用自动化、AI 代理或脚本操作微信的开发者与运维人员；进仓库可重点看后端架构、wechat-protocol crate、OpenClaw 工具与访问策略，以及各平台兼容/发布状态文档。
- **客观备注**：依赖官方微信协议与 Linux 环境，功能与平台支持可能随官方客户端更新变化；使用需遵守微信相关服务条款，且媒体/通话等功能可能需要 FFmpeg 等额外依赖。

---

## 每日趋势 #5 · [shinyobjectz/raea](https://github.com/shinyobjectz/raea) · `新上榜`

⭐ 7,783 · 今日 +295 · TypeScript · Other

**定位：** 用自然语言让 AI 生成视频、动画、3D 和游戏，代码写成 React/TypeScript，运行在你自己的 GPU 上。

raea 是一个把创作交给 AI 的引擎与桌面应用：你在聊天里描述需求，自己的 AI（Claude、ChatGPT、Kimi 或本地模型）生成 React/TypeScript 代码，引擎再用 GPU 渲染成视频、动画、3D 场景或游戏。项目提供桌面端（macOS、Linux、Windows）和命令行工具，支持手动时间线剪辑、3D 场景浏览、评论与审阅、内容索引等；免费使用，Pro 版增加云存储、跨设备搜索与发布，Team 版支持最多五人。

**核心能力与机制：**
- 创作以聊天为中心：AI 生成代码，结果进入项目 feed 可观看、剪辑、标注并带备注反馈给 agent。
- 时间线可手动编辑：支持裁剪、拆分、移动片段、速度曲线、冻结帧和关键帧，类似 CapCut 工作流。
- 3D 场景可自由漫步：agent 生成场景后可进入查看、固定评论并手动移动部件，修改写入场景代码。
- 内容索引：可让文件夹、驱动器和 Apple Photos 按内容检索；README 称 M5 Pro 上 10,000 张图片不到一分钟完成检索。

- **技术生态**：TypeScript / React / Rust / Bevy / GPU 渲染 / Claude Code / AI Agent
- **上手参考**：可执行 `curl -fsSL https://raea.io/install | sh` 安装，脚本会把 `raea` 命令放入 `~/.raea` 并链接到 `~/.local/bin`，同时安装 agent skills 到 `~/.claude/skills`；也可从 raea.io 下载 macOS、Windows 或 Linux 桌面应用。安装后可用 `raea init` 建项目、`raea render hello.tsx -o hello.mp4` 渲染，`raea --help` 查看全部命令。
- **适合人群**：适合希望用 AI 生成视频、动画、3D 或游戏，并希望代码可控、可复现的开发者和创作者。建议重点看 README 的命令与示例、Releases 更新记录，以及 Linux/Windows 的已知问题与适配情况；同时可对比它与现有视频/游戏创作流程的效率。
- **客观备注**：README 称应用目前不稳定，尤其 Linux 和 Windows 可能存在粗糙边缘；渲染依赖本地 GPU 及 DirectX 12/Vulkan 驱动，部分功能可能需 Pro/Team 方案。

---

## 每日趋势 #6 · [infiniflow/ragflow](https://github.com/infiniflow/ragflow) · `新上榜`

⭐ 96,668 · 今日 +280 · Go · Apache-2.0

**定位：** RAGFlow 是一款开源 RAG 引擎，融合 Agent 能力与上下文引擎，帮助企业把各类数据转为可追溯、可深度检索的 AI 系统。

RAGFlow 是一个面向 LLM 的开源 RAG 引擎，定位为 agent-native 数据库与上下文基础设施。它把文档解析、模板化分块、知识编译、Agentic 多步检索与引用溯源串成一条可配置流程，支持多轮检索与推理，并用低/中/高/超高思考模式控制深度。运行上提供云服务，也可 Docker 部署或从源码启动，适合企业级知识问答与业务集成。

**核心能力与机制：**
- 基于深度文档理解从非结构化数据中提取知识，处理复杂格式，并定位海量上下文中的关键信息。
- 知识编译可在文档与数据集层面生成 Wiki、图、树、PageIndex、思维导图、时间线和 Skills 等结构化知识产物。
- Agentic 检索可分析问题、按需拆分、多轮检索并验证证据，配合低/中/高/超高思考模式调整推理深度。
- 支持 Word、PPT、Excel、TXT、图片、PDF、扫描件、结构化数据、网页等异构数据源，并提供多路召回与融合重排。

- **技术生态**：Go / RAG / Agent / Agentic Retrieval / Docker / LLM/Embedding 模型
- **上手参考**：可访问 cloud.ragflow.io 试用；本地部署支持 Docker 或从源码启动。Docker 无需 Go 编译器，推荐 4 CPU、16 GB RAM、50 GB 磁盘；从源码运行需 go.mod 指定的 Go 版本，前端开发还需 Node.js 和 npm。
- **适合人群**：适合需要企业级知识库、深度检索和可追溯引用的开发者与团队。建议重点看系统架构、本地部署与发布说明，并对比其 Agentic 检索、知识编译和多数据源接入能力。
- **客观备注**：部署与解析、检索并发等负载可能显著增加 CPU、内存与磁盘消耗，本地模型等可选组件还需更多资源；具体能力与成本取决于配置和数据规模。

---

## 每日趋势 #7 · [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) · `连续上榜`

⭐ 130,250 · 今日 +1,676 · Python · MIT

**定位：** 一个免费开源的 CLI 工具，让 AI Agent 能读取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书等平台内容，减少 API 费用。

Agent Reach 面向需要访问社交平台、视频和社区内容的 AI Agent，解决通用网页搜索难以获取登录内容、视频字幕和结构化信息的问题。它提供本地 CLI 安装，可接入 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等 Agent；开源版覆盖 14 个渠道，默认渠道无需额外密钥，部分平台需登录或提供 Groq/OpenAI Key。另有官方云端版，通过远程 MCP 接入，支持更多数据源且不碰用户平台账号。

**核心能力与机制：**
- 开源版支持 Bilibili、V2EX、GitHub、YouTube、Web、Reddit、Twitter、Facebook、Instagram、小红书、雪球、Boss 直聘、小宇宙和 LinkedIn 等渠道，其中实验性渠道可能因反爬随时失效。
- GitHub 渠道可搜仓库、读取仓库/README，并读取含评论的 Issue 和 PR；Bilibili、YouTube 支持搜索、视频信息、热门内容和字幕，YouTube 语音转文字需 Groq 或 OpenAI Key。
- 小红书、Reddit、Twitter、Facebook、Instagram、Boss 直聘等需登录；雪球行情不用登录，热帖和热股需登录；安装后可通过自然语言让 Agent 搜索、读取正文和评论。
- 提供免费本地版和按量计费的云端版：本地版只读不发帖，登录态留在本机；云端版不碰用户平台账号，调用成功才扣费，空结果、报错和 24 小时缓存复用免费。

- **技术生态**：Python / CLI / MCP / Claude Code / GitHub / MIT
- **上手参考**：可把“帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md”发给 Agent 完成安装和升级；也可按 README 免费本地安装步骤操作。云端版可通过远程 MCP 地址 https://agent-reach.ai/mcp/ 接入并完成 OAuth 授权。
- **适合人群**：适合希望让编程 Agent 读取社交媒体、视频字幕和社区讨论的开发者；建议重点看安装文档、14 个渠道的登录/密钥要求，以及开源版与云端版在平台覆盖、费用和隐私上的差异。
- **客观备注**：开源版部分平台需登录或付费 API Key，实验性渠道可能因反爬失效；云端版按调用量计费，且依赖官方服务。

---

## 每日趋势 #8 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 360,795 · 今日 +1,134 · Shell · MIT

**定位：** 一套面向真实工程开发的 Agent 技能包，通过小型可组合的提示流程对齐 AI 编码代理，减少误解与冗余输出。

mattpocock/skills 是一组作者日常用于真实编码的 Agent 技能，主打“不是 vibe coding”：它不像 GSD、BMAD、Spec-Kit 那样接管整个流程，而是提供小巧、可适配、可组合的技能，兼容多种模型。安装后可在 Claude Code、Codex、GitHub Copilot、Gemini CLI 或其他 Agent 中使用；通常先运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置，再用 /grill-me 或 /grill-with-docs 等技能先与代理充分沟通，降低需求对齐失败和过度冗余的风险。

**核心能力与机制：**
- 以 /grill-me 和 /grill-with-docs 进行需求访谈，让代理先提详细问题对齐目标，减少“代理没理解我”的问题。
- 技能设计为小巧、易适配、可组合，并声称可与任何模型配合使用，便于开发者修改后自用。
- 提供多 Agent 安装方式：Claude Code、Codex、GitHub Copilot、Gemini CLI，以及通过 npx skills 安装到其他编辑器/代理。
- 包含 /setup-matt-pocock-skills 初始化，可按仓库配置问题追踪器、标签和文档保存位置。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按 Agent 安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 codex plugin add mattpocock-skills@mattpocock；其他可用 npx skills@latest add mattpocock/skills -a。安装后在代理中运行 /setup-matt-pocock-skills 初始化。
- **适合人群**：适合经常用 Claude Code、Codex 等编码代理做真实开发、希望减少需求对齐和冗余输出的开发者。建议重点看 /grill-me、/grill-with-docs、/triage 等技能说明，以及与 GSD/BMAD/Spec-Kit 在流程控制上的差异。
- **客观备注**：依赖各 Agent 插件/市场机制与模型能力，安装和更新方式因平台差异；README 未说明具体性能数据或商业定价，需自行适配。

---

## 每日趋势 #9 · [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · `新上榜`

⭐ 133,011 · 今日 +561 · Rust · Apache-2.0

**定位：** 面向 AI 编码代理的设计词库与审查工具，通过 24 条命令去除 AI 生成界面中的“低质量套路”，并在发布前用 critique 与 audit 检查。

Impeccable 给编码代理提供一套设计语言与可执行命令，解决 AI 生成页面常见的通用模板化问题，例如统一衬线、紫蓝渐变、卡片嵌套和灰色文字。用户在项目根目录运行 npx impeccable install 后，代理会写入项目上下文；/impeccable init 读取代码并询问产品受众、目标与约束，生成 PRODUCT.md，/impeccable document 再把既有视觉系统记录到 DESIGN.md。此后可对具体页面或组件执行 bolder、quieter、critique、audit 等命令，适合已有界面迭代，也能辅助新页面构建。

**核心能力与机制：**
- 63 条确定性规则检测 AI 界面套路及拥挤留白、跳过标题等问题，无需 LLM 或 API key。
- critique 按可用性启发式评分并排序修复项，audit 检查无障碍、性能、主题与响应式行为，问题从 P0 到 P3 标注。
- 提供 24 条命令，覆盖增强、收敛、排版、布局、动画、审查、打磨、适配、性能、首次体验和实时变体等流程。
- 可先 /impeccable init 生成 PRODUCT.md，再用 /impeccable document 沉淀 DESIGN.md，使后续修改保持品牌一致。

- **技术生态**：Rust / AI 编码代理 / CLI / 代理技能 / 设计审查 / 无障碍与性能检查 / Apache-2.0
- **上手参考**：在项目根目录执行 npx impeccable install，安装代理技能且无需账号；重新加载编码工具后，在代理中运行 /impeccable init（Codex 为 $impeccable init），再对具体组件或页面使用命令。
- **适合人群**：适合经常用 AI 代理构建或修改前端界面的开发者与设计团队；建议重点看 24 条命令的适用场景、PRODUCT.md/DESIGN.md 上下文机制，以及 critique 与 audit 的评分和问题排序示例。
- **客观备注**：主要针对已有界面的迭代，新页面构建模式更难；依赖具体编码代理与命令集成，效果可能受项目上下文和目标范围影响。

---

## 每日趋势 #10 · [HeyPuter/everything](https://github.com/HeyPuter/everything) · `连续上榜`

⭐ 17,490 · 今日 +692 · JavaScript · MIT

**定位：** 一个用 Node.js 搭建的开源应用大仓库，试图用免费开源替代品重建 Office、Photoshop、AutoCAD 等主流软件。

Everything Project 是一个从零重建并开源通用软件的项目，目标覆盖 Office、协作、创作、工程、生产力、财务、业务等多个类别，每个应用都标注对应的商业软件替代品。README 显示它是包含全部应用与工具的 mono-repository，用户可克隆后进入具体应用目录安装依赖并运行开发服务；具体技术实现与成熟度在节选中未详述。

**核心能力与机制：**
- 覆盖 Office、协作、创作、工程、生产力、财务、业务等多个类别，并逐项列出对应商业软件替代品。
- 提供应用入口与源码链接，README 给出克隆、进入应用目录、npm install 和 npm run dev 的基本流程。
- 采用 mono-repository 组织全部应用与工具，便于集中查看项目范围与各应用源码。

- **技术生态**：JavaScript / Node.js 22.12+ / npm / Mono-repository / Open source
- **上手参考**：需要 Node.js 22.12 或更新版本；克隆仓库后进入 src/[app-name] 目录，执行 npm install 再运行 npm run dev。具体应用名需按 README 列表选择。
- **适合人群**：适合关注开源软件替代、Web 应用生态与多应用 mono-repository 的开发者。建议先看 README 的应用分类与源码入口，再重点核对具体应用的功能完整性、运行方式和与商业软件的差异。
- **客观备注**：README 节选未说明各应用的功能完整度、性能、数据存储与商业依赖；替代商业软件的可用性需自行验证。

---

## 每日趋势 #11 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 277,510 · 今日 +390 · Python · Other

**定位：** Nous Research 的自我改进 AI 代理，支持多模型、终端 TUI 与多平台消息接入，能记忆偏好、会话检索并自主生成技能。

Hermes Agent 是 Nous Research 推出的自我改进 AI 代理，可在笔记本或服务器上运行，并通过手机延续对话。它支持任意模型，切换模型无需改代码；提供完整终端 TUI，也通过单个网关进程接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台。核心是闭环学习：代理记忆偏好、用 FTS5 会话搜索加 LLM 摘要做跨会话回忆，复杂任务后自主创建技能并在使用中自我改进；同时内置 cron 定时自动化、子代理并行委派，以及本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等终端后端。

**核心能力与机制：**
- 支持 Nous Portal、OpenRouter、OpenAI、自定义端点等多种模型，用 hermes model 切换，无代码改动或供应商锁定。
- 提供多行编辑、斜杠命令自动补全、会话历史、中断重定向和流式工具输出的完整终端 TUI。
- 通过单个网关进程接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，并支持语音备忘录转写与跨平台对话延续。
- 代理可记忆偏好、用 FTS5 会话搜索加 LLM 摘要做跨会话回忆，复杂任务后自主创建技能并自我改进。

- **技术生态**：Python / TUI / FTS5 / Docker / SSH / Modal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermesagent.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermesagent.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天；也可下载 Hermes Desktop 或 Hermes Mobile 应用。
- **适合人群**：适合希望用 AI 代理处理终端任务、定时自动化和跨平台消息的开发者或团队。建议重点看文档中的提供商/模型切换、终端后端与子代理配置，并对比其记忆、技能创建和会话搜索的实际效果。
- **客观备注**：README 未明确披露许可证细节（仅显示 Other），且依赖多家模型服务或自定义端点，可能产生 API 费用；不同终端后端与平台的适配和稳定性需自行验证。

---

## 每周趋势 #2 · [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · `连续上榜`

⭐ 14,510 · 本周 +7,007 · Python · Apache-2.0

**定位：** NVIDIA 开源的计算机使用 Agent 与 CLI，可在隔离目标机器上驱动桌面、浏览器和终端任务，并支持多机并行实验。

NOCA 面向 AI 计算机使用安全研究，提供实验工具：在隔离目标机上运行任务，规划与执行可换用不同模型，并检查工具审批、记录动作与结果。CLI（Go）创建和管理 VM 与 OpenSandbox，路由模型请求并监控任务；Python Agent 在 OpenShell 沙箱中调用目标机 HTTPS 服务操作屏幕、浏览器和终端，CLI 路由器把提供商凭据留在沙箱外。典型形态是一条终端命令驱动多 VM、多沙箱、多任务并行。

**核心能力与机制：**
- CLI 用 Multipass 或 SSH 管理目标 VM，并启动计算机、浏览器和终端控制服务。
- Agent 在 OpenShell 沙箱内运行，通过 HTTPS 调用目标机服务，并使用计算机、浏览器和终端工具。
- CLI 路由模型请求，保持提供商凭据不进入沙箱；任务状态与执行事件可保存检查。
- README 报告 OSWorld 1.0 上 Claude Opus 5.5 完成 88.1% 完整任务（含部分信用 90.8%），并列出其他基准结果。

- **技术生态**：Python / Go / OpenShell / Multipass / SSH / HTTPS
- **上手参考**：按 README quickstart 配置 NOCA，运行第一个桌面观察任务，再检查答案与事件日志；随后从 repeatable examples 选择任务。具体安装命令以 README/文档为准。
- **适合人群**：适合研究 AI 计算机使用安全、沙箱策略与模型规划执行的开发者和研究者；进仓库可重点看架构文档、CLI 参考、VM 服务安装与可重复示例，并对比不同模型配置。
- **客观备注**：实验性研究工具，依赖目标 VM/沙箱与模型服务，搭建和并行实验可能较复杂；README 未说明完整限制，需自行核对安全与成本。

---

## 每周趋势 #3 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 15,403 · 本周 +8,120 · Python · MIT

**定位：** rae 能把无 API 网站逆向成类型化 API 客户端，适合想自动调用网页数据、减少手工抓取的开发者。

rae 面向没有公开 API 的网站：你描述想要的操作，工具会读取页面背后的网络请求，生成你指定语言的类型化 API 客户端，并验证能否正常工作。它可在本地运行，并接入 Claude Code、Codex、Cursor、OpenCode、Copilot 等你已用的代理/编辑环境，核心价值是把网页交互变成可复用的代码调用，而不是持续手工浏览。

**核心能力与机制：**
- 读取网页背后的网络请求，识别站点交互对应的 API 调用。
- 按你指定的语言生成类型化 API 客户端。
- 生成后检查客户端是否真正可用，减少只写不测的问题。
- 默认隐藏模型可见的凭据，并提供 purge 清理保存的录制与对话。

- **技术生态**：Python / Claude Code / Codex / Cursor / OpenCode / Copilot
- **上手参考**：可用 uv 安装：uv tool install reverse-api-engineer，然后运行 reverse-api-engineer 开始使用。
- **适合人群**：适合经常爬取无 API 网站、希望把网页操作封装成代码调用的开发者。建议重点看其请求分析、客户端生成与验证流程，以及隐藏凭据和 purge 相关配置。
- **客观备注**：依赖第三方代理/编辑环境与网站自身变化，目标站点无公开 API 时可能受限；需注意凭据与录制数据处理。

---

## 每周趋势 #5 · [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) · `连续上榜`

⭐ 103,236 · 本周 +2,906 · Python · AGPL-3.0

**定位：** 一款基于单张图片的实时面部替换与视频深度伪造工具，面向创作者和内容制作者，能在摄像头或视频中快速换脸。

Deep-Live-Cam 是一个用 Python 编写的实时换脸工具：用户提供一张目标人物图片，选择摄像头或视频源，软件即可在实时画面中把脸部替换为该图片中的脸，并支持导出图片或视频。README 强调其面向 AI 生成媒体行业，用于角色动画、内容创作等，同时内置对裸露、暴力等不适宜内容的检查，并要求用户合法合规、取得同意并标注深度伪造。手动安装需要 Python、pip、git、ffmpeg 等依赖并下载模型文件，官方也提供面向不同硬件的预构建版本。

**核心能力与机制：**
- 仅凭一张图片即可进行实时面部替换，界面上选择脸、选择摄像头后按 live 启动。
- 支持摄像头实时换脸以及图片/视频换脸导出，并可保留原始嘴部动作。
- 提供前额遮挡调整、面部映射、多人同时使用不同脸等功能。
- 提供适配 Windows、Mac Silicon、CPU、NVIDIA、AMD 的预构建版本，降低手动安装复杂度。

- **技术生态**：Python / ONNX 模型（gfpgan-1024.onnx、inswapper_128_fp16.onnx） / ffmpeg / pip / venv / Windows / macOS / Linux
- **上手参考**：README 的手动安装面向有技术经验的用户：安装 Python 3.11-3.14、pip、git 和 ffmpeg，克隆仓库，将两个 ONNX 模型放入 models 目录，再用 venv 安装 requirements.txt；也可考虑官方提供的预构建/快速启动版本。
- **适合人群**：适合关注实时换脸、内容创作和本地 AI 工具的开发者与创作者。建议重点看模型依赖、安装与硬件适配说明，以及实时性能、导出流程和内容检查的实现方式。
- **客观备注**：深度伪造易被滥用，须遵守法律并取得人物同意；README 提到内置内容检查，但不能替代用户合规责任，且依赖模型与本地/硬件环境。

---

## 每周趋势 #6 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 15,772 · 本周 +5,743 · TypeScript · MIT

**定位：** 面向编码代理的动画设计技能：用自然语言创作电影式发布片、功能演示和产品解说，输出可编辑源码与成片。

Cinetic Studio 是一个给编码代理用的 motion design 技能：你提供发布片、功能演示或产品更新的创意 brief，代理负责写脚本、制作动画、配乐剪辑并检查导出。最终既能得到成片，也能得到可修改的代码。项目基于 Remotion 构建，支持 Codex CLI 与 Claude Code 插件安装，也可把 skills 目录放入代理的 skills 目录；本地渲染可用 Python 3.10+、FFmpeg 等工具。

**核心能力与机制：**
- 代理可根据发布、功能演示、产品更新或解说的 brief，撰写脚本、生成动画、配乐剪辑并检查导出。
- 3.1 版支持把动态镜头放进单词、沿路径弯曲文字，并按语音逐词时间安排。
- 提供可编辑源码与成片；示例可改单词、调配色并重新渲染，便于迭代。
- 附带 Cinetic 2 Remotion kit、motion design 指南、时序编辑器和十章示例项目。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex CLI / FFmpeg / Python
- **上手参考**：新版本可在终端运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio；也可从 Releases 下载 ZIP 或 .skill 文件。Codex 插件可用 codex plugin marketplace add Leonxlnx/cinetic 后 codex plugin add cinetic@cinetic；Claude Code 则用 /plugin marketplace add 与 /plugin install。
- **适合人群**：适合想用代码制作发布片、产品演示或品牌动画的开发者与设计团队。进仓库可重点看 skills/cinetic-studio/SKILL.md、motion design 指南、Remotion kit 以及 examples 中的改词与逐帧编辑案例。
- **客观备注**：依赖编码代理、Remotion/渲染工具链与音频素材；本地渲染可能需要 Python、FFmpeg、浏览器等环境，具体成本取决于片长与分辨率。

---

## 每周趋势 #7 · [google/GNM](https://github.com/google/GNM) · `连续上榜`

⭐ 11,387 · 本周 +3,589 · Python · Apache-2.0

**定位：** Google 开源的 3D 人体参数化模型生态，提供 GNM Head 头部模型与单目图像/视频拟合预测，面向计算机视觉与图形开发者。

GNM 借“人类基因组”之名，目标是构建最准确、最完整的 3D 参数化人体模型。当前开源包含 GNM Shape（含高保真 GNM Head，以及 GNM Body 预览）与 GNM Head Prediction：后者可把无约束 RGB 图像与单目视频转换为表达性 3D 头部网格。模型库支持 NumPy、JAX、PyTorch、TensorFlow 多后端；预测与渲染示例依赖 Mitsuba，整体以 Python 包形式提供，适合研究与商业应用。

**核心能力与机制：**
- GNM Head 提供头部与面部几何，并可控皮肤、眼球、牙齿与舌头，支持语义参数采样。
- GNM Body 预览提供统一全身、头部与手部几何，解耦骨架与软组织身份、面部表情与关节姿态。
- GNM Head Prediction 可将无约束 RGB 图像和单目视频拟合/推理为表达性 3D GNM Head 网格。
- GNM Shape 支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端。

- **技术生态**：Python / 3DMM / 参数化人体模型 / NumPy / JAX / PyTorch
- **上手参考**：需 Python 3.12+，建议先创建干净虚拟环境；按 README 安装 GNM，并准备 LLVM 与 ffmpeg 等运行依赖（预测/渲染示例使用 Mitsuba）。具体命令以 README 安装节为准。
- **适合人群**：适合做 3D 人体/头部重建、数字人、计算机视觉与图形的研究者及开发者。建议重点看 GNM Shape 与 GNM Head Prediction 的 README、技术报告，以及多框架后端和渲染依赖的配置。
- **客观备注**：预测与渲染依赖 Mitsuba、LLVM 与 ffmpeg 等环境，安装配置较繁琐；GNM Body 仍为预览版，功能与稳定性可能不完整。

---

## 每周趋势 #8 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 175,785 · 本周 +8,920 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，按平台与框架生成专业设计系统，帮开发者快速产出规范界面。

这是一个可接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等 AI 编程工具的设计技能，主要解决开发者缺少设计系统、风格与组件指引的问题。它可根据项目需求推理生成目标、模式、配色、字体、效果与需避免的反模式，并提供多平台与框架的设计参考；README 还展示 v2.0 的 Design System Generator 输出示例。运行形态以 AI 技能/命令行集成为主，具体安装与调用方式需以仓库文档为准。

**核心能力与机制：**
- v2.0 设计系统生成器可分析项目需求，输出目标、模式、配色、字体、关键效果与反模式等完整设计建议。
- 覆盖多个平台与框架，面向专业 UI/UX 构建，并提供设计智能参考。
- README 示例展示按场景生成具体配色字体与交互细节，如水疗品牌的软阴影、暖白背景与金色强调色。

- **技术生态**：Python / AI 技能 / Claude Code / Cursor / Codex / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可参考仓库文档，将该 AI 技能接入所用编码助手后，再向其描述项目需求以生成设计系统。
- **适合人群**：适合正在用 AI 编码助手搭建前端/产品界面的开发与设计团队；建议重点看 v2.0 设计系统生成器文档、支持平台与框架范围，以及示例输出与实际项目的匹配度。
- **客观备注**：设计建议可能需按项目与可访问性要求人工验证；具体集成成本、平台兼容与许可条款以仓库说明为准。

---

## 每周趋势 #9 · [mlflow/mlflow](https://github.com/mlflow/mlflow) · `连续上榜`

⭐ 30,858 · 本周 +1,505 · Python · Apache-2.0

**定位：** MLflow 是面向 Agent、LLM 与 ML 模型的开源 AI 工程平台，帮助团队追踪、评估、监控并优化生产应用，同时控制成本与模型数据访问。

MLflow 是一个开源 AI 工程平台，覆盖 LLM 与 Agent 的可观测性、评估、提示管理与优化，以及 AI Gateway，还支持传统 ML 实验追踪、模型评估与模型注册。它基于 OpenTelemetry 采集完整追踪，支持多 LLM 提供商与 agent 框架，并可通过 Docker、Kubernetes 或云自托管；也提供 Python、TypeScript/JavaScript、Java 等语言支持。

**核心能力与机制：**
- 基于 OpenTelemetry 捕获 LLM 应用与 Agent 的完整追踪，支持任意 LLM 提供商与 agent 框架，便于观测生产质量、成本与安全。
- 提供 50+ 种内置评估指标与 LLM 评判者，也可定义自定义指标，系统评估并跟踪质量、捕捉回归。
- AI Gateway 提供统一 OpenAI 兼容接口，支持路由、限流、回退、凭据管理、护栏与 A/B 测试流量拆分，以管理成本与模型访问。
- 支持提示版本、测试、部署与完整血缘追踪，并可自动优化提示以提升性能。

- **技术生态**：Python / TypeScript/JavaScript / Java / OpenTelemetry / MCP / Docker/Kubernetes
- **上手参考**：可用 `uvx mlflow server` 启动 MLflow 服务器，再在代码中调用 `mlflow.set_tracking_uri("http://localhost:5000")` 与 `mlflow.openai.autolog()` 启用日志，运行应用后访问 http://localhost:5000 查看追踪与指标；也可通过官方 setup wizard 配合 Claude Code、Codex 或 OpenCode 快速接入。
- **适合人群**：适合正在开发或上线 LLM/Agent 应用、需要统一追踪与评估的团队，以及希望自托管并控制成本与模型访问的组织。建议重点看 GenAI 追踪、评估、提示管理与 AI Gateway 文档，并对比其与现有观测/评估方案的集成成本。
- **客观备注**：主要依赖云服务或自建服务器与多家 LLM 提供商，追踪、评估与网关调用可能产生成本；自托管与多语言/框架集成需按文档配置，具体能力以版本和部署方式为准。

---

## 每周趋势 #10 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 15,346 · 本周 +2,379 · Rust · MIT

**定位：** 面向会议的本地优先 AI 笔记本，免 Bot 加入，监听设备音频并用本地 SQLite 记录，支持 BYOK。

anarlog 是一款开源、local-first 的会议 AI 笔记工具，定位为 Granola 的替代品。它不向会议发起 Bot 加入，而是监听本机设备音频，可在本机完成转写，笔记存入本地 SQLite 数据库。macOS 15+ 提供原生应用（Homebrew/DMG），Windows 与 Linux 仍为 Beta，运行形态是桌面客户端。

**核心能力与机制：**
- 无需 Bot 加入会议，直接监听设备音频来记录会议，避免外部参与者感知到机器人。
- 支持本地转写：Apple Silicon 上可用 Soniqo/Apple Speech 实时转写，内置 Whisper 模型在 Apple Silicon、Windows、Linux 上批量离线转写。
- 笔记与数据保存在本地 SQLite 数据库，配合 BYOK 机制，允许用户选择自己使用的模型/提供方。
- 使用 Rust 与 GPUI 构建原生桌面应用，主打本地优先与隐私。

- **技术生态**：Rust / GPUI / SQLite / 本地转写（Soniqo / Apple Speech / Whisper） / BYOK / MCP
- **上手参考**：macOS 15+ 可执行 `brew install --cask anarlog`；Windows 10/11 x64 先安装 VC++ 运行时再用 Microsoft Store/安装器（Beta）；Linux 为 Beta，需按发行版配置 APT/PKGBUILD/AppImage。
- **适合人群**：适合重视会议隐私、希望不用 Bot 且希望数据本地保存的用户与开发者。建议重点看本地转写与 Whisper 模型的支持条件、BYOK 配置，以及 Windows/Linux Beta 的平台适配与安装说明。
- **客观备注**：Windows/Linux 仍为 Beta，实时转写依赖 Apple Silicon 或特定 CPU 指令；使用云模型可能涉及外部提供方与成本。

---

## 每周趋势 #12 · [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) · `连续上榜`

⭐ 4,557 · 本周 +1,641 · C · MIT

**定位：** 把 Amazon Echo Dot/Echo 改造成本地 Home Assistant 语音卫星，保留 Amazon 麦克处理与唤醒词，替换 Alexa 并用 C 守护进程通过 ESPHome 或 Wyoming 通信。

它让老款 Amazon Echo 继续使用 Amazon 的麦克风处理和唤醒词能力，却不再连接 Alexa；运行 `hassmic` 这一小巧 C 守护进程，Home Assistant 把它当作 ESPHome 设备发现，无需 YAML 或插件。README 还提到可通过 Music Assistant 做多房间音乐、Bluetooth 扬声器和代理，且不依赖云。支持多款 Echo Dot/Echo/Echo Show/Echo Input，部分型号需打开外壳、焊接或用 USB 进入；安装会解锁 bootloader 并写入系统分区，存在变砖风险。

**核心能力与机制：**
- 保留 Echo 原生麦克风处理和唤醒词，便于远距离听到说话并覆盖其自身音乐。
- 用 `hassmic` C 守护进程替代 Alexa，Home Assistant 以 ESPHome 设备发现它，无需 YAML 或 add-on。
- 面向 Home Assistant 语音卫星，并结合 Music Assistant 实现多房间音乐、Bluetooth 扬声器和代理。
- 支持 Echo Dot 2/3/4、Echo 2、Echo Input 及多款 Echo Show，部分型号已实测，另有进行中型号。

- **技术生态**：C / ESPHome API / Home Assistant / Wyoming / Music Assistant / Sendspin
- **上手参考**：README 节选未给出完整安装命令；需按所选设备页面使用其固件与进入方式，部分型号可用 `firebreak unlock --device <型号> --overlay` 根化并加载端口，另有 `scripts/setup.sh <型号>` 引导安装（仅部分型号/未实测）。
- **适合人群**：适合想用旧 Echo 构建本地语音助手、并希望保留其麦克风/唤醒能力的 Home Assistant 用户；建议重点看各设备页面、`firebreak` 解锁与刷写流程，以及 Music Assistant/Sendspin 配置和实测兼容性。
- **客观备注**：项目自述为 AI 编写、未经审计，仅在少量设备试用；安装可能解锁 bootloader 并写入系统分区，操作失误可导致 Echo 变砖，网络/防火墙配置不当也可能带来风险。

---

## 每周趋势 #13 · [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · `连续上榜`

⭐ 9,408 · 本周 +2,594 · Python · MIT

**定位：** 12 个 Claude Code/Codex 技能，帮你用自己的语气写 LinkedIn 帖子、评论与回复，并在发布前等待人工确认。

这是一个面向 LinkedIn 内容创作与发布的 Claude/Codex 技能包，主要解决营销内容反复写、语气像 AI 以及发布缺少把关的问题。它提供 12 个技能，覆盖写帖子、写评论、分析信息流和建立发布节奏；内容会先起草并去除 AI 痕迹，再由用户批准后才进入发布流程。使用方式是把技能安装到 Claude Code、Codex、Claude Desktop、OpenClaw、Hermes Agent 或通用 skills CLI 中，通过终端或对话触发，无需编程。

**核心能力与机制：**
- 12 个技能覆盖 LinkedIn 帖子、评论与回复的撰写，并按用户语气生成内容。
- 设计上会剥除 AI 常见表达，并在发布前等待用户批准，减少误发。
- 还包含信息流分析和发布节奏构建，帮助用户规划持续内容输出。
- 支持 Claude Code、Codex、Claude Desktop、OpenClaw、Hermes Agent 等多种接入方式。

- **技术生态**：Python / Claude Code / Codex / Claude Desktop / OpenClaw / Hermes Agent
- **上手参考**：Claude Code 可执行 /plugin marketplace add sergebulaev/linkedin-skills 并 /plugin install linkedin-skills@linkedin-skills；也可克隆仓库到工作目录让技能自动加载。Claude Desktop、OpenClaw、Hermes Agent 有各自安装步骤。
- **适合人群**：适合经常在 LinkedIn 发布内容、希望借助 AI 起草但又保留个人语气和人工把关的用户。建议重点看 12 个技能的 SKILL.md、发布审批流程，以及与 X、Instagram 等平台套件的差异。
- **客观备注**：依赖 Claude/Codex 等付费计划或平台能力；发布前需人工审批，自动化程度有限，且不同平台安装方式差异较大。

---

## 7天新星 #1 · [fursonek/smooth](https://github.com/fursonek/smooth) · `连续上榜`

⭐ 12,033 · 7天新星 · Rust · GPL-3.0

**定位：** 一款用 Rust 编写的 Windows 11 桌面外壳，替代任务栏、开始菜单、Alt+Tab 与快速设置，提供浮动玻璃条与居中药丸面板。

Smooth 是一个原生 Windows 11 shell，用 Rust 编写并由 Windows 自己的 compositor 绘制，用于替代任务栏、开始菜单、Alt+Tab 和快速设置。主栏可放置应用、日期天气、内存、CPU、显卡、磁盘、网络、AI 计划限额、GitHub 活动、屏幕时间、壁纸等岛屿，支持拖拽排序、悬停图标放大、窗口实时预览及按屏幕位置显示；中间药丸可显示音乐、计时器、日程、通知、音量、麦克风/摄像头使用、登录验证码等，点击展开家庭面板，包含播放器、计时/秒表/专注、剪贴板历史、待办、日历与截图/下载暂存。它还提供 Win+V 剪贴板、启动与搜索、Alt+Tab 窗口切换，并支持触控交互。当前版本 0.7 处于早期阶段，`smooth --try` 可在正常任务栏旁试运行且不改变原设置。

**核心能力与机制：**
- 用 Rust 编写的单一原生程序，基于 Windows compositor 绘制，无浏览器引擎、后台服务或账户。
- 任务栏替代品支持每项一个玻璃岛屿，可拖拽重排、悬停放大、显示窗口实时预览，并可隐藏/呼出。
- 居中药丸可显示音乐波形、计时器、下一事件、通知、音量、麦克风/摄像头、登录验证码，点击开家庭面板。
- 家庭面板含带拖动进度的播放器、计时/秒表/专注、剪贴板历史、待办、日历及截图/下载暂存。

- **技术生态**：Rust / Windows 11 / Windows compositor / Win+V 剪贴板 / Alt+Tab / GPL-3.0
- **上手参考**：README 提到可下载并运行 `smooth --try`，它在正常任务栏旁启动且不改变原设置；具体安装命令未在节选中给出。
- **适合人群**：适合想替换 Windows 11 任务栏/开始菜单/Alt+Tab 的桌面用户，尤其关注自定义栏、药丸面板和剪贴板/搜索流程的人。早期版本有粗糙边缘，建议先用 `--try` 试运行，并重点看任务栏兼容性、设置与已知问题。
- **客观备注**：版本 0.7 早期，可能存在粗糙边缘和任务栏兼容性风险；依赖 Windows 11 及系统 compositor，需自行评估替换核心桌面组件的稳定性。

---

## 7天新星 #2 · [yetone/alma](https://github.com/yetone/alma) · `连续上榜`

⭐ 8,038 · 7天新星 · Go · MIT

**定位：** Alma 是 herdr 的 AI agent 桌面与移动 GUI 客户端，把 Claude Code、Codex、pi 等 agent 统一成聊天界面，并支持手机远程答复。

Alma 面向开发者，提供 AI agent 的 GUI 客户端与 harness：在桌面端把多个 agent 会话展示为聊天，并提示哪个需要你，便在电脑或手机上回答。它还内置自有 agent，可接主流模型提供商，支持 skills、MCP、浏览器和本地内存。仓库含 Go 桌面端、Node 头端 alma-server、iOS 与 Android 原生应用，以及端到端加密 relay；桌面端用 Go + Mygo，移动端分别用 Swift/SwiftUI 与 Kotlin/Compose。

**核心能力与机制：**
- 把 Claude Code、Codex 和 pi 等多个 agent 会话统一显示为聊天，并提示需要用户干预的会话。
- 支持从桌面或 iPhone、Android 手机查看并回答 agent，便于远程处理。
- 自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地内存。
- 提供 macOS、Windows、Linux 安装包，以及 Android APK 和 iPhone TestFlight 测试版，无需自行构建。

- **技术生态**：Go / Node.js / TypeScript / SQLite / SwiftUI / Kotlin Jetpack Compose
- **上手参考**：访问 alma.now 下载 macOS、Windows、Linux 安装包、Android APK 或 iPhone TestFlight 测试版；无需构建。若从源码运行，需 Go、Node.js 22+、pnpm 10，执行 pnpm install、pnpm build:server，再进入 desktop-native 运行 go run .。
- **适合人群**：适合希望用一个 GUI 管理多个 AI agent、并能在手机上远程确认/答复的开发者。建议重点看桌面端与 alma-server 的架构、agent 会话与通知机制，以及移动端 relay 连接方案。
- **客观备注**：依赖多家模型提供商与 herdr 生态，移动端含测试版/beta；自有 agent 及本地内存等能力的具体成本与限制 README 未详述。

---

## 7天新星 #3 · [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) · `连续上榜`

⭐ 6,863 · 7天新星 · C · MIT

**定位：** 用代码写电影的创作工具，把3D建模、路径追踪、模拟、2D合成、剪辑和音频混音整合到一个代码库里。

Bloodshot 是一个用 Blood 语言编写的“代码优先”电影工作室，面向想用代码而非点击多个应用制作影像的创作者。它把3D建模与纹理、路径追踪与着色、仿真特效、2D动画与合成、编辑导出以及声音制作合并到同一代码库；每部电影编译成约5MB的原生二进制，帧可独立渲染并确定性输出，便于预览、校验或跨机器拆分渲染。当前版本为0.1.0，面向Blood 0.0.23，且在1.0前不保证向后兼容。

**核心能力与机制：**
- 用代码构建3D网格，支持拉丝、扫掠、挤出、样条、细分和并行稀疏SDF雕刻与布尔运算，最高可达1024³，并可烘焙16位程序化PBR纹理与HDR环境，也可导入导出glTF/GLB。
- 支持硬件加速的MetalRT（Apple Silicon）以及Linux CPU/WGSL，提供OpenPBR材质、色散、次表面散射、湿度、毛发纤维、物理相机（景深与快门运动模糊）、AgX/OCIO胶片评级和可选Open Image Denoise。
- 提供流体、溅射、浅水与湿膜、火与烟、布料、软/刚体、破碎、毛发造型与动力、程序化树与植被、粒子、电弧以及角色rigging与口型同步viseme；另有2D动画、遮罩、跟踪、GPU着色器、EXR、时间线编辑和H.264/HEVC/ProRes/EXR导出。
- 声音与混音在同一节拍网格上进行，可合成Foley与音乐、触发样本包、对话时降低音乐，并按BS.1770-4响度目标完成母带处理；还提供CPU毫秒级帧检查、像素取样、API检索、渲染测量与QA，以及不重编译的参数调整。

- **技术生态**：Blood / C / MetalRT / WGSL / wgpu-native / FFmpeg
- **上手参考**：可使用安装脚本（curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh）或 Homebrew（brew install anomalyco/tap/bloodshot）安装；也可从源码构建，需macOS 15+ Apple Silicon的Xcode Command Line Tools或Linux x86_64依赖，运行 ./scripts/bloodshot setup、./scripts/bloodshot build celadon，再用 ./target/celadon --still target/cup.png --at f57 渲染单帧。
- **适合人群**：适合关注代码驱动影视制作、3D/路径追踪/音频一体化工作流的开发者与创作者；进仓库可重点看docs/films.md、first-film.md、setup文档，以及celadon示例的渲染与--set参数流程，并关注0.1.0的兼容性变化。
- **客观备注**：早期0.1.0版本，1.0前可能频繁变更且不保证向后兼容；仅支持Blood 0.0.23，构建与平台支持有限，Windows为实验性。

---

## 7天新星 #4 · [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · `连续上榜`

⭐ 4,949 · 7天新星 · JavaScript · MIT

**定位：** 一个用 Blood 从零编写的 26 MB 无头浏览器，单文件内置 HTML、Markdown、截图、Playwright、Puppeteer、Selenium 与 MCP 支持，面向爬取与自动化。

它不依赖 Chromium，改用 Blood 语言自研浏览器内核，通过单个约 26 MB 的文件提供浏览器能力。常见用法是命令行：先等页面 JavaScript 执行完，再导出 HTML、纯文本、链接或 JSON，也可截图、生成 PDF、执行页面脚本；此外可启动 CDP/Webdriver 服务兼容现有自动化脚本，并内置 MCP 服务器供 AI 代理调用。定位是轻量、启动快、内存占用低的爬取与自动化工具，适合替代部分无头 Chromium 场景。

**核心能力与机制：**
- 用 Blood 从零编写，无 Chromium 内核，单文件约 26 MB，覆盖 HTML、Markdown、截图、PDF、链接提取与页面脚本执行。
- 内置 MCP 服务器，可让 Claude Code、Codex、Cursor 等 AI 代理直接浏览网页。
- 提供 CDP 服务兼容 Playwright/Puppeteer，提供 Webdriver 服务兼容 Selenium，便于复用现有自动化脚本。
- README 称 933 页爬取仅需 29 MB 内存、3.8 秒，较无头 Chromium 节省内存并提升速度；并称小页面从启动到截图约 20 毫秒。

- **技术生态**：Blood / JavaScript / MCP / Playwright / Puppeteer / Selenium
- **上手参考**：Node 环境下可直接运行 npx -y @context-dot-dev/blood-browser html example.com；也可使用提供的安装脚本安装后执行 blood-browser html example.com、blood-browser screenshot example.com -o page.png 等命令。
- **适合人群**：适合关注轻量网页爬取、浏览器自动化和 AI 代理浏览的开发者。建议重点看自研渲染/调度原理、MCP 与 CDP/Webdriver 接入文档，以及 README 给出的基准复现脚本和对比测试。
- **客观备注**：README 称在重型站点上与 Chromium 的差距会缩小且 Chrome 可能更快；发布版对部分 Arm64 设备不支持，Linux 还需 AVX2 与较新 glibc，且可能依赖外部服务或安装脚本。

---

## 7天新星 #5 · [LiteLoaderCC/LiteloaderCC](https://github.com/LiteLoaderCC/LiteloaderCC) · `连续上榜`

⭐ 3,110 · 7天新星 · JavaScript · Other

**定位：** 面向 Claude Desktop 的开源插件框架，内置 Anti Check 面板，用于查看设备检查项并关闭遥测、管理插件。

LiteLoaderCC 是一个给 Claude Desktop 注入插件的轻量桌面端框架，提供安装器与登录页/设置入口，支持 Windows、macOS（Intel 与 Apple 芯片）和 Ubuntu/Debian Linux。内置 liteloader-home 负责插件面板、版本更新与隐私开关，Anti Check 展示设备检查项的本机取值，Network Inspector 查看桌面端网络请求，DevTools on F12 打开开发者工具；框架还可编写自定义插件。README 称其用于反检测与隐私调查，并披露 Claude 曾上报键鼠计数、时区、locale、国家代码、语言列表等字段，以及通过监听 7890 端口标记 Clash 类代理。

**核心能力与机制：**
- 内置 Anti Check 面板，展示设备检查项和本机取值，帮助用户查看被收集的字段。
- 安装器提供一键注入/恢复与运行日志，首次启动自动关闭使用统计、错误报告、满意度调查、/feedback 等非必要联网及远程控制。
- 可加载第三方插件并检查更新；内置 Network Inspector 查看桌面端网络请求，F12 打开 DevTools。
- README 披露 Claude 桌面端上报时区、locale、国家代码、语言列表等信息，并称检测到 7890 端口时会标记 Clash 类代理。

- **技术生态**：JavaScript / Claude Desktop 插件/注入 / Windows/macOS/Linux 桌面端 / Anti Check 面板 / Network Inspector / DevTools
- **上手参考**：从 Releases 下载最新版安装器，按安装器说明在 Windows/macOS/Linux 安装；打开 Claude 登录页或设置中的 LiteLoaderCC 入口，查看 Anti Check、关闭遥测并管理插件；新增或停用插件后完全退出再打开 Claude。
- **适合人群**：适合关注 Claude Desktop 隐私、遥测与设备检查的开发者或高级用户；进仓库可重点看 Anti Check 文档、插件开发与 Network Inspector 的抓取/展示逻辑，并核对安装与恢复流程。
- **客观备注**：依赖 Claude Desktop 版本与桌面平台，官方升级可能移除或改变检测模块；涉及规避平台风控，可能违反服务条款，且需自行承担账号与合规风险。

---

## 7天新星 #6 · [everettjf/PocketNT](https://github.com/everettjf/PocketNT) · `连续上榜`

⭐ 2,412 · 7天新星 · C++ · GPL-3.0

**定位：** PocketNT 是一款 Android 用户态 NT 内核，可在无虚拟机下运行 Windows 程序：ARM64 原生执行，x64/32 位 x86 借用 Windows 11 翻译器 Prism。

PocketNT 把未修改的 Windows 程序和微软 DLL 加载进普通 Android 进程，由一个用户态 NT 内核响应它们的系统调用；ARM64 代码直接在手机 CPU 上运行，x64 与 32 位 x86 则通过 Windows 11 for Arm 的 Prism 翻译执行。无需虚拟机，程序以 Android 窗口呈现，并提供自定义开始菜单、任务栏、文件资源管理器、安装程序、命令行、网络、Direct3D 11（经 Vulkan）等支持。

**核心能力与机制：**
- 无虚拟机：将 Windows 程序和微软 DLL 装入普通 Android 进程，由用户态 NT 内核处理系统调用，ARM64 代码直接运行。
- x64 与 32 位 x86 程序通过 Windows 11 for Arm 的 Prism 翻译运行，并支持 Direct3D 11、声音及安装程序。
- 0.3.0 增加手机 GPU 的 OpenGL 3.3，支持 SuperTuxKart、Luanti 等游戏及游戏控制器。
- 已支持 .NET 10/.NET Framework 4.8、PowerShell 5/7、Electron、WebView2、MSI 安装程序、cmd 及系统工具、网络与音频。

- **技术生态**：C++ / Android / ARM64 / Vulkan / Direct3D / Prism
- **上手参考**：README 节选未提供具体安装命令；可访问项目网站 pocketnt.com 获取应用与 Windows 镜像下载信息，并在受支持设备上按说明设置。
- **适合人群**：适合想在 Android 上运行 Windows 程序、尤其需要 x64/32 位软件的用户；可重点看其用户态 NT 内核与 Prism 翻译集成、程序兼容列表，以及 0.3.0 的 GPU 与游戏支持。
- **客观备注**：项目仍很年轻，许多程序可能无法启动；仅在 Pixel 10 Pro 上测试，其他手机适配与兼容性需自行验证。

---

## 7天新星 #7 · [zhinea/tinydroid](https://github.com/zhinea/tinydroid) · `新上榜`

⭐ 2,267 · 7天新星 · C · Other

**定位：** 一个仅需约50MB内存的Android 11应用兼容层，无需虚拟机或内核，Windows、Linux和浏览器均可运行，适合开发者测试APK。

Tinydroid不是传统模拟器，而是类似Wine的Android应用兼容层：不启动手机、虚拟机或内核，直接运行APK。它在一个进程中运行AOSP 11框架（含DEX JIT），并将ARM64库实时翻译为x86-64，系统调用由Tinydroid响应；系统服务、窗口、文本、OpenGL ES和视频解码器用Rust/Java按需实现，内存仅在应用使用时分配，未触及内存会被压缩。典型Markor应用在Android Studio模拟器中占2962MB、Tinydroid占6MB，磁盘分别为3.2GB和120MB，且无需虚拟化即可运行。它提供图形窗口拖放APK，也支持Linux的Web服务模式及adb调试。

**核心能力与机制：**
- 单进程运行AOSP 11框架与应用，DEX代码使用JIT虚拟机，无需启动内核或虚拟机。
- 运行时将ARM64库翻译为x86-64，系统调用由Tinydroid直接回答，避免完整手机环境。
- 系统服务、窗口、文本、OpenGL ES和视频解码器按需加载，未使用内存可被压缩并在需要时解压。
- 支持Android原生视图、Jetpack Compose、Flutter、React Native、C/C++及OpenGL ES 3、H.264/H.265视频、声音、文件、剪贴板、拆分APK和网络。

- **技术生态**：C / Rust / Java / Android 11 / AOSP / ARM64 to x86-64 翻译 / WebAssembly / 浏览器运行
- **上手参考**：Windows 64位（10 1803+）或Linux x86-64从Releases下载并解压；Windows运行tinydroid-v.exe后拖入APK，Linux执行./tinydroid --serve 8080 --net并打开http://localhost:8080。浏览器版为WebAssembly运行，速度较慢且无JIT。
- **适合人群**：适合需要低内存、无需虚拟化测试Android 11应用的开发者和个人用户；进仓库可重点看docs/architecture.md了解兼容层设计、docs/apps.md查看368个F-Droid应用的兼容结果，以及docs/usage.md中的adb与限制说明。
- **客观备注**：实验性项目，部分应用无法运行；无摄像头、蓝牙、Google Play等支持，且仅限每台电脑一个设备，禁止滥用；商业使用需付费许可，Windows未签名可能触发警告。

---

## 7天新星 #8 · [andrew-babo/gflow4ai](https://github.com/andrew-babo/gflow4ai) · `新上榜`

⭐ 2,068 · 7天新星 · TypeScript · MIT

**定位：** 一款免费开源的 Windows 创作工作室，让 Claude、ChatGPT、Cursor 等 MCP/REST 代理用你自己的 Google Flow 账号生成图片与视频。

GFlow4AI 是一个 Windows 桌面应用（Electron/TypeScript），把你自己的 Google Flow 账号变成可操作的创作工作台：提示词框、持久队列和本地图库。你或代理提交请求后，任务进入重启后仍存活的队列，由免费配置（一个配置=一个 Google 账号=独立 Chrome 实例）接管，通过该配置真实 Chrome 登录的 Google Flow 执行生成，成品下载到本地磁盘。无需 GFlow4AI 账号，中间无其服务器，数据与密钥留在本机（%APPDATA%\Flow Studio），仅向官网检查更新。支持 MCP/REST 接入代理，可用自然语言下达生成任务。

**核心能力与机制：**
- 一个请求从描述到完成：提示词进入持久队列，重启后仍可恢复，免费配置自动接棒并在 Google Flow 中生成。
- 一个配置对应一个 Google 账号和独立 Chrome（可配代理），实现多账号并行与会话隔离。
- 内置 MCP/REST 服务端（默认 http://127.0.0.1:47831/mcp，Bearer 密钥），可让 Claude、ChatGPT、Cursor、Codex、n8n 或脚本用自然语言调用。
- 支持图/视频生成、视频延续、首/尾帧与素材图片驱动等流程，并提供本地图库管理（README 截断处未列全）。

- **技术生态**：TypeScript / Electron / Windows 桌面应用 / Google Flow / MCP / REST API
- **上手参考**：Windows 10/11 x64 并安装 Google Chrome，从下载页安装（当前未签名，需 More info → Run anyway 并核对 SHA-256）；Profiles → Add profile 建配置并 Sign in to Google 登录；Studio 输入提示词选图/视频与模型后发送；可选 Settings → API & agent 开启服务并创建 fsk_… 密钥，再按 MCP/REST 接入代理。
- **适合人群**：适合希望用自有 Google Flow 配额批量/自动生成图片视频的开发者与创作者；进仓库可重点看代理接入文档（agents）、安装与签名/安全说明，以及队列与本地数据结构。
- **客观备注**：依赖 Google Flow、Veo、Gemini 及你自己的账号配额，Google 可能限制自动化账号；应用未签名、处于公开 beta，且需 Windows 与 Chrome 环境。

---

## 7天新星 #9 · [rysana-os/ftlc](https://github.com/rysana-os/ftlc) · `连续上榜`

⭐ 2,052 · 7天新星 · C++ · Other

**定位：** 一款面向 C23/C++23 的快速编译器，含自有运行时与库，零依赖、默认优化并可直接生成机器码。

FTLC 是一个 C/C++ 编译器，支持 C23 与 C++23，并自带运行时和库。它面向开发者，旨在提供快速编译、清晰诊断与内置检查。README 称其已在数千万程序和真实项目上与 GCC、Clang 对齐测试；默认开启优化并在所有核心上并行编译，直接生成机器码。安装后可生成静态可执行文件，支持 x86-64 Linux（支持最好）、arm64 Linux、macOS、Windows 与 WebAssembly（WASI）。它还提供插件机制，可在编译器内部以原生速度运行用户代码，让查询、语法、schema 或脚本在优化前变成经检查的 C++，从而不增加运行时成本。

**核心能力与机制：**
- 支持 C23 与 C++23，并自带运行时和库，定位为独立编译工具链。
- 默认优化、所有核心并行编译，直接生成机器码，强调编译速度与执行效率。
- 诊断信息清晰并提供自动修复，内置 lint，同时支持 JSON 格式供工具使用。
- 零依赖并提供静态可执行文件，覆盖 x86-64 Linux、arm64 Linux、macOS、Windows 与 WebAssembly WASI。

- **技术生态**：C++ / C23 / C++23 / 编译器 / 静态可执行文件 / WebAssembly WASI
- **上手参考**：README 提供安装命令：curl -fsSL https://ftlc.sh | bash。当前发布含 x86-64（2013+）Linux 及实验性 arm64 Linux、Apple silicon macOS、x86-64 Windows 二进制；其他机器可从源码构建。
- **适合人群**：适合关注现代 C/C++ 编译器、构建工具链与插件化编译的开发者。建议重点看 docs/start-here.md、插件文档 docs/plugins.md，以及与 GCC/Clang 的兼容与诊断对比材料。
- **客观备注**：README 未说明许可证商业条款细节；仅称部分数学例程来自 LLVM 和 Arm，采用 Apache 2.0 及 LLVM 例外。平台支持含实验性 arm64 Linux 与部分 macOS/Windows，其他平台需源码构建。

---
