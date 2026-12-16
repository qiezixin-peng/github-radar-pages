# GitHub 每日趋势总榜 · 2026-12-16

> 数据来源：GitHub 每日趋势 11 + 每周趋势 10 + 7天新星 9（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 16,367 · 今日 +1,685 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 启动并用 Docker Compose 拉起 LLM、数据库、沙箱等服务，辅助攻击与调查。

Decepticon 是一个自主红队代理，能围绕目标发起攻击性测试并生成报告，README 用“又一个 AI 黑客？”反问，强调它不只是跑 nmap 写报告。开源版是 CLI 演示：安装后通过 onboard 配置模型与 API key，再启动核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、沙箱）并进入终端；BloodHound CE、Sliver C2、REA/Ghidra 等专业工具按需启动。另提供 MCP 接入 Claude Code/Codex，以及 PyPI 客户端 SDK，SDK 把 agent 工厂、中间件、工具与技能打包，通过 HTTP 调用运行时服务。

**核心能力与机制：**
- 自主红队 Agent，按目标开展攻击性测试并组织攻击链，而非只运行单一扫描命令。
- CLI 交互界面提供 /plan、/mode red|blue、/sessions、/resume 等命令，支持规划、模式切换与会话续接。
- 可通过 MCP 服务器接入 Claude Code 或 Codex，并用 decepticon skill install 安装操作指南。
- 提供 PyPI 客户端 SDK，可构建产品、研究集成或自定义编排器，并可选 Neo4j 知识图谱攻击链工具。

- **技术生态**：Python / LangChain / LangGraph / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：先装 Docker 与 Docker Compose v2；macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置 provider、API key 与模型配置，最后运行 decepticon 启动核心栈并进入 CLI。Windows 可用 install.ps1 并在 PowerShell 执行 onboard 与 decepticon。
- **适合人群**：适合红队、渗透测试与 AI 安全研究者，关注自主 Agent 工作流、MCP 集成与 SDK 扩展。建议重点看攻击链编排、沙箱隔离、模型/服务配置，以及自托管 Web 工作空间的限制与授权流程。
- **客观备注**：依赖商业 LLM API 与 Docker 运行时，自主测试可能消耗较高算力与费用；使用须遵守目标授权与法律，且 README 称正在移植到 Rust并开发桌面应用，当前以 CLI/自托管服务为主。

---

## 每日趋势 #2 · [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · `连续上榜`

⭐ 107,017 · 今日 +3,193 · TypeScript · Apache-2.0

**定位：** HeyGen 开源 AI 视频编辑器：用 HTML/CSS/JS 写动画，经 CLI 或 Claude Code 等 Agent 生成、编辑并渲染出可逐帧修改的 MP4。

HyperFrames 是 HeyGen 推出的开源 AI 视频编辑框架（Apache 2.0），核心是把 HTML、CSS、JavaScript、媒体和可 seek 动画确定性渲染成 MP4。使用方式多样：浏览器或桌面的 HyperFrames Studio 免费版可无代码描述或素材生成视频；也可用 hyperframes CLI 或接入 Claude Code、Codex、Cursor 等 Agent 的 skills 操作；另有 MCP 接入聊天工具的 beta 模式。其特点是项目可逐帧修改，例如改标题、加快剪辑或换字幕，只改对应部分；无需 React。

**核心能力与机制：**
- 以 HTML、CSS、JavaScript、媒体和 seekable 动画为输入，确定性渲染为 MP4，适合脚本化视频编辑。
- 提供浏览器 Studio、桌面 Studio、CLI 及 AI Agent 技能四条使用路径，免费版含内置 HyperFrames agent。
- 支持用自有素材编辑、描述生成视频或改写已有视频，并可针对标题、剪辑速度、字幕等做局部修改。
- 可与 Claude Code、Codex、Cursor、Gemini CLI 等编码 Agent 配合，也提供 Claude、ChatGPT、Grok 的 beta 聊天模式。

- **技术生态**：TypeScript / HTML/CSS/JavaScript / FFmpeg / Claude Code / Codex / Apache-2.0
- **上手参考**：可尝试浏览器 Studio（免费 HeyGen 账号）或下载 Mac/Windows/Linux 桌面版；也可用 `npx skills add heygen-com/hyperframes` 让 Claude Code、Codex、Cursor 等 Agent 使用，并可手动运行 hyperframes CLI。
- **适合人群**：适合想用代码/脚本制作视频、或让 AI Agent 生成和编辑视频的开发者与创作者。建议重点看 CLI 与 Agent skills 文档、渲染流程及示例项目，确认本地环境、素材和模型/配额限制。
- **客观备注**：依赖 HeyGen 账号、云端模型/配额及宿主 Agent 能力；本地渲染可能较耗资源，且免费/付费额度与平台支持需按实际说明核对。

---

## 每日趋势 #3 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 273,099 · 今日 +672 · Python · Other

**定位：** Nous Research 推出的自我进化 AI 代理，能从经验创建并改进技能，跨会话记忆与用户建模，支持 CLI、Telegram 等多平台。

Hermes Agent 是 Nous Research 开发的自我改进 AI 代理，核心是闭环学习：复杂任务后自主创建技能，技能在使用中自我优化，代理会被提示持久化知识，并用 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，同时用 Honcho 进行对话式用户建模。它提供完整终端 TUI，并通过单个网关进程接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台，还内置 cron 定时自动化、子代理并行委派，以及本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等六种终端后端，可运行在 VPS、GPU 集群或无服务器环境。

**核心能力与机制：**
- 内置学习循环：从经验创建技能，使用中改进，并主动持久化知识，形成随使用深化的模型。
- 支持 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，统一由单个网关进程处理，含语音备忘录转写与跨平台会话延续。
- 内置 cron 调度器，可用自然语言配置每日报告、夜间备份和周度审计，并交付到任意平台。
- 可生成隔离子代理并行处理工作流，Desktop 可为子代理选择提供商、模型与限制；也支持通过 RPC 调用工具的 Python 脚本。

- **技术生态**：Python / Terminal TUI / FTS5 / LLM 工具调用 / Docker/SSH/Modal/Daytona/Vercel Sandbox / Telegram/Discord/Slack/WhatsApp/Signal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermes-agent.nousresearch.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天。
- **适合人群**：适合希望用 AI 代理处理长期任务、定时自动化并跨聊天平台使用的开发者与个人用户。建议重点看学习循环与记忆机制文档、终端后端与无服务器成本说明，以及子代理/多模型路由的配置与限制。
- **客观备注**：依赖外部模型提供商或自建端点，成本与可用性受模型和服务影响；不同终端后端与平台适配的配置、权限及无服务器计费需按文档确认。

---

## 每日趋势 #4 · [horizon-rust/horizon](https://github.com/horizon-rust/horizon) · `连续上榜`

⭐ 14,112 · 今日 +1,216 · Rust · Other

**定位：** 用 Rust 从零重写的 Minecraft 26.3 客户端/服务器，能打开原存档并连接原版与 Horizon 服务器。

Horizon 是 Minecraft 26.3 的 Rust 全新实现，主打在现有世界与服务器上游玩：生存、创造和硬核模式均可用，地形、怪物、村民和红stone 行为保持一致。README 称其可直接打开原版存档，并支持原版/Horizon 服务器、LAN 与邀请码好友世界，另有自定义模组、着色器包、远距离地形、HDR、控制器与动态光等扩展。运行形态上既有游戏客户端，也提供高性能低内存、启动快的专用服务器软件；但需自备 Minecraft: Java Edition 并先启动 26.3 一次，Horizon 不随附 Minecraft 文件。

**核心能力与机制：**
- 从零用 Rust 重写 Minecraft 26.3，声称保留原版地形、怪物、村民与红stone行为，并可打开原存档。
- 支持原版与 Horizon 服务器、LAN、邀请码好友世界，以及自托管服务器。
- 提供 Horizon 自定义模组系统、着色器包、图形预设、HDR、控制器和动态光等超越原版特性。
- 专用服务器主打高性能、低内存占用和近乎即时的启动，并有服务器基准测试。

