# GitHub 每日趋势总榜 · 2026-12-19

> 数据来源：GitHub 每日趋势 13 + 每周趋势 10 + 7天新星 7（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 352,049 · 今日 +1,243 · Shell · MIT

**定位：** 一套面向真实工程师的 Agent 技能包，用于对齐需求、控制流程与提升代码质量，适配多种编码 Agent。

这是一组可组合、可裁剪的 Agent 技能（以 Markdown/SKILL.md 形式提供），由作者日常使用，旨在弥补 AI 编码代理与开发者之间的沟通与流程缺口。与 GSD、BMAD、Spec-Kit 等试图全面掌控流程的方案不同，它强调小而灵活、可适配、可自定义，且不依赖特定模型。安装后可在仓库内运行 /setup-matt-pocock-skills 配置问题追踪器、标签与文档存放位置，再按需使用 grill-me、grill-with-docs 等技能进行需求发问与设计对齐。

**核心能力与机制：**
- 提供 grill-me 与 grill-with-docs：在动手前让 Agent 向开发者提问，减少需求对齐错误
- 技能设计为小、可适配、可组合，可按项目修改并自行使用
- 支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他 Agent，安装方式各异
- 提供 /setup-matt-pocock-skills 初始化，配置问题追踪器、标签与文档保存位置

- **技术生态**：Shell / Agent Skills / SKILL.md / Claude Code / Codex / GitHub Copilot / Gemini CLI
- **上手参考**：按 Agent 安装插件或使用 npx skills@latest add mattpocock/skills -a 拉取技能；随后在 Agent 中运行 /setup-matt-pocock-skills 配置问题追踪器、标签与文档位置。
- **适合人群**：适合经常使用 Claude Code、Codex 等编码 Agent、希望减少需求误解与流程失控的开发者。建议重点看 grill-me/grill-with-docs 的使用方式、setup 配置说明，以及与 GSD/BMAD/Spec-Kit 的流程差异。
- **客观备注**：依赖各 Agent 插件/市场机制与安装命令差异，更新方式不统一；技能内容需按项目自行适配，README 未提供完整功能清单。

---

## 每日趋势 #2 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `新上榜`

⭐ 4,015 · 今日 +677 · TypeScript · MIT

**定位：** 面向编码代理的电影级启动片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 视频源码与成片。

Cinetic v3 是一个给编码代理用的 motion design 技能，适合制作产品发布片、功能演示、产品更新或解释视频。代理先写脚本与时间轴，再用代码绘制和合成画面、配乐剪辑并检查导出，最终交付成片和可修改的源码。默认 1920×1080、60fps，支持指定尺寸与时长；也可参考本地素材的节奏与动画，但不直接复制。提供 CLI 安装、Codex/Claude Code 插件，以及本地渲染所需的 Python/FFmpeg 工具。

**核心能力与机制：**
- 代理根据发布、演示或解释类 brief 撰写脚本、设计动画、配乐剪辑并检查导出，输出成片与可编辑源码。
- 内置 launch direction、文字与动画、八种合成特效、配音/配乐试听房等创作与审查参考，帮助代理做节奏与镜头决策。
- 可单改示例中的颜色词并渲染单帧检查配色，再观察文字跳跃与墨水扩散；也可跟踪编辑镜头、逐帧检查交接帧。
- 支持无参考启动，也可让代理对比本地参考片段的节奏与运动，同时原创生成画面；默认横屏 1920×1080@60fps。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex / FFmpeg / Python
- **上手参考**：终端执行 npx skills add Leonxlnx/cinetic --skill cinetic-studio；或复制 skills/cinetic-studio 到代理技能目录。也可用 Codex/Claude Code 插件安装。本地渲染需 Python 3.10+、FFmpeg（libx264/ffprobe），并按 README 安装 numpy scipy skia-python uharfbuzz opencv-python-headless。
- **适合人群**：适合想用代码生成产品发布片、演示或解释视频的开发者与创意团队。建议重点看 skills/cinetic-studio/SKILL.md、docs/studio.md 的首次运行与渲染配置，以及 examples/jump、examples/launch 的改动与编辑流程。
- **客观备注**：依赖编码代理与本地渲染环境（Python/FFmpeg 等），生成视频可能耗时并占用计算资源；具体能力与兼容性以 README 和安装文档为准。

---

## 每日趋势 #3 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 12,002 · 今日 +1,136 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供可安装的插件模板与市场配置，面向使用 Codex 的开发者，便于快速上手与二次开发。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需带 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场在 .agents/plugins/marketplace.json 并指向 plugins/，API 密钥登录用户另有 .agents/plugins/api_marketplace.json。示例覆盖 Figma、Notion、iOS/macOS/Web 应用构建、Expo、Netlify、Remotion、Google Slides 等，展示技能与 MCP 支持的插件组合。

**核心能力与机制：**
- 插件需包含 .codex-plugin/plugin.json 清单，并可组合 skills、MCP 配置、agents、commands、hooks 等配套文件。
- 默认市场 .agents/plugins/marketplace.json 指向 plugins/ 目录，API 密钥登录用户使用独立的 api_marketplace.json。
- 示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 构建调试、Web 部署支付数据库、Expo/React Native 等场景。

- **技术生态**：JavaScript / Codex / MCP / Skills / SwiftUI / Expo
- **适合人群**：适合使用 Codex 并想了解插件结构、市场配置与技能/MCP 集成的开发者；建议重点看 plugins/ 下各示例的 plugin.json 与配套文件，以及两个 marketplace.json 的差异。
- **客观备注**：仓库主要是示例与市场配置，未标注许可证；具体功能依赖 Codex 及所用 MCP/技能服务，适配与维护状态需自行核实。

---

## 每日趋势 #4 · [php/php-src](https://github.com/php/php-src) · `新上榜`

⭐ 41,983 · 今日 +24 · C · BSD-3-Clause

**定位：** PHP 解释器源码仓库，提供用 C 编写的脚本语言运行时，适合 Web 开发与扩展开发。

这是 PHP 解释器的官方源码仓库，PHP 是一种适合 Web 开发的通用脚本语言。仓库包含解释器核心、捆绑扩展与构建测试流程；开发者可从源码编译 PHP，也可用预构建包快速使用。新功能需经 RFC 流程，Bug 修复可通过 GitHub Issue 与 PR 提交。

**核心能力与机制：**
- PHP 主要用 C 实现，面向 Web 开发的通用脚本语言，具备快速、灵活、务实的定位。
- 支持从源码构建：最小构建需 autoconf、bison、re2c，默认构建还需 libxml2 与 libsqlite3。
- 提供 extensive test suite，通过 make test 运行，默认并行最多 10 个逻辑处理器。
- 扩展可在 PHP 基础上增加功能，捆绑扩展内置，其他扩展可通过 PIE 或 PECL 安装。

- **技术生态**：C / Autoconf / Bison / re2c / libxml2 / libsqlite3
- **上手参考**：README 未给出单一安装命令。可从 windows.php.net 获取预构建二进制；其他系统参考 php.net 安装章节。从源码构建需先装依赖，运行 ./buildconf、./configure（开发可用 --enable-debug）、make -j4，再 make install。
- **适合人群**：适合 PHP 开发者、扩展开发者与想参与 PHP 源码贡献的人。建议重点看构建文档、测试流程、扩展安装方式及 RFC/贡献指南；源码结构可关注解释器核心与扩展实现。
- **客观备注**：从源码构建依赖编译工具与库，配置和安装可能需超级用户权限；新功能受 RFC 与开发者接受流程约束。

---

## 每日趋势 #5 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 6,577 · 今日 +718 · Python · Apache-2.0

**定位：** 一套面向 Gemini API、SDK 与模型交互的 Agent Skills 库，用于补充模型知识缺口，提升生成正确 API 代码的能力。

该仓库提供一组可安装的 Skills，用于给 AI 编码助手或 Agent 注入 Gemini API 相关上下文，弥补模型训练时点过旧、无法及时了解 SDK 变更和最佳实践的问题。覆盖 Gemini API 开发、CLI 调用、嵌入与 RAG、实时音视频流、Omni 视频生成以及 3D/视频世界生成等场景，包含 Python 与 TypeScript SDK 用法。Skills 可通过 Vercel skills CLI 或 Context7 skills CLI 安装，按需加载到代理中。

