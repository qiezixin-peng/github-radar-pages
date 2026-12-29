# GitHub 每日趋势总榜 · 2026-12-29

> 数据来源：GitHub 每日趋势 11 + 每周趋势 10 + 7天新星 9（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `连续上榜`

⭐ 10,735 · 今日 +1,492 · Python · MIT

**定位：** 一套面向 AI 编码代理的技能包，能把自然语言描述变成像素角色、动作、地图，甚至可在浏览器里玩的 2D 游戏。

Agent Sprite Forge 是一组可安装到 Claude Code、Codex、Grok、Antigravity 等代理中的技能（skills），让 AI 按你的描述生成二维游戏素材与关卡：从角色、攻击动作、八方向行走地图，到 HD-2D 战斗和侧视滚动游戏，最终产出可在浏览器播放的单个 HTML 文件。它不依赖单一 API 密钥，可借助已登录的 Codex、Grok 或 Antigravity CLI 绘制与生成；Claude Code 负责指挥与检查，需配合会绘图的代理。典型流程是描述需求，代理调用图像/视频模型设计关键帧，再用代码把帧组合成精灵表、动作与游戏页面。

**核心能力与机制：**
- 用一句话描述角色与动作，图像模型设计关键绘制及中间帧，无需视频剪辑或骨架。
- 单张角色图可扩展为 32 个面朝/姿态并拆分为多个部件，适合制作可动精灵。
- 支持八方向小角色地图、带风、水与灯光的生动地图，以及 HD-2D 战斗和侧视游戏。
- 成品以单个 HTML 文件提供，可在浏览器中游玩；README 给出多套 AI 组合的实际耗时与产出对照。

- **技术生态**：Python / NumPy / Pillow / SciPy / Claude Code / Codex / Grok / Antigravity CLI / HTML 浏览器游戏
- **上手参考**：在 Claude Code 中用插件命令添加并安装 agent-sprite-forge，再 pip 安装 numpy、Pillow、scipy；或克隆仓库、安装 requirements.txt，并用 tools/install_skills.py --apply 指定 codex、grok 或 agents 宿主。新会话中描述需求即可；视频片段需 ffmpeg 5.1+，HD-2D 战斗与侧视游戏需 Blender 4.2+。
- **适合人群**：适合想用 AI 快速制作像素精灵、动作原型和可玩小游戏的开发者与游戏爱好者。建议重点看 docs/which-ai.md 不同 AI 组合的能力与短板，以及 docs/tools.md 的依赖与限制；README 所示耗时来自单次运行，不构成排名。
- **客观备注**：依赖所选 AI 代理的绘图或视频能力及配额，部分功能需 ffmpeg 或 Blender；README 称浏览器版尚在构思中，具体能力可能随版本变化。

---

## 每日趋势 #2 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 22,643 · 今日 +1,853 · Python · MIT

**定位：** 一款用 AI 聚合 RSS、Hacker News、Reddit、Telegram、X、GitHub 等源的个人新闻雷达，按你的标准筛选、去重并生成中英双语日报。

Horizon 把分散在多个信息源的好内容集中起来，经过评分、阈值过滤、话题去重与配额平衡，再用 Markdown 生成带上下文和社区讨论的日报。每个来源或内容类型可绑定“处理配置文件”（如 tech-news、finance-news），配置文件定义评分标准与输出结构；也可通过 CLI 运行整条流程，或通过 MCP 供 AI 助手按阶段调用。输出可发邮件、微信、Webhook 或发布到 GitHub Pages。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等多源聚合，并可抓取部分评论与讨论。
- 可自定义 0–10 评分标准与单项分数阈值，按配置文件合并重复报道，减少噪音。
- 用 Markdown 提示词与 JSON 块定义摘要、背景、解决方案或要点，并可结合历史简报检索与网页背景增强。
- 可限制总摘要长度及按类别/配置文件的配额，避免单一热点挤占其他兴趣内容。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可参考仓库配置指南与 MCP 集成文档，按需配置源与处理配置文件后通过 CLI 运行或由 AI 助手调用 MCP 阶段。
- **适合人群**：适合希望把多源信息聚合成可定制日报的个人用户与开发者。建议重点看配置指南、处理配置文件文档，以及 MCP 集成与多源抓取的实现/限制。
- **客观备注**：依赖多源抓取与 LLM 处理，部分来源需第三方服务或额外配置；输出质量受模型、提示词与源内容影响，README 未说明全部成本与平台适配细节。

---

## 每日趋势 #3 · [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) · `新上榜`

⭐ 3,521 · 今日 +841 · Rust · MIT

**定位：** 一款开源微信客户端替代品，支持桌面端、CLI、HTTP API 与 OpenClaw AI 智能体，无需运行官方微信。

Agent WeChat 是一个用 Rust 编写的开源微信客户端替代方案，基于官方 Linux 微信实现，直接与微信通信，无需 GUI 点击、无障碍抓取或 VNC 容器。它提供桌面应用、wx 命令行、HTTP/WebSocket API 和 OpenClaw 插件，共用一个后端，可覆盖私聊、群聊、媒体、语音/视频通话、朋友圈、收藏、转账等功能；也可读取/写入官方 Linux 微信配置文件，或独立运行，并提供可嵌入 Rust、WebAssembly 与 Node.js 的 wechat-protocol crate。

**核心能力与机制：**
- 基于 Rust 直接与微信通信，避免官方客户端、RPA、GUI 点击、无障碍抓取、VNC 容器及 Windows DLL/内存钩子，减少因客户端更新导致的失效。
- 提供桌面端、wx CLI、HTTP/WebSocket API 与 OpenClaw 插件共用一个后端，支持 JSON CLI、事件流、限定范围 API 令牌、无头媒体调用及离线资料读取。
- OpenClaw 智能体可处理多模态文本、图片、语音转写与原生语音、视频/文件附件、表情、语音通话、@提及门控，并提供 21 个结构化工具；访问策略默认禁用。
- 支持官方 Linux 微信配置文件的原地读写（官方应用关闭时）或独立运行，并提供可嵌入 Rust、WebAssembly 与 Node.js 的纯 Rust wechat-protocol crate。

- **技术生态**：Rust / Node.js / WebAssembly / HTTP/WebSocket API / OpenClaw / FFmpeg
- **上手参考**：从 GitHub Releases 下载桌面安装包（含 UI、wx CLI 与 FFmpeg），选择本地或连接其他 hub，添加微信配置并在手机上确认登录。也可执行 npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli 后运行 wx serve，再用 wx auth login 登录。
- **适合人群**：适合需要用微信做自动化、CLI 操作或接入 AI 智能体的开发者与运维。建议重点看官方 Linux 微信配置兼容性、平台发布状态、OpenClaw 访问策略/工具文档，以及 CLI/HTTP API 与智能体工具的对比与限制。
- **客观备注**：依赖官方微信协议与 Linux 环境，功能与平台支持可能随客户端或系统变化；OpenClaw 访问策略默认禁用，需自行配置；使用可能受微信服务条款与账号风险约束。

---

## 每日趋势 #4 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 28,243 · 今日 +1,546 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，CLI 运行，配合 Docker Compose 部署，辅助自动化攻击与侦查流程。

Decepticon 是一个自主红队代理，面向安全团队和渗透测试人员，用于自动化执行侦查、漏洞利用与测试任务。当前 OSS 版本为终端 CLI，配合 Docker Compose 栈运行；安装后先用 onboard 配置模型与 API key，再进入交互式 CLI。README 说明其当前基于 LangGraph 运行，计划迁移到 Rust 与 Quantum Agent，桌面和移动端尚未发布。

**核心能力与机制：**
- 以自主 Agent 形式开展红队任务，CLI 交互并可通过 /mode red 或 /mode blue 切换红队或蓝队调查模式。
- 提供 /plan 规划模式、/sessions 与 /resume 会话管理，以及 /model、/status 等配置与状态命令。
- 安装依赖 Docker 与 Compose v2；发布版 v2.2.2 使用 decepticon-langgraph 与 langgraph dev，源码版则启动 Quantum 相关代理与服务。