- **技术生态**：Rust / Minecraft Java Edition 26.3 / 游戏引擎/方块世界 / Linux / Windows / macOS / 模组与着色器生态 / 专用服务器
- **上手参考**：README 未给出具体安装命令；需自备 Minecraft: Java Edition，安装 26.3 并启动一次，再从 playhorizon.dev 或官方 Releases 获取 Horizon。
- **适合人群**：适合 Minecraft Java 玩家、Rust 游戏引擎/模组开发者和服务器运维者；建议重点看存档兼容性、服务器基准、模组/着色器文档，以及与原版加速模组的对比测试。
- **客观备注**：需自备 Minecraft: Java Edition 并遵守其 EULA；非 Mojang/微软官方产品，许可与第三方依赖需单独注意。

---

## 每日趋势 #5 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 17,591 · 今日 +2,654 · TypeScript · AGPL-3.0

**定位：** 跨平台成人内容聚合客户端，面向成年用户统一检索图集、视频、音声、小说与游戏并完成阅读收藏。

针对成人内容分散在多站、需逐站搜索阅读的问题，HentaiPark以聚合客户端形态汇聚本子、里番、JAV、写真、视频、小说与游戏，支持跨站检索、榜单浏览、阅读播放、收藏追更与离线下载。内容来自第三方站点，应用不托管原站内容，站点能力以应用内显示为准。

**核心能力与机制：**
- 跨站检索与直达：按二次元、三次元和媒体类型筛选多站搜索，粘贴链接或番号直达作品，支持图片反搜找线索。
- 阅读观看与追更：漫画滚动翻页双页、视频选集倍速续播、小说书签标注朗读，收藏分组保留进度并订阅作者频道关键词。
- 离线隐私与翻译：下载漫画视频音声小说并导入导出CBZ、导出PDF，支持应用锁、无痕浏览、封面模糊与文本翻译。

- **技术生态**：TypeScript / Android / iOS / Windows / Web自部署
- **上手参考**：下载稳定版安装包，Android选arm64-v8a APK（7.0+），iOS 15+需签名IPA，Windows选x64/ARM64安装程序；安装后在发现页搜索或粘贴链接番号打开作品。
- **适合人群**：适合多站聚合阅读的成年用户，重点看SITES.md站点清单与PLATFORMS.md平台说明，确认站点能力与适配。
- **客观备注**：仅Android手机版推荐使用，平板及其他平台仍在验证，macOS无安装包，各端无自动同步，站点能力因站而异。

---

## 每日趋势 #6 · [obra/superpowers](https://github.com/obra/superpowers) · `新上榜`

⭐ 338,618 · 今日 +588 · Shell · MIT

**定位：** 面向编码 Agent 的软件开发方法论框架，通过可组合技能与初始指令，让 Agent 先澄清需求、设计、TDD 再实现。

Superpowers 给编码 Agent 装上一套可组合的技能和初始指令：Agent 开始构建时先询问真实目标，逐步提炼规格并分块展示，待你确认设计后生成实现计划，强调红绿 TDD、YAGNI 与 DRY；之后由 subagent-driven-development 驱动多个 Agent 逐任务实现、检查与复审，可能长时间自主推进。它不是单个 CLI 工具，而是可安装到 Claude Code、Codex、Cursor、Gemini CLI 等多个编码环境的插件/技能包，技能自动触发。

**核心能力与机制：**
- 工作流从需求澄清和规格确认开始，Agent 不会直接跳入写代码，而是先把模糊想法整理成可读规格。
- 计划阶段强调真正的红绿 TDD、YAGNI 和 DRY，面向后续逐任务实现与审查。
- 通过 subagent-driven-development 让多个 Agent 按计划执行任务、检查互相审查，支持长时间自主推进。
- 技能可自动触发，安装后无需手动调用特定命令即可让 Agent 遵循方法论。

- **技术生态**：Shell / Claude Code / Codex / Cursor / GitHub Copilot CLI / Agent Skills
- **上手参考**：按所用编码环境安装：Claude Code 可用官方插件市场执行 /plugin install superpowers@claude-plugins-official；其他平台如 Antigravity、Codex、Cursor 等有各自插件安装命令，需分别安装。
- **适合人群**：适合希望编码 Agent 更严格遵循需求澄清、设计评审和 TDD 流程的开发者与团队。建议重点看 Basic Workflow、What's Inside 以及各平台安装/更新文档，并对比不同 Agent 在多任务开发中的实际遵守程度。
- **客观备注**：依赖各编码 Agent/平台的插件或技能支持，安装与更新方式因环境差异；README 未说明离线或无 Agent 宿主的独立使用方式。

---

## 每日趋势 #7 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 41,308 · 今日 +968 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出存入 SQLite 索引并按需检索，减少上下文消耗。

它在本地沙箱中运行 Agent 的文件读取、命令执行和页面抓取，完整输出写入机器上的 SQLite 索引（每项目一个 context.db），再只把 Agent 请求的相关部分交给上下文。支持 Code Mode：Agent 写短脚本处理数据，仅脚本打印内容进入上下文。适配 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent，安装后可离线使用，数据与使用信息不离开本机。

**核心能力与机制：**
- 工具输出先进入本地 SQLite 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 用短脚本处理数据，只有脚本打印内容进入上下文。
- 在 36 条原始输出不小于 10 KB 的测试行中，中等回复较原始输出小 99.4%。
- 零遥测，索引存于 ~/.context-mode，安装后可离线运行沙箱、文件索引与搜索。

- **技术生态**：JavaScript/Node.js / SQLite FTS5 / 本地沙箱 / Claude Code / Codex CLI / MCP
- **上手参考**：需 Node 24.15.0 或更高；Windows 另需 Git for Windows（Git Bash）。按所用 Agent 复制 README 对应安装命令，包名与命令为 context-mode，安装后可用 doctor 检查环境。
- **适合人群**：适合使用 Claude Code、Codex 等编码 Agent、且常处理大体积命令或文件输出的开发者。建议重点看各 Agent 的安装/更新/移除步骤、Code Mode 工作原理，以及 36 行基准测试的原始数据与测试方法。
- **客观备注**：采用源可用而非 OSI 许可证，商业使用前需核对许可条款；依赖 Node 24.15+ 及部分 Agent 的钩子/插件机制，Windows 需 Git Bash。

---

## 每日趋势 #8 · [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) · `连续上榜`

⭐ 49,498 · 今日 +76 · Python · MIT

**定位：** 面向金融行情K线的开源基础模型，用分层离散标记和自回归Transformer预测OHLCV序列，适合量化与回测研究。

Kronos 是一个面向金融市场“语言”（K线序列）的 decoder-only 基础模型家族，针对行情高噪声特点预训练。两阶段框架：先用专用 tokenizer 把多维OHLCV连续数据量化为层级离散标记，再用大规模自回归Transformer在这些标记上预训练，可统一服务多种量化任务。提供 mini/small/base/large 等不同容量模型，均可从 Hugging Face 获取；README 给出 Python 3.10+ 环境、pip 安装及 KronosPredictor 调用示例，用于加载模型、预处理、预测与反归一化。

**核心能力与机制：**
- 首个开源金融K线基础模型，声称在45+全球交易所数据上预训练，面向OHLCV K线序列。
- 两阶段设计：tokenizer 将连续多维K线数据量化为层级离散标记，降低Transformer建模复杂度。
- 提供Kronos-mini（4.1M）、small（24.7M）、base（102.3M）等模型，上下文长度分别为2048/512/512，可从Hugging Face加载。
- KronosPredictor 封装数据预处理、归一化、预测与反归一化，README 示例用 pandas DataFrame 含 open/high/low/close 列做预测。

- **技术生态**：Python / PyTorch / Hugging Face Hub / pandas / Transformer / 离散标记/Tokenizer
- **上手参考**：安装 Python 3.10+ 后执行 pip install -r requirements.txt；再按 README 用 KronosTokenizer.from_pretrained 和 Kronos.from_pretrained 加载模型，实例化 KronosPredictor，并传入含 open/high/low/close 列的 pandas DataFrame 调用 predict。
- **适合人群**：适合关注金融时间序列、量化建模与基础模型的开发者和研究者；建议重点看论文/模型卡、tokenizer 与预测示例，以及不同模型在自己数据上的表现对比。
- **客观备注**：README 未给出预测准确性或成本数据；大模型推理可能需较算力，且金融预测存在高不确定性，需自行验证。