**核心能力与机制：**
- gemini-api-dev 技能覆盖文本生成、多轮对话、流式、函数调用、结构化输出、图像/音乐/语音/转写、托管代理与 Deep Research等能力。
- gemini-api-cli 技能指导用 gemini-api 从 shell 调用 API，支持文本与媒体生成、文件/YouTube 分析、转写、Deep Research、沙箱及 --jq/--body 脚本。
- gemini-embeddings-rag 技能覆盖 Gemini 嵌入、File Search、检索设计、向量库、元数据过滤与引用，适合构建 RAG 应用。
- gemini-live-api-dev 技能覆盖 Gemini Live 1/Duplex 1 与 Live Interactions API，含 WebRTC/WebSocket、临时令牌、语音活动检测、重连与实时翻译/转写。

- **技术生态**：Python / TypeScript / Gemini API / Gemini SDK / Agent Skills / RAG / File Search
- **上手参考**：可使用 Vercel skills CLI 浏览或安装：npx skills add google-gemini/gemini-skills --list 查看全部；npx skills add google-gemini/gemini-skills --skill gemini-api-dev 安装指定技能。README 还提及 Context7 skills CLI 安装方式。
- **适合人群**：适合使用 Gemini API/SDK 开发应用、并希望让 AI 助手生成更符合最新最佳实践代码的开发者。建议重点看各 skill 目录的说明与评估博客，尤其对比生成 API 代码时的准确率与覆盖范围。
- **客观备注**：主要依赖 Gemini API 及相关服务，可能产生 API 费用；部分技能已迁移至其他仓库，且模型/SDK 版本变化快，需关注技能与文档更新。

---

## 每日趋势 #6 · [commaai/openpilot](https://github.com/commaai/openpilot) · `连续上榜`

⭐ 65,840 · 今日 +719 · Python · MIT

**定位：** 面向汽车的开源机器人操作系统，主要升级325+车型的驾驶辅助系统，需配合comma four硬件与车辆线束使用。

openpilot 自称是机器人操作系统，当前用于升级汽车驾驶辅助功能。README 说明其支持325+款车型，用户需一台 comma four 设备、安装 openpilot 软件、使用支持车型及车辆线束连接；也可在其他硬件上运行但非即插即用。安装有 release、staging、nightly 等分支，release 更稳定、nightly 为开发前沿。项目由 comma 开发并欢迎外部贡献，强调安全与测试。

**核心能力与机制：**
- 定位为机器人操作系统，实际用于升级汽车驾驶辅助系统，覆盖325+支持车型。
- 使用需 comma four 设备、openpilot 软件、支持车型和车辆线束，安装流程指向 comma.ai 官方设置。
- 提供 release、staging、nightly 等预构建分支，release 用于稳定发布，nightly 为不稳定开发分支。
- 安全与测试方面提到遵循 ISO26262 指南、每次提交运行软件在环测试，并涉及 C 编写的安全模型代码。

- **技术生态**：Python / C / Linux / comma four / ISO26262 / 软件在环测试
- **上手参考**：README 未给出通用安装命令；在车上使用需 comma four、openpilot 安装 URL（如 openpilot.comma.ai）、支持车型和车辆线束，并参考 comma.ai 设置说明。
- **适合人群**：适合关注自动驾驶/驾驶辅助开源系统、硬件与车辆兼容性的开发者或爱好者。建议重点看 CARS.md 支持车型、安装与安全文档，以及分支稳定性说明。
- **客观备注**：需特定硬件、支持车型与线束，且仅在支持车型上使用；nightly 等分支不稳定，安装与安全要求较高。

---

## 每日趋势 #7 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 73,573 · 今日 +1,184 · HTML · MIT

**定位：** 面向 Claude Code 的实践手册与示例仓库，把从 vibe coding 到 agentic engineering 的工作流、代理、命令与技能整理成可复用配置。

该仓库以 Anthropic 相关文档与 Boris Cherny 的实践为基础，系统整理 Claude Code 的代理、命令、技能、工作流、钩子、MCP、插件、设置、记忆、会话与上下文管理等概念，并给出 `.claude/agents`、`.claude/commands`、`.claude/skills` 等示例文件，帮助开发者把模糊的“vibe coding”逐步落到可控、可复用的 agentic engineering 流程。主要是文档加配置示例集合，便于按功能查阅和本地套用，而不是一个独立运行的产品。

**核心能力与机制：**
- 覆盖 Subagents、Commands、Skills、Workflows、Hooks、MCP Servers、Plugins、Settings 等核心能力，并标注对应文件位置与官方文档链接。
- 提供 `.claude/agents/`、`.claude/commands/`、`.claude/skills//SKILL.md` 等可放入项目或用户配置的实践文件，便于复用代理与任务流程。
- 整理 Memory、Checkpointing、Sessions、Context Window、CLI 启动标志等使用要点，帮助管理长任务、上下文与会话恢复。
- 收录 Ultrareview、Eval Builder、Devcontainers、Channels、No Flicker Mode、Auto Mode、Power-ups、Fast Mode 等热门功能与入口。

- **技术生态**：Claude Code / Agentic Coding / Markdown 文档 / HTML / MCP / Hooks
- **上手参考**：克隆仓库，阅读 How to Use 部分，按需把仓库中的 `.claude/agents`、`.claude/commands`、`.claude/skills` 等示例复制到项目或 Claude Code 配置目录，再结合官方文档试用。
- **适合人群**：适合正在用 Claude Code 做 agentic coding、希望补齐工作流与配置实践的开发者；建议重点看 How to Use、概念表中的功能映射，以及 agents/commands/skills 示例与官方文档的差异。
- **客观备注**：主要是文档与配置示例，功能取决于 Claude Code 版本与官方支持；部分功能可能随版本变化，且复制配置前需确认权限与安全边界。

---

## 每日趋势 #8 · [obra/superpowers](https://github.com/obra/superpowers) · `连续上榜`

⭐ 340,438 · 今日 +712 · Shell · MIT

**定位：** 面向编码 Agent 的软件开发方法论框架：用可组合技能与初始指令，让 Agent 先澄清需求、设计、TDD 实现并自我复核。

Superpowers 给编码 Agent 装上一套可组合的技能和初始指令，让它在动手写代码前先引导对话：拆出真实需求、分段展示设计待你确认，再生成实现计划，随后由子代理驱动逐任务开发、检查与复核。README 称其可让 Agent 长时间自主推进并贴合计划；技能会自动触发，用户通常无需额外操作。安装方式因 Agent 宿主而异，常见有 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot CLI 等，形态上更像插件/技能包，而非单独 Web 服务。

**核心能力与机制：**
- 工作流从需求澄清开始：Agent 看到构建任务时先询问真正目标，而不是直接写代码。
- 设计以分段方式呈现，便于阅读和确认；确认后生成清晰的实现计划，并强调红绿 TDD、YAGNI 与 DRY。
- 子代理驱动开发：按计划拆任务，让 Agent 执行、检查和复核，README 称可自主工作数小时且不偏离计划。
- 技能自动触发，安装后无需特殊操控；支持多个编码 Agent/宿主，需分别安装。

- **技术生态**：Shell / Claude Code / Codex / Cursor / GitHub Copilot CLI / AI Agent 技能/插件
- **上手参考**：按所用宿主安装：Claude Code 可用官方市场执行 /plugin install superpowers@claude-plugins-official；Antigravity 可执行 agy plugin install https://github.com/obra/superpowers；其他宿主有各自插件/市场命令。多宿主需分别安装。
- **适合人群**：适合希望编码 Agent 更遵循需求澄清、设计评审和 TDD 流程的开发者与团队。建议重点看 Basic Workflow、What's Inside 及各宿主安装/更新文档，并对比不同 Agent 下技能触发与子代理执行效果。
- **客观备注**：依赖具体编码 Agent/宿主的插件或技能支持，多宿主需分别安装与更新；README 未说明离线、许可证以外的商业限制，企业可用商业支持渠道联系。

