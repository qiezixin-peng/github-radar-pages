# GitHub 每日趋势总榜 · 2026-12-14

> 数据来源：GitHub 每日趋势 12 + 每周趋势 10 + 7天新星 8（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 39,755 · 今日 +1,059 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出存入 SQLite 并按需检索，减少上下文占用。

它在编码 Agent 运行文件、命令或抓取页面时，把完整输出放到本地沙箱和 SQLite 索引（每项目一个 context.db，位于 ~/.context-mode），只把 Agent 请求的部分交给上下文；Agent 也可写短脚本（Code Mode），仅脚本打印内容进入上下文。支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent，免费、零遥测、安装后可离线使用；另有独立的付费 Gateway 服务。

**核心能力与机制：**
- 工具输出先进入本地沙箱和 SQLite FTS5 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，只有脚本打印内容进入上下文。
- 在 36 条原始输出不小于 10 KB 的测试行中，中等回复比原始输出小 99.4%。
- 免费且源码开放，数据保存在本地，零遥测；安装后可离线运行沙箱、索引和搜索。

- **技术生态**：JavaScript/Node.js / SQLite FTS5 / 本地沙箱 / Claude Code / Codex CLI / MCP
- **上手参考**：需 Node 24.15.0 或更高；Windows 另需 Git for Windows（Git Bash）。按所用 Agent 复制 README 对应安装命令，安装为 npm 包与 command `context-mode`，并用自带检查/更新/移除步骤。
- **适合人群**：适合使用 Claude Code、Codex 等编码 Agent、希望降低上下文消耗和工具输出噪声的开发者。建议重点看各 Agent 安装/钩子配置、沙箱与 SQLite 索引机制，以及 36 条基准测试的原始数据与对比方法。
- **客观备注**：依赖 Node 24.15+ 及部分 Agent 的钩子/插件机制，Windows 需 Git for Windows；另有独立收费 Gateway 服务，开源插件与 Gateway 功能范围不同。

---

## 每日趋势 #2 · [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) · `连续上榜`

⭐ 212,722 · 今日 +1,316 · JavaScript · MIT

**定位：** 面向 AI 编程代理的 Claude Code 插件/技能，让代理像最懒的资深开发者一样只写必要代码，减少冗余实现。

Ponytail 把“懒资深开发者”的工作方式放进 AI 编程代理：先查现有组件与浏览器能力，能复用就不重造，否则只写任务必需的代码，并保留校验、错误处理、安全与可访问性。它提供 /ponytail-review、/ponytail-audit 做代码审查与全仓库审计，5.4 还能从任务生成带评审循环的 PR；在 Claude Code 中可用 band 显示成本、token、复用率与测试状态，并带本地看板。README 称在 Claude Code 39 任务基准中代码减少 53%、时间减少 41%、成本减少 26%、token 减少 45%，并称风险逻辑 98% 带测试。

**核心能力与机制：**
- 先复用仓库已有组件与浏览器原生能力，例如日期选择器场景从 335 行降到约 10 行。
- 审查命令读取变更触及的代码，检查 bug、安全、真实负载、缺失测试、速度与可删减项。
- 全仓库审计先映射入口、数据流与预期负载，再排序问题并给出修复优先级。
- 任务转 PR 在独立 worktree/分支中实现并写测试，经多轮评审与修复后开 PR，不自动合并。

- **技术生态**：JavaScript / Claude Code / Claude Code 插件/技能 / LLM 代理 / Git worktree/PR / 本地看板与 CSV 数据
- **上手参考**：按 README 安装为 Claude Code 插件/技能（具体命令以 README 完整安装部分为准），在 Claude Code 2.1.290 或更高版本中使用 /ponytail 相关命令；band 需 Claude Code 2.1.290+，终端或桌面应用可用，不在 VS Code 聊天面板、云会话或 claude -p 显示。
- **适合人群**：适合希望用 AI 代理写代码但想减少冗余、成本与 token 的开发者和团队。建议重点看 benchmarks 结果与限制、examples 的 before/after，以及 review/audit 与 task-to-pr 的工作流说明。
- **客观备注**：主要依赖 Claude Code 及相关模型/计费，效果与成本随任务和模型变化；README 称基准为特定设置，需自行验证，且不自动合并 PR。

---

## 每日趋势 #3 · [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · `连续上榜`

⭐ 87,376 · 今日 +820 · JavaScript · MIT

**定位：** 面向编码代理的安全审计技能，能对整个代码库做多阶段审查，产出带攻击路径、影响与修复建议的机器可读发现。

它把编码代理变成安全审计员：先审整个代码库，再在 CI 里对每个分支变更对照审计结果复查，并可深入使用六阶段隔离代理工作流在沙箱中复现发现。README 称它是 Cloudflare 漏洞发现 harness 的种子，单仓库即为起点。用户对代理说“security audit this codebase”等，代理会选择流程、说明代理数量与耗时成本，并在启动代理、发送公开包名到 advisory 数据库或抓取依赖源前先询问。输出含缺陷、攻击路径、影响、修复与第二独立复核结论；仅代码阅读的线索，默认不运行代码，需自行确认。

**核心能力与机制：**
- 全代码库审计加 CI 变更复审：审计结果用于评审每个分支改动，覆盖从整体到增量的安全检查。
- 六阶段隔离代理工作流：用多个隔离 agent 协作，并在沙箱中复现发现，试图把阅读线索变成可验证线索。
- 独立二次复核与合并：每个发现都经过第二个独立检查，重要代码可让代理跑两次并合并成一份报告。
- 安装与运行透明：代理会先说明计划、代理数量、耗时与成本，并在关键外部动作前询问；代码只发给所用 harness 的模型提供商。

- **技术生态**：JavaScript / Node.js 18+ / git / coding agent sub-agents / OpenCode / Claude Code / Codex / Pi oh-my-pi / MIT
- **上手参考**：克隆仓库：git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill；把 skills/security-audit 复制到所用 harness 的 skills 目录（如 OpenCode ~/.config/opencode/skills/、Claude Code ~/.claude/skills/、Codex ~/.codex/skills/、Pi ~/.omp/agent/skills/），并解析链接；新会话让代理确认已安装。需要 Node 18+ 与 git。
- **适合人群**：适合希望用编码 agent 做代码库安全审计与 CI 变更审查的开发者与团队。进仓库可重点看 SKILL.md、六阶段工作流与隔离/沙箱复现机制，以及 DELEGATION.md 的代理委托与沙箱配置，并对比两次运行的发现差异。
- **客观备注**：默认审计只读代码，发现是强线索而非证明，需人工或实际验证；运行耗时与费用较高，且依赖外部模型与代理平台，两次运行结果可能不同。

---

## 每日趋势 #4 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 13,638 · 今日 +1,646 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅追更与离线下载。

HentaiPark 是一个成人内容聚合客户端，连接多个第三方站点，按二次元、三次元和媒体类型筛选并多站搜索，也能粘贴链接或番号直达作品。它支持漫画滚动/翻页/双页阅读、视频选集与倍速续播、小说书签标注与朗读，并提供收藏分组、追更订阅、榜单、图片反搜、在线游戏、CBZ/PDF 导出及应用锁、无痕浏览、封面模糊等隐私功能。内容来自第三方站点，应用不托管原站内容；目前仅 Android 手机版推荐日常使用，其他端多为原型或需自行构建/部署。

**核心能力与机制：**
- 多站统一检索：按二次元、三次元和媒体类型筛选，粘贴链接或番号可直达作品。
- 阅读与播放：漫画支持滚动、翻页与双页，视频支持选集、倍速与续播，小说支持书签、标注与朗读。
- 离线与导出：可下载漫画、视频、音声、小说、帖子附件及游戏资源，导入导出 CBZ 并导出完成图集章节 PDF。
- 订阅与追更：可订阅作者、频道与关键词，保留阅读进度并查看新章节；另有榜单与图片反搜。