---

## 每日趋势 #9 · [mattpocock/skills](https://github.com/mattpocock/skills) · `新上榜`

⭐ 348,465 · 今日 +953 · Shell · MIT

**定位：** 一套面向真实工程开发的 Agent 技能包，帮开发者用提问对齐需求、控制流程，减少 AI 编码中的偏差与冗余。

这是一组可组合、可裁剪的 Agent 技能（如 /grill-me、/grill-with-docs、/triage 等），面向 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他支持 Agent 的开发者。它们针对常见失败模式：需求对齐不足、Agent 过度啰嗦、流程被重型框架接管。安装后可在项目里运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置，再按技能使用。定位是把控制权留给开发者，而不是用大型流程框架替你决定怎么做。

**核心能力与机制：**
- 提供 /grill-me 与 /grill-with-docs：先让 Agent 向开发者提问，明确需求与变更，降低需求对齐失败。
- 技能设计为小巧、易适配、可组合，并声明可用于任何模型，便按需修改和自用。
- 提供 /triage 等技能处理问题分类与标签，并通过 /setup-matt-pocock-skills 配置问题追踪器、标签和文档保存位置。
- 支持多 Agent 安装与更新：Claude Code、Codex、GitHub Copilot、Gemini CLI，或用 npx skills 安装到其他编辑器/Agent。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按 Agent 安装插件/技能：如 Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；其他 Agent 可用 npx skills@latest add mattpocock/skills -a。安装后在代理中运行 /setup-matt-pocock-skills 配置问题追踪器、标签与文档位置。
- **适合人群**：适合经常用 Claude Code、Codex 等 Agent 做真实编码、希望更好控制需求与流程的开发者。建议重点看 /grill-me、/grill-with-docs、/triage 的技能说明，以及不同 Agent 的安装与更新差异。
- **客观备注**：依赖各 Agent 插件/技能安装机制与模型能力；不同平台更新方式和兼容性可能不同，需按环境配置。

---

## 每日趋势 #10 · [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) · `新上榜`

⭐ 1,957 · 今日 +621 · Rust · MIT

**定位：** 用 Rust 编写的原生 Microsoft Teams 客户端，支持 Windows、Linux、macOS，登录后即可使用 Teams 聊天、通话与日历。

Rusty Teams 是一个非官方的原生 Microsoft Teams 桌面客户端，基于 Rust 开发，运行在 Windows、Linux 和 macOS 上。它复用 Teams 网页应用的 Web API，登录后即可访问已有的工作租户数据；启动时从本地缓存读取内容，再通过 Teams 实时套接字同步。应用提供聊天、频道、消息、通话、会议和 Outlook/Google 日历等功能，并可选启用本地 MCP 服务器，让代理读取用户授权的聊天并提出回复或反应。

**核心能力与机制：**
- 从本地缓存启动并通过 Teams 实时套接字同步，支持聊天、频道帖子、@提及、反应、活动 feed 和离线全文搜索。
- 支持 1:1 和群组通话、加入会议、视频、屏幕共享、背景虚化、实时字幕以及组织者控制。
- 可选本地 MCP 服务器，代理只读取用户允许的聊天并提出回复或反应，由用户发送；还能从消息工具栏交给编码代理 CLI。
- 支持 Markdown 快捷输入、草稿重启保留、定时发送、已读回执、输入状态、在线状态和日历合并。

- **技术生态**：Rust / GPUI / Microsoft Teams Web API / MCP / WebView2 / Tray/StatusNotifierItem
- **上手参考**：从 Releases 下载对应平台构建（Windows .exe、Linux tar.gz/AppImage/deb/rpm/Arch/Flatpak、macOS .app），用工作账号登录；Linux/macOS 默认用浏览器完成登录。
- **适合人群**：适合希望使用原生桌面客户端、且已在 Teams 工作账号中使用的开发者和团队用户。建议重点看其与 Teams 网页版的功能覆盖、MCP 代理权限与 Linux 屏幕共享/托盘适配。
- **客观备注**：非官方且依赖 Teams 网页 API，API 可能随时变化；Linux/macOS 登录依赖浏览器，通话需 glib，功能与平台适配可能因版本而异。

---

## 每日趋势 #11 · [openai/plugins](https://github.com/openai/plugins) · `新上榜`

⭐ 9,292 · 今日 +106 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供 Figma、Notion、移动端与 Web 开发等可安装插件，帮助开发者扩展 Codex 工作流。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需带 .codex-plugin/plugin.json 清单，可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场在 .agents/plugins/marketplace.json 并指向 plugins/，API 密钥登录用户另有 api_marketplace.json。示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 开发、Web 部署与支付、Expo/React Native 等，偏可安装的插件/技能/MCP 组合，而非通用运行时。

**核心能力与机制：**
- plugins/figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则，面向设计与代码协作。
- plugins/notion 示例覆盖规划、研究、会议与知识捕获，适合知识管理与文档工作流。
- plugins/build-ios-apps 与 build-macos-apps 提供 SwiftUI/AppKit 实现、重构、性能调试、构建运行调试与打包指导。
- plugins/build-web-apps 涉及部署、UI、支付与数据库流程；plugins/expo 覆盖 Expo/React Native、SDK 升级、EAS 与 Codex Run 动作。

- **技术生态**：JavaScript / Codex / Plugin / MCP / Skills / SwiftUI
- **适合人群**：适合使用 Codex 并希望了解插件/技能/MCP 集成写法的开发者与团队；建议重点看各插件的 plugin.json 清单、skills 与 MCP 配置，以及示例与官方市场文档的差异。
- **客观备注**：仓库主要是示例与市场配置，未标注许可证；实际使用可能依赖 Codex 平台、MCP/技能服务及各目标服务账号与 API 密钥。

---

## 每周趋势 #3 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 20,624 · 本周 +7,804 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac/PC 也能跑大模型。

Magnitude 是一个开源本地推理引擎，面向想在自家硬件上运行开源大模型的开发者和 Agent 用户。它把稀疏 MoE 模型拆成多个专家分层：GPU 存共享层和常用专家，系统 RAM 存下一层，NVMe SSD 存其余部分，并预测预取下一 token 需要的专家。它还会在下载模型时自动编译优化内核、匹配推测解码草稿，并自动配置硬件，无需手动调参。提供桌面应用、headless CLI 和 Docker，能一键接入 Pi、OpenCode、Codex、Claude Code 等 Agent。

**核心能力与机制：**
- 把模型专家分层存放在 GPU VRAM、系统 RAM 和 NVMe SSD，按 token 预测并预取，支持内存小于模型的运行。
- 在下载模型时自动针对具体芯片编译和优化内核，并为每个模型匹配最佳推测解码草稿。
- 面向并发 Agent 设计，灵活使用 KV 内存和共享前缀缓存；一键连接 Pi、OpenCode、Hermes、Codex、Claude Code 等。
- 支持 Apple Silicon、NVIDIA、AMD、Intel GPU 或纯 CPU，运行于 macOS、Linux、Windows；免费、私有、Apache 2.0。

- **技术生态**：Rust / GGUF / Hugging Face / GPU / RAM / NVMe 分层推理 / MoE 专家预取 / 推测解码 / Docker / CLI / 桌面应用
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；也可用 curl -fsSL https://magnitude.dev/install.sh | sh（macOS/Linux）或 PowerShell 的 irm https://magnitude.dev/install.ps1 | iex 安装 CLI，Docker 安装见文档。
- **适合人群**：适合希望在普通 Mac/PC 本地跑开源大模型、并给现有 Agent 接入本地推理的开发者。进仓库可重点看分层专家流式与预取的实现、自动内核调优逻辑，以及不同硬件/模型的基准测试与 Agent 接入文档。
- **客观备注**：性能依赖 GPU VRAM、RAM 和 SSD 速度；模型需属于支持的 GGUF 家族，且部分能力可能随硬件和模型变化。

---

## 每周趋势 #4 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 25,099 · 本周 +5,036 · Python · Apache-2.0

