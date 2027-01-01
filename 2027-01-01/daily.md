# GitHub 每日趋势总榜 · 2027-01-01

> 数据来源：GitHub 每日趋势 11 + 每周趋势 10 + 7天新星 9（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `连续上榜`

⭐ 15,943 · 今日 +1,260 · Python · MIT

**定位：** 面向游戏开发者的 Agent 技能包，能把自然语言描述转化为 2D 像素游戏素材（角色、动作、地图，甚至可在浏览器玩的完整游戏），无需 API Key。

Agent Sprite Forge（ASF）是一套可接入 Claude Code、Codex、Grok、Antigravity 等 AI 编码工具的“agent skills”，让 AI 按你的风格要求生成 2D 游戏美术：先让 agent 用三到四种风格画出游戏中的一小块场景，你选定风格后，后续角色、动作、地图和特效都沿用该风格。它不依赖视频模型，Claude 负责编排与逐像素修正，Codex 负责绘制；生成的素材可组合成可在浏览器游玩的游戏示例（如 HUNDRED BONES）。README 说明其自身无固定视觉风格，风格由用户选择；部分相机与动态光效来自作者自写脚本。

**核心能力与机制：**
- 同一场战斗可生成八种风格（8-bit、16-bit、可携手设备风、hi-bit、HD-2D、移动 RPG、黑白、ink），每种风格有独立角色、场景、动作与特效。
- 以像素尺寸与配色量化风格：8-bit 角色 29 像素高、8 色；16-bit 角色 48 像素高、44 色，便于按目标平台控制像素与色数。
- 支持角色动作与动画：README 提到 46 个 idle 同时呼吸、五种武器与 24 图标、九个伙伴各自 idle 与攻击，以及可逐帧绘制的动作。
- 可输出可在浏览器玩的游戏：免费试用含两个 Boss，支持英文与中文；但该示例游戏的代码与艺术不属于本仓库或其许可证。

- **技术生态**：Python / Agent Skills / Claude Code / Codex / Grok / Antigravity / MIT 许可
- **上手参考**：README 节选未给出具体安装命令；可按其面向 Claude Code、Codex、Grok、Antigravity 的说明接入 Agent skills，再用自然语言描述角色、风格与场景，由 agent 生成素材并组合成可浏览器游玩的游戏。
- **适合人群**：适合想用 AI 快速产出像素游戏美术与原型的开发者、独立游戏团队及 AI 编码工具用户。建议重点看 docs/playable-games.md 与 docs/pixel-styles.md，理解风格选择流程、可玩游戏示例，以及它与自建脚本/相机光效的边界。
- **客观备注**：依赖所接入的 AI 订阅或工具能力；README 称一个 AI 订阅即可、无需 API Key，但具体成本与限制未在节选中说明。示例游戏代码与艺术不含于本仓库及 MIT 许可。

---

## 每日趋势 #2 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 363,597 · 今日 +1,489 · Shell · MIT

**定位：** 一套面向真实工程师的 AI 编码代理技能包，用于对齐需求、控制流程并提升代码质量，适配多种主流 Agent 工具。

这是一个由作者日常使用整理的 Agent 技能集合，主打“真实工程”而非 Vibe Coding。与 GSD、BMAD、Spec-Kit 试图完整接管流程不同，这些技能更小、可适配、可组合，兼容多种模型。安装后可在 Claude Code、Codex、GitHub Copilot、Gemini CLI 等工具中使用，并通过 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置；核心是先用 grill-me/grill-with-docs 让 Agent 向你提问对齐需求，再用其他技能处理实现与文档等工程任务。

**核心能力与机制：**
- 提供 /grill-me 与 /grill-with-docs：在动手前让 Agent 提问详细澄清需求，减少需求与实现不一致。
- 技能设计小巧、可适配、可组合，并声称可与任何模型配合使用，便于按需修改。
- 支持多种 Agent 安装方式：Claude Code、Codex、GitHub Copilot、Gemini CLI，以及通用 npx 安装器。
- 提供 /setup-matt-pocock-skills 初始化，按仓库配置问题追踪器、标签和文档保存位置。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按 Agent 安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 codex plugin add mattpocock-skills@mattpocock；其他工具可用 npx skills@latest add mattpocock/skills -a。安装后在 Agent 中运行 /setup-matt-pocock-skills 初始化。
- **适合人群**：适合经常使用 Claude Code、Codex 等编码 Agent、希望减少需求偏差和流程失控的开发者。建议重点看 grill-me/grill-with-docs 的使用方式、/setup-matt-pocock-skills 的配置说明，以及各 Agent 安装与更新差异。
- **客观备注**：依赖各 Agent 插件/市场机制与安装命令，不同工具更新方式和兼容性可能变化；技能内容需按项目适配，README 未覆盖全部细节。

---

## 每日趋势 #3 · [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) · `连续上榜`

⭐ 56,003 · 今日 +207 · TypeScript · AGPL-3.0

**定位：** Shannon 是 Keygraph 开发的自主 AI 渗透测试代理，面向 Web 应用与 API，结合源码分析与真实攻击验证，帮助团队在漏洞进入生产前发现并证明问题。

Shannon 面向 Web 应用和 API 的安全测试，核心思路是“源码分析 + 实战利用”：先分析代码识别潜在攻击路径，再用浏览器自动化和命令行工具对运行中的应用与 API 发起真实攻击，只有能用可工作证明概念验证的漏洞才进入最终报告，体现“No exploit, no report”。它以命令行方式本地运行，通过交互式启动器引导配置与首次渗透测试，适合在每次构建或发布前按需执行，弥补传统年度渗透测试覆盖不足的问题；README 也说明它旨在协助专业渗透测试与红队，而非替代人类。

**核心能力与机制：**
- 结合源代码分析与浏览器自动化、命令行工具，对运行中的 Web 应用和 API 执行真实攻击。
- 仅将有可用证明概念验证的漏洞纳入最终报告，强调“No exploit, no report”。
- 可按需在每次构建或发布时运行，定位传统年度渗透测试的覆盖缺口。
- 提供 GitHub Actions 等 CI/CD 集成方向，并支持本地命令行运行与商业版/企业版同源代理。

- **技术生态**：TypeScript / AI Agent / 浏览器自动化 / API 安全 / CI/CD / GitHub Actions / LLM 驱动
- **上手参考**：可执行 npx @keygraph/shannon@latest 启动，交互式引导完成设置并运行首次渗透测试；README 还列出先决条件与运行说明。
- **适合人群**：适合希望在 CI/CD 中做自动化安全验证、或关注 AI 驱动渗透测试的开发者与安全团队；建议重点看源码分析与真实利用如何配合、报告证明逻辑，以及 CI/CD 集成与安全范围限制。
- **客观备注**：需自行运行并配置模型/密钥，可能依赖商业 API 与扫描成本；仅证明可验证漏洞，不替代专业人员，须遵守授权与法律范围。

---

## 每日趋势 #4 · [opendatalab/MinerU](https://github.com/opendatalab/MinerU) · `连续上榜`

⭐ 90,582 · 今日 +968 · Python · Other

**定位：** MinerU 能把 PDF、OFD、Office、WPS、iWork、LaTeX、EPUB 等复杂文档转成 LLM 友好的 Markdown 或结构化 JSON，适合 Agent 读取和解析。

MinerU 面向文档解析与数据提取，支持 PDF/OFD、扫描与图片 OCR，以及 Microsoft Office、WPS、OpenDocument、Apple iWork、LaTeX、EPUB、RTF、CSV/TSV 和网页文档；它可在本地运行，也提供 Web 演示，输出 Markdown 或结构化 JSON。核心流程包括布局分析、OCR、公式与表格解析，并能读取长文档、引用原页或原块。4.5 版强调更广的真实文档覆盖、更小模型包和更快解析，并把 WebUI 拆为可选包以精简核心安装。

**核心能力与机制：**
- 支持超高、超宽和折叠文档，并自动校正扫描或照片中的倾斜与透视失真。
- 可直接解析 Pages、Numbers、Keynote、LaTeX 源文件和 WPS 的 .wps/.et/.dps，无需先转 PDF。
- 可提取文本、表格、公式和图形，输出 Markdown 或结构化 JSON，并支持分段读取长文档及引用页/块。
- 4.5 版在 OmniDocBench 1.6 上标准模式得 95.71，基础模式得 93.07，并称基础版模型更小、GPU 解析更快。

