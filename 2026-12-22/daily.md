# GitHub 每日趋势总榜 · 2026-12-22

> 数据来源：GitHub 每日趋势 15 + 每周趋势 10 + 7天新星 5（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 8,825 · 今日 +1,926 · TypeScript · MIT

**定位：** 面向编码代理的电影级启动片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 代码与成片。

Cinetic v3 是一个给编码代理用的 motion design 技能，适合制作 launch 片、功能演示、产品更新或解说片。代理先写脚本、设计动画、配音乐并检查导出，用户最终得到成片和可修改的源码。安装后可通过 Codex/Claude Code 插件或 skills 方式使用，默认 1920×1080、60fps，支持指定尺寸与时长；本地渲染依赖 Python 3.10+、FFmpeg 等工具。

**核心能力与机制：**
- 代理可根据 launch、功能演示、产品更新或解说 brief 编写脚本、制作动画、配乐并检查导出。
- 输出电影与可编辑源码，用户可改文案、配色、时序等后重新渲染。
- 提供 launch 方向、排版与运动、八种合成特效、配音/音乐试听和节奏复核等参考流程。
- 支持无参考起步，也可让代理对比本地参考片段的节奏与动画，并生成原创画面。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex / FFmpeg / Python
- **上手参考**：终端运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio；或用 Codex/Claude Code 插件命令安装。本地渲染需 Python 3.10+ 与 FFmpeg，并按文档安装所需 Python 依赖。
- **适合人群**：适合想用代码制作产品宣传片、演示或解释视频的开发者与设计者。建议重点看 Studio 技能文档、examples 示例片段的编辑与渲染流程，并对比默认 1920×1080/60fps 输出。
- **客观备注**：依赖编码代理、Remotion/渲染工具与本地环境，可能需要 FFmpeg 等依赖；具体成本与平台适配以 README 说明为准。

---

## 每日趋势 #2 · [google/GNM](https://github.com/google/GNM) · `连续上榜`

⭐ 6,631 · 今日 +1,839 · Python · Apache-2.0

**定位：** Google 开源的 3D 人体参数化模型生态，先发布 GNM Head 头部模型与单目图像/视频拟合预测，面向计算机视觉与图形开发者。

GNM 借“人类基因组”之名，目标是构建最完整的 3D 参数化人体模型。当前开源部分包含 GNM Shape（含高保真 GNM Head 头部/面部几何，以及 GNM Body 预览的全身、头部与手部统一模型）和 GNM Head Prediction（把无约束 RGB 图像与单目视频转换为表达性 3D 头部网格）。Shape 库支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端；Prediction 依赖 Mitsuba 进行网格/头像渲染。整体以 Apache 2.0 许可开源，适合商业与非商业使用。

**核心能力与机制：**
- GNM Head 提供头部与面部几何，并可控皮肤、眼球、牙齿与舌头，支持语义参数采样。
- GNM Body 预览提供统一全身、头部与手部几何，解耦骨架与软组织身份、面部表情与关节姿态。
- GNM Head Prediction 可将无约束 RGB 图像和单目视频拟合/推理为表达性 3D GNM Head 网格。
- Shape 模型库同时支持 NumPy、JAX、PyTorch 与 TensorFlow 后端。

- **技术生态**：Python 3.12+ / NumPy / JAX / PyTorch / TensorFlow / Mitsuba
- **上手参考**：README 要求 Python 3.12+ 并先创建干净虚拟环境（如 mamba/conda/venv/uv）；GNM Prediction 使用 Mitsuba 渲染，默认 CPU 后端需 LLVM，NVIDIA CUDA 可选 GPU；安装与启动细节以 README 完整指南为准。
- **适合人群**：适合做 3D 人体/头部建模、单目拟合、数字人与生成式视觉的开发者或研究者。建议重点看 GNM Shape 与 GNM Head Prediction 的 README、参数采样/拟合示例，以及多框架后端与渲染依赖的配置。
- **客观备注**：Prediction 渲染依赖 Mitsuba、LLVM 等环境，容器或最小系统可能需额外安装；GNM Body 仍为预览，功能与成熟度可能不如已发布部分。

---

## 每日趋势 #3 · [openhackai/OpenHack](https://github.com/openhackai/OpenHack) · `连续上榜`

⭐ 4,081 · 今日 +1,134 · TypeScript · AGPL-3.0

**定位：** 一款本地 AI 安全扫描器，面向开发者与授权测试人员，源码审查与 Web 应用渗透测试一站完成。

OpenHack 是本地运行的 AI 安全工具，先审查源码并生成带 PoC 的确认发现，再对你授权的运行中 Web 应用进行外部渗透测试，全部在 Docker 沙箱内执行。它通过浏览器仪表盘或终端查看结果，扫描历史与配置保存在本地工作区，无需账号；扫描依赖你选择的 AI 提供商处理源码片段或请求。

**核心能力与机制：**
- 源码扫描会映射代码库、分配聚焦审查、挑战候选发现并判断证据，确认项附带可自行运行的 PoC。
- 渗透测试从外部测试运行中的 Web 应用，每个发现由独立 agent 复现并编写运行 PoC，在 Docker 沙箱中进行。
- 本地工作区保存扫描历史、发现、备注与配置，无需账号；仪表盘在后台运行，关闭浏览器仍可用。

- **技术生态**：TypeScript / Bun / Docker / AI 提供商/OpenAI 兼容 API / 浏览器仪表盘 / CLI
- **上手参考**：macOS 或 Linux 可执行 curl -fsSL https://install.openhack.com | sh 安装，随后运行 openhack 并在向导中连接 AI 提供商、选择模型与项目、开始扫描；渗透测试还需要 Docker。
- **适合人群**：适合关注开源漏洞扫描与授权渗透测试的开发者和安全团队；建议重点看源码审查与渗透测试的工作流、Docker 沙箱隔离以及提供商/模型选择说明。
- **客观备注**：需要 AI 提供商 API 或订阅并产生费用；渗透测试依赖 Docker，且当前仅支持 macOS 与 Linux，Windows 暂缓。

---

## 每日趋势 #4 · [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) · `连续上榜`

⭐ 133,144 · 今日 +1,640 · Python · AGPL-3.0

**定位：** VoiceStudio 是一款完全本地运行的开源语音工作站，支持克隆、设计、配音、转写和有声书创作，覆盖 646 种语言。

VoiceStudio 是一个可在本地设备上运行的 AI 语音工作室，面向需要隐私、可离线使用或不想依赖云服务的用户。它提供语音克隆、语音设计、视频配音、字典录音与转写、以及故事和有声书批量叙述等功能；用户可在 Model Manager 中选择和下载不同引擎与模型，默认使用 k2-fsa/OmniVoice。应用以桌面工作空间为主，并提供本地 API、MCP、可复用配方和监视文件夹等自动化入口；也提供可选的 Pro 授权和 Cloud 服务，但核心本地功能免费且无需账号。

**核心能力与机制：**
- 用干净的参考录音克隆出熟悉声音，并生成对应语音。
- 描述声音即可生成语音，并将语音与原始视频时间同步完成翻译配音。
- 内置浮动字典录音小部件和本地转写，可处理故事、有声书和排队任务。
- 支持本地 API、MCP、可复用配方和监视文件夹，连接自动化工作流。

- **技术生态**：Python / PyTorch / CTranslate2 / GGUF / Vulkan / Metal
- **上手参考**：README 提供 macOS Homebrew 安装示例：执行 brew tap debpalash/tap、brew trust --cask debpalash/tap/voicestudio、brew install --cask debp；其他平台安装方式需按 README 展开的章节选择。
- **适合人群**：适合关注本地语音克隆、配音和转写的开发者、内容创作者与隐私优先用户。建议重点看 Model Manager 的模型许可与引擎说明，以及安装指南中 GPU、Vulkan/ROCm 和运行环境的兼容性。
- **客观备注**：默认 OmniVoice 模型权重为 CC-BY-NC 非商业许可，客户项目前须逐个检查模型许可；Pro 需账号且为闭源构建，Cloud 尚未可用。

