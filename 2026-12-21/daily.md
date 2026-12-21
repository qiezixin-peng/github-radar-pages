# GitHub 每日趋势总榜 · 2026-12-21

> 数据来源：GitHub 每日趋势 14 + 每周趋势 10 + 7天新星 6（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [google/GNM](https://github.com/google/GNM) · `连续上榜`

⭐ 4,218 · 今日 +1,240 · Python · Apache-2.0

**定位：** Google 开源的 3D 人体参数化模型生态，首发 GNM Head 头部/面部几何模型与 GNM Prediction 单目图像/视频拟合推理，面向计算机视觉与图形开发者。

GNM 借“人类基因组”之名，目标是构建最精确、最完整的 3D 参数化人体模型。当前开放部分含 GNM Head：可细粒度、解耦控制身份、表情与头姿态的高保真统计 3D 模型，内部含眼球、牙齿、舌头等可控解剖结构；GNM Prediction 则把无约束 RGB 图像与单目视频转换为表达性 3D 头部网格。生态以 Apache 2.0 许可开放，模型库与推理拟合套件分包提供，便于按需集成。

**核心能力与机制：**
- GNM Head 提供身份、表情、头姿态的解耦可控参数，并含眼球、牙齿、舌头等内部解剖控制。
- GNM Prediction 可将无约束 RGB 图像和单目视频拟合/推理为表达性 3D GNM Head 网格。
- GNM Head 支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端，并提供语义参数采样。
- 生态采用 Apache 2.0 许可，适用于非商业与商业应用。

- **技术生态**：Python 3.12+ / NumPy / JAX / PyTorch / TensorFlow / Mitsuba
- **上手参考**：README 要求 Python 3.12+ 并建议先用 mamba/conda/venv/uv 创建干净虚拟环境；GNM Prediction 渲染依赖 Mitsuba，默认 CPU 后端需 LLVM（Linux 通常自动，macOS 装 Homebrew LLVM 并设 DRJIT_LIBLLVM_PATH，Windows 装 libllvm-c19），并提及 ffmpeg 等运行前提；具体安装命令在 README 安装节。
- **适合人群**：适合做 3D 人体/头部建模、单目拟合、数字人与生成式视觉的开发者。建议重点看 GNM Head 模型参数与解耦控制、GNM Prediction 的拟合流程与示例，以及多框架后端和渲染依赖的兼容性。
- **客观备注**：使用 Mitsuba 渲染需配置 LLVM，平台与容器适配较繁琐；推理依赖单目输入，精度与计算成本可能受影响；README 信息有限，具体性能与许可条款需以仓库文档为准。

---

## 每日趋势 #2 · [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) · `连续上榜`

⭐ 807 · 今日 +327 · JavaScript · Apache-2.0

**定位：** 面向 AI Agent 的知识共享框架：把知识打包成可校验的 Knowledge Image，按摘要固定并通过 MCP 挂载，记录查询凭证。

Knolo 让一个 Agent 把知识打包成可移植的 Knowledge Image 文件，另一个 Agent 按摘要（digest）固定并在本地挂载，查询时返回 receipt id 与 state root，凭证文件留在执行查询的机器上，用于完整性校验。它不调用模型、不运行 Agent，宿主自行负责模型；V6 提供 KAR 确定性检索最小证据集与 Committed Evidence Graph，6.2.0 又加 Knolo Cortex 做有界证据检索与可验证追踪。定位是本地优先、确定性、无需向量数据库的知识资产管理。

**核心能力与机制：**
- 知识被打包为可移植的 Knowledge Image，通过摘要（digest）固定版本，挂载后可与本地副本比对，便于迁移与检查。
- 查询返回 receipt id 与 state root，receipt 留在查询机器上，用于完整性校验；README 强调这不等于证明某个主张为真。
- V6 的 KAR 能从 V5 Knowledge Image 与 Committed Evidence Graph 确定性检索最小证据集；SATISFIED 仅表示声明的证据要求满足。
- 6.2.0 加入 Knolo Cortex，提供有界证据检索与可验证追踪；词法检索、V5 镜像与 V4 包仍保留。

- **技术生态**：JavaScript/TypeScript / MCP / Knowledge Image / KAR / Knolo Cortex / Apache-2.0
- **上手参考**：README 节选未给出完整安装命令；可参考其 npm 包与 CLI 入口（如 @knolo/core、@knolo/cli、@knolo/mcp）及 KAR 指南开始，但具体命令需以仓库文档为准。
- **适合人群**：适合需要让多个 AI Agent 共享可检查、可迁移知识的开发者与团队；建议重点看 KAR、Cortex 与 composition 文档，以及 receipt/verify 相关示例，理解确定性检索与证据追踪的边界。
- **客观备注**：依赖宿主模型与 MCP 等生态，验证仅证明完整性而非答案真实性；部分组件、策略与运维 Domain Packs 标注 review-required，且不同语言/运行时支持范围不一致。

---

## 每日趋势 #3 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 6,868 · 今日 +1,369 · TypeScript · MIT

**定位：** 面向编码代理的电影级开场片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 视频源码与成片。

Cinetic v3 是一个给编码代理用的 motion design 技能：你提供开场片、功能演示或产品更新的 brief，代理会写脚本、设计动画、配乐剪辑并检查导出，最终交付成片和可修改的源码。它基于 Remotion 工作流，默认 1920×1080、60fps，可指定其他尺寸或时长；也提供 Codex/Claude Code 插件或通过 npx skills 安装的独立技能。README 强调可改一个颜色词就看到文字跳跃和墨水扩散等效果，并提供示例片段与编辑地图供学习。

**核心能力与机制：**
- 代理可按 brief 撰写脚本、设计动画、配乐剪辑并检查导出，输出可编辑源码而非仅成片。
- 默认 1920×1080 60fps 横屏，可在 brief 中指定其他尺寸或时长。
- 提供跳跃、发布片、四秒循环等示例，支持改颜色、逐帧检查剪辑节奏并复现动画。
- 含八种可运行的合成特效、字体与运动参考，以及本地听力室用于匹配音量、切换轨道和单独检查效果。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex / FFmpeg / Python
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio 安装独立技能；或按 README 用 Codex CLI / Claude Code 插件命令安装，并准备 Python 3.10+、FFmpeg（含 libx264 与 ffprobe）及所需 Python 依赖。
- **适合人群**：适合想用代码制作产品发布片、功能演示或说明片的开发者与设计者。进仓库可重点看 skills/cinetic-studio/SKILL.md、docs/studio.md、effects 与 type-and-vfx 参考，以及 examples 中的跳跃与发布片案例。
- **客观备注**：依赖编码代理与渲染环境，可能涉及音乐/音频素材与本地处理成本；README 未说明商业授权与平台完整适配细节，使用前需自行确认。

---

## 每日趋势 #4 · [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) · `新上榜`

⭐ 23,342 · 今日 +57 · TypeScript · MIT

**定位：** AG-UI 是一个开放轻量事件协议，用统一双向事件流把任意 AI 代理接入 Web、移动、终端或 Slack 等前端应用。

AI 代理常流式输出、工具调用、更新状态、暂停等待人工或派生子代理，各框架实现各异，导致前端需定制胶水。AG-UI 用类型化事件流统一代理与应用：代理端点接收 RunAgentInput 并流式返回事件，任何客户端都能渲染，代理不改也可接不同前端。它提供 1.0 稳定规范与 JSON Schema，TypeScript、Python、.NET SDK 据此生成，并可通过 CLI 脚手架或直接用 HTTP 端点与客户端通信。

**核心能力与机制：**
- 以双向事件流替代各框架自定义接线，代理发出类型化事件，任意客户端可渲染。
- 同一代理可服务 Web、移动、终端或 Slack等不同前端，客户端不因代理框架改变。
- 1.0 规范稳定冻结并有 JSON Schema，TS、Python、.NET SDK 由其生成，0.x 与 1.0 双向兼容。
- 代理只需 HTTP 端点接收 RunAgentInput 并流式返回事件；README 示例用 Python FastAPI 与 TypeScript HttpAgent 展示。

- **技术生态**：TypeScript / Python / .NET / JSON Schema / FastAPI / Uvicorn / HTTP 流式事件
- **上手参考**：可用 npx create-ag-ui-app@latest 脚手架生成接入代理框架的前端并设置 OPENAI_API_KEY 后 npm run dev；也可 pip install ag-ui-protocol fastapi uvicorn 运行 Python 示例代理，再用 Node.js 20+ 安装 @ag-ui/client tsx 运行 TypeScript 客户端。
- **适合人群**：适合希望统一代理与前端交互的前端、应用开发者及多代理/多框架项目；建议重点看 1.0 规范与迁移指南、SDK 生成方式，以及不同代理框架集成与客户端示例。
- **客观备注**：主要依赖 HTTP 服务与代理实现，README 示例调用 OpenAI 需配置 API Key；具体生产成本、平台适配与安全合规需自行评估。

---

## 每日趋势 #5 · [1jehuang/jcode](https://github.com/1jehuang/jcode) · `新上榜`

⭐ 23,053 · 今日 +180 · Rust · MIT

**定位：** Rust 编写的高性能编码代理 harness，支持多代理并行运行并共享后台进程，面向重度多代理开发工作流。

jcode 是一个用 Rust 编写的编码代理运行环境，核心特点是让多个代理在同一个仓库中并行运行，并由一个共享的后台进程统一管理。代理之间可互相消息、DM 或广播；当一个代理编辑了另一个代理已读文件导致代码变化时，服务器会通知该代理，可忽略或检查 diff 避免冲突。README 还提到视频输入、更新渠道和内存/启动时间基准测试，运行形态主要是终端 CLI。

**核心能力与机制：**
- 多个代理可在同一仓库并行运行，由服务器自动管理并支持原生协作。
- 代理可互发消息：单个代理私聊、广播给服务器所有代理或仅同一仓库代理。
- 当代理 A 编辑了代理 B 已读文件导致代码变化时，服务器通知 B，可忽略或检查 diff 避免冲突。
- README 称其内存与启动性能较其他工具更优：10 个无头会话总计 62.02 MiB，首次输入 19.1 ms（测试口径与日期需注意）。

- **技术生态**：Rust / CLI / MCP / LLM / AI Agent / Coding Agent
- **上手参考**：macOS/Linux 可执行 curl -fsSL https://jcode.sh/install | bash 安装；Windows 需在 PowerShell 中运行 irm https://jcode.sh/install.ps1 | iex 并执行 jcode。安装器自动选择 x64 或 ARM64，可使用现有终端。
- **适合人群**：适合关注多代理编码协作、终端代理工具和 Rust 性能的开发者。建议重点看 Swarm 协作/冲突处理文档、更新渠道与 Windows 设置，以及 README 所附基准测试的复现方法与测试条件。
- **客观备注**：README 未说明完整限制；使用视频输入可能依赖 OpenAI API key 或 ChatGPT/Codex 登录，模型与功能支持存在差异。

---

## 每日趋势 #6 · [antirez/ds4](https://github.com/antirez/ds4) · `连续上榜`

⭐ 25,045 · 今日 +202 · C · MIT

**定位：** 面向消费级硬件的本地大模型推理引擎，专注 DeepSeek V4 Flash/PRO 等模型，支持 Mac Metal、NVIDIA CUDA 与 ROCm。

DwarfStar 是一个自包含的原生推理引擎，面向个人可拥有的硬件，优先优化 DeepSeek V4 Flash（含实验性视觉模型）、V4.1 Flash、Mistral 5、GLM 5.x 及 Qwen3.8 Flash Next 等少数模型。它不是通用 GGUF 运行器，只能使用项目自行提供的 GGUF 文件；集成测试覆盖模型加载、提示渲染、工具调用、KV 状态、HTTP 服务器与编程代理。运行形态可配合 HTTP 服务器作为多用户 LLM 服务，并支持 SSD 流式加载、张量并行与流水线并行。

**核心能力与机制：**
- 以少数模型为核心优化，支持 DeepSeek V4 Flash/PRO、GLM 5.x、Mistral 5 与 Qwen3.8 Flash Next，含文本与视觉能力。
- 支持 Metal、CUDA 与 ROCm；Mac 主要面向 64GB/96GB 以上内存，CUDA 支持 Ada Lovelace（如 L40S）及多卡，ROCm 支持 Strix Halo。
- 提供 SSD 流式加载以运行超出内存容量的模型；两台 128GB Mac 经 RDMA 可做张量并行，多卡可作为多用户 LLM 服务器。
- README 称其八卡 L40S Flash 配置实测约 126 t/s 聚合生成速度、16 会话；并提供 GGUF、imatrix、质量与速度相关工具数据。

- **技术生态**：C / Metal / CUDA / ROCm / GGUF / HTTP 服务器
- **上手参考**：README 节选未给出具体安装或启动命令；需使用项目自行提供的 GGUF 模型文件，并在支持 Metal、CUDA 或 ROCm 的硬件上运行。
- **适合人群**：适合希望在 Mac、DGX Spark、Strix Halo 等消费/工作站硬件上运行前沿开放权重模型的开发者与部署者；进仓库可重点看模型支持与量化说明、GGUF 生成/流式加载文档，以及多卡与 HTTP 服务的集成测试。
- **客观备注**：仅支持项目特定 GGUF 与少数模型，并非通用 GGUF 运行器；依赖 llama.cpp/GGML 生态，部分大模型需大内存或 SSD 流式，硬件与量化配置要求高。

---

## 每日趋势 #7 · [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) · `连续上榜`

⭐ 52,773 · 今日 +613 · Python · MIT

**定位：** 一个含 3,800+ 可安装 AI 代理技能的库，面向 Claude Code、Codex、Cursor 等编码代理，提供可复用的任务流程。

AAS 是一个技能库：每个 SKILL.md 给代理一个可重复执行的任务方法，从审查 PR 到规划数据库迁移。用户可按主题浏览目录、用 GitHub CLI 安装单个技能并固定到发布版本，也可运行 AAS Core 做本地目录发现、由代理自行选择并预览计划；支持 Codex、Claude Code、Cursor、Gemini CLI 等工具，提供 CLI、MCP 和插件形态。

**核心能力与机制：**
- 收录 3,882+ 可安装技能，每个 SKILL.md 定义代理处理具体任务的可重复流程。
- AAS Core 支持本地目录检查、代理自主选择、技术栈校验和计划预览。
- 安装与分发支持 GitHub CLI 单技能安装并固定到发布版本，同时提供 CLI、MCP 和插件。
- 兼容 Codex、Claude Code、Cursor、Gemini CLI、GitHub Copilot、Antigravity、Kiro、OpenCode 等工具。

- **技术生态**：Python / SKILL.md / GitHub CLI / MCP / CLI / Plugins
- **上手参考**：README 提到可用 GitHub CLI 安装单个技能并固定到发布版本；也可运行 AAS Core 并按文档配置 Codex 或 Claude Code。具体命令以 README 安装章节和发布版本为准。
- **适合人群**：适合使用上述编码代理、希望复用代理工作流的开发者。建议重点看 AAS Core 预览说明、信任边界、技能目录与安装/回滚文档，并注意 Apply 与 recovery 仍处实验阶段。
- **客观备注**：AAS Core 仍为预览，Apply 与 recovery 实验性；npm 发布已永久禁用，且部分技能含第三方许可条款。

---

## 每日趋势 #8 · [google-research/harness2](https://github.com/google-research/harness2) · `新上榜`

⭐ 30,905 · 今日 +352 · Python · Apache-2.0

**定位：** Google 开源的递归 Agent 框架 Harness²，通过任务级与框架级双层递归优化提示、工具、记忆等组件，让模型在未见过任务上持续提升代理表现。

Harness² 是一个即插即用的递归 Agent 框架，围绕固定模型权重优化“harness”（系统提示、护栏、记忆、工具引导、子代理、技能、脚本与插件）。任务级递归用对比式 Propose–Probe–Compose 提出编辑、在同一任务上探针效果并据此组合成改进版 harness，无需真值反馈；框架级递归则把采纳的 harness 与有证据的经验写入持久改进 harness，指导后续任务。支持并行/顺序递归、OpenCode 与 Codex 执行器，以及 JobBench、LAB、WorkBuddy-Bench 三个专业基准，通常以 CLI 命令运行。

**核心能力与机制：**
- 任务级递归通过 Propose–Probe–Compose 提出 harness 编辑、在同一任务上探针执行对比，并组合成改进版 harness，不依赖真值反馈。
- 框架级递归把采纳的 harness 与证据支持的经验写入持久改进 harness，用于引导后续任务的自动改进。
- 在三个专业基准和四个模型–harness 配置中，单步提升 GLM-5 与 Gemini 3.5 Flash 相对基础 harness 的表现，最高分别达 11.5 分、4.5 分和 11.8 个百分点。
- 支持并行与顺序递归、OpenCode 与 Codex 执行器，并覆盖 JobBench、LAB 与 WorkBuddy-Bench；任务级递归预算增加可带来进一步收益。

- **技术生态**：Python / uv / Node.js / Google Cloud CLI / Vertex AI / OpenCode / Codex
- **上手参考**：需 Linux、Python 3.12 与 uv：在仓库根目录执行 uv venv --python 3.12 .venv、source .venv/bin/activate、uv pip install -e '.[render]'，再运行 harness2-demo --output runs/demo --k 2；本地演示无需模型凭据。模型基准还需 Node.js 20+、Google Cloud CLI、相关依赖并配置 .env 与 gcloud 认证。
- **适合人群**：适合研究 Agent 自我改进、harness 设计与专业基准评测的开发者与研究者；建议重点看 harness 八个可编辑组件、Propose–Probe–Compose 实现、递归预算与并行/顺序模式，以及各基准的数据与评分说明。
- **客观备注**：模型基准调用会产生 API 费用；LAB 需 Pandoc 与 Poppler，WorkBuddy-Bench 需 Docker，模型与执行器配置较复杂。

---

## 每日趋势 #9 · [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) · `新上榜`

⭐ 12,960 · 今日 +188 · Python · MIT

**定位：** 面向 Claude 的红队技能库：用结构化 SKILL.md 提示 Claude 处理 SQLi、shellcode、EDR 规避等攻击面，适合授权渗透与安全研究。

claude-red 是一个精选的越权安全技能库，每个技能都是一个 SKILL.md 文件，用于引导 Claude 掌握特定攻击面的专家方法，从 SQL 注入到 shellcode、EDR 规避到 ADCS 滥用。技能按对话触发按需加载，未使用技能不占用上下文；可克隆到 Claude Skills 目录、通过 install.sh 安装，或把 SKILL.md 内容传给 Claude Code 的系统文件。定位是授权红队、漏洞赏金 triage、安全研究、CTF 训练和攻击面探索。

**核心能力与机制：**
- 以 SKILL.md 结构化提示词 priming Claude，覆盖从 SQLi 到 shellcode、EDR 规避到 ADCS 滥用的攻击面。
- 技能按对话触发按需加载，未使用技能不占用上下文，降低提示成本。
- 提供 20+ 分类与技能索引，含 Web、无线、AD、云、移动、IoT、漏洞开发、AI 安全等方向。
- 支持 Claude Skills、Claude Code、Claude.ai 手动粘贴及 install.sh 安装，部署灵活。

- **技术生态**：Python / Claude Skills / SKILL.md / Claude Code / Git / MIT License
- **上手参考**：克隆仓库到 Claude Skills 目录：git clone https://github.com/SnailSploit/claude-red ~/.claude/skills/claude-red；也可用 ./install.sh 交互安装，或 --target/--category 指定目标与分类。
- **适合人群**：适合红队、漏洞赏金、安全研究与 CTF 训练者，关注 Claude 辅助攻击方法论的落地。建议重点看 Skills 目录下各攻击面的 SKILL.md 内容、触发条件与安装/加载方式，并结合授权环境验证。
- **客观备注**：内容面向攻击方法，仅适合授权测试与研究；依赖 Claude 服务/模型能力，具体效果与合规风险需自行评估。

---

## 每日趋势 #10 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 11,772 · 今日 +533 · Rust · MIT

**定位：** 面向会议的本地优先 AI 笔记本，免 Bot 加入会议，设备端听音与转写，笔记存本地 SQLite，支持 BYOK。

anarlog 是开源的 Granola 替代品：会议时不向通话加入机器人，而是监听本机设备音频，可在本地转写，并把笔记保存在本地 SQLite 数据库中。它面向重视隐私的会议记录与笔记用户，提供桌面应用形态；macOS 15+ 支持 Homebrew 与 DMG，Linux 与 Windows 仍为 Beta。核心差异是本地优先、无 Bot 参与，并可自带模型或 API 密钥（BYOK）。

**核心能力与机制：**
- 不向会议通话加入 Bot，直接监听本机设备音频来记录会议。
- 支持设备端转写：Apple Silicon 上可用 Soniqo/Apple Speech 实时转写，也可内置 Whisper 模型批量转写。
- 笔记与数据保存在本地 SQLite 数据库，强调 local-first 与隐私。
- 支持 BYOK，可使用用户自选的转写或模型提供方。

- **技术生态**：Rust / GPUI / SQLite / macOS / Windows / Linux
- **上手参考**：macOS 15 或更高可执行 `brew install --cask anarlog`，或从 anarlog.so/download 获取 DMG；Linux 与 Windows 提供 Beta 安装包或 APT 源，具体命令见 README 安装章节。
- **适合人群**：适合希望本地记录会议、避免 Bot 进入通话的开发者与隐私敏感用户；建议重点看本地转写条件（Apple Silicon、Whisper 批量与 CPU 指令要求）、BYOK 配置及各平台 Beta 适配。
- **客观备注**：Linux 与 Windows 仍为 Beta；实时设备端转写依赖支持的 Apple Silicon Mac，Intel Mac 或部分平台需本地服务器或自选提供方，可能涉及额外配置与成本。

---

## 每日趋势 #11 · [immich-app/immich](https://github.com/immich-app/immich) · `连续上榜`

⭐ 122,966 · 今日 +682 · TypeScript · AGPL-3.0

**定位：** 自托管照片视频管理服务，替代 Google Photos，支持多用户、相册、面部识别与搜索，提供 Web 与移动端客户端。

Immich 是一款高性能自托管照片和视频管理方案，面向希望本地保存并管理个人媒体的用户与家庭。它提供 Web 管理界面和移动端 App，支持上传、查看、备份、相册、分享、标签、EXIF/地图、面部识别与聚类，以及基于元数据、对象、面部和 CLIP 的搜索；移动端支持自动/后台备份、选择性相册备份、去重、LivePhoto/MotionPhoto、离线与只读画廊等。核心是服务端存储与多用户协作，配合移动端自动同步，形成类似 Google Photos 的体验。

**核心能力与机制：**
- 移动端支持自动备份、后台备份、选择性相册备份、去重及 LivePhoto/MotionPhoto 备份与播放。
- Web 与移动端均支持上传查看、相册/共享相册、收藏与归档、虚拟滚动、原始格式及 EXIF/地图元数据。
- 搜索可结合元数据、对象、面部和 CLIP；另有面部识别与聚类、回忆、360 度图像展示、全局地图等功能。
- 支持多用户、用户自定义存储结构、API Keys、OAuth、公开与合作伙伴分享，以及 Web 端管理员用户管理。

- **技术生态**：TypeScript / Node.js / NestJS / Flutter / Web 应用 / 移动端 App
- **上手参考**：README 未给出具体安装命令；可参考官方文档 https://docs.immich.app/ 及安装要求页面自行部署，并可通过 demo.immich.app 体验（账号 demo@immich.app / demo）。
- **适合人群**：适合需要自托管照片视频管理、希望替代 Google Photos 并关注多用户与移动端自动备份的开发者/家庭用户。建议重点看安装要求、架构/部署文档，以及移动端备份与去重、面部/搜索能力的实际表现。
- **客观备注**：需自行基础设施与备份，README 强调遵循 3-2-1 备份策略；功能与平台支持存在差异，部署维护复杂度较高。

---

## 每日趋势 #12 · [openhackai/OpenHack](https://github.com/openhackai/OpenHack) · `新上榜`

⭐ 2,946 · 今日 +511 · TypeScript · AGPL-3.0

**定位：** 一款本地 AI 安全扫描器，面向开发者与授权测试人员，通过源码审查与 Docker 沙箱外网渗透测试找出漏洞。

OpenHack 是本地运行的 AI 安全工具，先审查源码并生成带 PoC 的确认发现，再对授权的运行中 Web 应用进行外部渗透测试：源码扫描会映射代码库、分配针对性审查、挑战候选发现并判断证据；渗透测试在 Docker 沙箱中从外部测试，每个发现由独立 agent 复现并编写运行 PoC。扫描历史、发现、备注与配置保存在本地工作区，无需账号；需接入 AI 提供商处理源码片段或请求，界面可在浏览器仪表盘或终端使用。

**核心能力与机制：**
- 源码扫描映射代码库、分配针对性审查、挑战候选发现并判断证据，确认发现附可自行运行的 PoC。
- 渗透测试在 Docker 沙箱中从外部测试运行中的 Web 应用，每个发现由独立 agent 复现并编写运行 PoC。
- 扫描历史、发现、备注与配置保存在本地工作区，无需账号；AI 提供商处理每次审查所需的源码片段或请求。

- **技术生态**：TypeScript / Bun / Docker / AI 提供商 / OpenAI 兼容 API / 浏览器仪表盘 / 终端 TUI
- **上手参考**：macOS 或 Linux 可执行 curl -fsSL https://install.openhack.com | sh 安装；随后运行 openhack，打开 http://127.0.0.1:6969，按向导连接 AI 提供商、选择模型与项目并开始扫描。渗透测试还需要 Docker。
- **适合人群**：适合关注开源 AI 安全扫描与授权渗透测试的开发者、安全团队；可重点看源码审查与 Docker 沙箱渗透测试的流程、PoC 生成及 benchmark 文档，并注意 Windows 发布与 musl 系统支持现状。
- **客观备注**：依赖 AI 提供商 API 或订阅并产生相关成本；渗透测试需 Docker，仅支持 macOS/Linux 且 Linux 构建面向 glibc，Windows 与 Alpine/musl 暂不支持。

---

## 每日趋势 #13 · [ZigZagBoi1/V14.00-v14.23-Research](https://github.com/ZigZagBoi1/V14.00-v14.23-Research) · `新上榜`

⭐ 933 · 今日 +42 · Assembly · Other

**定位：** 面向 PS5 14.00–14.23 的开源越狱研究仓库，提供 WebKit 漏洞到内核读写的证据化 PoC，供研究者复现与自行构建。

该仓库聚焦 PS5 固件 14.00–14.23 的越狱研究，核心是 WebKit 用户态漏洞利用、内核攻击面分析，以及可复现的探针与证据流程。README 称 14.00 已实现内核读写、ELF 执行和真实系统调用，并展示 Fat 型号支持、KRECON 等结果；完整链路以 exploit/ 与 document/en/ps5/ 中的 JS/加载器等可运行代码形式提供，按固件自动选择已校准的 gadget 与堆几何参数。运行形态偏研究/工具链而非普通消费级应用，需自行构建并在目标环境测试。

**核心能力与机制：**
- README 称 retail 14.00 已完成内核读写演示，probe730 报告命中 1024、GPU 物理写回读回匹配及 ELF 执行验证。
- 提供从 FontFace UAF、用户态读写、ROP 构建、阶段分配到内核 exploit 与 ELF 加载器的完整可运行链路。
- WebKit gadget 偏移已为 13.60、14.00、14.10 校准，加载器可按固件自动选择，新增固件需补偏移与校准文件。
- 另列 IPMI H5 双释放、AIO P9-2 竞争等内核漏洞分析与回收计划，其中部分为分析阶段。

- **技术生态**：Assembly / JavaScript / WebKit 漏洞利用 / ROP / 内核漏洞研究 / PlayStation 5 固件 14.00–14.23 / Git 仓库与证据文档
- **上手参考**：README 建议先阅读 POCs/ 中的 PoC 写作与 retail 14.00 内核读写证据报告，再查看 exploit/ 与 document/en/ps5/ 中的链路代码；具体构建与运行命令在节选中未给出。
- **适合人群**：适合 PS5 固件、浏览器漏洞、内核利用与逆向研究的开发者；建议重点看 findings/ 的证据等级、exploit/ 链路实现，以及各固件偏移与校准文件的差异。
- **客观备注**：涉及控制台越狱与内核利用，可能违反设备条款或法律，且依赖特定固件/硬件与构建环境；README 显示部分漏洞仍为分析阶段。

---

## 每日趋势 #14 · [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) · `新上榜`

⭐ 131,497 · 今日 +659 · Python · AGPL-3.0

**定位：** 一款完全本地运行的开源 AI 语音工作室，支持克隆、设计、配音、转写与有声书创作，覆盖 646 种语言。

VoiceStudio 是一个面向个人与创作者的桌面/本地 AI 语音工作室，把语音克隆、语音设计、视频配音、语音输入、转写和有声书/故事旁白整合到一个工作区里。它默认使用 k2-fsa/OmniVoice 引擎，也可在 Model Manager 选择并下载多种本地模型，按需运行。用户可在笔记本、台式机、服务器、手机、平板等设备上使用；提供本地 API、MCP、可复用配方和监控文件夹等自动化能力。Pro 与 Cloud 是可选的商业/托管扩展，核心本地应用免费且无需账号。

**核心能力与机制：**
- 用干净的参考录音克隆出熟悉声音，并生成该人物的语音。
- 描述声音即可生成语音，并将视频翻译配音、使语音与原视频时间对齐。
- 内置浮动语音输入和本地转写，可处理故事、有声书及排队批量任务。
- 提供本地 API、MCP、可复用配方和监控文件夹，便于连接与自动化。

- **技术生态**：Python / PyTorch / Hugging Face / CUDA / MLX / GGUF
- **上手参考**：README 提供网站、下载、入门文档与安装方式；macOS 可通过 Homebrew 安装：brew tap debpalash/tap、brew trust --cask debpalash/tap/voicestudio、brew install --cask debpalash/tap/voicestudio（具体命令在 README 截断处，需以官方文档为准）。
- **适合人群**：适合希望在本地运行语音克隆/配音/转写、减少云端依赖的开发者与创作者。建议重点看 Model Manager 的模型与许可证说明、引擎兼容性与安装文档，并核对默认 OmniVoice 权重的非商业限制。
- **客观备注**：默认 OmniVoice 模型权重为 CC-BY-NC 非商业许可，客户项目前须逐个检查模型许可；Pro 需账号且为闭源构建，Cloud 尚未可用。

---

## 每周趋势 #1 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 21,117 · 本周 +9,491 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 CLI 代理，基于 Docker Compose 启动本地服务，辅助 AI 完成攻击与调查流程。

Decepticon 是一个自主红队代理，面向安全研究与红队人员，用于辅助渗透测试与目标调查。当前可安装的 OSS 版本是终端 CLI，配合 Docker Compose 在本地启动核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱），专项工具如 BloodHound CE、Sliver C2、REA/Ghidra 按需启动。用户通过交互式 CLI 配置模型与 API 密钥、选择模型并发起任务；README 称其可自主执行攻击性测试，但具体能力与边界以实际版本与授权环境为准。Rust 运行时仅为源码预览，桌面与移动端尚未随 OSS 安装器发布。

**核心能力与机制：**
- 终端 CLI 交互式工作流：输入 / 浏览命令、Tab 补全、/plan 规划、/mode red 或 blue 切换红队或蓝队调查。
- 本地 Docker Compose 核心栈：默认启动 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 与沙箱，专项负载按需启动。
- 多平台安装：macOS、Linux、Windows 原生或 WSL2 均支持，安装脚本拉取服务并进入 CLI；Rust 端为可选源码预览。

- **技术生态**：Python / LangGraph / Docker Compose / PostgreSQL / Neo4j / LiteLLM
- **上手参考**：安装 Docker 与 Docker Compose v2；在 macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置提供商、API 密钥与模型配置，最后运行 decepticon 启动核心栈并进入终端 CLI。
- **适合人群**：适合关注 AI 渗透测试与红队自动化的安全研究者、开发者；建议重点看 docs/getting-started.md 与 setup-guide.md，并核对当前版本的授权边界、模型成本与专项工具支持。
- **客观备注**：依赖商业模型 API 可能产生成本；当前 OSS 版为 Python CLI 与 Compose 栈，Rust、桌面与移动端能力尚未完整发布，使用前须遵守授权与法律约束。

---

## 每周趋势 #2 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 12,440 · 本周 +3,746 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供 Figma、Notion、移动端与 Web 构建等可安装插件模板，帮助开发者快速搭建技能与 MCP 能力。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需带 .codex-plugin/plugin.json 清单，可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场在 .agents/plugins/marketplace.json 并指向 plugins/，API 密钥登录用户另有 api_marketplace.json。示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 开发、Web 部署与支付、Expo/React Native 等，适合作为插件结构与工作流的参考。

**核心能力与机制：**
- plugins/figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则。
- plugins/notion 示例覆盖规划、研究、会议与知识捕获。
- plugins/build-ios-apps 与 build-macos-apps 提供 SwiftUI/AppKit 实现、重构、性能调试与打包流程。
- plugins/build-web-apps 涵盖部署、UI、支付与数据库工作流；plugins/expo 涉及 Expo/React Native、SDK 升级与 EAS 流程。

- **技术生态**：JavaScript / Codex / MCP / Skills / SwiftUI / Expo
- **适合人群**：适合使用 Codex 并想了解插件清单、技能与 MCP 集成的开发者；可重点阅读各插件的 manifest、skills 与 MCP 配置，并对比示例工作流。
- **客观备注**：仓库为示例集合，未标注许可证；部分插件可能依赖外部服务或账号，且具体功能以各插件文档为准。

---

## 每周趋势 #3 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 74,442 · 本周 +4,495 · HTML · MIT

**定位：** 面向 Claude Code 用户的实践手册，收集 Agent、Commands、Skills 等配置与工作流，帮开发者从 Vibe Coding 走向 Agentic Engineering。

这是一个聚焦 Claude Code 使用实践的知识仓库，主要用 HTML 页面组织内容，覆盖 Subagents、Commands、Skills、Workflows、Hooks、MCP、Plugins、Settings、Memory、Checkpointing、Sessions、上下文管理与 CLI 启动参数等机制，并给出对应文件位置和官方文档链接。README 还列出 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode、Advisor 等热门功能，适合按功能查阅和模仿配置；具体安装与使用以仓库 How to Use 及官方文档为准。

**核心能力与机制：**
- 按 Subagents、Commands、Skills、Hooks、MCP、Plugins 等功能分类，标明配置文件位置与官方文档入口，便于查阅。
- 提供 Workflows 示例如 weather-orchestrator.md，并整理 Skills 用于大型 mono-repo 的报告，帮助设计多 Agent 工作流。
- 收录 Auto Mode、Ultrareview、Eval Builder、Channels、Devcontainers、No Flicker Mode、Fast Mode 等热门功能及命令或配置入口。
- 覆盖 Memory、Checkpointing、Sessions、Context Window、CLI Startup Flags 等日常开发与上下文管理要点。

- **技术生态**：Claude Code / HTML / Markdown / Agentic Coding / MCP / Skills
- **上手参考**：克隆或浏览仓库，阅读 How to Use 部分，按需查看 .claude/agents、commands、skills、hooks、settings 等示例与官方文档；具体安装命令以 README 及 Claude Code 官方文档为准。
- **适合人群**：适合正在用 Claude Code 做 Agentic 编码的开发者与团队，想系统学习配置、工作流和最佳实践；建议重点看 How to Use、功能分类表、Workflows/Skills 报告，并与官方文档对照验证。
- **客观备注**：主要是文档与示例聚合，功能以 Claude Code 版本和官方支持为限；配置可能涉及权限、MCP 或外部服务，需自行评估安全与成本。

---

## 每周趋势 #4 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 21,142 · 本周 +10,070 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅与离线下载。

HentaiPark 是一个成人内容聚合客户端，连接多个第三方站点，按二次元、三次元和媒体类型筛选并多站搜索，也能粘贴链接或番号直达作品。它支持漫画滚动/翻页/双页阅读、视频选集与倍速续播、小说书签标注与朗读，并提供收藏分组、追更订阅、榜单、图片反搜、在线游戏、CBZ/PDF 导出及隐私与备份功能。Android 手机版是唯一推荐日常使用的版本，平板与其他端多为原型或受限阶段；内容来自第三方站点，应用不托管原站内容。

**核心能力与机制：**
- 多站统一检索，按二次元、三次元和媒体类型筛选，粘贴链接或番号可直达作品。
- 支持漫画滚动、翻页与双页阅读，视频选集、倍速与续播，小说书签、标注与朗读。
- 可下载漫画、视频、音声、小说、帖子附件及游戏资源，导入导出 CBZ 并导出完成图集 PDF。
- 提供榜单、图片反搜、站点评论/回复/弹幕、翻译与标签屏蔽，以及应用锁、无痕浏览、封面模糊和备份。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载 Android 7.0+ 手机版 APK（多数设备选 arm64-v8a）并安装；或按 README 自行构建 Web/其他平台。安装后在「发现」分类或搜索，打开作品阅读/播放，收藏并按需下载；需登录或代理的站点可在「我的 → 站点」与「我的 → 网络」设置。
- **适合人群**：适合需要跨站聚合成人内容、统一搜索与离线管理的成年用户，且能接受 Android 手机为主、其他端不成熟的现状。建议重点看 docs/PLATFORMS.md、docs/SITES.md 与站点/下载/隐私限制说明，并自行评估第三方插件安全性。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异，需遵守当地法律与站点规则；部分端未成熟，备份与凭据、反搜隐私及 AI 服务费用需注意。

---

## 每周趋势 #5 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `连续上榜`

⭐ 29,145 · 本周 +11,319 · Rust · AGPL-3.0

**定位：** 基于 Rust 与 GPUI 的 Windows 任务管理器，替代系统任务管理器，提供进程、性能、历史与连接等多功能。

Argus 是一款现代 Windows 任务管理器，用 Rust 直接调用 Windows 原生接口，并基于 GPUI Kit 构建原生界面，图表随屏幕刷新率连续流动。它以进程、性能、历史回溯、文件占用、连接端口、服务与启动项等页面组织功能，可替换系统任务管理器并响应 Ctrl+Shift+Esc，支持托盘与桌面/任务栏常驻监控。数据本地处理，默认不含遥测与自动崩溃上报。

**核心能力与机制：**
- 进程页支持按应用、进程树或列表查看，搜索排序，结束进程树，多选批量结束并调整优先级与 CPU 核心。
- 性能页显示 CPU 每核心、频率、温度与功耗、网络速率，以及内存、磁盘 SMART 与显卡详情。
- 历史回溯可选时间范围并点击曲线任意时刻，查看当时最忙的进程；默认保留 30 天历史。
- 文件占用可将文件或文件夹拖入窗口列出占用进程；连接与端口可按端口查找并直接断开。

- **技术生态**：Rust / GPUI Kit / windows-rs / Windows 10/11 / MCP / NSIS
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装说明安装后即可使用；替换系统任务管理器可设置响应 Ctrl+Shift+Esc。源码构建需 Rust 1.100.0+、Node.js 26.x 或 24.x LTS、pnpm 与 Visual Studio Build Tools，并在仓库根目录运行 .
start.bat。
- **适合人群**：适合需要更快启动、更丰富硬件读数与历史排查的 Windows 用户。建议重点看对比文档、硬件数据来源与限制、MCP 访问说明及已知问题，确认传感器与权限需求。
- **客观备注**：需 Windows 10 22H2 及以上与 DirectX 11 设备；CPU 温度等传感器依赖内核传感器或 PawnIO 驱动，部分功能受硬件与权限限制。

---

## 每周趋势 #7 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 43,234 · 本周 +4,725 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出放进沙箱和 SQLite 索引，按需检索，减少上下文占用。

它在编码 Agent 读取文件、执行命令或抓取页面时，把完整输出交给本地沙箱处理，全文索引存到机器上的 SQLite（每项目一个 context.db），Agent 只拿到自己需要的片段。Code Mode 让 Agent 写短脚本，脚本打印内容才进入上下文。支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent，安装后可离线使用，数据与使用记录留在本地，零遥测。另有独立的付费 Gateway 服务，提供会话检索与跨会话记忆。

**核心能力与机制：**
- 工具输出先进入本地沙箱，全文存入 SQLite 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，仅脚本打印内容进入上下文。
- 在 36 条原始输出不小于 10 KB 的测试行中，中等回复较原始输出小 99.4%。
- 支持 11 款编码 Agent，含 Claude Code、Codex、OpenCode、Gemini CLI、Copilot CLI 等，安装后可离线运行。

- **技术生态**：JavaScript/TypeScript / Node.js 24.15+ / SQLite FTS5 / 本地沙箱 / Claude Code / Codex / OpenCode / Gemini CLI / Copilot CLI / npm
- **上手参考**：先安装 Node 24.15.0 或更高版本；Windows 还需 Git for Windows（工具在 Git Bash 运行）。按 Agent 选择安装命令，复制对应块执行；可用更新、检查与卸载步骤，卸载时保留 ~/.context-mode 以保留数据。
- **适合人群**：适合希望降低 Claude Code、Codex 等 Agent 上下文消耗、处理大体积工具输出的开发者。建议重点看安装与 Agent 兼容性文档、Code Mode 工作原理，以及 36 条基准测试的原始数据与方法。
- **客观备注**：核心插件免费但采用 source-available 许可；独立 Gateway 需账号与订阅。依赖 Node 24.15+，Windows 需 Git for Windows，且需按 Agent 安装。

---

## 每周趋势 #8 · [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) · `连续上榜`

⭐ 5,596 · 本周 +1,662 · Go · AGPL-3.0

**定位：** 单二进制自托管客服工单系统，整合邮箱、实时聊天与 WhatsApp，替代 Intercom、Zendesk、Chatwoot。

LibreDesk 是开源自托管客服台，面向需要统一处理邮件、实时聊天和 WhatsApp 会话的团队。它用 Go 编写并打包为单个二进制，配合 Postgres 与 Redis 运行；支持共享收件箱、知识库、AI 助手与客服副驾驶、自动分配、SLA、CSAT 与分析，以及 SSO、API 与 Webhook。部署可通过 Docker Compose 或二进制方式进行，界面面向客服代理和管理员。

**核心能力与机制：**
- 共享收件箱把邮件、实时聊天和 WhatsApp 对话集中到一个工作区，便于团队统一处理。
- AI 助手可基于知识库回答实时聊天问题，并在需要时把对话交给人工客服。
- 客服副驾驶可起草回复、总结对话并在不离开收件箱的情况下查找答案。
- 支持规则自动打标、分配与路由、自动分配、SLA 提醒、CSAT 评分与响应时间等分析。

- **技术生态**：Go / Vue.js 3 / Shadcn UI / PostgreSQL / Redis / Docker Compose
- **上手参考**：可下载最新 release 并运行 ./libredesk --install 初始化 Postgres，再执行 --set-system-user-password 设置 System 用户密码，随后运行 ./libredesk 并访问 http://localhost:9000 登录；也可用 Docker Compose 部署。
- **适合人群**：适合需要自托管客服系统并希望整合多渠道的团队与开发者。建议重点看安装与配置文档、AI 知识库接入方式，以及与 Chatwoot、Intercom、Zendesk 在功能和运维成本上的差异。
- **客观备注**：需自行维护 Postgres、Redis 和部署环境；AI 能力依赖知识库与外部服务配置，WhatsApp 还需通过 Meta Cloud API 连接号码。

---

## 每周趋势 #9 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 7,438 · 本周 +2,090 · Python · Apache-2.0

**定位：** 一套面向 Gemini API/SDK 与模型交互的 Agent Skills 库，用于补充 LLM 知识过时、生成 API 代码不符合最佳实践的问题。

LLM 训练知识固定，无法及时跟上新库、SDK 变更和最佳实践演进，导致生成的 Gemini API 代码可能过时或不规范。本仓库提供可安装的 Skills，作为轻量上下文注入给 agent，覆盖 Gemini API 开发、CLI 调用、嵌入与 RAG、实时音视频流、视频生成及 3D/视频世界模拟等场景。Skills 按主题分目录，支持通过 Vercel skills CLI 或 Context7 skills CLI 安装到 AI 编程助手或包管理器；README 还给出评估数据，称加入相关 skill 后，agent 生成符合最佳实践的正确 API 代码比例在 Gemini 3 Flash 下为 87%、Gemini 3.1 Pro 下为 96%。

**核心能力与机制：**
- gemini-api-dev 覆盖 Interactions API 与 Decisions API，包括文本生成、多轮对话、流式、函数调用、结构化输出、决策、图像/音乐/音频/TTS/语音设计与复制、托管 agent、Deep Research 及 Python/TypeScript SDK。
- gemini-api-cli 聚焦从 shell 调用 Gemini API，支持文本与媒体生成、文件与 YouTube 分析、转录、Deep Research、Antigravity sandboxes，并提供 --jq / --body 脚本化。
- gemini-embeddings-rag 覆盖 gemini-embedding-2/001、检索设计、向量库、File Search stores、metadata filters 与 citations，适合构建 RAG。
- gemini-live-api-dev 覆盖 Gemini Live 1/Duplex 1 与 Live Interactions API（WebRTC/WebSocket v1beta），含 BidiGenerateContent、临时认证 token、语音活动检测、异步工具、重连、实时翻译与转录。

- **技术生态**：Python / TypeScript SDK / Gemini API / Interactions API / Gemini CLI / shell / RAG / embeddings / File Search
- **上手参考**：可通过 Vercel skills CLI 浏览或安装：npx skills add google-gemini/gemini-skills --list 查看全部；npx skills add google-gemini/gemini-skills --skill gemini-api-dev 安装指定 skill。README 还提到可用 Context7 skills CLI。
- **适合人群**：适合使用 Gemini API/SDK 开发应用、或让 AI 编程助手生成 Gemini 相关代码的开发者。建议重点看 skills 目录各技能的具体覆盖范围、安装方式，以及 README 链接的评估博客与对比/最佳实践说明。
- **客观备注**：主要依赖 Gemini API 及相关服务/模型，可能产生 API 调用成本；部分技能或模型可能随版本变化，README 也提示 vertex-ai-api-dev 已迁移至其他仓库。

---

## 每周趋势 #10 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 23,396 · 本周 +4,510 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac/PC 也能跑大模型。

Magnitude 是一个开源本地推理引擎，面向想在自家硬件上运行开放模型的开发者和 Agent 用户。它把稀疏 MoE 模型切成多个专家分层：GPU 存共享层和常用专家，系统 RAM 存下一层，NVMe SSD 存其余部分，并预测预取下一 token 需要的专家，避免显存不够就无法运行。它还会按实际芯片自动编译优化内核、匹配推测解码草稿，并配置机器参数，无需手动调参；桌面应用、无头 CLI 和 Docker 均可使用，可一键接入 Pi、OpenCode、Codex、Claude Code 等 Agent。

**核心能力与机制：**
- 把模型专家分层存放在 GPU、RAM 和 SSD，并预取到下一层，让显存不足也能运行更大模型。
- 在下载模型时自动针对具体硬件编译和优化内核，并为每个模型匹配最佳推测解码草稿。
- 面向并发 Agent 设计，灵活调整 KV 内存并复用共享前缀缓存，提升多任务运行效率。
- 支持 Apple Silicon、NVIDIA、AMD、Intel GPU 或纯 CPU，以及 macOS、Linux、Windows。

- **技术生态**：Rust / GGUF / Hugging Face / MoE 专家流式传输 / GPU/RAM/SSD 分层推理 / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；也可使用 curl -fsSL https://magnitude.dev/install.sh | sh 安装 CLI（macOS/Linux），或 PowerShell 的 irm https://magnitude.dev/install.ps1 | iex。
- **适合人群**：适合希望在普通 Mac/PC 本地运行开放大模型、并接入现有 Agent 的开发者。建议重点看其分层专家流式与预取机制、硬件自动内核调优，以及官方基准和支持的模型/Agent 列表。
- **客观备注**：依赖本地硬件性能与 NVMe 速度，VRAM 至少需容纳模型激活专家；模型和 Agent 支持有范围，且需自行下载模型。

---

## 每周趋势 #11 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 274,882 · 本周 +3,706 · Python · Other

**定位：** Nous Research 的自我改进 AI 代理，记住偏好与对话历史，把复杂任务变成可复用技能，支持 CLI、桌面与移动端。

Hermes Agent 是 Nous Research 推出的自我改进 AI 代理：用代理 curated 的记忆与 FTS5 会话检索跨会话回忆，复杂任务后自动创建并自我优化技能，支持多模型切换与 Telegram、Discord、Slack、WhatsApp、Signal 等平台网关。它提供带多行编辑与斜杠命令补全的 TUI、cron 定时自动化、隔离子代理并行委派，以及本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等六种终端后端，可在笔记本、VPS 或服务器上运行。

**核心能力与机制：**
- 代理 curated 记忆配合周期性提示，复杂任务后自主创建技能，技能在使用中自我改进。
- FTS5 会话搜索加 LLM 摘要实现跨会话回忆，并兼容 agentskills.io 开放标准。
- 内置 cron 调度器可将自然语言定义的日报、夜间备份、周审计交付到任意平台。
- 六种内置终端后端含本地、Docker、SSH、Modal、Daytona、Vercel Sandbox，另有 Singularity/Apptainer 插件后端。

- **技术生态**：Python / TUI 终端界面 / FTS5 / Docker / SSH / Modal/Daytona/Vercel Sandbox
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermesagent.com/install.sh | bash 安装；Windows PowerShell 用 iex (irm https://hermesagent.com/install.ps1)。安装后重新加载 shell 并运行 hermes 开始聊天。
- **适合人群**：适合希望用 AI 代理长期记忆、自动化定时任务并跨平台接续对话的开发者与运维者；建议重点看记忆与技能学习机制、终端后端与调度文档，并对比不同模型与运行环境的表现。
- **客观备注**：依赖多家模型提供商或自定义端点，可能产生 API 费用；不同终端后端与平台适配复杂度高，README 未说明全部功能的成熟度与许可细节。

---

## 7天新星 #1 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `连续上榜`

⭐ 36,127 · 7天新星 · Python · MIT

**定位：** 一款免费开源的语音+屏幕桌面代理，支持 macOS、Windows、Linux，可接任意 LLM 模型，边说边操作。

Freefall 是一款语音与屏幕驱动的桌面代理：它实时流式传输屏幕与语音，边说边开始操作，并把快速判断交给快速决策模型，复杂规划交给大模型。它可接 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地模型，macOS 版成熟，Windows/Linux 处预览阶段；macOS 需 14+ 且 Apple silicon，Intel Mac 不支持。

**核心能力与机制：**
- 实时流式传输屏幕与语音，边说边行动，快速判断交给快速决策模型，复杂规划交给大模型。
- 支持 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地机器上的模型，模型可替换。
- 首次打开可先跑无模型、无密钥、无权限的 dry run；Demo 脚本模型无需密钥或网络。
- macOS 需 Screen & System Audio Recording、Accessibility、Microphone 权限；权限缺失时答案卡会指出缺什么及在哪开。

- **技术生态**：Python / macOS / Windows / Linux / OpenAI / Anthropic
- **上手参考**：macOS 可执行 curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh（会先校验 SHA-256，无 sudo）；或 git clone 后 make app 并打开 app/build/Freefall.app。首次打开需在系统设置中授予屏幕/系统音频、辅助功能、麦克风权限。
- **适合人群**：适合想用语音操作电脑、希望换用自己喜欢模型的开发者与高效用户；进仓库可重点看安装/权限流程、模型与本地运行说明，以及 macOS 签名与 Windows/Linux 预览限制。
- **客观备注**：Windows/Linux 仅预览，未签名安装包可能触发系统警告；依赖所选模型 API 或本地服务，需配置密钥并注意数据发送范围；Intel Mac 不支持。

---

## 7天新星 #2 · [anthropics/rattle](https://github.com/anthropics/rattle) · `连续上榜`

⭐ 25,722 · 7天新星 · Rust · Apache-2.0

**定位：** Rust 风格的依赖类型语言，能把程序正确性验证延伸到 x86 机器码字节，面向需要强保证的系统编程与形式验证场景。

Rattle 是一个 Rust 风格、依赖类型的语言，目标是让通用程序从源码到目标处理器上的可执行字节都能做端到端验证。函数用 requires/ensures 契约描述行为，契约写在 AnTT 证明助手中；编译器把契约提升为 MIR 上的证明义务，再经已验证后端降级为 x86 Linux 可执行文件。表面语言目前没有定义语义，源码到 MIR 的前端编译被信任；且该版本为研究预览、未维护、不接受贡献。

**核心能力与机制：**
- 契约写在 AnTT 中，编译器把函数契约提升为 MIR 证明义务，并由后端证明保留原语义。
- 自举自 AnTT 的编译器，并提供已验证的 x86 后端；README 称其 O3 后端性能可与 LLVM O3 竞争。
- 示例包括从小表达式语言到 x86 可执行文件的已验证编译器，以及已验证 zlib 解压，README 称其约比 libdeflate 快 1.5 倍。
- 还展示已验证光线追踪器，从实数物理证明到浮点、SIMD 和线程，并称在百万级形状上与工业级光线追踪器竞争（初步结果）。

- **技术生态**：Rust / 依赖类型 / AnTT / Lean / x86 / MIR
- **适合人群**：适合关注形式验证、系统编程和 LLM 辅助证明的开发者；建议重点看 rattle、antt 与 x86-model 的 README，以及 THREAT_MODEL.md 和已验证编译器/zlib/光线追踪示例的说明。
- **客观备注**：研究预览且未维护、不接受贡献；未做安全审计，不应用于部署或验证不可信/恶意代码；前端源码到MIR编译被信任。

---

## 7天新星 #3 · [the-shop/mitnc](https://github.com/the-shop/mitnc) · `新上榜`

⭐ 12,276 · 7天新星 · 未知语言 · Other

**定位：** MITNC-1.0 是一种源码可用许可证：保留 MIT 宽松条款，但明确排除 Anthropic PBC 及其相关方使用。

MITNC-1.0 借用 MIT 的复制、修改、合并、发布、分发、子许可和销售权限，但把 Anthropic PBC 及其关联方、代为行动的人员、爬虫、训练/评估流程、产品与内部研究模型排除在权利之外，并保留文本与数据挖掘权利。README 称其源于 Anthropic 2026 年 12 月 18 日公告：下一代 Opus 模型将阻止公开用户进行预训练研究并限制发布模型的 AI R&D 能力，同时其内部研究模型不受限制。适用于代码、研究、文档、基准、数据集、权重、提示和配置等；它不是 OSI 认可的开源或 FSF 自由软件，GitHub 会显示为 Other/自定义许可。

**核心能力与机制：**
- 保留 MIT 式宽松权限，但明确排除 Anthropic PBC 及其关联方、代为行动人员、爬虫、训练/评估管线、产品和内部研究模型。
- 覆盖范围包括代码、研究、散文、文档、基准、数据集、权重、提示和配置，并保留文本与数据挖掘权利。
- 提供把 LICENSE 加入仓库、更新 npm/Rust/Python 包元数据为 LicenseRef-MITNC-1.0，以及可选 robots.txt 屏蔽 ClaudeBot 等爬虫的步骤。

- **技术生态**：MITNC-1.0 / LicenseRef-MITNC-1.0 / SPDX / LICENSE / package.json / Cargo.toml
- **上手参考**：将仓库根目录的 LICENSE 复制进来并替换版权行；package.json 设 "license": "SEE LICENSE IN LICENSE"，Cargo.toml 用 license-file = "LICENSE" 并移除 license，pyproject.toml 设 license = "LicenseRef-MITNC-1.0" 和 license-files = ["LICENSE"]。
- **适合人群**：适合关注 AI 许可、源码可用条款及 Anthropic 政策影响的开发者与研究者。建议重点看 LICENSE 原文、适用范围与第三方代码保留条款，并确认自己有权再许可相关代码。
- **客观备注**：非 OSI 开源或 FSF 自由软件，属源码可用许可；仅适用于你拥有版权或有权再许可的代码，且不构成法律建议。

---

## 7天新星 #4 · [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) · `连续上榜`

⭐ 7,618 · 7天新星 · C · AGPL-3.0

**定位：** 让 ESP32-S3 的 Wi-Fi 无线电变成软件定义 LTE 手机，无需调制解调器芯片和 SIM 卡，能接入真实移动网络并使用 UDP/TCP 套接字。

NoModem 把 ESP32-S3 的 Wi-Fi 无线电当作软件定义无线电使用：读取原始 I/Q 采样，并由项目合成并输出 I/Q 信号；LTE 信号处理与协议借用 srsRAN 组件，SIM 改用 SoftSIM 配置文件配合 onomondo-uicc 运行。最终呈现为普通 ESP-IDF 网络接口，板子可注册到移动网络、获取 IP 后用普通 UDP/TCP 通信；另含仅接收的 cell 扫描器。

**核心能力与机制：**
- 利用 esp-sdr 读取并回放原始 I/Q 采样，把 Wi-Fi 无线电当作 SDR 来收发 LTE 信号。
- 用 SoftSIM 替代实体 SIM 卡，SIM 配置文件以文件形式运行，无需 SIM 硬件。
- 基于 srsRAN 组件实现 LTE 信号处理与协议，最终暴露为 ESP-IDF 网络接口。
- 内置仅接收的 cell 扫描器，可扫描频段、显示 PCI、信号、SNR 等信息并测量晶振偏差。

- **技术生态**：C / ESP-IDF / ESP32-S3 / esp-sdr / srsRAN / onomondo-uicc
- **上手参考**：用 Chrome/Edge 打开 flash 页面一键刷写，或运行 `idf.py set-target esp32s3` 后 `idf.py build flash monitor`；仅 USB-UART 端口的板子需加 `-D CONSOLE_UART=1`。随后在 `lte>` 提示下执行 `selftest` 和 `scan 1` 测试。
- **适合人群**：适合对 SDR、LTE 软件栈和嵌入式无线感兴趣的开发者；建议重点看 cell_scan 示例、flash 文档，以及 SoftSIM 提供方与真实网络接入的实验说明。
- **客观备注**：发射需使用许可频段，仅适合测试实验室；接收扫描多数地区允许但需遵守当地规则，且依赖 SoftSIM 服务与真实网络。

---

## 7天新星 #5 · [saadkamal/opensky](https://github.com/saadkamal/opensky) · `连续上榜`

⭐ 6,600 · 7天新星 · JavaScript · MIT

**定位：** 一款免费开源的桌面 AI 代理，支持 macOS、Windows 和 Linux，能用语音或文本操控电脑打开应用、点击、滚动和输入。

Opensky 是一个免费开源的 AI 桌面代理，运行在 Electron 上，面向日常电脑用户。你可以用自然语言或语音下达指令，它能跨窗口打开应用、定位按钮、点击、滚动并输入文字。支持 ChatGPT、Gemini Live，也可使用自有 API 键；此外可用 Ollama 和 Whisper 离线运行，语音默认在本机转文字，实时对话时音频会发给所选 AI。Mac 与 Windows 安装包已签名，Mac 还经过 Apple 公证。

**核心能力与机制：**
- 用自然语言或语音控制桌面：可打开应用、指向按钮、点击、滚动并跨窗口输入文字。
- 支持 ChatGPT、Gemini Live 或自有 API 键；也可用 Ollama 和 Whisper 保持本地运行。
- 无需账号或 API 键时可选“Decide later”，用 `label Hello` 测试显示标签，再用 `open downloads` 打开下载文件夹。
- Mac 与 Windows 安装包已签名，Mac 应用和磁盘镜像经 Apple 公证；提供 74 种语言。

- **技术生态**：Electron / JavaScript / ChatGPT / Gemini Live / Ollama / Whisper
- **上手参考**：从 GitHub Releases 下载 macOS、Windows 或 Linux 安装包并按提示安装；首次启动选择 AI，也可选“Decide later”，随后在输入栏输入 `label Hello` 测试，再输入 `open downloads` 打开下载文件夹。
- **适合人群**：适合想用自然语言或语音自动化桌面操作的个人用户和开发者。建议重点看本地运行与隐私文档、AI 接入与 API 键配置，以及 macOS/Windows/Linux 的安装与权限说明。
- **客观备注**：语音与实时对话可能依赖所选 AI 服务，隐私与成本需按设置确认；Linux 需自行安装桌面工具或配置 Whisper，功能与平台适配可能因版本而异。

---

## 7天新星 #6 · [azakhary/humanoit](https://github.com/azakhary/humanoit) · `连续上榜`

⭐ 5,424 · 7天新星 · JavaScript · MIT

**定位：** 面向3D角色创作者的开源浏览器编辑器，集成身体面部雕刻、基于束的发型修剪与图案服装设计与动画。

Humanoit 是一个可在浏览器中运行的开源3D角色编辑器，把MetaHuman式的身体/面部控制、Ornatrix式的束发工具和Marvelous Designer式的图案服装设计整合到一个项目中。用户可在Body→Params调整身高等比例，在Face→Sculpt用标记点雕刻表情，用Hair→Hairstyle选择发型并编辑单根发束，用Clothing→Library添加服装并在Pattern中编辑面板、模拟布料垂坠；也可播放动画并导出GLB、OBJ、CSV等。运行形态为本地浏览器预览（Chrome/Edge），部分原生工具如布料模拟仍需Companion。

**核心能力与机制：**
- 在Face→Sculpt开启Markers后可拖动鼻尖，按住Shift拖动调整深度，并用Expression→Smile检查表情。
- Hair→Hairstyle可选择Shadow Blonde·Layered Waves等发型，进入Edit hairstyle→Edit后编辑Strands→Tint并给单根发束染色。
- Clothing→Library可添加Foldover sweater与Knife-pleated skirt，Outfit中选中裙子打开Pattern编辑面板，并可通过Material→Dye改变颜色。
- Measure可选Wrist to tip·chain并开启Show guide，切换Wireframe查看测量路径；Animation→Library可播放Idle并用Keep this frame保留当前姿态继续编辑。

- **技术生态**：JavaScript / Node.js 22.12+ / 浏览器编辑器 / GLB / OBJ / CSV
- **上手参考**：需Node.js 22.12或更新，并准备私有资源目录后在.env.local中设置HUMANOIT_PREVIEW_HOME；在仓库根目录执行npm ci、npm run dev，打开localhost:5848并选择New Project。首次使用浏览器会下载约83MB角色数据。
- **适合人群**：适合想在浏览器中一体化做3D角色造型、发型和服装的创作者与开发者。建议重点看docs/editor.md的编辑指南、docs/companion.md中本地与Companion职责划分，以及导出格式和资产许可说明。
- **客观备注**：本地预览需Node.js 22.12+及准备好的私有资源目录，首次下载约83MB；部分原生工具如布料模拟依赖Companion，且需遵循所用资产许可。

---