- **技术生态**：Python / OCR / 布局分析 / Markdown/JSON / ONNX / WebUI
- **上手参考**：README 提供在线演示和本地快速开始；也可通过 `npx skills add opendatalab/MinerU --skill mineru --global --yes` 安装 Agent Skill，再用 MinerU CLI 处理文档。具体安装命令需查看 README 完整内容。
- **适合人群**：适合需要把 PDF、扫描件和 Office 文档变成机器可读内容的开发者、Agent 作者和文档自动化用户。建议重点看支持格式与限制、解析层级（flash/basic/standard/advanced）的质量与资源权衡，以及本地与远程服务的上传策略。
- **客观备注**：解析质量可能受文档格式、扫描质量和层级选择影响；本地解析可能占用 GPU/CPU 资源，远程服务还需注意文档上传与隐私。

---

## 每日趋势 #5 · [soxoj/maigret](https://github.com/soxoj/maigret) · `新上榜`

⭐ 42,933 · 今日 +152 · Python · MIT

**定位：** 仅凭用户名就能在 30,000+ 网站上查找账户并收集资料的 OSINT 命令行工具，面向调查人员与开发者。

Maigret 是一个基于 Python 的 OSINT 工具：给定一个用户名，它会在大量网站上检查账户是否存在，并从个人资料页面或站点 API 提取可用信息、关联其他账户，支持递归搜索发现的用户名和 ID。默认运行检查流量排名最高的 500 个站点，可用 -a 扫描全部站点或用 --tags 按类别/国家筛选；它还能检测并部分绕过限流、审查与 CAPTCHA，支持 Tor/I2P 与域名检查，并附带网页界面以图形浏览结果和导出报告。

**核心能力与机制：**
- 支持 30,000+ 站点；默认检查 500 个高流量站点，-a 扫描全部，--tags 按站点类别/国家筛选。
- 从个人资料页和站点 API 提取账户持有人信息，并发现并链接其他账户。
- 基于发现的用户名和其他 ID 进行递归搜索；可检测并部分绕过块、审查与 CAPTCHA。
- 每 24 小时从 GitHub 获取自动更新的站点数据库，离线时回退内置数据库；支持 Tor/I2P 与域名检查。

- **技术生态**：Python / CLI / OSINT / PyPI / Web 界面 / OpenAI 兼容 API
- **上手参考**：需 Python 3.10+；执行 pip install maigret 后运行 maigret YOUR_USERNAME。也可通过社区 Telegram bot 或 Cloud Shell 使用；网页界面可按 README 启动。
- **适合人群**：适合做 OSINT 调查、账户关联与资料收集的研究人员及开发者；建议重点看站点数据库、-a/--tags 扫描范围、提取与递归搜索逻辑，以及 --ai 的 API 依赖与报告输出。
- **客观备注**：依赖公开网页与站点数据库，可能受反爬、CAPTCHA、地区限制或站点变更影响；--ai 需接入 OpenAI 兼容 API 并产生调用成本，且结果需人工核验。

---

## 每日趋势 #6 · [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · `连续上榜`

⭐ 227,369 · 今日 +1,189 · TypeScript · AGPL-3.0

**定位：** 面向 AI Agent 的网页知识基础设施，能搜索、抓取并交互网页，输出干净 Markdown 或结构化数据。

Firecrawl 把网页接入 AI Agent：可搜索网页并获取结果全文，抓取任意页面转为清洁 Markdown、结构化 JSON、截图等，并可对已抓取页面用提示或代码点击、导航、操作。提供 Firecrawl Local（单二进制、本地 MCP 服务器与 API）、Cloud（托管、扩展搜索与 Alexandria 数据源）和自托管服务器三种形态，配套 SDK、CLI 与 API。

**核心能力与机制：**
- 抓取网页并转为清洁 Markdown、结构化 JSON、截图等，减少 Agent 消耗的 token。
- 搜索网页并返回带 URL、标题和 Markdown 正文的结果，便于 Agent 直接使用。
- Interact 可在已抓取页面上用自然语言提示或代码点击、导航、操作页面。
- 提供 Local、Cloud 与自托管三种形态，并配套 SDK、CLI 和 MCP 服务器。

- **技术生态**：TypeScript / MCP / Firecrawl API / Firecrawl CLI / SDK / Markdown
- **上手参考**：无需注册或 API key 时可用：npx -y firecrawl-cli@latest scrape https://firecrawl.dev；也可用 firecrawl scrape <url> 或 firecrawl search <query> --limit 5，云端 API 需 API key。
- **适合人群**：适合需要让 Agent 读取网页、搜索并操作页面的开发者；建议重点看 Local/自托管部署、Scrape/Interact/Search 的 API 与 SDK 文档，以及 Cloud 与 Alexandria 的差异。
- **客观备注**：Cloud 依赖 API key/信用额度，Keyless 按 IP 每日限额；自托管需基础设施，动态页面与交互可能增加复杂度与成本。

---

## 每日趋势 #7 · [shinyobjectz/raea](https://github.com/shinyobjectz/raea) · `连续上榜`

⭐ 9,568 · 今日 +318 · TypeScript · Other

**定位：** 面向 AI 代理的 TypeScript 视频/图形/3D/游戏渲染引擎，让你用自然语言描述内容，由 AI 编辑并在本地 GPU 生成成片。

raea（Render Anything Engine）把创作流程交给 AI 代理：你用自然语言下达剪辑或制作需求，代理调用 raea 命令生成视频、广告、动画或 3D 游戏。场景用 TSX 代码编写，可混合文字、素材、音频与 3D，基于 Solid 和 Three.js 构建；渲染可用 GPU 加速，也可导出网页或运行游戏窗口。核心特点是按语义剪辑、一个场景复用多版本，并支持光线追踪等高级渲染。

**核心能力与机制：**
- AI 代理可按话语内容剪辑：识别谁在说什么，代理选择片段而非时间码，切割变化时字幕随之调整。
- 一个场景可生成多个版本：开场、促销、时长和尺寸共用同一场景，修改后能同步应用到多个成片。
- 支持代码驱动创作：用 TSX 编写场景，结合 Solid 与 Three.js 混合文字、素材、音频和 3D；可导出网页、运行游戏或导出视频。
- 提供 GPU 渲染与光线追踪：视频可在 GPU 上无浏览器渲染；光线追踪用 Slang 编写着色器，利用 Metal、Vulkan 或 WebGPU 执行。

- **技术生态**：TypeScript / SolidJS / Three.js / GPU 渲染 / Slang / FFmpeg
- **上手参考**：macOS Apple Silicon 或 Linux x86_64 可执行 curl -fsSL https://raea.io/install | sh 安装；Windows 10/11 在 PowerShell 中运行 irm https://raea.io/install.ps1 | iex。免费且无需账号；Linux 需安装 FFmpeg 与相关音频依赖。
- **适合人群**：适合希望用 AI 代理批量制作广告、短视频、动画或原型游戏的开发者和创作者。建议重点看场景 TSX 示例、版本/尺寸批量导出文档，以及 GPU 与 FFmpeg 渲染的基准测试，确认本地硬件与工作流是否匹配。
- **客观备注**：依赖本地 GPU/图形能力与 FFmpeg 等系统组件；光线追踪更耗时，跨平台支持与硬件差异可能影响速度和效果。

---

## 每日趋势 #8 · [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) · `新上榜`

⭐ 8,761 · 今日 +35 · Go · MIT

**定位：** Hatchet 是一个编排引擎，用于后台任务、AI 代理和持久工作流，支持 Python、TypeScript、Go、Ruby，提供队列、重试、监控与告警。

Hatchet 是一个用于大规模编排后台任务、AI 代理和持久工作流的平台，支持 Python、TypeScript、Go 和 Ruby 应用，可通过 Hatchet Cloud 或自托管使用。它提供任务队列、可配置重试（含指数退避）、Cron 与定时运行、事件与 Webhook 触发、DAG 编排、暂停/恢复、优先级、限流、公平调度和 Worker 槽位等功能。其核心特点是用 Postgres 作为任务运行时和可观测性的持久层，便于自托管；同时提供实时 Web UI、告警、日志与监控。

**核心能力与机制：**
- 支持一次性后台任务，提供 fire-and-forget 和 fire-and-wait 两种模式，并带订阅。
- 可配置重试策略，支持指数退避，并提供 Cron、定时运行和事件/Webhook 触发。
- 用 Postgres 作为任务运行时和可观测性的持久层，便于自托管；支持 DAG、durable tasks、durable sleep 与 event waits。
- 提供优先级、限流（含动态限流）、基于 Worker 标签/亲和性的调度、Worker 槽位和公平调度。