**定位：** 让 AI 助手进入 Slack、Discord、Telegram、微信等聊天平台，通过工作流、Agent、知识库和插件处理社区、团队与客服任务。

LangBot 是一个可自托管的开源 AI 机器人平台，把大模型能力接入常见聊天应用。你可以选择聊天平台、接入模型或已有 Dify/n8n/Langflow 流程，再通过可视化工作流、Agent、知识库和插件让机器人回答问题、处理群聊、定时提醒或客服请求；它提供云端、桌面版、CLI 一键安装和 Docker Compose 等运行形态，适合不想自己写适配代码的团队。

**核心能力与机制：**
- 支持 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉等聊天平台，部分由社区维护适配器覆盖更多平台。
- 可通过可视化画布构建工作流，按时间或平台事件触发提醒、报名、告警转发等自动化，也可接入现有 n8n 流程。
- 知识库可存放产品指南、FAQ 和价格，让机器人在客服或公众号场景回答常见问题；也可连接 Dify、Coze、Claude、Gemini、Ollama 等模型或服务。
- 提供云端、macOS/Windows 桌面版（beta）、lbctl 命令行和 Docker Compose 等部署方式，桌面版无需自装 Python 或 Docker。

- **技术生态**：Python / Docker / lbctl / LangBot CLI / Dify / n8n / Langflow
- **上手参考**：推荐使用 cloud.langbot.app，无需代码或服务器；也可下载 macOS/Windows 桌面版（beta）。自托管可运行 curl -fsSL https://langbot.app/install.sh | bash（macOS/Linux）或 PowerShell 中的 install.ps1，完成后打开 http://localhost:5300；或克隆仓库进入 docker 目录执行 docker compose --profile default up -d。
- **适合人群**：适合希望把 AI 放进现有聊天群、客服或团队协作、又不想从零开发平台适配的开发者和运维者；进仓库可重点看多平台适配器、工作流/Agent 编排、知识库与插件扩展，以及云端/自托管部署差异。
- **客观备注**：桌面版仅在计算机开启时运行，需 24/7 服务应用云端或服务器部署；部分平台适配由社区维护，功能与维护程度可能不一致。

---

## 每周趋势 #5 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 95,047 · 本周 +3,337 · TypeScript · AGPL-3.0

**定位：** 开源实时全球情报仪表盘，聚合新闻、地缘冲突、航运与市场数据，面向需要一屏掌控世界态势的用户。

World Monitor 把多源 OSINT 与新闻聚合到一个统一地图界面，覆盖冲突、海运航线、航空、市场、网络与气候等层。提供 Web 免费版、Tauri 桌面端、终端仪表盘（npx worldmonitor）与 CLI，并内置 MCP 服务器与 REST API；自托管可用 Docker 运行，数据与 LLM 可接入自己的密钥或 Ollama。免费版地图层与 MCP 调用有限，Pro 解锁更多层、AI 分析与告警。

**核心能力与机制：**
- 单一实时地图整合新闻/OSINT 来源与冲突、海运、航空、市场、网络、气候等数据层。
- 提供 Web、Tauri 桌面、终端仪表盘与 CLI 多种使用形态，MCP 支持外部调用。
- 自托管走 Docker，支持本地 Ollama 或自定义 OpenAI 兼容端点做本地 AI。
- 免费版无需注册即可使用主界面，Pro 提供 AI 分析、定时摘要与告警等增强能力。

- **技术生态**：TypeScript / React/Next.js（Web 应用） / Tauri（桌面端） / Docker / MCP Server / REST API
- **上手参考**：Web 版直接访问 worldmonitor.app（无需注册）；终端仪表盘可用 npx worldmonitor；CLI 可 npm install -g worldmonitor 或 brew install worldmonitor；自托管参考 README 的 Docker 方式并准备数据/LLM 密钥。
- **适合人群**：适合地缘政治、航运、市场监控或安全情报关注者，以及希望自托管数据与 AI 的开发者。建议重点看自托管 Docker 配置、MCP/REST 接口文档与免费/Pro 功能差异表。
- **客观备注**：免费版数据层与 MCP 调用有限，Pro/REST API 需付费；自托管需自备基础设施与密钥，AI 能力依赖本地或兼容端点。

---

## 每周趋势 #6 · [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) · `连续上榜`

⭐ 9,402 · 本周 +3,996 · TypeScript · AGPL-3.0

**定位：** 一款免费开源的桌面 AI 工作台，集成本地聊天、图像/视频生成与编程代理，无需 Docker、终端或云端。

这是一款面向普通用户的桌面 AI 应用，把本地聊天、图像与视频生成、以及编程代理整合到同一个界面，适合不想用终端或 Docker 的人。安装后选择模型即可运行，聊天在大多数 8GB 内存的 PC 上可行，图像生成需要 6~8GB 显存，较大视频模型需 12GB 以上。若本地显存不够，可用应用内可选的 LU Cloud 调用托管 GPU，提供一次性积分包或月付方案，本地模式仍免费。

**核心能力与机制：**
- 一个桌面应用覆盖聊天、图像/视频生成和编程代理，支持 Windows、Linux、macOS（Apple Silicon，Beta）与 Android。
- 本地模式全部在本机运行，无需 Docker、终端或配置文件，免费开源（AGPL-3.0），本地使用不需账号。
- 编程代理会先展示 diff，再由 agent 模式执行具体操作；聊天可生成图片，图像与视频可在同一窗口处理。
- 提供可选 LU Cloud 托管大模型，适合本地硬件不足者；本地模式保持免费。

- **技术生态**：TypeScript / 桌面应用（Electron 类桌面壳，README 未明确） / 本地大模型推理 / 图像与视频生成 / 编程代理/代码 diff 展示 / LU Cloud 托管 GPU 选项
- **上手参考**：从 GitHub Releases 下载最新构建：Windows 用 setup.exe 或 msi，Linux 用 AppImage/deb/rpm，macOS Apple Silicon 用 dmg（Beta），Android 用 apk；安装后选择模型即可开始使用。
- **适合人群**：适合希望在本机用 AI、又不想折腾 Docker/终端的开发者与普通用户；进仓库可重点看下载与平台兼容表、模型硬件要求，以及本地与 LU Cloud 的对比与安全/签名说明。
- **客观备注**：图像/视频生成对显存要求高（6~8GB，视频模型 12GB+）；macOS 与 Android 仍处 Beta/非应用商店分发，部分功能未完全测试；大模型若走 LU Cloud 需付费。

---

## 每周趋势 #7 · [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · `连续上榜`

⭐ 12,793 · 本周 +3,050 · Python · MIT

**定位：** 一个 Agent 技能：把任何流程、想法或问题设计成以文件夹结构为 agent 架构的 ICM 工作区，或重组已有文件夹。

ICM（Interpretable Context Methodology）用编号文件夹表示流程顺序，用层级控制上下文范围，用普通 Markdown 保存状态，让单个 agent 按需读取正确文件，替代多 agent 编排代码。该技能提供 Build 模式（从你的描述提取阶段、校验与稳定/每运行内容，生成最小工作区）和 Restructure 模式（审计现有文件，分类为 catalog/contract/factory/product/dead，找出引用关系，提出迁移图供批准后迁移并校验）。工作区以 AGENTS.md 为入口，依赖通用 Agent Skills 格式，可在 Codex、Claude Code、Gemini CLI、Cursor、Copilot 等读取 SKILL.md 的 agent 中使用。

**核心能力与机制：**
- 用三个原语构建：sequence（编号步骤，输出作为下一步输入）、shelf（同形文件文件夹）、catalog（指向下层的小文件），并组合出 Pipeline、Record library、Knowledge bundle、Context map、System map 等可嵌套形式。
- 每个步骤以 check 结束（人工、脚本或小模型），错误在下一步放大前被拦截；结果用 walk test 校验：无记忆的 agent 仅凭文件就能定位、行动并报告状态。
- 提供可选标准库 Python 3 脚本，检查链接与输入路径、生成交互式工作区图、生成索引，并按来源核对引文；无 shell 的 agent 可跳过。
- 工作区只是普通文件夹和 Markdown，AGENTS.md 作为入口，其他工具可通过一行指针找到；不依赖单一厂商。