- **技术生态**：TypeScript / Android (APK, Android 7.0+) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载对应平台安装包：Android 手机版装 arm64-v8a APK（Android 7.0+）；iOS/iPadOS 15+ 需签名后安装 IPA；Windows 选 x64/ARM64 安装程序或 ZIP。打开后在「发现」分类浏览或搜索，打开作品阅读/播放，收藏或下载即可；需登录/代理的站点在「我的 → 站点」与「我的 → 网络」设置。
- **适合人群**：适合需要跨站聚合成人内容、希望统一搜索/阅读/播放/离线管理的成年用户，且能接受仅 Android 手机版成熟、其他端不成熟。进仓库可重点看 docs/PLATFORMS.md、docs/SITES.md 与站点/插件安全说明，并核对各站点阅读、播放、订阅与下载能力差异。
- **客观备注**：内容来自第三方站点且仅限成年人在当地法律允许范围使用；各站点能力与可用性不同，部分地区需 VPN/代理，站点更新可能要求升级应用。

---

## 每日趋势 #5 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 94,578 · 今日 +604 · TypeScript · AGPL-3.0

**定位：** 开源实时全球情报仪表盘，聚合地缘新闻、冲突、航运咽喉、市场与国家风险，面向需要统一态势感知的用户。

World Monitor 把多源新闻、军事/经济/灾害/升级信号、金融行情与基础设施监控整合进一个态势感知界面，提供 AI 聚合新闻与跨流相关性分析。支持 Web、Tauri 桌面、终端仪表盘和 CLI，并提供 MCP server 与多语言 SDK；本地可用 Ollama 运行、无需 API key。单一代码库生成 world/tech/finance/commodity/happy/energy 等站点变体，含 3D 地球与 WebGL 平面双地图引擎。

**核心能力与机制：**
- AI 聚合全球与区域新闻为简报，并做军事、经济、灾害与升级信号的跨流相关性分析。
- 提供 3D 地球（globe.gl）与 WebGL 平面（deck.gl）双地图引擎，并共享地图图层目录。
- 为 31 个一级国家提供实时 Country Instability Index v14 分数、分段及约 24 小时变动。
- 终端仪表盘用鼠标与配色主题展示地图、新闻、市场、冲突、军事飞行、网络、气候、预测市场和直播电视，且无需 API key。

- **技术生态**：TypeScript / React / globe.gl / deck.gl / Tauri 2 / Docker
- **上手参考**：可执行 curl -fsSL https://www.worldmonitor.app/install.sh | bash 自托管完整 Docker 栈（含 dashboard、Redis、AIS relay 与种子数据），随后打开 localhost:3000；也可用 npx worldmonitor 运行终端仪表盘，或 npm install -g worldmonitor / brew install worldmonitor 安装 CLI。API key 可选。
- **适合人群**：适合地缘政治、市场与基础设施监控从业者，以及希望统一查看多源信号的开发者。建议重点看文档中的架构、数据源与算法说明，并自行比较 Web、终端、桌面与 MCP 接入场景。
- **客观备注**：自托管需 Docker 等运行环境并可能消耗资源；部分数据与 AI 处理依赖外部服务或本地模型，功能与性能可能随配置变化。

---

## 每日趋势 #6 · [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) · `连续上榜`

⭐ 53,728 · 今日 +83 · TypeScript · AGPL-3.0

**定位：** Shannon 是 Keygraph 开发的自主 AI 渗透测试代理，面向 Web 应用与 API，通过源码分析加真实漏洞利用验证，帮助团队在生产前发现并证明安全问题。

Shannon 把源码分析、浏览器自动化与命令行工具结合：先分析 Web 应用及 API 源码识别潜在攻击路径，再对运行中的应用发起真实利用，只有能证明可用的漏洞才进入报告。它以 CLI 形式本地运行，通过交互式启动引导配置与首次渗透测试，定位在按需、可频繁执行的自动化测试，弥补传统年度渗透测试覆盖不足的问题；README 称其与人类渗透测试协作而非替代。

**核心能力与机制：**
- 结合源码分析与浏览器自动化、命令行工具，对运行中的 Web 应用和 API 执行真实利用。
- 只将有可用证明概念的漏洞纳入最终报告，强调“No exploit, no report”。
- 可按构建或发布触发，支持 CI/CD 集成，README 提到 GitHub Actions 集成。

- **技术生态**：TypeScript / AI Agent / Web 应用与 API 安全 / 浏览器自动化 / CI/CD / GitHub Actions / OpenAI 相关模型接入
- **上手参考**：执行 npx @keygraph/shannon@latest，交互式启动器会引导完成设置并运行首次渗透测试；README 未在节选中列出完整前置依赖。
- **适合人群**：适合希望把安全测试纳入构建/发布流程的开发者、DevSecOps 与 AppSec 团队；可重点看源码分析与真实利用链路、CI/CD 集成及报告验证方式。
- **客观备注**：依赖 AI 模型与外部服务，可能涉及成本、访问检查与扫描耗时；仅验证可证明漏洞，不替代人工渗透测试，需按授权与范围使用。

---

## 每日趋势 #7 · [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) · `连续上榜`

⭐ 40,474 · 今日 +202 · Rust · MIT

**定位：** 一款 Rust 编写的本地 LLM 硬件适配工具，自动检测 CPU、显存与 GPU，推荐适合你机器运行的开源模型与量化方案。

llmfit 通过读取 CPU 核心、系统内存、GPU 型号与显存（含统一内存）等硬件信息，结合模型参数量、上下文长度与 GGUF/AWQ/GPTQ/EXL2 等量化格式，估算内存占用与 tokens/s，并按质量、速度、适配度和上下文维度打分，给出“实际能跑好”的模型建议。它提供交互式 TUI（默认）和传统 CLI 模式，支持多 GPU、MoE 架构与动态量化选择，并可对接 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时；另有 REST API 与新近的集群模式，用于评估 GPU 集群可服务的模型变体。

**核心能力与机制：**
- 自动检测 CPU、内存、独立/集成 GPU、VRAM 与加速器配置，覆盖 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI 等环境。
- 基于参数量、上下文长度与量化格式推理内存占用和速度，并对模型在质量、速度、适配度和上下文上打分。
- 提供默认 TUI 与经典 CLI，另有 REST API（/api/v1/system、/api/v1/models）便于编排和自动化集成。
- 新版支持集群模式，可按 Kubernetes、Ray 仪表盘或 cluster.toml 评估 GPU 集群当前可用资源与模型变体。

- **技术生态**：Rust / TUI / CLI / REST API / GGUF / Ollama / llama.cpp / MLX
- **上手参考**：可通过 WinGet（winget install --exact --id AlexsJones.llmfit）、Scoop（scoop install llmfit）或 macOS/Linux 的 Homebrew 安装预构建二进制；安装后运行 llmfit 进入默认 TUI，或使用经典 CLI 模式。具体命令以 README 安装与使用章节为准。
- **适合人群**：适合希望在本地机器上高效挑选并运行开源 LLM 的开发者、个人实验者与需要自动化推荐的运维/编排用户。建议重点看硬件检测与模型兼容引擎的实现、基准数据贡献流程，以及集群模式文档和 REST API 契约。
- **客观备注**：依赖本地硬件与运行时环境，速度/适配估算可能与实测不一致；集群与基准功能可能涉及模型下载、服务运行与资源占用，需按硬件和网络成本评估。

---

## 每日趋势 #8 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 271,942 · 今日 +576 · Python · Other

**定位：** Nous Research 推出的自我进化 AI 代理，能从经验创建并改进技能，跨会话记忆与用户建模，适合终端与多平台使用。

Hermes Agent 是 Nous Research 开发的自改进 AI 代理，核心是闭环学习：完成复杂任务后自主创建技能，技能在使用中自我优化，并通过 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，同时用 Honcho 进行对话式用户建模。它提供完整 TUI，并可通过单个网关接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台；内置 cron 调度可自然语言创建定时任务，还能派生隔离子agent并行处理。支持本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等多种终端后端，可运行在 VPS、GPU 集群或无服务器环境。