- **技术生态**：Go / Postgres / Docker / Python / TypeScript / Ruby
- **上手参考**：安装 Hatchet CLI（需本地 Docker）：curl -fsSL https://install.hatchet.run/install.sh | bash，然后 hatchet --version，hatchet server start 启动本地服务；也可注册 Hatchet Cloud 试用。
- **适合人群**：适合需要可靠后台任务、AI 代理编排和可观测性的开发者，尤其关注自托管与 Postgres 持久化方案。建议重点看文档中的 durable tasks、DAG、重试/调度策略以及 Cloud 与自托管对比。
- **客观备注**：自托管需 Docker 等基础设施，云服务可能涉及商业依赖；README 未说明具体成本、性能数据或平台适配阶段。

---

## 每日趋势 #9 · [bytedance/deer-flow](https://github.com/bytedance/deer-flow) · `新上榜`

⭐ 88,282 · 今日 +376 · Python · MIT

**定位：** 字节开源的超级 Agent 运行时（harness），用子代理、记忆、沙箱与可扩展技能协同完成从研究到编码、创作的长周期任务。

DeerFlow（Deep Exploration and Efficient Research Flow）面向需要数分钟到数小时完成的复杂任务，提供一个可编排子代理、持久记忆与沙箱执行环境的 Agent 运行时；用户可通过技能扩展能力，并借助消息网关接入不同入口。它以 2.0 全新重写实现，定位不只是深度研究工具，还可用于数据流水线、幻灯片、看板和内容自动化等场景；本地或 Docker 均可运行，默认访问 http://localhost:2026。

**核心能力与机制：**
- 以 harness 运行时编排子代理、记忆和沙箱，把多步骤研究、编码与创作任务拆分执行。
- 通过可扩展技能扩展 Agent 能力，并集成 InfoQuest 智能搜索与爬取工具集。
- 提供沙箱隔离的执行环境，适合需要长时间运行、跨工具调用的任务。
- 2.0 为自底向上重写，与 1.x 无代码共享；1.x 仍保留在 main-1.x 分支。

- **技术生态**：Python / Docker / Node.js 22+ / pnpm / uv / nginx / Redis checkpoint
- **上手参考**：克隆仓库后运行 make setup，交互式向导生成 config.yaml 与 .env；推荐用 make docker-init 拉取沙箱镜像、make docker-start 启动服务，也可本地执行 make check、make install、make dev，随后打开 http://localhost:2026。
- **适合人群**：适合需要构建长周期、多代理或研究编码混合任务的开发者与团队；建议重点看 2.0 架构与沙箱、记忆、技能及子代理编排文档，并对比 1.x 与实际任务成本。
- **客观备注**：依赖模型服务与配置密钥，Docker/本地部署和生产暴露需按安全文档配置；README 未充分说明全部成本与平台适配细节。

---

## 每日趋势 #10 · [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) · `连续上榜`

⭐ 7,774 · 今日 +1,774 · Rust · GPL-2.0

**定位：** 一款 Rust 编写的 UEFI 预驱动工具，用于在 Windows/Linux/Hackintosh 等 EFI 启动系统中解锁 NVIDIA 显卡的 Tensor 计算性能限制，无需刷 VBIOS。

它在操作系统驱动加载前以 UEFI 预驱动方式运行，通过 SEC2 清理、FWSEC/WPR2 处理、签名 Booter 以及通用任意 PLM 攻击 payload 等阶段，恢复被厂商限制的 GPU 计算单元（如 TPC/SM/GPC），从而提升张量吞吐与 AI/图形性能。工具从 U 盘启动，解锁后自动进入 Windows、Linux 或其他可 EFI 启动系统；状态每次引导由 loader 重放，断电后恢复原状，不刷写 VBIOS。README 称其已在多数 RTX 20/30/40 与 GTX 16 系列上验证，并给出多项实测增益，但具体效果受卡型、功耗墙与精度路径影响。

**核心能力与机制：**
- 支持 GTX 16、RTX 20、RTX 30、RTX 40 系列通用 UEFI 预驱动解锁，从 U 盘启动并自动进入 Windows/Linux 等系统。
- RTX 20/30/40 通过 FEAT SS0/SS1 解除 FP32 累加张量半速限制，README 称最高约 2×；GTX 1650 TU106 版实测 SM 从 14 增至 36，CUDA 核心 +157%。
- 无需刷写 VBIOS，解锁状态易失、断电恢复；支持 ReBAR/大 BAR1 布置与扩窗，并提供开核能力表与兼容性矩阵。

- **技术生态**：Rust / UEFI 预驱动 / DXE 引导 / NVIDIA GPU 解锁 / ReBAR / 大 BAR1 / Windows / Linux / Hackintosh / GPL-2.0
- **上手参考**：README 未给出具体安装命令；可按其文档将 U 盘工具文件放置后从 U 盘启动，并参考 FAQ 了解回锁、睡眠、Secure Boot 与安全约束。
- **适合人群**：适合关注 NVIDIA 显卡解锁、AI 算力提升与 EFI 启动的开发者/爱好者；建议重点看兼容性矩阵、开核能力表与安全/回锁说明，并按具体卡型验证。
- **客观备注**：仅回收健康 [OFF] 单元，强开可能导致驱动崩溃或非法地址错误；部分拓扑改动不兼容 S3，增益受功耗墙与精度路径限制。

---

## 每日趋势 #11 · [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) · `新上榜`

⭐ 28,045 · 今日 +213 · Python · Apache-2.0

**定位：** MiniCPM-o 5.5 是 OpenBMB 开源的 35B-A3B MoE 全双工多模态模型，能边看边听边说、边思考边调用工具，面向实时交互与自主代理场景。

它把实时视频、音频、语音、推理和工具调用统一到一条时间线上，用 OmniAgent-Flow 通过时分复用交错处理，用户插话或意图变化时可即时响应；同时可把电脑操作和长任务交给后台模型或 Agent 处理。模型可通过 Transformers、llama.cpp-omni、SGLang-Omni、vLLM/vLLM-Omni 等运行，并在 M4 iPad 上做本地推理，配合 LES 2.0、量化与内存优化降低占用和延迟。

**核心能力与机制：**
- OmniAgent-Flow 用时分复用把实时视频、音频、语音、推理和工具调用放到同一时间线，工具运行时仍可观看和对话，并适应用户插话或意图变化。
- README 称其在 Omni-StreamingEval 得 76.6、FDB v1.5 得 86.4、FDB v3 得 60.0，并称超越多个实时/全双工模型，定位为子 100B 全双工多模态模型 SOTA。
- DuFlex 支持通过轻量 harness 调整多模态上下文、提示和工具，灵活配置监控内容、说话或静默时机，以及输出语音或结构化 UI。
- 可通过 CPM-o Desktop 和 AgentBus 把实时前端与后台模型、Codex/Claude Code 等外部 agent 协作，共享内存下派发、更新或取消任务。

- **技术生态**：Python / PyTorch/Transformers / MoE 35B-A3B / vLLM / vLLM-Omni / SGLang-Omni / llama.cpp-omni
- **上手参考**：README 未给出可直接复制的安装命令；可从 Hugging Face/ModelScope 获取 BF16 或 GGUF/AWQ/GPTQ 权重，再按 Transformers、llama.cpp-omni、SGLang-Omni、vLLM/vLLM-Omni 等文档运行；本地演示用 SKILL，桌面/电脑操作用 CPM-o Desktop 或 Desktop App。
- **适合人群**：适合关注实时全双工多模态交互、语音/视频/工具调用和本地/服务器部署的开发者。建议重点看 OmniAgent-Flow 与 DuFlex 文档、CPM-o Desktop/AgentBus 的协作架构，以及 README 给出的基准与硬件/推理后端适配。
- **客观备注**：README 称其自身尚不支持端到端电脑操作，CUA 需搭配 CPM-o Desktop 中的后台模型或 agent；依赖外部服务/硬件与推理后端，基准数字来自 README，实际表现需自行验证。

---

## 每周趋势 #1 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 24,972 · 本周 +8,402 · Python · MIT

**定位：** 用 AI 聚合 RSS、Hacker News、Reddit、Telegram、X、GitHub 等多源新闻，按个人偏好打分、去重并生成中英双语每日简报。