- **技术生态**：Python 3（标准库脚本） / Markdown / Agent Skills / SKILL.md / AGENTS.md / Git 仓库
- **上手参考**：保留文件夹名 icm-architect（技能名须与文件夹一致），将该文件夹放入目标 agent 的 skills 目录（如 Codex 的 ~/.agents/skills/、Claude Code 的 ~/.claude/skills/、Gemini CLI 的 ~/.gemini/skills/ 等）；然后让 agent 执行“ICM this”“structure this for agents”或“build me a workspace for X”。
- **适合人群**：适合希望用文件夹和 Markdown 组织 agent 工作流、减少编排代码的开发者与知识管理者。进仓库可重点看 SKILL.md 的路由与方法、references 细节、assets/templates 起点，以及 scripts 的校验与 walk test 用法，并对比现有多 agent 框架在可解释性与迁移上的差异。
- **客观备注**：主要依赖 agent 读取 SKILL.md 与工作区文件的能力；脚本为可选且需 shell，部分 agent 无 shell 时需跳过；迁移涉及批准与校验，操作前需审阅迁移图。

---

## 每周趋势 #8 · [stablyai/orca](https://github.com/stablyai/orca) · `连续上榜`

⭐ 186,494 · 本周 +19,879 · TypeScript · MIT

**定位：** Orca 是一款开源 agent IDE，能用自有订阅运行 Claude Code、Codex 等多机器上的 AI 机器人，支持 Slack、手机和远程协作。

Orca 把 AI 代理放进 agent IDE：可在聊天界面或原始 CLI 中运行 Claude Code、Codex 等 agent，并能在两者间切换而不丢上下文。它支持编排一个大任务由代理拆分、启动多个工作区 worker 并汇总结果，也能配合远程服务器、SSH 主机或云 VM 运行，让代理在笔记本睡眠时继续工作。另有移动 app 通知与回复、diff 审批与行内注释、Git 提交/PR 草稿、并行 worktree、设计模式复制 HTML/样式/选择器、CLI 自动化等能力。

**核心能力与机制：**
- 可在 Slack、Linear 或 GitHub 请求机器人修 bug，返回已测试的 PR，并在 Orca 中审查或介入。
- 一个大任务可由代理拆分，在各自工作区启动 worker 代理，再把结果汇总回来。
- 可配对远程 Orca Server、使用 SSH 主机或给 worktree 分配云 VM，代理在笔记本睡眠时仍可运行。
- 可审查 diff、在具体变更行留注并把反馈发回代理；也能从 diff 起草提交信息和 PR，并把失败检查或评审评论发回修复。

- **技术生态**：TypeScript / Claude Code / Codex / GitHub / Linear / Slack
- **上手参考**：README 未提供具体安装命令；可从项目页面下载 Orca，或查看官方文档与移动应用安装说明。
- **适合人群**：适合需要用自有 API 订阅运行多代理、跨机器并行开发并审查 AI 产出的开发者。建议重点看编排、worktree、远程运行、Git/PR 集成与安全文档，以及官方对比测试。
- **客观备注**：依赖你自有的 Claude Code、Codex 等订阅或服务，可能产生 API/账户成本；移动应用仍处早期版本，且需按平台配置配对与远程运行环境。

---

## 每周趋势 #9 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `连续上榜`

⭐ 7,456 · 本周 +2,937 · C++ · MIT

**定位：** 面向 NVIDIA Blackwell GPU 的本地大模型推理引擎，支持 MoE 专家放入系统 RAM，并兼容 OpenAI 与 Anthropic API。

Basalt 是面向 NVIDIA Blackwell 显卡（sm_120，含 DGX Spark/RTX Spark 的 Arm64 集成 Blackwell sm_121）的本地 LLM 推理引擎，可运行多个指定模型；当模型超出 VRAM 时，MoE 专家可放入系统 RAM，支持多 GPU。以服务器形态运行，提供 OpenAI 和 Anthropic 兼容 API，便于已有客户端接入。README 列出模型、硬件与驱动/CUDA 要求，并提供 doctor 诊断与 serve 启动流程。

**核心能力与机制：**
- 面向 NVIDIA Blackwell GPU（sm_120）及 DGX Spark/RTX Spark 的 Arm64 集成 Blackwell（sm_121）运行。
- 支持模型超出 VRAM 时，将 MoE 专家放入系统 RAM，并可选用更多 GPU。
- 服务器同时兼容 OpenAI 和 Anthropic API，便于现有客户端接入。
- 提供 basalt doctor 诊断驱动、GPU、cuBLAS、Python 包等缺失项及修复提示。

- **技术生态**：C++ / NVIDIA Blackwell GPU / CUDA 13 / cuBLAS / OpenAI API / Anthropic API / CMake / Ninja
- **上手参考**：从 Releases 解压预构建包，进入目录用 uv sync 建立 Python 环境；或克隆源码后运行 cmake --workflow --preset release 构建。然后执行 bin/basalt doctor 检查环境，再用 basalt serve --config basalt_config.json 启动服务。
- **适合人群**：适合使用 NVIDIA Blackwell 本地/边缘硬件运行大模型、并希望兼容 OpenAI/Anthropic 客户端的开发者。建议重点看平台与构建文档、模型配置及 doctor 诊断流程，并关注 MoE 专家卸载到系统 RAM 的实际表现。
- **客观备注**：仅支持 NVIDIA Blackwell 及特定 Arm64 设备，需较新 NVIDIA 驱动、CUDA 13/cuBLAS 与足够系统 RAM；预构建 Linux 包对 glibc 版本有要求。

---

## 每周趋势 #10 · [hindsightai/hindsight](https://github.com/hindsightai/hindsight) · `新上榜`

⭐ 73,744 · 本周 +8,856 · Python · MIT

**定位：** 面向 AI Agent 的记忆系统，让智能体随时间学习而非只回忆对话，替代 RAG 与知识图谱的记忆方案。

Hindsight 是一个面向 AI Agent 的记忆系统，核心目标是让智能体随时间学习，而不只是回忆对话历史。它提供 retain、recall、reflect 三类操作，结合 observations、mental models/pages、decision models 与 banks 等概念组织记忆，主张在长期记忆任务上优于 RAG 和知识图谱类方案。运行形态包括 Docker 服务器（API 端口 8888、UI 端口 9999）、Python 嵌入式模式（无需服务器），并支持 MCP、LLM 包装器及多平台集成。

**核心能力与机制：**
- 以长期记忆为核心，主张在 LongMemEval 基准上达到最先进性能，并称其结果已由 Virginia Tech 合作方与 Washington Post 复现。
- 提供 retain / recall / reflect 三类记忆操作，配合 observations、mental models/pages、decision models 与 banks 组织记忆。
- 支持 25+ LLM 提供商，包括 OpenAI、Anthropic、Gemini、Ollama、LM Studio、LM Studio 等本地与网关方式，并可用现有订阅如 Codex、Claude Code、Cursor、GitHub Copilot。
- 提供 Docker 服务器、Python 嵌入式（无需服务器）、MCP 服务器及多平台集成，便于接入现有 Agent。

- **技术生态**：Python / Docker / PostgreSQL / LLM 集成 / MCP / MIT 许可
- **上手参考**：导出 OPENAI_API_KEY，运行 docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY -v hindsight-data:/home/hindsight/.pg0 images.hindsight.ai/hindsight:latest；随后访问 API http://localhost:8888 与 UI http://localhost:9999。
- **适合人群**：适合正在为 Agent 设计长期记忆、需要对比 RAG/知识图谱方案的开发者与团队；建议重点看 LongMemEval 基准与实测延迟/成本数据、存储与部署文档，以及 retain/recall/reflect 的具体实现。
- **客观备注**：依赖外部 LLM 服务或本地模型，成本与延迟受模型影响；README 称基准成绩含自报数据，需自行验证生产适配与存储方案。

---

## 每周趋势 #11 · [unslothai/unsloth](https://github.com/unslothai/unsloth) · `新上榜`

⭐ 84,250 · 本周 +1,846 · Python · Apache-2.0

**定位：** 面向本地开发者的桌面应用，可在本地快速运行与训练大模型和扩散模型，免云端部署。