---

## 每日趋势 #5 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 12,536 · 今日 +793 · Rust · MIT

**定位：** 一款本地优先的开源 AI 笔记本，用于会议记录：无需加入会话的机器人，设备端音频监听与转写，笔记存入本地 SQLite。

anarlog 是 Granola 的开源替代品，面向会议记录。它不向通话加入机器人，而是监听本机设备音频，可在本地完成转写，并把笔记保存在本地 SQLite 数据库中，强调数据不出设备。支持 macOS 15+（Apple Silicon 或 Intel），Linux 与 Windows 仍为 beta；运行形态是桌面应用，macOS 可用 Homebrew cask 或 DMG 安装，Linux 提供 APT、AppImage、.deb、Arch PKGBUILD，Windows 提供安装程序或 Microsoft Store。转写能力因平台与硬件而异：Apple Silicon 上可用 Soniqo/Apple Speech 实时设备端转写，内置 Whisper 模型也可在 Apple Silicon、Windows 和 Linux 设备上转写（x86-64 需支持 AVX2、FMA、F16C、BMI2 的 CPU），但 Whisper 批量处理而非实时；Intel Mac 需用本地转写服务器或自选提供商。

**核心能力与机制：**
- 无需机器人加入会议，直接监听设备音频，避免在通话中占用一个参与者。
- 支持本地转写与本地 SQLite 存储，笔记数据优先保存在用户设备上。
- macOS 15+ 提供 Homebrew cask 与 DMG；Linux 与 Windows 提供 beta 安装渠道，并附 SHA-256 校验。
- 定位为 Granola 开源替代，强调 BYOK 与本地优先工作流。

- **技术生态**：Rust / GPUI / SQLite / 本地语音转写（Whisper / Apple Speech / Soniqo） / macOS / Linux / Windows / BYOK
- **上手参考**：macOS 15+ 可执行 brew install --cask anarlog，或从 anarlog.so/download 获取 DMG；Linux 与 Windows 见下载页与安装指南，多为 beta。每版发布附 SHA-256 校验。
- **适合人群**：适合希望会议笔记本地化、避免机器人进会的开发者与职场用户。建议重点看本地转写与硬件要求、BYOK 配置、SQLite 数据结构，以及各平台 beta 兼容性与校验说明。
- **客观备注**：Linux 与 Windows 仍为 beta，平台适配可能不稳定；实时转写依赖 Apple Silicon，Intel Mac 需自建本地服务器或选择提供商，可能涉及成本与配置复杂度。

---

## 每日趋势 #6 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `连续上榜`

⭐ 41,692 · 今日 +311 · Python · MIT

**定位：** 一款面向个人与开发者的 AI 交易代理，能用自然语言发起研究、回测与模拟交易，并接入 MCP 与多种数据/券商能力。

Vibe-Trading 是一个用 Python 实现的个人交易 Agent 项目，主打“一句话/一条命令”驱动完整交易流程：可做研究、回测、模拟账户与组合管理，并通过 MCP 接口扩展能力。它把 LLM 用于策略研究与交互式问答，同时提供回测报告、图表、纸账户和券商连接等运行形态，适合想用 AI 辅助量化研究与交易验证的人。README 强调研究与交易引擎可迭代，并提供 Web/CLI 等入口；具体功能以版本与文档为准。

**核心能力与机制：**
- 用自然语言发起研究与交易任务，由 Agent 组织数据、策略与执行流程
- 内置回测与 Alpha Zoo 等研究能力，可比较因子、模拟订单、费用与滑点
- 支持 Paper 模拟账户与券商连接，可检查数据请求与订单执行记录
- 提供 Web UI、CLI 与 API/MCP 接口，便于集成到 Agent 工作流

- **技术生态**：Python / LLM Agent / MCP / 回测/量化金融 / Web UI/CLI / Paper Trading
- **上手参考**：README 提到可通过 pip 安装并升级，例如 pip install -U vibe-trading-ai==0.1.21；具体启动与配置以 README/文档为准。
- **适合人群**：适合关注 AI Agent、量化回测与模拟交易的开发者与研究者；建议重点看 Research Lab、回测/模拟账户文档，以及 MCP/API 集成与回测报告导出能力。
- **客观备注**：涉及真实交易与券商连接，需注意资金安全、订单权限与数据/费用风险；模拟回测结果不代表未来收益。

---

## 每日趋势 #7 · [NVIDIA/garak](https://github.com/NVIDIA/garak) · `新上榜`

⭐ 11,885 · 今日 +678 · Python · Apache-2.0

**定位：** NVIDIA 开源的 LLM 漏洞扫描器 garak，像 nmap 扫描网络一样，用 190+ 探针测试模型或应用是否存在幻觉、数据泄露、提示注入、越狱等风险。

garak 是一个命令行工具，用于评估 LLM 后端或带护栏和工具的完整应用是否会以不可控方式失败。它由生成器、探针、检测器、buffs、harnesses 和 evaluators 等插件组成：生成器连接待测目标，探针发送诱导性提示，检测器检查响应，buffs 可对提示编码、改写或翻译，harnesses 与 evaluators 运行并评分。支持本地模型与多种 API、框架及代理应用，默认运行所有主动探针，也可指定探针或插件。

**核心能力与机制：**
- 内置 190 多个探针，覆盖幻觉、数据泄露、提示注入、错误信息、毒性生成、越狱等多类弱点。
- 支持从裸模型到带护栏和工具的应用，兼容 REST/WebSocket 端点、LangChain Serve 和 Python 函数等目标。
- 探针可结合 buffs 编码、改写或翻译提示，并用检测器判断响应是否达到预期失败，形成动态评估流程。
- 支持 Hugging Face、Ollama、llama.cpp/GGUF，以及 OpenAI 兼容 API、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、IBM watsonx、Replicate 等后端。

- **技术生态**：Python / LLM 评估 / AI 安全 / Hugging Face / Ollama / OpenAI 兼容 API
- **上手参考**：使用 pip 安装：python -m pip install -U garak。然后运行 garak 扫描目标；可用 garak --list_probes 查看探针，并用 --target_type/--target_name 指定模型或端点，部分服务需设置 API 环境变量。
- **适合人群**：适合做 LLM 安全评估、红队测试和模型/应用合规检查的开发者与研究人员。进仓库可重点看插件架构、探针与检测器文档，以及不同目标后端的接入示例和测试结果。
- **客观备注**：扫描可能消耗较多 API 调用或计算资源，部分模型服务需付费或提供 API 密钥；不同平台与后端适配程度可能不一，结果也受探针和检测器覆盖范围限制。

---

## 每日趋势 #8 · [scenario-labs/skills](https://github.com/scenario-labs/skills) · `新上榜`

⭐ 5,674 · 今日 +115 · Python · MIT

**定位：** 面向 AI 编程代理的创作技能包，帮 Claude Code、Codex 等工具用 Scenario MCP 生成图片、视频、音频与 3D 资产，并保持角色和品牌一致。

这是一个面向 AI 编程代理的“Agent Skills”集合，教 Claude Code、Cursor、Codex、Copilot 等 70+ 工具如何通过 Scenario MCP 服务器生成可用于游戏、娱乐等创作场景的图片、视频、音频、纹理、skybox、3D 资产和自定义训练模型。技能按任务拆分，包含模型选择、花费前估价、一致性维护、质量门、工作流等环节；另有一组专家工具，直接驱动本机安装的 Blender、Maya、ZBrush、Unreal、Unity 等 DCC 和游戏引擎，需应用而非 Scenario MCP。

**核心能力与机制：**
- 技能遵循 Agent Skills 格式，覆盖图像、视频、音频、纹理、skybox、3D 资产及自定义训练模型等创作任务。
- 通过 Scenario MCP 选择适合模型、在花费前估价，并维持角色与品牌一致性。
- 专家工具以技能家族形式安装，驱动 Blender、Maya、ZBrush、Unreal、Unity、Godot、Roblox Studio、3ds Max、After Effects 等本地应用。
- 提供按角色/目标分组的安装方式，并支持安装单个技能或固定已审阅的发布版本。

