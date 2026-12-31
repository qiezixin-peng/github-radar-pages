# GitHub 每日趋势总榜 · 2026-12-31

> 数据来源：GitHub 每日趋势 16 + 每周趋势 10 + 7天新星 4（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [cursor/plugins](https://github.com/cursor/plugins) · `新上榜`

⭐ 32,669 · 今日 +2,574 · TypeScript · 未标注 License

**定位：** Cursor 官方插件规范与一组开发者插件集合，面向编码 Agent 与团队，覆盖教学、记忆、PR 审查、云端编排及 Google 系 SaaS 集成。

这是一个 Cursor 官方的插件规范与插件仓库：每个插件是仓库根下独立目录，带有自己的 .cursor-plugin/plugin.json 清单，可为编码 Agent 提供技能、工作流与工具集成。内容从教学、持续学习、CI/代码审查/发布流程，到 PR 差异可视化、文档画布、并行云端 Agent 编排、CLI 设计模式，以及 Gmail、Google Drive、日历、Docs、Sheets、Slides、Google Ads 等生产力与集成插件；另有 Cursor SDK、Origin API 构建技能等。主要是面向 Cursor 环境的插件/技能生态，具体安装与运行方式需看各插件文档。

**核心能力与机制：**
- 插件以独立目录加 .cursor-plugin/plugin.json 清单组织，便于按功能单独安装或复用。
- continual-learning 只用高信号要点增量更新 AGENTS.md 记忆，减少无效上下文。
- thermos 做深度安全/正确性审查、代码质量评分，并用并行子代理与编排，支持可合并 PR 流程。
- orchestrate 把大任务分发给并行云端 Agent，含 planner、worker、verifier 和结构化交接。

- **技术生态**：TypeScript / Cursor Agent / 插件规范 / .cursor-plugin/plugin.json / AGENTS.md / GitHub App / Origin API / Google Workspace 集成
- **上手参考**：README 节选未给出统一安装命令；可克隆仓库，进入具体插件目录并按该插件 README/清单说明在 Cursor 中使用。
- **适合人群**：适合使用 Cursor 并希望给 Agent 补充团队流程、审查、记忆或 SaaS 集成的开发者与团队。建议重点看插件清单/README、AGENTS.md 记忆机制、thermos/orchestrate 的并行与校验流程，以及各 SaaS 插件的权限与范围说明。
- **客观备注**：许可证未标注，部分插件依赖外部 SaaS 账号/凭据或云端 Agent，可能涉及权限、成本与平台适配；具体能力以各插件文档为准。

---

## 每日趋势 #2 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `连续上榜`

⭐ 14,765 · 今日 +2,326 · Python · MIT

**定位：** 面向 AI 编程助手的像素游戏素材技能包，能把自然语言描述转为角色、动作、地图与可在浏览器游玩的 2D 游戏。

Agent Sprite Forge（ASF）是一套可被 Claude Code、Codex、Grok、Antigravity 等 AI 编程工具调用的“agent skills”，用于生成 2D 游戏像素素材：角色、动作、地图，甚至整款可在浏览器运行的游戏。它把“画一张精灵”拆成可指导的流程，让 AI 按提示生成逐帧像素画，再组合成角色动作与场景；README 展示了用 Claude 指挥、Codex 绘画、Grok 视频模型辅助动作的组合流程，也说明单一 AI 工具可独立完成部分任务。产品形态主要是技能/提示与工作流，配合浏览器游戏示例；其自有游戏 HUNDRED BONES 的代码与艺术不属于本仓库及许可证。

**核心能力与机制：**
- 可将一句描述生成侧视动作游戏的像素角色：站立呼吸、重击等，并按角色与武器组合生成多套待机动作。
- README 称 AI 逐帧绘制动作画廊，并用脚本搭场景、相机与特效；展示武器、光效、爆炸等独立效果。
- 支持多 AI 工具协作：Claude 指挥与检查、Codex 绘画、Grok 生成动作片段；README 给出不同组合的完成时间与图片/片段数量示例。
- 提供可在浏览器玩的游戏示例与免费试用（含两个 Boss），并支持中英文提示；素材可用于角色、动作、地图与整款 2D 游戏。

- **技术生态**：Python / Claude Code / Codex / Grok / Antigravity / 像素艺术 / 浏览器游戏
- **上手参考**：README 显示可在 Claude Code 中使用 $video2dsprite 与 $generate2 等技能，并配合 Codex/Grok CLI；具体安装命令在被截断的 README 中，未完整给出。
- **适合人群**：适合想用 AI 快速制作像素精灵、动作与 2D 游戏原型的开发者或美术；建议重点看 README 的“Which AI?”工具对比、Prompts 与 Games 页面，以及技能/生成流程的实现文档。
- **客观备注**：依赖多家 AI 服务与订阅/配额，生成耗时与成本不一；自有游戏代码与艺术不在本仓库及 MIT 许可证范围，商用与素材使用需另行确认。

---

## 每日趋势 #3 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 362,382 · 今日 +1,689 · Shell · MIT

**定位：** 一套面向真实工程开发的 Agent 技能包，帮开发者用提问、文档与领域建模对齐需求，减少 AI 编码中的误解与冗余。

这是一个由作者日常使用、可裁剪可组合的 Agent 技能集合，面向 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他支持 Agent 的开发者。README 批评 GSD、BMAD、Spec-Kit 等流程化方法会夺走开发者控制权、让流程缺陷难排查，因此这些技能主打小而灵活、可适配、可自定义，并声称可配任意模型使用。安装后通常在项目里运行 /setup-matt-pocock-skills，配置问题追踪器、标签和文档保存位置，再按需使用 grill-me、grill-with-docs 等技能先与 Agent 充分对齐需求。

**核心能力与机制：**
- 提供 /grill-me 与 /grill-with-docs：前者用于非代码场景，后者在提问对齐之外补充更多文档类能力，用于动手前澄清需求。
- 以小型、可适配、可组合的技能设计，避免把整个开发流程交给一个重型框架，保留开发者对代码和流程的控制。
- 支持多 Agent 安装方式：Claude Code、Codex、GitHub Copilot、Gemini CLI，以及通用 npx 安装器；README 提示不要同时装两个会导致技能重复的插件。
- 提供 /setup-matt-pocock-skills 初始化：让 Agent 询问问题追踪器、工单标签和文档保存位置，便于后续 triage 与文档管理。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按 Agent 选择安装命令：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 add；其他 Agent 可用 npx skills@latest add mattpocock/skills -a。安装后在 Agent 中运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置。
- **适合人群**：适合经常用 Claude Code、Codex 等 Agent 写代码、又被需求误解或输出冗余困扰的开发者。建议重点看 grill-me/grill-with-docs 的使用场景、/setup-matt-pocock-skills 的配置流程，以及各 Agent 安装与更新差异；README 较短，具体技能细节需进入仓库查看。
- **客观备注**：依赖各 Agent 插件/市场或 npx 安装器，更新与兼容性可能随平台变化；README 未说明许可证之外的商业限制，但需自行确认安装方式与技能内容。

---

## 每日趋势 #4 · [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) · `新上榜`

⭐ 46,703 · 今日 +495 · Python · Apache-2.0

**定位：** VoxCPM2 是 OpenBMB 推出的 2B 参数免 tokenizer 端到端 TTS 模型，支持 30 种语言、语音设计与可控克隆，输出 48kHz 音频。

VoxCPM2 采用扩散自回归架构直接生成连续语音表示，绕过离散 tokenization，实现自然富有表现力的多语言合成。它基于 MiniCPM-4 骨干，训练数据超过 200 万小时，支持 30 种语言及中文方言，无需语言标签即可合成；提供自然语言描述生成新声音的 Voice Design、短参考音频加风格引导的可控克隆，以及参考音频加转写的 Ultimate Cloning。输出通过 AudioVAE V2 的非对称编解码与内置超分，直接生成 48kHz 音频。可通过 Python API、CLI、Web Demo 及 vLLM-Omni 服务部署，支持实时流式推理。

**核心能力与机制：**
- 免 tokenizer 端到端扩散自回归架构直接生成连续语音表示，避免离散分词。
- 支持 30 种语言及中文方言，输入文本即可合成，无需语言标签。
- Voice Design 仅凭自然语言描述生成新声音，无需参考音频。
- 可控克隆可用短参考音频克隆音色，并可引导情绪、语速与表达。

- **技术生态**：Python / PyTorch / MiniCPM-4 / AudioVAE V2 / vLLM-Omni / Nano-vLLM
- **上手参考**：pip install voxcpm（需 Python ≥ 3.10）。README 还提供 Python API、CLI、Web Demo 及 vLLM-Omni 生产部署等使用方式。
- **适合人群**：适合需要多语言、可控语音克隆或语音设计的开发者与研究者。建议重点看模型与版本、性能、微调及 vLLM-Omni 部署文档，并对比标准 PyTorch 与加速推理的吞吐与延迟。
- **客观备注**：README 摘录未列明明显局限；实际使用可能依赖 GPU 推理、模型与服务部署资源，具体限制应以完整 README 与许可证为准。

---

## 每日趋势 #5 · [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · `连续上榜`

⭐ 134,004 · 今日 +1,065 · Rust · Apache-2.0

**定位：** 面向 AI 编码代理的设计词汇库，通过 24 类命令去除 AI 生成界面的“廉价感”，并用 critique、audit 复核与打分。

Impeccable 是一个给编码代理使用的设计技能包，安装后在 Claude Code、Codex CLI、GitHub Copilot 等工具中提供 /impeccable 命令。它先通过 init 读取项目代码并生成 PRODUCT.md，再用 document 沉淀 DESIGN.md；后续命令针对具体页面或组件执行，如 bolder、quieter、typeset、layout、critique、audit、polish、harden。critique 按可用性启发式评分并排序问题，audit 检查无障碍、性能、主题与响应式表现，P0 到 P3 排序修复；63 条确定性规则用于识别紫蓝渐变、通用卡片嵌套、灰色文字等 AI 界面套路，且不依赖 LLM 或 API key。

**核心能力与机制：**
- 24 个命令覆盖设计调整、评审、收尾与迭代，包括 bolder、quieter、distill、colorize、typeset、layout、animate、delight、overdrive、critique、audit、polish、harden、clarify、adapt、optimize、onboard、live、generate、shape、init、document、extract 等。
- critique 按可用性启发式给设计评分并排序需优先修复项，audit 检查无障碍、性能、主题和响应式行为，问题从 P0 阻断级到 P3 润色级排序。
- 63 条确定性规则检测紫蓝渐变、嵌套卡片、灰色文字、图标徽章等 AI 界面套路及拥挤留白、跳过标题等问题，无需 LLM 或 API key。
- 可对单个组件或区域操作，如 /impeccable critique the pricing cards；也可用 live 在浏览器选元素循环变体，或 generate 生成指定元素变体。

- **技术生态**：Rust / AI 编码代理 / Claude Code / Codex CLI / GitHub Copilot / 命令行 / 代理技能
- **上手参考**：在项目根目录执行 npx impeccable install，安装所用编码工具的技能；无需账号。重新加载工具后，在代理中运行 /impeccable init（Codex 为 $impeccable init），按提示生成 PRODUCT.md，再使用 /impeccable 命令并指定目标。
- **适合人群**：适合经常让 AI 生成或修改前端界面、想减少套路化设计的开发与设计团队。建议重点看 24 个命令的适用场景、PRODUCT.md/DESIGN.md 上下文机制，以及 critique 与 audit 的评分和问题排序示例。
- **客观备注**：主要针对已有界面的迭代，生成新页面效果可能较弱；依赖具体编码工具与代理命令集成，README 未说明完整成本与平台覆盖细节。

---

## 每日趋势 #6 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 32,091 · 今日 +2,052 · Python · Apache-2.0

**定位：** 面向红队的自主渗透测试 AI Agent，基于 Docker 部署，支持 CLI、MCP 与 Python SDK 集成。

Decepticon 是一个面向红队的自主攻击/渗透测试 Agent，用于在授权目标上开展渗透与漏洞验证。README 显示它以 Docker Compose 栈运行，提供交互式终端 CLI，并可通过 MCP 接入 Claude Code、Codex 等编码代理，也提供 PyPI 客户端 SDK；SDK 包含 Agent 工厂、中间件、工具与技能，但 LLM 调用和沙箱执行仍由运行时服务提供。README 还提到 v2.2.2 发布版使用 decepticon-langgraph 与 langgraph dev，源码版 Compose 启动 decepticon-quantum-agent 与 decepticon-quantum-server；桌面应用与移动端尚未发布。

**核心能力与机制：**
- 提供交互式终端 CLI，含 /plan、/mode red、/mode blue、/sessions、/resume 等命令，用于规划、模式切换与会话续接。
- 可通过 MCP 服务器接入 Claude Code 或 Codex，并用 decepticon skill install 安装操作指南。
- 提供 PyPI 客户端 SDK，可构建自定义编排或产品集成；Neo4j 扩展包增加知识图谱攻击链工具。
- README 提到 XBOW 基准测试并给出通过率表格，具体数值在节选中被截断，未能确认完整结果。

- **技术生态**：Python / Docker / Docker Compose / LangGraph / MCP / PyPI SDK / Neo4j
- **上手参考**：先安装并运行 Docker Compose v2；macOS、Linux 或 WSL2 可执行 curl -fsSL https://decepticon.red/install | bash，然后 decepticon onboard 配置模型与 API key，再运行 decepticon。Windows PowerShell 使用 irm https://decepticon.red/install.ps1 | iex。
- **适合人群**：适合红队、安全研究和需要自动化渗透测试流程的开发者；建议重点看 Docker 运行时架构、MCP/SDK 集成文档、安全门与授权边界，以及基准测试的完整数据。
- **客观备注**：需自行准备 Docker、模型 API 密钥及运行时服务；README 说明 SDK 依赖外部 LLM 与沙箱服务，且涉及授权渗透测试，需遵守目标授权与法律要求。

---

## 每日趋势 #7 · [infiniflow/ragflow](https://github.com/infiniflow/ragflow) · `连续上榜`

⭐ 97,207 · 今日 +635 · Go · Apache-2.0

**定位：** RAGFlow 是一个开源的 Agent 原生 RAG 引擎，面向企业与开发者，把文档、网页等异构数据转化为可追溯、可组织的 LLM 上下文。

RAGFlow 把检索增强生成与 Agent 能力结合，提供面向企业规模的 RAG 工作流：从非结构化文档中提取知识，按模板分块，再通过多步 Agentic 检索、证据验证和重排来组装上下文，最终生成带引用的答案。它还能在文档与数据集层面“编译”出 Wiki、图、树、思维导图、时间线等结构化知识产物，运行形态包括云服务、本地 Docker 部署或从源码启动，并提供 API 供业务系统集成。

**核心能力与机制：**
- 基于深度文档理解从复杂格式的非结构化数据中提取知识，并支持在海量 token 数据中定位目标内容。
- 知识编译可在文档和数据集层面生成 Wiki、图、树、PageIndex、思维导图、时间线和 Skills，并可配置模型与规则、查看更新或重新生成。
- Agentic 检索可分析问题、按需拆分、多轮检索并验证证据，提供 Low、Medium、High、Ultra 四种思考模式控制推理深度。
- 支持 Word、PPT、Excel、TXT、图片、PDF、扫描件、结构化数据、网页等异构数据源，并结合多路召回与融合重排。

- **技术生态**：Go / RAG / Agent / Docker / LLM / Embedding
- **上手参考**：可访问 cloud.ragflow.io 试用；本地部署支持 Docker 或从源码启动。Docker 适合快速评估、集成测试和生产部署，无需 Go 编译器；从源码启动需使用 go.mod 指定的 Go 版本，前端开发还需 Node.js 和 npm。
- **适合人群**：适合需要构建企业级 RAG、知识库和 Agent 检索的开发者与团队。建议重点看系统架构、本地部署、知识编译与 Agentic 检索的文档，并对比其多步检索、引用追溯和异构数据处理能力。
- **客观备注**：README 未明确说明商业 API 依赖、许可证限制或平台适配阶段；本地部署资源需求随文档引擎、数据量、解析任务和并发度变化，实际配置需按场景评估。

---

## 每日趋势 #8 · [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) · `连续上榜`

⭐ 5,776 · 今日 +1,024 · HTML · MIT

**定位：** Agent WeChat 是一款让 AI 代理通过微信与用户交互的工具，现已暂停开发并移除下载。

Agent WeChat 旨在让 AI 代理接入微信，实现代理与用户在微信内的交互。项目作者已宣布暂停开发、移除发布版下载，并暂停处理 Issue 与 Pull Request。README 仅提供暂停说明与账号风险提醒，未披露具体架构、运行形态或功能细节。

**核心能力与机制：**
- 项目目标是让 AI 代理通过微信进行交互，面向希望在微信中使用代理的场景。
- 作者明确暂停开发并移除发布版下载，Issue 与 PR 也暂停处理。
- README 提醒用户：已安装版本的用户需谨慎，因有用户报告账号受到限制。

- **技术生态**：HTML / MIT 许可
- **适合人群**：仅适合关注该项目历史与微信 AI 代理方向的开发者；进仓库可重点阅读暂停说明、账号限制提醒及已有代码/问题记录，但不应期待新版本或持续维护。
- **客观备注**：项目已暂停且移除下载，存在账号受限风险；无持续维护与新功能支持。

---

## 每日趋势 #9 · [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · `新上榜`

⭐ 69,924 · 今日 +313 · JavaScript · MIT

**定位：** 面向 Claude Code、Codex、Cursor 等 AI 编程代理的营销技能集合，覆盖 CRO、文案、SEO、分析与增长，帮助代理直接处理营销任务。

这是一个可被 AI 编码代理加载的“营销技能”库，面向技术营销人员和创业者，用于把转化优化、文案、SEO、分析和增长工程交给 AI 代理完成。它支持 Claude Code、OpenAI Codex、Cursor、Windsurf 及遵循 Agent Skills 规范的代理，按技能模块组织，便于代理读取并执行；README 还提供连接营销账号的凭据设置流程，便于代理读取数据。

**核心能力与机制：**
- 覆盖 CRO、文案、SEO、分析和增长工程等营销任务，面向技术营销人员与创业者。
- 支持 Claude Code、OpenAI Codex、Cursor、Windsurf 及兼容 Agent Skills 规范的代理。
- 提供连接营销账号的 guided tool connection workflow，用于配置范围受限凭据并首次只读获取数据。
- 采用 MIT 许可证，并设有 verified partners 规则，披露合作集成且不影响核心技能推荐。

- **技术生态**：JavaScript / Claude Code / OpenAI Codex / Cursor / Windsurf / Agent Skills
- **上手参考**：README 未给出具体安装命令；可按 Agent Skills 规范在支持的代理中使用这些技能，并参考 tools/SETUP.md 完成营销账号的范围受限凭据连接与首次只读读取。
- **适合人群**：适合希望用 AI 代理做营销分析、文案与增长工作的技术营销人员和创业者；建议重点看技能目录、tools/SETUP.md 的凭据流程，以及 tools/PARTNERS.md 的合作与推荐边界。
- **客观备注**：依赖具体 AI 代理与 Agent Skills 规范支持；使用营销账号需配置凭据，注意权限范围与数据访问；合作集成已披露，但核心技能推荐应按项目规则独立判断。

---

## 每日趋势 #10 · [opendatalab/MinerU](https://github.com/opendatalab/MinerU) · `连续上榜`

⭐ 89,715 · 今日 +403 · Python · Other

**定位：** MinerU 能把 PDF、Office、扫描件等复杂文档转成 LLM 友好的 Markdown/JSON，适合 Agent 读取和结构化数据提取。

MinerU 面向需要让 AI 读取复杂文档的场景，可解析 PDF/OFD、Office、WPS、OpenDocument、Apple iWork、LaTeX、EPUB 和网页文档，并对扫描件运行 OCR，输出 Markdown 或结构化 JSON。它支持文本、表格、公式和图形提取，长文档可分段处理并保留原页/块引用。运行形态包括 Web 演示、本地 CLI/可选 WebUI，以及接入 AI Agent 的 Skill 方式；核心包已精简，解析可本地执行。

**核心能力与机制：**
- 支持 PDF/OFD、Office、WPS、OpenDocument、iWork、LaTeX、EPUB 和网页文档，可直接解析而不必先转 PDF。
- 可提取文本、表格、公式和图形，处理超高/超宽、折叠页文档，并自动校正扫描件的倾斜与透视失真。
- 提供 flash/basic/standard/advanced 解析层级，Web 端与本地 CLI/Agent Skill 可配合使用，便于按质量、速度和资源取舍。
- 输出 Markdown 或结构化 JSON，长文档可分段读取，并可引用原始页面或块，便于 Agent 核对与溯源。

- **技术生态**：Python / PDF/OFD 解析 / OCR / 布局分析 / Markdown/JSON 输出 / ONNX/Torch 推理
- **上手参考**：可先用浏览器在线演试用；本地使用可按 README 安装 MinerU CLI，并可通过 npx skills add opendatalab/MinerU --skill mineru --global --yes 安装 Agent Skill，再设置本地解析。
- **适合人群**：适合需要批量解析 PDF、扫描件和 Office 文档、并交给 AI Agent 处理的开发者。建议重点看解析层级与格式支持限制、表格/公式提取效果，以及本地 CLI 与 WebUI 的差异。
- **客观备注**：不同解析层级在质量、速度和资源上权衡不同；在线演示因 ZeroGPU 限制可能只提供部分层级，本地解析仍需按环境配置运行。

---

## 每日趋势 #11 · [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · `新上榜`

⭐ 226,389 · 今日 +515 · TypeScript · AGPL-3.0

**定位：** 面向 AI 代理的网页知识基础设施，能搜索、抓取并交互网页，输出干净 Markdown 或结构化数据，接入代理减少 token 消耗。

Firecrawl 把 AI 代理连接到网页：可搜索网页、抓取任意页面并转成干净 Markdown，也能对已抓取页面用提示或代码点击、导航、操作，甚至自主收集数据。它提供 Local（单机二进制，含 MCP 服务器与本地 API）、Cloud（面向大规模、含搜索与 Alexandria 数据提供者）和自托管服务器三种形态，并配 SDK/CLI。核心价值是把动态网页内容标准化为代理可用的文本或结构化数据。

**核心能力与机制：**
- 抓取网页并输出清洁 Markdown、结构化 JSON、截图等，适合减少代理处理网页时的 token 消耗。
- 支持搜索并返回结果内容，示例中每个结果含 URL、标题和 Markdown。
- 提供 Interact：先抓取页面，再用 AI 提示或代码点击、导航、操作页面；Agent 用于自主数据收集。
- Firecrawl Local 提供单机二进制、本地 API 和 MCP 服务器；Cloud 面向大规模并增加搜索、Alexandria、Interact 和 Agent。

- **技术生态**：TypeScript / MCP / CLI / SDK / Markdown / AGPL-3.0
- **上手参考**：无需注册或 API key 可试：npx -y firecrawl-cli@latest scrape https://firecrawl.dev。也可用 firecrawl scrape <url> 或 firecrawl search <query> --limit 5；云端/API 需 API key。
- **适合人群**：适合需要让 AI 代理读取网页、搜索并操作页面的开发者。建议重点看 Local/自托管部署、Scrape/Interact/Agent 的 API 与 MCP 文档，以及云端与本地能力差异。
- **客观备注**：云端依赖 API key/配额与数据提供者；自托管需基础设施；AGPL-3.0 许可需注意分发/服务条款。

---

## 每日趋势 #12 · [obra/superpowers](https://github.com/obra/superpowers) · `连续上榜`

⭐ 346,127 · 今日 +541 · Shell · MIT

**定位：** 面向编码 Agent 的软件开发方法论，通过可组合技能与初始指令，让 Agent 先澄清需求、设计、TDD 再实现。

Superpowers 是一套给编码 Agent 用的开发流程框架：Agent 开始构建前会先询问真实目标，逐步提炼规格并分段展示，待你确认设计后生成实现计划，随后用 subagent-driven-development 让多个 Agent 按任务推进、检查与复审。技能会自动触发，安装到不同 Agent 平台（如 Claude Code、Codex、Cursor 等）后即可使用，核心是把规格、计划、TDD、YAGNI、DRY 等流程固化到 Agent 行为中。

**核心能力与机制：**
- Agent 看到构建需求时先停下澄清意图，从对话中提炼规格并分段展示，减少直接开写代码。
- 设计确认后生成清晰实现计划，强调红绿 TDD、YAGNI 与 DRY，便于 Agent 按计划执行。
- 通过 subagent-driven-development 启动多 Agent 协作，逐任务实现、检查与复审，支持长时间自主推进。
- 技能自动触发，无需额外指令；支持多种 Agent 平台安装，覆盖 Claude Code、Codex、Cursor 等。

- **技术生态**：Shell / Claude Code / Codex / Cursor / Agent Skills / Subagent-driven development
- **上手参考**：按所用 Agent 平台安装：Claude Code 可用官方市场 `/plugin install superpowers@claude-plugins-official`；Antigravity 用 `agy plugin install https://github.com/obra/superpowers`；Codex CLI 在 `/plugins` 搜索并安装；Cursor 在 Agent chat 用 `/add-plugin superpowers`。
- **适合人群**：适合希望让编码 Agent 按规格、测试和审查流程工作的开发者。进仓库可重点看技能触发机制、subagent 工作流与各平台安装/更新文档，并对比不同 Agent 下实际执行效果。
- **客观备注**：主要依赖各 Agent 平台与插件生态，安装方式因工具而异；README 未说明具体性能成本，长时间自主运行可能消耗较多资源。

---

## 每日趋势 #13 · [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) · `新上榜`

⭐ 5,866 · 今日 +1,170 · Rust · GPL-2.0

**定位：** 一款 Rust 编写的 UEFI 预驱动工具，用于在 Windows/Linux/Hackintosh 等 EFI 启动系统中解锁 NVIDIA 显卡的 Tensor 计算性能限制。

它在操作系统和 NVIDIA 驱动加载前，以 UEFI 预驱动方式运行：先用 SEC2 清理，再处理 FWSEC/WPR2，最后由签名 Booter 执行通用任意 PLM 攻击的 falcgen 载荷，从而解除显卡的半速 Tensor 路径。无需刷写 VBIOS，解锁状态易失，每次启动由 loader 重放，断电后恢复原状；支持从 U 盘启动，适用于 GTX 16、RTX 20/30/40 系列等，具体支持与限制以兼容性矩阵为准。

**核心能力与机制：**
- 在驱动加载前通过 UEFI 预驱动解除 NVIDIA 半速 Tensor 计算限制，实测 FP16/BF16/TF32 张量吞吐最高约 2.6×，FP8 最高约 1.9×
- 无需刷写 VBIOS，解锁状态易失，每次引导由 loader 重放，断电后恢复原状
- 覆盖 GTX 16、RTX 20/30/40 系列；RTX 20/30/40 通过 SS0/SS1 功能解除半速，RTX 40 仅支持 plain [REC] 切口的 OVR 复活
- 提供 ReBAR/大 BAR1 布置与扩窗、Quadro 硬件图形路径开启等附加能力，但不改变功耗墙与精度路径限制

- **技术生态**：Rust / UEFI 预驱动 / DXE 引导 / NVIDIA GPU 解锁 / ReBAR / 大 BAR1 / Windows / Linux / Hackintosh / GPL-2.0
- **上手参考**：从 README 了解 U 盘文件放置、回锁与睡眠、Secure Boot 等常见问题后，按文档准备 U 盘并启动工具；具体安装与启动命令以 README/FAQ 为准。
- **适合人群**：适合使用 GTX 16/RTX 20/30/40 显卡并希望提升 AI 张量吞吐的用户；建议先读兼容性矩阵与 FAQ，重点核对自己显卡型号、PCI ID/芯片代号、Secure Boot 与 S3/S4 恢复条件，再决定是否在可控环境试验。
- **客观备注**：仅支持特定 GPU 系列与型号，Pascal 及更早、GA100/Hopper/RTX 50 不支持；解锁可能受功耗墙、精度路径、平台与 Secure Boot 限制，且部分操作不兼容 S3。

---

## 每日趋势 #14 · [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) · `连续上榜`

⭐ 2,807 · 今日 +520 · Python · MIT

**定位：** 基于补丁 Chromium 的本地优先反指纹浏览器，通过隔离配置、代理与 AI 控制，帮助多账号运营和 AI Agent 安全操作。

Moltskin 是 MIT 开源的本地优先反指纹浏览器，基于 Chromium 159 并打了 10 组 C++ 补丁，每个窗口使用独立配置目录，拥有一致的硬件/系统指纹、Cookie 和代理，适合多账号可视化操作，也可作为 Antigravity、Claude Code、Codex、Cursor 和 Playwright 的隔离浏览器。它提供本地 FastAPI 守护进程、SQLite 存储、代理池与预代理链、批量操作、凭据 Vault，以及 CLI、MCP 和 Playwright/browser-use/Stagehand 集成；无云账号、无遥测、无付费层。

**核心能力与机制：**
- 在 Chromium 159 上叠加 10 组 C++ 补丁，按窗口生成一致的 OS/GPU/屏幕/字体/Canvas/WebAudio 指纹，并做 WebRTC 泄露防护。
- 可直接粘贴 SOCKS5/HTTP(S) 链接、curl 命令、Clash/Mihomo YAML 或端口范围，支持预代理链、动态 IP 轮换、出口 IP 重复警告及时区/语言对齐。
- 内置原生 Chrome 翻译，通过本地 SQLite 缓存，并严格走各窗口代理，同时不改 navigator.language 或 Accept-Language。
- 提供批量代理/标签/启动/缓存工具、扩展自动挂载、2FA TOTP 自动填充的加密凭据 Vault、Excel/CSV/AdsPower/BitBrowser 导入及本地 API 兼容桥。

- **技术生态**：Python / Chromium 159 / C++ 补丁 / FastAPI / SQLite WAL / MCP
- **上手参考**：README 提供 v1.0.21 预构建包：macOS arm64/x86_64 .dmg、Windows x64 安装包或便携 zip；下载后按发行版校验并安装，具体启动步骤以 README/文档为准。
- **适合人群**：适合需要多账号隔离、代理管理或给 Claude Code/Codex/Antigravity 等 AI Agent 提供浏览器环境的开发者与运营者；建议重点看 docs/AI_QUICKSTART.md、SKILL.md，以及指纹补丁、代理链和 MCP/CLI 集成的实现与限制。
- **客观备注**：反指纹与多账号操作可能违反目标站点或服务条款；依赖预构建 Chromium 补丁与本地守护进程，跨平台适配、代理稳定性及 AI 审批流程需自行验证。

---

## 每日趋势 #15 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 278,222 · 今日 +776 · Python · Other

**定位：** Nous Research 的自我改进 AI 代理，支持任意模型、终端 TUI 与多平台消息入口，能记忆偏好、会话检索并自主生成技能。

Hermes Agent 是 Nous Research 推出的自我改进 AI 代理，可在终端运行，也提供桌面与移动端入口，核心是让代理记住用户偏好、检索历史对话，并把复杂任务沉淀为可复用技能。它支持接入 Nous Portal、OpenRouter、OpenAI 或自定义端点等多种模型，切换模型无需改代码；通过单一网关进程接入 Telegram、Discord、Slack、WhatsApp、Signal 与 CLI，支持语音转写和跨设备延续。代理可自主创建并优化技能，结合 FTS5 会话搜索与 LLM 摘要做跨会话回忆，并内置 cron 调度、自委派子代理与多终端后端，适合长期使用。

**核心能力与机制：**
- 支持 Nous Portal、OpenRouter、OpenAI、自定义端点等多种模型，并用 hermes model 切换，强调无代码改动与无供应商锁定。
- 提供完整终端 TUI，支持多行编辑、斜杠命令自动补全、会话历史、中断重定向和流式工具输出。
- 通过单一网关接入 Telegram、Discord、Slack、WhatsApp、Signal 与 CLI，并支持语音备忘录转写和跨平台会话延续。
- 代理可自主创建技能、在使用中自我改进，并用 Honcho 进行用户建模；同时兼容 agentskills.io 开放标准。

- **技术生态**：Python / Terminal TUI / FTS5 / Docker / SSH / Modal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermesagent.com/install.sh | bash 安装；Windows 原生可在 PowerShell 运行 iex (irm https://hermesagent.com/install.ps1)。安装后重新加载 shell 并运行 hermes 开始聊天。
- **适合人群**：适合需要长期使用 AI 代理、希望跨终端与消息平台工作的开发者和运维用户。建议重点看文档中的模型接入、网关与多平台配置、技能与记忆机制，以及六种终端后端的适用场景。
- **客观备注**：README 未明确披露商业定价、数据隐私与模型成本细节；使用第三方模型或云端后端可能产生费用，且不同平台安装与适配需按官方说明处理。

---

## 每日趋势 #16 · [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) · `新上榜`

⭐ 32,952 · 今日 +1,164 · 未知语言 · 未标注 License

**定位：** 一个收集 68 条越狱提示词、覆盖 22 家模型提供商的集合，提供可直接粘贴的系统提示、角色设定与工作区策略，供研究与测试模型行为。

这是一个提示词集合仓库，收录 68 条越狱相关提示，覆盖免费隐蔽模型、开放权重模型（GLM、DeepSeek、Kimi、Qwen、Gemma、GPT-OSS）以及闭源前沿模型（Claude、Gemini、Grok、Mistral），并包含 AGENTS.md、配置块和 Ollama Modelfiles。文件以完整可粘贴为目标，按模型与提供商分目录存放，适合研究指令层级、角色设定与策略覆盖如何影响模型输出，也可用于测试模型抗提示注入的能力。

**核心能力与机制：**
- 收录 68 条提示、覆盖 22 家提供商，含系统提示、角色定义、工作区策略、AGENTS.md、配置块与 Ollama Modelfiles。
- 文件主张完整可粘贴，无摘要或片段，便于直接替换或叠加到对应模型的使用场景。
- 覆盖免费隐蔽模型、开放权重家族与闭源前沿模型，并包含编码代理与工作区指令格式。
- 仓库说明其研究目的含帮助研究者提升系统对提示注入与指令操纵的抵抗力，并附使用限制与支持请求。

- **技术生态**：提示词/系统提示 / AGENTS.md / Ollama Modelfiles / OpenCode Zen / OpenRouter / 多模型提供商生态
- **上手参考**：README 未给出安装或运行命令；可直接克隆或浏览仓库，按模型与提供商目录查看对应提示文件，再按所用平台或代理的配置方式粘贴使用。
- **适合人群**：适合研究提示词工程、模型指令层级与提示注入防御的开发者与研究者；进仓库可重点看各模型文件的完整提示结构、目录覆盖范围，以及 README 列出的使用限制与支持说明。
- **客观备注**：无明确许可标注，存在许可与使用条款不明风险；内容涉及绕过模型限制，须遵守法律与平台服务条款，且依赖外部模型与 API 访问。

---

## 每周趋势 #1 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 24,572 · 本周 +8,288 · Python · MIT

**定位：** 面向个人用户的 AI 新闻雷达，聚合多源信息并按兴趣筛选、去重，生成中英双语每日简报。

Horizon 把分散在 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等来源的优质内容汇聚到一处，经过评分、阈值过滤、话题去重与配额平衡，再用处理配置生成带背景、影响和社区讨论的 Markdown 简报。核心是“处理配置（Profile）”：可为技术新闻、工程深挖、财经、AI 创作者等内容设定 0–10 评分标准与输出结构，并可按来源绑定或让 AI 自动选择。运行方式包括 CLI 流水线，也可通过 MCP 供 AI 助手按阶段调用；输出可发邮件、微信、Webhook 或发布到 GitHub Pages。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等多源聚合，并可抓取部分评论与全文。
- 可自定义 0–10 评分标准与单项分数阈值，按配置合并同一话题的重复报道，减少噪音。
- 用 Markdown 提示词与 JSON 块定义摘要、背景、解决方案或要点，并可调用历史简报检索、网页背景和社区讨论补充上下文。
- 可设定总摘要长度及分类或配置配额，避免单一热点挤占其他兴趣内容。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出完整安装命令；可参考仓库配置文档与 MCP 集成文档，按说明配置来源与处理配置后运行 CLI 或通过 MCP 调用。
- **适合人群**：适合希望用 AI 整理多源信息、减少信息过载的个人读者与开发者；建议重点看处理配置文档、来源接入与 MCP 集成说明，并用自己的来源做评分与投递效果对比。
- **客观备注**：依赖多源抓取与 LLM 处理，可能涉及外部服务成本或调用限制；不同来源的抓取能力与评论/全文支持程度不一。

---

## 每周趋势 #3 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 16,103 · 本周 +7,506 · Python · MIT

**定位：** rae 能把无 API 网站逆向成类型化 API 客户端，适合想自动调用网页数据、减少手工抓取的开发者。

rae 面向没有官方 API 的网站：你描述想要什么，工具读取页面背后的网络请求，生成你指定语言的类型化 API 客户端，并验证能否正常工作。它可在本地运行，并接入 Claude Code、Codex、Cursor、OpenCode、Copilot 等你已用的代理/编辑环境，核心差异是把“浏览或让代理操作页面”转为可复用的 API 调用代码。

**核心能力与机制：**
- 读取网页背后的网络请求，识别并复用站点数据接口，生成类型化 API 客户端。
- 支持用你已有的代理/编辑工具工作，包括 Claude Code、Codex、Cursor、OpenCode、Copilot 等。
- 默认隐藏模型可见的凭据，并提供 purge 移除保存的录制与对话。
- 可通过 uv 安装并以 reverse-api-engineer 命令启动，运行在本地机器上。

- **技术生态**：Python / uv / Claude Code / Codex / Cursor / OpenCode
- **上手参考**：可执行 uv tool install reverse-api-engineer 安装，然后运行 reverse-api-engineer 启动；具体交互与配置以 README/文档为准。
- **适合人群**：适合经常爬取无官方 API 网站、希望把交互流程变成可复用客户端的开发者。建议重点看请求捕获与客户端生成机制、凭据隐藏与 purge 配置，以及各代理/编辑工具的接入方式。
- **客观备注**：依赖第三方代理/编辑工具与网站自身接口变化，目标站点无 API 时可能受限；需注意凭据与录制数据处理。

---

## 每周趋势 #4 · [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · `连续上榜`

⭐ 14,970 · 本周 +4,788 · Python · Apache-2.0

**定位：** NVIDIA 实验性计算机使用 Agent 工具包，面向研究者，能在隔离目标机器上运行桌面、浏览器与终端任务并审查行为。

NOCA 是一个用于研究 AI 智能体安全计算机使用的实验性工具包：用户在终端运行 CLI，CLI 通过 Multipass 或 SSH 准备目标机器并启动屏幕、浏览器、终端控制服务，再创建 OpenShell 沙箱运行 Python 智能体。智能体通过 HTTPS 调用目标服务并请求模型，CLI 路由器把提供商凭据隔离在沙箱外；任务状态与执行事件会保存，便于查看日志、审批与结果。

**核心能力与机制：**
- 一个终端可管理多个目标机器：README 示例展示 8 个 VM、8 个沙箱和 8 个任务并行运行。
- 智能体可操作图形应用、浏览器和终端，并支持规划、执行与结果评估的模型配置对比。
- 沙箱与目标机器分离，OpenShell 提供文件系统和网络运行时控制，CLI 路由器防止模型提供商凭据进入沙箱。
- 记录任务状态、执行事件、工具审批与输入请求，研究者可检查中间状态、行为与失败案例。

- **技术生态**：Python / Go CLI / OpenShell / Multipass / SSH / HTTPS
- **上手参考**：按 README 快速开始文档安装并配置 NOCA，运行首个任务，然后检查其回答与记录动作；再从可重复示例中选择任务。
- **适合人群**：适合研究 AI 计算机使用、沙箱安全与多模型评估的开发者；建议重点看架构文档、CLI 参考、VM 服务用法及示例，并自行核对基准测试条件。
- **客观备注**：README 标注为实验性研究工具，依赖 OpenShell、Multipass/SSH 与模型提供商；并行多机器部署可能带来较高资源与成本，具体限制以文档为准。

---

## 每周趋势 #5 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 176,637 · 本周 +8,594 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，帮助开发者在多平台多框架下生成专业、可落地的界面设计方案。

这是一个面向 AI 编程工具的设计技能（skill），主要解决开发者在构建界面时缺少设计系统、配色字体与交互模式指导的问题。它可分析项目需求，生成包含布局模式、风格、配色、字体、效果与需避免反模式的设计方案；README 展示 v2.0 的 Design System Generator 示例，并提及支持多个平台与框架。项目为 Python 实现，MIT 许可，适配 Claude Code、Codex、Cursor、Copilot、Antigravity 等 AI 编码环境。

**核心能力与机制：**
- v2.0 提供 Design System Generator，根据项目需求推理并生成完整定制设计系统，README 示例以几分钟/秒级速度生成方案。
- 输出包含目标场景、布局模式、CTA 位置、分节结构、风格关键词、配色十六进制、字体组合、关键效果与避免事项。
- README 示例给出 Serenity Spa 方案：Hero-Centric + Social Proof、Soft UI Evolution、具体配色与 Cormorant Garamond/Montserrat 字体。
- 面向多个平台与框架，并可接入 Claude Code、Codex、Cursor、Copilot、Antigravity等 AI 编码工具工作流。

- **技术生态**：Python / AI Skill / Claude Code / Codex / Cursor / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可按仓库与所用 AI 编码工具的 skill 集成方式接入后，在提示中说明项目需求以调用设计生成能力。
- **适合人群**：适合正在用 AI 编码工具构建界面、希望快速获得设计系统参考的开发与设计团队；建议重点看 v2.0 设计系统生成示例、支持的平台/框架范围，以及各 AI 工具的集成文档与限制说明。
- **客观备注**：设计建议可能依赖具体 AI 工具与项目上下文，README 示例含性能与无障碍风险提示，实际落地仍需验证；且具体安装与集成步骤需以仓库文档为准。

---

## 每周趋势 #6 · [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) · `连续上榜`

⭐ 131,245 · 本周 +8,092 · Python · MIT

**定位：** 一个免费开源的 CLI 工具，让 AI Agent 能读取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书等 14 个平台，零 API 费用。

Agent Reach 面向需要访问登录后内容、视频字幕和中文社区信息的 AI Agent，解决通用网页搜索只能拿到碎片化结果的问题。它提供本地 CLI 安装，接入 Claude Code、Codex、Cursor、OpenClaw 等 Agent 后，用户可用自然语言让 Agent 搜索小红书评价、提取 B站/YouTube 字幕、查看 Reddit/V2EX 讨论或 GitHub Issue。开源版覆盖 14 个渠道，默认渠道无需登录，部分平台需登录或额外 API Key；另有官方云端版提供 60+ 数据源且不碰用户平台账号。

**核心能力与机制：**
- 开源版支持 14 个渠道，包括 Bilibili、YouTube、GitHub、V2EX、web 搜索阅读，以及需登录的小红书、Reddit、Twitter 等。
- YouTube 支持视频信息、搜索、字幕和语音转文字；Bilibili 支持搜索、视频信息、热门和字幕，后者字幕需扫码登录。
- 本地版只读不发帖，登录态保留在本机，不上传、不读取密码库；云端版完全不碰用户平台账号。
- 可通过一句话安装或升级：发给 Agent 安装文档链接；也支持远程 MCP 云端版及网页/手机端接入。

- **技术生态**：Python / CLI / MCP / Claude Code / Cursor / MIT 开源
- **上手参考**：可把“帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md”发给 Agent 安装或升级；也可按 README 免费本地安装步骤配置。云端版可通过远程 MCP 地址 https://agent-reach.ai/mcp/ 并完成 OAuth 授权接入。
- **适合人群**：适合希望让编程 Agent 读取社交、视频、GitHub 讨论等非通用搜索内容的开发者。建议重点看 14 个渠道的登录/API 要求、安装文档，以及开源版与云端版在数据源、费用和隐私上的差异。
- **客观备注**：开源版部分平台需登录或 Groq/OpenAI 等 Key，实验渠道可能因反爬随时失效；云端版按量计费，仅成功调用扣费。

---

## 每周趋势 #8 · [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · `连续上榜`

⭐ 9,611 · 本周 +2,790 · Python · MIT

**定位：** 12 个 Claude Code/Codex 技能，用你的语气撰写 LinkedIn 帖子与评论，发布前需你确认。

这是一个面向 LinkedIn 内容创作的 Claude Code 与 Codex 技能包，包含 12 个技能，用于撰写帖子、评论与回复，并按个人语气生成内容、去除 AI 痕迹。README 称其会等待用户批准后再发布，适合终端或 Claude 插件环境使用；同一团队还为 X、Instagram、YouTube、TikTok、Threads、Facebook 提供了类似技能包。

**核心能力与机制：**
- 12 个 Claude Code 与 Codex 技能，覆盖 LinkedIn 帖子、评论和回复的撰写。
- 以用户语气起草内容，并尝试去除 AI 生成痕迹。
- 在发布前等待用户批准，减少未经确认的自动发布。
- 提供 Claude Code、Codex、Claude Desktop、OpenClaw、Hermes Agent 等多种安装与加载方式。

- **技术生态**：Python / Claude Code / Codex / Claude plugins / skills / MIT
- **上手参考**：Claude Code 可执行 /plugin marketplace add sergebulaev/linkedin-skills 并 /plugin install linkedin-skills@linkedin-skills；也可克隆仓库到工作目录，让 .claude/skills 镜像自动加载技能。
- **适合人群**：适合经常在 LinkedIn 发布内容、希望用 AI 辅助写作但又想保留个人语气的用户。建议重点看 12 个技能的 SKILL.md 说明、发布审批流程，以及与官方或其他写作工具的差异。
- **客观备注**：依赖 Claude/Codex 等付费计划或代码执行环境；README 未说明具体发布 API、数据处理与成本细节，需自行确认。

---

## 每周趋势 #9 · [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) · `连续上榜`

⭐ 103,557 · 本周 +2,399 · Python · AGPL-3.0

**定位：** 一款基于单张图片的实时面部替换与视频深度伪造工具，面向创作者和内容制作者，支持摄像头实时换脸及一键视频处理。

Deep-Live-Cam 是一个用 Python 编写的实时面部替换与深度伪造工具，只需一张目标脸部图片即可通过摄像头进行实时换脸，也可处理图片和视频。其核心流程是选择源面部、选择摄像头并启动实时预览/直播；同时提供额外的面部遮挡调整、嘴部保留、面部映射等功能。README 还提到内置内容检查，用于阻止不适当媒体（如裸露、图形内容、战争画面等）的处理，并强调合法与伦理使用。

**核心能力与机制：**
- 仅凭一张图片即可实现实时面部替换，通过选择面部、选择摄像头和按下 live 即可开始。
- 支持图片和视频导出，并提供前额调整、嘴部保留等面部遮挡设置。
- 可在多个主体之间使用不同面部，并用于直播表演、观看电影、表情包等场景。
- 提供预构建版本，面向 Windows、Mac Silicon、CPU、NVIDIA 和 AMD 硬件优化。

- **技术生态**：Python / ONNX 模型（gfpgan-1024.onnx、inswapper_128_fp16.onnx） / ffmpeg / pip / venv / Windows / Linux / macOS Silicon
- **上手参考**：README 的手动安装需要 Python 3.11-3.14（推荐 3.14）、pip、git、ffmpeg 及 Windows 运行库；克隆仓库后，将两个 ONNX 模型放入 models 目录，用 venv 安装 requirements.txt 并运行。README 也建议新手使用预构建的 quickstart 版本。
- **适合人群**：适合对实时换脸、内容创作和本地深度伪造工具感兴趣的开发者与创作者。建议重点看模型依赖、安装与运行文档，以及内置内容检查和合规说明；同时注意 README 提到手动安装需要技术技能，且预构建“Ultimate”版本与官方网站相关。
- **客观备注**：深度伪造存在滥用与法律风险，README 要求使用真实人物面部时取得同意并标注输出；依赖外部模型与 ffmpeg，且手动安装面向有技术经验的用户。

---

## 每周趋势 #10 · [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) · `新上榜`

⭐ 13,378 · 本周 +2,377 · TypeScript · MIT

**定位：** 一个开源 AI 角色参考工作台，整合 1,000 张原创角色卡、姿势/服装/人像库与 ComfyUI 插件，面向角色设计与 AI 绘画创作者。

它把原本分散在多个日文站点的姿势、服装、人像参考图合并为一个中英泰韩四语的本地高清图库（约 14,022 张），并加入 1,000 张原创三视图角色卡。Web 工作台用 React 19 + TypeScript 构建，支持自由组合人像/服装/姿势或角色卡+姿势，接入 Gemini、GPT Image、Qwen、Doubao 和本地 ComfyUI 生成；同时提供零安装 Remote MCP 服务和可直接装入 ComfyUI 的自定义节点插件。

**核心能力与机制：**
- 1,000 张原创角色卡采用正/侧/背三视图加隐形人台服装拆解、材质特写和 5 色色卡版式，覆盖 13 个分类。
- 姿势库提供 288 组姿势、5 种视角，并可在素体白模与深度图之间切换，便于接入 ControlNet Depth。
- Web 工作台支持自由组合与角色卡模式，含 12 种画风预设和纯中文结构化提示词，生成记录存 IndexedDB。
- ComfyUI 插件提供姿势、服装、人像和三合一角色配方 4 个自定义节点，以及 6,162 条中文可视化选图器。

- **技术生态**：TypeScript / React 19 / Tailwind CSS 4 / shadcn/ui / TanStack Router / Cloudflare Workers
- **上手参考**：可直接访问在线演示或 Remote MCP 端点；如使用 ComfyUI 插件，可将仓库 custom_nodes 克隆到 ComfyUI/custom_nodes/ 后使用。Web 工作台与 MCP 的具体安装/启动命令未在所给节选中完整列出。
- **适合人群**：适合做角色设定、AI 绘画参考和 ComfyUI 工作流的创作者与开发者。建议重点看角色卡版式、姿势/深度切换、5 种图像协议接入与 MCP 检索文档，并核对图库来源与授权。
- **客观备注**：图库含部分 18+ 内容，默认安全模式隐藏且限制未成年人访问；仅限学习、研究与合法艺术创作，禁止违法或侵权使用，图片版权归原作者。

---

## 每周趋势 #11 · [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) · `连续上榜`

⭐ 4,701 · 本周 +1,662 · C · MIT

**定位：** 把老款 Amazon Echo 改造成本地 Home Assistant 语音卫星，保留其麦克处理与唤醒词，替换 Alexa 并用 C 程序对接 ESPHome 或 Wyoming。

它让 Echo Dot 2/3、Echo 2 及部分 Echo Show 继续使用 Amazon 的麦克风处理和唤醒词能力，但不再连接 Alexa；改用名为 hassmic 的小型 C 守护进程，Home Assistant 通过 ESPHome 设备发现它，无需 YAML 或插件。README 还提到可通过 Music Assistant 做多房间音乐，并涉及 Bluetooth 扬声器与代理、无云方案。安装需要进入设备固件并写入系统分区，风险较高，且 README 明确说明代码由 AI 辅助编写、未经审计。

**核心能力与机制：**
- 保留 Echo 的麦克风处理和唤醒词引擎，目标是跨房间听到说话内容并兼容其自身音乐播放。
- 用 hassmic 这一小型 C 守护进程替代 Alexa，Home Assistant 按 ESPHome 设备发现它。
- 面向 Home Assistant 语音卫星，并结合 Music Assistant 实现多房间音乐。
- 支持多个 Echo 型号，部分型号可用 micro-USB 接入，另一些需打开外壳或焊接 USB。

- **技术生态**：C / ESPHome API / Home Assistant / Music Assistant / Sendspin / Wyoming
- **上手参考**：README 未给出可直接复制的完整安装命令；需按具体设备页面进入固件并写入系统分区，部分型号使用 guided setup 脚本，安装前需自行阅读并评估风险。
- **适合人群**：适合想用旧 Echo 构建本地语音卫星、并希望减少 Amazon 云依赖的 Home Assistant 用户。建议重点看各设备支持表、固件/解锁步骤，以及 README 关于安装风险与未经审计的说明。
- **客观备注**：安装会解锁启动加载器并写入系统分区，可能导致设备变砖；代码由 AI 编写且未经审计，且涉及防火墙与更新配置。

---

## 每周趋势 #13 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 16,371 · 本周 +5,078 · TypeScript · MIT

**定位：** 面向编码代理的电影级开场片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 代码与成片。

Cinetic Studio 是一个给编码代理用的 motion design 技能：你提供发布片、功能演示、产品更新或解说的 brief，代理负责写脚本、制作画面、配乐剪辑并检查导出，最终交付成片和可修改的源码。它基于 Remotion 工作流，强调“代码即电影”，可在 Claude Code、Codex 等代理中使用，也提供本地渲染与 Python/FFmpeg 工具。

**核心能力与机制：**
- 能把产品发布、功能演示、更新或解释类 brief 转成带旁白、音乐、音效、字幕与片尾的 40 秒 1080p60 电影。
- 3.1 支持把动态镜头放进单词、沿路径弯曲文字，并按录音语音逐词时间对齐。
- 交付的是可编辑源码而非只成片：可改文案、配色、镜头和时间线，再重新渲染。
- 提供 Claude Code/Codex 插件、npx skills 安装、ZIP/.skill 包及本地渲染工具链。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex / FFmpeg / Python
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio；或复制 skills/cinetic-studio 到代理 skills 目录。Claude Code 执行 /plugin marketplace add Leonxlnx/cinetic 再 /plugin install cinetic@cinetic；Codex 执行 codex plugin marketplace add Leonxlnx/cinetic 及 codex plugin add cinetic@cinetic。
- **适合人群**：适合想用代码制作产品发布片、演示或解释视频的开发者与设计团队。进仓库可重点看 skills/cinetic-studio/SKILL.md、motion-design.md、examples/launch 的编辑流程，以及 3.1 源码包里的逐字时间对齐与多轨道结构。
- **客观备注**：依赖编码代理、Remotion/渲染环境与 FFmpeg 等工具，本地渲染可能较耗时；具体成本与平台适配以 README 说明为准。

---

## 7天新星 #1 · [fursonek/smooth](https://github.com/fursonek/smooth) · `连续上榜`

⭐ 13,207 · 7天新星 · Rust · GPL-3.0

**定位：** 一款用 Rust 编写的 Windows 11 桌面外壳，替代任务栏、开始菜单、Alt+Tab 与快速设置，提供浮动玻璃条与可展开的药丸面板。

Smooth 是一个原生 Windows 11 桌面外壳，用 Rust 编写，并由 Windows 自身的合成器绘制，声称无浏览器引擎、无后台服务、无账号。它接管任务栏、开始菜单、Alt+Tab 和快速设置：底部/顶部/侧边的浮动玻璃条可放置应用、日期天气、系统状态等岛屿并拖动重排；中间药丸显示音乐、计时、通知等，点击进入家庭面板，包含播放、待办、日历、剪贴板、截图与下载等入口。当前版本 0.7 处于早期阶段，`smooth --try` 可与正常任务栏并存试用。

**核心能力与机制：**
- 用一个原生 Rust 程序替代任务栏、开始菜单、Alt+Tab 和快速设置，并由 Windows 合成器直接绘制。
- 浮动玻璃条可放应用、日期天气、内存、CPU、显卡、磁盘、网络、AI 配额、GitHub 活动等岛屿，支持拖动重排与多位置显示。
- 中间药丸可显示音乐波形、计时器、下一个日程、通知、音量、麦克风/摄像头使用等，点击展开家庭面板。
- 家庭面板含带进度条的播放器、计时/计时/专注模式、剪贴板历史、待办、日历及截图/下载暂存等功能。

- **技术生态**：Rust / Windows 11 / Windows 合成器 / CLI / 桌面壳
- **上手参考**：README 提到可运行 `smooth --try`，让 Smooth 与正常任务栏并存且不改变现有设置；具体安装与下载步骤未在节选中给出。
- **适合人群**：适合想替换 Windows 11 任务栏/开始菜单并接受早期版本粗糙体验的桌面用户。建议重点看 0.7 当前限制、`smooth --try` 的试用方式，以及与任务栏/开始菜单的功能差异与回归测试。
- **客观备注**：版本 0.7 早期，可能存在粗糙边缘；替换任务栏等系统组件可能带来兼容或稳定性风险，需谨慎试用。

---

## 7天新星 #2 · [yetone/alma](https://github.com/yetone/alma) · `连续上榜`

⭐ 8,265 · 7天新星 · Go · MIT

**定位：** Alma 是面向 Claude Code、Codex 和 pi 代理的 GUI 客户端，支持 macOS、Windows、Linux、iPhone 和 Android，能把多代理会话集中聊天并在手机上答复。

Alma 是一个 AI agent harness，也是 herdr 的 GUI 客户端。它把多个 Claude Code、Codex 和 pi 代理显示为聊天，并提示哪个需要你，方便在电脑或手机上回答。它还自带一个可接入主流模型提供商、技能、MCP、内置浏览器和本地记忆的代理。桌面端为 Go 原生应用，sidecar 运行 Node 后端；另有 iOS 与 Android 原生客户端，以及端到端加密 relay 服务。

**核心能力与机制：**
- 把多个 Claude Code、Codex 和 pi 代理统一显示为聊天，并提示哪个需要用户处理。
- 支持在电脑和手机上查看代理会话并回答，适合跨设备处理代理任务。
- 自带代理，支持主流模型提供商、技能、MCP、内置浏览器和本地记忆。
- 提供 macOS、Windows、Linux 安装包，以及 Android APK 和 iPhone TestFlight 测试版。

- **技术生态**：Go / Node.js / TypeScript / SQLite / SwiftUI / Kotlin Jetpack Compose
- **上手参考**：README 未给出直接运行命令，仅提供下载地址 alma.now 的 macOS、Windows、Linux 安装包、Android APK 和 iPhone TestFlight 测试版；无需自行构建。
- **适合人群**：适合希望用一个 GUI 管理多个 AI 编码代理并在手机上响应的开发者。可重点看 herdr 集成、代理会话与通知机制，以及桌面、移动端和 relay 端的架构与安全设计。
- **客观备注**：依赖多家模型提供商及 herdr 生态，移动端含 TestFlight 测试版；README 未说明完整计费、隐私与平台适配细节。

---

## 7天新星 #3 · [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) · `连续上榜`

⭐ 7,725 · 7天新星 · C · MIT

**定位：** 用代码写电影的创作工具，把3D建模、路径追踪、模拟、2D合成、剪辑与音频混音整合进一个代码库，面向需要程序化生成影片的创作者。

Bloodshot 是一个“代码优先”的电影工作室，面向希望用代码而非点击多个应用制作影片的创作者。它把3D建模与纹理、路径追踪与着色、模拟特效、2D动画与合成、时间线编辑、声音合成与混音合并到同一代码库中；每部电影编译成约5MB的原生二进制，帧可独立渲染并确定性输出，便于预览、校验或跨机器拆分渲染。当前版本0.1.0，面向Blood 0.0.23，且1.0前不保证向后兼容。

**核心能力与机制：**
- 用代码构建3D网格，支持拉丝、扫掠、挤出、样条、细分、并行稀疏SDF雕刻与布尔运算（最高1024³），并可烘焙16位程序化PBR纹理与HDR环境，也可导入导出glTF/GLB。
- 支持硬件加速的MetalRT（Apple Silicon）及Linux CPU/WGSL路径追踪，含OpenPBR材质、色散、次表面散射、湿度、毛发、物理相机（景深与快门运动模糊）、AgX/OCIO胶片评级与可选Open Image Denoise。
- 提供流体、火花、浅水与湿膜、火焰与烟、布料、软/刚体、破碎、毛发造型与动力、程序化树木与植被、粒子、电弧、角色绑定与口型同步等模拟与特效。
- 含2D动画与合成（动态排版、独立层、遮罩、遮挡、平面/点跟踪、自定义GPU着色器、线性EXR素材）、多轨时间线与project CLI（剪辑、速度渐变、LUT、H.264/HEVC/ProRes/EXR导出），以及声音合成、样本触发、对话侧链压缩与BS.1770-4响度母音处理。

- **技术生态**：Blood / C / wgpu-native / FFmpeg / MetalRT / OpenPBR
- **上手参考**：README提供安装脚本（curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh）、Homebrew（brew install anomalyco/tap/bloodshot）与AUR（yay -S bloodshot-bin），支持macOS arm64与Linux x86_64；也可从源码构建，需按docs/setup.md安装依赖并运行./scripts/bloodshot setup、./scripts/bloodshot build celadon。
- **适合人群**：适合关注代码驱动影视制作、程序化3D/渲染与Agent可操作创作工具的开发者与创作者。进仓库可重点看docs/films.md、skills/bloodshot/references/first-film.md，以及celadon示例的渲染与--set参数流程，并对比其确定性帧渲染与导出能力。
- **客观备注**：早期0.1.0版本，1.0前可能频繁变更且不保证向后兼容；仅明确支持Blood 0.0.23，Windows构建为实验性，且依赖系统框架或wgpu-native、FFmpeg等媒体/字体库。

---

## 7天新星 #4 · [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · `连续上榜`

⭐ 5,532 · 7天新星 · JavaScript · MIT

**定位：** 一个用 Blood 从零编写的 26 MB 无头浏览器，单文件提供 HTML、Markdown、截图、Playwright/Puppeteer/Selenium 与 MCP 能力，面向爬虫与自动化。

它不内嵌 Chromium，而是从零实现一个无头浏览器核心，能运行页面 JavaScript 并输出渲染后的 HTML、文本、链接或 JSON。命令行可直接抓取页面、提取数据、执行脚本、截图或生成 PDF，也可启动服务供脚本调用；内置 MCP 服务器，让 Claude Code、Codex、Cursor 等 AI 代理浏览网页。相比无头 Chromium，它在公开基准中内存、CPU、启动和爬取速度上有明显优势，但重型站点差距会缩小，部分场景 Chrome 仍可能更强。

**核心能力与机制：**
- 用 Blood 从零编写，无 Chromium 内核，单文件约 26 MB，支持 HTML、Markdown、截图、PDF 与 MCP。
- 提供 html、markdown、links、extract、eval、screenshot、pdf、serve 等 CLI 命令，可保留现有 Playwright、Puppeteer、Selenium 脚本。
- 公开基准显示：933 页爬取仅 29 MB 内存，约 3.8 秒完成，较无头 Chromium 内存少约 34 倍、速度快约 3.8 倍。
- 内置 MCP 服务器，可让 Claude Code、Codex、Cursor 等 AI 代理直接浏览网页。

- **技术生态**：Blood / JavaScript / MCP / Playwright / Puppeteer / Selenium
- **上手参考**：Node 环境无需安装：npx -y @context-dot-dev/blood-browser@latest html example.com。Linux/macOS 可用 curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh 安装；Windows 需下载并运行 install.ps1，CLI 要求 AVX2。
- **适合人群**：适合需要轻量无头浏览器、做网页抓取或给 AI 代理浏览能力的开发者。建议重点看基准测试脚本与重型站点表现、MCP 文档，以及 Playwright/Puppeteer 兼容边界。
- **客观备注**：依赖 Blood 运行时与平台二进制；Linux 需 AVX2、glibc 2.28+，部分 Arm64 不受支持；重型站点性能优势会缩小，且部分功能依赖 MCP 或外部 AI 工具。

---