Horizon 是一个个人 AI 新闻雷达：从多个信息源抓取内容，按“处理配置文件”用 0–10 分制评分、阈值过滤、跨来源去重和配额平衡，再用 Markdown 提示词生成摘要、背景、影响或讨论要点，最终输出中英双语简报。它可通过 CLI 运行整条流程，也可通过 MCP 供 AI 助手按阶段调用；结果可发布到 GitHub Pages，或推送到邮件、微信和 Webhook。内置技术新闻、工程博客、财经、AI 创作者、飞行模拟和科学研究等配置文件，用户可复制文件夹用 Markdown 自定义，无需改 Python。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等多源聚合，并可抓取部分评论或正文。
- 可为不同内容类型定义 0–10 评分标准、单项分数阈值、跨来源重复合并及类别或配置文件配额。
- 摘要、背景、解决方案和要点可通过普通 Markdown 提示词与 JSON 块定义定制，并结合历史简报检索、网页背景和社区讨论。
- 可生成中英双语 Markdown 简报，发布到 GitHub Pages，或发送到邮件、微信和 Webhook。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可参考仓库配置文档与 MCP 集成文档，按 config.json 配置来源和处理配置文件后运行 CLI，或通过 MCP 客户端调用单个阶段。
- **适合人群**：适合希望把分散信息源整合进个人每日简报的开发者、研究者和重视信息筛选的用户。建议重点看配置指南、处理配置文件文档、MCP 集成说明，以及多源抓取、评分去重与配额限制的实际效果。
- **客观备注**：依赖多个外部数据源与 LLM 服务，可能涉及 API 成本、调用限额及各源访问限制；具体功能与平台支持以 README 及配置文档为准。

---

## 每周趋势 #3 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 17,304 · 本周 +7,424 · Python · MIT

**定位：** rae 能把无 API 网站逆向成类型化 API 客户端，适合想自动调用网页后端、减少手工抓包与封装的开发者。

rae 面向没有官方 API 的网站：你描述想要什么，工具读取页面背后的网络请求，生成你指定语言的类型化 API 客户端，并验证能否正常工作。它可在本地运行，并接入 Claude Code、Codex、Cursor、OpenCode、Copilot 等已有代理，形成“浏览/代理操作—抓取请求—生成客户端—检查”的流程。默认会隐藏模型可见的凭据，并提供 purge 清理保存的录制与对话，适合需要复用网页交互逻辑的场景。

**核心能力与机制：**
- 读取网站页面背后的网络请求，生成目标语言的类型化 API 客户端。
- 可由代理或用户浏览网站，再让工具分析并复现其请求。
- 支持 Claude Code、Codex、Cursor、OpenCode、Copilot 等已有代理。
- 默认隐藏模型可见的凭据，并提供 purge 清理录制与对话。

- **技术生态**：Python / Claude Code / Codex / Cursor / OpenCode / Copilot
- **上手参考**：可用 uv tool install reverse-api-engineer 安装，然后运行 reverse-api-engineer 开始使用；具体前置依赖与详细步骤以 README/文档为准。
- **适合人群**：适合经常需要调用无官方 API 网站、或在 Claude Code/Codex/Cursor 等代理中自动生成客户端的开发者；建议重点看请求抓取与客户端生成流程、凭据隐藏与 purge 机制，以及不同代理集成的实际验证方式。
- **客观备注**：依赖第三方网站与代理环境，目标站点变更或反爬/鉴权可能导致生成客户端失效；需注意凭据与录制数据处理。

---

## 每周趋势 #5 · [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) · `连续上榜`

⭐ 131,774 · 本周 +8,475 · Python · MIT

**定位：** 一款免费开源的 CLI 工具，让 AI Agent 能搜索并读取 Twitter、Reddit、YouTube、GitHub、B站、小红书等平台内容，零 API 费用。

Agent Reach 面向需要访问登录后内容、视频字幕和中文社区信息的 AI Agent，解决通用网页搜索只能拿到碎片的痛点。它提供本地 CLI 与 MCP 接入，支持 Claude Code、Codex、Cursor、OpenClaw 等 Agent；开源版覆盖 14 个渠道，默认渠道无需登录，部分平台需登录或 API Key，字幕与语音转文字等功能依赖相应服务。另有官方云端版，免安装并支持更多数据源，但按量计费。

**核心能力与机制：**
- 用自然语言让 Agent 搜索并读取小红书、B站、YouTube、Reddit、GitHub 等平台的正文、评论、帖子和仓库讨论，而不只是标题。
- 开源版提供 14 个渠道：默认渠道装好即可用，小红书、Reddit、Twitter 等需登录；YouTube 转文字需 Groq 或 OpenAI Key。
- 支持本地 CLI 安装，也可接入远程 MCP 的云端版；云端版覆盖 60+ 数据源，按调用成功计费，空结果、报错和 24 小时缓存复用免费。
- 安装可通过一句话交给 Agent 执行，指向 docs/install.md；也支持网页/手机端用 ChatGPT、Claude 等客户端通过远程 MCP 或 HTTP API Key 使用。

- **技术生态**：Python / CLI / MCP / Claude Code / Cursor / MIT 开源
- **上手参考**：可把“帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md”发给 Agent 完成安装和升级；也可按 README 免费本地安装步骤操作，或配置官方云端版远程 MCP 地址 https://agent-reach.ai/mcp/ 并授权。
- **适合人群**：适合希望让编程 Agent 读取社交、视频、GitHub 和中文垂直站内容的开发者；建议重点看 docs/install.md、14 个渠道的登录/API Key 要求，以及开源版与云端版的功能与计费差异。
- **客观备注**：开源版依赖本地登录态或第三方 API Key，实验平台可能因反爬随时失效；云端版按量计费，需自行评估调用成本与隐私合规。

---

## 每周趋势 #6 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 33,180 · 本周 +9,499 · Python · Apache-2.0

**定位：** 面向红队的自主渗透测试 AI Agent，能按真实攻击链执行侦察、漏洞利用、权限提升与横向移动，区别于只跑扫描的工具。

Decepticon 是一个自主红队代理，主张以真实攻击者思路串联完整攻击链，而非单纯扫描与出报告。它基于 Docker Compose 部署，提供 CLI 桌面式交互，并可通过 MCP 接入 Claude Code、Codex 等编码代理，也提供 PyPI SDK 供二次开发。README 称其在 XBOW 验证集上解决 102/104 题，但给出的是带漏洞标签提示、无源码访问的评测条件。

**核心能力与机制：**
- 以自主 Agent 执行侦察、漏洞利用、权限提升、横向移动和 C2 等多阶段攻击链，而非单次扫描。
- 可作为 MCP 服务器接入 Claude Code 或 Codex，并用 skill 安装操作指南，融入既有编码代理工作流。
- 提供 PyPI SDK，可组合 Agent 构建产品或自定义编排；可选 Neo4j 扩展支持知识图谱攻击链工具。
- 在 Bitter Security 发布的 XBOW 评测中解决 102/104 题（98.08%），覆盖 23 类 Web 攻击，且仅获漏洞标签提示。

- **技术生态**：Python / Docker / Docker Compose v2 / MCP / Claude Code / Codex / PyPI SDK / Neo4j
- **上手参考**：先确保 Docker 及 Compose v2 运行；macOS、Linux 或 WSL2 可执行 curl -fsSL https://decepticon.red/install | bash，然后 decepticon onboard 配置模型与 API key，最后 decepticon 启动。Windows PowerShell 使用 install.ps1 并执行 onboard。
- **适合人群**：适合红队、安全研究和需要自动化攻击链验证的团队；建议重点看架构与沙箱设计、MCP/SDK 集成，以及 XBOW 评测的具体条件与 traces，避免只看通过率。
- **客观备注**：仅应在系统所有者明确书面授权下使用；依赖 Docker、模型 API 及外部服务，评测含提示且未访问源码，实际效果需自行验证。

---

## 每周趋势 #7 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 177,359 · 本周 +8,164 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，按平台与框架生成专业设计系统，帮开发者快速产出符合审美的界面方案。

这是一个可接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等 AI 编程工具的设计技能，主要解决开发者缺少设计判断、界面风格与配色字体随意的问题。它可根据项目需求分析目标、风格、配色、字体与交互效果，输出一整套设计系统建议；v2.0 强调 Design System Generator，结合示例给出模式、风格、颜色、排版与需避免的反模式。README 还展示多语言与多个平台框架支持，具体集成方式以仓库文档为准。