- **技术生态**：Python / LangGraph / Docker Compose / LLM API / CLI / Tauri（桌面端计划）
- **上手参考**：需 Docker 及 Compose v2。macOS、Linux 或 WSL2 可执行 curl -fsSL https://decepticon.red/install | bash，然后运行 decepticon onboard 配置模型与 API key，最后运行 decepticon 进入 CLI；Windows PowerShell 使用 install.ps1。
- **适合人群**：适合关注 AI 安全、自动化渗透测试与红队工具的开发者和安全团队。建议重点看 setup guide、CLI 命令文档，以及 v2.2.2 与源码 Quantum/LangGraph 运行差异的说明。
- **客观备注**：依赖外部模型与 API key，可能产生调用成本；当前仅 CLI 与 Compose 发布，桌面、移动端及 AutoBot 集成尚未成熟。

---

## 每日趋势 #5 · [NVIDIA/warp](https://github.com/NVIDIA/warp) · `连续上榜`

⭐ 8,689 · 今日 +680 · Python · Apache-2.0

**定位：** NVIDIA Warp 是一个 Python 框架，能把普通 Python 函数 JIT 编译为 CPU/GPU 内核，用于加速仿真、机器人与机器学习。

Warp 面向 GPU 加速的仿真、机器人与机器学习场景：用户用 Python 编写普通函数，框架即时编译为高效内核，可在 CPU 或 GPU 上运行，并提供物理仿真、机器人、几何处理等原语。内核可微分，可接入 PyTorch、JAX、Paddle 等机器学习流程。典型用法是用 wp.array 存数据、用 @wp.kernel 定义计算、再用 wp.launch 批量执行，例如一百万粒子引力示例。安装用 pip install warp-lang，需 Python 3.11+；CUDA 加速需较新 NVIDIA 驱动和 Turing 或更新 GPU，macOS 仅支持 CPU。

**核心能力与机制：**
- 把普通 Python 函数 JIT 编译为 CPU 或 GPU 可运行的高效内核代码。
- 内置物理仿真、机器人、几何处理等丰富原语，覆盖多种计算场景。
- Warp 内核可微分，可接入 PyTorch、JAX、Paddle 等机器学习管线。
- 提供一百万粒子引力仿真等示例，展示大规模并行模拟的编写与启动方式。

- **技术生态**：Python / CUDA / JIT 编译 / PyTorch / JAX / Paddle
- **上手参考**：安装：pip install warp-lang（需 Python 3.11+）；CUDA 加速需 NVIDIA R580 系列或更新驱动及 Turing（sm_75）或更新 GPU。编写 @wp.kernel 函数，用 wp.array 存数据，再用 wp.launch 执行；示例依赖可用 pip install "warp-lang[examples]"。
- **适合人群**：适合需要 GPU 加速仿真、几何处理或可微分模拟的开发者与研究者。建议重点看安装与 CUDA 兼容性文档、JIT 内核与 wp.launch 用法，以及可微分模拟和 PyTorch 集成示例。
- **客观备注**：CUDA 加速依赖 NVIDIA 硬件与较新驱动；macOS 仅支持 CPU，部分示例需要 CUDA 设备；使用机器学习框架可能涉及额外依赖与兼容性。

---

## 每日趋势 #6 · [lusor-ai/lusor](https://github.com/lusor-ai/lusor) · `连续上榜`

⭐ 2,592 · 今日 +920 · TypeScript · MIT

**定位：** 让 AI 代理驱动真实 iPhone 与 Android 设备，通过本地 CLI、MCP 或 SDK 操作手机上的 App，适合自动化测试与交互。

Lusor 面向需要在真实手机上运行 App 的场景：它用 Pi 编码代理运行时提供统一的 InteractEngine，连接 Claude、ChatGPT、Cursor、Codex 等 agent，以及 @lusor/sdk 和 npx lusor-ai。本地可通过 adb、无线调试、Android Emulator 或 iPhone 的 WebDriverAgent/iproxy/模拟器控制设备；也支持云端 Lusor Phone。已知流程可运行确定性 phone.* 脚本，屏幕变化时回退到 AI 代理，并可接入 Playwright 的 Android CDP。

**核心能力与机制：**
- 可从 Claude、ChatGPT、Cursor、Codex、Grok、Hermes 或 Pi 等 agent 驱动真实 iOS/Android App，也可用 @lusor/sdk 和 npx lusor-ai 从代码调用。
- 本地 Android 支持 Wi-Fi（adb connect/无线调试）、USB adb 和 Android Emulator；本地 iPhone 需 Mac/Xcode 运行 WebDriverAgent，或用 USB iproxy/模拟器。
- 提供确定性 phone.* 脚本与基于 { ref, seq } 世代快照引用的交互，流程固定时可复现，屏幕变化时再交给 AI 代理处理。
- README 称 2026-11-09 生产构建在 AndroidWorld 上得 116/116（Mobilerun 评分）和 114/116（Google 原评分），中位 48.2 秒/任务、模型成本 $2.95；但开源 CLI/本地运行器未经该基准测试。

- **技术生态**：TypeScript / Node.js / npx / Android adb / Wireless Debugging / Emulator / iOS WebDriverAgent / iproxy / Xcode / MCP / Pi coding agent runtime
- **上手参考**：无需账号可先本地试用：执行 npx lusor-ai devices 查看已连接设备，再用 npx lusor-ai scrape app://settings --formats markdown 读取屏幕；Android 需 adb/无线调试或模拟器，iPhone 需 Mac/Xcode 及 WebDriverAgent 等条件。
- **适合人群**：适合需要真实设备自动化、App 交互测试或让 agent 操作手机的开发者。建议重点看本地 CLI 与 Android/iPhone 驱动的连接文档、phone.* 脚本与 AI 回退机制，并自行验证基准是否适用于你的场景。
- **客观备注**：云端手机需 Lusor 账号与计划（Android 每月 $40/机）；iPhone 本地控制依赖 Mac/Xcode、WebDriverAgent 或模拟器，配置较复杂；开源部分未获所述 AndroidWorld 基准验证。

---

## 每日趋势 #7 · [google/or-tools](https://github.com/google/or-tools) · `连续上榜`

⭐ 16,534 · 今日 +605 · C++ · Apache-2.0

**定位：** Google 开源的组合优化求解器套件，提供 CP-SAT、线性规划、路由与图算法，面向运筹与优化问题的开发者。

OR-Tools 是 Google 提供的组合优化软件套件，用于求解排班、路由、装箱、覆盖、TSP/VRP 等优化问题。它内置 CP* 与 CP-SAT 约束求解器、Glop 与 PDLP 线性规划求解器，并封装多种商业或开源混合整数求解器；同时提供装箱、集合覆盖、背包、TSP/VRP 及最短路径、最小费用流、最大流、线性分配等图算法。核心用 C++ 编写，并提供 Python、C#、Java 封装，通常通过构建模型并调用求解器来使用，构建支持 CMake 与 Bazel。

**核心能力与机制：**
- 包含 CP* 与 CP-SAT 两套约束编程求解器，适合约束密集的组合优化建模。
- 提供 Glop 与 PDLP 两个线性规划求解器，分别为基于单纯形和一阶方法的 LP 求解。
- 封装商业及其他开源混合整数求解器，通过 MPSolver 与 MathOpt 统一调用。
- 内置装箱、集合覆盖、背包、TSP/VRP 及最短路径、最大流、最小费用流、线性分配等算法。

- **技术生态**：C++ / Python / C# / Java / CMake / Bazel
- **上手参考**：README 未给出具体安装命令；它说明可通过 CMake 或 Bazel 从源码构建，并建议访问 developers.google.com/optimization/introduction/installing 获取二进制与源码安装及教程。
- **适合人群**：适合需要用代码求解运筹、调度、路由和组合优化问题的开发者与研究者。建议重点看线性求解器与 CP-SAT 的封装、MPSolver/MathOpt 兼容求解器，以及官方示例与开发者教程。
- **客观备注**：部分求解能力依赖商业或其他开源求解器；源码构建需 CMake/Bazel 及对应编译环境，具体平台与版本支持以文档为准。

---

## 每日趋势 #8 · [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) · `连续上榜`

⭐ 1,689 · 今日 +532 · Python · MIT

**定位：** 基于补丁 Chromium 159 的本地优先反检测指纹浏览器，为多账号运营与 AI Agent 提供隔离配置文件、代理与 MCP 控制。

Moltskin 是 MIT 开源的本地优先反检测浏览器，基于 Chromium 159 打补丁，每个窗口使用独立配置文件目录，拥有各自一致的硬件/操作系统指纹、Cookie 与代理，适合可视化多账号操作，也可作为 Antigravity、Claude Code、Codex、Cursor 与 Playwright 的配置文件隔离浏览器。它提供 C++ 内核指纹隔离、智能代理池与预代理链、零扩展原生翻译、批量操作与凭据 Vault，并内置 FastAPI 本地守护进程与 MCP/CLI 控制，面向需要多环境隔离的用户。

