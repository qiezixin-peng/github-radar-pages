# GitHub 每日趋势总榜 · 2026-12-16

> 数据来源：GitHub 每日趋势 11 + 每周趋势 10 + 7天新星 9（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 16,400 · 今日 +1,685 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 启动并用 Docker Compose 拉起本地服务，辅助攻击与报告。

Decepticon 是一个自主红队攻击 Agent，目标是让 AI 按计划执行渗透测试环节，而不只是运行 nmap 后写报告。当前 OSS 版是 CLI 工具：安装后用 onboard 配置模型与 API key，再启动核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 与沙箱），并进入终端交互；BloodHound CE、Sliver C2、REA/Ghidra 等专业工具按需启动。README 还提到自托管 Web 工作区，能在浏览器里观察 Agent 使用终端、浏览器、Ghidra 和 BloodHound 的过程；项目正在迁移到 Rust 并开发桌面应用。

**核心能力与机制：**
- 基于 LangGraph 等编排的自主 Agent，可按任务推进并调用多种安全工具与沙箱执行。
- CLI 提供 /plan、/mode red、/sessions、/resume 等命令，支持规划、模式切换与续跑。
- 可作为 MCP 服务器接入 Claude Code 或 Codex，并用 skill 安装操作指南。
- 也提供 PyPI 客户端 SDK，路由 LLM 调用与沙箱执行到运行时服务，便于二次开发。

- **技术生态**：Python / LangGraph / LangChain / Docker Compose / PostgreSQL / Neo4j
- **上手参考**：先装 Docker 与 Docker Compose v2；macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置 provider、API key 与模型，最后运行 decepticon 启动服务并进入 CLI。Windows 可用 install.ps1。
- **适合人群**：适合关注 AI 安全、自动化渗透测试与 Agent 编排的开发者和红队团队；建议重点看 CLI 参考、MCP/外部 Agent 集成文档，以及自托管 Web 工作区的演示与限制。
- **客观备注**：依赖商业 LLM API 与本地 Docker 服务，自主执行攻击可能带来合规与成本风险；README 称正在迁移 Rust，当前版本可能不稳定。

---

## 每日趋势 #2 · [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · `连续上榜`

⭐ 107,048 · 今日 +3,193 · TypeScript · Apache-2.0

**定位：** HeyGen 的开源 AI 视频编辑器：用 HTML/CSS/JS 写动画，经 CLI 或 Claude Code 等 Agent 生成并渲染确定性 MP4，支持自带素材与改写视频。

HyperFrames 把视频创作变成“写代码/写描述”：用户用 HTML、CSS、JavaScript、媒体和可 seek 动画描述画面，框架将其渲染为逐帧可复现的 MP4。可免费开源框架本地用 CLI 运行，也可接入 Claude Code、Codex、Cursor 等 Agent 的 skills，或用浏览器/桌面 Studio 免编辑器操作；无需 React。核心价值是可精确修改：改标题、加快剪辑或换字幕，只改对应部分，而非重做整个视频。

**核心能力与机制：**
- 以 HTML、CSS、JavaScript、媒体和 seekable 动画为输入，渲染为确定性 MP4，便于逐帧编辑与复现。
- 提供 CLI 与 Agent skills，可由 Claude Code、Codex、Cursor、Gemini CLI 等驱动生成和编辑视频。
- 提供浏览器与桌面 Studio，免代码用户可描述视频或上传素材，由内置 Agent 制作和修改；免费计划含初始额度。
- 支持用自己素材编辑、字幕、重制/改写视频，并可从网站启动视频等场景。

- **技术生态**：TypeScript / HTML/CSS/JavaScript / FFmpeg / Claude Code / Codex / Apache-2.0
- **上手参考**：可尝试浏览器 Studio（免 HeyGen 账号）或下载 Mac/Windows/Linux 应用；也可用 `npx skills add heygen-com/hyperframes` 让 Claude Code、Codex、Cursor 等 Agent 使用，并用 `hyperframes` CLI 本地操作。
- **适合人群**：适合想用代码/Agent 批量生成或精修视频的开发者、创作者和团队。建议重点看 CLI 渲染流程、Agent skills 接入、Studio 免费额度与定价，以及自定义素材/字幕/改写的实际限制。
- **客观备注**：依赖 HeyGen 账号/云端模型与 credits，高级模型与更多额度需付费；本地渲染可能较耗资源，Agent/聊天集成存在可用性限制。

---

## 每日趋势 #3 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 273,111 · 今日 +672 · Python · Other

**定位：** Nous Research 推出的自我改进 AI 代理，能从经验创建并优化技能，跨会话记忆与用户建模，适合终端与多平台使用。

Hermes Agent 是 Nous Research 开发的自主 AI 代理，核心是闭环学习：完成复杂任务后自主生成技能，技能在使用中自我改进，并通过定期提示巩固记忆；用 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，结合 Honcho 进行用户建模。它提供完整 TUI，并经单个网关接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台，也支持本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等终端后端，可定时自动化并派生子agent并行工作。

**核心能力与机制：**
- 内置学习循环：复杂任务后自主创建技能，技能在使用中自我改进，并持续积累用户与会话知识。
- 支持 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，统一由网关进程处理，含语音备忘录转写与跨平台会话延续。
- 内置 cron 调度器，可用自然语言创建每日报告、夜间备份和每周审计等无人值守任务，并交付到任意平台。
- 提供本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等六种终端后端，部分服务端环境空闲时休眠以降低成本。

- **技术生态**：Python / TUI / FTS5 / Docker / SSH / MCP
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermes-agent.nousresearch.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天。
- **适合人群**：适合希望用 AI 代理处理长期任务、跨聊天平台协作并可定时自动化的开发者与运维用户。建议重点看学习循环与记忆机制、终端后端及成本说明，以及子agent/调度器的实际配置与限制。
- **客观备注**：依赖多家模型服务商与外部平台，功能与成本可能随配置变化；README 未充分说明许可细节、数据隐私及各平台适配的完整边界。

---

## 每日趋势 #4 · [horizon-rust/horizon](https://github.com/horizon-rust/horizon) · `连续上榜`

⭐ 14,123 · 今日 +1,216 · Rust · Other

**定位：** 用 Rust 从零重写的 Minecraft 26.3 客户端/服务器，能打开原存档并连接原版与 Horizon 服务器。

Horizon 是 Minecraft 26.3 的从零重写版，主语言为 Rust，面向需要原版体验但追求性能与扩展的玩家。它提供生存、创造与硬核模式，地形、怪物、村民与红stone 行为保持一致，存档可直接打开；支持原版与 Horizon 服务器、LAN、邀请码共享世界及自建服务器。另有自研模组系统、着色器包，并提供超出原版的 1024 区块视距、HDR、控制器支持、图形预设与动态光。需要自备 Minecraft: Java Edition 并安装 26.3 启动一次，Horizon 不随附游戏文件。

**核心能力与机制：**
- 从零用 Rust 重写 Minecraft 26.3，可打开原版存档，并在原版与 Horizon 服务器、LAN 或邀请码下游玩。
- 提供自研模组系统与着色器包，含 zoom、minimap 等模组，并可浏览模组目录或自行制作模组。
- 支持 1024 区块视距、HDR、控制器、图形预设与动态光；另有高性能、低内存、启动快的专用服务器软件。
- README 称在 Ryzen 7 9800X3D + RTX 5080 搭配 Sodium、Lithium、FerriteCore 与 ImmediatelyFast 的 Java Edition 上测试更快，完整数据见基准页。

- **技术生态**：Rust / Minecraft Java Edition 26.3 / 游戏模组/着色器 / Windows/macOS/Linux / 专用服务器 / GNU LGPL-3.0-or-later
- **上手参考**：从 playhorizon.dev 或官方 Releases 获取 Horizon；先自备 Minecraft: Java Edition 26.3 并启动一次。支持 Windows x64/ARM64、macOS 12+、Linux x86-64。
- **适合人群**：适合关心 Minecraft 性能、模组与服务器基础设施的玩家与开发者。建议重点看基准页、服务器基准、模组/着色器文档，以及与 Java 版优化模组的对比测试。
- **客观备注**：需自备 Minecraft: Java Edition 并遵守 EULA；非 Mojang/微软官方产品，许可与第三方依赖需另行注意。