- **技术生态**：Python / Agent Skills / Scenario MCP / Blender / Maya / Unreal Engine
- **上手参考**：可运行 `npx skills add scenario-labs/skills` 打开按主题分组的安装菜单，也可用 `--skill <名称>` 安装单个技能；安装前需有对应 Scenario MCP 或本地 DCC/游戏引擎环境，具体命令见 README 与 INSTALL.md。
- **适合人群**：适合用 AI 代理做游戏/媒体资产创作的开发者、艺术家和团队；建议重点看 INSTALL.md 的按任务分组、DCC/游戏引擎家族 README 的构建与验证记录，以及 Scenario MCP 与本地应用两类工具的差异。
- **客观备注**：依赖 Scenario MCP 或本地 DCC/游戏引擎；生成内容可能涉及外部模型费用，且专家工具需相应应用已安装，验证程度因家族而异。

---

## 每日趋势 #9 · [affaan-m/ECC](https://github.com/affaan-m/ECC) · `新上榜`

⭐ 326,309 · 今日 +616 · JavaScript · MIT

**定位：** 面向 Claude Code 等 AI 编程代理的工程化系统，通过技能、记忆、钩子与安全扫描，把零散提示词变成可复用的开发流程。

ECC 给 AI 编码代理提供一套协调的工程工具箱：先规划、再测试实现、随后复核与验证，并持续记忆和沉淀可复用技能。核心是以 skills 为主的插件/包形式安装到 Claude Code、Codex、OpenCode、Cursor 等宿主，含 72 个代理、329 项技能、99 条旧命令、运行时钩子与记忆，以及 AgentShield 安全扫描；不同宿主的能力与功能完整度可能不一致，安装前需查看支持矩阵。

**核心能力与机制：**
- 提供 72 个代理、329 项技能和 99 条旧命令，覆盖规划、审查、构建修复、安全、架构及领域工作。
- 以 plan、test、implement、review、verify、remember、improve 的流程组织代理行为，减少每次提示词重复搭建流程。
- 含运行时钩子、会话摘要、连续学习、本能与上下文控制，并支持按语言或项目选择规则。
- AgentShield 可扫描提示、钩子、MCP 配置、权限、密钥和代理文件，帮助发现代理配置风险。

- **技术生态**：JavaScript / Claude Code / Codex / OpenCode / Cursor / MCP
- **上手参考**：先安装 Node.js 18+、Git 和 Claude Code（Claude 插件还需 Claude Code 2.1+），然后运行 `npx ecc-universal@2.2.3 setup` 完成引导安装；也可使用原生插件命令，但不要叠加完整手动 Claude 安装。
- **适合人群**：适合经常使用 Claude Code、Codex 等编码代理、希望把测试、审查、记忆和安全检查纳入固定流程的开发者；进仓库可重点看平台支持矩阵、安装与钩子/记忆文档，以及 AgentShield 扫描方式。
- **客观备注**：依赖 Claude Code 等宿主与 Node/Git 等环境，不同宿主功能可能不等价；仅从官方渠道安装，避免第三方重上传或镜像带来的恶意代码风险。

---

## 每日趋势 #10 · [1jehuang/jcode](https://github.com/1jehuang/jcode) · `连续上榜`

⭐ 23,433 · 今日 +442 · Rust · MIT

**定位：** Rust 编写的高性能编码代理 harness，支持多代理并行运行并共享后台进程，面向重度多代理开发工作流。

jcode 是一个用 Rust 编写的编码代理 harness，核心思路是让多个代理在同一仓库中并行运行，并由一个共享的后台进程统一管理。代理可相互通信、DM 或广播，服务器会在文件被修改时通知其他代理，帮助协调冲突；它还支持视频输入、更新通道和自举式更新。产品以终端 CLI 形式运行，安装后可直接在现有终端使用。README 还给出了会话内存与首次输入延迟的对比数据，但这些数字来自其自建测试。

**核心能力与机制：**
- 多代理可在同一仓库并行运行，由共享服务器管理并支持原生协作
- 代理可 DM、广播或仅通知同一仓库的代理，文件变动时会收到通知
- 支持视频输入，可丢入终端或用 jcode run --video 传给模型
- 提供更新通道，可切换预发布版并让运行中的会话 live-update


---

## 每日趋势 #11 · [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) · `新上榜`

⭐ 1,718 · 今日 +159 · Go · MIT

**定位：** 将 Echo Show 5 等智能显示器改装为 Alpine Linux 系统的 Home Assistant 语音卫星，替代 Alexa 与 Amazon 云，支持本地语音、屏幕功能与安全更新。

TECHO5 把 Amazon Echo 显示器从 Fire OS 换成轻量 Alpine Linux，由一个程序统一运行，语音请求发往用户自己的 Home Assistant 而非 Amazon。设备可作为语音卫星（双唤醒词、双助手）、显示时钟天气、音乐与相机等，并支持 SSH、A/B 签名更新和本地离线控制；它是面向爱好者的开源固件，需自行备份并接受部分粗糙体验。

**核心能力与机制：**
- 双唤醒词可同时运行，每个唤醒词对应独立助手；内置 11 个唤醒词（含 Alexa、Okay Nabu、Hey Jarvis），也可训练自己的唤醒词；无唤醒词说“stop”可停止闹钟或音乐。
- 无 Alexa、无 Amazon 账号与云依赖；只要 Home Assistant 流程本地，互断时语音与控制仍可工作。
- 屏幕可显示时钟天气、正在播放与封面/歌词、Home Assistant 面板、摄像头、日历、定时器/闹钟、降雨雷达与天气警报，提供 13 套主题、16 种时钟样式和 15 种语言。
- 音乐支持 Music Assistant（Sendspin）、AirPlay 2、Spotify Connect、DLNA、蓝牙和互联网广播，并可在设备上生成睡眠声音。

- **技术生态**：Go / Alpine Linux / Home Assistant / ESPHome / SSH / A/B OTA 更新
- **上手参考**：按 README 支持设备表与 docs/show-quick-start.md 或 docs/install.md 操作；先备份设备，再按对应型号（如 Echo Show 5 2nd gen cronos）安装 TECHO5，并用 Home Assistant 更新卡进行签名更新。
- **适合人群**：适合希望用本地 Home Assistant 替代 Alexa、改造 Echo 显示器/音箱的爱好者与 Home Assistant 玩家；进仓库可重点看安装与设备兼容性、双唤醒词/语音、音乐与通话文档，以及签名更新与回退机制。
- **客观备注**：爱好者项目而非成品产品，需自行备份并可能遇到粗糙边缘；依赖 Home Assistant 及部分音乐/电话服务，安装与设备适配复杂。

---

## 每日趋势 #12 · [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) · `连续上榜`

⭐ 1,196 · 今日 +471 · JavaScript · Apache-2.0

**定位：** 面向 AI Agent 的知识共享框架：把知识打包成可验证的 Knowledge Image，按 digest 固定并通过 MCP 挂载，记录查询凭证。

Knolo 让一个 Agent 把知识打包成可移植的 Knowledge Image 文件，另一个 Agent 能在本地挂载该文件；凭证（digest）即固定依据，查询返回 receipt id 与 state root，receipt 留在执行查询的机器上，用于完整性校验。V6 加入 KAR：从 V5 知识图与已提交证据图中确定性检索最小证据集，并生成可验证轨迹；Knolo 本身不调用模型、不运行 Agent，宿主负责模型。定位本地优先、确定性、无需向量数据库，强调知识可检查、验证、迁移与运行。

**核心能力与机制：**
- 知识被打包为便携 Knowledge Image，通过 digest 固定版本，挂载后由下游 Agent查询并返回 receipt id 与 state root。
- V6 的 KAR 从 V5 Knowledge Image 与 Committed Evidence Graph 中确定性检索最小证据集，并生成可验证轨迹。
- 查询凭证仅证明所用镜像与状态的完整性，不证明答案或声明为真；SATISFIED 仅表示声明的证据要求满足。
- 本地优先、确定性检索，无需向量数据库；Knolo 不调用模型、不运行 Agent，宿主可自行选择模型。