**核心能力与机制：**
- 基于 Chromium 159 与 10 组 C++ 补丁，按窗口生成一致的 OS/GPU/屏幕/字体/Canvas/WebAudio 指纹，并提供 WebRTC 泄露防护。
- 可直接粘贴 SOCKS5/HTTP(S) 链接、curl 命令、Clash/Mihomo 监听 YAML 或端口范围，支持预代理链、动态 IP 轮换与时区语言自动对齐。
- 内置原生 Chrome 翻译，经本地 SQLite 缓存并经各窗口代理路由，且不修改 navigator.language 或 Accept-Language。
- 提供 CLI、MCP 服务器与 Playwright/browser-use/Stagehand CDP 集成，以及带人工审批的 Side Agent，支持多提供商 API 切换。

- **技术生态**：Python / Chromium 159 / C++ 补丁 / FastAPI / SQLite WAL / MCP / Playwright CDP
- **上手参考**：从 GitHub Releases 下载 v1.0.20 对应平台包（macOS arm64 dmg、Windows x64 exe 或 portable zip、Linux x86_64 deb），安装或解压后启动；README 还提供 AI 快速启动与 MCP/CLI 集成文档。
- **适合人群**：适合需要多账号隔离、代理配置与 AI Agent 浏览器自动化的开发者与运营者；建议重点看 docs/AI_QUICKSTART.md、SKILL.md、代理与指纹隔离文档，以及 MCP/CLI 集成与兼容性测试。
- **客观备注**：依赖自定义 Chromium 补丁与第三方代理/IP 资源，多账号及反检测合规性需自行评估；README 未说明全部平台与功能的成熟度。

---

## 每日趋势 #9 · [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) · `连续上榜`

⭐ 128,624 · 今日 +2,232 · Python · MIT

**定位：** 一个免费开源的 CLI 工具，让 AI Agent 能直接读取和搜索 Twitter、Reddit、YouTube、GitHub、B站、小红书等 14 个平台，解决通用搜索看不到登录内容和视频字幕的问题。

Agent Reach 面向使用 Claude Code、Codex、Cursor 等本地 Agent 的开发者，通过一句话安装并接入 Agent，随后用自然语言提问即可检索小红书、B站、YouTube、Reddit、V2EX、GitHub 等内容。它提供免费本地版和云端版：本地版运行在用户电脑上，默认渠道无需登录，部分平台需登录或 API Key；云端版由作者团队托管，支持更多数据源且不碰用户平台账号。核心价值是把分散的社区、视频和代码平台内容转成 Agent 可用的搜索、阅读、字幕和结构化信息。

**核心能力与机制：**
- 开源版覆盖 14 个渠道，默认支持 B站、V2EX、GitHub、YouTube、网页搜索等，小红书、Reddit、Twitter 等需登录或可选开启。
- 支持搜索、读仓库/README、读 Issue 和 PR 评论，以及 B站/YouTube 字幕和 YouTube 语音转文字等内容获取。
- 可通过一句话安装或升级，并接入 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等支持 MCP 或执行本地命令的 Agent。
- 云端版提供 60+ 数据源，支持抖音、TikTok、微信公众号/视频号等，按调用成功计费，空结果、报错和 24 小时缓存复用免费。

- **技术生态**：Python / CLI / MCP / Claude Code / Cursor / MIT 开源
- **上手参考**：可把“帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md”发给 Agent 完成安装和升级；也可按 README 免费本地安装步骤操作，或使用云端版并配置远程 MCP 地址。
- **适合人群**：适合希望让本地 Agent 读取社区、视频和代码平台内容的开发者；建议重点看安装文档、14 个渠道的登录/API Key 要求，以及开源版与云端版的功能和计费差异。
- **客观备注**：部分平台需登录、API Key 或会因反爬失效；本地版依赖用户账号和环境维护，云端版按量计费且数据源覆盖与本地版不同。

---

## 每日趋势 #10 · [opendatalab/MinerU](https://github.com/opendatalab/MinerU) · `连续上榜`

⭐ 88,321 · 今日 +1,071 · Python · Other

**定位：** MinerU 能把 PDF、扫描件和 Office 文档转成 LLM 友好的 Markdown 或结构化 JSON，适合 Agent 读取长文档并引用原文。

MinerU 面向文档解析与数据提取，处理 PDF、图片和 Office 文件，识别布局、OCR 扫描与图片，并提取文本、表格、公式和图形，输出 Markdown 或结构化 JSON。它既提供 Web 试用，也提供本地 CLI 和可供 AI Agent 调用的 Skill；CLI 可解析 PDF 页面、导出完整 Markdown 或 middle_json，并支持读取与缓存、检索索引内容。新版 4.5 强调更宽的文档覆盖、扫描件倾斜/透视校正，以及不同解析等级在质量、速度与资源上的权衡。

**核心能力与机制：**
- 支持超高、超宽和展开文档，自动校正扫描件和照片中的倾斜与透视失真。
- 在 OmniDocBench 1.6 上得分 95.71，并在 Real5-OmniDocBench 与 Wild-OmniDocBench 上保持较高分数。
- 提供 flash、basic、standard、advanced 等解析等级，并有 Web 端与本地 CLI 两种使用方式。
- 可导出完整 Markdown 或结构化 JSON，适合把文档交给 Agent 阅读、摘要、表格公式提取和检索。

- **技术生态**：Python / PDF 解析 / OCR / 布局分析 / Markdown/JSON 输出 / ONNX/Torch
- **上手参考**：可先用网页 demo 试用；本地使用可安装 MinerU Skill 或运行 CLI，例如 `mineru-kit parse report.pdf -o report.md` 导出 Markdown，或加 `-f middle_json -o report.json` 导出结构化 JSON。首次运行可能下载模型。
- **适合人群**：适合需要把 PDF、扫描件和 Office 文档交给 AI Agent 做阅读、摘要、表格公式提取与引用的开发者。建议重点看 4.x 解析等级指南、CLI 命令、Doclib/服务端用法，以及 OmniDocBench 与真实场景基准的差异。
- **客观备注**：依赖模型下载与计算资源，不同解析等级质量、速度和硬件需求差异明确；在线服务可能受限或上传文档，敏感文档应注意本地/远程处理与授权。

---

## 每日趋势 #11 · [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · `连续上榜`

⭐ 8,927 · 今日 +910 · Python · MIT

**定位：** 面向 LinkedIn 营销的 12 个 Claude Code/Codex 技能，终端生成贴合个人语气的帖子与评论，并在发布前等待人工确认。

这是一套面向 LinkedIn 内容创作的 Claude/Codex 技能包，覆盖写帖子、写评论与回复、分析信息流和制定发布节奏。技能会按用户既有语气起草内容，识别并去除 AI 常见痕迹，发布前由用户审批；无需编码。可通过 Claude Code、Codex、Claude Desktop、OpenClaw、Hermes Agent 或通用 skills CLI 安装，形态是可加载的技能文件与 CLI 工作流，而非独立 Web 服务。

**核心能力与机制：**
- 12 个技能覆盖 LinkedIn 帖子、评论与回复的起草、信息流分析和发布节奏规划。
- 以用户既有语气写作，并主动清理 AI 常见表达，减少机械感。
- 设计为先草稿、后审批再发布，避免未经确认自动发布。
- 提供 Claude Code、Codex、Claude Desktop、OpenClaw、Hermes Agent 等多种安装方式。

- **技术生态**：Python / Claude Code / Codex / Claude Desktop / OpenClaw / Hermes Agent
- **上手参考**：Claude Code 可执行 /plugin marketplace add sergebulaev/linkedin-skills 并 /plugin install linkedin-skills@linkedin-skills；也可克隆仓库到工作目录让技能自动加载。Claude Desktop 或 claude.ai 需通过插件市场添加同一仓库。
- **适合人群**：适合经常在 LinkedIn 发布内容、希望用终端 AI 辅助写作和排期的人。建议重点看 12 个技能的 SKILL.md 说明、语气与审批流程，以及与其他平台技能包的差异。
- **客观备注**：依赖 Claude/Codex 等付费计划或代码执行环境；发布前需人工审批，且具体平台适配与安装步骤可能随版本变化。

---

## 每周趋势 #2 · [google/GNM](https://github.com/google/GNM) · `连续上榜`