**核心能力与机制：**
- Design System Generator 可分析项目需求，生成目标、模式、风格、配色、字体与关键效果等完整设计建议。
- 输出包含具体色值、字体组合、适用场景与性能、无障碍风险等提示，便于开发者直接参考。
- 提供 Anti-patterns 建议，帮助避免亮色霓虹、强动画、暗模式或 AI 紫粉等可能不合适的设计。
- 面向多个平台与框架，并可接入多种 AI 编码工具，适合不同开发流程使用。

- **技术生态**：Python / AI Skill / Claude Code / Cursor AI / Codex / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可先查看仓库文档，按所用 AI 工具（如 Claude Code、Cursor、Codex、Copilot、Antigravity）的技能或插件集成方式加载该项目。
- **适合人群**：适合正在用 AI 编码助手搭建界面、希望获得设计系统参考的开发与设计团队；建议重点看 v2.0 设计系统生成示例、平台/框架支持说明，以及各 AI 工具的集成文档。
- **客观备注**：设计建议可能依赖项目上下文与 AI 工具集成，具体效果与兼容性需自行验证；README 示例含性能与无障碍风险提示，正式使用前需复核。

---

## 每周趋势 #8 · [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) · `连续上榜`

⭐ 13,722 · 本周 +2,643 · TypeScript · MIT

**定位：** 中文 AI 角色参考与合成工作台，整合 1,000 张原创角色卡、姿势/服装/人像库与 ComfyUI 插件，面向创作者和 AI 绘画用户。

该项目是原日文三站图库（姿势、服装、人像）的中文版整合与升级，提供 7,162 条参考数据和 14,022 张本地高清图，另有 1,760 张来源站点参考图。核心包括四大图库、双模式 AI 角色合成 Web 工作台（React 19 + TypeScript + Tailwind CSS 4 + shadcn/ui + TanStack Router）、原生 ComfyUI 自定义节点插件，以及零安装的 Cloudflare Workers Remote MCP 服务。工作台支持自由组合与角色卡模式，接入 Gemini、GPT Image、Qwen、Doubao 和本地 ComfyUI 生成，记录存 IndexedDB；ComfyUI 插件提供姿势、服装、人像和三合一角色配方四个节点，含 6,162 条中文可视化选图器。

**核心能力与机制：**
- 1,000 张原创 3:2 角色设定卡，采用正/侧/背三视图加隐形人台服装拆解、材质特写与 5 色色卡版式，覆盖 13 个 4 字分类。
- 姿势库含 288 组姿势、5 种视角和 2,878 张素体白模加 2,878 张深度图，可一键切换预览与下载，并接入 ControlNet Depth。
- ComfyUI 插件提供姿势、服装、人像和三合一角色配方四个自定义节点，内置 6,162 条中文可视化弹窗选图器。
- Remote MCP 服务基于 Cloudflare Workers 暴露 Streamable HTTP 接口，外部 AI Agent 无需克隆 6.8 GB 图库或 API Key，填一行 URL 即可检索 7,162+ 参考资产并组装生图 Prompt。

- **技术生态**：TypeScript / React 19 / Tailwind CSS 4 / shadcn/ui / TanStack Router / Cloudflare Workers
- **上手参考**：克隆仓库后，可将 custom_nodes 目录放入 ComfyUI/custom_nodes/ 使用插件；Web 版可访问在线演示或自行部署；Remote MCP 端点为 https://ai-pose-gallery.anhao.app/mcp，外部 Agent 填该 URL 即可接入。具体安装与部署命令请以 README 为准。
- **适合人群**：适合中文用户、AI 角色设计、ComfyUI 创作和需要批量参考素材的 Agent 开发者。建议重点看四大图库的分类与版权/来源说明、双模式工作台的提示词组装逻辑，以及 ComfyUI 节点与 Remote MCP 的接入文档。
- **客观备注**：图库含部分 18+ 成人向素体与内衣/性感穿搭，默认安全模式隐藏且未成年人严禁访问；仅限个人学习、研究与合法艺术创作，禁止违法或侵权使用，图片版权归原作者。

---

## 每周趋势 #9 · [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · `连续上榜`

⭐ 9,788 · 本周 +2,947 · Python · MIT

**定位：** 面向 LinkedIn 内容创作者的 12 套 Claude Code/Codex 技能，终端生成贴合个人语气的帖子与评论，并在发布前等待人工确认。

这是一套面向 LinkedIn 营销内容的 Claude/Codex 技能包，包含 12 个技能，用于撰写帖子、评论与回复，分析信息流并制定发布节奏。其核心思路是让 AI 按用户既有语气起草内容，识别并去除 AI 常见痕迹，再由用户审批后才发布，避免自动发布带来的风险。使用形态是终端/插件式：可通过 Claude Code、Codex CLI、Claude Desktop、OpenClaw、Hermes Agent 或通用 skills CLI 加载，主要依赖 Claude 付费计划与代码执行能力。

**核心能力与机制：**
- 12 个技能覆盖写帖子、写评论与回复、分析信息流和构建发布节奏，面向不想写代码的 LinkedIn 用户。
- 以用户语气起草内容，并主动清理 AI 常见表达，降低机械感。
- 设计为先草稿、后审批，发布前需用户确认，减少误发风险。
- 同一团队提供 X、Instagram、YouTube、TikTok、Threads、Facebook 等对应技能包，复用同一语音与审批流程。

- **技术生态**：Python / Claude Code / Codex CLI / Claude Desktop/Plugins / OpenClaw / Hermes Agent
- **上手参考**：Claude Code 可执行 /plugin marketplace add sergebulaev/linkedin-skills 后 /plugin install linkedin-skills@linkedin-skills；也可 git clone 后作为工作目录使用。Claude Desktop、OpenClaw、Hermes Agent 按 README 的插件/技能目录方式加载。
- **适合人群**：适合经常在 LinkedIn 发布内容、希望借助 AI 起草但又保留人工把关的用户。建议重点看 12 个技能的 SKILL.md 说明、内容去 AI 化规则与发布审批流程，并对比不同平台技能包的语音一致性。
- **客观备注**：依赖 Claude 付费计划及代码执行；OpenClaw 等集成需按提示配置技能与 API 客户端，Windows 符号链接克隆可能加载失败。

---

## 每周趋势 #11 · [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) · `连续上榜`

⭐ 4,835 · 本周 +1,532 · C · MIT

**定位：** 把 Amazon Echo Dot/Echo 2 等旧设备改造成本地 Home Assistant 语音卫星，保留 Amazon 麦克处理与唤醒词，替换 Alexa 并接入 Music Assistant 音乐。

它不替换 Echo 的硬件和音频处理，而是把 Amazon 的麦克风处理与唤醒引擎留在设备上，换掉 Alexa 服务，运行一个名为 hassmic 的小型 C 语言守护进程。Home Assistant 通过 ESPHome 协议发现它（也可使用 Wyoming），无需 YAML 或插件即可接入；支持多房间音乐、Bluetooth 扬声器与代理，且不依赖云。项目提供多款 Echo 型号的固件/安装入口，部分设备需解锁 bootloader 并写入系统分区，安装风险较高。

**核心能力与机制：**
- 保留 Amazon 麦克风处理与唤醒词，仍能跨房间听清并配合本机音乐；仅移除 Alexa 连接。
- hassmic 是小型 C 守护进程，Home Assistant 以 ESPHome 设备发现它，无需 YAML 或 add-on。
- 支持 Music Assistant 多房间音乐、Bluetooth 扬声器与代理，并强调不使用云。
- 已支持 Echo Dot 2/3/4、Echo 2、Echo Input 及多款 Echo Show，另有部分型号处于进行中。

- **技术生态**：C / ESPHome API / Home Assistant / Music Assistant / Sendspin / Wyoming
- **上手参考**：README 节选未给出完整安装命令；需按具体设备页面（如 devices/donut/README.md）及 scripts/setup.sh 执行解锁/刷写流程，并准备 Home Assistant 环境。
- **适合人群**：适合想用旧 Echo 构建本地语音助手、希望保留原生麦克风体验并接入 Home Assistant/Music Assistant 的用户。建议重点看各设备型号的支持状态、安装/解锁步骤，以及 ESPHome 与 Wyoming 接入文档。
- **客观备注**：项目由 AI 生成且未经审计，安装会解锁 bootloader 并写入系统分区，可能导致设备变砖；还需注意防火墙与更新带来的网络暴露风险。

---

## 每周趋势 #12 · [google/or-tools](https://github.com/google/or-tools) · `连续上榜`

⭐ 17,042 · 本周 +2,299 · C++ · Apache-2.0