**核心能力与机制：**
- 内置学习循环：从经验创建技能、使用中改进技能，并主动持久化知识，形成随使用深化的能力。
- FTS5 会话搜索配合 LLM 摘要，支持跨会话检索历史对话，便于按需回忆上下文。
- 单网关接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台，并支持语音备忘录转写与跨平台会话延续。
- 内置 cron 调度器可用自然语言创建每日报告、夜间备份和周度审计等无人值守任务。

- **技术生态**：Python / TUI / Telegram / Discord / Slack / WhatsApp / Signal / Docker / SSH / Modal / Daytona / Vercel Sandbox / FTS5 / MCP? no
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermes-agent.nousresearch.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天。
- **适合人群**：适合希望在终端或即时通讯中使用 AI 代理、并关注长期记忆与技能沉淀的开发者。建议重点看学习循环与技能机制、网关多平台接入、终端后端及调度器文档，并对比不同模型/后端下的实际表现。
- **客观备注**：README 未明确披露许可证细节、商业 API 费用与各平台适配成熟度；使用第三方模型或云后端可能产生成本，且需自行评估安全与数据处理。

---

## 每日趋势 #9 · [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) · `连续上榜`

⭐ 49,219 · 今日 +67 · Python · MIT

**定位：** 面向金融K线（OHLCV）的开源基础模型，用分层离散标记加自回归Transformer预测市场走势，适合量化与回测研究。

Kronos 是一个面向金融K线序列的 decoder-only 基础模型家族，针对金融数据高噪声特点做了专门预训练。其两阶段框架：先用专门 tokenizer 把连续多维OHLCV数据量化为层级离散标记，再用大自回归Transformer在这些标记上预训练，从而统一服务多种量化任务。模型可从Hugging Face加载，配合KronosPredictor做预处理、归一化、预测与反归一化；README还提供微调脚本与论文，适合研究与适配。

**核心能力与机制：**
- 首个开源金融K线基础模型，训练数据覆盖45个全球交易所，定位为K线序列的专用基础模型。
- 两阶段设计：tokenizer将OHLCV连续多维数据量化为层级离散标记，自回归Transformer再在标记上预训练。
- 提供Kronos-mini、small、base、large等不同容量模型，参数从4.1M到499.2M，部分模型可在Hugging Face获取。
- KronosPredictor可处理数据预处理、归一化、预测与反归一化，配合pandas DataFrame传入open/high/low/close等K线数据。

- **技术生态**：Python / PyTorch / Transformer / Hugging Face Hub / pandas / K-line / OHLCV
- **上手参考**：安装 Python 3.10+ 并执行 pip install -r requirements.txt；随后用 KronosTokenizer.from_pretrained 与 Kronos.from_pretrained 加载模型和 tokenizer，再用 KronosPredictor 传入模型、tokenizer 和 max_context 调用 predict 进行预测。
- **适合人群**：适合关注金融时间序列、量化建模与基础模型的开发者和研究者；进仓库可重点看两阶段tokenizer与Transformer的实现、KronosPredictor的输入输出约定，以及不同模型容量与上下文长度的适配。
- **客观备注**：README未明确说明推理成本、数据合规与实际收益表现；金融预测存在高噪声与市场风险，且模型上下文长度有限，长上下文会被自动截断。

---

## 每日趋势 #10 · [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) · `连续上榜`

⭐ 10,453 · 今日 +31 · Python · MIT

**定位：** 面向监管团队与个人用户的开源 Python AI Agent 框架，可在本地或完全离线环境运行，支持多 Agent 协作、工具与 MCP 集成。

PraisonAI 是一个开源 Python 智能体框架，用于构建多 Agent 团队、工作流、记忆与工具调用，适合需要数据不出本地的场景。其运行形态包括 CLI、聊天机器人网关、仪表盘及 MCP 客户端集成；可接入 OpenAI 等云端模型，也可通过 Ollama、vLLM 或 LM Studio 使用本地模型，未配置 API 时可完全离线运行。README 还提到 YAML 定义代理、沙箱执行与微调等能力，强调隐私与可控性。

**核心能力与机制：**
- 支持多 Agent 团队，含 Handoffs、route、parallel、loop 与 repeat等协作模式。
- 提供记忆、知识库与会话功能，并支持 RAG；启动无需额外依赖。
- 可通过 @tool 或任意 MCP 服务器接入工具，并连接 Cursor、Claude Desktop 等 MCP 客户端。
- 可通过 Ollama 等本地模型运行，无需 API key，提示与回答可留在机器上。

- **技术生态**：Python / Ollama / MCP / RAG / Docker / YAML
- **上手参考**：可先执行 pip install praisonai，再设置 OpenAI API key 并运行 Python 示例；也可使用 pip install praisonaiagents 仅安装轻量核心。离线场景可先安装包、拉取 Ollama 模型，如 llama3.2，再将 model 设为 ollama/llama3.2 并运行。
- **适合人群**：适合关注隐私、本地部署与多 Agent 工作流的开发者及受监管团队。建议重点查看多 Agent 编排、记忆/RAG、MCP 工具接入，以及本地模型与云端模型的配置差异。
- **客观备注**：完全离线能力依赖本地模型与运行环境；云端功能需外部 API 或服务，复杂任务可能增加推理成本与耗时。

---

## 每日趋势 #11 · [antoniaci/blackbird](https://github.com/antoniaci/blackbird) · `连续上榜`

⭐ 11,130 · 今日 +67 · Python · 未标注 License

**定位：** 一个基于 Python 的 OSINT 工具，能按用户名或邮箱在 600+ 社交平台上查找账号，并生成免费 AI 分析与 PDF/CSV 导出。

Blackbird 面向需要核查一个用户名或邮箱是否在多个平台上注册的安全与 OSINT 使用者。它通过 WhatsMyName 社区项目覆盖 600+ 站点做反向用户名搜索，结合智能过滤降低误报，再用 AI 引擎分析命中站点，输出用户的行为与技术画像；结果可导出为 PDF 或 CSV，主要以命令行工具形式运行。README 说明 AI 只发送站点名，不共享敏感数据，且有每日免费额度。

**核心能力与机制：**
- 整合 WhatsMyName 的 600+ 站点列表，执行用户名反向搜索，力求提高准确率并降低误报。
- 内置免费 AI 引擎，分析用户名或邮箱命中的站点，生成行为与技术画像。
- 支持按用户名或邮箱搜索，并可导出 PDF/CSV，AI 结果也会包含在 PDF 中。
- 提供单一 CLI 流程，安装后可用 --username、--email、--pdf 等参数操作。

- **技术生态**：Python / CLI / OSINT / WhatsMyName / PDF/CSV 导出 / AI 引擎
- **上手参考**：克隆仓库后执行 pip install -r requirements.txt，再用 python blackbird.py --username johndoe 或 --email johndoe@example.com 搜索；如需 AI 可先运行 --setup-ai 生成 API key，再加 --ai。
- **适合人群**：适合做 OSINT 账号排查、渗透测试信息收集或安全学习的开发者与分析师。建议重点看 WhatsMyName 站点数据更新方式、AI 免费额度与导出字段，以及 README 列出的使用限制。
- **客观备注**：依赖第三方站点与 WhatsMyName 数据，AI 设有每日免费额度且需 API key；仅限教育/授权使用，需自行遵守平台与法律约束。

---

## 每日趋势 #12 · [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) · `连续上榜`

⭐ 4,526 · 今日 +134 · Go · AGPL-3.0

**定位：** 单二进制自托管客服工单系统，整合邮件、实时聊天与 WhatsApp，替代 Intercom、Zendesk、Chatwoot。

LibreDesk 是面向客户支持团队的开源自托管客服台，用 Go 编写并打包为单一二进制，支持邮件、实时聊天和 WhatsApp 会话统一进入共享收件箱。它提供可搜索多语言帮助中心、基于知识库的 AI 助手（可回答聊天问题并转人工）、Agent 辅助起草回复与总结会话，以及自动分配、SLA、CSAT 与分析等功能；前端为 Vue.js 3 + Shadcn UI。部署可用 Docker Compose 或二进制，默认访问 localhost:9000。