⭐ 11,036 · 本周 +5,340 · Python · Apache-2.0

**定位：** Google 开源的参数化人体/头部 3D 模型与感知生态，提供 GNM Head 统计模型及单目图像/视频拟合工具，面向计算机视觉与图形开发者。

GNM（Generative aNthropometric Model）旨在构建最准确、完整的 3D 参数化人体模型，借鉴人类基因组命名。当前开放部分包括 GNM Shape：GNM Head 是高保真人头/面部几何模型，可控制皮肤、眼球、牙齿与舌头并做语义参数采样；GNM Body 为预览版，统一全身、头部和手部几何，解耦骨架与软组织身份、面部表情与关节姿态。另有 GNM Head Prediction，能把无约束 RGB 图像与单目视频转换为表达性 3D 头部网格。Shape 库支持 NumPy、JAX、PyTorch、TensorFlow 多后端；预测与渲染示例使用 Mitsuba。整体为 Apache 2.0 开源生态，当前以 Python 库/推理拟合套件形式提供。

**核心能力与机制：**
- GNM Head 提供高保真人头与面部几何，含可控皮肤、眼球、牙齿、舌头及语义参数采样。
- GNM Body 预览版统一全身、头部和手部几何，并解耦骨架与软组织身份、表情与关节姿态。
- GNM Head Prediction 可将无约束 RGB 图像和单目视频拟合/重建为表达性 3D GNM Head 网格。
- Shape 模型库支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端。

- **技术生态**：Python / 3DMM / 参数化人体模型 / NumPy / JAX / PyTorch
- **上手参考**：需 Python 3.12+（测试过 3.12/3.13），先创建并激活干净虚拟环境；README 还提到 GNM Prediction 渲染示例依赖 Mitsuba，默认 CPU 后端需 LLVM，NVIDIA CUDA 可选 GPU 后端，并可能需要 ffmpeg。具体安装命令以 README 完整安装节为准。
- **适合人群**：适合做 3D 人体/头部建模、单目拟合、数字人与生成式几何的研究者及开发者。建议重点看 GNM Shape 与 GNM Head Prediction 的 README、技术报告，以及多框架后端和渲染/拟合示例。
- **客观备注**：GNM Body 仍为预览；预测/渲染依赖 Mitsuba、LLVM 等运行时，可能涉及额外安装与平台适配；具体性能与许可条款以仓库文档为准。

---

## 每周趋势 #3 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 14,691 · 本周 +7,825 · Python · MIT

**定位：** rae 能把无 API 网站逆向成类型化 API 客户端，适合想自动调用网页数据、减少手工抓取的开发者。

rae 面向没有官方 API 的网站：用户说明需求后，工具读取页面背后的网络请求，生成目标语言的类型化 API 客户端，并验证能否正常工作。它可在本地运行，并接入 Claude Code、Codex、Cursor、OpenCode、Copilot 等已有代理/编辑环境，形成“浏览或让代理操作页面—分析请求—生成客户端—检查”的流程。README 未展开具体架构与实现细节。

**核心能力与机制：**
- 读取网页背后的网络请求，反推网站交互对应的 API 调用。
- 按用户指定语言生成类型化 API 客户端，便于直接集成到代码中。
- 会检查生成的客户端是否真正可用，减少只写不测的风险。
- 默认隐藏模型可见的凭据，并提供 purge 清理保存的录制与对话。

- **技术生态**：Python / Claude Code / Codex / Cursor / OpenCode / Copilot
- **上手参考**：README 给出：uv tool install reverse-api-engineer，然后运行 reverse-api-engineer。
- **适合人群**：适合经常处理无官方 API 网站数据、或使用 Claude Code/Codex/Cursor 等代理的开发者。建议重点看其请求分析、客户端生成与验证流程，以及隐藏凭据和 purge 相关文档。
- **客观备注**：依赖第三方代理/编辑环境与网站实际请求行为，目标站点变化或反爬可能影响结果；README 未说明成本与平台支持范围。

---

## 每周趋势 #4 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 15,195 · 本周 +6,968 · TypeScript · MIT

**定位：** 面向编码代理的电影级开场片与动画设计技能：用自然语言创作 brief，生成可编辑的 Remotion 代码与成片。

Cinetic Studio 是一个给编码代理用的 motion design 技能：你提供发布片、功能演示、产品更新或解说的 brief，代理负责写脚本、制作动画、配乐剪辑并检查导出，最终交付成片以及可修改的源码。它基于 Remotion 工作流，支持 Codex CLI 与 Claude Code 插件，也可通过 skills 安装；本地渲染可用 Python 3.10+、FFmpeg 等工具。3.1 增加了把动态镜头放进单词、沿路径变形文字、并按语音时间逐词动画的能力。

**核心能力与机制：**
- 代理根据发布、功能演示、产品更新或解说 brief 编写脚本、制作动画、配乐剪辑并检查导出。
- 输出电影成片以及可修改的源码，便于后续改文案、配色或镜头。
- 3.1 支持把动态镜头放进单词、沿路径弯曲文字，并按录音语音逐词时间。
- 提供 timing editor，可加载录音、拖动单词对齐波形并回放，复制 Python 动画或保存为 HTML。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex CLI / Python / FFmpeg
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio 安装；或用 codex plugin add cinetic@cinetic、/plugin install cinetic@cinetic 安装插件。也可把 skills/cinetic-studio 目录复制进代理 skills 目录。
- **适合人群**：适合想用代码制作产品发布片、功能演示或解释性动画的开发者与团队。建议重点看 skills/cinetic-studio/SKILL.md、motion-design.md、tools.md，以及 examples/launch、examples/jump 的源码与导出流程。
- **客观备注**：依赖编码代理、Remotion/渲染工具与可能的音频素材；本地渲染需配置 Python、FFmpeg 等环境，复杂片场可能较耗时。

---

## 每周趋势 #5 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `连续上榜`

⭐ 13,047 · 本周 +1,672 · C++ · MIT

**定位：** 面向 AI 训练与推理的高性能分布式文件系统，利用 SSD 与 RDMA 提供共享存储，兼容常用文件接口。

3FS（Fire-Flyer File System）由 DeepSeek 开发，面向 AI 训练和推理的海量数据读写需求，采用 disaggregated 架构，把数千块 SSD 的吞吐和多个存储节点的网络带宽组合起来，应用以位置无关方式访问存储。它使用无状态元数据服务，底层可依赖事务型 KV 存储（如 FoundationDB），并用 CRAQ 实现强一致性，同时提供熟悉的文件接口，避免学习新存储 API。运行形态上可通过 FUSE 或 USRBIO（用户空间基于环的 I/O）挂载/访问，也提供原生文件系统和 blob 客户端；此外 vnext 分支新增 erasure coding 与专门 KVCache client，可直接通过 chunk API 访问存储服务。

**核心能力与机制：**
- disaggregated 架构汇聚大量 SSD 与存储节点网络带宽，应用无需关心数据所在位置即可访问共享存储。
- 用 CRAQ 提供强一致性，并用无状态元数据服务加事务型 KV 存储管理文件元数据，简化应用逻辑。
- 提供 FUSE、USRBIO、原生文件系统客户端和 blob 客户端，支持挂载使用或直接高性能 I/O。
- 面向训练场景支持数据准备、随机访问 dataloader、高吞吐并行 checkpointing；推理侧提供低于 DRAM 的 KVCache 方案。

- **技术生态**：C++ / Distributed File System / Erasure Coding / RDMA / SSD / FoundationDB
- **上手参考**：克隆仓库后执行 git submodule update --init --recursive 初始化子模块；目标主机需 x86_64 支持 SSE4.2/AVX2，或 ARM64 支持 ARMv8-A with LSE。README 推荐使用 Docker 构建环境，并提到可通过 docker/README.md 运行 3FS 容器。
- **适合人群**：适合关注 AI 基础设施、分布式存储和大规模训练/推理数据访问的开发者。建议重点看论文、架构与部署文档，比较 FUSE/USRBIO/原生客户端在吞吐、延迟和一致性场景下的差异，并了解 vnext 的 EC 与 KVCache client 设计。
- **客观备注**：需自建/运维支持 RDMA 与 SSD 的集群，部署和调参复杂度高；性能数据依赖特定生产集群，KVCache 与 EC 能力可能因分支/版本而异。

---

## 每周趋势 #6 · [openhackai/OpenHack](https://github.com/openhackai/OpenHack) · `连续上榜`