**定位：** Google 开源的组合优化求解器套件，提供 CP-SAT、线性规划、路由与图算法，面向运筹与优化问题的开发者。

OR-Tools 是 Google 开发的组合优化软件套件，用于求解排班、路径、装箱、背包等优化问题。它包含 CP 与 CP-SAT 约束求解器、Glop 与 PDLP 线性规划求解器，以及 MPSolver/MathOpt 等求解器封装，并提供装箱、集合覆盖、背包、TSP/VRP 和图算法。核心用 C++ 编写，同时提供 Python、C#、Java 包装，通常以库或命令行/示例方式调用，适合把优化模型嵌入应用。

**核心能力与机制：**
- 提供 CP 与 CP-SAT 两套约束编程求解器，可处理约束与优化问题。
- 包含 Glop 和 PDLP 两个线性规划求解器，分别基于单纯形和一阶方法。
- 提供 MPSolver 与 MathOpt 对商业及其他开源求解器的封装。
- 内置装箱、集合覆盖、背包、TSP/VRP 及最短路径、最大流等图算法。

- **技术生态**：C++ / Python / C# / Java / CMake / Bazel
- **上手参考**：README 未给出可直接运行的安装命令；它说明可通过 CMake 或 Bazel 从源码构建，并建议访问 developers.google.com/optimization/introduction/installing 查看安装与教程。
- **适合人群**：适合运筹优化、调度路由、资源分配和算法建模的开发者。建议重点看开发者教程、线性/约束求解器示例，以及 Python 包装的快速上手案例。
- **客观备注**：部分求解能力依赖商业或其他开源求解器封装；源码构建需 CMake/Bazel 及对应编译环境，具体成本与平台支持需按文档确认。

---

## 每周趋势 #13 · [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · `连续上榜`

⭐ 87,350 · 本周 +13,294 · Dart · AGPL-3.0

**定位：** 一款把 DeepSeek Harness 与 Claude Code、Codex 等编码 Agent 装进手机的跨平台客户端，可本地运行或通过 SSH 遥控电脑。

dsh-Go 是一个社区客户端，面向 Android、iOS、HarmonyOS、Windows、macOS 与 Linux，提供统一 UI 接入 DeepSeek Harness 及多种 coding agent。手机可内置 DSH 运行环境，也能通过 SSH 或远程网关连接电脑；Agent Hive 把多台设备上的 Agent 放到同一地图，支持共享任务拆分或独立思考，并有命令队列与按座位权限。另有 Live2D 陪伴房、插件市场、MCP 管理、语音输入与通话等功能。

**核心能力与机制：**
- 同一 UI 中可与 DeepSeek Harness 本地对话，也切换到 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Qwen Code、Goose、Pi及自定义 ACP Agent。
- Agent Hive 将手机、Windows、Mac 与 Linux 服务器上的 Agent 映射到同一蜂窝地图，支持共享任务板拆分工作或独立思考，并统一排队等待用户命令。
- 可在手机本地运行 DSH 0.3.0-rc.2（Android 为 Ubuntu，iOS/HarmonyOS 含可选 Linux），桌面端捆绑 Node 22 与加密 LAN 网关，也可切换至 SSH 或 DSHarness Remote。
- 内置插件市场与 Feishu、WeCom、DingTalk、Notion、Linear 连接器，并支持 MCP 服务器管理及从 Codex、Claude Code 导入配置。

- **技术生态**：Dart / Flutter / Dart / Android / iOS / HarmonyOS / Windows / macOS / Linux / DeepSeek Harness / MCP / SSH
- **上手参考**：从 GitHub Releases 或 go.chimneys.ai 下载对应平台安装包：Android 8.0+ arm64 APK，iOS 15+ 自签 IPA，HarmonyOS 7.0+ HAP，Windows x64 解压运行，macOS 13+ dmg，Linux x64 AppImage；首次配置 API Key 或 SSH 连接即可使用。
- **适合人群**：适合想在手机上使用编码 Agent、管理多设备 Agent 或通过手机操控电脑的开发者。建议重点看 Agent Hive 的多 Agent协作模式、本地/SSH 运行架构，以及各平台安装与签名限制。
- **客观备注**：iOS、HarmonyOS 版本需自签或侧载，macOS 未公证可能需手动打开；部分功能依赖 API Key、SSH 或远程机器，且高耗时任务可能产生调用成本。

---

## 7天新星 #1 · [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) · `连续上榜`

⭐ 8,492 · 7天新星 · C · MIT

**定位：** 用代码写电影的工具，面向开发者与创作者，把3D建模、路径追踪、模拟、2D合成、剪辑和音频整合到一个代码库。

Bloodshot 是一个用 Blood 语言编写的“代码优先”电影工作室，替代传统多软件点击流程。它把3D建模与纹理、路径追踪与着色、物理与特效模拟、2D动画与合成、时间线编辑与导出、声音合成与混音整合在同一代码库中；每帧独立渲染且输出确定，可预览、校验或跨机器拆分渲染。提供 CLI 及 project 命令，支持参数调整、像素检查、API 检索与渲染质量测量，适合脚本化批量制作与快速迭代。

**核心能力与机制：**
- 用代码构建3D网格，支持拉丝、扫掠、移植、样条、细分、并行稀疏SDF雕刻与布尔运算，最高可达1024³，并可烘焙16位程序化PBR纹理与HDR环境。
- 支持硬件加速MetalRT（Apple Silicon）及Linux CPU/WGSL路径追踪，含OpenPBR材质、散射、亚表面散射、湿度、毛发、物理相机、AgX/OCIO调色与可选OIDN降噪。
- 提供流体、火焰/烟、布料、软/刚体、破碎、毛发、程序化植被、粒子、电弧、角色绑定与口型同步等模拟与特效，以及2D动画、遮罩、跟踪、GPU着色器与EXR合成。
- 多轨时间线与project CLI支持剪辑、速度渐变、LUT及H.264/HEVC/ProRes/EXR导出；音频可合成foley与音乐、触发样本包、对话时淡化并达到BS.1770-4响度目标。

- **技术生态**：Blood / C / CLI / MetalRT / WGSL / FFmpeg
- **上手参考**：macOS arm64或Linux x86_64可运行安装脚本：curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh；也可用Homebrew或AUR安装。开发或Windows x64可从源码构建：./scripts/bloodshot setup && ./scripts/bloodshot build celadon，再用target/celadon渲染单帧。
- **适合人群**：适合希望用代码自动化制作3D/2D视频、音频与渲染流程的开发者和创作者。进仓库可重点看docs/films.md、first-film.md，以及示例celadon与copper_relay的渲染与参数调整流程。
- **客观备注**：版本0.1.0，早期且会频繁变更，1.0前不保证向后兼容；仅面向Blood 0.0.29，安装与构建支持平台有限，Windows仍为实验性。

---

## 7天新星 #2 · [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · `连续上榜`

⭐ 5,920 · 7天新星 · JavaScript · MIT

**定位：** 一个用 Blood 从零编写的 26 MB 无头浏览器，单文件提供 HTML、Markdown、截图、Playwright/Puppeteer/Selenium 兼容与 MCP 能力，面向爬取与自动化。

它不内嵌 Chromium，而是从零用 Blood 实现一个无头浏览器，把页面渲染、脚本执行、数据提取等能力放进一个约 26 MB 的文件中。日常使用是 CLI 工具：可抓取 JS 执行后的 HTML、转成干净 Markdown、列出链接、按 JSON 规范提取数据、执行页面脚本、截图或生成 PDF，也可启动 serve 供脚本使用。内置 MCP 服务器，让 Claude Code、Codex、Cursor 等 AI 代理能浏览页面；同时保留对 Playwright、Puppeteer、Selenium 脚本的兼容思路，适合希望轻量、低内存爬取和自动化的场景。

**核心能力与机制：**
- 用 Blood 从零编写无头浏览器，单文件约 26 MB，不依赖 Chromium 内核。
- 可输出执行 JavaScript 后的 HTML、文本、链接或 JSON，并支持 extract 按规范抽取数据。
- 内置 MCP 服务器，支持 Claude Code、Codex、Cursor 等 AI 代理浏览。
- README 称 933 页爬取仅需 29 MB 内存，较无头 Chromium 约 1 GB 少 34 倍；并给出多项启动、截图、Puppeteer 脚本等基准。