**核心能力与机制：**
- 邮件、实时聊天和 WhatsApp 对话可进入同一个共享收件箱，便于团队统一处理。
- AI 助手可基于知识库回答实时聊天问题，并在需要时把会话交给客服人员。
- Agent 辅助可起草回复、汇总对话并在不离开收件箱的情况下查找答案。
- 支持规则自动打标、分配与路由、自动分配、SLA 提醒、CSAT 与响应/解决率分析。

- **技术生态**：Go / Vue.js 3 / Shadcn UI / PostgreSQL / Redis / Docker Compose
- **上手参考**：可下载最新二进制并编辑 config.toml，运行 ./libredesk --install 初始化 Postgres，再执行 --set-system-user-password 设置 System 用户密码，最后运行 ./libredesk 并访问 http://localhost:9000。也可用 Docker Compose：拉取 compose 与示例配置，复制为 config.toml 后运行 docker compose up -d，并通过 docker exec 设密码。
- **适合人群**：适合希望自托管、降低 Intercom/Zendesk/Chatwoot 费用或希望统一邮件、聊天、WhatsApp 客服流程的团队。建议重点看安装与配置文档、AI 助手与知识库接入方式，以及自动分配、SLA 和 API/Webhook 能力；可结合官方演示对比现有客服系统。
- **客观备注**：需自行运维 PostgreSQL、Redis 等依赖并配置邮件/WhatsApp 与 Meta Cloud API 等外部服务；AI 能力依赖知识库与外部服务，部署和数据维护需自行负责。

---

## 每周趋势 #1 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 19,293 · 本周 +8,800 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac 和 PC 也能跑大模型。

Magnitude 是一个开源本地推理引擎，面向已有硬件的开发者和个人用户，解决显存不足无法运行大模型的问题。它把稀疏 MoE 模型拆成多个专家，分层放在 GPU 显存、系统内存和 NVMe SSD 中，逐 token 预测并预取下一批专家，GPU 需要前提前就绪。它还会在下载模型时自动编译优化内核，并为模型匹配推测解码草稿，无需手动调参。提供桌面应用、无头 CLI 和 Docker 安装方式，可一键接入 Pi、OpenCode、Codex、Claude Code 等代理工具。

**核心能力与机制：**
- 把模型分层存放：GPU 存共享层和常用专家，RAM 存下一层，SSD 存其余部分，按 token 预测并预取。
- 在下载模型时自动针对具体芯片编译和优化内核，并为每个模型匹配最佳推测解码草稿。
- 支持 Apple Silicon、NVIDIA、AMD、Intel 及纯 CPU，运行于 macOS、Linux、Windows，含桌面端、CLI 和 Docker。
- 可一键连接 Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Cline 等代理工具。

- **技术生态**：Rust / GGUF / Hugging Face / MoE 专家流式传输 / 推测解码 / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；或使用 curl -fsSL https://magnitude.dev/install.sh | sh（macOS/Linux）安装 CLI，Windows 用 irm https://magnitude.dev/install.ps1 | iex。
- **适合人群**：适合想在普通 Mac/PC 本地运行开源大模型、并接入现有代理工具的开发者。进仓库可重点看模型分层与专家预取的实现、自动内核调优流程，以及官方基准测试与支持的模型家族。
- **客观备注**：依赖本地硬件与 NVMe 速度，VRAM 至少需容纳模型激活专家；运行大模型可能占用较高内存/磁盘 I/O，并需自行下载模型。

---

## 每周趋势 #2 · [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · `连续上榜`

⭐ 12,142 · 本周 +5,251 · Python · MIT

**定位：** 一个 Agent 技能：把任何流程、想法或问题设计成以文件夹结构为 agent 架构的 ICM 工作区，或重组已有文件夹。

ICM（Interpretable Context Methodology）用编号文件夹表示流程顺序，用层级限定上下文范围，用普通 Markdown 保存状态，替代复杂编排代码。技能提供两种模式：Build 从你描述的工作中提取阶段、校验和稳定/每运行内容，生成最小工作区；Restructure 审计现有文件夹，分类文件并提出迁移图，经批准后迁移并校验。工作区以 AGENTS.md 为入口，依赖通用 Agent Skills 格式，可在 Codex、Claude Code、Cursor 等读取 SKILL.md 的 agent 中使用。

**核心能力与机制：**
- 以编号文件夹承载步骤顺序，每个步骤的输出作为下一步输入，形成可串联的流程。
- 以同形文件组成的 shelf 存放同类内容，以小型 catalog 指向下层，形成可导航的上下文结构。
- 每个步骤以检查收尾（人、脚本或小模型），并用 walk test 验证无记忆的 agent 仅凭文件即可定位、行动和报告状态。
- 提供 Pipeline、Record library、Knowledge bundle、Context map、System map 等可嵌套的模板，并含可选 Python 校验、图形和索引脚本。

- **技术生态**：Python 3 标准库脚本 / Markdown / AGENTS.md / SKILL.md / Agent Skills 格式 / MIT 许可
- **上手参考**：保留文件夹名 icm-architect，将其放入目标 agent 的 skills 目录（如 ~/.agents/skills/、~/.claude/skills/ 或 Cursor 等客户端的 skills 文件夹），或用 git URL 安装；随后让 agent 执行“ICM this”“structure this for agents”或“build me a workspace for X”。
- **适合人群**：适合希望用文件夹和 Markdown 组织 agent 工作、减少编排代码的开发者和知识管理者。进仓库可重点看 SKILL.md 的路由与模式说明、references 细节、assets/templates 以及 scripts 的校验与 walk test 用法。
- **客观备注**：依赖 agent 读取 SKILL.md 与 AGENTS.md 的支持；脚本为可选标准库 Python 3，无 shell 的 agent 可跳过；迁移涉及文件分类与批准，需注意数据整理与验证。

---

## 每周趋势 #3 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 24,622 · 本周 +4,981 · Python · Apache-2.0

**定位：** 面向聊天平台的开源 AI 机器人框架，可把 Agent、工作流、知识库和插件接入 Discord、Telegram、飞书、企业微信等频道。

LangBot 让 AI 助手直接进入 Slack、Discord、Telegram、微信、飞书、钉钉等聊天应用，用于社区答疑、团队文档检索、客服问答和定时任务。核心能力包括可视化工作流画布、Agent、知识库与插件市场，并可连接 Dify、n8n、Langflow、Coze、Ollama 等模型或编排服务；部署上提供云端、桌面版、一键脚本、Docker Compose 等方式，适合自托管或在线使用。

**核心能力与机制：**
- 可在多个聊天平台运行，覆盖 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉等官方支持渠道。
- 提供可视化工作流画布，可按时间或平台事件触发提醒、报名、告警转发等自动化任务。
- 知识库可存放产品指南、FAQ 与价格信息，让机器人在客服或公众号场景回答常见问题。
- 可连接 Dify、n8n、Langflow、Coze、Ollama 等现有 Agent 或流程服务，复用已有编排。

- **技术生态**：Python / Docker / Docker Compose / lbctl / LangBot CLI / Agent / Workflow / Knowledge Base / Plugins / Dify / n8n / Langflow / Ollama 等集成
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器；也可下载 macOS/Windows 桌面版（beta）。自托管可执行 curl -fsSL https://langbot.app/install.sh | bash（macOS/Linux）或 PowerShell install.ps1，完成后打开 http://localhost:5300；或克隆仓库进入 docker 目录运行 docker compose --profile all up -d。
- **适合人群**：适合希望把 AI 放进社群、客服或团队聊天、并可自托管的开发者与运维者。建议重点看平台适配器、工作流/Agent 文档，以及与 Dify/n8n 等现有系统的集成与对比。
- **客观备注**：桌面版仅在本机开启时运行，需 24/7 服务应用云端或服务器部署；社区维护适配器不在官方测试覆盖范围，且自托管需按环境配置模型与平台服务。

---

## 每周趋势 #5 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `连续上榜`

⭐ 6,946 · 本周 +3,397 · C++ · MIT