---

## 每日趋势 #5 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 17,611 · 今日 +2,654 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅追更与离线下载。

HentaiPark 是一个成人内容聚合客户端，连接多个第三方站点，按二次元、三次元和媒体类型筛选并跨站搜索，也能粘贴链接或番号直达作品。应用内可阅读漫画、小说、查看视频和音声，支持收藏、追更、榜单、图片反搜、翻译与在线游戏；数据可离线下载并导出 CBZ/PDF。目前仅 Android 手机版推荐日常使用，其他端多为原型或自建 Web 实例，各端无自动同步。

**核心能力与机制：**
- 多站搜索并按二次元、三次元和媒体类型筛选，粘贴链接或番号可直达作品。
- 支持漫画滚动/翻页/双页、视频选集/倍速/续播，以及小说书签、标注与朗读。
- 可下载漫画、视频、音声、小说、帖子附件和游戏资源，导入导出 CBZ 并导出完成图集 PDF。
- 提供榜单、图片反搜、站点评论/回复/弹幕阅读、翻译、收藏分组与订阅作者/频道/关键词。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自建部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载 Android 7.0+ APK（多数设备选 arm64-v8a）并安装；iOS 需签名后安装，Windows 按设备选 x64/ARM64 安装包或 ZIP。打开「发现」浏览或搜索，阅读/播放、收藏或下载；需登录/代理的站点可在「我的 → 站点」与「我的 → 网络」设置。
- **适合人群**：适合需要聚合多个成人站点并统一搜索、阅读、播放与离线管理的成年用户，且能接受仅 Android 手机版成熟、其他端不成熟。建议重点看 docs/PLATFORMS.md、docs/SITES.md 与站点/下载/隐私限制说明，并自行评估第三方插件安全性。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异；需自行遵守当地法律与站点规则。部分功能依赖在线服务或账号/Cookie，备份与反搜等可能涉及隐私和费用，旧版明文备份需妥善保管。

---

## 每日趋势 #6 · [obra/superpowers](https://github.com/obra/superpowers) · `连续上榜`

⭐ 338,631 · 今日 +588 · Shell · MIT

**定位：** 面向编码 Agent 的软件开发方法论框架：用可组合技能与初始指令，让 Agent 先澄清规格、再计划、最后由子代理驱动实现与审查。

Superpowers 给编码 Agent 装上一套可组合的技能和初始指令，改变其从“直接写代码”转为先询问真实目标、分段输出设计规格待你确认，再生成实现计划并强调红绿 TDD、YAGNI 与 DRY；确认后启动子代理驱动开发，让代理逐任务执行、检查与审查，可能自主运行数小时。技能自动触发，安装后无需特殊操作。支持 Claude Code、Antigravity、Codex App/CLI、Cursor、Devin CLI 等多种 harness，按平台分别安装。

**核心能力与机制：**
- Agent 开始构建前先澄清真实目标，并从对话提炼规格，分段展示便于阅读。
- 设计确认后生成清晰实现计划，强调真正的红绿 TDD、YAGNI 和 DRY。
- 确认后启动子代理驱动开发，代理逐任务执行、检查审查并持续推进。
- 技能自动触发，安装到编码 Agent 后无需额外特殊操作。

- **技术生态**：Shell / Claude Code / Codex / Cursor / Antigravity / AI Agent
- **上手参考**：按所用编码工具安装：Claude Code 可用官方插件市场执行 /plugin install superpowers@claude-plugins-official；Antigravity 执行 agy plugin install https://github.com/obra/superpowers；其他平台有各自插件安装命令，需分别安装。
- **适合人群**：适合希望让编码 Agent 按规格、计划和 TDD 流程工作的开发者。建议重点看基本工作流、技能触发机制及各 harness 安装与更新文档，并对比实际项目中的规格确认与子代理审查效果。
- **客观备注**：依赖具体编码 Agent/平台插件机制，多工具需分别安装；README 未说明离线、许可证以外的商业限制，企业可用商业支持。

---

## 每日趋势 #7 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 41,316 · 今日 +968 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出存入 SQLite 索引并按需检索，减少上下文占用。

它在本地沙箱中运行 Agent 的文件读取、命令执行和页面抓取，完整输出写入本机 SQLite 索引（每项目一个 context.db），再只把 Agent 请求的相关片段交给上下文。支持 Code Mode：Agent 写短脚本处理数据，仅脚本打印内容进入上下文。适配 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 种 Agent，安装后可用离线运行，数据与使用信息不离开本机。

**核心能力与机制：**
- 工具输出先进入本地 SQLite 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，只有脚本打印内容进入上下文。
- 在 36 条 10KB 以上原始输出的测试中，中等回复较原始输出小 99.4%。
- 零遥测，索引存于 ~/.context-mode，安装后可离线运行沙箱、文件索引与搜索。

- **技术生态**：JavaScript/Node.js / SQLite FTS5 / 本地沙箱 / Claude Code / Codex CLI / MCP
- **上手参考**：需 Node 24.15.0 或更高；Windows 另需 Git for Windows（Git Bash）。按所用 Agent 复制 README 对应安装命令，包名与命令为 context-mode，随后用 doctor 检查环境。
- **适合人群**：适合使用 Claude Code、Codex 等编码 Agent、希望降低上下文消耗的开发者。建议重点看各 Agent 安装/更新/移除说明、Code Mode 工作原理，以及 36 条基准测试的原始数据与对比方法。
- **客观备注**：依赖 Node 24.15+ 及部分 Agent 的钩子/插件机制，Windows 需 Git for Windows；另有独立付费的 Context Mode Gateway 服务，与本免费本地插件不同。

---

## 每日趋势 #8 · [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) · `连续上榜`

⭐ 49,507 · 今日 +76 · Python · MIT

**定位：** 面向金融K线（OHLCV）的开源基础模型，用分层离散标记加自回归Transformer预测市场走势，适合量化与回测研究。

Kronos 是一个面向金融K线序列的 decoder-only 基础模型家族，针对金融数据高噪声特点训练，覆盖45+全球交易所数据。它先用专用 tokenizer 把多维OHLCV连续数据量化为分层离散标记，再用大Transformer自回归预训练，成为统一的量化任务模型。提供Kronos-mini/small/base/large等不同参数量版本，可从Hugging Face加载，通过KronosPredictor做预处理、预测与反归一化，形态偏Python库/模型推理，配有BTC/USDT 24小时预测的在线演示。

**核心能力与机制：**
- 两阶段框架：先用tokenizer将OHLCV连续多维数据量化为分层离散标记，再用自回归Transformer预训练。
- 模型家族含4.1M至499.2M参数版本，上下文长度2048或512，可按算力与任务选择。
- KronosPredictor自动处理数据预处理、归一化、预测与反归一化，简化从原始K线到预测的流程。
- 提供微调脚本，可适配Kronos到自定义任务；模型与tokenizer可从Hugging Face Hub获取。

- **技术生态**：Python / PyTorch / Hugging Face Hub / pandas / Transformer / Tokenizer
- **上手参考**：安装 Python 3.10+ 并执行 pip install -r requirements.txt；从Hugging Face加载KronosTokenizer与Kronos模型，创建KronosPredictor，传入含open/high/low/close列的pandas DataFrame调用predict。
- **适合人群**：适合做金融时间序列预测、量化回测与模型微调的开发者。建议重点看KronosPredictor的输入/截断逻辑、不同模型参数量与上下文差异，以及Hugging Face模型与微调脚本。
- **客观备注**：README未给出预测准确性实测数据；金融数据高噪声，模型输出不应直接当作交易依据，且大模型推理可能需较算力。

---

## 每日趋势 #9 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 348,484 · 今日 +953 · Shell · MIT

**定位：** 一套面向真实工程师的可组合 AI 编码代理技能，用于对齐需求、控制流程并提升代码质量，适配多种编码代理。