- **技术生态**：JavaScript/TypeScript / MCP / Knowledge Image / KAR / 确定性检索 / Apache-2.0
- **上手参考**：README 未给出完整安装命令；可参考其 npm 包与 CLI 入口（如 @knolo/core、@knolo/cli、@knolo/mcp）及 KAR 指南开始，但具体命令以仓库文档为准。
- **适合人群**：适合需要让多个 AI Agent 共享可检查、可验证知识的开发者与团队；建议重点看 KAR 检索与证据图文档、receipt/verify 流程，以及与向量数据库方案的对比。
- **客观备注**：凭证只做完整性校验，不证明答案真实；依赖宿主模型与 MCP 环境，部分组件/打包能力在不同语言实现中不完整，需按版本与文档核对。

---

## 每日趋势 #13 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `新上榜`

⭐ 11,596 · 今日 +396 · C++ · MIT

**定位：** 面向 AI 训练与推理的高性能分布式文件系统，借助 SSD 与 RDMA 提供共享存储，兼容常用文件接口。

3FS（Fire-Flyer File System）面向大规模 AI 训练与推理，采用 disaggregated 架构，把数千块 SSD 和数百个存储节点的带宽整合为共享存储层，应用无需关心数据位置。它用 Chain Replication with Apportioned Queries（CRAQ）实现强一致，元数据服务无状态并可基于事务性 KV 存储（如 FoundationDB）构建，仍提供熟悉的文件接口；同时提供 FUSE、USRBIO（用户态环形 I/O）以及原生文件系统/blob 客户端，便于直接访问。vnext 分支新增 erasure coding 与专用 KVCache client，后者经 chunk API 直接访问存储服务，替代把 KVCache 存为普通文件的方式。

**核心能力与机制：**
- disaggregated 架构汇聚大量 SSD 与存储节点网络带宽，提供位置无关的共享存储访问。
- 用 CRAQ 实现强一致，并用无状态元数据服务加事务性 KV 存储（如 FoundationDB）简化应用逻辑。
- 提供 FUSE、USRBIO 以及原生文件系统/blob 客户端，支持挂载使用或直接访问。
- 面向推理的 KVCache 服务可替代 DRAM 缓存，主打高吞吐与更大容量；vnext 提供专用 KVCache client。

- **技术生态**：C++ / RDMA / SSD / FUSE / USRBIO / FoundationDB
- **上手参考**：克隆后执行 git submodule update --init --recursive 更新子模块；目标主机需 x86_64 的 SSE4.2/AVX2，或 ARM64 的 ARMv8-A 且 LSE。README 还提到推荐使用 Docker 构建环境，并指向 docker/README.md 运行 3FS 容器。
- **适合人群**：适合构建大规模训练数据准备、数据加载、检查点保存或推理 KVCache 的基础设施团队；建议重点看 disaggregated 架构与 CRAQ 一致性设计、USRBIO/FUSE 与原生客户端文档，以及 vnext 的 erasure coding 与 KVCache client 实现。
- **客观备注**：依赖 RDMA 网络与 SSD 等硬件，部署和调参复杂；README 性能数据来自特定生产集群，不能直接推断通用表现。

---

## 每日趋势 #14 · [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) · `新上榜`

⭐ 78,133 · 今日 +137 · Python · MIT

**定位：** LLM 驱动的多市场股票智能分析系统，自动分析 A 股、港股、美股等自选股并推送决策看板，适合零成本定时使用。

该系统基于 AI 大模型，对用户自选股进行每日自动分析，生成含核心结论、评分、趋势、买卖点位、风险警报和操作清单的决策仪表盘，并通过企业微信、飞书、Telegram、Discord、Slack 或邮件推送。它聚合多市场行情、新闻、公告与基本面数据，支持 Web/桌面工作台、Agent 策略问股、图片/CSV 导入及回测、持仓管理；可通过 GitHub Actions、Docker、本地定时任务或 FastAPI 服务运行，默认内置免费行情源，支持零配置启动。

**核心能力与机制：**
- 覆盖 A 股、港股、美股、日股、韩股、台股、澳股及 ETF，提供行情、K 线、技术指标、新闻、公告、基本面与报告辅助数据。
- 生成含核心结论、评分、趋势、买卖点位、风险警报、催化因素和操作检查清单的 AI 决策报告。
- 支持 20 种内置 Agent 策略（均线、缠论、波浪、趋势、量化因子、热点、事件、成长、预期等），可多轮追问并覆盖 Web/Bot/API。
- 通过 GitHub Actions、Docker、本地定时任务、FastAPI 服务及多平台推送实现自动化，默认免费行情源可零配置运行。

- **技术生态**：Python / LLM / OpenAI 兼容 API / AkShare / Tushare / YFinance / GitHub Actions
- **上手参考**：Fork 仓库，在 GitHub Actions Secrets 中配置至少一个 AI 模型 API Key、一个通知渠道和 STOCK_LIST 自选股；随后运行工作流即可。也可本地安装 Docker 或运行 Python 服务并配置定时任务。
- **适合人群**：适合希望用 LLM 自动生成股票分析并推送的个人投资者或研究者；进仓库可重点看数据源配置、市场支持边界、LLM 配置与通知渠道文档，以及免费源与 token 源的稳定性差异。
- **客观备注**：免费行情源受上游限流、接口变动和网络波动影响，稳定性不保证；长期或批量分析建议配置 Tushare、Longbridge 等 token 数据源，并依赖外部 LLM 与新闻搜索服务。

---

## 每日趋势 #15 · [MengTo/Skills](https://github.com/MengTo/Skills) · `新上榜`

⭐ 12,442 · 今日 +505 · HTML · MIT

**定位：** 面向设计师与开发者的 AI 技能包：用 SKILL.md 指导 Codex、Claude Code、Cursor 等编码代理构建 3D 网页与游戏场景。

这是 DesignCode 作者开源的“Agent skills”集合，每个技能以 SKILL.md 形式提供，用户把它连同想构建的页面或场景交给 AI 编码代理，由代理按说明生成代码。内容覆盖网页交互、Three.js 3D 场景、游戏角色与特效等，作者用其作品（如 Exuvia、Folvra、Saltmere、Cloud Pass、Rain Hollow、Alderford）说明这些技能的实际用途；形态上是可安装/引用的技能文件，配合 AI 代理工作，而非独立 Web 应用。

**核心能力与机制：**
- 技能以 SKILL.md 提供，用户将其链接并附上目标页面或场景，交给 Codex、Claude Code 或 Cursor 等 AI 编码代理执行。
- 涵盖网页设计与 3D 场景，如雨水落在玻璃按钮上、悬停时墨迹显现、滚动控制鱼眼镜头等具体视觉效果。
- 包含游戏开发技能，如程序化地图生成、Boss 战设计、视频转动作、角色绑定与特效，用于构建类 Diablo 的游戏。
- 作者展示了用 AI 代理在短时间内制作原型并迭代完成页面的流程，强调代理时间与人工完成时间的差异。

- **技术生态**：SKILL.md / Codex / Claude Code / Cursor / Three.js / AI 编码代理
- **上手参考**：README 未给出统一安装命令；可从仓库目录选择 SKILL.md，链接或提供给 Codex、Claude Code、Cursor，并附上希望构建的页面或场景说明。
- **适合人群**：适合想用 AI 代理做 3D 网页、交互动画或游戏原型的设计师与开发者；可重点看 SKILL.md 的具体指令、示例代码，以及作者作品对应的构建流程与技能组合。
- **客观备注**：主要依赖 AI 编码代理与第三方模型/工具，生成质量与成本受代理和模型影响；README 未说明完整安装与许可细节，使用前需自行确认。

---

## 每周趋势 #1 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 21,891 · 本周 +8,514 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，基于 Python CLI 与 Docker Compose 运行，辅助自动化攻击与防御交互。