**定位：** 面向 NVIDIA Blackwell GPU 的本地大模型推理引擎，支持 Linux/Windows 及 DGX Spark、RTX Spark，能把模型专家放到系统 RAM，兼容 OpenAI 与 Anthropic API。

Basalt 是一个本地 LLM 推理引擎，面向 NVIDIA Blackwell 显卡（sm_120），也支持 DGX Spark 和 RTX Spark 的集成 Blackwell（sm_121，Arm64）。它把能放进 VRAM 的部分放到 GPU，放不下的 MoE 专家放到系统 RAM，并可选使用更多 GPU；服务器同时提供 OpenAI 和 Anthropic 兼容接口。README 列出的示例模型包括 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen3.8-27B、Qwen4-35B-A3B、Qwen3.6-35B-A3B、Hy4-flash、Inkling 2 Mini、ERNIE-5.5-Flash、Gemma 4 和 GLM-5.3-Flash。运行形态是可启动的本地服务器，配合 CLI 检查环境和服务。

**核心能力与机制：**
- 面向 NVIDIA Blackwell GPU（sm_120）优化，可在 Linux x86-64 和 Windows x64 上运行，并支持 DGX Spark、RTX Spark 的集成 Blackwell（sm_121，Arm64）。
- 支持将不适合 VRAM 的 MoE 专家放到系统 RAM，并可选使用更多 GPU，用于更大模型或更长上下文的本地推理。
- 服务器兼容 OpenAI 和 Anthropic API，可用 basalt doctor 检查驱动、GPU、cuBLAS、Python 包等缺失项并给出修复提示。
- README 示例使用 Qwen4-35B-A3B 的 NVFP4 模型包，配置中可指定 GPU、KV 缓存量化和最大上下文，并通过 /health 检查 loaded 状态。

- **技术生态**：C++ / NVIDIA Blackwell GPU / CUDA 13 / cuBLAS / OpenAI API / Anthropic API / CMake / Ninja / uv
- **上手参考**：从 Releases 解压预构建包，进入目录用 uv sync 建立 Python 环境；或克隆源码后运行 cmake --workflow --preset release 构建。然后运行 bin/basalt doctor 检查环境，再用 basalt serve --config basalt_config.json 启动服务，并通过 OpenAI 兼容接口发送请求。
- **适合人群**：适合在 NVIDIA Blackwell 本地机或 DGX Spark、RTX Spark 上跑大模型、希望兼容 OpenAI/Anthropic 客户端的开发者。建议重点看 docs/platforms.md、docs/models/qwen4-35b-a3b.md，以及 basalt doctor 与 basalt serve 的配置和健康检查流程。
- **客观备注**：需要 NVIDIA Blackwell GPU、R580 及更新驱动和 CUDA 13/cuBLAS；预构建 Linux 包要求 glibc 2.38 与较新 libstdc++，Ubuntu 22.04 可能无法直接运行。

---

## 每周趋势 #6 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 12,754 · 本周 +3,924 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 启动并用 Docker Compose 拉起本地服务，辅助漏洞发现与攻击链执行。

Decepticon 是一个自主红队渗透测试 Agent，面向安全研究与红队人员，用于辅助目标侦察、漏洞探测和攻击链执行。开源版以 CLI 为主，安装后用 Docker Compose 在本机启动 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱等核心服务，专项工具如 BloodHound CE、Sliver C2、REA/Ghidra 按需启动；也提供自托管 Web 工作空间预览，并可通过 MCP 接入 Claude Code/Codex，或作为 Python SDK 库调用。

**核心能力与机制：**
- 基于 LangGraph 等编排的自主 Agent，可按任务使用多种安全工具并推进攻击链，而非只跑单一命令。
- 默认启动本地核心服务栈（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、沙箱），专项工具按需启动。
- 提供 CLI、可自托管的 Docker Web 工作空间，以及 MCP 服务器，便于在终端或编码代理中使用。
- 提供 PyPI SDK，支持构建自定义编排或产品集成，并可选用 Neo4j 扩展知识图谱攻击链工具。

- **技术生态**：Python / LangGraph / LangChain / Docker Compose / PostgreSQL / Neo4j
- **上手参考**：安装 Docker 与 Docker Compose v2 后，macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置提供商与 API key，最后运行 decepticon 启动服务并进入 CLI；Windows 可用 install.ps1。
- **适合人群**：适合关注 AI 渗透测试、自动化攻击与红队工作流的开发者和安全研究者；建议重点看快速开始、CLI 参考，以及自托管 Web 工作空间与 MCP/SDK 集成文档，并注意目标授权与合规要求。
- **客观备注**：依赖商业 LLM API 与本地 Docker 服务，自主执行可能消耗算力与 API 成本；使用须遵守目标授权与法律法规，README 也提示正在移植到 Rust并开发桌面应用。

---

## 每周趋势 #7 · [thesysdev/openui](https://github.com/thesysdev/openui) · `连续上榜`

⭐ 23,538 · 本周 +4,643 · TypeScript · MIT

**定位：** OpenUI 是一个开源的生成式 UI 标准与全栈框架，让 LLM 按紧凑的 OpenUI Lang 流式输出可交互界面，面向 AI 应用与聊天产品开发者。

OpenUI 把模型输出从纯文本扩展为结构化 UI：开发者先定义组件库，系统据此生成提示词，LLM 输出 OpenUI Lang 后由客户端流式解析并逐步渲染，支持 React、Vue、Svelte、Angular、SwiftUI 与 Jetpack Compose；@openuidev/channels 还能把同一结果渲染为 Slack、Teams、Discord、Telegram、WhatsApp 等平台的原生交互卡片。React 另附组件库与开箱聊天界面，核心解析与提示生成不依赖具体前端框架。

**核心能力与机制：**
- OpenUI Lang 面向流式设计，模型边生成边解析，UI 随 token 到达逐步更新。
- 组件库可生成模型提示词，限定模型可使用的组件与界面能力。
- 提供 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 等运行时。
- 可在 Slack、Teams、Discord、Telegram、WhatsApp 渲染原生交互消息卡片。

- **技术生态**：TypeScript / OpenUI Lang / React / Vue / Svelte / Angular
- **上手参考**：执行 npx @openuidev/cli@latest create --name genui-chat-app，按向导生成带流式渲染、内置 UI 与 OpenUI Lang 支持的示例应用；也可在线 Playground 试用。
- **适合人群**：适合正在做 AI 助手、Copilot 或聊天界面的开发者，尤其关注跨框架 UI 生成与多平台消息卡片。建议重点看 lang-core 解析与提示生成、AG-UI/LangChain 集成，以及各框架运行时与流式渲染实现。
- **客观备注**：依赖 LLM 与模型 API，生成质量与成本受模型影响；README 未说明许可以外的商业集成限制，具体集成需自行核对。

---

## 每周趋势 #8 · [Niko1221/Strata](https://github.com/Niko1221/Strata) · `连续上榜`

⭐ 63,016 · 本周 +9,653 · C++ · MIT

**定位：** Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

**核心能力与机制：**
- 主要开发语言：C++
- 本期新增 9,653 Stars（累计 63,016）

- **技术生态**：C++
- **适合人群**：可在电脑打开 GitHub 仓库查看完整 README 与源码。

---

## 每周趋势 #10 · [stablyai/orca](https://github.com/stablyai/orca) · `连续上榜`

⭐ 181,446 · 本周 +19,830 · TypeScript · MIT

**定位：** Orca 是一款开源桌面/移动/远程运行的 AI 代理 IDE，能用自有 Claude Code、Codex 等订阅驱动多机器并行 Bot 工作流。

Orca 把多个 AI 代理放进同一个工作区：可在 Slack、Linear、GitHub 发起任务，由代理用你自己的 Claude Code 或 Codex 运行，生成可审查的 PR；也支持聊天与终端切换、任务拆分由多个工作区代理并行执行、远程服务器/SSH/云 VM 运行，以及移动端通知与回复。核心是代理编排、工作树隔离、Git/PR 审查与 CLI 自动化，适合需要多代理协作和跨设备继续工作的开发者。