这是一套由作者日常使用的代理技能（skills），旨在解决编码代理常见的“没理解需求”和“输出过度啰嗦”等问题。技能小而可适配、可组合，不依赖特定模型，作者强调它们基于多年工程经验而非流程化框架。安装后可在 Claude Code、Codex、GitHub Copilot、Gemini CLI 等代理中使用，并通过 /setup-matt-pocock-skills 配置问题追踪器、标签和文档保存位置；运行形态主要是代理插件或可编辑文件，配合斜杠命令使用。

**核心能力与机制：**
- 提供 /grill-me 与 /grill-with-docs：在动手前让代理向用户提问，对齐需求并深入思考变更。
- 针对代理过度冗长，主张以统一语言和领域模型约束表达，减少无效输出。
- 技能设计为小、易适配、可组合，可与任意模型配合，并可按需修改或自定义。
- 安装方式覆盖 Claude Code、Codex、GitHub Copilot、Gemini CLI 及通用安装器，并含 /setup 初始化。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按代理安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 codex plugin add mattpocock-skills@mattpocock；其他代理可用 npx skills@latest add mattpocock/skills -a。安装后在代理中运行 /setup-matt-pocock-skills 配置问题追踪器、标签与文档保存位置。
- **适合人群**：适合经常用 Claude Code、Codex 等编码代理做真实开发、希望减少需求偏差和冗余输出的开发者。建议重点看 /grill-me、/grill-with-docs 的使用说明，以及各代理的安装与更新差异，并按自身流程试用组合效果。
- **客观备注**：依赖各编码代理的插件/技能支持与更新机制，安装和更新方式因代理而异；README 未说明具体性能数据或商业定价，需自行验证适配与成本。

---

## 每日趋势 #10 · [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) · `连续上榜`

⭐ 1,966 · 今日 +621 · Rust · MIT

**定位：** 用 Rust 编写的原生 Microsoft Teams 客户端，面向日常 Teams 用户，提供离线全文搜索、实时同步与日历等功能。

Rusty Teams 是一个非官方的原生 Microsoft Teams 桌面客户端，基于 Rust 开发，支持 Windows、Linux 和 macOS。它复用 Teams 网页应用的 Web API，用户用工作账号登录即可，无需额外注册；登录后从本地缓存启动，再通过 Teams 实时套接字同步消息。应用提供聊天、频道、消息编辑与表情、日历（可选合并 Google Calendar）以及可选的 MCP 本地代理服务器等功能，界面形态为桌面应用，支持托盘图标与单实例运行。

**核心能力与机制：**
- 使用 Teams 网页应用的 Web API，工作账号登录即可，聊天与频道功能覆盖帖子、回复、@提及、表情与自适应卡片等
- 启动时从本地缓存加载，随后通过 Teams 实时套接字同步，支持离线全文搜索与 Ctrl+K 快速切换
- 支持 1:1 与群组通话、会议加入、视频、屏幕共享、实时字幕及组织者控制，并可在通话后生成匿名化通话报告
- 可选本地 MCP 服务器，代理仅读取用户允许的聊天并提出回复或反应建议，由用户发送；并提供一键配置 Claude Code、Codex CLI 等工具

- **技术生态**：Rust / GPUI / Microsoft Teams Web API / MCP / WebView2 / Google Calendar
- **上手参考**：从 Releases 下载对应平台构建（Windows .exe、Linux tar.gz/AppImage/deb/rpm/Arch/Flatpak、macOS .app），用工作账号登录即可；Linux 首次启动可选择安装到 ~/.local/share/rusty-teams/teams 并添加菜单项。
- **适合人群**：适合希望使用原生桌面客户端、并重视离线搜索与本地 MCP 集成的 Teams 重度用户。建议重点看 ROADMAP、MCP 设置与各平台登录/更新差异的文档，并关注 Web API 变动带来的兼容性风险。
- **客观备注**：非官方且依赖 Teams 网页 Web API，API 可能随时变更；Linux/macOS 登录依赖默认浏览器，通话需 glib，自动更新在部分平台受限。

---

## 每日趋势 #11 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 9,299 · 今日 +106 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供可安装的插件模板与市场配置，面向使用 Codex 的开发者，便于快速上手与扩展。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需带 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场在 .agents/plugins/marketplace.json 并指向 plugins/，API 密钥登录用户另有 .agents/plugins/api_marketplace.json。示例覆盖 Figma、Notion、iOS/macOS/Web 应用构建、Expo、Netlify、Remotion、Google Slides 等，展示技能与 MCP 支持的插件组合。

**核心能力与机制：**
- 插件需包含 .codex-plugin/plugin.json 清单，并可选配 skills、MCP 配置、agents、commands、hooks 等配套文件
- 提供默认市场与 API 密钥市场两个配置，分别指向标准 plugins 目录与独立市场
- 示例覆盖设计、知识管理、移动与 Web 应用构建、部署与支付数据库等多类工作流

- **技术生态**：JavaScript / Codex / MCP / Skills / JSON / GitHub
- **适合人群**：适合使用 Codex 并想了解插件结构、市场配置与技能/MCP 集成的开发者；建议重点看 plugins/ 下各示例的 manifest 与配套文件，以及两个 marketplace.json 的差异。
- **客观备注**：仓库主要为示例与市场配置，未标注许可证；具体功能依赖 Codex 及所用 MCP/技能服务，部署与使用需按各插件要求配置。

---

## 每周趋势 #3 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 20,630 · 本周 +7,804 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac 和 PC 也能运行大模型。

Magnitude 是一个开源本地推理引擎，面向已有硬件的开发者和个人用户，解决大模型无法放进显存、普通设备跑不动的问题。它把稀疏 MoE 模型拆成多个专家，分层存放在 GPU 显存、系统内存和 NVMe SSD，并预测预取下一 token 需要的专家；同时按具体芯片自动编译优化内核、匹配推测解码草稿模型，并配置 KV 内存与前缀缓存以支持并发 agent。提供桌面应用、无头 CLI 和 Docker，能一键接入 Pi、OpenCode、Hermes、Codex、Claude Code 等 agent。

**核心能力与机制：**
- 把模型分层存放在 GPU 显存、系统 RAM 和 NVMe SSD，按 token 预测并预取专家，支持比内存更大的模型。
- 在下载模型时自动针对实际硬件编译优化内核，并为每个模型匹配最佳推测解码草稿。
- 配置 KV 内存和共享前缀缓存，面向并发 agent 运行；桌面应用、CLI 和 Docker 均可用。
- 支持 Hugging Face GGUF 模型，覆盖主流开放权重家族，可在 Apple Silicon、NVIDIA、AMD、Intel 或纯 CPU 上运行。

- **技术生态**：Rust / GGUF / Hugging Face / MoE 专家流式传输 / 推测解码 / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；也可使用 CLI：macOS/Linux 执行 curl -fsSL https://magnitude.dev/install.sh | sh，Windows PowerShell 执行 irm https://magnitude.dev/install.ps1 | iex。
- **适合人群**：适合希望在本地 Mac/PC 运行开放大模型、并接入现有 agent 的开发者。进仓库可重点看模型分层与专家预取的实现、自动内核调优流程，以及官方基准和支持的 GGUF 模型/agent 列表。
- **客观备注**：依赖本地硬件性能，SSD 换页会影响速度；需至少容纳模型激活专家的显存，且模型与 agent 兼容性可能受限。

---

## 每周趋势 #4 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 25,101 · 本周 +5,036 · Python · Apache-2.0

**定位：** 面向聊天平台的开源 AI 机器人框架，可把 Agent、工作流、知识库和插件接入 Discord、Telegram、飞书、企业微信等频道。

LangBot 让 AI 助手直接进入聊天应用，用于社区答疑、团队文档检索、客服问答和定时/事件触发的自动化。它提供可视化工作流画布、Agent、知识库与插件市场，并能连接 Dify、n8n、Langflow、Coze 等现有系统；运行形态包括云端、桌面端、CLI/一键安装和 Docker Compose，适合自托管或在线使用。

**核心能力与机制：**
- 可接入 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉等聊天平台，覆盖私聊、群聊与客服场景。
- 支持工作流、Agent、知识库和插件，可用可视化画布编排，也可连接 Dify、n8n、Langflow、Coze 等外部 Agent 系统。
- 可基于社区文档、产品指南、FAQ 和定价构建知识库，回答常见问题，并支持时间或平台事件触发的提醒、报名、告警转发等任务。
- 提供云端、桌面端（macOS/Windows，beta）、lbctl 一键安装、Docker Compose 以及 Docker/手动/Kubernetes/BTPanel/fnOS 等部署方式。