Unsloth桌面应用解决运行训练大模型需命令行配置的痛点。支持Windows、Linux、WSL、macOS及NVIDIA/AMD/Intel/CPU与Vulkan后端。靠自定义内核和MoE卸载加速推理，覆盖LLM、GGUF、MLX、扩散模型，并可接Agent工具。

**核心能力与机制：**
- 自定义内核与MoE卸载加速，Qwen4在RTX 5090达400 tok/s，支持DeepSeek-V4.1。
- 本地模型可接入Claude Code、Codex与MCP，支持工具调用和代码执行，构建Agent工作流。
- 运行训练LLM、MLX、GGUF、NVFP4、FP8、扩散、嵌入与音频模型，含Qwen4、Gemma 4等。

- **技术生态**：GGUF / MLX / Vulkan / FP8/NVFP4 / Claude Code / MCP
- **上手参考**：下载桌面版或GitHub Releases，或用curl/PowerShell脚本安装；也支持Docker、Homebrew与winget。
- **适合人群**：适合想在本地跑模型、做微调或接Agent的开发者，建议重点看Quickstart、模型文档与推理速度说明。
- **客观备注**：PowerShell脚本安装可能被端点防护拦截，建议改用winget；高速数据基于RTX 5090测试。

---

## 每周趋势 #12 · [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) · `新上榜`

⭐ 1,678 · 本周 +446 · Python · Apache-2.0

**定位：** Salesforce 维护的 Agent Skills 与插件库，面向用 AI 工具构建 Salesforce 应用，覆盖 Apex、Flow、LWC 等开发流程。

该仓库提供 Salesforce 官方与社区贡献的 agent skills、builder 插件及示例应用，帮助 AI 编码工具完成从自然语言需求到构建、测试、部署 Salesforce 应用的流程。skills 目录存放按任务组织的可执行工作流，plugins/builder 把技能与 agents、hooks、commands、MCP 服务器等打包，由各 AI 客户端按插件 manifest 加载支持的组件。主要面向 Agentforce Vibes，也可用于支持 skills 的 Claude Code、Codex、Cursor、OpenCode 等工具。

**核心能力与机制：**
- 技能覆盖 Agentforce 代理、Lightning 应用、Flow、Apex、SOQL、LWC、UI 包、对象字段与权限集等 Salesforce 开发场景。
- builder 插件将技能与 agents、hooks、commands、MCP 服务器等能力打包，客户端按插件 manifest 加载。
- 提供从自然语言请求到已部署应用的演示，含 Claude Code 与 Codex CLI 构建 Lightning 应用及 React 应用的短视频。
- 支持通过 npx skills add forcedotcom/sf-skills 安装独立技能，也可使用 Salesforce Development 插件获得引导式工作流与集成工具。

- **技术生态**：Python / Salesforce Platform / Agentforce / Lightning Web Components (LWC) / Apex / Model Context Protocol (MCP)
- **上手参考**：README 给出：npx skills add forcedotcom/sf-skills 安装独立技能；Claude Code 或 Codex 则按 Salesforce Development 插件安装指南及插件 README 设置。
- **适合人群**：适合正在用 AI 编码工具开发 Salesforce 应用的开发者，建议重点看 salesforce-development 插件文档、技能结构及 Claude Code/Codex 安装与生命周期说明，并核对当前版本兼容性。
- **客观备注**：仓库变化频繁，技能与插件可能被重命名、重构或移除，不保证与 GA 平台 API 相同的稳定性；fork 或同步后可能与上游冲突。

---

## 7天新星 #1 · [tiann/iDroid](https://github.com/tiann/iDroid) · `连续上榜`

⭐ 14,095 · 7天新星 · C++ · GPL-3.0

**定位：** 在 Android 普通 App 内原生运行未修改的 iOS 系统，无需 root、刷机或 CPU 模拟，面向想在手机上体验 iOS 的用户。

iDroid 让 Android 手机在普通 App 沙箱里跑完整 iOS 系统（可到主界面与 App），不刷机、不 root、无 CPU 模拟。由于 Android 与 iPhone 均为 arm64，它只替换内核：用名为 ikernel 的小程序承担 Apple XNU 的职责，通过 seccomp 拦截 iOS 系统调用并用 BSD 调用、Mach IPC、IOKit 等方式回答；iOS 进程以 Linux 进程形式运行并共享内核状态。图形上，支持的 GPU 把 Metal 经由 reims-vgpu 与 metal2vulkan 转成 Vulkan 并加速渲染，否则可选 CPU 渲染。显示、触控、音量键、扬声器与运动传感器等硬件直接暴露给 iOS。App 内引导自动检查设备，需 arm64（含 LSE 原子）、特定 Linux 内核、6 GB 以上内存、约 50 GB 空闲空间及 Android 11+ 与支持的 GPU；iOS 固件由 App 从 Apple 服务器下载，项目不含 Apple 软件。

**核心能力与机制：**
- 无需 root、刷机，iOS 在普通 App 内运行，Android 系统与数据不受影响；切后台可保持 iOS 运行，强制停止或卸载会干净关闭。
- iOS 代码直接在手机 arm64 CPU 上执行，无指令翻译；初始设置后可在一分钟内启动到主界面。
- 支持的 GPU 上以 Vulkan 运行 Metal，最高可达屏幕刷新率（README 称最高 120 FPS）；不支持的 GPU 可选 CPU 渲染，但很慢。
- 可安装未加密的 .ipa（及 .tipa）到主界面；App Store 下载的加密应用无法运行，且不提供 TrollStore 权限。

- **技术生态**：C++ / Android / iOS / arm64 / Linux / Vulkan
- **上手参考**：从项目下载 APK 安装；在 App 内按设置向导自动检查设备，下载 iOS 固件并完成初始设置；随后可启动 iOS 到主界面。README 未给出具体命令。
- **适合人群**：适合对跨系统实验、移动端虚拟化与底层内核/图形移植感兴趣的开发者与爱好者；进仓库可重点看 docs/architecture.md、gpu/README.md 与 KNOWN-ISSUES.md，核对设备/GPU 兼容性与已知限制。
- **客观备注**：仍在开发中，存在粗糙边缘与缺失功能；需特定 arm64 设备、Linux 内核、6 GB 内存、约 50 GB 空间及支持的 GPU，CPU 渲染很慢；仅支持未加密 IPA，且不提供 TrollStore 权限。

---

## 7天新星 #2 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `新上榜`

⭐ 8,501 · 7天新星 · Python · MIT

**定位：** 面向 macOS 的免费开源语音与屏幕智能体，用自然语音操作电脑，支持任意大模型并可 dry-run 预演。

Freefall 是 macOS 上的语音加屏幕代理：持续流式传输屏幕变化帧与语音部分转写，先由快速决策模型判断是否需要介入、是否危险，再由规划模型生成每条可执行命令，经安全门（规则、风险、确认）后交给鼠标键盘执行。支持 Dry-run、Background、Drive、Guide 四种模式，回答默认只显示在屏幕，语音回复可选。可接 OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或兼容 OpenAI 的服务器，也可用已登录的 Codex CLI 免 API key 使用。

**核心能力与机制：**
- 屏幕用 ScreenCaptureKit 仅发送变化帧，缩放并带时间戳，支持 Retina 与多显示器。
- 规划模型一行一条命令，边写边执行；快速决策模型处理简单判断，降低大模型负担。
- 提供 Dry-run 预演：在真实屏幕上规划并显示拟执行位置，点击前不会真的操作。
- 四种输入模式：Dry-run、Background（其他应用内操作、指针不动）、Drive、Guide（只解释指向不行动）。

- **技术生态**：Python / macOS / ScreenCaptureKit / MCP / LLM / OpenAI-compatible API
- **上手参考**：macOS 14+ 可用一行安装：curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh（会校验 SHA-256 且无需 sudo）。也可克隆后运行 make app 构建 Freefall.app；首次打开未签名应用需在系统设置隐私与安全中点 Open Anyway。
- **适合人群**：适合想用语音控制 Mac、希望用自己选择模型且能先预演的开发者与用户。建议重点看安全门与确认机制、四种模式差异，以及 provider 适配与费用/隐私说明。
- **客观备注**：仅 macOS 14+ 正式支持，Windows/Linux 仍为预览；未签名需手动开放，且依赖所选模型 API 可能产生费用。