**核心能力与机制：**
- 可在 Slack、Linear 或 GitHub 请求代理修 bug，返回已测试的 PR，并在 Orca 中审查或介入。
- 一个大任务可拆分，由多个代理在各自工作区并行工作，结果汇总回来。
- 支持聊天 UI 与原始 CLI 无缝切换对话上下文，并可配合移动端在代理需要时通知并回复。
- 提供 Git 集成：从 diff 起草提交/PR，并把失败检查或 PR 评审意见发回代理修复。

- **技术生态**：TypeScript / Claude Code / Codex / GitHub / Linear / Slack
- **上手参考**：README 未给出具体安装命令；可从项目页面下载 Orca，或查看官方文档/移动应用安装说明后配合自有 Claude Code、Codex 等使用。
- **适合人群**：适合经常用 Claude Code/Codex、希望多代理并行修任务并跨设备协作的开发者；建议重点看编排、远程运行、工作树隔离与 Git/PR 审查文档，以及自有订阅/机器配置的限制。
- **客观备注**：依赖你自有的 Claude Code、Codex 等订阅或服务，多代理并行与远程/云 VM 可能带来额外成本与配置复杂度；移动端仍为早期版本。

---

## 每周趋势 #11 · [andrewyng/openworker](https://github.com/andrewyng/openworker) · `连续上榜`

⭐ 23,519 · 本周 +2,385 · Python · MIT

**定位：** OpenWorker 是一款桌面 AI 协作应用，面向日常研究、编码与任务处理，支持接入云或本地模型并审批代理动作。

OpenWorker 是一款运行在本地机器上的 AI 协作桌面应用，能把请求转化为简报、整理文件夹或审查拉取请求。它支持连接云模型或通过 Ollama 等本地模型运行，并可通过 MCP 接入 GitHub、Slack、邮件、日历等工具；部分命令可在 NVIDIA OpenShell 沙箱中执行。另提供 harness SDK，用于在自有桌面或 Web 应用中嵌入 agent 循环、工具调用、审批、流式输出和持久会话。

**核心能力与机制：**
- 桌面端可将会议笔记等材料转为一页简报，保存为 brief.md 并保留原始笔记，适合从资料到文档的日常任务。
- 可扫描代码与依赖、审查云配置并调查事故，提出的代码修复会在批准前重新扫描和审查。
- 可在 Slack 中 @OpenWorker 委派任务，任务在本地桌面执行后回复到线程；也可安排早间简报等重复任务。
- 支持云模型或 Ollama 等本地模型，并可设置代理权限、审批及 OpenShell 或平台沙箱隔离。

- **技术生态**：Python / TypeScript SDK / Rust 引擎 / Ollama / MCP / NVIDIA OpenShell
- **上手参考**：下载 macOS 或 Windows 桌面版，打开后在 Settings → Models & Keys 连接模型提供商密钥或本地 Ollama；选择工作文件夹并提出任务，按提示处理工具活动与审批。
- **适合人群**：适合希望在本地使用 AI 代理处理文档、代码审查和跨工具任务的开发者与知识工作者；可重点看桌面应用的模型/权限/审批流程、MCP 工具接入，以及 harness SDK 的 agent 循环与沙箱文档。
- **客观备注**：桌面版处于 open beta，Windows 构建尚未代码签名，可能触发 SmartScreen 警告；依赖云模型密钥或本地模型运行，部分功能可能受集成与沙箱支持限制。

---

## 每周趋势 #12 · [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) · `连续上榜`

⭐ 8,839 · 本周 +3,362 · TypeScript · AGPL-3.0

**定位：** 一款免费开源的桌面本地 AI 工作站，集成聊天、图像/视频生成与编程代理，无需 Docker、终端或云端。

Locally Uncensored 是一个面向桌面端的本地 AI 应用，把聊天、图像与视频生成以及编程代理整合到同一个界面中。用户下载安装后选择模型即可使用，核心模式是数据与推理在本机运行，无需 Docker、终端或配置文件；也提供可选的云端托管模型以处理更大模型。支持 Windows、Linux，macOS 与 Android 版本存在但状态或测试程度有限。

**核心能力与机制：**
- 一个桌面应用覆盖聊天、图像/视频生成和编程代理，适合不想用终端或 Docker 的用户。
- 本地模式下模型与生成任务在本机执行，无需账号；硬件要求因任务而异，聊天约需 8GB RAM，图像通常需 6-8GB VRAM。
- 编程代理会先展示 diff，再由 agent 模式执行具体操作，便于审查代码变更。
- 提供可选 LU Cloud 托管大模型，按信用包或月付方案使用，本地模式保持免费。

- **技术生态**：TypeScript / Desktop 应用 / 本地模型推理 / 图像/视频生成 / Coding Agent / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载最新版本：Windows 用 setup.exe，Linux 用 AppImage/deb/rpm；安装后选择模型并开始使用。README 未给出具体命令行启动步骤。
- **适合人群**：适合希望在本机使用 AI 聊天、生成图片/视频并辅助编码、又不想搭 Docker/终端环境的开发者与日常用户。建议重点看 Releases 与平台兼容/测试状态、模型硬件要求，以及本地与云端模式的区别。
- **客观备注**：本地图像/视频对显存要求高，macOS 与 Android 功能/测试不完整；可选云端服务需付费，且安装器可能触发杀毒软件或 SmartScreen 提示。

---

## 7天新星 #1 · [tiann/iDroid](https://github.com/tiann/iDroid) · `连续上榜`

⭐ 12,214 · 7天新星 · C++ · GPL-3.0

**定位：** 在普通 Android 应用内无需 root、无需刷机、无 CPU 模拟，直接在手机 arm64 上运行未修改的 iOS 系统并进入主屏与 App。

iDroid 把 iOS 系统放进一个普通 Android 应用里运行：Android 与 iPhone 同为 arm64，因此它只替换内核。一个名为 ikernel 的小型程序承担 Apple XNU 的角色，通过 seccomp 拦截 iOS 系统调用并用 BSD 调用、Mach IPC、IOKit 等方式回答；每个 iOS 进程以 Linux 进程形式运行在应用沙箱内，共享内核状态。图形方面，支持的 GPU 上把 Metal 经由 reims-vgpu 与 metal2vulkan 转成 Vulkan 并硬件加速，否则回退 CPU 渲染。显示、触控、音量键、扬声器与运动传感器直接暴露给 iOS。运行形态是普通 App，切后台 iOS 可继续运行，强制停止或卸载会干净关闭。

**核心能力与机制：**
- 无需 root、无需刷机，Android 系统与数据不受影响；切换应用时 iOS 仍在后台运行，强制停止或卸载会干净关闭。
- iOS 代码直接在手机 arm64 CPU 上执行，无指令翻译；初始设置完成后可在一分钟内启动到主屏。
- 支持 GPU 时 Metal 经由 reims-vgpu 与 metal2vulkan 转为 Vulkan，最高可达屏幕刷新率（约 120 FPS）；否则使用 CPU 渲染。
- 可安装未加密的 .ipa（也接受 .tipa）到主屏；App Store 版本加密无法运行，且不提供 TrollStore 权限。

- **技术生态**：C++ / Android / iOS / arm64 / Vulkan / Metal
- **上手参考**：从 Releases 下载最新 iDroid-*.apk 并安装打开，按首次向导检查设备并完成设置；iOS 固件（如 iPhone 14 的 iOS 27.2.1）会从 Apple 服务器下载。需 arm64 带 LSE 原子、Linux 4.19+（无指针认证；有则需 5.13+ 或带 PAC 键控制回补的内核）、6 GB RAM（推荐 8 GB）和约 50 GB 空闲存储。
- **适合人群**：适合想在 Android 上体验 iOS 系统、测试未修改 iOS 应用的开发者与爱好者；进仓库可重点看 docs/architecture.md、gpu/README.md 与 KNOWN-ISSUES.md，核对设备/GPU 兼容性与已知问题。
- **客观备注**：仍处于工作进展中，存在粗糙边缘与缺失功能；依赖 Apple 固件与许可，App Store 加密 App 无法运行，4 GB 内存支持仅实验性，GPU 加速需设备与系统版本支持。