- **技术生态**：Python / Agent / Workflow / 知识库 / 插件市场 / Docker / lbctl CLI
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器；也可下载 macOS/Windows 桌面版（beta）。自托管可在 macOS/Linux 运行 curl -fsSL https://langbot.app/install.sh | bash，Windows 用 PowerShell 的 install.ps1，然后打开 http://localhost:5300；或克隆仓库进入 docker 目录执行 docker compose --profile default up -d。
- **适合人群**：适合希望把 AI 放进社群、客服或团队聊天、并可自托管的开发者与运维者。建议重点看平台适配/插件文档、工作流与 Agent 配置，以及 Docker/云部署对比，尤其注意模型 API 费用和桌面端仅在本机开启时的限制。
- **客观备注**：桌面版仅在计算机开启时运行，需 24/7 服务应用云端或服务器部署；依赖外部模型/API 可能产生成本，部分平台与功能仍在迭代。

---

## 每周趋势 #5 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 95,047 · 本周 +3,337 · TypeScript · AGPL-3.0

**定位：** 一个开源实时全球态势感知仪表盘，聚合新闻、地缘冲突、航运与市场数据，面向需要一屏看懂全球动态的分析者与运维者。

World Monitor 把来自多个有来源标注的新闻与 OSINT 源、实时冲突、海运航线、航空、市场、网络与气候层叠加到一张地图上，形成统一态势视图。它提供 Web 免费仪表盘、Tauri 桌面端、终端仪表盘（npx worldmonitor）与 CLI，并内置 MCP 服务与 REST API，便于接入 AI 代理或自动化流程；自托管可用 Docker 运行，可用 Ollama 或自建 OpenAI 兼容端点做本地 AI。免费版与 Pro 主要差异在数据层、AI 功能、告警与 MCP 调用额度。

**核心能力与机制：**
- 多源新闻与 OSINT 按来源标注聚合，冲突、海运、航空、市场、网络与气候数据叠加到同一实时地图。
- 提供 Web、Tauri 桌面端、终端仪表盘与 CLI 多种使用形态，并内置 MCP 服务与 REST API。
- 自托管可用 Docker 部署，支持本地 Ollama 或自建 OpenAI 兼容端点接入 AI 分析。
- Pro 提供 AI 分析师、场景引擎、路线探索与自定义小组件构建等增强能力。

- **技术生态**：TypeScript / Docker / MCP / REST API / Ollama / Transformers.js
- **上手参考**：可直接打开 worldmonitor.app 免费使用；终端仪表盘执行 npx worldmonitor；CLI 可用 npm install -g worldmonitor 或 brew install worldmonitor；自托管按 README 的 Docker 方式部署并配置你自己的数据源与 LLM 密钥。
- **适合人群**：适合地缘政治、市场与基础设施监控爱好者、安全/情报分析者以及想把全球数据接入 AI 代理的开发者。建议重点看自托管 Docker 配置、MCP/REST 接口文档，以及免费版与 Pro 之间的数据、AI 与调用额度差异。
- **客观备注**：免费与自托管的数据、AI 与 MCP 能力受限；Pro 收费且 REST API 密钥另计，依赖外部数据源与 LLM 服务，高频调用可能产生成本。

---

## 每周趋势 #6 · [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) · `连续上榜`

⭐ 9,408 · 本周 +3,996 · TypeScript · AGPL-3.0

**定位：** 一款免费开源的桌面 AI 工作站，集成本地聊天、图像/视频生成与编程代理，无需 Docker、终端或云端。

Locally Uncensored 是一个面向普通用户的桌面应用，把本地 AI 聊天、图像与视频生成、以及编程代理整合到同一窗口，适合不想用终端或 Docker 的人。安装后可直接选择模型运行；本地模式由本机硬件计算，8 GB 内存可跑聊天，图像生成需 6–8 GB VRAM，视频模型通常需 12 GB 以上。也提供可选的 LU Cloud 托管大模型，支持按点数购买或月费，免费本地模式不变。

**核心能力与机制：**
- 一个桌面应用覆盖聊天、图像/视频生成和编程代理，减少多工具切换。
- 本地模式无需账号、Docker、终端或配置文件，面向非技术用户直接使用。
- 编程代理会先展示 diff，再由 agent 模式执行任务，便于审查改动。
- 可选 LU Cloud 运行大模型，提供一次性信用包或月费方案，本地免费模式保持不变。

- **技术生态**：TypeScript / Electron 桌面应用 / 本地大模型推理 / 图像/视频生成 / 编程代理 / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载最新版本：Windows 用 setup.exe，Linux 用 AppImage/deb/rpm，macOS Apple Silicon 用 dmg，Android 用 apk；安装后选择模型并开始使用。
- **适合人群**：适合希望在本机使用 AI 聊天、生成图片/视频并辅助编码、又不想搭 Docker/终端的用户。建议重点看 Releases 与系统支持/硬件要求、模型兼容性，以及本地与 LU Cloud 的区别。
- **客观备注**：图像/视频生成对显存要求高；macOS 与 Android 仍处测试或非应用商店分发阶段，且可选云服务需付费。

---

## 每周趋势 #7 · [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · `连续上榜`

⭐ 12,796 · 本周 +3,050 · Python · MIT

**定位：** 一个 Agent 技能：把任何流程、想法或问题设计成以文件夹结构为 agent 架构的 ICM 工作区，或重组已有文件夹。

ICM（Interpretable Context Methodology）用编号文件夹表示流程顺序，用层级限定上下文范围，用普通 Markdown 保存状态，让单个 agent 按需读取正确文件，替代多编排代码。技能提供 Build 与 Restructure 两种模式：前者从描述中提取阶段、校验与稳定/每运行内容，生成最小工作区；后者审计现有文件，分类为 catalog/contract/factory/product/dead，提出迁移图供批准后执行并校验。工作区以 AGENTS.md 为入口，依赖通用 Agent Skills 格式，可在 Codex、Claude Code、Cursor 等读取 SKILL.md 的 agent 中使用。

**核心能力与机制：**
- 以编号文件夹承载步骤顺序，每个步骤输出作为下一步输入，形成可串联的 Pipeline 等流程。
- 以同形文件组成 shelf，以小文件 catalog 指向下层，支持 Pipeline、Record library、Knowledge bundle、Context map、System map 并可嵌套。
- 每个步骤以人、脚本或小模型做 check，错误在下一步放大前被捕捉；walk test 要求无记忆 agent 仅凭文件定位、行动并报告状态。
- 知识库型工作区可从转录和研究构建，引用逐条与来源核对；工作区仅为普通文件夹与 Markdown，不依赖单一厂商。

- **技术生态**：Python 3 标准库脚本 / Markdown / AGENTS.md / SKILL.md / Agent Skills 格式 / MIT 许可
- **上手参考**：保留文件夹名 icm-architect，将其放入目标 agent 的 skills 目录（如 ~/.agents/skills/、~/.claude/skills/ 等），或用 gemini skills install 安装 Git URL；随后让 agent 执行“ICM this”“structure this for agents”或“build me a workspace for X”。
- **适合人群**：适合希望用文件夹和 Markdown 组织 agent 工作流、减少编排代码的开发者与知识管理者。进仓库可重点看 SKILL.md 的路由与模式说明、references 细节、assets/templates 起点，以及 scripts 的链接/路径校验、图形生成、索引与引文核对能力。
- **客观备注**：需由支持 Agent Skills/SKILL.md 的 agent 或模型使用；脚本为可选且依赖 shell，若无 shell 可跳过。工作区质量依赖描述与分类/迁移审批，迁移前应核对备份与兼容性。

---

## 每周趋势 #8 · [stablyai/orca](https://github.com/stablyai/orca) · `连续上榜`

⭐ 186,538 · 本周 +19,879 · TypeScript · MIT

**定位：** Orca 是一款开源 agent IDE，能用自有订阅运行多机器上的 AI 机器人，支持 Slack、手机和远程协作。