- **技术生态**：Blood / JavaScript / MCP / Playwright / Puppeteer / Selenium
- **上手参考**：Node 环境无需安装：运行 npx -y @context-dot-dev/blood-browser@latest html example.com。Linux/macOS 可用 curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh 安装；Windows 可下载并运行 install.ps1 -AddToPath。
- **适合人群**：适合需要轻量爬取、浏览器自动化或给 AI 代理浏览能力的开发者。建议重点看基准测试与自测脚本、CLI 命令文档，以及 MCP/serve 集成方式；注意 README 说明基准在重型站点上优势会缩小，Chrome 可能部分胜出。
- **客观备注**：依赖 Blood 运行时与特定平台指令集：Linux x64 需 AVX2，Arm64 需 Armv8.2 dot-product，glibc 2.28+；部分 Arm64 设备不支持发布版。基准代表性有限，重型站点差距会缩小。

---

## 7天新星 #3 · [zhinea/tinydroid](https://github.com/zhinea/tinydroid) · `连续上榜`

⭐ 4,378 · 7天新星 · Rust · Other

**定位：** 一个仅需约50MB内存的Android兼容层，能直接运行Android 11应用，无需虚拟机，面向开发者与普通用户试用APK。

Tinydroid不是传统模拟器，而是类似Wine的Android应用兼容层：不启动手机内核或虚拟机，仅保留应用看到的系统服务、窗口、图形与音视频等必要部分，用Rust和Java重写，并在一个进程中运行AOSP 11框架与应用；ARM64库在运行时翻译为x86-64，系统调用由Tinydroid响应。典型Markor应用在Android Studio模拟器占用约2962MB内存、Tinydroid约6MB，磁盘约3.2GB对120MB，且无需虚拟化即可运行。它提供桌面窗口、Linux Web服务模式，以及adb连接安装调试；也可编译为WebAssembly运行，但速度更慢且无JIT。

**核心能力与机制：**
- 以约50MB内存目标运行Android 11应用，README对比显示Markor使用约6MB内存、120MB磁盘，而Android Studio模拟器约2962MB和3.2GB。
- 一个进程内运行AOSP 11框架与应用，框架DEX代码使用带JIT的虚拟机；ARM64库运行时翻译为x86-64，无客户端内核，系统调用由Tinydroid处理。
- 系统服务、窗口、文本、OpenGL ES和视频解码器用Rust/Java重写，仅在应用使用时占用内存；未触及内存可被打包并按需解包。
- 支持拖放APK、adb连接安装与logcat，以及am instrument、run-as、forward/reverse；开发者应用可访问10.0.2.2，但JDWP调试器目前缺失。

- **技术生态**：Rust / Java / Android 11 / AOSP / ARM64 到 x86-64 运行时翻译 / JIT / WebAssembly
- **上手参考**：Windows 64位从Releases下载ZIP，解压后运行tinydroid-v.exe并拖入APK；Linux x86-64解压tar.xz后运行./tinydroid --serve 8080 --net并打开http://localhost:8080，或运行./tinydroid拖入APK；也可构建WebAssembly版本。
- **适合人群**：适合想低成本试跑或开发Android 11应用的个人开发者，以及关注轻量兼容层的技术爱好者；进仓库可重点看architecture.md、usage.md中的测量与adb说明，并核对whatworks与限制，尤其注意仅支持调试应用操作、无Google服务/根且一台机器一个实例。
- **客观备注**：实验性项目，部分应用可能无法运行；需付费许可的公司使用、无JDWP调试、无Google服务与根，且一台机器只能运行一个实例。

---

## 7天新星 #4 · [everettjf/PocketNT](https://github.com/everettjf/PocketNT) · `连续上榜`

⭐ 4,319 · 7天新星 · C++ · GPL-3.0

**定位：** 一款在 Android 上无虚拟机运行 Windows 程序的用户态 NT 内核，ARM64 原生执行，x64 与 32 位 x86 借用 Windows 翻译器。

PocketNT 是一个用户模式 NT 内核：把未修改的 Windows 程序和微软自家 DLL 加载进普通进程，ARM64 代码直接在手机 CPU 上运行，并由它拦截并响应程序发出的系统调用。全程无虚拟机（Mac 上 Linux 版需一个小虚拟机）。Android 版为 APK，Linux 与 macOS 版仍为 beta，可在桌面窗口中使用，含声音、GPU、剪贴板与终端控制台程序。

**核心能力与机制：**
- 无虚拟机：ARM64 程序直接在手机 CPU 执行，x64 与 32 位 x86 程序由 Windows 11 for Arm 的 Prism 翻译器运行
- Android 版可在手机上独立完成 Windows 安装与设置，支持 19 种语言，程序以 Android 窗口显示，手机文件可作为驱动
- 0.5.7 起修复全屏老游戏、256 色游戏、无复制帧显示与更早声音，并支持 Blender 3.6、Sublime Text、OpenSSH 等
- 0.5.2 加入 Direct3D 9（多用于 2010 年前游戏）并运行于手机 GPU，同时加速 Direct3D 11 与 OpenGL，并采用屏幕帧率

- **技术生态**：C++ / Android (ARM64) / Linux / macOS / Vulkan / Direct3D
- **上手参考**：从 GitHub Releases 下载 Android APK 安装，在应用内下载 Windows 并设置后运行程序；Linux 与 macOS 为 beta，见 docs/linux.md 与 docs/macos.md。
- **适合人群**：适合想在手机上运行 Windows 程序、或关注无虚拟机 Windows 兼容层的开发者；建议重点看 docs/programs.md、CHANGELOG.md 以及 Linux/macOS 文档，并对照已知可运行程序清单测试。
- **客观备注**：项目仍年轻，许多程序可能无法启动；仅在两款 Pixel 手机上测试，其他设备与语言/配置兼容性需自行验证。

---

## 7天新星 #5 · [DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels) · `新上榜`

⭐ 3,858 · 7天新星 · Python · MIT

**定位：** 面向像素游戏开发者的 AI Agent 技能与 Python 工具包，能生成 2D 像素精灵，并在 Godot 中为场景添加实时 3D 光照、天气与时间变化。

Wet Pixels 把像素画布与游戏引擎中的智能对象连接起来：同一组像素可导出为精灵表和帧数据，供 Godot 或其他引擎使用。Agent 通过 Claude Code 的 /pixel 或 Codex 的 $pixel 指令调用本地 Python 工具，完成绘制、动画、精灵导出和素材整理；无需 Godot 也能导出。Godot 场景中可对 2D 像素应用实时 3D 光照、天气和时间了，阴影与高光随场景变化。

**核心能力与机制：**
- Agent 技能可按 /pixel 或 $pixel 请求生成、检查和导出像素素材，LLM 使用的也是可从 Python 或命令行调用的本地工具。
- 支持从 ZIP 或 Aseprite 导出导入素材，按网格和帧时长规划运行循环，并生成布局图；匹配 Aseprite 文件或 JSON 时可读取作者原始时序。
- 像素与原始图层保持关联，动画或分支摆动时可追踪像素来源，定位使用该像素的姿势并限定修正范围，减少逐个重绘。
- 在 Godot 中可为 2D 像素场景添加实时 3D 光照、天气和一天中的时间，阴影和高光可随场景变化。

- **技术生态**：Python / Pillow / Godot / Aseprite / Claude Code / Codex
- **上手参考**：需 Python 和 Pillow：在源码目录创建虚拟环境并激活，执行 python -m pip install . 再运行 pixel doctor；随后可用 pixel import、pixel proof 和 pixel export 处理素材。Windows 与 ZIP 安装方式见文档。
- **适合人群**：适合做像素游戏、使用 Godot 或希望用 Agent 辅助像素资产与动画的开发者。建议重点看 Agent 技能安装与健康检查、Python/CLI 导出文档，以及 Godot 场景中的光照与时间设置，并对比自有素材的导出效果。
- **客观备注**：当前为 0.2.0 alpha.1，可能存在不稳定或接口变化；依赖 AI Agent、Python 环境及 Godot 等工具，部分能力需按文档配置。

---

## 7天新星 #6 · [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony) · `新上榜`

⭐ 3,269 · 7天新星 · Kotlin · AGPL-3.0

**定位：** 在无 root、无虚拟机的情况下，让 Android 手机直接运行华为 HarmonyOS 7，程序使用手机 CPU 并由 Droidmony 运行时接管内核。