Decepticon 是一个自主红队 Agent，目标是把渗透测试从人工逐步执行推向 Agent 自动推进。当前可安装的是 Python CLI 加 Docker Compose 栈：启动后拉起 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱等本地核心服务，终端内通过 `/mode red` 进入红队模式、`/mode blue` 进入蓝队调查，专项工具如 BloodHound CE、Sliver C2、REA/Ghidra 按需启动。README 还提到 Rust 运行时仅为源码预览、桌面与移动端尚未随 OSS 安装器发布，默认运行仍用 Python LangGraph。

**核心能力与机制：**
- 以自主 Agent 驱动红队任务，而不是只运行 nmap 并生成报告；README 把定位明确为 Autonomous Red Team Agent。
- 终端 CLI 提供 `/plan`、`/mode red`、`/mode blue`、会话浏览与恢复等命令，支持规划、模式切换和延续工作。
- Docker Compose 一键拉起本地核心服务，专家型工具按需启动，适合在本地或受控环境搭建演练环境。
- 路线图提到与 AutoBot 集成，目标是持续攻防交互而非一次性报告；AutoBot 仍是独立预发布项目。

- **技术生态**：Python / LangGraph / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：先安装 Docker 与 Docker Compose v2（支持 macOS、Linux、Windows 原生或 WSL2）。macOS/Linux/WSL2 可执行 `curl -fsSL https://decepticon.red/install | bash`，然后运行 `decepticon onboard` 交互配置提供商、API Key 与模型配置，最后运行 `decepticon` 启动核心栈并进入终端 CLI。
- **适合人群**：适合红队、蓝队和安全研究人员关注 Agent 化渗透测试的落地方式。建议重点看 CLI 命令与模式切换、Docker Compose 服务组成，以及路线图中 Rust 移植、Quantum Agent 迁移和 AutoBot 集成的状态。
- **客观备注**：当前 OSS 版为终端 CLI 与 Docker Compose，桌面/移动端未随安装器发布；依赖外部模型 API 并需自行配置密钥，专项工具按需启动，部署与使用需符合授权与法律要求。

---

## 每周趋势 #3 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 12,626 · 本周 +3,891 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集合，提供 Figma、Notion、iOS/macOS/Web 应用等可安装插件模板，帮助开发者快速搭建 AI 辅助工作流。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需包含 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场位于 .agents/plugins/marketplace.json 并指向 plugins/ 目录，API 密钥登录用户另有 .agents/plugins/api_marketplace.json。示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 开发、Web 部署与支付、Expo/React Native 等场景，属于插件示例与市场入口，而非通用运行时。

**核心能力与机制：**
- plugins/figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则，面向设计与代码协作。
- plugins/notion 示例覆盖规划、研究、会议与知识捕获，适合知识管理与会议流程。
- plugins/build-ios-apps 与 build-macos-apps 提供 SwiftUI/AppKit 实现、重构、性能、调试与打包指导。
- plugins/build-web-apps 与 expo 示例涉及部署、UI、支付、数据库、SDK 升级、EAS 与 Codex Run 动作。

- **技术生态**：JavaScript / Codex / Plugin / MCP / Skills / SwiftUI
- **适合人群**：适合使用 Codex 并想了解插件结构、市场配置与具体开发工作流的开发者。建议重点看 plugins/ 下各示例的 plugin.json、skills 与 MCP 配置，并对比 Figma、Notion、移动端与 Web 场景的实现差异。
- **客观备注**：仓库主要是示例与市场定义，未标注许可证；实际使用可能依赖 Codex、MCP、设计/开发工具及各自服务或账号。

---

## 每周趋势 #4 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 74,843 · 本周 +4,857 · HTML · MIT

**定位：** 面向 Claude Code 用户的实践手册，把从 vibe coding 到 agentic engineering 的用法整理成可复制的 agents、commands、skills 示例。

这是一个面向 Claude Code 的实践型知识库与示例仓库，核心是把 Anthropic 相关功能拆成可落地的配置与提示：subagents、commands、skills、workflows、hooks、MCP、plugins、settings、memory、checkpointing、sessions、context 管理等，按功能目录和报告文档组织。使用者可按 How to Use 部分把对应文件放入项目 .claude 目录，再用 CLI 或交互模式触发；同时收录 Ultrareview、Eval Builder、Devcontainers、Channels、Auto Mode、Fast Mode 等热点功能。定位是工程实践与最佳实践，而非新的编程语言或运行时。

**核心能力与机制：**
- 以 agents、commands、skills 为核心资产，分别放在 .claude/agents、.claude/commands、.claude/skills/<name>/SKILL.md，便于复用和组合。
- 覆盖 hooks、MCP servers、plugins、settings、memory、checkpointing、sessions、context window 等 Claude Code 工作流配置点。
- 收录 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Fast Mode 等热点功能与 /powerup 等入口。
- 提供 reports 文档，如多仓库 skills、agent memory 深入解析，帮助理解更大代码库和长期记忆的组织方式。

- **技术生态**：Claude Code / Markdown / HTML / MCP / Hooks / Skills
- **上手参考**：克隆仓库，按 README 的 How to Use 部分查看用法；将需要的 agents、commands、skills、hooks 等配置文件放入项目 .claude 目录，再用 Claude Code 相关命令或交互模式调用。
- **适合人群**：适合正在用 Claude Code 做 agentic coding 的开发者和团队，想把提示、子代理、技能、钩子和权限配置系统化。进仓库可重点看 How to Use、功能目录、reports 文档，以及 Ultrareview、Auto Mode 等热点功能的示例与说明。
- **客观备注**：内容依赖 Claude Code 版本与官方文档更新，示例配置可能随功能变化；使用前需确认模型、权限和 MCP 服务成本。

---

## 每周趋势 #5 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 23,611 · 本周 +9,060 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅与离线下载。

HentaiPark 是一个成人内容聚合客户端，面向成年用户，用于发现、阅读、观看与收藏多来源的二次元、三次元及媒体资源。它把多个第三方站点的作品、标签、链接与番号整合到一个界面中，支持跨站检索、榜单、图片反搜、在线游戏、翻译与隐私控制。当前主要推荐 Android 手机版，平板、iOS、Windows、macOS 与 Linux 处于试用、原型或自建部署阶段；各端之间没有自动同步。内容来自第三方站点，应用不托管原站内容。

**核心能力与机制：**
- 按二次元、三次元和媒体类型筛选，支持多站搜索，并可粘贴链接或番号直达作品。
- 支持漫画滚动、翻页与双页阅读，视频选集、倍速和续播，小说书签、标注与朗读。
- 可下载漫画、视频、音声、小说、帖子附件与游戏资源，导入导出 CBZ，并导出完成图集章节 PDF。
- 提供榜单、图片反搜、站点评论与弹幕查看、翻译、应用锁、无痕浏览、封面模糊及备份恢复。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载 Android 7.0+ 手机版 APK（多数设备选 arm64-v8a）并安装；或按 README 自行构建 Web、Linux 预览版。安装后在「发现」分类或搜索，打开作品阅读/播放，收藏并按需下载。
- **适合人群**：适合需要聚合多个成人内容站点、统一搜索和离线管理的成年用户。建议重点看 docs/PLATFORMS.md、docs/SITES.md 与站点能力/登录/代理说明，并确认本地法律与平台合规。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异；需遵守当地法律与站点规则，部分站点需登录/代理，备份与凭据需妥善保护。

---

## 每周趋势 #6 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `连续上榜`

⭐ 31,008 · 本周 +11,237 · Rust · AGPL-3.0

**定位：** 一款用 Rust 与 GPUI 构建的 Windows 任务管理器，替换系统任务管理器，提供更快响应、历史追踪与硬件读数。

Argus 直接用 Rust 调用 Windows 原生接口，基于 GPUI Kit 搭建原生桌面界面，图表随屏幕刷新率连续流动。它面向 Windows 10/11 用户，核心痛点是系统任务管理器切换慢、历史只看 60 秒且缺少 CPU 温度、磁盘 SMART 等读数。应用可替换系统任务管理器并响应 Ctrl+Shift+Esc，包含进程、性能、历史回溯、文件占用、连接端口、服务与启动项等页面，支持批量操作、优先级与核心调整，并可通过 MCP 让本机 AI 客户端只读查询。