---

## 每日趋势 #9 · [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) · `新上榜`

⭐ 4,014 · 今日 +68 · Java · Apache-2.0

**定位：** 开源多模态数据与 AI 目录与治理平台，统一管理表、文件、模型、Agent 与 MCP 资产，兼容 Iceberg REST 与 Hive Metastore API。

Unity Catalog 是一个开源的统一数据与 AI 目录与治理平台，面向需要跨引擎、跨格式管理数据资产和 AI 资产的团队。它提供单一接口来治理、审计和安全访问表格数据、非结构化文件、函数、模型、Agent 及 MCP，支持 Delta Lake、Iceberg、Hudi（经 UniForm）、Parquet、JSON、CSV 等多种格式，并通过开放 API 被多种计算引擎读取。项目同时提供 OpenAPI 规范与 Apache 2.0 实现，可兼容 Apache Hive metastore API 和 Iceberg REST catalog API；Unity Ontology 原型在 ontology 分支，提供带审阅流程的 Pages、可同步的 Snippets、Domains 以及 MCP 端点。当前为沙箱项目，运行形态主要是可启动的服务端/目录服务，配合客户端与引擎使用。

**核心能力与机制：**
- 用单一接口治理审计和安全访问表格数据、非结构化资产、Agent、MCP 与 AI 资产。
- 兼容 Apache Hive metastore API 与 Iceberg REST catalog API，并提供 OpenAPI 规范和 Apache 2.0 实现。
- 支持 Delta Lake、Iceberg、Hudi（经 UniForm）、Parquet、JSON、CSV 等多格式，并被多种计算引擎读取。
- Unity Ontology 原型提供 Pages、Typed Pages、Snippets、Domains、RDF/OWL 导入导出及 MCP 端点。

- **技术生态**：Java / Apache Iceberg / Apache Spark / Delta Lake / Apache Hive Metastore API / MCP
- **上手参考**：README 提供“Hello UC!”快速开始：一个终端运行 UC 服务器，另一个终端执行客户端/引擎操作；具体命令在被截断的文档中，未在给定节选中完整列出。
- **适合人群**：适合使用 Iceberg/Delta/Hudi 并跨多引擎治理数据与 AI 资产的团队和平台开发者；建议重点看 OpenAPI 规范、Hive/Iceberg API 兼容性文档、Ontology 分支的 MCP 与访问控制说明，以及快速开始中的服务与客户端配置。
- **客观备注**：当前为沙箱项目，Unity Ontology 仅为原型并计划进入 1.0；多格式与多引擎支持依赖具体组件与配置，实际兼容性需按版本验证。

---

## 每日趋势 #10 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `新上榜`

⭐ 10,563 · 今日 +24 · Rust · MIT

**定位：** 一款开源、本地优先的 AI 会议笔记本，能在不加入会议机器人的情况下监听设备音频并转写，笔记存入本地 SQLite。

anarlog 是一个开源的 AI 笔记本，面向会议记录，定位为 Granola 的替代品。它不向通话加入机器人，而是监听本机设备音频，可在本地完成转写，并把笔记保存在本地 SQLite 数据库中，强调隐私与 BYOK（自带密钥）。它是用 Rust 编写、基于 GPUI 的原生桌面应用，macOS 15+ 可通过 Homebrew Cask 或 DMG 安装，Linux 与 Windows 仍为 beta。README 说明实时设备端转写（Soniqo、Apple Speech）需要支持 Apple Silicon 的 Mac；内置 Whisper 模型也可在 Apple Silicon、Windows 和 Linux（x86-64 需支持 AVX2、FMA、F16C、BMI2 的 CPU）上批量本地转写，Intel Mac 需使用本地转写服务器或自选提供商。

**核心能力与机制：**
- 不向会议通话加入机器人，直接监听设备音频来记录会议，避免机器人参与带来的干扰或限制。
- 转写可在本机完成，内置 Whisper 模型可在 Apple Silicon、Windows 和 Linux 上批量运行，支持 BYOK 接入自选提供商。
- 笔记与数据保存在本地 SQLite 数据库，采用本地优先架构，MIT 开源并提供各平台构建与校验和。

- **技术生态**：Rust / GPUI / SQLite / Whisper / Soniqo / Apple Speech
- **上手参考**：macOS 15 或更高版本可执行 brew install --cask anarlog；Windows、Linux 与 macOS DMG 可到 anarlog.so/download 获取，Linux Debian/Ubuntu 也提供签名 APT 源。
- **适合人群**：适合重视会议隐私、希望本地记录与转写的开发者和职场用户；可重点看本地转写与 Whisper 批处理的支持条件、BYOK 提供商配置，以及各平台安装与 beta 状态。
- **客观备注**：Linux 与 Windows 仍为 beta，实时设备端转写依赖 Apple Silicon Mac，Intel Mac 或部分 x86-64 需额外本地服务器或提供商。

---

## 每日趋势 #11 · [aquasecurity/trivy](https://github.com/aquasecurity/trivy) · `连续上榜`

⭐ 41,100 · 今日 +323 · Go · Apache-2.0

**定位：** Trivy 是 Aqua Security 推出的开源安全扫描器，能扫描容器镜像、文件系统、Git 仓库、Kubernetes 等，找出 CVE、配置问题、密钥和 SBOM。

Trivy 采用“扫描器+目标”架构：用户指定扫描目标（容器镜像、文件系统、远程 Git 仓库、虚拟机镜像、Kubernetes），再通过扫描器检查 OS 包与依赖的已知漏洞、IaC 配置问题、敏感信息/密钥及软件许可，并生成 SBOM。它用 Go 编写，支持多种编程语言、操作系统和平台，可通过 CLI、Docker 镜像等方式使用，并集成 GitHub Actions、Kubernetes operator 和 VS Code 插件等生态。

**核心能力与机制：**
- 可扫描容器镜像、文件系统、远程 Git 仓库、虚拟机镜像和 Kubernetes 等多种目标。
- 可检测 OS 包与软件依赖的已知漏洞（CVE）、IaC 问题与配置错误。
- 可识别敏感信息与密钥，并检查软件许可，同时生成 SBOM。
- 提供 CLI、Docker 运行方式，并接入 GitHub Actions、Kubernetes operator、VS Code 插件等平台。

- **技术生态**：Go / CLI / Docker / SBOM / CVE 漏洞扫描 / IaC 配置扫描
- **上手参考**：可通过 `brew install trivy` 安装，或用 `docker run aquasec/trivy` 运行；也可从发布页面下载二进制文件。示例：`trivy image python:3.4-alpine` 扫描容器镜像，`trivy fs --scanners vuln,secret,misconfig myproject/` 扫描项目目录。
- **适合人群**：适合容器、DevSecOps、基础设施即代码和代码仓库的安全与合规开发者。建议重点看其扫描目标/扫描器覆盖范围、安装与集成文档，以及不同目标下的扫描用法和报告输出。
- **客观备注**：主要依赖漏洞、配置、密钥等数据库与外部数据源，扫描范围和结果可能随数据更新变化；README 未说明具体性能与成本细节，使用前需按目标和场景配置。

---

## 每日趋势 #12 · [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) · `连续上榜`

⭐ 3,510 · 今日 +22 · Python · Apache-2.0

**定位：** vLLM 的官方硬件插件，让主流开源模型能在华为 Ascend NPU 上无缝运行，面向需要在昇腾设备上做 LLM 推理部署的用户。

vllm-ascend 是 vLLM 社区维护的硬件插件，按 vLLM 的 Hardware pluggable 思路把 Ascend NPU 后端与 vLLM 核心解耦，用户无需改动 vLLM 主干即可在昇腾设备上启动推理服务。它支持 Transformer 类、MoE、Embedding 和多模态 LLM 等常见模型，属于插件式接入，通过官方文档与支持矩阵确认模型和功能兼容性。

**核心能力与机制：**
- 作为 vLLM 硬件插件接入 Ascend NPU，遵循 Hardware pluggable 接口，降低 Ascend 与 vLLM 集成的耦合。
- 支持 Transformer 类、MoE、Embedding 及多模态 LLM 等开源模型在 Ascend NPU 上运行。
- 提供官方版本、文档、支持矩阵和部署指南，并发布大规模专家并行（EP）等场景教程。
- 与 vLLM 社区协作，覆盖微调、评估、强化学习和部署等用户场景的实践案例。