⭐ 6,479 · 本周 +2,828 · TypeScript · AGPL-3.0

**定位：** 一款本地 AI 安全扫描器，连接 AI 提供商后可扫描代码库或对授权 Web 应用做渗透测试，结果在浏览器仪表盘或终端查看。

OpenHack 是一个本地运行的 AI 安全扫描工具：源码扫描会先映射代码库，再分批审查、挑战候选发现并判断证据，确认后附带可自行运行的 PoC；渗透测试针对你授权测试的运行中 Web 应用，在 Docker 沙箱中执行，并用独立 agent 复现发现、编写并运行 PoC。无需账号，扫描、发现与设置保存在本地，AI 提供商只会收到所需源码片段或审查请求。提供桌面式浏览器仪表盘（默认 http://127.0.0.1:6969）和终端命令，安装后无需 Bun/Node/Python。

**核心能力与机制：**
- 源码扫描先映射代码库，再用聚合审查通过、挑战候选发现并评估证据，确认项附带可自行运行的 PoC。
- 渗透测试在 Docker 沙箱中对授权运行中的 Web 应用进行，每个发现由独立 agent 复现并编写运行 PoC。
- 无需账号，扫描、发现与设置保留在本地；AI 提供商仅收到审查所需的源码片段或请求。
- 提供浏览器仪表盘与终端命令，仪表盘默认运行在 http://127.0.0.1:6969，可用 --no-open 或 --port 调整。

- **技术生态**：TypeScript / AI Provider / LLM / Docker / Browser Dashboard / CLI / AGPL-3.0
- **上手参考**：在 macOS、Linux 或 WSL 2 上执行 curl -fsSL https://install.openhack.com | sh 安装（校验 SHA-256，安装到 ~/.local/bin，无需 sudo）。然后运行 openhack，按向导连接 AI 提供商、选择模型与项目并开始扫描；也可在项目目录运行 openhack scan。渗透测试需要 Docker。
- **适合人群**：适合希望用本地 AI 辅助代码审计或授权 Web 渗透测试的开发者与安全人员。建议重点看源码扫描与渗透测试的工作流、PoC 生成方式，以及 README 中的 benchmarks 与提供商/数据处理说明。
- **客观备注**：依赖外部 AI 提供商 API 及费用；渗透测试需 Docker，且仅支持授权目标；Linux 需 glibc，Alpine/musl 不支持，Windows 原生下载暂缓。

---

## 每周趋势 #7 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 15,162 · 本周 +2,923 · Rust · MIT

**定位：** 面向会议的开源本地优先 AI 笔记本，免 Bot 接入，监听设备音频并用本地 SQLite 记录，支持 BYOK。

anarlog 是一个开源 AI 笔记工具，用于会议记录。它不向会议发起 Bot 加入，而是监听本机设备音频，可在本地转写，并把笔记存到本地 SQLite 数据库，定位为 Granola 的开源替代。产品是桌面应用，macOS 15+ 提供 Homebrew/DMG，Windows 与 Linux 仍为 Beta。转写能力因平台而异：Apple Silicon 可用 Soniqo/Apple Speech 做实时设备端转写，内置 Whisper 模型也可在 Apple Silicon、Windows、Linux 上本地批处理转写；Intel Mac 需本地转写服务器或自选提供商。

**核心能力与机制：**
- 无需 Bot 加入会议，直接监听设备音频来记录会议，避免在通话中占用一个参与者。
- 支持本地转写：Apple Silicon 上可用 Soniqo/Apple Speech 实时转写，内置 Whisper 可在多平台批处理本地转写。
- 笔记与数据保存在本地 SQLite 数据库，强调 local-first 与隐私，并支持 BYOK 选择你自己的模型密钥。
- 用 Rust 与 GPUI 构建原生桌面应用，定位为 Granola 的开源替代。

- **技术生态**：Rust / GPUI / SQLite / 本地转写 / Whisper / BYOK / MCP
- **上手参考**：macOS 15+ 可执行 brew install --cask anarlog；Windows 10/11 x64 先装 VC++ 运行时再用 winget 安装；Linux 主要为 Beta，可按 Debian/Ubuntu APT、Arch PKGBUILD 或 AppImage 等方式安装，具体以 README 与下载页为准。
- **适合人群**：适合希望本地记录会议、减少对第三方会议 Bot 的依赖，并重视数据留在本机的开发者或职场用户。建议重点看桌面安装与平台转写限制、本地 SQLite 数据结构，以及 BYOK 与模型/转写后端的差异。
- **客观备注**：Windows 与 Linux 仍为 Beta，平台与硬件对接可能不稳定；转写方式受 macOS 版本、Apple Silicon、CPU 指令集等限制，部分场景需自建服务器或选择提供商。

---

## 每周趋势 #8 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `连续上榜`

⭐ 44,616 · 本周 +3,228 · Python · MIT

**定位：** 一个用一句话就能驱动的个人交易 Agent，面向投资者与量化研究者，把研究、回测、模拟交易和组合管理整合进同一流程。

Vibe-Trading 是一个面向个人交易者的 Agent 型交易平台，核心思路是用自然语言表达投资逻辑或交易目标，再由 Agent 连接基本面与量化研究、历史回测、模拟盘和组合管理。它支持用自然语言描述策略、生成并检查选股规则，用当时可得信息回测，并把同一策略版本带入模拟交易；还能追踪研究想法到可行持仓数量，比较再平衡方式、费用与现金需求，并用 Shadow Account 回放决策差异。运行形态以 Agent/CLI 与 API/MCP 接入为主，适合想把研究、验证与执行流程自动化的用户。

**核心能力与机制：**
- 用自然语言描述投资逻辑，生成交易规则并检查每只股票为何被选中，再用当时可得信息回测。
- 把基本面资料、财报电话会议、分析师预期等转成可测试信号，并支持因子发现、预测模型与漂移监控。
- 从回测延伸到模拟交易，多策略共享资本、净重叠订单并模拟执行约束，核对持仓、现金、费用与收益。
- 支持组合复核：追踪研究想法到可行股数，比较再平衡方式、费用、换手率和目标偏差。

- **技术生态**：Python / LLM / AI Agent / 多 Agent / 回测 / MCP
- **上手参考**：README 提供 Quick Start、Docs 与 Demo 入口，可先查看文档和示例，再按仓库说明安装或运行；具体命令未在给定节选中完整列出。
- **适合人群**：适合关注 AI Agent、量化交易与回测的开发者和研究者。建议重点看 Quick Start、策略自然语言生成与回测、模拟交易到组合复核的文档，以及 Shadow Account 回放示例。
- **客观备注**：依赖 LLM 与外部数据/服务，回测与模拟结果不代表真实收益；需注意数据时点、执行约束、费用与平台接入限制。

---

## 每周趋势 #9 · [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) · `连续上榜`

⭐ 102,965 · 本周 +2,978 · Python · AGPL-3.0

**定位：** 一款用单张图片即可实时换脸和生成视频深度伪造的 Python 工具，面向内容创作者与演示者，适合快速把目标脸应用到摄像头或视频中。

Deep-Live-Cam 是一个基于 Python 的实时换脸与视频深度伪造工具，核心思路是用一张目标人物照片作为参考，结合摄像头或已有视频，通过换脸模型把脸部特征映射到输入画面，并支持导出图片或视频。README 显示它提供简单界面中的预览与直播模式，可调整额头遮挡、保留原始嘴部动作，并支持多人同时使用不同脸；也提供面向 Windows、Mac Silicon、CPU、NVIDIA、AMD 的预构建版本，但手动安装需要 Python、pip、git、ffmpeg 等依赖，门槛较高。

**核心能力与机制：**
- 单张图片即可触发实时换脸，界面上选择脸、选择摄像头后按 live 即可开始，流程简短。
- 提供面部遮挡与嘴部保留等设置，可调整额头/发线并保留原始嘴部动作，用于改善结果自然度。
- 支持多人同时使用不同脸，并可处理图片、视频与实时摄像头输出，适合直播、表演或内容制作。
- README 称内置检查会拦截不适当内容，如裸露、图形化暴力或战争等敏感素材，并声明可能依法添加水印或停止项目。


---

## 每周趋势 #10 · [mlflow/mlflow](https://github.com/mlflow/mlflow) · `连续上榜`

⭐ 30,762 · 本周 +1,426 · Python · Apache-2.0

**定位：** MLflow 是面向 Agent、LLM 与 ML 模型的开源 AI 工程平台，帮助团队追踪、评估、监控并优化生产应用，同时管理成本与模型数据访问。