Droidmony 是一个 Android 应用，能在 arm64 手机上启动华为 HarmonyOS 系统，每个 HarmonyOS 进程都是普通 Linux 进程；Android 内核缺失的能力和应用不能调用的系统调用，由 Droidmony 运行时补齐。图形经 Mesa Turnip（Adreno）或 PanVK（Mali）并加 HarmonyOS 层连接手机 GPU，显示、触控、声音、摄像头、传感器、振动、Wi-Fi 和 SIM 则由自有驱动连接到 Android。它可同时保留手机版与桌面版 HarmonyOS 容器，但同一时间只运行一个容器，属于实验性工作进度。

**核心能力与机制：**
- 可同时保留手机版与桌面版 HarmonyOS 容器，各自有独立应用与数据，但同一时间只运行一个容器。
- 界面、玻璃效果和 WebGL 由手机 GPU 绘制，支持 120 Hz 屏幕；Adreno 用 Mesa Turnip，Mali 用 PanVK。
- 可安装 .hap 应用，包括未签名应用，并由 Droidmony 在手机上签名；还可修改型号与序列号、打开 root shell、读取日志或启动华为恢复模式。

- **技术生态**：Kotlin / Android / HarmonyOS / Linux / Mesa Turnip / PanVK
- **上手参考**：从 GitHub Releases 下载 APK 并安装，或自行构建；打开 Droidmony 后在设置中提升电池和进程限制，再创建容器，应用会从华为服务器下载固件（Pura 80 Ultra 13.6 GB、Pura 70 Pro+ 7.1 GB、MateBook Pro 15.6 GB）。
- **适合人群**：适合想在 Android 手机上体验 HarmonyOS、关注无 root 系统级运行的开发者与爱好者；建议重点看 how-it-works、构建说明、Mali GPU 兼容列表，以及容器与 .hap 安装的实际表现。
- **客观备注**：仍在开发中，仅支持部分 CPU/GPU 与机型；无法通话、短信、蓝牙、NFC、指纹和 USB 设备，睡眠时闹钟不可用，系统更新未确认，且依赖华为服务器固件与较大下载。

---

## 7天新星 #7 · [constantterm/gln](https://github.com/constantterm/gln) · `新上榜`

⭐ 2,978 · 7天新星 · Lean · Apache-2.0

**定位：** Lean 4 形式化数学项目：把 Langlands 互反、Ramanujan、Selberg 等重大猜想与 GL_n 数域情形写入 Challenge.lean 供社区攻坚。

constantterm/gln 是一个 Lean 形式化数学仓库，核心是把 Langlands 互反、Ramanujan、Selberg 等 GL_n 数域相关深刻数学问题，以及 λ=1/4 Maass 形式代数性、广义黎曼猜想、 motives 的黎曼/自同构、Fontaine–Mazur 对阿贝尔簇等命题，集中放进 Challenge.lean 作为形式化挑战。README 还提到“cusp forms as covers”与 anabelian reciprocity 等趣味内容。项目更像数学研究与形式化练习的集合，而非普通软件工具；运行形态以 Lean 代码/定理挑战为主，具体构建与依赖需看仓库文档。

**核心能力与机制：**
- 在 Challenge.lean 中集中列出 Langlands 互反、Ramanujan、Selberg 等 GL_n 数域相关难题，供形式化攻坚。
- 覆盖 λ=1/4 Maass 形式的代数性、广义黎曼猜想、motives 的黎曼与自同构、Fontaine–Mazur 对阿贝尔簇等方向。
- 包含 Eclectic fun 内容，如 cusp forms as covers 与 anabelian reciprocity 的玩耍，偏数学探索。

- **技术生态**：Lean / Lean 4 / 形式化数学 / 定理证明 / 数论 / Langlands 纲领
- **适合人群**：适合关注 Lean 形式化数学、Langlands 与数论猜想的研究者与爱好者；建议重点看 Challenge.lean 的题目清单与仓库文档，了解哪些命题已形式化、哪些仍是挑战。
- **客观备注**：内容高度专业且多为开放难题，非通用工具；README 信息有限，构建、依赖与完成度需自行核实。

---

## 7天新星 #8 · [rysana-os/ftlc](https://github.com/rysana-os/ftlc) · `连续上榜`

⭐ 2,263 · 7天新星 · C++ · Other

**定位：** 一款面向 C23/C++23 的快速编译器，含自有运行时与库，零依赖并可直接生成机器码。

FTLC 是 Rysana 推出的 C/C++ 编译器，支持 C23 与 C++23，自带运行时和标准库。默认开启优化，并在所有可用核心上并行编译，直接输出机器码。安装后可生成静态可执行文件，支持 x86-64 Linux（支持最好）、arm64 Linux、macOS、Windows 以及 WebAssembly（WASI）。它还提供清晰诊断、自动修复、内置 lint 和 JSON 诊断输出，并支持插件在编译器内部以原生速度运行代码，可在优化前把查询、语法、schema 或脚本检查为 C++。

**核心能力与机制：**
- 支持 C23 和 C++23，拥有自有运行时与库，默认优化并直接生成机器码。
- 零依赖，提供静态可执行文件，覆盖 x86-64 Linux、arm64 Linux、macOS、Windows 和 WebAssembly WASI。
- 编译时在所有核心上并行，并提供带自动修复的清晰诊断、内置 lint 和 JSON 工具输出。
- 插件可在编译器内部以原生速度运行代码，把查询、语法、schema 或脚本检查为 C++，运行时成本为零。

- **技术生态**：C++ / C23 / C++23 / 编译器 / 静态链接 / WebAssembly WASI
- **上手参考**：curl -fsSL https://ftlc.sh | bash 安装；当前发布提供 x86-64 Linux（2013+）及实验性 arm64 Linux、Apple silicon macOS、x86-64 Windows 二进制，其他平台可从源码构建。
- **适合人群**：适合关注 C/C++ 编译器、构建工具链和插件扩展的开发者。建议重点看 docs/start-here.md、插件文档 docs/plugins.md，以及与 GCC/Clang 的兼容与诊断表现对比。
- **客观备注**：二进制平台支持仍有实验性或覆盖限制；部分数学例程来自 LLVM 和 Arm，采用 Apache 2.0 及 LLVM 例外，商标与修改命名需注意。

---

## 7天新星 #9 · [andrew-babo/gflow4ai](https://github.com/andrew-babo/gflow4ai) · `连续上榜`

⭐ 2,158 · 7天新星 · TypeScript · MIT

**定位：** 一款免费开源的 Windows 创作工作台，让 Claude、ChatGPT、Cursor 等 MCP/REST 代理用你自己的 Google Flow 账号生成图片和视频。

GFlow4AI 是一个 Windows 桌面应用（Electron/TypeScript），把你的 Google Flow 账号变成一个带提示词框、持久队列和本地库的创作工作台。你或代理提交请求后，任务进入重启后仍存活的队列，由免费配置自动接手，通过该配置真实 Chrome 登录的 Google Flow 账号生成，成品下载到本地磁盘。无需 GFlow4AI 账号或中间服务器，也无遥测；数据保存在本地 %APPDATA%\Flow Studio。支持图片、视频、首/尾帧视频、素材图像视频等，并可通过 MCP/REST 供代理调用。

**核心能力与机制：**
- 请求进入持久队列，重启后仍可继续，由免费配置自动接手并通过真实 Chrome 驱动 Google Flow 生成。
- 一个配置对应一个 Google 账号和独立 Chrome（可选代理），支持多账号并行使用各自配额。
- 内置本地图片/视频库，生成文件下载到磁盘；可选开启本地 API 服务器并用 MCP/REST 让代理提交任务。
- 支持文本生成图片/视频、首帧或尾帧视频、素材图像生成视频，并使用账号可用的 Flow 模型。

- **技术生态**：TypeScript / Electron / Windows 桌面应用 / Google Flow / MCP / REST API
- **上手参考**：Windows 10/11 x64 并安装 Google Chrome，从下载页安装（当前未签名，需 More info → Run anyway 并校验 SHA-256）；Profiles → Add profile 并登录 Google；在 Studio 输入提示词选择图片/视频及模型后发送；可选 Settings → API & agent 开启服务器并创建密钥，再用 MCP/REST 接入代理。
- **适合人群**：适合希望用自己 Google Flow 配额批量生成图片/视频、并让 AI 代理操作创作流程的开发者或创作者。进仓库可重点看安装与代理接入文档、队列/本地库数据结构，以及与 Google Flow 自动化相关的限制说明。
- **客观备注**：依赖 Google Flow、Veo、Gemini 及你自己的账号配额；自动化可能违反 Google 条款，账号可能被限制。应用当前未签名，安装需手动确认；为公开 beta，功能可能变化。

---