- **技术生态**：Python / vLLM / Huawei Ascend NPU / LLM 推理服务 / MoE / 多模态模型 / Apache-2.0
- **上手参考**：按 README 指向的官方文档与支持矩阵确认 Ascend 版本和模型兼容性，再按官方指南安装并启动 vLLM Ascend 插件；具体命令以所用版本文档为准。
- **适合人群**：适合在昇腾 NPU 上部署 vLLM 推理服务的开发者与团队。建议重点看支持矩阵、官方部署指南，以及大规模 EP 等场景教程，并对比同类硬件后端的吞吐与兼容性。
- **客观备注**：依赖华为 Ascend NPU 硬件与特定 vLLM/昇腾版本组合，模型与功能支持需以支持矩阵为准；部署前需确认硬件、驱动和版本匹配。

---

## 每日趋势 #13 · [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) · `新上榜`

⭐ 3,818 · 今日 +38 · Python · Apache-2.0

**定位：** NVIDIA 开源的 PyTorch 物理 AI 框架，面向科学与工程机器学习，提供可复用组件与端到端训练配方，用于构建、训练和部署物理模型。

PhysicsNeMo 是 NVIDIA 面向物理机器学习、SciML 与 AI for Science 的 PyTorch 原生框架，核心价值是把模型、数值算子、数据变换和训练配方做成可复用组件，用户可整套使用也可只取其中一部分接入现有 PyTorch 流程。它支持网格、点云、图和嵌套物理场等科学数据表示，并提供 ShardTensor 域并行，把单个高分辨率样本拆到多张 GPU，再结合 DDP 或 FSDP2 扩展训练；典型形态是 Python 库加示例配方，覆盖 CFD、天气、结构、地球物理、医疗等场景，也可用于推理与部署相关工作流。

**核心能力与机制：**
- PyTorch 原生且可组合：可用完整架构、单层、数值算子或数据变换，不必替换既有 PyTorch 工作流。
- 支持科学数据表示：可处理规则网格、网格、点云、图及嵌套物理场，并尽量保留其结构。
- 训练可扩展：用 ShardTensor 域并行把单个高分辨率样本跨 GPU 拆分，配合 DDP 或 FSDP2 使用。
- 配方丰富：提供 CFD、天气、结构、储层模拟、医疗、生成与逆问题、主动学习等示例，便于按物理领域改造。

- **技术生态**：Python / PyTorch / CUDA / NVIDIA Warp / ShardTensor / DDP/FSDP2
- **上手参考**：可先执行 pip install "nvidia-physicsnemo[cu13]" 安装；CUDA 12 基础安装、可选功能或源码安装请参考 README 的安装选项。
- **适合人群**：适合做物理 AI、SciML、CFD、天气、仿真加速等方向的研究者与工程开发者；建议重点看安装与配方目录、ShardTensor/分布式训练文档，以及官方示例中与自己数据表示和 GPU 规模接近的案例。
- **客观备注**：主要面向 NVIDIA GPU 与 CUDA 环境，安装与功能可能依赖特定 CUDA/加速组件；具体性能与成本取决于模型、数据分辨率和硬件。

---

## 每周趋势 #1 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 19,988 · 本周 +8,898 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 CLI 代理，基于 Docker Compose 运行，能规划、执行攻击任务并生成报告。

Decepticon 是一个自主红队代理，面向渗透测试与安全研究人员，核心目标是减少手工反复尝试。当前可安装的 OSS 版本是 Python CLI 加 Docker Compose 栈：本地启动 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱，专项工具（如 BloodHound CE、Sliver C2、REA/Ghidra）按需启动；交互式终端提供 /plan、/mode red、/mode blue、会话与模型切换等命令。Rust 运行时与桌面、移动端尚未随 OSS 安装器发布，README 也明确当前默认栈仍用 Python LangGraph。

**核心能力与机制：**
- 以自主代理方式开展红队任务，终端 CLI 交互并可进入 Plan 模式先规划再执行。
- 默认 Docker Compose 拉起 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 与沙箱等本地核心服务。
- 支持 /mode red 与 /mode blue，红队执行与蓝队调查可切换；专项攻击/分析工具按需启动。
- 提供 /sessions、/resume、/new 等会话管理，并保留已保存对话与终端滚动历史。

- **技术生态**：Python / LangGraph / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：需 Docker 与 Docker Compose v2。macOS/Linux/WSL2 执行 curl -fsSL https://decepticon.red/install | bash，再运行 decepticon onboard 交互配置提供商、API Key 与模型配置，最后运行 decepticon 启动核心栈并进入终端 CLI；Windows PowerShell 可用 install.ps1 并执行 decepticon onboard、decepticon。
- **适合人群**：适合关注 AI 自动化渗透测试、红队工作流与本地多服务栈的安全研究者。建议重点看 docs/getting-started.md 与 docs/setup-guide.md，并核对当前 Python LangGraph 默认运行方式、专项工具按需启动条件及授权边界。
- **客观备注**：依赖商业模型 API 与本地 Docker 资源；当前 OSS 仅 CLI/Compose 栈，Rust、桌面与移动端未随安装器发布，使用前须明确目标授权。

---

## 每周趋势 #2 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 19,881 · 本周 +12,361 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅追更与离线下载。

HentaiPark 是一个成人内容聚合客户端，连接多个第三方站点，按二次元、三次元和媒体类型筛选并多站搜索，也能粘贴链接或番号直达作品。应用内可阅读漫画、小说、观看视频、查榜单与图片反搜，并支持收藏分组、阅读进度、订阅作者/频道/关键词、下载离线资源及导出 CBZ/PDF。当前仅 Android 手机版推荐日常使用，平板与其他端多为原型或自建/构建阶段；各端无自动同步，内容与权限由原站决定。

**核心能力与机制：**
- 多站聚合搜索，按二次元、三次元和媒体类型筛选，粘贴链接或番号可直达作品。
- 支持漫画滚动/翻页/双页、视频选集/倍速/续播，以及小说书签、标注与朗读。
- 可下载漫画、视频、音声、小说、帖子附件和游戏资源，导入导出 CBZ，导出完成图集章节为 PDF。
- 内置榜单、图片反搜、站点评论/回复/图片及部分直播间弹幕阅读，并提供翻译与标签屏蔽。

- **技术生态**：TypeScript / Android (APK, arm64-v8a) / iOS/iPadOS (IPA, 需签名) / Windows (x64/ARM64 安装程序或便携 ZIP) / Web (自行部署) / AGPL-3.0
- **上手参考**：从 GitHub Releases 下载 Android 7.0+ APK（多数设备选 arm64-v8a）并安装；或按 README 自行构建 Web/其他端。安装后在“发现”分类或搜索，打开作品阅读/播放，收藏并按需下载；需登录或代理的站点可在“我的 → 站点/网络”设置。
- **适合人群**：适合需要在一个客户端聚合多个成人站点并统一搜索、阅读、播放与离线管理的成年用户。建议重点看 docs/PLATFORMS.md 与 docs/SITES.md，确认目标站点支持、登录/代理需求及各端成熟度；并自行评估第三方插件安全性。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异；需自行遵守当地法律与站点规则。部分平台仅原型/需构建，Web 远程访问需凭据与 HTTPS；备份可能含账号/Cookie，需加密妥善。

---

## 每周趋势 #3 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 42,514 · 本周 +6,346 · JavaScript · Other

**定位：** 面向编码 Agent 的本地免费插件，把工具输出放进沙箱和 SQLite 索引，按需检索，减少上下文占用。

它在编码 Agent 读取文件、执行命令或抓取页面时，把完整工具输出交给本地沙箱处理，并存入项目级 SQLite 索引（~/.context-mode/context.db），Agent 只拿到自己需要的片段。支持 Code Mode：Agent 写短脚本，脚本打印内容才进入上下文。可配合 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 个 Agent 使用，数据与索引留在本机，零遥测，安装后可离线运行。另有独立的付费 Gateway 服务，提供会话检索与跨会话记忆等功能。