---

## 7天新星 #3 · [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) · `连续上榜`

⭐ 7,023 · 7天新星 · Python · MIT

**定位：** 一行命令检测设备并自动挑选、安装本地无审查 LLM，配 Ollama 免费离线私密运行。

all-uncensored-ai 是一个 Python 工具，面向希望在自己电脑或手机上运行本地模型、避免云服务拒答和数据外泄的用户。它读取 GPU、内存和磁盘空间，从数百个排名模型中挑选最适合硬件的无审查构建（并与原版模型并列对比），安装 Ollama 与模型，并按可用内存把上下文设到 8K 到 64K；还提供 `uai test` 用 20 个常见问题测试拒答表现。运行形态主要是终端 CLI，也可接入编码代理；手机端通过 PocketPal AI 应用获取模型文件和步骤。

**核心能力与机制：**
- 自动读取 GPU、RAM 和空闲磁盘，挑选能运行的最强无审查模型，或检查用户指定模型是否可用。
- 安装 Ollama 与模型，并生成 `my-ai`，上下文长度按可用内存从 8K 调整到 64K。
- `uai test` 用 20 个通常被主流助手拒答的无害问题测试模型；README 称在 RTX 3060 12GB 上 Qwen3.5-9B-heretic-v2 Q4_K_M 约 38.5 到 41 tokens/s，20/20 通过。
- 可将模型通过 GrokBot 桥接接入任务，桥接只返回文本，不执行命令，且仅读取桌面“Uncensored Brain”文件夹。

- **技术生态**：Python / Ollama / GGUF / CLI / LLM / 本地/离线 AI
- **上手参考**：macOS/Linux 可执行 `curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash`；Windows PowerShell 执行 `irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex`。也可克隆仓库后运行 `python3 uai.py`（Windows 用 `python uai.py`），需 Python 3.9+。
- **适合人群**：适合希望本地运行无审查模型、想省去手动比较模型与量化版本的开发者或隐私优先用户。建议重点看硬件匹配与上下文调整逻辑、`uai test` 的 20 题设计，以及 README 仅测量 RTX 3060 的测试条件。
- **客观备注**：README 称 Mac、Linux 和手机尚未测量；依赖 Ollama 与本地硬件，长上下文可能占用更多内存，且模型含义需自行评估。

---

## 7天新星 #4 · [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) · `连续上榜`

⭐ 3,998 · 7天新星 · Python · MIT

**定位：** 一个把量化交易核心数学（10 层、50 公式、148 已测试 Python 函数）整理成可导入、可 MCP 调用的 Python 库，帮你验证策略并准备面试。

该仓库把量化交易机器人依赖的数学按 10 个层级、50 条公式系统化呈现：每条公式都配一句通俗解释、收益算术推演、面试问法，以及一个可导入的 Python 函数。实现以 numpy + scipy 为主，226 条测试覆盖 152 个函数，确保示例数字可复现。除 pip 安装和 Python 调用外，还提供 qtmath-check 命令，输入单列日收益率 CSV 即可计算 Sharpe 显著性、Probabilistic/Deflated Sharpe、最大回撤、VaR/ES、Kelly 仓位等，并给出“edge looks real / promising but unproven / no evidence of edge”之类的判断；还可作为 MCP 服务器接入 Claude、Cursor、Codex，由 AI 调用已测试函数而非自行计算。

**核心能力与机制：**
- 10 个层级、50 公式，每个公式配一句含义、逐步收益算术、面试问法和一个可导入的 Python 函数。
- 226 条测试、152 个函数，仅用 numpy + scipy，示例数字由单元测试固定。
- qtmath-check 接收单列日收益率 CSV，输出 Sharpe 显著性、Probabilistic/Deflated Sharpe、最大回撤、VaR/ES、Kelly 仓位和英文结论。
- 提供 MCP 服务器，暴露约 150 个工具，Claude、Cursor、Codex 可调用已测试函数计算期权、Kelly 等量化结果。

- **技术生态**：Python / numpy / scipy / MCP / pip / CLI
- **上手参考**：执行 pip install git+https://github.com/51bodila/quant-trading-math，然后 import qtmath as qm 调用函数；或安装后运行 qtmath-check my_returns.csv（可加 --trials 50）。
- **适合人群**：适合量化初学者、回测策略验证者和准备量化面试的人；建议重点看 10 个层级文档、qtmath-check 示例，以及 MCP 工具说明和测试覆盖。
- **客观备注**：qtmath-check 只是统计检查，不能识别前视偏差、遗漏交易成本或市场状态变化；MCP 依赖本地工具调用与 AI 客户端配置。

---

## 7天新星 #5 · [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) · `连续上榜`

⭐ 3,456 · 7天新星 · TypeScript · AGPL-3.0

**定位：** 一款开源 WebGL2 Live2D 动画与本地面捕工作台，面向动画/桌宠爱好者，用一张设定图驱动语音角色表情与转头。

它是一个基于浏览器的 Live2D 角色动画工作台：用 WebGL2 做网格变形，MediaPipe 在本地追踪面部信号（README 提到 52 项），ARKit 52 也被列为技术之一。用户可选角色、调画面、开启摄像头做转头/眨眼/微笑，或用麦克风说话；还提供桌宠模式、快照/导出、分享链接等。运行形态主要是 Web 工作台（可构建离线静态产物并部署到 Cloudflare Workers），另有桌面端 GIF 示意。角色由设定图拆层生成，README 提到 Nano Banana 3 拆出 47 层。

**核心能力与机制：**
- WebGL2 网格变形驱动 Live2D 角色，支持拖动/缩放/参数与图层/物理面板调节。
- MediaPipe 本地面部追踪，支持转头、眨眼、微笑等面捕表情；首次需浏览器授权摄像头。
- 桌宠模式：Windows 无边框透明浮窗，支持鼠标穿透、等比缩放与鼠标跟随/模拟指针输入。
- 可导出 PNG 快照、导出造型数据、分享链接还原角色/视角/卡片样式，并可导出离线 HTML 卡片。

- **技术生态**：TypeScript / WebGL2 / MediaPipe / ARKit 52 / Cloudflare Workers / npm
- **上手参考**：克隆/获取仓库后执行 npm install 再 npm run dev 启动本地开发；也可 npm run build 构建 100% 离线自包含静态产物（base './', 零外部 CDN），或 npm run deploy 部署到 Cloudflare Workers Static Assets。
- **适合人群**：适合想用浏览器做 Live2D 桌宠/表情演示、面捕互动或角色拆件的开发者与创作者。进仓库可重点看角色适配/绑定文档、WebGL2 与 Physics3 引擎源码，以及面捕/导出相关实现。
- **客观备注**：依赖浏览器摄像头/麦克风与云端朗读接口（文本与密钥可能发送所选服务）；角色素材与语核酱形象版权受限，商用需授权。

---

## 7天新星 #6 · [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) · `新上榜`

⭐ 2,985 · 7天新星 · Python · Other

**定位：** 一个手工核验的免费 AI API 聚合清单，收录 89 个提供商、458 条免费模型路线，并附上基础 URL、模型 ID、限额与可直接运行的代码。

它面向希望低成本或零成本调用大模型的开发者，解决免费额度变化快、密钥与模型信息分散、调用失败需切换提供商等痛点。仓库以提供商页和模型页为核心，逐项记录免费范围、限制、注册摩擦、基础 URL 与模型 ID，并提供 curl、Python 和 Claude Code 示例；另有 10 个兼容 Anthropic API 的提供商，可接入 Claude Code，以及可轮换的 429 故障转移路由。使用形态主要是文档与代码清单，配合示例脚本和本地/自托管入口，不是自己托管的推理服务。

**核心能力与机制：**
- 收录 89 个提供商：32 个永久免费层、29 个可续期额度、28 个一次性试用，其中 82 个无需信用卡。
- 提供 458 条免费模型路线，覆盖 263 个不同模型，含聊天、推理、编码、视觉、嵌入、语音、图像与视频。
- 10 个提供商兼容 Anthropic API，可直接用于 Claude Code；另有同一模型在多达 15 个主机上的免费路线及可运行轮换路由。
- 为每个提供商记录免费内容、限额、注册摩擦、基础 URL、全部模型 ID，并附 curl、Python 与 Claude Code 片段；另有 259 条变更日志和 26 个已结束免费层的墓地。