**核心能力与机制：**
- 页面切换与排序在空闲电脑上测得 28–52 ms，系统任务管理器为 127–871 ms；冷启动 739 ms 对 2970 ms。
- 默认保留 30 天历史，可回看任一时刻最忙的进程；性能页还提供 CPU 每核心、频率、温度、功耗、网络、内存、磁盘 SMART 与显卡详情。
- 支持按应用、进程树、列表或分布查看，多选批量结束、调整优先级与 CPU 核心，并检查句柄、模块、线程；标出 32 位、未签名、未响应与疑似资源泄漏程序。
- 可拖入文件或文件夹列出占用进程，按端口查找连接并直接断开；托盘与任务栏常驻显示读数，支持 Mica 材质、系统主题与 14 种语言。

- **技术生态**：Rust / GPUI Kit / windows-rs / Windows 10/11 / DirectX 11 / MCP
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装与更新文档安装后即可使用；可替换系统任务管理器并响应 Ctrl+Shift+Esc。
- **适合人群**：适合希望替换 Windows 任务管理器、关注系统性能与进程排查的用户。建议重点看对比测量文档、硬件数据来源与限制，以及已知问题与兼容范围。
- **客观备注**：需 Windows 10 22H2 及以上与 DirectX 11 设备；CPU 温度依赖内核传感器，部分硬件数据可能受驱动与平台限制。

---

## 每周趋势 #7 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 7,613 · 本周 +2,247 · Python · Apache-2.0

**定位：** 面向 Gemini API 与 SDK 的技能库，通过可安装的上下文包补足模型知识缺口，提升生成正确 API 代码的能力。

该仓库提供一组可安装的“skills”，用于给 AI 代理或编码助手补充 Gemini API 相关知识，解决模型训练时点过旧、无法及时了解 SDK 变更和最佳实践的问题。技能覆盖 Gemini API 开发、命令行调用、嵌入与 RAG、实时音视频流、视频生成及 3D/视频世界模拟等场景，主要面向使用 Gemini API 构建应用的开发者。运行形态以技能文件/说明为主，配合 Vercel skills CLI 或 Context7 等工具安装到编码助手或包管理器中；README 还给出评估数据，称加入技能后按最佳实践生成正确 API 代码的比例达到 87%（Gemini 3 Flash）和 96%（Gemini 3.1 Pro）。

**核心能力与机制：**
- 技能用于向代理注入与 Gemini API 开发相关的上下文，覆盖文本、多轮对话、流式、函数调用、结构化输出、决策、图像/音乐/语音等能力。
- gemini-api-cli 技能说明可通过 gemini-api 在 shell 中调用 Gemini API，支持文本与媒体生成、文件/YouTube 分析、转录、Deep Research、沙箱及 --jq/--body 脚本。
- gemini-embeddings-rag 技能聚焦用 Gemini embeddings 与 File Search 构建 RAG，涉及嵌入模型、检索设计、向量库、过滤器与引用。
- gemini-live-api-dev 技能覆盖实时双向音视频、WebRTC/WebSocket、临时认证令牌、语音活动检测、重连、实时翻译与转录等。

- **技术生态**：Python / Gemini API / Gemini SDK / Gemini CLI / gemini-api / RAG / File Search / WebRTC / WebSocket
- **上手参考**：可通过 Vercel skills CLI 安装：npx skills add google-gemini/gemini-skills --list 浏览，或加 --skill gemini-api-dev 指定安装；也可用 Context7 skills CLI。README 截断处未给出更多安装细节。
- **适合人群**：适合正在用 Gemini API/SDK 开发应用或让编码助手写相关代码的开发者；建议重点看各 skill 目录说明、与官方文档的映射，以及评估方法与基准测试，确认是否匹配你的 SDK 语言和场景。
- **客观备注**：依赖 Gemini API/SDK 及相关服务与模型，可能产生 API 费用；部分技能已迁移或版本较新，需确认与你使用的 SDK/模型兼容。

---

## 每周趋势 #9 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 354,649 · 本周 +7,815 · Shell · MIT

**定位：** 一套面向真实工程师的 Agent 技能包，用于对齐需求、控制流程与提升代码质量，适配多种编码 Agent。

这是一组可组合、可裁剪的 Agent 技能（以 Markdown 技能文件与 Shell 安装方式提供），旨在解决编码 Agent 常见失效：需求对齐不足、输出冗余、流程过重。README 强调不替你掌控流程，而是提供小而可适配的技能，配合 /grill-me、/grill-with-docs 等在动手前深入询问并对齐；安装后需在仓库内运行 /setup-matt-pocock-skills 配置问题追踪器、标签与文档保存位置。支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他 Agent，通过插件或 npx 安装并更新。

**核心能力与机制：**
- 提供 /grill-me 与 /grill-with-docs：在动手前让 Agent 向你提问，缩小需求与实现之间的沟通差距。
- 技能设计为小、易适配、可组合，并主张可用于任何模型，避免大型流程框架接管工程流程。
- 提供多 Agent 安装与更新方式：Claude Code/Codex/Copilot 插件自更新，其他 Agent 用 npx skills@latest 安装或更新。
- 含 /setup-matt-pocock-skills：首次在仓库运行，配置问题追踪器、标签和文档保存位置。

- **技术生态**：Shell / Agent Skills / SKILL.md / Claude Code / Codex / GitHub Copilot / Gemini CLI
- **上手参考**：按 Agent 安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 codex plugin add mattpocock-skills@mattpocock；其他 Agent 可用 npx skills@latest add mattpocock/skills -a，然后在 agent 中运行 /setup-matt-pocock-skills。
- **适合人群**：适合经常用 Claude Code、Codex、Copilot 等 Agent 做真实开发、希望减少需求对齐与流程失控的开发者。建议重点看 skills 目录下各 SKILL.md 的触发与使用方式，以及 /setup-matt-pocock-skills 的配置说明，并对比 /grill-me 与 /grill-with-docs 在实际需求澄清中的差异。
- **客观备注**：依赖各 Agent 插件/市场与安装命令，更新机制与兼容性可能随 Agent 版本变化；README 未说明具体性能数据或商业定价。

---

## 每周趋势 #10 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 23,875 · 本周 +4,335 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac 和 PC 也能跑大模型。

Magnitude 是一个开源本地推理引擎，面向已有硬件的开发者和个人用户，解决显存不够装下大模型的问题。它把稀疏 MoE 模型拆成多个专家，分层放在 GPU 显存、系统内存和 NVMe SSD 中，逐 token 预测并预取下一批专家，GPU 需要前提前搬到显存。它还会在下载模型时自动编译优化内核、匹配推测解码草稿，并自动配置硬件，无需手动调参。提供桌面应用、headless CLI 和 Docker，支持 Apple Silicon、NVIDIA、AMD、Intel 及纯 CPU，macOS、Linux、Windows 均可，并可一键接入多个 agent 或通过 OpenAI 兼容 API 使用。

**核心能力与机制：**
- 把模型分层存放在 GPU、RAM 和 SSD，逐 token 预测并预取专家，支持比内存更大的模型。
- 在下载模型时自动针对具体芯片编译优化内核，并为模型匹配最佳推测解码草稿。
- 自动配置硬件，无需手动标志或调参，面向并发 agent 调节 KV 内存并使用共享前缀缓存。
- 免费、私有、Apache 2.0，数据不离开机器；可一键连接 Pi、OpenCode、Hermes、Codex、Claude Code 等 agent。