**核心能力与机制：**
- 工具输出先进入本地沙箱，全文存入 SQLite 索引，Agent 按需检索，避免整段输出占满上下文。
- Code Mode 让 Agent 编写短脚本处理数据，仅脚本打印内容进入上下文，进一步压缩输入。
- 在 36 条原始输出不小于 10 KB 的基准测试中，中等回复较原始输出小 99.4%。
- 免费且本地运行，数据与索引保存在 ~/.context-mode，零遥测，安装后可离线使用。

- **技术生态**：JavaScript/Node.js / SQLite FTS5 / 本地沙箱 / Claude Code / Codex / MCP
- **上手参考**：需 Node 24.15.0 或更高；Windows 另需 Git for Windows（shell 工具用 Git Bash）。按所用 Agent 复制 README 对应安装命令即可，更新、检查与卸载步骤也在各安装块中。
- **适合人群**：适合使用 Claude Code、Codex 等编码 Agent、且常处理大体积命令或文件输出的开发者。建议重点看安装与 Agent 兼容性文档、Code Mode 工作原理，以及基准测试的测试数据与边界条件。
- **客观备注**：依赖 Node 24.15+ 及部分 Agent 的钩子/插件机制；Windows 需 Git for Windows。另有独立收费 Gateway 服务，开源插件与之区分。

---

## 每周趋势 #5 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `连续上榜`

⭐ 25,836 · 本周 +3,197 · Python · Apache-2.0

**定位：** 面向聊天平台的开源 AI 机器人框架，把 Agent、Workflow、知识库和插件接入 Discord、Telegram、飞书、微信等频道，让 AI 在对话里干活。

LangBot 是一个可自托管的 AI 机器人平台，核心是把聊天平台消息接入 Agent、Workflow、知识库和插件：社区群里可回答问题、维持秩序，团队频道可检索内部文档、摘要讨论，客服场景可基于产品指南和 FAQ 自动答复，定时或事件触发的提醒、报名、告警转发也可走工作流。它提供云端、桌面版（macOS/Windows，beta）、一键安装脚本、Docker Compose 等运行形态，适合不想自己写适配层的团队。

**核心能力与机制：**
- 可接入 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉等聊天应用，社区、团队与客服场景可复用同一套机器人能力。
- 支持 Agent、Workflow、知识库与插件：可视化画布编排流程，也可连接 Dify、n8n、Langflow 等现有 Agent/工作流。
- 知识库可容纳产品指南、FAQ 与价格等内容，用于客服或社区答复；定时提醒、活动报名、告警转发可由时间或平台事件触发。
- 提供云端、桌面版与多种自托管部署方式；一键脚本会安装 lbctl 并启动服务，随后可通过 localhost:5300 访问。

- **技术生态**：Python / Agent / Workflow / 知识库 / 插件 / Docker
- **上手参考**：推荐使用 cloud.langbot.app（免费额度含 LangBot Models，无需自备 API key，QQ 可扫码连接）；或下载 macOS/Windows 桌面版安装包（beta）。自托管可在 macOS/Linux 运行 curl -fsSL https://langbot.app/install.sh | bash，Windows 用 install.ps1，完成后打开 http://localhost:5300；也可克隆仓库进入 docker 目录用 docker compose --profile default up -d 启动。
- **适合人群**：适合想把 AI 助手放进社区群、团队聊天或客服频道的开发者与运营者，尤其其已有 Dify/n8n 流程、希望低成本接入多平台。进仓库可重点看平台适配、插件/工作流文档，以及云端、桌面版与自托管部署的差异。
- **客观备注**：桌面版仅在计算机开启时运行，需 24/7 在线应用云端或服务器部署；桌面版处于 beta，且具体平台适配、模型与插件能力可能随版本变化。

---

## 每周趋势 #6 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `新上榜`

⭐ 26,110 · 本周 +11,510 · Rust · AGPL-3.0

**定位：** 基于 Rust 与 GPUI 构建的 Windows 任务管理器，替代系统任务管理器，提供更快响应、历史追踪与丰富系统信息。

Argus 是一款现代 Windows 任务管理器，Rust 直接调用 Windows 原生接口，界面基于 GPUI Kit 原生组件，图表随屏幕刷新率连续流动。它提供进程树与列表管理、按端口/文件查找进程、CPU 每核心频率温度功耗、内存磁盘 SMART 与显卡信息，并可回看 30 天历史中任一时刻最忙进程；可替换系统任务管理器并响应 Ctrl+Shift+Esc，支持托盘/桌面/任务栏常驻读数、右键调优与规则、服务与启动项管理，以及可选的 MCP 只读 AI 访问。

**核心能力与机制：**
- 页面切换与排序中位数 28–52 ms，冷启动 739 ms，均低于系统任务管理器；繁忙时排序仍在 100 ms 以内。
- 默认保留 30 天历史，点击曲线任意时刻可查看当时最忙进程，系统任务管理器性能页仅显示最近 60 秒。
- 显示 CPU 温度（需内核传感器）、功耗、磁盘 SMART/健康、文件占用、端口连接与疑似资源泄漏，系统任务管理器不显示温度与磁盘健康。
- 可替换系统任务管理器并响应 Ctrl+Shift+Esc，运行新任务可选五种运行身份，支持托盘与桌面/任务栏常驻监控。

- **技术生态**：Rust / GPUI Kit / Windows 原生 API / DirectX 11 / MCP / Minisign
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装与更新文档安装；运行后可替换系统任务管理器并响应 Ctrl+Shift+Esc。源码构建需 Rust 1.100.0+（MSVC x86_64/aarch64）、Node.js 26.x 或 24.x LTS 与 pnpm 12.29.0、Visual Studio Build Tools C++ 桌面开发，并在仓库根目录用 PowerShell 运行 .\.\start.bat（开发模式）或 .\start.bat build（发布构建）。
- **适合人群**：适合希望替换 Windows 任务管理器、关注系统性能与进程排查的用户。进仓库可重点看 docs/start/comparison.md 的测量条件、docs/architecture/README.md 的分层数据流，以及 docs/guide/hardware-data.md 的硬件支持与限制。
- **客观备注**：仅支持 Windows 10 22H2 及以上（x64/ARM64）与 DirectX 11 设备；CPU 温度需内核传感器，部分硬件传感器覆盖有限；正式发布文件目前未启用 Authenticode 签名，且依赖 Windows 环境与可选网络/更新机制。

---

## 每周趋势 #7 · [zed-industries/gpui](https://github.com/zed-industries/gpui) · `新上榜`

⭐ 7,763 · 本周 +2,593 · Rust · Other

**定位：** Rust 编写的 GPU 加速 UI 框架，面向桌面与 Web 应用开发者，能直接调用平台图形 API 绘制界面。

GPUI 由 Zed 与 Delta 开发者打造的 Rust UI 框架，主打即时模式与保留模式结合：用 Rust 方法调用描述布局与样式（类似 Tailwind），状态变更后调用 cx.notify() 触发重绘，无需 Virtual DOM 或 hooks。它可原生运行于 macOS、Windows、Linux、FreeBSD，并通过 WebAssembly 运行于浏览器，iOS 支持仍处实验阶段；目前处于 1.0 之前，API 可能不断变化。

**核心能力与机制：**
- 直接在 Metal、DirectX 11、wgpu 和 WebAssembly 等平台图形 API 上绘制，README 称可达 120fps。
- 采用 Flexbox 布局，并用 Rust 方法调用表达间距、颜色、边框与 hover 状态，风格写法类似 Tailwind 类。
- 视图像 React 一样由状态构建元素树，但不使用 Virtual DOM 或 hooks；更新普通 Rust 结构体并调用 cx.notify() 即可画下一帧。
- 已在 Zed 和 Delta 的桌面与 Web 产品中生产使用，并提供可运行示例，覆盖布局、文本输入、虚拟化列表、自定义着色器、菜单与 AccessKit。