Orca 把 AI 代理放进你的 agent IDE：可运行 Claude Code、Codex、Grok、Agy 等你已有的订阅或工具，支持聊天、终端、浏览器和 Git 工作流。核心是编排代理拆分任务、在独立工作区启动 worker 并汇总结果；也支持远程服务器、SSH 主机和云 VM，代理可在笔记本休眠时继续运行。产品有桌面、移动 App 和 CLI，能从 Slack、Linear、GitHub 触发任务，并用工作树隔离并行代理。

**核心能力与机制：**
- 可在 Slack、Linear 或 GitHub 请求修复 bug，返回已测试的 PR，并在 Orca 中审查或介入。
- 一个大任务可由代理拆分，启动多个工作区 worker 并汇总结果；聊天与终端可无损切换上下文。
- 支持远程服务器、SSH 主机或云 VM，代理可在笔记本休眠时继续；移动 App 可提醒、回复并跨机器继续工作。
- 可审查 diff、在具体行留注并反馈给代理；从 diff 起草提交/PR，并把失败检查或评审评论发回修复。

- **技术生态**：TypeScript / Claude Code / Codex / GitHub / Linear / Slack
- **上手参考**：README 未提供具体安装命令；可从项目页面下载 Orca，或查看官方文档与移动应用安装说明。
- **适合人群**：适合希望用自有 API 订阅运行多代理、并行开发并审查 AI 产出的开发者。建议重点看编排、远程运行、工作树隔离及安全与 Bot 记忆文档。
- **客观备注**：依赖你自有的 Claude Code、Codex 等订阅或服务，可能产生 API/账号成本；移动应用仍处早期版本，功能与平台适配可能变化。

---

## 每周趋势 #9 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `连续上榜`

⭐ 7,457 · 本周 +2,937 · C++ · MIT

**定位：** 面向 NVIDIA Blackwell GPU 的本地大模型推理引擎，支持 MoE 专家放入系统内存，并兼容 OpenAI 与 Anthropic API。

Basalt 是一个本地大语言模型推理引擎，面向 NVIDIA Blackwell 显卡（sm_120）及 DGX Spark、RTX Spark 的集成 Blackwell（sm_121），可在 Linux x86-64 与 Windows x64 运行。它把能放进 VRAM 的模型权重加载到 GPU，放不下的 MoE 专家放到系统 RAM，必要时可跨多张 GPU；服务端同时提供 OpenAI 和 Anthropic 兼容接口。README 列出的示例模型包括 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen3.8-27B、Qwen4-35B-A3B 等。

**核心能力与机制：**
- 面向 Blackwell GPU 的本地推理，支持模型超出单卡 VRAM 时，MoE 专家放入系统 RAM。
- 服务端兼容 OpenAI 和 Anthropic API，可用 OpenAI 格式的 /v1/chat/completions 发送请求。
- 提供 basalt doctor 检查驱动、GPU、cuBLAS、Python 包等缺失项并给出修复提示。
- 支持 Linux x86-64 与 Windows x64，以及 DGX Spark/RTX Spark 的 Arm64 集成 Blackwell 环境。

- **技术生态**：C++ / NVIDIA Blackwell GPU / CUDA 13 / cuBLAS / OpenAI API / Anthropic API / CMake / Ninja
- **上手参考**：从 Releases 解压预构建包，进入目录用 uv sync 建立 Python 环境；或克隆源码后运行 cmake --workflow --preset release 构建。再用 basalt doctor 检查环境，下载模型并配置 basalt_config.json 后执行 bin/basalt serve --config basalt_config.json 启动服务。
- **适合人群**：适合使用 NVIDIA Blackwell 本地显卡并运行大模型、尤其是 MoE 模型的开发者和爱好者。建议重点看平台兼容与构建文档、模型配置与内存分层方式，以及 doctor 与服务启动流程。
- **客观备注**：仅支持 NVIDIA Blackwell 及特定 Arm64 Blackwell 设备；需要较新 NVIDIA 驱动、CUDA 13/cuBLAS，且放不进 VRAM 的专家会占用系统 RAM。

---

## 每周趋势 #10 · [hindsightai/hindsight](https://github.com/hindsightai/hindsight) · `连续上榜`

⭐ 73,749 · 本周 +8,856 · Python · MIT

**定位：** 面向 AI Agent 的记忆系统，让智能体随时间学习而不只是回忆对话，替代 RAG 与知识图谱的不足。

Hindsight 是一个面向 AI Agent 的记忆系统，核心目标是让智能体“学习”而非仅“记住”。它与以对话历史回忆为主的记忆方案不同，主张克服 RAG 和知识图谱的局限，并在长期记忆任务上报告最先进表现。运行形态上可通过 Docker 启动服务端（API 端口 8888、UI 端口 9999），也支持 Python 嵌入式使用（无需服务器），并提供 LLM 包装、集成、MCP 服务器等接入方式。

**核心能力与机制：**
- 定位为 agent memory system，目标是让智能体随时间学习，而不只是回忆对话历史。
- 声称克服 RAG 与知识图谱等替代技术的不足，并在 LongMemEval 长期记忆基准上报告最先进性能。
- 支持 25+ LLM 提供商，含 OpenAI、Anthropic、Gemini、Ollama、LM Studio、LM Studio、llama.cpp、LiteLLM 等，以及 OpenAI 兼容端点与现有订阅（如 Codex、Claude Code、Cursor、GitHub Copilot）。
- 提供 Docker 服务端（含外部 PostgreSQL 编排）与 Python 嵌入式模式，便于集成到 Agent 与编码助手。

- **技术生态**：Python / Docker / PostgreSQL / LLM 集成（OpenAI/Anthropic/Google 等） / MCP / MIT 许可
- **上手参考**：导出 OPENAI_API_KEY，运行 docker run 镜像 images.hindsight.ai/hindsight:latest 并映射 8888/9999 端口；或按 README 使用 Docker Compose 配合外部 PostgreSQL。也可尝试 Python 嵌入式方式（无需服务器）。
- **适合人群**：适合正在给 AI Agent 持久化记忆、关注长期对话与学习能力的开发者与团队。建议重点看 LongMemEval 及实时基准页面（含延迟与成本）、存储/生产部署文档，以及与 RAG/知识图谱的对比与集成文档。
- **客观备注**：性能与基准数据含自述与第三方复现差异，部署可能依赖外部 LLM 服务与数据库/向量存储，需关注成本、延迟与生产运维。

---

## 每周趋势 #11 · [unslothai/unsloth](https://github.com/unslothai/unsloth) · `连续上榜`

⭐ 84,253 · 本周 +1,846 · Python · Apache-2.0

**定位：** 一款桌面应用，能在本地运行和训练 LLM、扩散模型，面向开发者与个人用户，降低显存与部署门槛。

Unsloth 是一个面向桌面的本地 AI 应用，可运行和训练 LLM、扩散及其他模型，支持 GGUF、MLX、NVFP4、FP8 等格式，覆盖 Qwen4、DeepSeek-V4.1、Gemma 4、MiniMax-H3、FLUX 等模型。它提供推理、微调、导出、数据集构建和 OpenAI 兼容 API，并能接入 Claude Code、Codex、MCP、浏览器/电脑操作等能力；支持 Windows、Linux、WSL、macOS，含多 GPU、NVIDIA/AMD/Intel GPU、CPU 与 Vulkan 后端。

**核心能力与机制：**
- 主张微调速度提升约 2 倍、VRAM 减少约 70%，且无精度损失，并支持 LoRA、QLoRA、全参数微调、预训练、RL、GRPO、DPO 和 FP8。
- 提供本地模型推理、OpenAI 兼容 API、LAN/远程访问、沙箱文件访问限制、RAG、网页搜索与自动压缩上下文等功能。
- 可通过 Unsloth Start 一条命令将 Claude Code、Codex 等 agent 连接到本地模型，并支持工具调用与代码执行。
- 支持图像和视频扩散、TTS、embedding、decision 等模型训练与运行，并可导出 GGUF、NVFP4、FP8 等格式。