---

## 7天新星 #2 · [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) · `连续上榜`

⭐ 6,456 · 7天新星 · Python · MIT

**定位：** 一行命令检测设备硬件，自动从数百个未审查模型中挑选最适配的并安装调优，免费离线私有运行本地 LLM。

针对云 AI 拒答或数据外发的问题，all-uncensored-ai 通过 Python 脚本读取 GPU、内存与剩余磁盘，自动安装 Ollama 并匹配能运行的未审查模型（与原版并列打分），再按可用内存把上下文从 8K 调到 64K，避免低显存卡下 4K 上下文导致长对话遗忘；提供 `uai` 命令行与 `uai test` 20 题拒答测试，手机端给出模型文件与 4 步引导，另有 GrokBot 桥接。

**核心能力与机制：**
- 自动读取 GPU、RAM 和空闲磁盘，挑选能运行的最强未审查模型，并并列显示最优原版模型及其分数差异
- 安装 Ollama 与模型后生成 `my-ai`，按可用内存设置 8K 到 64K 上下文，缓解低显存卡 4K 默认上下文问题
- 内置 `uai test` 用 20 个主流助手常拒绝的无害问题测试拒答表现；README 称 RTX 3060 12GB 上 Qwen3.5-9B-heretic-v2 Q4_K_M 约 38.5–41 tokens/s 且 20/20 通过

- **技术生态**：Python / Ollama / GGUF / CLI / LLM / 本地离线 AI
- **上手参考**：macOS/Linux 执行 `curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash`；Windows PowerShell 执行 `irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex`。也可克隆后运行 `python3 uai.py`（需 Python 3.9+）。
- **适合人群**：适合希望本地运行无审查模型、又不想手动比对 100+ 模型与量化版本的开发者或隐私优先用户；进仓库可重点看硬件匹配与上下文自动调优逻辑、`uai test` 实现及 README 对比表。
- **客观备注**：仅 README 测量 RTX 3060 环境，Mac、Linux 与手机尚未实测；依赖 Ollama 与本地显存/磁盘，未审查模型可能带来合规或使用风险。

---

## 7天新星 #3 · [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) · `连续上榜`

⭐ 4,542 · 7天新星 · Python · Other

**定位：** 一个免费开源的 Claude 交易学习课程与工具集，按 7 阶段路线讲解系统交易策略、回测与风险，适合从入门到量化研究的学习者。

它把“什么是夏普比率”到设计、测试并安全运行系统化交易策略的完整学习路径放进 GitHub，每个页面都可一键调用 Claude。内容包括 7 阶段学习地图、30 天计划、44 条改写自公开研究的策略、13 个无前视泄漏并计成本的可运行 Python 回测，以及 Claude 提示词、工作流、Claude Code 设置、MCP、技能、代理与护栏。另有回测陷阱、指标、风险与仓位管理、链上与加密量化（资金费、基差、AMM、MEV、预测市场），并通过 hft.md 以交互 3D 讲解数学。

**核心能力与机制：**
- 7 阶段学习地图配 30 天计划与检查点，按学习者身份（初学者、程序员、交易者、Claude 关注者、面试准备者、加密原生）给出起点与后续路径。
- 44 条策略来自公开研究，按想法、原因、规则、失败方式与原论文用通俗英文整理，覆盖股票、跨资产、商品、货币、期权波动、加密、微观结构与 HFT。
- 13 个可运行 Python 回测声称无前视泄漏、含真实成本并保留留出集，且可离线运行；另有 12 项回测陷阱、指标与预检清单。
- Claude 集成贯穿全站：Ask Claude 按钮打开 claude.ai 并载入现成提示词，Open in Claude Code 按钮在 Claude Code 中预填任务；另含 MCP、技能、代理与护栏。

- **技术生态**：Python / Claude / Claude Code / MCP / GitHub / hft.md / 回测与量化金融
- **上手参考**：克隆或打开仓库，按学习者身份从学习地图 Stage 0 或对应入口开始；README 提供 Claude Code 整仓库启动与 tutor prompt，具体安装命令未在节选中显示。
- **适合人群**：适合想用 Claude 辅助学习系统交易、回测与量化面试的开发者与交易者；进仓库可重点看 learning-map 路线、strategies 44 条策略、code 的 13 个回测与 backtesting 的陷阱与指标，并对比其声明的无前视与成本处理。
- **客观备注**：主要是学习资源与课程型仓库，回测与策略不构成投资建议；实际收益依赖数据、成本与市场条件，且 Claude 集成可能涉及外部服务与账户/付费依赖。

---

## 7天新星 #4 · [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) · `连续上榜`

⭐ 3,844 · 7天新星 · Python · MIT

**定位：** 一个用 Python 实现的量化交易数学知识库，含 10 个层级、50 条公式和 148 个已测试函数，面向量化交易者与面试准备者。

该仓库把量化交易机器人核心数学按 10 个层级、50 条公式系统化呈现：每条公式都配有通俗解释、收益算术推演、面试问答，以及可导入回测或机器人的 Python 函数。代码仅依赖 numpy 与 scipy，226 项测试覆盖 152 个函数；另提供 qtmath-check 命令，输入每日收益 CSV 即可做夏普显著性、概率/缩减夏普、VaR/ES、Kelly 仓位等统计检查，并给出“边缘真实/有前景但未证实/无证据”的判断。还可作为 MCP 服务器接入 Claude、Cursor 或 Codex，由 AI 调用已测试函数而非自行计算。

**核心能力与机制：**
- 50 条公式配 148 个已测试 Python 函数，覆盖概率、统计、线性代数、优化、时间序列、随机、衍生品、风险、微观结构与研究等模块。
- qtmath-check 读取单列每日收益 CSV，输出夏普显著性、概率与 Deflated Sharpe、所需数据年限、最大回撤、VaR/ES、Kelly 规模及英文结论。
- 提供 MCP 服务器，暴露约 150 个工具，Claude、Cursor 或 Codex 可按公式、单位和示例调用函数；无需 API key 或额外依赖。
- README 示例显示同一策略夏普 1.18：只测一个想法判“有前景但未证实”，从 50 次回测中选最优则判“无边缘证据”，强调多重测试偏差。

- **技术生态**：Python / numpy / scipy / MCP / Claude Code / Cursor
- **上手参考**：执行 pip install git+https://github.com/51bodila/quant-trading-math，然后 import qtmath as qm 调用函数；或用 qtmath-check my_returns.csv 检查策略，MCP 场景按 README 配置 qtmath-mcp。
- **适合人群**：适合量化交易、回测评估与面试准备的开发者；建议重点看 10 个层级文档、qtmath-check 示例及 MCP 接入配置，并核对测试覆盖与函数说明。
- **客观备注**：qtmath-check 只是统计检查，不能识别前视偏差、遗漏交易成本或市场状态变化；MCP 依赖本地安装与客户端配置，且函数结果不等于策略可盈利证明。

---

## 7天新星 #5 · [anshpay/simbox](https://github.com/anshpay/simbox) · `连续上榜`

⭐ 3,244 · 7天新星 · Python · MIT

**定位：** 一款 Linux 上的 Apple 生态统一编排与性能层，借助 x86sim、reims-vgpu 与 xtool 运行零 macOS VM 的 iOS 等模拟器与 Mac-free 开发。

simbox 是面向 Linux 开发者的开源 CLI，基于 x86sim、reims-vgpu 与 xtool 构建，目标是让 Apple 设备模拟与构建不依赖 macOS。其一是 x86sim 后端：在 x86_64 Linux 上直接运行未修改 ARM64 的 iOS/iPadOS/watchOS/tvOS/visionOS 27.2 模拟器，含硬件 Metal-over-Vulkan，并提供 Mac-free SwiftUI/XCTest、React Native/Flutter 构建与 Swift LLDB 等流程；其二是 QEMU/KVM 驱动的 macOS VM，含 instant-wake 与多款 Mac 显示预设。运行形态为零依赖 Python CLI，提供 native、dev、turbo、vm、iphone 等子命令。