- **技术生态**：Rust / GPU 加速 / wgpu / Metal / DirectX 11 / WebAssembly
- **上手参考**：先安装目标 OS 的系统依赖，然后执行 cargo new my-app、cd my-app、cargo add gpui gpui_platform --features gpui_platform/font-kit,gpui_platform/wayland,gpui_platform/x11；再用快速启动示例替换 src/main.rs 并运行 cargo run。Web 端多线程构建默认需要 nightly Rust。
- **适合人群**：适合正在用 Rust 开发桌面或 Web GUI 的开发者，尤其关注高性能渲染与 Zed/Delta 实战经验。建议重点看官方 Get Started、架构与实体/上下文/视图文档，以及 crates/gpui/examples 中的可运行示例。
- **客观备注**：仍处 pre-1.0，API 可能破坏性变化且不承诺最低 Rust 版本；Web 多线程构建需 nightly Rust，iOS 仅实验支持。

---

## 每周趋势 #9 · [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) · `新上榜`

⭐ 2,335 · 本周 +293 · Lua · Other

**定位：** Path of Exile 2 的离线技能与装备规划器，帮玩家计算伤害生命等数值并规划被动树、技能与物品。

PathOfBuilding-PoE2 是 Path of Exile 2 的离线 Build 规划工具，面向需要精算和搭建角色的玩家。它以 Lua 编写，提供技能 DPS、持续伤害、生命法力/能量等全面计算，并考虑光环、buff、诅咒、怪物抗性等因素；同时支持被动树、技能与物品规划，含可搜索唯一装备数据库、稀有模板与制作系统，构建可分享或从现有角色导入。

**核心能力与机制：**
- 计算技能 DPS、持续伤害以及生命/法力/能量总量，并考虑光环、buff、充能、诅咒和怪物抗性等因素。
- 被动树规划支持宝石、半径/转换与时光宝石，并可鼠标悬停多节点后按住 Shift 点击批量分配。
- 物品规划可直接粘贴游戏内物品，含可搜索全量唯一装备数据库、稀有模板与自定义制作系统。
- 支持全技能与辅助宝石、大多被动与物品修饰符，并完整支持 minion、party play 与 support builds。

- **技术生态**：Lua / Path of Exile 2 / Build planner / DPS calculation / Passive tree planner / Item database
- **上手参考**：前往 GitHub Releases 页面下载安装向导或便携版压缩包后运行即可使用。
- **适合人群**：适合 Path of Exile 2 角色规划、装备比较和数值验证的玩家；可重点查看 Releases、计算说明与被动/物品规划功能，若参与可参考 CONTRIBUTING。
- **客观备注**：README 未明确说明商业 API 依赖、平台适配限制或运行成本；仅依据公开描述使用，具体版本与兼容性需自行确认。

---

## 每周趋势 #10 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `连续上榜`

⭐ 22,349 · 本周 +4,978 · Rust · Apache-2.0

**定位：** 一款开源推理引擎，把模型分层放进 GPU、RAM 和 SSD，让普通 Mac 和 PC 也能运行大模型。

Magnitude 是一个开源本地推理引擎，面向已有硬件的 Mac 和 PC 用户，解决显存不足以装下大模型的问题。它把稀疏 MoE 模型拆成多个专家分层：GPU 存共享层和常用专家，系统 RAM 存下一层，NVMe SSD 存其余部分，并预测并预取下一 token 需要的专家。它还会按实际芯片自动编译优化内核、匹配推测解码草稿，并配置机器参数，无需手动调参；桌面应用、无头 CLI 和 Docker 均可使用，可一键接入 Pi、OpenCode、Codex、Claude Code 等 agent。

**核心能力与机制：**
- 把模型分层放进 GPU、RAM 和 SSD，流式加载专家，让显存小于模型整体的机器也能运行。
- 按具体芯片自动编译和优化内核，并为每个模型匹配最佳推测解码草稿。
- 面向并发 agent 设计，灵活使用 KV 内存和共享前缀缓存。
- 支持 Hugging Face 的 GGUF 模型，覆盖多个主流开放权重家族，包括可从 RAM/SSD 流式加载的稀疏 MoE。

- **技术生态**：Rust / GGUF / Hugging Face / Apple Silicon / NVIDIA/AMD/Intel GPU / Docker
- **上手参考**：从 magnitude.dev/download 下载 macOS、Windows 或 Linux 安装包并运行；也可用 curl -fsSL https://magnitude.dev/install.sh | sh（macOS/Linux）或 PowerShell 中的 irm https://magnitude.dev/install.ps1 | iex 安装 CLI，Docker 安装可查文档。
- **适合人群**：适合想在普通 Mac/PC 本地运行开放大模型、并给现有 agent 接入本地推理的开发者。进仓库可重点看模型分层与专家预取的实现、芯片内核自动调优，以及不同硬件和并发 agent 场景的基准测试。
- **客观备注**：依赖本地 GPU/RAM/SSD 性能，VRAM 至少需容纳模型激活专家，溢出到 SSD 会受磁盘速度影响；README 未说明具体硬件最低配置与商业服务定价。

---

## 每周趋势 #11 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 95,592 · 本周 +2,963 · TypeScript · AGPL-3.0

**定位：** 一个开源实时全球情报仪表盘，用 AI 聚合新闻与地缘冲突、航运、市场等数据，面向需要单一态势感知界面的用户。

World Monitor 把多源 OSINT 与新闻聚合到一个地图式态势界面，覆盖地缘冲突、海上航运咽喉、航空、市场、网络与气候等层。提供 Web 免费版、Tauri 桌面版、终端与 CLI 以及 MCP/REST 接入；自托管可用 Docker 运行并使用自己的 LLM 与数据源，免费版含缓存摘要与浏览器端 Transformers.js，Pro 增加 AI 分析、场景引擎等。

**核心能力与机制：**
- 以统一地图整合新闻、冲突、航运、航空、市场、网络与气候等实时层，便于多维态势查看。
- 提供 Web、Tauri 桌面、终端仪表盘、CLI 及 MCP/REST 多种使用形态，适合不同工作流。
- 自托管基于 Docker，可用本地 Ollama 或 OpenAI 兼容端点运行 AI，数据与密钥可由自己控制。

- **技术生态**：TypeScript / Docker / MCP / REST API / Ollama / Transformers.js
- **上手参考**：可直接访问 worldmonitor.app 免费使用；也可自托管：用 Docker 部署全栈并填入自己的提供商与 LLM 密钥。终端版可执行 npx worldmonitor，CLI 可用 npm install -g worldmonitor 或 brew install worldmonitor 安装。
- **适合人群**：适合地缘分析、安全运维、市场/基础设施监控或需要多源情报聚合的开发者。建议重点看自托管架构与 Docker 配置、MCP/REST 限额与数据源，以及免费/Pro 功能差异。
- **客观备注**：免费与自托管功能、MCP 调用量及 AI 能力有明确差异；自托管需自备数据源与 LLM 密钥，商业 API 或付费计划可能带来成本。

---

## 每周趋势 #12 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 274,270 · 本周 +3,924 · Python · Other

**定位：** Nous Research 推出的自我改进 AI 代理，能从经验创建并优化技能，跨会话记忆与用户建模，适合终端与多平台使用。

Hermes Agent 是 Nous Research 开发的自主 AI 代理，核心是“学习闭环”：复杂任务后自主生成技能，技能在使用中自我改进，并通过周期性提示持久化知识；它用 FTS5 会话搜索加 LLM 摘要实现跨会话回忆，用 Honcho 进行对话式用户建模。产品形态上既有带多行编辑、斜杠命令补全与流式工具输出的完整 TUI，也经单一网关接入 Telegram、Discord、Slack、WhatsApp、Signal 等平台，并支持语音备忘录转写与跨平台会话延续。它可在本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等终端后端运行，另有 cron 定时自动化与子代理并行委托；模型可切换至 Nous Portal、OpenRouter、OpenAI 或自定义端点。

**核心能力与机制：**
- 内置学习闭环：复杂任务后自主创建技能，技能在使用中自我改进，并通过周期性提示持久化知识。
- FTS5 会话搜索配合 LLM 摘要，支持跨会话回忆；Honcho 用于 dialectic 用户建模。
- 单一网关接入 Telegram、Discord、Slack、WhatsApp、Signal 与 CLI，支持语音备忘录转写和跨平台会话连续性。
- 提供本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 等六种终端后端，部分服务端环境空闲时休眠以降低成本。