MLflow 是一个可自托管的 AI 工程平台，覆盖 LLM/Agent 可观测性、评估、提示管理与优化，以及 AI Gateway。其追踪功能基于 OpenTelemetry，可接入多种 LLM 提供商和 Agent 框架，记录完整调用链并监控质量、成本与安全；评估提供 50+ 现成指标与 LLM 裁判，也可自定义。对传统 ML 模型，它提供实验跟踪、模型评估和模型 Registry，支持 Python、TypeScript/JavaScript、Java 等语言，并通过 Docker、Kubernetes 或云环境部署。

**核心能力与机制：**
- 基于 OpenTelemetry 捕获 LLM 应用和 Agent 的完整追踪，支持任意 LLM 提供商与 Agent 框架，便于观测生产质量、成本与安全。
- 提供系统化评估能力，内置 50+ 指标和 LLM 裁判，可跟踪质量指标变化并在上线前发现回归，也支持自定义评估。
- AI Gateway 提供统一的 OpenAI 兼容接口，支持路由、限速、回退、成本控制、凭据管理、护栏以及 A/B 测试流量拆分。
- 支持提示版本化、测试、部署与完整血缘追踪，并可自动优化提示以提升性能。

- **技术生态**：Python / TypeScript/JavaScript / Java / OpenTelemetry / MCP / Docker/Kubernetes
- **上手参考**：可先运行 `uvx mlflow server` 启动 MLflow 服务器，再在代码中设置 tracking 地址并调用 `mlflow.openai.autolog()` 启用日志，随后运行应用即可在 http://localhost:5000 查看追踪与指标；README 也提供面向 Claude Code、Codex 或 OpenCode 的 setup.sh 向导。
- **适合人群**：适合正在开发或上线 LLM/Agent 应用、需要统一观测与评估的团队，以及希望自托管 AI 工程平台的组织。建议重点看 GenAI 追踪、评估、提示管理与 AI Gateway 的文档，并结合自建场景做接入与成本测试。
- **客观备注**：主要依赖云服务或自建基础设施，生产使用需关注成本、模型访问与数据治理；README 未说明所有功能的成熟度与具体限制，部署前应自行验证。

---

## 每周趋势 #12 · [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) · `连续上榜`

⭐ 8,578 · 本周 +1,405 · HTML · Other

**定位：** 面向编码代理的 UI 动效工具包，含 66 个精选过渡、动作评分修复命令与可安装技能，帮助团队让界面动效统一且可复用。

Transitions.dev 是一个面向 AI 编码代理的 UI 动效方案，核心由三部分组成：Motion Agent 扫描代码库并给出 0 到 100 的动效分数，再把问题对应到具体过渡配方生成修复补丁或 PR；Library 提供 66 个过渡（51 个免费、15 个付费）的可复制 CSS/React 代码；Skills 教 Claude Code、Cursor、Codex、GitHub Copilot 和 Gemini CLI 遵循统一的动效规则。所有过渡共用同一套运动令牌（时长、缓动、距离、模糊、缩放），并带 reduced-motion 保护，运行形态包括 CLI 命令、网页库与构建器，以及可接入编码代理的 MCP。

**核心能力与机制：**
- Motion Agent 本地确定性扫描，不依赖 AI 或账号，输出动效分数、问题和对应修复配方。
- 修复模式默认保留小补丁，确认后应用；可生成 PR 或接入 GitHub CI 给每个 PR 评分。
- 库内 66 个过渡自包含，运动令牌写成 CSS 自定义属性，规则用 t-* 命名并附 reduced-motion 守卫。
- 可用 npx transitions-dev 按名称添加单个过渡或批量添加免费过渡，也可通过 skills 安装给多款编码代理使用。

- **技术生态**：CSS / React / CLI (npx) / MCP / GitHub Actions / PR / AI 编码代理（Claude Code、Cursor、Codex、GitHub Copilot、Gemini CLI）
- **上手参考**：可先运行 npx transitions-agent 扫描动效并查看问题与修复；也可用 npx transitions-dev add card-resize 添加单个免费过渡，或 npx skills add Jakubantalik/transitions.dev 安装技能。具体命令与付费模式请以 README 和官网为准。
- **适合人群**：适合正在用 Claude Code、Cursor、Codex、Copilot 或 Gemini CLI 做 UI 开发、希望统一动效并让代理按规则实现的团队。建议重点看 agent/README.md 的扫描与修复流程，以及库中过渡的令牌、命名和 reduced-motion 实现，并对比免费与 Pro 范围。
- **客观备注**：部分功能与 15 个 Pro 过渡及 MCP 可能需付费；扫描与修复涉及代码改动，需人工确认，CI 评分可能增加流程开销。

---

## 7天新星 #1 · [fursonek/smooth](https://github.com/fursonek/smooth) · `连续上榜`

⭐ 10,641 · 7天新星 · Rust · GPL-3.0

**定位：** 一款用 Rust 编写的 Windows 11 桌面外壳，替代任务栏、开始菜单、Alt+Tab 与快速设置，提供浮动玻璃条与居中药丸面板。

Smooth 是一个原生 Windows 11 shell 程序，用 Rust 编写并由 Windows 自身 compositor 绘制，用于替代任务栏、开始菜单、Alt+Tab 和快速设置。它包含可拖动排序的多岛屿任务栏、可展开为主面板的居中药丸、剪贴板、截图、启动搜索与窗口切换等功能；运行形态是单一本地桌面程序，无浏览器引擎、后台服务或账号。当前版本 0.6 处于早期阶段，`smooth --try` 可在正常任务栏旁试用且不改动系统。

**核心能力与机制：**
- 任务栏每个应用、日期天气、内存、CPU、磁盘、网络、AI 计划限额、GitHub 活动、屏幕时间、壁纸等各占一个可拖动岛屿，悬停图标放大并显示窗口实时预览。
- 居中药丸显示音乐波形、计时器、下日程、通知、音量、麦克风/摄像头使用、登录验证码等；点击后进入包含播放/seek/专注、剪贴板历史、待办、日历与日程解析的主面板。
- Win+V 剪贴板可搜索文本、链接、颜色、文件和图片，Enter 直接插入到光标位置；截图先进入药丸等待几秒，可拖入聊天或文件夹，或涂鸦查看，超时后自动消失但保留在列表。
- 开始与搜索支持应用、Steam 游戏、桌面程序、设置、Windows 工具、文件、计算及自定义命令（如 timer 10、yt lo-fi、gh rust）和网页；Alt+Tab 显示实时窗口并可过滤、编号跳转或删除关闭。

- **技术生态**：Rust / Windows 11 / Windows compositor / DWM / 桌面 Shell 替换 / CLI 试用模式
- **上手参考**：README 未给出具体安装命令；可从项目提供的 Download 渠道获取程序，运行 `smooth --try` 让它与正常任务栏并存试用，改动系统。
- **适合人群**：适合想用替代式 Windows 11 桌面外壳、重视任务栏/开始/切换/快速设置整合的用户；进仓库可重点看 0.6 早期版本的稳定性与任务栏兼容性说明、`--try` 试用机制及功能限制。
- **客观备注**：版本 0.6 早期，可能存在粗糙边缘与兼容性问题；需替换或覆盖 Windows 任务栏相关交互，试用与安装前应了解系统影响。

---

## 7天新星 #2 · [yetone/alma](https://github.com/yetone/alma) · `连续上榜`

⭐ 7,675 · 7天新星 · Go · MIT

**定位：** Alma 是 herdr 的 AI agent 桌面与移动 GUI 客户端，把 Claude Code、Codex、pi 等 agent 统一成聊天界面，并支持手机远程交互。

Alma 是一个 AI agent harness 及 herdr 的 GUI 客户端，面向 macOS、Windows、Linux、iPhone 和 Android。它把多个 Claude Code、Codex 和 pi agent 显示为聊天，并提示哪个需要你，方便在电脑或手机上回答。它还自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地记忆。桌面端为 Go 加 Mygo 原生窗口，另有 headless Node.js alma-server 作为 sidecar，提供 REST + WebSocket、SQLite、AI SDK、channels、relay 和 push；server-go 是 Go 端口，暂未移植部分由 Node 子进程承担。移动端有 Swift/SwiftUI iOS 应用和 Kotlin/Jetpack Compose Android 应用，另有端到端加密 relay 部署用于连接手机与桌面。

