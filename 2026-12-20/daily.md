# GitHub 每日趋势总榜 · 2026-12-20

> 数据来源：GitHub 每日趋势 14 + 每周趋势 10 + 7天新星 6（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [google/GNM](https://github.com/google/GNM) · `新上榜`

⭐ 2,949 · 今日 +351 · Python · Apache-2.0

**定位：** Google 开源的 3D 人体参数化模型生态，首发 GNM Head 头部几何模型与 GNM Prediction 单目拟合推理，面向计算机视觉与图形开发者。

GNM 借“人类基因组”之名，目标是构建最精确完整的 3D 参数化人体模型。当前开放部分含 GNM Head：可细粒度、解耦控制身份、表情与头姿态的高保真统计人头模型，并含可控内部解剖（眼球、牙齿、舌头）；GNM Prediction 可把无约束 RGB 图像与单目视频拟合/推理为表达性 3D 头部网格。生态以 Apache 2.0 许可开源，适合商业与非商业使用。

**核心能力与机制：**
- GNM Head 提供身份、表情、头姿态的解耦可控参数，并支持内部解剖部件如眼球、牙齿与舌头。
- 支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端，并提供语义参数采样。
- GNM Prediction 可将无约束 RGB 图像和单目视频转换为表达性 3D GNM Head 网格。
- 使用 Mitsuba 进行 3D 网格与头像渲染，提供 GNMMeshVisualizer、GNMStudioVisualizer、OpenXRAvatarVisualizer 等可视化/示例。

- **技术生态**：Python 3.12+ / NumPy / JAX / PyTorch / TensorFlow / Mitsuba / Dr.Jit / LLVM
- **上手参考**：README 要求 Python 3.12+ 并先建干净虚拟环境（如 mamba create -n gnm python=3.12 并激活）；GNM Prediction 渲染依赖 Mitsuba，通常需 LLVM，Linux 常自动识别，macOS 需 Homebrew LLVM 并设 DRJIT_LIBLLVM_PATH，Windows 需安装 libllvm-c19 并处理 LLVM-C.dll；具体安装命令在 README 安装节。
- **适合人群**：适合做 3D 人头/面部建模、单目拟合、数字人与图形/视觉研究的开发者。建议重点看 GNM Head 模型参数与解耦控制、GNM Prediction 的拟合流程，以及多框架后端与 Mitsuba 渲染/可视化示例。
- **客观备注**：使用 Mitsuba/Dr.Jit 渲染时依赖 LLVM，Linux/macOS/Windows 安装与路径配置较繁琐；README 未说明推理算力与成本细节。

---

## 每日趋势 #2 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 5,312 · 今日 +1,319 · TypeScript · MIT

**定位：** 面向编码代理的电影化启动片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 代码与成片。

Cinetic v3 是一个给编码代理用的 motion design 技能：你提供发布片、功能演示或产品更新的 brief，代理负责写脚本、设计动画、配乐剪辑并检查导出，最终交付成片以及可修改的源码。它支持 Codex CLI 与 Claude Code 插件，也可通过 npx skills 安装 standalone skill；本地渲染可用 Python 3.10+、FFmpeg（libx264/ffprobe）及相关库，默认 1920×1080 60fps。与只生成静态图或一次性视频不同，它把创作决策、时间脚本、字体排版、合成特效、配音/音乐与节奏审查放进代理可执行的工作流。

**核心能力与机制：**
- 代理可根据发布、功能演示、产品更新或讲解的 brief，编写脚本、设计动画、配乐剪辑并检查导出。
- 输出电影与可编辑源码：改颜色、文案或节奏后可重新渲染，而不是只拿一个固定视频。
- 提供 launch direction、timed script rehearsal、lettering/motion、八种合成特效、本地听力房与节奏审查等参考流程。
- 示例含 60 秒 1080p60 展示片，以及可改一个颜色词触发文字跳跃和墨水扩散的 Jump 案例。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex 插件 / Python 3.10+ / FFmpeg (libx264/ffprobe) / numpy / scipy / skia-python / uharfbuzz / opencv-python-headless
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio 安装 standalone skill；或用 codex plugin marketplace add Leonxlnx/cinetic 后 codex plugin add cinetic@cinetic，或在 Claude Code 内依次执行 /plugin marketplace add Leonxlnx/cinetic 与 /plugin install cinetic@cinetic。
- **适合人群**：适合想用代码生成产品发布片、功能演示或解释视频的开发者与设计团队。建议重点看 skills/cinetic-studio/SKILL.md、docs/studio.md 的首次渲染流程，以及 examples/jump 与 examples/launch 的改动和剪辑对照。
- **客观备注**：依赖编码代理与本地渲染工具链（Python/FFmpeg 等），首次设置可能较繁琐；具体成本与平台兼容性需按环境和 README 说明确认。

---

## 每日趋势 #3 · [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) · `新上榜`

⭐ 52,155 · 今日 +91 · Python · MIT

**定位：** 一个可复用的 AI 代理技能库，提供 3,873+ 安装式 SKILL.md，面向 Claude Code、Codex、Cursor 等编码代理，帮它们按任务复用流程。

Agentic Awesome Skills（AAS，旧称 Antigravity Awesome Skills）是一个技能库：每个 SKILL.md 给代理一个可重复执行的任务说明，从审查 PR 到规划数据库迁移。用户可按主题浏览目录、单独安装并固定到版本，也可用 AAS Core 在本地做目录发现、由代理自行选择、栈校验和计划预览；AAS Core 支持 Codex、Claude Code，CLI、MCP 和插件形态均有，当前应用与回滚仍属实验性。

**核心能力与机制：**
- 提供 3,873+ 可安装技能，每个 SKILL.md 定义代理处理具体任务的可重复流程。
- AAS Core 支持本地目录发现、代理自有技能选择、技术栈校验和计划预览。
- 兼容 Codex、Claude Code、Cursor、Gemini CLI、GitHub Copilot、Antigravity、Kiro、OpenCode 等工具。
- 可用 GitHub CLI 单独安装技能并固定到发布版本；仓库含 CATALOG.md 完整索引。

- **技术生态**：Python / SKILL.md / MCP / CLI / GitHub CLI / Codex / Claude Code / Cursor / Gemini CLI
- **上手参考**：README 提到可用 GitHub CLI 单独安装技能并固定到发布版本；也可运行 AAS Core 并按文档接入 Codex 或 Claude Code。具体安装命令未在节选中给出。
- **适合人群**：适合使用上述编码代理、希望复用审查、迁移等任务流程的开发者。建议重点看 AAS Core 预览说明、信任边界、技能目录与安装/回滚文档，并核对第三方技能许可。
- **客观备注**：AAS Core 的应用与恢复仍属实验性；npm 发布已永久禁用，且部分技能为第三方内容，需遵守其许可。

---

## 每日趋势 #4 · [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) · `新上榜`

⭐ 460 · 今日 +21 · JavaScript · Apache-2.0

**定位：** 面向 AI Agent 的知识共享框架：把知识打包成可校验的 Knowledge Image，按 digest 固定并通过 MCP 挂载，记录查询凭证。

Knolo 让一个 Agent 把知识打包成可移植的 Knowledge Image，另一个 Agent 按 digest 固定后在本地挂载使用；查询返回 receipt id 与 state root，凭证留在执行机器上，用于完整性校验。核心是本地优先、确定性检索、无需向量数据库，V6 加入 KAR 最小证据集检索与可验证追踪，宿主模型由调用方负责，Knolo 本身不调用模型也不运行 Agent。

**核心能力与机制：**
- 知识被打包为可移植的 Knowledge Image，并通过 digest 固定版本，便于跨机器共享与校验。
- 查询返回 receipt id 和 state root，凭证文件保存在执行查询的机器上，用于完整性检查。
- V6 的 KAR 能从 V5 Knowledge Image 与 Committed Evidence Graph 中确定性检索最小证据集。
- Knolo Cortex 提供有界证据检索与可验证追踪，宿主模型可自行选择。

- **技术生态**：JavaScript/TypeScript / MCP / Knowledge Image / KAR / Deterministic Retrieval / Apache-2.0
- **上手参考**：README 未给出完整安装命令；可参考仓库中的 KAR、composition 与 agents-sharing-knowledge 指南，并使用 npm 包 @knolo/core、@knolo/cli、@knolo/mcp 等开始。
- **适合人群**：适合需要让多个 AI Agent 共享可检查、可迁移知识的开发者；建议重点看 KAR 检索与证据图文档，以及 receipt 验证与 SATISFIED 语义说明。
- **客观备注**：验证仅证明完整性，不表示答案或主张为真；依赖宿主模型与 MCP 环境，部分组件/打包能力在不同语言实现中不完整。

---

## 每日趋势 #5 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 353,061 · 今日 +1,170 · Shell · MIT

**定位：** 一套面向真实工程师的 Agent 技能包，用于对齐需求、控制流程并提升编码质量，适配多种 AI 编程代理。

这是一组可组合、可裁剪的 Agent 技能，旨在解决 AI 编码代理常见的“理解偏差”和“过度啰嗦”问题。它不像 GSD、BMAD、Spec-Kit 那样整体接管流程，而是以小而可适配的技能形式提供，基于多年工程经验设计，适用于任何模型。安装后可在 Claude Code、Codex、GitHub Copilot、Gemini CLI 等代理中使用，并需运行一次 /setup-matt-pocock-skills 配置问题追踪器、标签和文档存放位置。

**核心能力与机制：**
- /grill-me 与 /grill-with-docs 通过让代理先向开发者提问，减少需求理解偏差
- 技能设计为小、易适配、可组合，可按需修改并融入个人工作流
- 提供 Claude Code、Codex、GitHub Copilot、Gemini CLI 及通用安装方式
- 可通过 skills.sh 或 npx skills 安装，并用 skills-lock.json 记录所用提交

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按代理安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 后再 codex plugin add mattpocock-skills@mattpocock；其他代理可用 npx skills@latest add mattpocock/skills -a，然后在代理中运行 /setup-matt-pocock-skills。
- **适合人群**：适合经常使用 Claude Code、Codex 等编码代理、希望减少需求误解和流程失控的开发者。建议重点看 /grill-me、/grill-with-docs 的使用方式，以及各代理的安装与更新差异。
- **客观备注**：依赖各 AI 编程代理的插件或技能支持，安装与更新方式因代理而异；README 未说明具体成本或性能数据。

---

## 每日趋势 #6 · [commaai/openpilot](https://github.com/commaai/openpilot) · `连续上榜`

⭐ 66,200 · 今日 +382 · Python · MIT

**定位：** 面向汽车的开源机器人操作系统，主要升级325+款车型的驾驶辅助系统，需配合comma four硬件与车辆线束使用。

openpilot由comma开发，定位是机器人操作系统，当前用于升级支持车辆的驾驶辅助系统。用户需一台comma four、对应车辆线束，以及在docs/CARS.md列出的325+款支持车之一；可通过openpilot.comma.ai安装发布版，也可在其他硬件上运行但非即插即用。README提到其遵循ISO26262指南，安全模型相关代码用C编写，并有软件在环测试；仓库还提供开发分支、安装URL与社区贡献入口。

**核心能力与机制：**
- 面向驾驶辅助系统的操作系统，支持325+款已列明车型，需comma four和车辆线束接入。
- 提供release、staging、nightly等预构建分支与安装URL，便于按稳定性选择版本。
- 强调安全与测试：遵循ISO26262指南，安全模型相关代码用C编写，并有软件在环测试。
- 可用于开发与贡献，提供tools、代码文档、社区Discord和赏金/招聘信息。

- **技术生态**：Python / C / Linux / ISO26262 / comma four / 软件在环测试
- **上手参考**：需comma four、车辆线束和支持车辆；在comma four安装器中输入openpilot.comma.ai安装发布版，具体安装与线束步骤见comma.ai/setup。
- **适合人群**：适合关注自动驾驶/驾驶辅助开源系统、硬件与车辆兼容性的开发者或爱好者。建议重点看docs/CARS.md、SAFETY.md、安装与分支说明，并核对自己车型与硬件支持。
- **客观备注**：需特定硬件与车辆线束，且仅限支持车型；README称其他硬件可运行但非即插即用，版本稳定性因分支而异。

---

## 每日趋势 #7 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 11,088 · 今日 +595 · Rust · MIT

**定位：** 面向会议的本地优先 AI 笔记本，免 Bot 加入会议，设备端转录并存入 SQLite，支持 BYOK。

anarlog 是一款开源 AI 笔记本，面向会议记录。它不向通话加入机器人，而是监听设备音频，可在本机转写并把笔记存入本地 SQLite，强调隐私与数据自主。采用 Rust 与 GPUI 构建原生桌面应用，定位为 Granola 的替代方案；macOS 15+ 可用 Homebrew 或 DMG 安装，Linux 与 Windows 仍为 beta。转写能力取决于平台与硬件，Apple Silicon 可用 Soniqo/Apple Speech 实时转写，内置 Whisper 模型可在 Apple Silicon、Windows、Linux 上批量离线转写，Intel Mac 需自建转写服务器或选择提供商。

**核心能力与机制：**
- 无需 Bot 加入会议，直接监听设备音频，避免在通话中占用或暴露第三方参与者。
- 支持设备端转写：Apple Silicon 上可实时使用 Soniqo/Apple Speech，内置 Whisper 模型可在多平台批量转写。
- 笔记与数据保存在本地 SQLite 数据库，配合 BYOK 让用户自行选择或管理模型/提供方。
- Rust + GPUI 原生桌面应用，提供 macOS、Linux、Windows 安装方式；每版附 SHA-256 校验和。

- **技术生态**：Rust / GPUI / SQLite / Whisper / macOS / Windows/Linux
- **上手参考**：macOS 15+ 可执行 `brew install --cask anarlog`，或从 anarlog.so/download 获取 DMG；Linux 与 Windows 提供 beta 安装包/APT 源，具体命令见 README 与文档。
- **适合人群**：适合重视会议隐私、希望不用 Bot 记录并自主控制转写/模型的开发者与职场用户。建议重点看本地转写与 SQLite 数据流、BYOK 配置，以及各平台转写硬件要求与 beta 兼容性。
- **客观备注**：Linux/Windows 仍为 beta，实时转写依赖 Apple Silicon 等支持；Intel Mac 与部分 x86 环境需自建服务器或选提供商，可能涉及外部 API 成本与隐私权衡。

---

## 每日趋势 #8 · [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) · `连续上榜`

⭐ 4,126 · 今日 +304 · Python · Apache-2.0

**定位：** NVIDIA 的开源 PyTorch 物理 AI 框架，面向科学与工程机器学习，提供可复用组件与端到端训练配方，用于构建、训练和部署物理模型。

PhysicsNeMo 是 NVIDIA 推出的开源 PyTorch 框架，面向物理机器学习、科学机器学习（SciML）以及 AI for Science 与工程。它提供可复用的库组件和端到端训练配方，开发者可整体使用架构，也可只取单个层、数值算子或数据变换，接入现有 PyTorch 流程。它支持规则网格、网格、点云、图和嵌套物理字段等科学数据表示，并可通过 ShardTensor 做域并行，把单个高分辨率样本拆到多张 GPU，再配合 DDP 或 FSDP2 扩展训练。典型用法是从配方出发，按自己的数据、几何、物理和部署约束调整，覆盖 CFD、天气、结构、地球物理、医疗、生成与反演物理等场景。

**核心能力与机制：**
- PyTorch 原生且可组合：可用完整架构、单层、数值算子或数据变换，不必替换既有 PyTorch 工作流。
- 面向科学表示：支持规则网格、网格、点云、图及嵌套物理字段，并尽量保留数据结构。
- 训练可扩展：用 ShardTensor 做域并行拆分单个高分辨率样本到多 GPU，并可与 DDP 或 FSDP2 配合。
- 配方丰富：提供 CFD、天气、结构、储层模拟、医疗、生成/逆向物理、主动学习等示例与工作流。

- **技术生态**：Python / PyTorch / CUDA / NVIDIA GPU / ShardTensor / DDP/FSDP2
- **上手参考**：可先执行 pip install "nvidia-physicsnemo[cu13]" 安装；CUDA 12 基础安装、可选功能或源码安装请参考 README 的安装选项。
- **适合人群**：适合做物理 AI、SciML、CFD、天气、仿真加速等方向的研究者与工程开发者；建议重点看安装与配方文档、ShardTensor 分布式训练部分，以及官方示例中与你的物理域相近的基准流程。
- **客观备注**：主要面向 NVIDIA GPU 与 CUDA 环境，安装与功能可能依赖特定 CUDA 版本；部分能力需配合其他 NVIDIA 组件或配方使用。

---

## 每日趋势 #9 · [antirez/ds4](https://github.com/antirez/ds4) · `新上榜`

⭐ 24,860 · 今日 +77 · C · MIT

**定位：** 面向消费级硬件的本地推理引擎，专注 DeepSeek V4 Flash/PRO 等模型，支持 Mac Metal、NVIDIA CUDA 与 ROCm。

DwarfStar 是一个自包含的原生推理引擎，面向个人可拥有的硬件，优先运行 DeepSeek V4 Flash（含实验性视觉模型）、V4.1 Flash、Mistral 5、GLM 5.x 及 Qwen3.8 Flash Next 等开放权重模型。它不是通用 GGUF 运行器，只能使用项目自行提供的 GGUF 文件；集成测试覆盖模型加载、提示渲染、工具调用、KV 状态、HTTP 服务器与编程代理。主要目标是 Mac 的 Metal，后续支持 CUDA（DGX Spark、Ada Lovelace 多卡等）与 ROCm（Strix Halo），并可借助 SSD 流式、张量并行或流水线并行扩展内存。

**核心能力与机制：**
- 专注少数模型的原生推理路径，针对 DeepSeek V4 Flash/PRO、GLM 5.x、Mistral 5、Qwen3.8 Flash Next 等优化，并支持视觉与文本推理。
- 支持 Mac Metal、NVIDIA CUDA 与 ROCm；CUDA 可用 Ada Lovelace（如 L40S）及多卡，README 称八卡 L40S 聚合生成约 126 t/s、16 会话。
- 支持 SSD 流式运行大模型，两台 128GB Mac 经 RDMA 做 4-bit DeepSeek Flash/GLM 5.3 Flash 张量并行，也可用流水线并行拼接多台机器。
- 仓库含 GGUF、imatrix、质量与速度工具与数据，并对模型加载、提示渲染、工具调用、KV 状态、HTTP 服务器和编程代理做集成测试。

- **技术生态**：C / Metal / CUDA / ROCm / GGUF / llama.cpp/GGML
- **上手参考**：README 节选未给出具体安装或运行命令；可克隆 https://github.com/antirez/ds4 后查看仓库文档与自带 GGUF/工具说明。
- **适合人群**：适合有 Mac 64/96GB 以上内存、DGX Spark、Strix Halo或多卡 NVIDIA 硬件的本地大模型用户；建议重点看模型支持与硬件要求、GGUF 生成/量化工具，以及 HTTP 服务器与编程代理的集成测试。
- **客观备注**：仅支持项目自有 GGUF 而非通用 GGUF 运行；模型支持机会主义，可能随更好模型替换；依赖 llama.cpp/GGML，且 README 披露代码由 AI 编码代理强力辅助开发。

---

## 每日趋势 #10 · [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) · `新上榜`

⭐ 15,746 · 今日 +299 · Python · MIT

**定位：** 一个 MCP 服务器，让 Claude、GPT、Copilot 等 AI 代理自主调用 150+ 安全工具，用于渗透测试、漏洞发现和漏洞赏金自动化。

HexStrike AI 是一个基于 MCP 的网络安全自动化平台，核心是让 AI 代理通过 MCP 协议连接到 HexStrike MCP Server，由服务端的智能决策引擎分析目标、选择工具并优化参数，再由 12+ 自主代理（如 BugBounty、CTF 求解、CVE 情报、漏洞生成）执行攻击链。工具库覆盖网络、Web 应用、云、二进制、CTF 和 OSINT 等方向，配合实时仪表盘、进度可视化和漏洞卡片输出。运行形态主要是 MCP 服务器，接入 Claude Desktop、VS Code Copilot、Cursor、Roo Code 等 MCP 兼容客户端；README 还提到浏览器代理等扩展，但安装说明未完整给出。

**核心能力与机制：**
- 通过 FastMCP/MCP 协议连接 Claude、GPT、Copilot 等 AI 代理，由服务端统一调度安全工具。
- 内置 150+ 安全工具，按网络、Web 应用、云、二进制、CTF、OSINT 分类，覆盖信息收集到漏洞利用的常见流程。
- 提供 12+ 自主 AI 代理，包括 BugBounty、CTF Solver、CVE Intelligence、Exploit Generator 等定向任务。
- 含智能决策、参数优化、攻击链发现、智能缓存、资源优化和错误恢复，以及实时仪表盘与漏洞卡片。

- **技术生态**：Python / MCP / FastMCP / AI Agents / Cybersecurity Tools / Docker/容器化生态（README 未明确，仅列工具） / Claude/GPT/Copilot 等 MCP 客户端
- **上手参考**：克隆仓库，创建 Python 虚拟环境，激活后执行 pip3 install -r requirements.txt，再按 README 配置并接入 Claude Desktop、VS Code Copilot、Cursor、Roo Code等 MCP 兼容客户端；具体工具安装与客户端集成步骤以 README/视频为准。
- **适合人群**：适合关注 AI 安全自动化、渗透测试辅助和漏洞赏金效率的开发者与安全研究人员；进仓库可重点看 MCP 服务器架构、12+ 代理的任务分工、工具清单及与 AI 客户端的集成配置，并注意合法授权与工具依赖。
- **客观备注**：依赖多种外部安全工具与 AI 服务/客户端，部署和工具安装复杂；自动化渗透测试可能造成高成本或误用，须仅在授权目标上使用。

---

## 每日趋势 #11 · [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack) · `新上榜`

⭐ 14,956 · 今日 +128 · Swift · AGPL-3.0

**定位：** 用 Mac 和 BBC micro:bit 等设备自制可被 iPhone 通过 Find My 网络定位的追踪标签，附在钥匙串、背包等物体上。

OpenHaystack 是一个基于逆向工程与安全分析的框架，让个人 Bluetooth 设备能被 Apple Find My（离线查找）网络发现：标签广播信标，附近 iPhone 探测后把加密位置报告上传到 Apple 服务器，Mac 端应用显示最后已知位置。项目包含 macOS 应用和可烧录 firmware，适合在无蜂窝覆盖处追踪物体；但 README 说明其为实验性、代码未完全测试，固件使用固定公钥，可能被附近设备追踪，且不隶属 Apple。

**核心能力与机制：**
- 利用 Apple Find My 离线查找网络，附近 iPhone 发现标签后上传加密位置报告，无需标签自身蜂窝网络。
- 提供 macOS 应用显示个人 Bluetooth 设备的最后报告位置，并提供可广播信标的 firmware 图像。
- 可把标签附在钥匙串、背包等物体上，也可集成到其他支持 Bluetooth 的设备，如笔记本。
- 基于 Bluetooth 广告、公钥密码学和中心加密位置报告数据库的设计，源自对 Find My 网络的分析。

- **技术生态**：Swift / macOS / Bluetooth / BBC micro:bit / Apple Find My / 离线查找 / AGPL-3.0
- **上手参考**：README 要求 macOS 11（Big Sur）；可从 GitHub 下载预编译二进制或用 Xcode 从源码构建。应用会提示安装 Mail 插件，需临时禁用 Gatekeeper 并在 Apple Mail 偏好中启用 OpenHaystackMail.mailbundle；具体步骤以 README 及截断内容为准。
- **适合人群**：适合关注自定义追踪标签、Apple Find My 机制与安全/隐私分析的开发者与安全研究者。建议重点看 macOS 应用与 Mail 插件源码、firmware 广播实现，以及 README 中的安全分析与限制说明。
- **客观备注**：实验性软件，代码未完全测试；固件用固定公钥，可能被附近设备追踪；依赖 Apple 私有 API 与 Mail 插件，安装需临时禁用 Gatekeeper，且与 Apple 无关。

---

## 每日趋势 #12 · [immich-app/immich](https://github.com/immich-app/immich) · `新上榜`

⭐ 122,319 · 今日 +165 · TypeScript · AGPL-3.0

**定位：** 自托管照片视频管理服务，替代 Google Photos，支持多用户、相册、面部识别与搜索，提供 Web 与移动端客户端。

Immich 是一款高性能自托管照片和视频管理方案，面向希望本地存储并管理个人或家庭媒体的用户。核心流程是通过 Web 后端上传、整理和浏览照片视频，移动端可自动备份并选择备份相册，服务端负责存储、索引与多用户权限。README 列出面部识别与聚类、按元数据/对象/面部/CLIP 搜索、专辑与共享、地图、LivePhoto、离线支持等能力，运行形态以自托管服务加 Web/移动端客户端为主。

**核心能力与机制：**
- 移动端支持自动备份、选择性备份相册、后台备份并防止重复资产。
- Web 与移动端均支持上传、查看、专辑、共享、收藏、归档、文件夹视图与虚拟滚动。
- 搜索覆盖元数据、对象、面部和 CLIP，并提供面部识别、聚类与全局地图。
- 支持原始格式、LivePhoto/MotionPhoto、360 度图片展示及用户自定义存储结构。

- **技术生态**：TypeScript / Node.js / NestJS / Flutter / Web 应用 / 移动端 App
- **上手参考**：README 未给出具体安装命令；请参考官方文档 https://docs.immich.app/ 中的安装与要求页面部署，并可访问 https://demo.immich.app 体验（账号 demo@immich.app / demo）。
- **适合人群**：适合需要自托管照片备份和多人共享的个人或家庭用户；建议重点看安装要求、备份与存储结构文档，以及移动端自动备份、面部识别/搜索等功能的实际表现。
- **客观备注**：需自行基础设施与备份，README 强调遵循 3-2-1 备份策略；功能依赖服务端部署，移动端与 Web 能力存在差异。

---

## 每日趋势 #13 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 7,093 · 今日 +464 · Python · Apache-2.0

**定位：** 面向 Gemini API 与 SDK 的技能库，通过可安装的上下文提示，帮 AI 助手生成更符合最新 API 实践的代码。

该仓库提供一组可安装的 Gemini 开发技能，用于补充 LLM 训练知识过期的问题，让代理在调用 Gemini API 时掌握当前模型、SDK 和最佳实践。技能覆盖 API 开发、CLI 调用、嵌入与 RAG、实时音视频流、视频生成及 3D 世界模拟等场景，主要面向使用 Gemini API 构建应用的开发者。安装后可在 AI 编程助手或包管理器中加载，属于提示/上下文层资源，而非独立运行服务。

**核心能力与机制：**
- gemini-api-dev 技能覆盖 Interactions API、Decisions API、函数调用、结构化输出、图像/音乐/语音等能力，并支持 Python 与 TypeScript SDK。
- gemini-api-cli 技能指导从 shell 调用 Gemini API，支持文本与媒体生成、文件/YouTube 分析、转录、Deep Research、沙箱及 --jq/--body 脚本。
- gemini-embeddings-rag 技能聚焦 Gemini 嵌入与 File Search，覆盖检索设计、向量库、元数据过滤与引用；gemini-live-api-dev 覆盖实时双向音视频、WebRTC/WebSocket、语音活动检测与重连。
- README 称评估中加入该技能后，代理生成符合最佳实践的正确 API 代码比例提升至 Gemini 3 Flash 87%、Gemini 3.1 Pro 96%。

- **技术生态**：Python / TypeScript / Gemini API / Gemini SDK / RAG / File Search / WebRTC / WebSocket
- **上手参考**：可通过 Vercel skills CLI 安装：npx skills add google-gemini/gemini-skills --list 浏览，或加 --skill gemini-api-dev 指定技能；README 还提及 Context7 skills CLI。
- **适合人群**：适合正在用 Gemini API/SDK 开发应用或让 AI 助手写相关代码的开发者；建议重点看各 skill 目录的具体覆盖范围、版本与模型映射，以及 README 链接的评估博客和对比材料。
- **客观备注**：技能主要依赖 Gemini API 及相关服务/模型，具体可用性与成本可能随模型和调用方式变化；部分技能已迁移至其他仓库，需注意版本与链接。

---

## 每日趋势 #14 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `新上榜`

⭐ 40,705 · 今日 +78 · Python · MIT

**定位：** 一个用一行命令赋能 Agent 的个人交易 Agent，面向量化与算法交易用户，提供回测、模拟交易与多 Agent 研究能力。

Vibe-Trading 是一个面向个人与研究者的交易 Agent 系统，主打“一命令”让 Agent 获得完整交易能力：可做因子研究、回测、模拟账户（Paper）与经纪商连接，并通过 Web/CLI 交互。README 提到研究与交易引擎重构、Alpha Zoo 与 Backtest V2、组合权重告警与滑点测试、任务通知与报告导出等能力，强调在模拟环境中验证策略再进入 Paper 账户。运行形态含 CLI 与 Web UI，并提供 API/MCP 接口；具体部署与数据/经纪商依赖以文档为准。

**核心能力与机制：**
- 支持用自然语言/研究流程做因子选股与回测：Alpha Zoo 可选两个因子、每周对六只美国股票排名持仓前两只，并用收盘信号驱动下一开盘订单。
- 回测与成交模拟：可限制订单占过去20个交易日平均成交量的5%，并比较目标持仓与模拟成交、费用与滑点，含样本外返回检查。
- 模拟与实盘连接：提供 Paper 账户与 IBKR 等经纪商连接，支持成交明细/修正核对、组合权重告警（如AAPL权重从10%涨到13%）及账户间比较。
- 任务与报告：后台运行回测/数据请求，支持 Telegram/Discord/邮件通知，按标的与日期筛选并导出回测 CSV 或 Agent PDF。

- **技术生态**：Python / LLM / AI Agent / 多 Agent / 回测 / MCP
- **上手参考**：README 显示可通过 pip 安装：pip install -U vibe-trading-ai==0.1.21；并使用 vibe-trading 相关 CLI/命令（如 connector list）与 Web/服务器模式启动，具体配置以文档为准。
- **适合人群**：适合想用 Agent 辅助量化研究、回测与模拟交易的开发者/研究者；建议重点看 Research Lab 的训练-选择-冻结-测试流程、Paper 账户与经纪商连接文档，以及回测/滑点/费用对比示例。
- **客观备注**：依赖 LLM 与数据/经纪商服务，回测与模拟结果受数据、费用、滑点与执行假设影响；实盘需自行验证风险与合规。

---

## 每周趋势 #1 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 20,574 · 本周 +9,188 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 CLI 代理，基于 Docker Compose 运行，能自动化执行攻击任务并生成报告。

Decepticon 是一个自主红队代理，面向安全研究人员和渗透测试团队，用于自动化执行攻击性测试任务。当前可安装的 OSS 版本是 Python CLI 加 Docker Compose 栈：启动后会拉起 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱等本地核心服务，专项工具如 BloodHound CE、Sliver C2、REA/Ghidra 按需启动。用户通过终端交互，选择模型、进入 Plan 模式或切换 Red/Blue 模式，代理可自主推进任务；Rust 运行时只是源码预览，桌面和移动端尚未发布。

**核心能力与机制：**
- 基于 LangGraph 的自主代理编排，配合 LiteLLM 做模型调用，可在终端 CLI 中驱动渗透测试流程。
- Docker Compose 一键启动本地核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、沙箱），专项工具按需启动。
- 交互式 CLI 提供 /plan、/mode red、/mode blue、/sessions、/resume 等命令，支持规划、模式切换和会话续接。

- **技术生态**：Python / LangGraph / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：安装 Docker 与 Docker Compose v2；macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，然后运行 decepticon onboard 交互配置提供商、API Key 和模型配置，最后运行 decepticon 启动核心栈并进入终端 CLI。Windows 可用 install.ps1 并执行 decepticon onboard、decepticon。
- **适合人群**：适合关注 AI 驱动渗透测试、红队自动化和自主代理的安全研究人员与开发者。建议重点看 docs/getting-started.md 与 docs/setup-guide.md，以及 README 提到的 v3.0.0 parity gate，理解 Python LangGraph 默认栈与 Rust/Quantum Agent 迁移进度。
- **客观备注**：当前 OSS 仅为终端 CLI 与 Docker Compose 栈，桌面/移动端未发布；依赖商业 API 密钥，且自主攻击流程需合法授权与目标范围控制。

---

## 每周趋势 #2 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 20,426 · 本周 +11,441 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅与离线下载。

HentaiPark 是一个成人内容聚合客户端，连接多个第三方站点，按二次元、三次元和媒体类型筛选并跨站搜索，也能粘贴链接或番号直达作品。应用内支持漫画滚动/翻页/双页阅读、视频选集与倍速续播、小说书签标注与朗读，并可收藏分组、订阅作者频道关键词、查看榜单和做图片反搜。内容来自第三方站点，应用不托管原站内容；目前仅 Android 手机版推荐日常使用，其他端多为原型或自建部署。

**核心能力与机制：**
- 跨站检索：按二次元、三次元和媒体类型筛选，多站搜索；粘贴链接或番号直达作品。
- 阅读与观看：漫画滚动、翻页与双页阅读；视频选集、倍速和续播；小说书签、标注与朗读。
- 收藏追更与离线：分组收藏、保留阅读进度、订阅作者/频道/关键词；下载漫画、视频、音声、小说、帖子附件及游戏资源，导入导出 CBZ 并导出完成图集 PDF。
- 榜单与反搜：浏览本子、里番与 JAV 榜单；图片反搜可查找作品线索，但图片会发送至所选服务。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载 Android 7.0+ APK（多数设备选 arm64-v8a）并安装；或按 README 自行构建 Web/原生预览版。安装后在「发现」分类浏览或搜索，打开作品阅读/播放，收藏或下载；需登录/代理的站点可在「我的 → 站点」与「我的 → 网络」设置。
- **适合人群**：适合需要在一个客户端聚合多个成人站点、统一搜索/收藏/离线的成年用户，且主要使用 Android 手机。进仓库可重点看 docs/PLATFORMS.md、docs/SITES.md 与站点/插件安全说明，并核对各站点阅读、播放、订阅与下载能力差异。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异，需遵守当地法律与站点规则；部分站点需登录/代理，AI 功能可能产生费用，图片反搜会发送图片，备份与凭据需妥善保护。

---

## 每周趋势 #3 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 12,275 · 本周 +3,634 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集合，提供 Figma、Notion、移动端与 Web 构建等可安装插件模板，帮助开发者快速搭建自定义插件。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需带 .codex-plugin/plugin.json 清单，可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场位于 .agents/plugins/marketplace.json 并指向 plugins/ 目录，API 密钥登录用户另有 .agents/plugins/api_marketplace.json。示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 开发、Web 部署与支付、Expo/React Native 等，展示插件如何通过技能与 MCP 等能力扩展 Codex。

**核心能力与机制：**
- plugins/figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则，面向设计与代码协作。
- plugins/notion 示例覆盖规划、研究、会议与知识捕获，适合知识管理与文档工作流。
- plugins/build-ios-apps 与 build-macos-apps 提供 SwiftUI/AppKit 实现、重构、性能调试、构建运行调试与打包指导。
- plugins/build-web-apps 覆盖部署、UI、支付与数据库流程；plugins/expo 覆盖 Expo/React Native、SDK 升级、EAS 与 Codex Run 动作。

- **技术生态**：JavaScript / Codex / MCP / Skills / SwiftUI / Expo
- **适合人群**：适合使用 Codex 并希望了解插件结构、市场配置与技能/MCP 集成的开发者。建议重点看 plugins/ 下各示例的 plugin.json、skills 与 MCP 配置，并对比 Figma、Notion、构建类插件的能力边界。
- **客观备注**：仓库为示例与精选集合，未标注许可证；实际使用需关注各插件依赖的 MCP/服务与 API 凭证，并自行验证安全与合规。

---

## 每周趋势 #4 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 42,909 · 本周 +5,515 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出放进沙箱和 SQLite FTS5 索引，按需检索，减少上下文占用。

它在编码 Agent 读取文件、运行命令或抓取页面时，把完整输出交给本地沙箱处理，全文索引存到 ~/.context-mode 的 context.db（每项目一个），Agent 只拿到自己需要的片段；Code Mode 让 Agent 写短脚本，脚本打印内容才进入上下文。支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent，安装后可离线使用，零遥测，数据不出机器。另有独立的付费 Gateway 服务做会话检索与跨会话记忆。

**核心能力与机制：**
- 工具输出先在本地沙箱执行，全文存入 SQLite FTS5 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，只有脚本打印内容进入上下文，进一步压缩输入。
- 在 36 条 10KB 以上原始输出的测试行中，中等回复比原始输出小 99.4%。
- 免费本地运行，零遥测，安装后可离线使用；数据与索引保存在 ~/.context-mode。

- **技术生态**：JavaScript/Node.js / SQLite FTS5 / 本地沙箱 / Claude Code / Codex CLI / MCP
- **上手参考**：按 Agent 选择安装命令（如 Claude Code、Codex、Gemini CLI 等），需 Node 24.15.0 或更高；Windows 需 Git for Windows 提供 Git Bash。具体命令见 README 各 Agent 安装区块或 docs/install/README.md。
- **适合人群**：适合使用 Claude Code、Codex 等编码 Agent、常处理大日志或网页内容的开发者。建议重点看 How it works 的沙箱与 FTS5 检索流程、Code Mode 说明，以及各 Agent 安装与卸载文档，并自行跑基准测试验证收益。
- **客观备注**：依赖 Node 24.15+ 及部分 Agent 的钩子/插件机制；Windows 需 Git Bash；源码可用许可而非 OSI 开源；独立 Gateway 需账号订阅。

---

## 每周趋势 #5 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 74,098 · 本周 +4,166 · HTML · MIT

**定位：** 面向 Claude Code 用户的实践手册，收集 Agents、Commands、Skills 等配置与工作流，帮开发者从 vibe coding 过渡到 agentic engineering。

这是一个聚焦 Claude Code 使用实践的知识仓库，主要用 HTML 页面呈现，核心内容是把 Anthropic 相关功能整理成可操作的最佳实践：Subagents、Commands、Skills、Workflows、Hooks、MCP、Plugins、Settings、Memory、Checkpointing、Sessions、上下文管理与 CLI 启动参数等，分别给出文件位置和官方文档链接。README 还列出 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode、Advisor 等热门功能。适合想系统配置 Claude Code、组织代理工作流的开发者；仓库本身更像资料与示例集合，不是运行时服务。

**核心能力与机制：**
- 按 Subagents、Commands、Skills、Hooks、MCP、Plugins 等功能分类，标明配置文件位置与官方文档入口。
- 提供 Workflows 示例，如 weather-orchestrator.md，用于组织多步骤代理工作流。
- 覆盖 Memory 机制，涉及 CLAUDE.md、AGENTS.md、.claude/rules/ 与自动内存等存放位置。
- 收录热门功能与用法，包括 Ultrareview、Eval Builder、Devcontainers、Channels、Auto Mode、Fast Mode 等。

- **技术生态**：HTML / Claude Code / Agents / Skills / MCP / Markdown
- **上手参考**：克隆或访问仓库，阅读 README 的 How to Use 部分，按功能目录查看 .claude/agents、commands、skills、hooks 等示例与官方文档，再按需配置。
- **适合人群**：适合正在用 Claude Code 做代理编码、想系统化配置与工作流的开发者。建议重点看 How to Use、功能分类表、Reports 深入文档，并对照官方文档验证示例。
- **客观备注**：内容依赖 Claude Code 版本与官方功能变化，示例配置可能需适配；主要为文档与示例，非可直接运行的产品。

---

## 每周趋势 #6 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `连续上榜`

⭐ 27,650 · 本周 +11,610 · Rust · AGPL-3.0

**定位：** 基于 Rust 与 GPUI 的 Windows 任务管理器替代品，面向普通用户与管理员，提供更快启动、丰富进程与硬件信息及历史追踪。

Argus 是一个现代 Windows 任务管理器，用 Rust 直接调用 Windows 原生接口，并基于 GPUI Kit 构建原生界面，图表随屏幕刷新率连续流动。它提供进程树与列表、搜索排序、批量结束或调整优先级与 CPU 核心、进程检查与资源泄漏提示；性能页含每核心 CPU、频率、温度与功耗、网络、内存、磁盘 SMART 与显卡信息，并可回看历史中最忙进程。另有文件占用、端口连接、服务与启动项、托盘与桌面/任务栏监控，可替换系统任务管理器并响应 Ctrl+Shift+Esc，支持 Mica 主题与 14 种语言。

**核心能力与机制：**
- 页面切换与排序在空闲电脑上测量为 28–52 ms，系统任务管理器为 127–871 ms；冷启动 739 ms 对 2970 ms；繁忙时系统排序需约 2.5 秒，Argus 仍在 100 ms 以内。
- 默认保留 30 天历史，可回看任一时刻最忙进程；性能页显示 CPU 每核心、频率、温度与功耗、网络、内存、磁盘 SMART 与显卡详情。
- 支持按应用、进程树或列表查看，搜索排序，多选批量结束，调整优先级与 CPU 核心，检查句柄、模块、线程并标出疑似资源泄漏；可拖入文件或文件夹列出占用进程，按端口查找连接并断开。
- 可替换系统任务管理器并响应 Ctrl+Shift+Esc，运行新任务时可选五种运行身份，重新启动资源管理器；托盘与桌面/任务栏监控常驻显示读数，Ctrl+Alt+Esc 显示或隐藏窗口。

- **技术生态**：Rust / GPUI Kit / Windows 原生接口 / DirectX 11 / x64 / ARM64 / MCP
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装与更新文档安装；系统要求 Windows 10 22H2（19045）及以上（含 Windows 11），支持 x64 与 ARM64，需 DirectX 11 图形设备与驱动。
- **适合人群**：适合希望替换 Windows 任务管理器、关注启动与切换速度、进程排查及硬件读数的用户。进仓库可重点看 docs/start/comparison.md 的测量条件、docs/architecture/README.md 的分层数据流，以及 docs/guide/hardware-data.md 的硬件支持与限制。
- **客观备注**：仅面向 Windows 10 22H2 及以上与 x64/ARM64，需 DirectX 11；CPU 温度需开启内核传感器，部分硬件传感器覆盖有限；正式发布文件目前未使用 Windows Authenticode 签名，且依赖 Windows 平台与特定图形环境。

---

## 每周趋势 #7 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 26,088 · 本周 +2,531 · Python · Apache-2.0

**定位：** 让 AI 助手进入 Slack、Discord、Telegram、微信等聊天平台，通过工作流、Agent、知识库和插件处理社区、团队与客服任务。

LangBot 是一个可自托管的开源 AI 机器人框架，把大模型能力接入常见聊天软件。你可以选择聊天平台、接入模型或已有 Dify/n8n/Langflow 流程，再用可视画布搭建工作流或 Agent；知识库可让机器人依据产品文档、FAQ 回答问题。它支持 Discord、Telegram、Slack、飞书、钉钉、企业微信、QQ、WhatsApp 等平台，部署方式包括云端、桌面版、一键脚本、Docker Compose 或 Kubernetes。

**核心能力与机制：**
- 可在 Discord、Telegram、Slack、飞书、钉钉、企业微信、QQ、微信等聊天平台中运行，覆盖社区、团队协作与客服场景。
- 支持工作流、Agent、知识库和插件，可用可视画布搭建流程，并连接 Dify、n8n、Langflow 等现有系统。
- 提供云端、桌面版、一键安装、Docker Compose、Kubernetes 等部署方式；云端免费额度含 LangBot Models，桌面版无需自装 Python 或 Docker。
- 可处理定时提醒、活动报名、告警转发等例行任务，也可让机器人依据社区文档、新成员引导和内部文档回答问题。

- **技术生态**：Python / Docker / LLM/Agent / Workflow / Knowledge Base / Plugin
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器。也可下载 macOS/Windows 桌面版（beta）；或在 macOS/Linux 运行 curl -fsSL https://langbot.app/install.sh | bash，Windows 用 PowerShell 的 irm ... | iex，完成后打开 http://localhost:5300。
- **适合人群**：适合希望把 AI 放进聊天群、客服或团队协作的开发者和运维者。建议重点看平台适配、工作流/Agent 编排、知识库与插件文档，并自行测试不同模型和部署方式的成本与稳定性。
- **客观备注**：桌面版仅在计算机开启时运行，需 24/7 服务应用云端或服务器部署；自托管与模型调用可能产生成本，具体能力取决于所选平台、模型和插件。

---

## 每周趋势 #8 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 22,944 · 本周 +4,755 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、内存和 SSD，让普通 Mac 与电脑也能运行大模型。

Magnitude 是一个开源本地推理引擎，面向希望在已有硬件上运行开放模型的开发者与个人用户。它把稀疏 MoE 模型拆成多个专家分层：GPU 存共享层和常用专家，系统内存存下一层，NVMe SSD 存其余部分，并预测预取下一 token 需要的专家，避免显存不足导致无法运行。它还会按实际芯片自动编译优化内核、为模型匹配推测解码草稿，并配置 KV 内存与前缀缓存以支持并发 Agent。提供桌面应用、无头 CLI 与 Docker，能一键接入 Pi、OpenCode、Codex、Claude Code 等 Agent。

**核心能力与机制：**
- 把模型分层存放于 GPU 显存、系统 RAM 与 NVMe SSD，并预测预取即将激活的专家，支持内存小于模型大小的运行。
- 在下载模型时自动针对具体硬件编译和调优内核，并为每个模型匹配最适合的推测解码草稿。
- 通过 KV 内存灵活调配与共享前缀缓存，面向并发 Agent 场景优化；桌面端、CLI 与 Docker 均可用。
- 支持 Hugging Face 的 GGUF 模型（含微调与他人量化版本），并可一键连接 Pi、OpenCode、Hermes、Codex、Claude Code、Cline 等 Agent。

- **技术生态**：Rust / GGUF / Hugging Face / Apple Silicon / NVIDIA / AMD / Intel GPU / CPU / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；也可仅装 CLI：macOS/Linux 执行 curl -fsSL https://magnitude.dev/install.sh | sh，Windows PowerShell 执行 irm https://magnitude.dev/install.ps1 | iex。
- **适合人群**：适合希望在普通 Mac/PC 本地运行开放模型、并接入现有 Agent 的开发者。进仓库可重点看模型分层与专家预取的实现、自动内核调优流程，以及不同硬件与并发 Agent 的基准测试。
- **客观备注**：依赖本地 GPU/内存/SSD 性能，VRAM 至少需容纳模型激活专家；磁盘与内存不足时速度会下降，且需按平台与模型支持情况使用。

---

## 每周趋势 #9 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 274,590 · 本周 +3,944 · Python · Other

**定位：** Nous Research 推出的自我进化 AI 代理，能从经验创建并改进技能，跨会话记忆与用户建模，适合终端与多平台使用。

Hermes Agent 是 Nous Research 开发的自我改进 AI 代理，核心是闭环学习：完成复杂任务后自主创建技能，技能在使用中自我优化，并用 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，同时通过 Honcho 进行对话式用户建模。它提供完整终端 TUI，也可经 Telegram、Discord、Slack、WhatsApp、Signal 等平台接入，由单一网关进程协调；内置 cron 调度、自隔离子代理委派与并行工作流，以及本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等六种终端后端，可运行在 VPS、GPU 集群或服务器端。

**核心能力与机制：**
- 内置学习循环：从经验创建技能、使用中改进技能，并主动持久化知识。
- FTS5 会话搜索配合 LLM 摘要，支持跨会话检索与回忆。
- 单一网关接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音备忘录转写与跨平台会话延续。
- 内置 cron 调度，可用自然语言创建每日报告、夜间备份和周度审计等无人值守任务。

- **技术生态**：Python / Terminal TUI / FTS5 / LLM 工具调用 / Docker/SSH/Modal/Daytona/Vercel Sandbox / Telegram/Discord/Slack/WhatsApp/Signal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermes-agent.nousresearch.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天。
- **适合人群**：适合希望用 AI 代理处理长期任务、定时自动化并跨聊天平台使用的开发者与运维者；建议重点看学习循环与技能机制、网关/平台接入、终端后端及调度文档，并对比不同模型与运行环境的成本和效果。
- **客观备注**：依赖外部模型或 API 服务，费用与可用性受提供商影响；多平台与沙箱后端配置复杂，README 未说明全部功能的成熟度与许可细节。

---

## 每周趋势 #10 · [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) · `连续上榜`

⭐ 50,304 · 本周 +1,443 · Python · MIT

**定位：** 面向金融K线（OHLCV）的开源基础模型，用分层离散标记加自回归Transformer预测市场走势，适合量化研究与回测。

Kronos 是一个面向金融K线序列的 decoder-only 基础模型家族，针对金融数据高噪声特点做了专门设计。其两阶段框架：先用专用 tokenizer 把多维 OHLCV 连续数据量化为分层离散标记，再用大规模自回归 Transformer 在这些标记上预训练，从而统一服务多种量化任务。模型可从 Hugging Face 获取，提供 mini、small、base、large 等不同容量版本，配合 KronosPredictor 完成预处理、归一化、预测与反归一化，形态偏 Python 库/脚本调用，另有 BTC/USDT 24 小时预测的在线演示。

**核心能力与机制：**
- 首个开源金融K线基础模型，训练数据覆盖 45+ 全球交易所，面向 OHLCV 序列。
- 两阶段框架：tokenizer 将连续多维K线数据量化为分层离散标记，Transformer 再自回归建模。
- 提供 Kronos-mini 4.1M、small 24.7M、base 102.3M、large 499.2M 等不同参数量版本。
- KronosPredictor 封装数据预处理、归一化、预测与反归一化，配合 pandas DataFrame 传入 open/high/low/close 等字段。

- **技术生态**：Python / PyTorch / Hugging Face Hub / pandas / Transformer / 离散标记/Tokenizer
- **上手参考**：安装 Python 3.10+ 并执行 pip install -r requirements.txt；随后用 KronosTokenizer.from_pretrained 与 Kronos.from_pretrained 加载模型和 tokenizer，实例化 KronosPredictor，再传入含历史K线的 pandas DataFrame 调用 predict 预测。
- **适合人群**：适合关注金融时间序列、量化建模与基础模型的开发者和研究者；建议重点看 README 的 Forecasting 示例、模型与 tokenizer 的 Hugging Face 版本差异，以及论文/微调脚本，理解其在真实交易场景中的表现与边界。
- **客观备注**：README 未给出预测准确性或交易收益实测，金融数据高噪声且模型主要用于研究/预测，不能直接视为收益保证；大模型推理与数据准备可能有计算成本。

---

## 7天新星 #1 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `连续上榜`

⭐ 33,813 · 7天新星 · Python · MIT

**定位：** 一款免费开源的语音+屏幕桌面代理，支持 macOS、Windows、Linux，可接任意 LLM 模型，边说边操作。

Freefall 是一款语音与屏幕协同的桌面 AI Agent：实时流式传输屏幕与语音，边说边开始操作，并把快速判断交给快速决策模型，复杂规划交给大模型。它可接 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地模型，macOS 版成熟，Windows/Linux 处预览阶段；macOS 需 14+ 且 Apple silicon，Intel Mac 不支持。

**核心能力与机制：**
- 边说边行动：屏幕与语音流式传输，说话过程中即可开始操作，无需等完整句子结束。
- 模型开放：支持 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地机器上的模型，用户自选并粘贴 API Key。
- 安全与可控：安装前校验 SHA-256；Keychain 保存密钥；dry run 只规划并显示拟操作位置，不实际点击；Demo 模式无需密钥与网络。
- 权限与自检：macOS 需屏幕与系统音频录制、辅助功能、麦克风权限；readiness.json 与 make doctor 检查缺失权限与模型密钥等状态。

- **技术生态**：Python / macOS / Windows / Linux / OpenAI / Anthropic / Google Gemini / OpenRouter
- **上手参考**：macOS 可执行 curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh（会校验 SHA-256 且无 sudo）；或 git clone 后 make app 并打开 app/build/Freefall.app。首次打开需授权屏幕录制、辅助功能、麦克风，可先用 Demo 或 dry run。
- **适合人群**：适合想用语音驱动桌面操作、希望换用自己模型或本地模型的开发者与用户。建议重点看权限与数据外发说明、模型/密钥配置、dry run 与 Demo 流程，以及 Windows/Linux 预览限制。
- **客观备注**：Windows/Linux 仅预览，未签名安装包可能触发系统警告；依赖第三方模型 API 或本地模型，密钥与屏幕/语音数据外发需自行审查；Intel Mac 不支持。

---

## 7天新星 #2 · [anthropics/rattle](https://github.com/anthropics/rattle) · `连续上榜`

⭐ 20,961 · 7天新星 · Rust · Apache-2.0

**定位：** Rust 风格的依赖类型语言，面向需要形式化验证的系统程序，能从源码到 x86 可执行字节做端到端正确性保证。

Rattle 是一个 Rust 风格、依赖类型的语言，目标是让通用程序能做端到端验证：函数用 AnTT 编写的 requires/ensures 契约标注，契约被提升为 MIR 上的证明义务，编译器经已验证后端降成 x86 Linux 可执行文件，并声称后端需证明保持原语义。表面语言到 MIR 的前端编译目前被信任。运行形态是编译器/语言工具链，适合内核、驱动、运行时等底层系统编程；其自举自 AnTT，并提供表达式编译器、zlib、光线追踪等演示。

**核心能力与机制：**
- 函数可写 requires/ensures 契约，编译器把契约提升为 MIR 证明义务，实现可去掉边界检查等运行时开销。
- MIR 有完全定义的形式语义，经已验证后端降为 x86 Linux 可执行文件，目标覆盖从内核到分布式系统的底层编程。
- 自举自 AnTT，并提供已验证表达式编译器、zlib（约 1.5 倍 libdeflate 解压速度， preliminary）和光线追踪等演示。
- AnTT 可承载大量数学库与证明，例如近乎全部 Lean Mathlib（23 万+ 定理）及一个 GRH 证明的翻译检查。

- **技术生态**：Rust / 依赖类型 / AnTT / Lean / x86 / MIR
- **适合人群**：适合关注形式验证、低层系统编程与 LLM 辅助证明的开发者；建议重点看 rattle 语言/编译器文档、AnTT 理论与 x86 模型，以及 THREAT_MODEL.md，并注意其研究预览、未维护且未做安全审计。
- **客观备注**：研究预览且不维护、不接受贡献；未经安全审计，不应用于部署或验证不可信/恶意代码；前端编译到 MIR 被信任，且依赖商业/外部工具链与证明成本。

---

## 7天新星 #3 · [saadkamal/opensky](https://github.com/saadkamal/opensky) · `连续上榜`

⭐ 6,197 · 7天新星 · JavaScript · MIT

**定位：** 一款免费开源的 AI 桌面代理，支持 macOS、Windows、Linux，能用语音或文本控制电脑操作。

Opensky 是一款免费开源的 AI 桌面代理，面向希望用自然语言操控桌面的用户。它可打开应用、点击按钮、滚动和输入文字，跨窗口执行操作；支持 ChatGPT、Gemini Live，也可用自有 API 键，甚至可用 Ollama 和 Whisper 离线运行。基于 Electron 构建，提供桌面应用，语音功能在 Mac 和 Windows 上开箱可用，Linux 需自行配置 Whisper。

**核心能力与机制：**
- 用自然语言指令打开应用、点击按钮、滚动和输入文字，可跨窗口操作桌面。
- 支持 ChatGPT、Gemini Live，也可用自有 API 密钥，另有 Ollama 和 Whisper 的本地离线方案。
- Mac 和 Windows 安装后即可使用语音，默认语音转文字在本地处理；Live 对话时语音会发给所选 AI。
- 无需账号或 API 密钥也可试用：选“Decide later”后输入 `label Hello` 或 `open downloads` 测试本地命令。

- **技术生态**：Electron / JavaScript / ChatGPT / Gemini Live / Ollama / Whisper
- **上手参考**：从 GitHub Releases 下载 macOS、Windows 或 Linux 的安装包（0.9.4），按向导安装并设置 AI；也可选“Decide later”，直接输入 `label Hello` 或 `open downloads` 测试。Linux 需先安装桌面工具。
- **适合人群**：适合想用自然语言自动化桌面操作、关注开源替代方案的开发者和普通用户。建议重点看本地运行与隐私文档、AI 接入方式，以及与 OpenAI Skydive 的对比。
- **客观备注**：语音与离线能力依赖平台和本地组件；Live 对话可能把语音发给所选 AI，需检查设置；Linux 语音需自行配置 Whisper。

---

## 7天新星 #4 · [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) · `连续上榜`

⭐ 5,446 · 7天新星 · C · AGPL-3.0

**定位：** 让 ESP32-S3 的 Wi-Fi 无线电变成软件定义 LTE 手机，无需调制解调器芯片和 SIM 卡，能接入真实移动网络并使用 UDP/TCP 套接字。

NoModem 把 ESP32-S3 的 Wi-Fi 无线电当作软件定义无线电使用：读取原始 I/Q 采样并回放计算出的 I/Q 信号，结合 srsRAN 提供的 LTE 信号处理与协议栈，用 SoftSIM（SIM 配置文件文件）替代实体 SIM，最终呈现为普通 ESP-IDF 网络接口。板子可独立运行仅接收的小区扫描器；连接真实网络需发射，属于实验室用途。

**核心能力与机制：**
- 利用 esp-sdr 读取并回放原始 I/Q 采样，把 Wi-Fi 无线电当软件定义 LTE 收发设备用。
- 用 SoftSIM 替代 SIM 卡，配合 onomondo-uicc 运行 SIM 配置文件，实现网络注册与 IP 获取。
- 提供 receive-only 细胞扫描器，可扫描频段并输出 PCI、带宽、信号、SNR 等信息。
- 接入后暴露为普通 ESP-IDF 网络接口，可用标准 UDP/TCP 套接字通信。

- **技术生态**：C / ESP-IDF / ESP32-S3 / esp-sdr / srsRAN / onomondo-uicc
- **上手参考**：用 Chrome/Edge 浏览器打开 flash 页面一键刷新，或运行 idf.py set-target esp32s3 后执行 idf.py build flash monitor；先用 lte> selftest 检查，再用 lte> scan 1 扫描一个频段。
- **适合人群**：适合对软件定义无线电、LTE 协议栈和嵌入式无线感兴趣的开发者；建议重点看 apps/cell_scan 的构建与扫描流程，以及连接真实网络的实验室说明和限制。
- **客观备注**：连接真实网络会在许可频段发射，仅限测试实验室；需 SoftSIM 配置文件，且依赖特定 ESP32-S3 硬件与无线电性能。

---

## 7天新星 #5 · [azakhary/humanoit](https://github.com/azakhary/humanoit) · `连续上榜`

⭐ 4,147 · 7天新星 · JavaScript · MIT

**定位：** 浏览器内开源3D角色编辑器，集成人脸身体雕刻、基于束的发型修剪与面料服装设计，适合创作者快速打造并导出角色。

Humanoit 把 MetaHuman Creator 的身体面部控制、Ornatrix 式束发工具和 Marvelous Designer 式图案服装设计整合到一个浏览器编辑器中，支持雕刻表情、修剪单根发丝、绘制2D图案并模拟布料垂坠，调整比例后可复核穿着。编辑器运行在桌面 Chrome 或 Edge，需安装 Humanoit Companion 准备角色文件并运行可选工具，项目保存位置由用户选择；可导出可编辑项目、绑定模型、动画骨架、表面模型、测量 CSV 与视口 PNG。

**核心能力与机制：**
- 在 Face → Sculpt 开启 Markers 后可拖动鼻尖，按住 Shift 调整深度，并用 Expression → Smile 检查表情。
- Hair → Hairstyle 可选择发型，进入 Edit 编辑 Strands → Tint 染色并点击单根发丝添加高光。
- Clothing → Library 添加毛衣与百褶裙后，在 Outfit 的 Pattern 编辑面板并模拟布料垂坠，Material → Dye 可改颜色。
- Measure 可选 Wrist to tip 链并开启 Show guide，切换 Wireframe 查看测量路径；Animation → Library 播放 Idle 并可 Keep this frame 保留当前姿态继续编辑。

- **技术生态**：JavaScript / Node.js 22.12+ / 浏览器编辑器（Chrome/Edge） / Humanoit Companion / GLB / OBJ / CSV / PNG 导出
- **上手参考**：需 Node.js 22.12 或更新；在仓库根目录执行 npm ci、npm run dev，打开 localhost:5848/editor。首次启动需下载约 186 MB 编辑器文件，并启动 Humanoit Companion、在批准窗口选择 Allow connection 后下载。
- **适合人群**：适合需要在浏览器内完成角色造型、发型与服装设计的创作者和 3D 开发者；建议重点看 docs/editor.md 的编辑指南与首次启动说明，以及 docs/companion.md 中 Companion 与本地运行边界。
- **客观备注**：需桌面 Chrome/Edge 并安装 Humanoit Companion，首次下载较大；README 未说明云端或离线完整能力，商业 API 依赖未提及。

---

## 7天新星 #6 · [lymvista/DeskDive](https://github.com/lymvista/DeskDive) · `连续上榜`

⭐ 4,007 · 7天新星 · Rust · Apache-2.0

**定位：** 一款约17MB的Rust开源桌面控制工具，让AI模型或编码代理低延迟观察屏幕并操作鼠标键盘，支持Linux、macOS与Windows。

DeskDive是一个原生Rust桌面自动化代理，提供屏幕捕捉、指针与键盘控制，以及点击穿越的覆盖层，避免Electron外壳和CUDA需求。它面向希望让AI模型或现有编码代理操作桌面的开发者，核心是低延迟物理接管：物理鼠标或键盘输入会立即暂停执行，危险操作需本地点击确认，外部MCP客户端无法批准或绕过。运行形态包括独立终端UI、MCP服务器与CLI/本地ACP，支持DeepSeek、Gemini Live、Ollama或任何通过stdio MCP的模型。

**核心能力与机制：**
- 无Electron外壳、无CUDA要求，约14–18MB单一二进制提供屏幕观察与指针/键盘控制。
- 物理鼠标或键盘输入立即暂停执行，危险操作等待本地Confirm点击，外部MCP无法批准或绕过。
- 可接入DeepSeek、Gemini Live、Ollama或任何模型，并通过stdio MCP与现有编码代理协作。
- 提供4视图终端控制台（Live、Models、Activity、System）及3步首次运行向导，支持语音或文本会话。

- **技术生态**：Rust / MCP (stdio) / Linux / macOS / Windows / X11 / Wayland / DeepSeek / Gemini Live
- **上手参考**：可直接运行安装脚本：Linux/macOS用 `curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh`，Windows用PowerShell `irm .../install.ps1 | iex`；也可从源码用Rust 1.89+执行 `cargo install --locked --git https://github.com/lymvista/DeskDive`（Linux加 `--features wayland`）。
- **适合人群**：适合希望让AI或编码代理操作桌面、并重视本地确认与低延迟的开发者。建议重点看v0.4.0升级与架构指南、MCP工具说明，以及各平台首次运行与权限/Wayland文档。
- **客观备注**：Windows二进制尚未Authenticode签名，可能触发SmartScreen；macOS需清除隔离并授予屏幕录制与辅助功能权限；Linux目标GLIBC 2.39，Wayland支持需按特性构建。

---