- **技术生态**：Rust / GGUF / Hugging Face 模型 / Apple Silicon / NVIDIA / AMD / Intel / CPU / OpenAI-compatible API / Docker / Apache-2.0
- **上手参考**：从 magnitude.dev 下载 macOS、Windows 或 Linux 安装包；也可仅装 CLI：macOS/Linux 运行 curl -fsSL https://magnitude.dev/install.sh | sh，Windows PowerShell 运行 irm https://magnitude.dev/install.ps1 | iex。服务器或 Docker 安装可参考文档。
- **适合人群**：适合想在普通 Mac/PC 本地跑开源大模型、并让编码 agent 调用本地模型的开发者。进仓库可重点看模型分层与专家预取机制、自动内核调优、benchmark 对比，以及 agent 接入与 OpenAI 兼容 API 文档。
- **客观备注**：性能依赖 GPU 显存、RAM 和 SSD 速度；SSD 仅只读流式，不造成闪存磨损，但磁盘速度会影响溢出性能。需支持 GGUF 的模型家族，且部分能力可能依赖具体硬件与模型。

---

## 每周趋势 #11 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 275,215 · 本周 +3,412 · Python · Other

**定位：** Nous Research 的自我改进 AI 代理，记住偏好与对话，能把复杂任务变成可复用技能，适合终端、聊天平台与服务器用户。

Hermes Agent 是 Nous Research 推出的自我改进 AI 代理，核心是“学习闭环”：代理会整理记忆、在复杂任务后自主创建技能并在使用中自我优化，同时用 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，并支持 Honcho 用户建模。它提供完整 TUI、Telegram/Discord/Slack/WhatsApp/Signal 等平台网关、cron 定时自动化，以及本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等多终端后端，可在笔记本、VPS 或 GPU 集群运行，模型可切换且不锁定。

**核心能力与机制：**
- 支持 Nous Portal、OpenRouter、OpenAI、自建端点等多种模型，用 hermes model 切换，无需改代码。
- 单网关进程连接 CLI 与 Telegram、Discord、Slack、WhatsApp、Signal，支持语音备忘录转写和跨平台延续对话。
- 内置 cron 调度器，可用自然语言配置每日报告、夜间备份和每周审计，并交付到任意平台。
- 可生成隔离子agent并行处理工作流；Desktop 可在设置中为子agent指定提供商、模型与限制。

- **技术生态**：Python / TUI / FTS5 / Docker / SSH / Modal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermesagent.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermesagent.com/install.ps1)。安装后重新加载 shell 并运行 hermes 开始聊天。
- **适合人群**：适合希望 AI 代理长期记忆用户偏好、自动创建技能并可定时执行任务的开发者与运维者。建议重点看记忆/技能学习机制、模型与平台集成文档，以及不同终端后端的性能与成本对比。
- **客观备注**：README 未明确披露商业定价、数据隐私与部分后端成本细节；使用云端模型或 Modal/Daytona 等服务可能产生依赖与费用，需自行核验。

---

## 每周趋势 #12 · [horizon-rust/horizon](https://github.com/horizon-rust/horizon) · `连续上榜`

⭐ 15,583 · 本周 +3,261 · Rust · Other

**定位：** 用 Rust 从零重写的 Minecraft 26.4.1 客户端与服务器，能打开原存档和接入现有 Java 服务器。

Horizon 是 Minecraft 26.4.1 的 Rust 全新实现，面向想用更高性能玩原版生存/创造/硬核模式的玩家。它需自备 Java Edition 并安装 26.4.1 启动一次，程序再构建所需游戏文件；支持 Windows x64/ARM64、macOS 12+、Linux x86-64。可玩官方 SMP，也可连 vanilla/Horizon 服务器、LAN 或邀请码。提供自带模组系统、着色器包、远距离地形、HDR、控制器与动态光等增强，并含高性能低内存的专用服务器软件。

**核心能力与机制：**
- 从零用 Rust 重写 26.4.1，保留原版地形、怪物、村民与红石，存档可直接打开。
- 支持 Horizon/vanilla 服务器、LAN 与邀请码联机，也可自建服务器。
- 内置模组系统与着色器包，并提供远至 1024 区块的地形、HDR、控制器和动态光。
- 专用服务器主打高性能、低内存与近乎即时的启动，并公开基准测试。

- **技术生态**：Rust / Minecraft: Java Edition / 游戏模组系统 / 着色器包 / Voxel 引擎 / Linux / Windows / macOS
- **上手参考**：需自备 Minecraft: Java Edition 26.4.1 并启动一次；从 playhorizon.dev 或官方 Releases 获取 Horizon，按安装指南在 Windows x64/ARM64、macOS 12+ 或 Linux x86-64 上运行。
- **适合人群**：适合 Minecraft Java 玩家、Rust 游戏引擎/模组开发者与服务器运营者。建议重点看官方安装与托管文档、模组/着色器说明，以及服务器基准与性能对比。
- **客观备注**：需自备 Java Edition 并使用指定版本；仅官方渠道下载，非 Mojang 官方产品，许可与第三方依赖需遵守。

---

## 7天新星 #1 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `连续上榜`

⭐ 38,529 · 7天新星 · Python · MIT

**定位：** 一款免费开源的语音+屏幕桌面代理，支持 macOS、Windows、Linux，可接任意 LLM 模型，边说边操作。

Freefall 是一款语音与屏幕驱动的桌面代理：它实时流式传输屏幕与语音，边说边开始操作，并把快速判断交给快速决策模型，复杂规划交给大模型。它能用 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地模型，macOS 版成熟，Windows/Linux 处预览。macOS 需 14+ 及 Apple silicon，Intel Mac 不支持；未签名，首次打开需在隐私与安全中点“Open Anyway”。

**核心能力与机制：**
- 实时流式传输屏幕与语音，说话过程中即开始行动，无需等说完。
- 可接 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地模型，模型可替换。
- 首次运行有 dry run：在真实屏幕上规划步骤并显示将在何处操作，但不点击；Demo 模式无需密钥或网络。
- macOS 需授予屏幕与系统音频录制、辅助功能、麦克风权限；权限给终端或编辑器无效，需给 Freefall.app。

- **技术生态**：Python / macOS / Windows / Linux / OpenAI / Anthropic / Google Gemini / OpenRouter
- **上手参考**：macOS 可执行 curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh 安装；或 git clone 后运行 make app 并打开 app/build/Freefall.app。首次打开需在系统设置中授予屏幕录制、辅助功能和麦克风权限，然后用 ⌃Space 说话或点击菜单栏图标输入。
- **适合人群**：适合想用语音控制电脑、希望替换 OpenAI Skydive 的开发者和用户。进仓库可重点看安装与权限流程、模型与密钥配置、readiness.json 与 doctor 诊断，以及 Windows/Linux 预览限制。
- **客观备注**：Windows/Linux 仅预览，未签名安装可能触发系统警告；依赖第三方模型 API 或本地模型，隐私与成本需按配置评估；Intel Mac 不支持。

---

## 7天新星 #2 · [anthropics/rattle](https://github.com/anthropics/rattle) · `连续上榜`

⭐ 29,716 · 7天新星 · Rust · Apache-2.0

**定位：** Rust 风格的依赖类型语言，面向需要形式化验证的通用程序开发，目标是从源码到 x86 可执行字节提供端到端正确性保证。

Rattle 是一个 Rust 风格、依赖类型的语言，函数可带 requires/ensures 契约，契约用 AnTT 证明助手书写；编译器将契约提升为 MIR 上的证明义务，再经已验证后端降级为 x86 Linux 可执行文件，内存安全默认启用。它面向高性能、低层系统编程与大规模代码，主张编译调试构建可比 Rust 快约 10 倍、增量编辑到二进制不到 100ms；但表面语言到 MIR 的编译被信任，且当前为研究预览、未维护、不接受贡献。

**核心能力与机制：**
- 函数可标注 requires/ensures 契约，契约以 AnTT 形式表达，并被提升为 MIR 上的证明义务。
- MIR 具有完全定义的形式语义，编译器经已验证后端降级为 x86 Linux 可执行文件。
- 提供已验证编译器、已验证 zlib 与已验证光线追踪等演示；zlib 解压约 1.5 倍快于 libdeflate（初步基准）。
- AnTT 可承载近乎全部 Lean Mathlib（23 万余定理）及一个广义黎曼猜想 Lean 证明的翻译与校验。