- **技术生态**：Python / GGUF / MLX / NVFP4 / FP8 / Docker
- **上手参考**：可从 Unsloth 官网或 GitHub Releases 下载桌面版；也可用 macOS/Linux/WSL 的 curl 安装脚本、Windows 的 irm 脚本、Docker 镜像、Homebrew cask 或 Windows winget 安装。
- **适合人群**：适合希望在本地运行/微调模型、接入 Claude Code 或 Codex 的开发者与个人用户。建议重点看桌面端功能、模型支持与微调/导出文档，并核对自己硬件和模型的实际表现。
- **客观备注**：README 宣传的速度、显存节省与无精度损失需结合硬件和模型验证；部分功能依赖云服务或外部 agent 集成，安装与平台兼容性需按系统确认。

---

## 每周趋势 #12 · [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) · `连续上榜`

⭐ 1,678 · 本周 +446 · Python · Apache-2.0

**定位：** Salesforce 官方维护的 Agent Skills 与插件库，面向用 AI 工具构建 Salesforce 应用，覆盖 Apex、Flow、LWC 等开发流程。

该仓库提供 Salesforce 官方与社区贡献的 agent skills、builder 插件及示例应用，帮助 AI 编码工具完成从自然语言需求到构建、测试和部署 Salesforce 应用的流程。skills 目录存放按领域划分的可执行工作流，plugins/builder 则把技能与 agents、hooks、commands、MCP 服务器等能力打包；各 AI 客户端按插件 manifest 加载支持的组件。使用方式包括 Agentforce Vibes 自动安装更新，以及通过 Claude Code、Codex 等插件或 `npx skills add forcedotcom/sf-skills` 获取独立技能。

**核心能力与机制：**
- 技能覆盖 Agentforce 代理、Lightning 应用、Flow、Apex、SOQL、LWC、UI 包、对象字段和权限集等 Salesforce 开发场景。
- builder 插件将技能与 agents、hooks、commands、MCP 服务器等能力打包，由客户端按插件 manifest 加载。
- 提供 Salesforce Development 插件，用于构建、测试和部署 Salesforce 平台，并支持 Claude Code、Codex 等客户端的命令、钩子和 MCP 配置。
- README 展示 Claude Code 与 Codex CLI 生成 Lightning 应用、以及生成内部 React 应用的短演示，并说明使用 Agentforce Vibes、`npx skills add forcedotcom/sf-skills` 等方式使用。

- **技术生态**：Python / Salesforce / Agentforce / MCP / Claude Code / Codex CLI
- **上手参考**：README 给出的独立技能安装命令为 `npx skills add forcedotcom/sf-skills`；也可按 Claude Code 或 Codex 的 Salesforce Development 插件安装指南配置。Agentforce Vibes 会自动安装和更新技能。
- **适合人群**：适合正在用 AI 工具开发 Salesforce 应用、希望获取官方技能工作流的开发者。建议重点看 plugins/builder/salesforce-development 的 README 与文档，了解插件支持的客户端、命令、钩子、MCP 配置及安装要求。
- **客观备注**：README 警告库变化频繁，技能和插件可能被重命名、重组或移除，且不保证与 GA 平台 API 相同的稳定性；fork 或同步后可能与上游冲突。

---

## 7天新星 #1 · [tiann/iDroid](https://github.com/tiann/iDroid) · `连续上榜`

⭐ 14,110 · 7天新星 · C++ · GPL-3.0

**定位：** 在 Android 普通 App 内原生运行未修改的 iOS 系统，无需 root、刷机或 CPU 模拟，直至主界面与 App。

iDroid 让 Android 手机在 arm64 硬件上直接跑 iOS 系统，核心思路是只替换内核：用名为 ikernel 的小程序承担 Apple XNU 的职责，通过 seccomp 拦截 iOS 系统调用并用 BSD 调用、Mach IPC、IOKit 等方式回答；每个 iOS 进程以 Linux 进程形式运行在 App 沙箱内，共享内核状态。图形上，支持的 GPU 把 Metal 经由 reims-vgpu 与 metal2vulkan 转成 Vulkan 并加速渲染，否则可选 CPU 渲染。运行形态是普通 Android App，安装后可联网、安装 IPA 并操作触摸、手势、按键与声音；目前处于进行中，存在粗糙与缺失功能。

**核心能力与机制：**
- 无需 root、刷机或 CPU 模拟：iOS 代码直接在手机 arm64 CPU 上执行，初始设置后可在一分钟内启动到主界面。
- ikernel 替代 XNU：用 seccomp 拦截 iOS 系统调用，并处理 BSD 调用、Mach IPC、IOKit 等。
- iOS 进程以 Linux 进程运行于 App 沙箱，通过共享内存共享内核状态；支持的 GPU 上 Metal 转 Vulkan 并可达屏幕刷新率，最高 120 FPS。
- 可安装未加密的 IPA（含 .tipa）到主界面；App Store 下载的加密 IPA 无法运行，且不提供 TrollStore 权限。

- **技术生态**：C++ / Android / iOS / arm64 / seccomp / Vulkan
- **上手参考**：从 GitHub Releases 或项目官网下载 APK 安装；在 App 内按设置向导检查设备兼容性，获取 iOS 固件（从 Apple 服务器下载）并完成启动；需 arm64 设备、Linux 4.19+ 内核、6 GB RAM、约 50 GB 空闲空间及 Android 11+ 与支持的 GPU。
- **适合人群**：适合对跨系统实验、移动端虚拟化与底层内核/图形移植感兴趣的开发者与爱好者；建议重点看 docs/architecture.md、gpu/README.md 与 KNOWN-ISSUES.md，核对设备/GPU 兼容性及 IPA 安装限制。
- **客观备注**：仍在进行中，存在粗糙与缺失功能；依赖 Apple 固件与支持的 GPU/硬件，CPU 渲染慢，加密 App Store IPA 不可运行，且不提供 TrollStore 权限。

---

## 7天新星 #2 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `连续上榜`

⭐ 8,708 · 7天新星 · Python · MIT

**定位：** 面向 macOS 的免费开源语音+屏幕 Agent，支持任意模型，边说边操作，替代 OpenAI Skydive。

Freefall 是一款 macOS 原生桌面应用，通过麦克风接收语音、用 ScreenCaptureKit 流式传输屏幕变化帧，并让规划模型把操作拆成一条条命令交给执行器控制鼠标键盘。它支持 Dry-run、Background、Drive、Guide 四种模式，安全门负责风险判断与确认，Esc 双击可随时停止；规划可使用 OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或兼容 OpenAI 的服务器，也可用已登录的 Codex CLI。

**核心能力与机制：**
- 屏幕仅在变化时捕获并下采样、带时间戳，支持 Retina 与多显示器，减少无效传输。
- 语音与屏幕流并行，说话同时开始行动，快速判断交给快速决策模型，大模型只负责规划。
- 提供 Dry-run 预演：在真实屏幕上规划步骤并显示将要点击位置，但不实际点击；Demo 模式无需密钥和网络。
- 支持多种模型与供应商，采用薄 HTTP 客户端适配，无需各厂商 SDK；可用 ChatGPT plan 通过 Codex CLI 免 API Key。

- **技术生态**：Python / macOS / ScreenCaptureKit / MCP / Claude / Gemini
- **上手参考**：macOS 14+ 可用一行命令安装：curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh（会校验 SHA-256 且无需 sudo）。也可克隆后运行 make app 构建 Freefall.app；首次打开未签名应用需在系统设置隐私与安全点 Open Anyway。终端可用 make demo 试脚本化 dry run。
- **适合人群**：适合想用语音驱动 macOS 操作、希望换用自己模型或避免 OpenAI 封闭方案的开发者与用户。建议重点看 How it works 的规划/决策/安全门流程、模式差异，以及 What leaves your computer 与 provider 计费说明。
- **客观备注**：仅 macOS 14+ 正式支持，Windows/Linux 处预览且 Windows MSI 未签名；未签名首次打开需手动允许。使用供应商模型可能产生 API 费用，doctor --ping 也可能计费。

---

## 7天新星 #3 · [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) · `连续上榜`

⭐ 7,023 · 7天新星 · Python · MIT

**定位：** 一行命令检测设备、在数百个未审查模型中自动选型并用 Ollama 安装调优，免费离线私有地在电脑或手机上运行本地 AI。