**核心能力与机制：**
- 把 Claude Code、Codex 和 pi 等多个 agent 统一显示为聊天，并提示哪个需要用户处理。
- 支持在桌面或手机上回答 agent，覆盖 macOS、Windows、Linux、iPhone 和 Android。
- 自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地记忆。
- 架构含 Go 桌面端、Node.js headless 服务器、Go 服务器端口、iOS/Android 原生应用及 E2E relay。

- **技术生态**：Go / Node.js / TypeScript / SQLite / Drizzle / SwiftUI
- **上手参考**：README 未给出直接运行命令，仅说明从 alma.now 下载 macOS、Windows、Linux 安装包、Android APK 和 iPhone TestFlight 测试版，无需自行构建；源码构建需 Go、Node.js 22+、pnpm 10，并执行 pnpm install、pnpm build:server 后在 desktop-native 运行 go run .。
- **适合人群**：适合使用 Claude Code、Codex 或 pi agent、并希望在手机上查看和回复 agent 的开发者。建议重点看 herdr 集成方式、alma-server 的 REST/WebSocket 与 SQLite 数据层，以及 relay 的端到端加密设计。
- **客观备注**：依赖多个商业或第三方模型提供商，且移动端含 TestFlight 测试版；README 未说明完整功能边界、成本与平台适配阶段。

---

## 7天新星 #3 · [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) · `连续上榜`

⭐ 5,913 · 7天新星 · C · MIT

**定位：** 用代码编写电影的工具，集成3D建模、路径追踪、模拟、2D合成、剪辑与音频，面向创作者和Agent。

Bloodshot 是一个用 Blood 语言编写的“代码优先”电影工作室，把3D建模、路径追踪、仿真、2D动画、合成、编辑和音频混音合并到一个代码库中。用户用代码描述场景与镜头，项目可编译为单个约5MB原生二进制；每一帧独立渲染且输出确定，可预览、校验或跨机器按任意顺序拆分渲染，得到相同像素与音频。它提供CLI、项目CLI和API检索/参数调整等流程，适合脚本化、可重复的影视制作。

**核心能力与机制：**
- 用代码构建3D网格，支持拉丝、扫掠、挤出、样条、细分以及并行稀疏SDF雕刻与布尔运算，最高可达1024³，并可烘焙16位程序化PBR纹理与HDR环境。
- 支持MetalRT硬件加速（Apple Silicon）及Linux CPU/WGSL，提供OpenPBR材质、散射、亚表面散射、毛发、物理相机、AgX/OCIO调色和可选Open Image Denoise。
- 包含流体、火焰/烟、断裂、毛发修剪、程序化植被、粒子、电弧、角色绑定与口型同步，以及2D排版、遮罩、跟踪、GPU着色器和EXR合成。
- 多轨时间线与project CLI支持剪辑、速度渐变、LUT和H.264/HEVC/ProRes/EXR导出；音频可合成、触发样本包、对话下混并达到BS.1770-4响度目标。

- **技术生态**：Blood / C / CLI / MetalRT / WGSL / FFmpeg
- **上手参考**：macOS arm64或Linux x86_64可使用安装脚本：curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh；也可用Homebrew或AUR安装。源码构建需先运行 ./scripts/bloodshot setup，再执行 ./scripts/bloodshot build celadon。
- **适合人群**：适合希望用代码批量、可重复生成影视内容的创作者、开发者和Agent用户。进仓库可重点看first-film指南、示例电影（如celadon与copper_relay）以及CLI/渲染QA文档，并对比确定性渲染与参数调整流程。
- **客观备注**：版本为0.1.0，1.0前可能频繁变更且不保证向后兼容；仅明确面向Blood 0.0.23，Windows x64构建为实验性。

---

## 7天新星 #4 · [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · `连续上榜`

⭐ 4,261 · 7天新星 · JavaScript · MIT

**定位：** 一个用 Blood 从零编写的 26 MB 无头浏览器，单文件内置 HTML、Markdown、截图、Playwright、Puppeteer、Selenium 与 MCP，面向爬取与自动化。

它不依赖 Chromium，改用自研的 Blood 引擎实现浏览器核心，通过 CLI 抓取页面执行完 JavaScript 后的 HTML、纯文本、链接或 JSON，也能截图、生成 PDF，并提供 serve 模式兼容 CDP、Webdriver 与 MCP 服务器。相比无头 Chromium，它在内存、启动时间和磁盘占用上更轻；但 README 也说明重型站点差距会缩小，部分场景 Chrome 仍可能更胜一筹。

**核心能力与机制：**
- 单文件 26 MB 实现完整浏览器能力，从零用 Blood 编写，无需内置 Chromium。
- CLI 支持 html、markdown、links、extract、eval、screenshot、pdf 等常见抓取与自动化任务。
- 内置 MCP 服务器，可让 Claude Code、Codex、Cursor 等 AI 代理浏览网页。
- 提供 Playwright、Puppeteer、Selenium 兼容入口：serve --cdp 或 serve --webdriver。

- **技术生态**：Blood / JavaScript / Playwright / Puppeteer / Selenium / MCP
- **上手参考**：Node 环境下可直接运行 npx -y @context-dot-dev/blood-browser html example.com；也可使用提供的 install.sh 或 Windows install.ps1 安装后执行 blood-browser html example.com。
- **适合人群**：适合需要轻量浏览器自动化、网页抓取或 AI 代理浏览的开发者。建议重点看自研渲染/调度原理、Benchmark 复现脚本，以及与 Chromium 在重型站点上的实际差异。
- **客观备注**：发布版对 Linux x64 需 AVX2、Arm64 需 Armv8.2 dot-product，部分低配 Arm 设备不支持；性能表现依赖页面负载，重型站点优势会缩小。

---

## 7天新星 #5 · [User-fpj/-NSFW-AI-Image-Video-Generator](https://github.com/User-fpj/-NSFW-AI-Image-Video-Generator) · `连续上榜`

⭐ 2,614 · 7天新星 · 未知语言 · 未标注 License

**定位：** 一个 AI 伴侣与 NSFW 图像/视频生成平台的 2026 评测与对比站点，帮助用户按功能、价格、隐私与输出质量挑选服务。

该仓库并非生成模型本身，而是一个面向 AI 伴侣、NSFW 对话及 AI 图像/视频生成平台的评测与比较站点。README 说明其内容涵盖功能、定价、输出质量、隐私控制与限制，并引导用户到 aicompaniondesk.com 查看完整指南。适合想了解或比较这类服务的用户，实际生成能力取决于所选第三方平台。

**核心能力与机制：**
- 对比 AI 伴侣、NSFW 聊天及图像/视频生成平台的功能与定价
- 整理输出质量、隐私控制与使用限制等评测维度
- 提供 2026 年评测与完整指南入口，指向 aicompaniondesk.com

- **技术生态**：AI 聊天机器人 / AI 图像生成 / AI 视频生成 / 平台评测 / 内容比较
- **上手参考**：README 未提供安装或运行命令；可访问仓库所列的 aicompaniondesk.com 查看完整评测与指南。
- **适合人群**：适合正在比较 AI 伴侣与 NSFW 图像/视频生成服务的用户；建议重点看评测维度、价格与隐私说明，并核对所选平台的实际条款与输出表现。
- **客观备注**：内容涉及 NSFW 与成人向服务，需注意平台合规、年龄限制与隐私风险；仓库未标注许可证，具体功能与费用取决于第三方平台。

---

## 7天新星 #6 · [LiteLoaderCC/LiteloaderCC](https://github.com/LiteLoaderCC/LiteloaderCC) · `新上榜`

⭐ 2,474 · 7天新星 · JavaScript · Other

**定位：** 面向 Claude Desktop 的开源桌面插件框架，内置 Anti Check 面板，用于查看并规避 Claude 设备检查与数据上报。

LiteLoaderCC 是一个给 Claude Desktop 装插件的轻量加载器，通过独立安装器注入并管理插件，日常使用登录页或设置里的 LiteLoaderCC 面板。内置 liteloader-home 提供入口、版本更新与隐私开关，Anti Check 展示设备检查项和本机取值，Network Inspector 查看桌面端网络请求，DevTools on F12 打开开发者工具。首次启动会自动关闭 Claude Code 使用统计、错误报告、满意度调查、/feedback 等非必要联网功能，并停用自动更新和远程控制；这些设置写入 ~/.claude/settings.json，可在面板逐项改回。README 还披露了 Claude 桌面端上报的键鼠计数、时区、区域格式、国家代码、语言列表等字段，以及检测 7890 端口代理的做法，并称 20.3155.2 已移除 umber-finch 设备检查模块。