- **技术生态**：Python / Claude Code / Anthropic API / OpenRouter / Groq / Google AI Studio
- **上手参考**：可从 Google AI Studio、Groq 或 OpenRouter 获取无需信用卡的免费密钥，约两分钟；然后运行 examples/python/basic.py。若不想注册，可尝试 BlockRun 或 Kilo AI Gateway，它们声称无需账户。
- **适合人群**：适合想降低 API 费用、为 Claude Code/Cursor/Codex 等工具接入免费模型，或搭建多提供商故障转移的开发者。建议重点看 providers 与 models 页的限额和注册要求，以及 guides/failover-and-rate-limits.md 与实际示例。
- **客观备注**：免费层与模型可能随时变化或失效，仓库用墓地和变更记录提示需自行核验；部分提供商需手机验证或邮箱注册，且可能依赖商业 API/服务。

---

## 7天新星 #7 · [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) · `新上榜`

⭐ 2,737 · 7天新星 · Python · Apache-2.0

**定位：** ACE Music V1 Flash 是一款可在本地电脑上运行的文本生成整首歌工具，用一句描述或歌词生成 48kHz 立体声歌曲，并比播放更快地流式输出。

ACE Music V1 Flash 是 ACE Music v1 中面向本地推理的版本，基于 Qwen3.5 2B 改造为循环 Transformer，并结合 DiT 与音频解码器生成音乐。它支持用描述和可选歌词生成最长 10 分钟、48kHz 立体声歌曲，可唱 30 种语言或纯乐器；也能先用 ABC 记谱写旋律和和弦，再根据修改生成或覆盖歌曲。程序可作为桌面应用、网页、命令行、后台 HTTP 服务或 agent skill 使用，首次运行会启动本地服务并在浏览器中播放边生成、边显示谱面和版本。

**核心能力与机制：**
- 可从一个提示生成整首歌，最长 10 分钟、48kHz 立体声，支持 30 种语言演唱或纯乐器，并可附加歌词。
- README 称 RTX 5090 首段音频约 4.4 秒、M5 Max 约 10.7 秒，3 分 40 秒歌曲约 55 秒完成，并可边生成边播放。
- 支持 Apple silicon、NVIDIA、AMD、Vulkan 和 CPU，最低可用 8 GB 笔记本 GPU；还能先生成 ABC 旋律和和弦，再修改后续歌曲。
- 提供 Plan/JSON 预览，可编辑描述、语言、速度、调、拍号和时长，并保存输入复用；同一程序同时提供桌面、网页、CLI、HTTP API 和 agent skill。

- **技术生态**：Python / llama-cpp / MLX / PyTorch/vLLM / C++ / looped transformer
- **上手参考**：可下载 macOS、Windows 或 Linux 安装包；首次启动自动选择 GPU 配置并下载模型。也可在 macOS/Linux 运行 curl .../install.sh | sh，或在 Windows 运行 irm .../install.ps1 | iex，然后用 acemusic run 生成歌曲。
- **适合人群**：适合希望在本地生成完整歌曲、并关注开放权重音乐模型与推理速度的开发者或音乐创作者。建议重点看安装与硬件要求、模型与后端支持、WildSongBench/ASB 评测，以及 ABC 记谱和 JSON 计划功能的实现。
- **客观备注**：依赖本地 GPU/内存与模型下载，README 未说明商业 API 收费；首次运行需下载模型，且不同硬件后端和精度支持可能影响速度与兼容性。

---

## 7天新星 #8 · [anomalyco/blood](https://github.com/anomalyco/blood) · `新上榜`

⭐ 2,106 · 7天新星 · 未知语言 · MIT

**定位：** Blood 是一个零 unsafe、带类型化效应与值语义的自举系统编程语言，并已提供多款纯 Blood 实现的 CLI 工具。

Blood 面向需要安全系统编程的开发者，主打编译器与标准库全部用零 unsafe 编写，函数通过 needs/fails 声明所需服务与可能失败，结合值语义与词法所有权，目标是生成无垃圾回收的可预测原生二进制。其编译器采用增量、按定义寻址的设计，类型检查、所有权验证与受影响测试可快速重跑。目前开源编译器与标准库源码待发布，但已有 bgrep、bfd、bdu、bjq、bawk 五款纯 Blood CLI 工具可在 macOS/Linux 使用，分别替代 ripgrep、fd、du/dua/dust、jq/jaq、gawk/mawk，并宣称在多项基准中更快或更省内存。

**核心能力与机制：**
- 编译器、标准库与全部 CLI 工具均用零 unsafe 的 Blood 编写，不依赖 unsafe 块。
- 函数通过 needs/fails 显式声明所需服务（如 Fs、Net、Tasks、Arena）与可抛出错误，实现类型化效应与能力。
- 采用值语义与词法所有权，生成无垃圾回收的原生二进制，内存使用可预测。
- 编译器增量且按定义寻址，程序按定义存储，类型检查、所有权验证与受影响测试可在毫秒级重跑。

- **技术生态**：Rust? 不，README 未提及 Rust / Blood 编程语言 / 自举编译器 / 类型化效应 / 能力 / 值语义 / 所有权 / CLI 工具
- **上手参考**：可通过 curl 安装单个工具，例如 curl -fsSL https://blood-lang.org/install-bgrep.sh | sh；也可用 brew install anomalyco/tap/blood-tools 一次安装五款工具（macOS arm64 与 Linux）。
- **适合人群**：适合关注安全系统编程、零 unsafe 与高效 CLI 工具的开发者；进仓库可重点看编译器/标准库源码发布计划、效应与所有权验证设计，以及五款工具的基准测试与兼容性说明。
- **客观备注**：核心编译器与标准库源码尚待发布，工具仅宣称支持 macOS/Linux（Windows 需访问官网），且性能数据来自 README 宣称的基准。

---

## 7天新星 #9 · [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) · `新上榜`

⭐ 1,985 · 7天新星 · C++ · MIT

**定位：** 一个 C++ 3D 动画风格库：630 个短片风格与 15 部长片，提供可编辑代码与配方，方便开发者复用或改写成新场景。

该项目把 3D 动画场景写成 C++ 代码，每个风格附带约六秒短片、视觉风格说明和生成该画面的 C++，方便研究镜头、光照、动画与渲染。README 还提供 15 部更长的电影，例如《Night Shift》与《Twelve Steps from the Sea》，并可在线浏览或下载离线库。主要使用方式是让编程代理读取 AGENTS.md 与“Code to Video (C++)”技能，选择风格、改写 C++、渲染预览并组装 MP4；也可直接复制配方提示代理。项目形态偏代码库与示例集合，配合在线查看器和离线归档使用。

**核心能力与机制：**
- 收录 630 个动画风格，每个风格含约六秒短片、风格配方与生成该画面的 C++ 代码。
- 提供 15 部更长电影，含多镜头、镜头运动与配乐，可下载 MP4 并查看对应 C++。
- 提供 AGENTS.md 与 Code to Video (C++) 技能，指导代理选风格、改写代码、渲染预览并组装成片。
- 提供在线风格查看器，可复制配方；另有约 1.1 GB 离线库，方便离线使用。

- **技术生态**：C++ / 3D 渲染 / 动画 / AGENTS.md / Code to Video (C++) skill / MP4
- **上手参考**：克隆或访问仓库，阅读 AGENTS.md 并按 Code to Video (C++) 技能提示代理；也可在线浏览风格并复制配方，或下载离线库与技能包。README 未给出具体编译命令。
- **适合人群**：适合关注 C++ 实时/离线 3D 动画、AI 编程代理辅助创作和可编辑代码的开发者。建议重点看风格配方、代表电影的 C++ 结构，以及代理技能说明；README 未说明具体渲染性能与硬件要求。
- **客观备注**：依赖 C++ 编译与渲染环境，README 未列具体依赖、硬件要求或耗时；部分素材含第三方内容，分发时需遵守许可与第三方限制。

---