它面向希望本地运行、无需账号且不想被云模型拒答或隐私外泄的用户。核心是先读取 GPU、内存和空闲磁盘，再在排名模型库中挑选能放下的最强未审查模型（并与原版并列对比），安装 Ollama 与模型，按可用内存把上下文设到 8K 到 64K，最后用 20 个无害问题做拒答测试。运行形态是终端/编码 Agent 工具，手机端通过 PocketPal AI 应用获取模型文件与步骤。与只让 Ollama 自己选或仅评分的工具相比，它强调自动匹配、未审查排名与上下文长度。

**核心能力与机制：**
- 读取 GPU、RAM 和空闲磁盘，自动选出能运行的最强未审查模型，并并列显示最好原版模型及其分数与差异。
- 安装 Ollama 与模型后生成 my-ai 环境，上下文按可用内存从 8K 扩展到 64K，缓解低显存卡默认 4K 导致的长对话遗忘。
- 提供 uai test，用 20 个主流助手常拒答的无害问题测试拒答行为；README 称 RTX 3060 12GB 上 Qwen3.5-9B-heretic-v2 Q4_K_M 约 38.5 到 41 tokens/s 并 20/20 通过。
- 支持 GrokBot 桥接：通过私有 Cloudflare 链接让其向本地模型发任务并取回文本，仅返回文本，不执行命令，仅读取 Desktop 指定文件夹。

- **技术生态**：Python / Ollama / GGUF / CLI / LLM / 本地/离线 AI
- **上手参考**：macOS/Linux 可执行 curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash；Windows PowerShell 用 irm .../install.ps1 | iex。也可克隆后运行 python3 uai.py（Windows 用 python uai.py），需 Python 3.9+，安装器会用 uv 补缺。
- **适合人群**：适合想在自己硬件上跑本地未审查模型、希望省去手动比模型与量化版本的开发者。进仓库可重点看自动选型与上下文配置逻辑、uai test 的 20 题设计，以及 README 对 Mac/Linux/手机尚未测量的说明。
- **客观备注**：README 仅测量 RTX 3060 12GB 环境，Mac、Linux 与手机性能/表现未测；依赖 Ollama 与本地显存/磁盘，未审查模型可能带来合规或使用风险。

---

## 7天新星 #4 · [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) · `连续上榜`

⭐ 3,999 · 7天新星 · Python · MIT

**定位：** 一个把量化交易核心数学（10 层、50 公式、148 已测试 Python 函数）打包的仓库，面向量化开发者与面试准备者，帮助理解公式、用例与统计检验。

该仓库用 10 个学习层、50 个公式和 148 个已测试 Python 函数，讲解量化交易机器人背后的数学：每个公式都配有通俗含义、收益算术拆解、面试问法与可导入的 Python 实现。覆盖概率、统计、线性代数、优化、时间序列、随机过程、衍生品、风险、微观结构与研究等模块，并提供 qtmath-check 命令，用每日收益 CSV 做夏普显著性、概率/缩减夏普、最大回撤、VaR/ES、Kelly 仓位等统计检查。还可作为 MCP server 接入 Claude、Cursor 或 Codex，由 AI 调用已测试函数而非自行计算。

**核心能力与机制：**
- 10 层 50 公式逐一给出含义、收益算术、面试问法和可导入的已测试 Python 函数，便于理解与复用。
- 提供 qtmath-check，输入单列每日收益 CSV，输出夏普显著性、概率与 Deflated Sharpe、所需数据年限、最大回撤、VaR/ES、Kelly 规模及英文结论。
- 提供 MCP 服务器，暴露约 150 个工具，让 Claude、Cursor 或 Codex 调用已测试函数计算期权价格、Kelly 比例等，减少 LLM 算术错误。
- README 称 226 项测试、152 个函数，仅用 numpy + scipy；示例显示 Kelly 0.10、Black-Scholes 调用价 10.45、20 次 5% 检验下至少一次假阳性概率 0.64 等。

- **技术生态**：Python / numpy / scipy / MCP / pytest/单元测试 / CLI
- **上手参考**：可执行 pip install git+https://github.com/51bodila/quant-trading-math，然后 import qtmath 调用函数；也可安装后用 qtmath-check my_returns.csv 检查策略，MCP 场景按 README 配置 qtmath-mcp。
- **适合人群**：适合量化交易、回测与面试准备的开发者，尤其想用已测试函数计算常见量化公式并检查策略统计显著性。建议重点看 10 层公式文档、qtmath-check 示例与 MCP 接入配置，并核对测试覆盖与自己的数据/成本假设。
- **客观备注**：qtmath-check 只是统计检查，不能识别前视偏差、遗漏交易成本或市场状态变化；MCP 依赖本地安装与客户端配置，且部分结论受输入数据与试验次数影响。

---

## 7天新星 #5 · [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) · `连续上榜`

⭐ 3,458 · 7天新星 · TypeScript · AGPL-3.0

**定位：** 一款开源 WebGL2 动画与本地面捕工作台，用一张设定图拆出 47 层角色，摄像头实时驱动表情与转头。

面向 Live2D 角色与桌宠爱好者，提供可在浏览器直接运行的动画编辑与面捕工作台：WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号，ARKit 52 也被提及，支持转头、眨眼、微笑与口型。角色可从设定图经 Nano Banana 3 拆层生成，工作台含表情、参数、图层、物理、说话等面板，支持快照、导出造型、分享链接与桌宠浮窗；构建产物可离线自包含，部署到 Cloudflare Workers。

**核心能力与机制：**
- WebGL2 网格变形配合 MediaPipe 本地面部追踪，可实时检测转头、眨眼、微笑等动作并驱动角色。
- Nano Banana 3 可从一张设定图拆出最多 21 个角色部件和 1 张背景，含 47 层语核酱角色与精细眼、口腔结构。
- 提供桌面与移动端工作台，支持角色切换、参数调节、图层与物理面板、快照 PNG、导出造型及分享链接。
- 可一键部署到 Cloudflare Workers Static Assets，构建为零外部 CDN 依赖的离线静态产物。

- **技术生态**：TypeScript / WebGL2 / MediaPipe / ARKit 52 / Nano Banana 3 / Cloudflare Workers
- **上手参考**：克隆或下载仓库后执行 npm install 再运行 npm run dev 启动本地开发服务；也可执行 npm run build 生成离线静态产物，或 npm run deploy 部署到 Cloudflare Workers。
- **适合人群**：适合想用摄像头驱动 Live2D 角色、做桌宠或尝试角色拆层的开发者与创作者；建议重点看角色适配检查、绑定指南、转头原理及 WebGL2/Physics3 引擎源码，并对比默认效果与自定义拆层表现。
- **客观备注**：依赖浏览器相机/麦克风授权与云端朗读接口，文本与密钥可能发送所选服务；角色素材与语核酱形象版权受限，商用需授权。

---

## 7天新星 #6 · [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) · `连续上榜`

⭐ 2,987 · 7天新星 · Python · Other

**定位：** 一个免费 AI API 的精选清单，收录 89 个提供商、458 条免费模型路由，附基础 URL、模型 ID、限额与复制粘贴代码，帮开发者低成本接入免费模型。

这是一个面向开发者的免费 AI API 目录与使用指南，覆盖 89 个提供商（含永久免费层、可续期额度和一次性试用）和 458 条免费模型路由，涉及聊天、推理、编码、视觉、嵌入、语音、图像与视频。每个提供商页面列出免费范围、限额、注册摩擦、base URL、模型 ID 以及 curl、Python 和 Claude Code 示例；另有 10 个兼容 Anthropic API 的提供商可直接接入 Claude Code，并提供可运行的路由器在遇到 429 时轮换宿主。仓库还记录变更与已结束的免费层，避免把失效的免费渠道当作可用。

**核心能力与机制：**
- 收录 89 个提供商：32 个永久免费层、29 个可续期额度、28 个一次性试用，其中 82 个无需信用卡。
- 提供 458 条免费模型路由（263 个不同模型），覆盖聊天、推理、编码、视觉、嵌入、语音、图像与视频。
- 10 个提供商兼容 Anthropic API，可直接用于 Claude Code；另有可运行路由器在 429 时轮换免费宿主。
- 每个提供商单独页面，列出免费范围、限额、注册摩擦、base URL、模型 ID 及 curl/Python/Claude Code 片段。