**核心能力与机制：**
- 在 x86_64 Linux 上运行未修改 ARM64 的 iOS/iPadOS/watchOS/tvOS/visionOS 27.2 模拟器，无需 macOS VM，并支持硬件 Metal-over-Vulkan。
- 提供 Mac-free 开发流程：9 平台 Xcode 27.2 Swift SDK、SwiftUI 增量重建、XCTest、Swift LLDB、CocoaPods、React Native/Expo 与 Flutter。
- macOS 26/27 KVM 引擎含 13 种 Mac 显示预设、btrfs CoW 快照、SSH simctl 与端口转发，并报告 316 ms 中位瞬时唤醒。

- **技术生态**：Python / QEMU/KVM / x86sim / reims-vgpu / xtool / Darling
- **上手参考**：README 节选未给出具体安装命令；可按仓库 Quickstart 文档安装并运行 simbox CLI 子命令（如 simbox native、simbox vm）。
- **适合人群**：适合 Linux 上做 Apple 应用/模拟器开发与测试的开发者；进仓库可重点看 Quickstart、架构与硬件支持矩阵，并核对其基准测试的硬件与条件。
- **客观备注**：README 提示 Apple 限制 Xcode/SDK 与 macOS 在非 Apple 主机上的使用，违规可能影响开发者账号与 App 上线；并依赖第三方后端与硬件/平台支持。

---

## 7天新星 #6 · [Misakago/banana-live2d-studio](https://github.com/Misakago/banana-live2d-studio) · `连续上榜`

⭐ 3,180 · 7天新星 · TypeScript · AGPL-3.0

**定位：** 浏览器内基于 WebGL2 的开源 Live2D 角色制作与实时表演工作台，面向创作者与桌宠爱好者，支持摄像头面捕、物理与角色拆件。

这是一个可在浏览器里直接制作、调节和演示 Live2D 风格二次元角色的 Web 工作台：用摄像头驱动表情与口型，调整发丝、眼睛等部件的物理与参数，并导出 PNG、编辑数据或分享链接。它自研 WebGL2 2.5D 引擎，不依赖 Cubism 闭源 SDK，包含 4×4 三次贝塞尔曲面变形、统一前向运动学和多段摆锤物理；面捕使用离线打包的 MediaPipe Face Landmarker（ARKit 52）与音频口型，并提供隐私模式。角色可从内置 17 套 AI 娘合集或自行导入的 Live2D 角色使用，桌宠模式可在本地开发时生成无边框透明置顶浮窗。

**核心能力与机制：**
- 自研 WebGL2 2.5D 引擎，实现 4×4 三次贝塞尔曲面变形、1D 贝塞尔路径变形及 Body→Neck→Head 统一前向运动学，减少大转头时的头颈错位。
- Physics3 耦合多段摆锤物理，实时驱动刘海、侧发/后发、呆毛、机械猫耳、果冻眼高光、睫毛、百褶裙和飘带等部件。
- 纯本地隐私面捕：离线打包 MediaPipe Face Landmarker（ARKit 52）、逐通道 One-Euro 自适应滤波、麦克风音频口型，并默认以隐私模式隐藏摄像头预览。
- 单图层独立放大预览：点击拆件缩略图可在灯箱中 50%–500% 缩放平移、切换底色并下载单层 PNG。

- **技术生态**：TypeScript / WebGL2 / MediaPipe Face Landmarker / ARKit 52 / Physics3 / Cloudflare Workers
- **上手参考**：克隆或打开仓库后执行 npm install 再运行 npm run dev 启动本地开发服务；也可直接使用 README 提供的在线工作台。构建 100% 离线自包含静态产物可用 npm run build，部署到 Cloudflare Workers Static Assets 可用 npm run deploy。
- **适合人群**：适合想用浏览器制作/演示 Live2D 角色、做桌宠或关注本地隐私面捕的开发者与创作者。进仓库可重点看自研引擎与物理实现、Agent Skill 文档，以及角色拆件/导出流程和隐私模式说明。
- **客观备注**：面捕与云端朗读可能依赖浏览器摄像头/麦克风授权或外部服务；商用角色素材与 Agent Skill 相关授权需自行核对，且桌宠模式仅在本地开发环境可用。

---

## 7天新星 #7 · [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) · `连续上榜`

⭐ 3,171 · 7天新星 · 未知语言 · 未标注 License

**定位：** 用纯代码（SVG/JS）统一生成图像、文字与音频的多模态表示，浏览器直接渲染并解码声音。

Qwen-SVG 提出一种用代码书写的统一多模态表示：图像用 SVG 路径与渐变绘制（CodeImage），动画用定时变换或 CSS @keyframes（CodeVideo），文字与书法用向量路径排版（CodeLanguage），音频用量化余弦系数加噪声编码并由 JavaScript 解码（CodeAudio）。这些内容可放进同一个 SVG 文件，浏览器渲染画面、JS 还原语音、音效与音乐，避免像素/波形这类隐式潜在表示，便于编辑与解释。

**核心能力与机制：**
- CodeImage 用 SVG 路径、基本形状、渐变与透明度组合出图形，便于定位和编辑单个部件
- CodeVideo 用定时变换或 CSS @keyframes 让静态场景中的物体移动、旋转、缩放，并可分关键帧控制
- CodeLanguage 支持可编辑的多语言排版与用向量路径绘制的书法笔画
- CodeAudio 用量化余弦系数加低频噪声编码声音，由 JavaScript 解码还原语音、音效与音乐


---

## 7天新星 #8 · [sai2fast/zword](https://github.com/sai2fast/zword) · `连续上榜`

⭐ 2,880 · 7天新星 · Rust · Apache-2.0

**定位：** 面向 AI 代理的二进制反编译引擎：用 Rust 单二进制快速解析可执行文件、库、固件与应用包，输出带原始字节证据的类型化 C 伪代码。

Zword 读取可执行文件、库、固件和应用包，定位函数、追踪引用并把机器码反编译为清晰、带类型的 C。代理只需一次调用，就能拿到函数、调用者、伪代码以及每个结论对应的证据；它区分直接读取与推断，并给出 complete/partial 状态。提供终端与脚本用的 zword、可被多个代理共享的 MCP 服务器 zword-mcp，以及可选桌面预览。它支持 IPSW、kernelcache、dyld shared cache、APK、IPA、磁盘镜像和控制台包，保留各部分原始坐标。核心是单 Rust 程序，无 JVM、Python 或项目设置，可在 Linux、macOS、Windows 的笔记本、CI 或容器中运行。

**核心能力与机制：**
- 在 12,000 函数的二进制中不到 7 秒反编译全部函数；五个真实二进制的 34,063 个函数在 18 秒内转为伪代码，且无失败。
- MCP 原生支持，提供 find、decompile、callers、strings、diff 等单调用工具；结果分页返回，多个代理可共享一个服务器，中断的扫描可断点续传。
- 每个答案标注直接读取或推断内容，函数带 complete/partial 状态，伪代码引用原始指令；300 多个反编译函数在门控运行中被重新编译并执行以对照原二进制。
- 对 Ghidra 12.2 逐函数测量，输出胜出 53 比 33、18 条平局；goto 少 35%，未知值少 78%，无 DAT_ 占位符名，并能命名导入、字符串和全局、打印恢复的结构体定义、推断 void 返回。

- **技术生态**：Rust / MCP (Model Context Protocol) / CLI / 终端 / MCP 服务器 / C 反编译 / 二进制分析
- **上手参考**：README 节选未给出具体安装命令；可参考仓库中的 zword 终端/脚本用法与 zword-mcp MCP 服务器启动方式。
- **适合人群**：适合二进制逆向、漏洞分析、固件/应用包检查以及需要 AI 代理批量分析的开发者与安全团队；建议重点看 MCP 工具分页与证据机制、DecBench 与全二进制速度基准的测试方法，以及对 Ghidra 等工具的比较条件。
- **客观备注**：主要依赖 Rust 单二进制与 MCP 集成；README 未说明商业许可或 API 成本，但反编译结果仍需结合原始字节与 complete/partial 状态核验。

---