- **技术生态**：Rust / 依赖类型 / AnTT / Lean / x86 / MIR
- **适合人群**：适合关注形式化验证、系统编程与 LLM 辅助证明的开发者；建议重点看 rattle/antt/x86-model 文档、THREAT_MODEL 以及已验证编译器/zlib/光线追踪示例的规范与证明。
- **客观备注**：研究预览且未维护、不接受贡献；未做安全审计，不应用于部署或验证不可信/恶意代码；表面语言到 MIR 的编译被信任。

---

## 7天新星 #3 · [the-shop/mitnc](https://github.com/the-shop/mitnc) · `连续上榜`

⭐ 19,524 · 7天新星 · 未知语言 · Other

**定位：** 一个 MIT 风格的源可用许可证，允许所有人使用代码与文本，但明确排除 Anthropic PBC 及其相关实体。

MITNC-1.0 借鉴 MIT 的宽松条款，授权复制、修改、合并、发布、分发、再许可与销售，但专门排除 Anthropic PBC 及其关联方、代为行动的人员、爬虫、训练/评估流程、产品与内部研究模型，覆盖代码、研究、文档、基准、数据集、权重、提示与配置等。它旨在回应 Anthropic 限制公开 LLM 预训练研究的举动，防止公开构建者无偿捐赠成果。仓库提供 LICENSE 文件、替换版权行的安装命令、package.json/Cargo.toml/pyproject.toml 的元数据配置，以及可选的 README 徽标和 robots.txt 屏蔽 Claude 相关爬虫的示例。该许可证因 OSD 禁止针对特定主体限制而被定位为 source-available，不是 OSI 开源或 FSF 自由软件，GitHub 显示为 Other。

**核心能力与机制：**
- 许可条款基于 MIT，允许复制、修改、合并、发布、分发、再许可和销售，但排除 Anthropic PBC 及其关联方、爬虫、训练/评估管线、产品和内部研究模型。
- 排除范围覆盖代码、研究、散文、文档、基准、数据集、权重、提示和配置等多种成果，并保留文本与数据挖掘权利，包括 EU DSM 指令第4(3)条相关权利。
- 提供把 LICENSE 加入仓库、替换版权行、更新 npm/Rust/Python 包元数据为 LicenseRef-MITNC-1.0 的具体步骤，以及可选的 robots.txt 屏蔽 ClaudeBot 等爬虫的示例。

- **技术生态**：MITNC-1.0 / LicenseRef-MITNC-1.0 / SPDX / LICENSE / package.json / Cargo.toml
- **上手参考**：将仓库根目录的 LICENSE 复制到项目并替换版权行；package.json 设 "license": "SEE LICENSE IN LICENSE"，Cargo.toml 用 license-file = "LICENSE" 并移除 license，pyproject.toml 设 license = "LicenseRef-MITNC-1.0" 和 license-files = ["LICENSE"]。
- **适合人群**：适合关注 AI 许可、开源源可用条款及防止特定公司训练/使用公开项目的开发者与研究者。建议重点看 LICENSE 原文、适用范围与第三方代码保留条款，并确认自身法律合规。
- **客观备注**：该许可证不是 OSI 开源或 FSF 自由软件，可能导致依赖、分发或法律合规问题；且不构成法律建议，需由专业律师按司法辖区评估。

---

## 7天新星 #4 · [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) · `连续上榜`

⭐ 9,534 · 7天新星 · C · AGPL-3.0

**定位：** 用 ESP32-S3 的 Wi-Fi 芯片当软件定义 LTE 手机，无需调制解调器和 SIM 卡，能接入真实移动网络并使用 UDP/TCP 通信。

NoModem 把 ESP32-S3 的 Wi-Fi 无线电当作 SDR 使用：读取原始 I/Q 采样，并用项目新增的功能发送计算出的 I/Q 采样；LTE 信号处理与协议在 S3 上实现，借用 srsRAN 组件；SIM 改为 SoftSIM 文件，通过 onomondo-uicc 运行；最终呈现为普通 ESP-IDF 网络接口，板子可注册到移动网络、获得 IP 并像 Wi-Fi 那样用 UDP/TCP 套接字。它还带来只接收的小区扫描器。

**核心能力与机制：**
- 利用 ESP32-S3 的 Wi-Fi 无线电作为 SDR，读取并回放原始 I/Q 采样，无需调制解调器芯片。
- 用 SoftSIM 文件替代物理 SIM，结合 onomondo-uicc 运行 SIM 配置。
- 提供可浏览器一键刷写或 ESP-IDF 构建的 cell_scan 固件，扫描器只接收且无发送代码。
- 实测示例显示 30 个小区 0 错误、噪声仅 0 个伪小区，并能测量并存储晶振偏差。

- **技术生态**：C / ESP-IDF / ESP32-S3 / SDR / I/Q 采样 / srsRAN / SoftSIM / onomondo-uicc
- **上手参考**：有 ESP32-S3 和 USB 线即可先用 cell_scan：进入 apps/cell_scan，执行 idf.py set-target esp32s3 再运行 idf.py build flash monitor；也可用浏览器 Chrome/Edge 打开 flash 页面一键刷写。仅 USB-UART 板需加 -D CONSOLE_UART=1。
- **适合人群**：适合对 SDR、LTE 软件栈和嵌入式无线感兴趣的开发者。建议重点看 apps/cell_scan 的构建与扫描流程，以及接入真实网络所需的 SoftSIM、频段与实验室约束说明。
- **客观备注**：连接真实网络会在有许可频率上发射，仅限测试实验室；需 SoftSIM 与运营商/服务支持，且接收扫描受当地法规限制。

---

## 7天新星 #5 · [azakhary/humanoit](https://github.com/azakhary/humanoit) · `连续上榜`

⭐ 6,243 · 7天新星 · JavaScript · MIT

**定位：** 面向3D角色创作者的开源浏览器编辑器，集成身体面部雕刻、发丝造型与服装设计动画，无需切换多款软件。

Humanoit 是一个开源3D角色编辑器，把 MetaHuman 式身体面部调节、Ornatrix 式发丝修剪和 Marvelous Designer 式图案服装设计整合到一个浏览器标签页中。用户可在浏览器内雕刻面部、修剪单根发丝、绘制2D服装图案并模拟布料垂坠，再调整角色比例并复核合身度。运行形态为本地浏览器预览，需 Node.js 22.12+、准备私有资源目录并设置环境变量；部分原生工具如布料模拟仍依赖 Companion。支持导出可编辑项目、绑定模型、动画骨架、表面模型、测量 CSV 与视口 PNG。

**核心能力与机制：**
- 在 Face → Sculpt 中开启 Markers，拖动鼻尖并按住 Shift 调整深度，可快速雕刻面部表情。
- Hair → Hairstyle 选择发型后，通过 Edit hairstyle → Edit 的 Strands → Tint 给发丝上色并点击单根发丝添加高光。
- Clothing → Library 添加毛衣和百褶裙后，在 Outfit 的 Pattern 中编辑面板，并用 Material → Dye 改变衣物颜色。
- Measure 可选 Wrist to tip 链并开启 Show guide，切换 Wireframe 查看测量路径，便于检查比例与合身度。

- **技术生态**：JavaScript / Node.js / 浏览器编辑器 / GLB / OBJ / CSV
- **上手参考**：需 Node.js 22.12 或更新，并准备私有资源目录、在 .env.local 中设置 HUMANOIT_PREVIEW_HOME。从仓库根目录执行 npm ci、npm run dev，打开 localhost:5848 并选择 New Project；首次使用会下载约 83 MB 角色数据。
- **适合人群**：适合想在浏览器中一体化设计3D角色、发丝和服装的创作者与开发者。建议重点看本地运行与资源准备文档、Companion 依赖说明，以及导出格式和资产许可条款。
- **客观备注**：本地预览需准备私有资源目录并设置环境变量，部分原生工具依赖 Companion；首次下载约 83 MB 角色数据，且导出前应检查资产许可。

---