- **技术生态**：Python / TUI 终端界面 / FTS5 / Honcho / Docker / SSH / Modal / Daytona / Vercel Sandbox / Telegram / Discord / Slack / WhatsApp / Signal
- **上手参考**：Linux、macOS 或 WSL2 可执行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash 安装；Windows PowerShell 可执行 iex (irm https://hermes-agent.nousresearch.com/install.ps1)。安装后加载 shell 配置并运行 hermes 开始聊天。
- **适合人群**：适合希望用 AI 代理处理长流程、自动化定时任务并跨聊天平台使用的开发者与运维者。建议重点看学习闭环与技能机制、网关与多平台接入、终端后端及定时调度的文档，并对比不同模型与后端下的成本和效果。
- **客观备注**：依赖外部模型服务与多种运行后端，成本和可用性随模型、平台及任务量变化；README 未充分说明许可细节，安装与兼容性需按平台文档确认。

---

## 7天新星 #1 · [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · `连续上榜`

⭐ 30,641 · 7天新星 · Python · MIT

**定位：** 一款免费开源的语音+屏幕桌面代理，支持 macOS、Windows、Linux，可接任意 LLM 模型，边说边操作。

Freefall 是一个语音与屏幕驱动的桌面代理：实时流式传输屏幕与语音，说话时就开始行动，快速判断交给快速决策模型，复杂规划交给大模型。它面向需要用自然语言操控电脑的用户，替代 OpenAI Skydive，支持 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地模型。macOS 版成熟，Windows/Linux 处预览；macOS 需 14+ 且 Apple silicon，Intel Mac 不支持。

**核心能力与机制：**
- 边说边行动：屏幕与语音流式传输，说话时即开始操作，快速判断交给快速决策模型，复杂规划交给大模型。
- 模型开放：可接 OpenAI、Anthropic、Google Gemini、OpenRouter 或本机运行的模型，Demo 脚本模型无需密钥与网络。
- 安全与可控：安装前校验 SHA-256，密钥存登录 Keychain；首次开机 dry run 只规划不点击，onboarding 说明数据发往何处。
- 多平台与自检：macOS 14+ Apple silicon，Windows MSI 与 Linux AppImage 预览；readiness.json 与 make doctor 检查权限与模型配置。

- **技术生态**：Python / macOS / Windows / Linux / OpenAI / Anthropic / Google Gemini / OpenRouter
- **上手参考**：macOS 可执行 curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh（校验 SHA-256 且无 sudo）；或 git clone 后 make app 并打开 app/build/Freefall.app。首次打开需授权屏幕与系统音频、辅助功能、麦克风，选模型并粘贴密钥或选 Demo/Local。
- **适合人群**：适合想用语音操控桌面、希望换用自己模型的开发者与用户。进仓库可重点看安装与权限流程、模型与数据发送说明，以及 macOS 签名/公证与 Windows/Linux 预览状态。
- **客观备注**：macOS 版未签 Apple Developer ID，首次打开需手动 Open Anyway；Windows/Linux 仅预览，安装包未签名；依赖商业 API 或本地模型，权限与平台适配需注意。

---

## 7天新星 #2 · [anthropics/rattle](https://github.com/anthropics/rattle) · `新上榜`

⭐ 8,491 · 7天新星 · Rust · Apache-2.0

**定位：** Rust 风格的依赖类型语言，面向需要形式化验证的通用程序开发，目标是从源码到 x86 可执行字节实现端到端正确性保证。

Rattle 是一个 Rust 风格、依赖类型的语言，函数可带 requires/ensures 契约，契约用 AnTT 证明助手书写；编译器把契约提升为 MIR 上的证明义务，再经已验证后端降级为 x86 Linux 可执行文件，内存安全默认启用。表面语言到 MIR 的编译被信任，编译器由 AnTT 引导，定位为研究预览且不维护、不接受贡献。

**核心能力与机制：**
- 函数标注 requires/ensures 契约，契约在 AnTT 中表达并生成 MIR 证明义务
- 含已验证自托管 O3 后端，目标调试构建比 Rust 快约 10 倍，增量模式编辑到二进制不足 100ms
- 演示含验证编译器、验证 zlib（约 1.5 倍 libdeflate 解压速度，初步基准）和验证光线追踪器
- AnTT 库含近全部 Lean Mathlib（23 万余定理）及一个 GRH 证明的 1.4 GB 证明项翻译与校验

- **技术生态**：Rust / 依赖类型 / AnTT 证明助手 / Lean / x86 / LLVM O3
- **上手参考**：README 节选未提供安装或运行命令，无法给出具体上手步骤。
- **适合人群**：适合关注形式化验证、系统编程与 LLM 辅助证明的开发者；建议重点看 rattle 编译器与 MIR 语义、AnTT 理论及 x86 模型文档，并核对验证演示的基准与信任边界。
- **客观备注**：研究预览、未维护且不接受贡献；未做安全审计，不应用于部署或验证不可信/恶意代码。

---

## 7天新星 #3 · [saadkamal/opensky](https://github.com/saadkamal/opensky) · `连续上榜`

⭐ 5,684 · 7天新星 · JavaScript · MIT

**定位：** 一款免费开源的桌面 AI 代理，支持 macOS、Windows 和 Linux，能用语音或文本控制电脑操作，替代 OpenAI Skydive。

Opensky 是一款桌面 AI 代理，基于 Electron 构建，可在 macOS、Windows 和 Linux 上运行。用户可用语音或文本下达指令，它能打开应用、点击按钮、滚动和输入文字，并跨窗口操作。支持 ChatGPT 登录、自带 API 密钥，或用 Ollama 和 Whisper 完全本地运行；Mac 和 Windows 安装后语音功能可用，Linux 需自行配置 Whisper。

**核心能力与机制：**
- 可用语音或文本控制桌面，可打开应用、点击按钮、滚动和输入文字，并跨窗口操作。
- 支持 ChatGPT 登录、自定义 API 密钥，或用 Ollama 和 Whisper 离线本地运行。
- Mac 和 Windows 安装后语音可用，默认语音转文字在本机处理；Linux 需自行添加 Whisper。
- 提供 0.9.2 桌面安装包，Mac 应用和安装包经 Apple 公证，Windows 安装包已签名。

- **技术生态**：Electron / JavaScript / ChatGPT / Gemini Live / Ollama / Whisper
- **上手参考**：从 GitHub Releases 下载 macOS、Windows 或 Linux 的 0.9.2 安装包并安装；首次启动可选 AI，若不想用账号或 API 密钥，选“Decide later”，输入 `label Hello` 测试，再输入 `open downloads` 打开下载文件夹。
- **适合人群**：适合想用自然语言操控桌面、并重视隐私或希望本地运行的开发者与用户；建议重点看本地运行文档、语音数据处理设置，以及与 Skydive 的对比。
- **客观备注**：语音与 AI 调用可能依赖云服务，需留意 Settings → Voice 中谁能收到语音；Linux 语音需自行配置 Whisper，平台适配与权限设置可能增加使用复杂度。

---

## 7天新星 #4 · [lymvista/DeskDive](https://github.com/lymvista/DeskDive) · `连续上榜`

⭐ 3,307 · 7天新星 · Rust · Apache-2.0

**定位：** 一款约17MB的Rust开源桌面控制工具，让AI模型或编码代理低延迟观察屏幕并操作鼠标键盘，支持Linux、macOS与Windows。

DeskDive是一个原生Rust桌面自动化代理，提供屏幕观察、指针/键盘控制和点击穿越覆盖层，无Electron外壳且无需CUDA。它面向希望让AI或现有编码代理操作桌面的开发者，采用约14–18MB单一二进制运行，支持DeepSeek、Gemini Live、Ollama或任何通过stdio MCP的模型。物理鼠标/键盘输入会立即暂停执行，风险操作需本地Confirm点击，外部MCP客户端无法批准或绕过。

**核心能力与机制：**
- 无Electron外壳且无CUDA要求，提供低延迟屏幕观察与指针/键盘控制。
- 点击穿越覆盖层可显示操作提示，且不被捕获到截图帧中。
- 物理输入立即暂停执行，风险操作等待本地Confirm，外部MCP无法批准或绕过。
- 可通过MCP接入Claude Code、Codex、OpenCode、Cursor等编码代理，提供6个桌面工具。

- **技术生态**：Rust / MCP (stdio) / Linux / macOS / Windows / X11 / Wayland / DeepSeek / Gemini Live / Ollama / Claude Code / Codex / OpenCode / Cursor
- **上手参考**：可直接运行安装脚本：Linux/macOS用curl安装，Windows用PowerShellirm安装；也可从源码用Rust 1.89+构建，Linux可加--features wayland。安装后运行deskdive doctor --json并用deskdive connect注册到编码代理。
- **适合人群**：适合希望让AI代理操作桌面、或使用编码代理的开发者。建议重点看v0.4.0升级与架构指南、MCP工具说明，以及X11/Wayland和macOS权限文档，并对比截图延迟与确认流程。
- **客观备注**：Windows二进制尚未Authenticode签名，可能触发SmartScreen；macOS需清除隔离并授予屏幕录制与辅助功能权限；Linux目标GLIBC 2.39，Wayland支持需注意。

---

## 7天新星 #5 · [anomalyco/blood](https://github.com/anomalyco/blood) · `连续上榜`

⭐ 2,491 · 7天新星 · 未知语言 · MIT

**定位：** Blood 是一个零 unsafe、带类型化效应与值语义的自举系统编程语言，并已提供多个纯 Blood 实现的 CLI 工具。

Blood 面向系统编程，主打零 unsafe、类型化效应（如 needs/fails 声明所需服务与可能错误）、值语义与词法所有权，并主张无垃圾回收、可预测内存使用。其编译器为增量、按定义寻址的设计，类型检查、所有权验证与受影响测试可在毫秒级重跑。当前编译器与标准库源码尚待开源发布；已有五个纯 Blood、零 unsafe 的 CLI 工具（bgrep、bfd、bdu、bjq、bawk）可在 macOS/Linux 使用，Windows 需访问官网。

**核心能力与机制：**
- 零 unsafe：编译器、标准库及五个 CLI 工具均用安全 Blood 编写，无 unsafe 块。
- 类型化效应与能力：函数用 needs/fails 声明所需服务（如 Fs、Net、Tasks、Arena）与可抛出错误。
- 值语义与词法所有权：生成原生二进制，无垃圾回收，内存使用可预测。
- 增量定义寻址编译器：程序按定义存储，类型检查、所有权验证与受影响测试可毫秒级重跑。

- **技术生态**：Blood 编程语言 / 系统编程 / CLI 工具 / 自举编译器 / 类型化效应 / 所有权与值语义
- **上手参考**：可通过 Homebrew 安装全部五个工具：brew install anomalyco/tap/blood-tools（macOS arm64 与 Linux）；也可单独安装，如 brew install anomalyco/tap/bgrep。README 另提供各工具的 curl 安装脚本。
- **适合人群**：适合关注安全系统编程、零 unsafe 与效应类型化的开发者，以及想用更快 CLI 替代 rg/fd/du/jq/gawk 的用户。进仓库可重点看编译器与标准库开源进度、增量编译器设计，以及各工具与 ripgrep/fd/jq 等的基准测试与兼容性差异。
- **客观备注**：编译器与标准库源码尚未开源，主要工具仅限 macOS/Linux（Windows 需官网），且性能数字来自 README 声明的基准测试。

---

## 7天新星 #6 · [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) · `新上榜`

⭐ 2,381 · 7天新星 · C · AGPL-3.0

**定位：** 用 ESP32-S3 的 Wi-Fi 芯片当 SDR，软 SIM 接入真实 LTE 网络，实现无调制解调器、无 SIM 卡的 4G 手机与数据通信。

NoModem 把 ESP32-S3 的 Wi-Fi 无线电当作软件定义无线电：读取原始 I/Q 采样并回放计算出的 I/Q 信号，结合 srsRAN 提供的 LTE 信号处理与协议，通过 onomondo-uicc 运行 SoftSIM 配置文件，最终呈现为普通 ESP-IDF 网络接口，可用 UDP/TCP 套接字通信。无需调制解调器或 SIM 卡，开发板即可运行仅接收的小区扫描器；连接真实网络需 SoftSIM 并在测试实验室环境中进行，因会在许可频段发射。

**核心能力与机制：**
- 利用 esp-sdr 读取并回放原始 I/Q 采样，把 Wi-Fi 无线电变成软件定义 LTE 收发设备。
- 用 srsRAN 组件实现 LTE 信号处理与协议，配合 SoftSIM 完成网络注册与 IP 获取。
- 提供仅接收的小区扫描器，可扫描多频段并输出 PCI、带宽、信号、SNR 等信息。
- 板子自带自检，报告 30 个小区 0 错误，并给出每突发搜索与识别耗时。

- **技术生态**：C / ESP32-S3 / ESP-IDF / esp-sdr / srsRAN / onomondo-uicc
- **上手参考**：安装 ESP-IDF 后，进入 apps/cell_scan 执行 idf.py set-target esp32s3、idf.py build flash monitor 即可刷写并打开监控；也可用浏览器闪存页面一键刷写。扫描前无需 SoftSIM。
- **适合人群**：适合对软件定义无线、LTE 协议与嵌入式无线感兴趣的开发者。建议重点看 apps/cell_scan 的构建与扫描流程，以及连接真实网络所需的 SoftSIM、频段与实验室合规说明。
- **客观备注**：连接真实网络需 SoftSIM 并在测试实验室进行，发射涉及许可频段与当地法规；接收扫描受周围小区与天线影响。

---

## 7天新星 #7 · [azakhary/humanoit](https://github.com/azakhary/humanoit) · `连续上榜`

⭐ 2,187 · 7天新星 · JavaScript · MIT

**定位：** 面向3D角色创作者的开源浏览器编辑器，集成身体面部雕刻、基于线的发型修剪与图案服装设计与动画。

Humanoit 把 MetaHuman Creator 的身体面部控制、Ornatrix 式线状发型工具和 Marvelous Designer 式图案服装设计整合到一个浏览器编辑器中。用户可在浏览器内雕刻面部、修剪单根发丝、绘制2D服装图案并模拟布料垂坠，再调整角色比例复核合身度。编辑器运行在桌面 Chrome 或 Edge，需安装 Humanoit Companion 准备角色文件并运行可选工具，项目保存位置由用户选择。

**核心能力与机制：**
- 在 Face → Sculpt 开启 Markers 后可拖动鼻尖，按住 Shift 拖动调整深度，并用 Expression → Smile 检查表情。
- Hair → Hairstyle 可选择发型，Edit hairstyle → Edit 中进入 Strands → Tint 调配色，点击单根发丝添加彩色条纹。
- Clothing → Library 添加毛衣和百褶裙后，在 Outfit 选中裙子打开 Pattern 编辑面板，并可通过 Material → Dye 改变毛衣颜色。
- 可导出可编辑 .humanoit 项目、当前姿态带可见服装的 Rigged GLB、动画 Rig 中性 GLB、OBJ 表面模型、测量 CSV 和视口 PNG。

- **技术生态**：JavaScript / Node.js 22.12+ / 浏览器编辑器（Chrome/Edge） / Humanoit Companion / GLB / OBJ / CSV / PNG 导出 / MIT 开源
- **上手参考**：需 Node.js 22.12 或更新；在仓库根目录执行 npm ci、npm run dev，打开 localhost:5848/editor。首次启动需下载约 186 MB 编辑器文件，并启动 Humanoit Companion 后在批准窗口连接并下载。
- **适合人群**：适合想在浏览器内一体化做3D角色造型、发型和服装的开发者与设计者。建议重点看 docs/editor.md 的编辑指南与首次启动说明，以及 docs/companion.md 中 Companion 与本地运行边界的说明。
- **客观备注**：需桌面 Chrome/Edge 并安装 Humanoit Companion，首次下载较大；README 未说明云端或离线完整能力，商业 API 依赖未提及。

---