- **技术生态**：Python / Claude Code / Anthropic API / OpenAI-compatible APIs / curl / GitHub Awesome List
- **上手参考**：从 Google AI Studio、Groq 或 OpenRouter 获取无需信用卡的免费 Key（约 2 分钟），再运行 examples/python/basic.py；若不想注册，可尝试 BlockRun 或 Kilo AI Gateway。
- **适合人群**：适合希望用免费额度跑 LLM、编码代理或 RAG 的开发者；进仓库可重点看 providers/ 与 models/ 的逐提供商页面，以及 guides/failover-and-rate-limits.md 和 graveyard.md，核对额度、限额与失效记录。
- **客观备注**：免费额度与模型可能随时调整或下线，需自行核验限额与注册条件；部分提供商需手机验证或邮箱注册，且可能依赖第三方服务。

---

## 7天新星 #7 · [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) · `连续上榜`

⭐ 2,739 · 7天新星 · Python · Apache-2.0

**定位：** ACE Music V1 Flash 是一款可在本地电脑上运行的文本生成整首歌工具，面向音乐创作者与开发者，支持流式输出并可离线使用。

ACE Music V1 Flash 是专为本地推理训练的 ACE Music v1 版本，基于 Qwen3.5 2B 改造为 looped transformer，并结合 DiT 与音频解码器，能用一段描述加可选歌词生成最长 10 分钟、48 kHz 立体声歌曲，支持 30 种语言演唱或纯乐器。它可在 Apple silicon、NVIDIA、AMD、Vulkan 或 CPU 上运行，最低需 8 GB 显存；提供桌面应用、网页、命令行、带 HTTP API 的后台服务及 agent skill，生成过程中可边写边听并保留版本。

**核心能力与机制：**
- 基于 looped transformer 的 2B 语言模型、DiT 与音频解码器组合，可生成最长 10 分钟 48 kHz 立体声整首歌，支持 30 种语言演唱或纯乐器。
- README 称 RTX 5090 上首段音频约 4.4 秒、M5 Max 上约 10.7 秒，3 分 40 秒歌曲约 55 秒完成，并可边生成边播放。
- 支持先用 ABC 记谱写旋律与和弦，再修改后续生成或覆盖给定歌曲，也可移调音高、改变声部；可预览并编辑 JSON 计划中的描述、语言、速度、调、拍号与时长。
- 同一程序可作为桌面应用、网页、命令行、后台 HTTP 服务和 agent skill 使用，首次运行后自动下载模型并自行更新。

- **技术生态**：Python / llama-cpp / MLX / PyTorch/vLLM / C++ / looped transformer
- **上手参考**：可从 GitHub Releases 下载 macOS、Windows 或 Linux 安装包，首次启动自动选择 GPU 配置并下载模型；也可使用 macOS/Linux 的 install.sh 或 Windows 的 install.ps1 一条命令安装，然后运行 acemusic run --example 009 -o duet.flac 或 acemusic run "描述" --lyrics-file lyrics.txt -o song.flac。
- **适合人群**：适合希望在本地生成完整歌曲、关注开放权重音乐模型与低显存硬件的开发者和创作者。建议重点看 Architecture、MODELS 与 RESULTS，核对 looped transformer 推理流程、后端/精度支持及 WildSongBench/ASB 测试细节。
- **客观备注**：依赖本地 GPU/内存与模型下载，README 未说明商业 API 收费；首次运行需约 13 GB 磁盘且从 8 GB 显存起，生成与下载可能较耗时。

---

## 7天新星 #8 · [anomalyco/blood](https://github.com/anomalyco/blood) · `连续上榜`

⭐ 2,110 · 7天新星 · 未知语言 · MIT

**定位：** Blood 是一个零 unsafe、带类型化效应与值语义的自举系统编程语言，目前提供多款纯 Blood 实现的 CLI 工具。

Blood 面向系统编程，主打零 unsafe、类型化效应（如 needs/fails 声明所需服务与可能错误）、值语义与词法所有权，并主张无垃圾回收、可预测内存使用；编译器采用增量、按定义寻址的设计，类型检查、所有权验证与受影响测试可在毫秒级重跑。README 称完整编译器与标准库源码将在下周开源，目前可用五个纯 Blood CLI 工具（bgrep、bfd、bdu、bjq、bawk）替代 ripgrep、fd、du/dua/dust、jq/jaq、gawk/mawk，支持 macOS 与 Linux（Windows 见官网）。

**核心能力与机制：**
- 编译器、标准库与五款 CLI 工具均用安全 Blood 编写，无 unsafe 块。
- 类型化效应与能力：函数声明所需服务（Fs、Net、Tasks、Arena）及可抛出错误。
- 值语义与词法所有权，生成原生二进制，无垃圾回收，内存使用可预测。
- 增量、按定义寻址的编译器：程序按定义存储，类型检查、所有权验证与受影响测试可毫秒级重跑。

- **技术生态**：Blood 编程语言 / 系统编程 / CLI 工具 / 自举编译器 / 类型化效应 / 值语义与所有权
- **上手参考**：可通过 Homebrew 安装全部五款工具：brew install anomalyco/tap/blood-tools（macOS arm64 与 Linux）；也可单独安装，如 brew install anomalyco/tap/bgrep。README 另提供各工具的 curl 安装脚本。
- **适合人群**：适合关注系统编程语言、零 unsafe 与效应类型，以及替代常用 CLI 的开发者。进仓库可重点看完整编译器/标准库开源后的实现、效应与所有权验证机制，以及各 CLI 与 ripgrep/fd/jq 等的对比测试与兼容性边界。
- **客观备注**：完整编译器与标准库源码尚待开源，当前主要依赖官网发布的预构建 CLI 工具；性能数字来自 README 对比，需自行验证平台与场景。

---

## 7天新星 #9 · [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) · `连续上榜`

⭐ 1,986 · 7天新星 · C++ · MIT

**定位：** 一个 C++ 3D 动画风格库：630 个短片与 15 部长片，提供可编辑代码与配方，方便开发者复用或改编成新场景。

该项目把 3D 动画做成 C++ 代码：每个风格附带约 6 秒片段、造型说明和生成该画面的 C++，用户可改时间、镜头或场景后重新渲染。仓库收录 630 种风格和 15 部更长作品（如《Night Shift》23 分钟 44 秒、《Twelve Steps from the Sea》20 镜、《Parkour》重建 WWDC24 五镜），并提供在线浏览器、离线库与“Code to Video (C++)”技能，引导编程代理选风格、改代码、预览、渲染 MP4 并返回可编辑源码。

**核心能力与机制：**
- 收录 630 种动画风格，每种配约 6 秒片段、造型说明和生成该画面的 C++，便于查找、学习和改编。
- 提供 15 部更长电影，如 23 分钟 44 秒的《Night Shift》，含 20 镜的《Twelve Steps from the Sea》和可构建全彩/黏土/线稿两种版本的《Parkour》。
- 提供 AGENTS.md 与 Code to Video (C++) 技能，指导代理选风格、改写 C++、渲染预览、组装 MP4 并审查，最后交付可编辑代码。
- 在线风格库可观看全部 630 个片段并复制 recipe；也可下载 1.1 GB 离线库，包含片段、技能与源码。

- **技术生态**：C++ / 3D 渲染 / 动画 / MP4 输出 / Code to Video (C++) 技能 / AGENTS.md
- **上手参考**：克隆或访问仓库，阅读 AGENTS.md 并按 Code to Video (C++) 技能执行；也可在线浏览器选风格并复制 recipe，再让代理改编 C++ 并渲染 MP4。README 未给出具体编译命令。
- **适合人群**：适合想用 C++ 做程序化 3D 短片、或让编程代理生成/改编动画的开发者与创作者。建议重点看 AGENTS.md、skills/code-to-video-cpp/SKILL.md、单个风格的 C++ 与 recipe，以及 films 中片段到 MP4 的渲染流程。
- **客观备注**：依赖 C++ 渲染环境与本地计算资源，长片/4K 对比可能耗时较高；部分素材含第三方版权材料，分发时需遵守许可与第三方限制。

---