**核心能力与机制：**
- 提供插件加载器与安装器，可一键注入或恢复，并实时查看运行日志。
- Anti Check 面板展示设备检查项和本机取值，默认只显示原始值。
- Network Inspector 查看桌面端发出的网络请求，DevTools on F12 打开开发者工具。
- 首次启动自动关闭使用统计、错误报告、满意度调查、/feedback 等非必要联网，并停用自动更新和远程控制。

- **技术生态**：JavaScript / Claude Desktop / 插件框架 / 安装器 / Anti Check / Network Inspector
- **上手参考**：从 GitHub Releases 下载最新版，支持 Windows / macOS（Intel 与 Apple 芯片）/ Linux（Ubuntu、Debian）。安装器独立窗口，用于查看安装状态和日志；安装后登录页点「设置 LiteLoaderCC 插件」，已登录则在 Claude 设置里找「LiteLoaderCC」，用面板查看检查项、管理插件并检查更新。
- **适合人群**：适合关心 Claude Desktop 隐私、设备检查与网络上报的用户，以及想开发自定义插件的开发者。进仓库可重点看安装器说明、Anti Check 文档、插件开发文档与插件列表，并核对 README 披露的上报字段和版本核验记录。
- **客观备注**：依赖 Claude Desktop 版本与桌面平台适配，升级可能失效；规避检查可能违反服务条款，账号风险自担，且 README 提到社区代币推广，需注意其非中立与投资风险。

---

## 7天新星 #7 · [canaone-ca/canada-one](https://github.com/canaone-ca/canada-one) · `新上榜`

⭐ 1,960 · 7天新星 · JavaScript · CC-BY-4.0

**定位：** 面向新移民与在加居民的英俄双语本地生活指南，集成九个迷你应用，覆盖住房、就业、交通、医疗与分类广告，离线可用。

Canada One 帮助刚到加拿大或计划移民的人按省份顺序完成第一周清单，并用英语或俄语查询住房、工作、本地服务与新闻。它提供分类广告、俄语商家目录、八城城市指南、多伦多地图与公交/电梯/天气信息等功能，界面面向普通用户，可在演示中无需登录或安装使用；部分数据为示例，当前真实列表与活动需访问官网。

**核心能力与机制：**
- 分类广告涵盖工作、住房、汽车、物品与服务，支持俄语或英语搜索，并按城市和价格筛选。
- 免费广告最多可上传6张照片，且上线前会经过审核。
- 提供多伦多医生、药房和医院的电话号码及通话脚本，以及公交站点、线路状态、电梯和附近信息。
- 1.2.0 支持将喜欢的事件导出为日历文件或 CSV，并可打印省份清单或导出进度 CSV。

- **技术生态**：JavaScript / 离线优先 / 英俄双语 / 分类广告 / 城市指南 / Web 演示
- **上手参考**：打开 Canada One 演示，选择省份并勾选任务即可体验；无需登录或安装。当前列表与活动请访问 canaone.ca，演示使用示例数据。
- **适合人群**：适合刚到加拿大、计划移民或帮助家人朋友了解本地生活的人。建议重点看省份清单、分类广告与多伦多实用指南的说明，并注意演示数据与真实服务的区别。
- **客观备注**：演示使用示例数据，真实列表与活动需访问官网；广告需审核，部分功能可能依赖在线服务或特定城市信息。

---

## 7天新星 #8 · [rysana-os/ftlc](https://github.com/rysana-os/ftlc) · `新上榜`

⭐ 1,919 · 7天新星 · C++ · Other

**定位：** FTLC 是一个 C/C++ 编译器，支持 C23 和 C++23，零依赖、默认优化并直接生成机器码，适合需要快速构建静态可执行文件的开发者。

FTLC 是一个自带运行时和库的 C23/C++23 编译器，主打快速编译与直接生成机器码。它默认开启优化，并利用所有 CPU 核心并行编译；支持 x86-64 Linux（支持最好）、arm64 Linux、macOS、Windows 和 WebAssembly（WASI），并能生成零依赖静态可执行文件。诊断信息带自动修复和内置 lint，另有 JSON 输出便于工具集成；插件可在编译器内部以原生速度运行代码，让查询、语法、schema 或脚本在进入优化前变成已检查的 C++，运行时无额外开销。

**核心能力与机制：**
- 支持 C23 和 C++23，拥有自己的运行时和库，并直接生成机器码。
- 默认优化且使用所有 CPU 核心并行编译，目标是快速构建。
- 零依赖，可生成静态可执行文件，覆盖 x86-64 Linux、arm64 Linux、macOS、Windows 和 WebAssembly WASI。
- 诊断清晰，提供自动修复、内置 lint 和 JSON 输出，便于工具集成。

- **技术生态**：C++ / C23 / C++23 / 编译器 / 静态可执行文件 / WebAssembly WASI
- **上手参考**：可通过 curl -fsSL https://ftlc.sh | bash 安装；当前发布提供 x86-64（2013+）Linux 以及实验性的 arm64 Linux、Apple silicon macOS 和 x86-64 Windows 二进制，其他平台可从源码构建。
- **适合人群**：适合关注 C/C++ 编译器、静态发布和编译期插件的开发者。建议重点看文档中的快速开始、插件机制，以及与 GCC/Clang 在真实项目与大量程序测试表现上的差异。
- **客观备注**：二进制平台支持仍有实验性与覆盖限制；许可为 MIT 并附运行时例外，部分数学例程来自 LLVM/Arm 并遵循 Apache 2.0 及 LLVM 例外。

---

## 7天新星 #9 · [everettjf/PocketNT](https://github.com/everettjf/PocketNT) · `新上榜`

⭐ 1,731 · 7天新星 · C++ · GPL-3.0

**定位：** 在 Android 上无虚拟机运行 Windows 程序：ARM64 原生执行，x64/32 位 x86 借用 Windows 11 for Arm 的 Prism 翻译，提供用户态 NT 内核。

PocketNT 是一个用户模式 NT 内核，把未修改的 Windows 程序和微软 DLL 加载进普通 Android 进程：ARM64 代码直接在手机 CPU 上运行，系统调用由 PocketNT 响应；x64 与 32 位 x86 则通过 Windows 11 for Arm 的 Prism 翻译运行。无需虚拟机，程序以 Android 窗口形式出现，支持自定义开始菜单、任务栏、窗口切换、共享剪贴板与文件驱动，并提供 Direct3D 11（经 Vulkan）等图形与 Android 音频。当前仅在 Pixel 10 Pro 上测试，年轻且兼容性有限。

**核心能力与机制：**
- 用户模式 NT 内核：将未修改的 Windows 程序与微软 DLL 装入普通 Android 进程，ARM64 直接在手机 CPU 上运行并响应系统调用。
- 无虚拟机运行 x64 与 32 位 x86 程序：借用 Windows 11 for Arm 的 Prism 翻译，并支持 Direct3D 11 经 Vulkan 走 GPU、Direct3D 9/12 走处理器。
- Android 集成：自定义 Start 菜单与搜索、任务栏、窗口切换、通知区，共享 Android 剪贴板，并把手机文件挂为驱动。
- 已验证运行 Edge、Firefox、VS Code、LibreOffice、VLC、Python、Node.js、Git、7-Zip 等；支持 .NET 10/.NET Framework 4.8、PowerShell、Electron、WebView2、MSI 安装程序与 cmd/System32 控制台工具。

- **技术生态**：C++ / Android / ARM64 / Vulkan / Direct3D 11 / Prism
- **上手参考**：README 未给出具体安装命令；可访问 pocketnt.com 或 GitHub 下载/安装 Android 应用，在应用内下载 Windows 并运行程序。当前仅在 Pixel 10 Pro 上测试，建议先查看 docs/programs.md 与已知限制。
- **适合人群**：适合想在 Android 上运行 Windows 桌面程序、且能接受早期兼容性与单设备测试的开发者/爱好者。进仓库可重点看 docs/programs.md（可运行程序）、docs/roadmap.md（限制与路线）以及安全与未支持项说明，并对照 x64/32 位与 ARM64 原生的性能与兼容性。
- **客观备注**：项目年轻，许多程序可能无法启动；仅测试于 Pixel 10 Pro，未支持 Store 打包应用、打印、AAC 声音及 Windows 防火墙/任务计划程序，且内部不强制 Windows 安全边界。

---
