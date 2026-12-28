# GitHub 每日趋势总榜 · 2026-12-28

> 数据来源：GitHub 每日趋势 13 + 每周趋势 10 + 7天新星 7（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 21,022 · 今日 +1,579 · Python · MIT

**定位：** 一款用 AI 聚合 RSS、Hacker News、Reddit、Telegram 等多源信息，按个人偏好打分、去重并生成中英双语每日新闻简报的工具。

Horizon 把分散在信息流、论坛和时间线上的好文章收集起来，经过评分、阈值过滤、话题去重与配额平衡，再按“处理配置文件”补充背景、讨论与要点，生成可定制的 Markdown 简报。它支持 CLI 运行完整流程，也可通过 MCP 让 AI 助手调用单个阶段；结果可发布到 GitHub Pages，或推送到邮件、微信和 Webhook。核心差异在于可为技术、财经、AI 创作者等内容定义不同的评分标准与输出结构。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、Bluesky、GitHub、OpenBB、GDELT 等多种来源，可按来源或候选列表绑定配置文件。
- 用户可自定义 0–10 评分标准与单项分数阈值，并按配置文件合并同一话题的重复报道。
- 摘要、背景、解决方案或要点可通过普通 Markdown 提示词和 JSON 区块定义，便于按内容类型调整输出结构。
- 可设定总简报长度及类别或配置文件配额，避免单一热点挤占其他兴趣内容。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可参考仓库配置文档与 MCP 集成文档，按说明配置来源与处理配置文件后运行。
- **适合人群**：适合希望把多源信息聚合成个性化每日简报的开发者、研究者和信息爱好者；建议重点看配置指南、处理配置文件文档，以及来源接入与 MCP 集成部分。
- **客观备注**：依赖多种外部数据源与 AI 处理，部分来源可能需第三方服务或登录/凭据，简报质量与成本受配置影响。

---

## 每日趋势 #2 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `连续上榜`

⭐ 8,982 · 今日 +770 · Python · MIT

**定位：** 面向游戏开发者的 AI 技能包，用自然语言生成 2D 像素角色、动作、地图与可玩 HTML 游戏，适配 Claude Code、Codex、Grok、Antigravity。

Agent Sprite Forge 是一套可安装到 AI 编码工具中的 agent skills，能把“生成一个角色/动作/地图”这类请求转成 2D 游戏素材：由图像模型设计关键帧并补全中间动作，再把单张画图拆成 32 面与部件，支持八方向行走等。运行形态主要是 CLI 插件/技能安装，配合已登录的 Codex、Grok 或 Antigravity CLI 执行；Claude Code 能指挥但不能绘画，需与会绘画的模型配合。成品可输出单文件 HTML 游戏，含 HD-2D 战斗、侧视滚动和带风水光照的地图。

**核心能力与机制：**
- 用文字描述动作，图像模型设计关键绘制与中间帧，无需视频剪辑或骨架。
- 单张角色可生成 32 面与多个部件，支持旋转、光照和破碎等效果。
- 支持八方向小角色，用于俯视地图中的站立与行走。
- 可生成单文件 HTML 游戏，包含 HD-2D 战斗、侧视滚动及带风、水、灯光的地图。

- **技术生态**：Python / NumPy / Pillow / SciPy / Claude Code / Codex / Grok / Antigravity CLI
- **上手参考**：在 Claude Code 中用插件命令添加并安装 agent-sprite-forge，再 pip 安装 numpy、Pillow、scipy；或在 Codex/Grok/Antigravity 克隆仓库、pip 安装 requirements 并运行 tools/install_skills.py 指定 --host。新会话中描述需求即可；部分功能需 ffmpeg 5.1+ 或 Blender 4.2+。
- **适合人群**：适合想用 AI 快速制作像素精灵、动作与原型游戏的开发者和艺术爱好者。建议重点看 docs/which-ai.md 比较各 AI 能力与弱点，以及 docs/tools.md 的依赖与限制；README 示例为单次运行，不构成排名。
- **客观备注**：依赖所用 AI CLI 的订阅或配额，部分功能需 ffmpeg/Blender；README 标注单次运行结果不构成排名，且浏览器版尚在构想中。

---

## 每日趋势 #3 · [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) · `新上榜`

⭐ 126,686 · 今日 +1,913 · Python · MIT

**定位：** 让 AI Agent 读取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书等平台内容的免费 CLI 工具，面向开发者与 Agent 用户，解决通用搜索难获取登录后内容与视频字幕的问题。

Agent Reach 是一个面向 AI Agent 的互联网内容读取与搜索工具，核心是把分散平台的数据接入 Agent，让它用自然语言查询小红书、B站、YouTube、Reddit、GitHub、V2EX、雪球等内容，而不只是拿到搜索标题。开源版在本地运行，支持 14 个渠道：默认渠道无需额外账号即可使用，部分渠道需登录或 API Key；字幕、语音转文字等功能依赖登录态或 Groq/OpenAI 等密钥。它可安装进 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等支持 MCP 或执行本地命令的 Agent，也提供免安装的云端 MCP 版本。

**核心能力与机制：**
- 开源版覆盖 14 个渠道，默认渠道装好即可用，支持搜索、读帖子/评论、仓库与 Issue、视频信息及字幕等操作。
- 本地版只读不发帖，登录态保留在本机，不上传、不读取密码库；云端版则完全不碰用户平台账号。
- 支持接入 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等 Agent，云端版还支持 Grok、ChatGPT、Claude、Manus、Perplexity Computer 等通过远程 MCP 或连接器接入。
- 提供免费开源版与按量计费的云端版；云端版只在调用成功时扣费，空结果、报错及 24 小时缓存复用免费。

- **技术生态**：Python / CLI / MCP / Claude Code / GitHub / MIT
- **上手参考**：可把“帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md”发给 Agent 完成安装与升级；也可按 README 免费本地安装步骤操作，或使用云端版并配置远程 MCP 地址 https://agent-reach.ai/mcp/ 及 OAuth 授权。
- **适合人群**：适合希望让编程 Agent 读取社交平台、视频字幕、GitHub 讨论等内容的开发者；建议重点看 14 个渠道的登录/API 要求、默认与可选渠道区别，以及开源版与云端版在覆盖面、费用和隐私上的差异。
- **客观备注**：开源版部分渠道需登录或 API Key，实验性渠道可能因反爬失效；云端版按量计费，且平台访问与账号要求可能随变化。

---

## 每日趋势 #4 · [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · `连续上榜`

⭐ 8,057 · 今日 +675 · Python · MIT

**定位：** 面向 LinkedIn 运营者的 Claude Code/Codex 技能包，12 个技能帮你写帖子、评论与回复，并在发布前等待人工确认。

这是一个面向 LinkedIn 内容营销的 Claude Code 与 Codex 技能集合，包含 12 个可在终端中调用的技能，用于撰写贴文、评论和回复，模拟你的语气，去除 AI 常见痕迹，并在发布前等待你批准。主要运行形态是 Claude Code/Codex 插件或技能，也可通过 Claude Desktop、OpenClaw、Hermes Agent 或通用 skills CLI 加载；README 还提到可读取帖子/评论/互动者数据并执行发布操作，但具体接入依赖所列库与账号/平台能力。

**核心能力与机制：**
- 12 个技能覆盖写 LinkedIn 帖子、打造受欢迎的评论、分析信息流并建立发布节奏。
- 以“你的语气”起草内容，并主动去除 AI 常见表达，减少机械感。
- 设计为先起草、再等待你批准，避免未经确认就发布到 LinkedIn。
- 提供 Claude Code、Codex、Claude Desktop、OpenClaw、Hermes Agent 等多种安装与加载方式。

- **技术生态**：Python / Claude Code / Codex / Claude Desktop / OpenClaw / Hermes Agent
- **上手参考**：Claude Code 可在终端执行 `/plugin marketplace add sergebulaev/linkedin-skills` 并 `/plugin install linkedin-skills@linkedin-skills`；也可克隆仓库到工作目录让技能自动加载。Codex 则用 `codex plugin marketplace add sergebulaev/linkedin-skills` 后 `codex plugin add linkedin-skills@linkedin-skills`。
- **适合人群**：适合经常在 LinkedIn 发布内容、希望用 AI 辅助写作但又不想完全自动发布的开发者或营销人员。建议重点看 12 个技能的 SKILL.md 说明、发布审批流程，以及与 X/Instagram/YouTube 等同团队技能包的差异。
- **客观备注**：依赖 Claude/Codex 等付费计划或平台能力，技能与插件可能需要特定计划和代码执行；实际发布与数据读取还需对应账号、API 或集成配置。

---

## 每日趋势 #5 · [google/or-tools](https://github.com/google/or-tools) · `连续上榜`

⭐ 15,956 · 今日 +649 · C++ · Apache-2.0

**定位：** Google 开源的组合优化求解器套件，提供 CP-SAT、线性规划、路由与图算法，面向运筹与优化问题的开发者。

OR-Tools 是 Google 开发的组合优化软件套件，用于求解排班、路由、装箱、背包、TSP/VRP、流与分配等问题。它以 C++ 核心实现，并提供 Python、C#、Java 封装；内含 CP 与 CP-SAT 约束求解器、Glop 与 PDLP 线性规划求解器，以及 MPSolver/MathOpt 对其他商业或开源求解器的封装，也包含装箱、集合覆盖、背包、TSP/VRP 和图算法。通常以库/SDK 形式集成到应用中，配合示例与文档使用。

**核心能力与机制：**
- 提供 CP 与 CP-SAT 两种约束编程求解器，适合约束和组合优化建模。
- 提供 Glop 与 PDLP 两个线性规划求解器，分别为单纯形法和一阶方法。
- 封装多种商业和开源混合整数求解器，通过 MPSolver 与 MathOpt 使用。
- 内置装箱、集合覆盖、背包、TSP/VRP 及最短路径、最大流、最小费用流、线性分配等图算法。

- **技术生态**：C++ / Python / C# / Java / CMake / Bazel
- **上手参考**：README 未给出可直接运行的安装命令，仅说明安装与快速开始文档位于 developers.google.com/optimization/introduction/installing 与 get_started，并提供 CMake、Bazel 及旧版 Make 源码构建方式。
- **适合人群**：适合需要用代码求解运筹、调度、路由和组合优化问题的开发者与研究者。建议重点看开发者教程、线性/约束求解器示例，以及 MPSolver/MathOpt 与其他求解器的对接文档。
- **客观备注**：部分求解能力依赖其他商业或开源求解器；源码构建需 CMake/Bazel 等工具链，且 README 未说明具体性能与许可证细节。

---

## 每日趋势 #6 · [opendatalab/MinerU](https://github.com/opendatalab/MinerU) · `连续上榜`

⭐ 87,180 · 今日 +963 · Python · Other

**定位：** MinerU 能把 PDF、扫描件和 Office 文档转成 LLM 友好的 Markdown 或结构化 JSON，适合 Agent 批量读取、抽取表格公式并保留页码与块级引用。

MinerU 面向文档解析与 AI 工作流，处理 PDF、图片和 Office 文件，包含 OCR、布局分析、公式与表格提取，并输出 Markdown 或结构化 JSON。新版 4.5 提供 flash/basic/standard/advanced 多档解析，支持超高、超宽和折叠文档，自动校正扫描件和照片的倾斜与透视失真；CLI 可直接转换，库模式还可启动 Doclib 服务做索引与检索。Web 端可在线试用，也可本地运行，核心包已精简，WebUI 拆为可选包。

**核心能力与机制：**
- 支持超高、超宽和折叠文档，并自动校正扫描与照片中的倾斜、透视变形。
- 在 OmniDocBench 1.6 得 95.71，并在 Real5-OmniDocBench 得 95.07、Wild-OmniDocBench 得 91.85。
- Basic 档模型体积更小、解析更快：默认 base 包在 Windows/Linux ONNX GPU 上约快 3 倍，Mac Torch GPU 约快 2 倍，ONNX CPU 约快 1.3 倍以上。
- 可导出完整 Markdown 或 middle_json 结构化 JSON，并支持分段读取长文档、引用原始页或块。

- **技术生态**：Python / PDF / OCR / 布局分析 / ONNX / Markdown/JSON
- **上手参考**：可先用网页 demo 试用；本地使用可安装 MinerU 并运行 `mineru-kit parse report.pdf -o report.md` 导出 Markdown，或用 `-f middle_json -o report.json` 导出结构化 JSON。首次运行可能下载模型。
- **适合人群**：适合需要批量解析 PDF、扫描件和 Office 文档、并供 LLM/Agent 读取的开发者。建议重点看 4.x 解析档位指南、CLI 与 Doclib 文档，以及 OmniDocBench/Real5/Wild 等基准测试与实际文档对比。
- **客观备注**：依赖模型下载与计算资源，解析速度和成本随文档复杂度、档位与硬件变化；在线服务可能受限，且上传文档前需注意隐私与远程服务策略。

---

## 每日趋势 #7 · [google-gemini/demolab](https://github.com/google-gemini/demolab) · `连续上榜`

⭐ 11,297 · 今日 +504 · JavaScript · Apache-2.0

**定位：** Gemini 团队维护的技能库，提供深度研究、前端设计、视觉演示等可复用提示与脚本，供 AI 编码代理在具体任务中调用。

DemoLab 收集 Gemini 团队设计与构建应用、网页和交互演示所用的技能（skills）：轻量开放技术，只在任务需要时给编码代理提供创作、设计与工作流指导，避免提示词臃肿。仓库含 deep-research（并行子代理检索、核验来源并合成带引用报告）、gemini-frontend-design（网页/应用布局、配色、排版、图像、文案与动效）、nano-banana-parallax（用 Gemini Nano Banana 3 透明度与 Node.js+sharp RGBA 管线做滚动驱动 4K 多平面 2.5D 视差站点，并用 Playwright 做像素对比 QA）、research-visuals（把研究证据转为 HTML/SVG 图表、示意图、插画与地图，保留原生表格）。主要以技能/插件形式分发，配合 Vercel skills CLI、Context7、AGY CLI 或 Claude Code 等安装使用。

**核心能力与机制：**
- deep-research 用并行子代理独立检索、核验一手来源并综合生成带引用报告；README 称在数百次盲评中，Gemini 4 评审更偏好该技能输出超过 90%。
- gemini-frontend-design 覆盖开屏、布局、配色、排版、自定义图像、文案与动效；README 称评估中用户偏好该技能生成设计 67%，并优于常见第三方前端设计技能 75%。
- nano-banana-parallax 结合 Nano Banana 3 原生透明度、Node.js 与 sharp RGBA 管线，构建滚动驱动 4K 多平面 2.5D 视差叙事站点，并用 Playwright 做像素对比 QA。
- research-visuals 把 deep-research 证据转为 HTML/SVG 图表、硬件/解剖剖面图、插画与地图，保留原生表格；README 称 40 课题盲评中与 deep-research 单独及 Mermaid 图比较，胜率 97.5%。

- **技术生态**：JavaScript / Node.js / sharp / Playwright / HTML/SVG / Gemini Nano Banana 3
- **上手参考**：可用 Vercel skills CLI 单装或批量安装，例如 npx skills add google-gemini/demolab --skill deep-research；也可用 npx ctx7 skills install /google-gemini/demolab deep-research，或对 Antigravity 运行 agy plugin install https://github.com/google-gemini/demolab。
- **适合人群**：适合使用 AI 编码代理做研究、网页设计或视觉演示的开发者与团队；建议重点看四个技能的目录、安装与评估说明，并对比实际任务中是否提升输出质量。
- **客观备注**：依赖 Gemini 模型及特定技能/CLI 环境；README 所列评估与胜率来自其测试，实际效果可能随模型、任务与代理配置变化。

---

## 每日趋势 #8 · [openai/whisper](https://github.com/openai/whisper) · `新上榜`

⭐ 116,282 · 今日 +204 · Python · MIT

**定位：** OpenAI 的通用语音识别模型，支持多语言转写、语音翻译与语言识别，适合离线或批量音频处理。

Whisper 是一个基于 Transformer 的序列到序列语音模型，用大规模多样音频数据联合训练多项任务：多语言语音识别、语音翻译、口语语言识别和语音活动检测。这些任务以特殊 token 指定，解码器统一预测，一个模型可替代传统流水线中的多个环节。提供 tiny 到 large 及 turbo 等多个尺寸，英文专用模型通常表现更好；可通过命令行或 Python 库使用，需 ffmpeg 处理音频。

**核心能力与机制：**
- 单模型同时支持多语言语音识别、语音翻译和语言识别，用特殊 token 指定任务与分类目标。
- 提供 tiny、base、small、medium、large、turbo 等尺寸，参数量约 39M 至 1550M，按显存与速度权衡选择。
- 英文专用 .en 模型在英文场景通常更准，尤其 tiny.en 和 base.en；README 称相对速度在 A100 上实测。
- 可通过 pip 安装 openai-whisper 或直接安装仓库，并用命令行或 Python 调用，依赖 ffmpeg 读取音频。

- **技术生态**：Python / PyTorch / Transformer / tiktoken / ffmpeg / Whisper 模型
- **上手参考**：安装：pip install -U openai-whisper；系统需安装 ffmpeg（如 sudo apt install ffmpeg 或 brew install ffmpeg）。README 还提到可用 git+https://github.com/openai/whisper.git 安装最新提交。
- **适合人群**：适合需要多语言语音转写、翻译或语言识别的开发者与研究者。建议重点看模型尺寸与显存/速度表、.en 模型差异，以及命令行与 Python 使用方式，并结合自身硬件与语言测试。
- **客观备注**：不同模型显存需求从约 1GB 到 10GB不等，推理速度与准确率受语言、说话速度和硬件影响；需安装 ffmpeg，部分平台可能需 Rust 环境支持 tiktoken。

---

## 每日趋势 #9 · [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) · `新上榜`

⭐ 1,153 · 今日 +227 · Python · MIT

**定位：** 基于补丁 Chromium 的本地优先反指纹浏览器，为多账号运营与 AI Agent 提供隔离浏览器配置。

Moltskin 是一个本地优先、MIT 开源的反指纹浏览器，基于补丁后的 Chromium 159 构建。每个窗口使用独立的 profile 目录，拥有各自一致的硬件/操作系统指纹、Cookie 和代理，既可用于可视化多账号操作，也可作为 Antigravity、Claude Code、Codex、Cursor 和 Playwright 的隔离浏览器。其核心是通过 C++ 补丁实现指纹隔离，并配合代理池、FastAPI 本地守护进程、SQLite 存储和 MCP/CLI 控制，适合需要多环境隔离的自动化与多账号场景。

**核心能力与机制：**
- 基于 Chromium 159.0.8154.113 并应用 10 组 C++ 补丁，提供每窗口的 OS/GPU/屏幕/字体/Canvas/WebAudio 指纹配置，并含 WebRTC 泄露防护。
- 支持直接粘贴 SOCKS5/HTTP(S) 链接、curl 命令、Clash/Mihomo listeners YAML 或端口范围，并可配置预代理链、动态 IP 轮换和出口 IP 重复警告。
- 内置原生 Chrome 翻译，通过地址栏和右键全页翻译，结果缓存在本地 SQLite，并按各窗口代理路由且不修改 navigator.language 或 Accept-Language。
- 提供批量代理/标签/启动/缓存工具、扩展自动挂载、本地加密凭据 Vault 与 2FA TOTP 自动填充，以及多窗口同步和 Excel/CSV/AdsPower/BitBrowser 导入。

- **技术生态**：Python / Chromium 159 / C++ 补丁 / FastAPI / SQLite WAL / MCP
- **上手参考**：README 提供 v1.0.20 的 macOS arm64 .dmg、Windows x64 安装包/便携版和 Linux x86_64 .deb 等下载；也可克隆仓库并按 docs/AI_QUICKSTART.md 安装预构建内核与后台守护进程，再配置隔离浏览器 profile。
- **适合人群**：适合需要多账号隔离、代理配置或 AI Agent 浏览器自动化的开发者与运营者。建议重点看 C++ 指纹补丁、代理/预代理链、MCP 与 CLI 文档，以及与 AdsPower/BitBrowser 本地 API 兼容的测试。
- **客观备注**：依赖代理与网络环境，多账号合规性与目标平台规则需自行负责；补丁 Chromium 与平台版本可能带来维护、兼容或签名/分发风险。

---

## 每日趋势 #10 · [HeyPuter/everything](https://github.com/HeyPuter/everything) · `新上榜`

⭐ 14,468 · 今日 +1,529 · JavaScript · MIT

**定位：** 一个开源 mono-repo，逐一重建 Office、Photoshop、AutoCAD 等商业软件的免费替代品，面向希望用开源工具替代专有软件的用户。

Everything Project 旨在从零重建并开源世界各地的软件，覆盖 Office、协作、创作、工程、生产力、财务、业务等多个类别，每个应用都标注对应的商业软件替代品。仓库是包含全部应用与工具的 mono-repo，用户可在 src 下选择应用目录安装运行；README 未说明各应用的具体技术实现、数据存储或云端/本地架构，仅给出统一的 Node.js 22.12+ 启动流程。

**核心能力与机制：**
- 覆盖 Office、协作、创作、工程、生产力、财务、业务等多个类别的应用清单，并列出对应商业软件替代品。
- 包含电子表格、文档、演示、白板、PDF、笔记、记录、AI 网站构建等 Office 类工具。
- 包含会议、团队聊天、邮件、联系人、日历、签名等协作工具，以及照片、视频、矢量、音频、音乐、3D 创作工具。
- 包含 CAD、参数化设计、电路、建筑设计等工程工具，以及任务、项目、Wiki、时间跟踪、调查等生产力工具。

- **技术生态**：JavaScript / Node.js 22.12+ / npm / mono-repo / 开源 Web/应用工具
- **上手参考**：需要 Node.js 22.12 或更新；克隆仓库后进入 src/[app-name]，运行 npm install 再运行 npm run dev 启动指定应用。
- **适合人群**：适合关注开源软件替代、办公创作工程工具与 mono-repo 项目的开发者；建议重点看各应用目录的源码、README 与功能成熟度，并对比其与商业软件的实际能力。
- **客观备注**：README 未披露各应用的功能完整度、性能、数据隐私与商业 API 依赖，迁移前需自行验证兼容性与成熟度。

---

## 每日趋势 #11 · [agegr/pi-web](https://github.com/agegr/pi-web) · `连续上榜`

⭐ 9,518 · 今日 +200 · TypeScript · MIT

**定位：** Pi Web 是 pi 编码代理的本地浏览器界面，面向开发者，可在浏览器中会话、模型、项目文件与 Git 工作树一体化操作。

Pi Web 是 pi 编码代理的本地浏览器 UI，复用 pi 的本地配置与会话文件，可在浏览器中浏览/恢复/重命名/导出/删除对话、执行代理轮次、配置模型与资源，并查看项目文件。它支持按项目分组会话、两种分支方式、引用其他会话历史、上传与预览文件、查看 Git 差异、切换 Git worktree，以及网页端配置 provider 登录/API 密钥、模型、插件与技能。运行形态为本地 Web 服务（默认 127.0.0.1:30141），也提供桌面应用与 npm 命令。

**核心能力与机制：**
- 会话工作区按项目分组，支持浏览、恢复、重命名、导出、删除，并显示运行状态、上下文用量、成本与压缩细节。
- 可在会话内编辑分支或从旧消息新建独立会话；输入 # 可引用其他会话的有限历史作为上下文。
- 可浏览上传项目文件、查看 Git 差异、预览源码/Markdown/图片/音频/PDF/DOCX 并自动刷新；侧边可切换 Git worktree。
- 网页端可管理 provider 登录与 API 密钥、模型与模型测试、插件包和技能；界面支持多种语言。

- **技术生态**：TypeScript / Node.js 22.19.0+ / npm / Web UI/PWA / Git worktrees / pi coding agent
- **上手参考**：Node.js 22.19.0 或更新；运行 npx @agegr/pi-web@latest，若浏览器未自动打开，访问 http://127.0.0.1:30141。也可全局安装后执行 pi-web，或使用桌面应用。
- **适合人群**：适合希望在浏览器中管理 pi 编码代理会话、模型配置与项目的开发者。建议重点看会话/分支、Git worktree 与网页配置相关文档，并对比其与终端 pi 的文件与会话兼容性。
- **客观备注**：依赖本地 pi 配置与会话文件，默认仅绑定 127.0.0.1；启用密码或反向代理等需按配置注意安全与网络访问。

---

## 每日趋势 #12 · [lusor-ai/lusor](https://github.com/lusor-ai/lusor) · `新上榜`

⭐ 1,739 · 今日 +58 · TypeScript · MIT

**定位：** 让 AI 代理操作真实 iPhone 与 Android 设备：本地 CLI、MCP 或 SDK 驱动实机、云手机，替代模拟器测试真实 App 场景。

Lusor 面向需要让 Claude、ChatGPT、Cursor、Codex 等 AI 代理操作真实手机 App 的开发者与测试者：它提供本地 CLI（Android 走 Wi-Fi/USB adb 或模拟器，iPhone 走 Mac+Xcode 的 WebDriverAgent 隧道、USB iproxy 或模拟器）、远程 MCP 服务与 @lusor/sdk/npx lusor-ai，并内置基于 Pi 运行时的 InteractEngine，连接确定性 phone.* 脚本与 AI 兜底，配合 { ref, seq } 快照引用；也可接入 Playwright/CDP 操作 Android Chrome。云端 Lusor Phone 提供托管 Android 设备，需账号与套餐。

**核心能力与机制：**
- 用真实 iOS/Android 设备而非模拟器操作 App，支持本地实机与 Lusor 云手机两种形态。
- AI 代理可自然交互，流程已知时用确定性 phone.* 脚本，屏幕变化时回退 AI 代理。
- AndroidWorld 实测：2026-11-09 生产构建得 116/116（Mobilerun 评分）与 114/116（Google 原评分），中位 48.2 秒/任务、模型成本 $2.95；开源 CLI/本地运行器未经该基准。
- 提供 screen 抓取为 Markdown、设备列表、可选 --record 录制（recording.mp4 与 steps.json）等本地能力。

- **技术生态**：TypeScript / Node.js / npx / Android adb（Wi-Fi、USB、Emulator） / iOS WebDriverAgent / iproxy / Xcode / Model Context Protocol (MCP) / Pi 编码代理运行时
- **上手参考**：无需账号可本地运行：执行 npx lusor-ai devices 查看已连接设备与 iPhone WDA 运行器，再用 npx lusor-ai scrape app://settings --formats markdown 读取屏幕；Android 需 adb connect/无线调试或 USB，iPhone 需 Mac+Xcode 并配置 --wda-url、iproxy 或模拟器。
- **适合人群**：适合需要 AI 代理真机测试、自动化或操作手机 App 的开发者与 QA；建议重点看架构/InteractEngine 说明、AndroidWorld 结果页与本地 CLI 文档，并对比模拟器与真实设备差异。
- **客观备注**：云手机需 Lusor 账号与套餐（Android 每台 $40/月）；iPhone 本地使用依赖 Mac/Xcode 与 WDA/隧道配置；开源 CLI/本地运行器未经 AndroidWorld 基准，录制与部分功能可能需额外配置。

---

## 每日趋势 #13 · [NVIDIA/warp](https://github.com/NVIDIA/warp) · `新上榜`

⭐ 8,075 · 今日 +230 · Python · Apache-2.0

**定位：** NVIDIA Warp 是一个 Python 框架，能把普通 Python 函数 JIT 编译为 CPU/GPU 内核，用于加速仿真、机器人与机器学习。

Warp 让开发者用常规 Python 编写函数，通过 JIT 编译生成高效 GPU/CPU 内核，适合大规模物理仿真、机器人与几何处理。它内置丰富原语，内核可微分，可接入 PyTorch、JAX、Paddle 等机器学习流程；典型用法是用 wp.kernel 定义计算、wp.launch 启动，示例中一万万粒子引力模拟即可在 GPU 上运行。安装用 pip install warp-lang，需 Python 3.11+，CUDA 加速需 NVIDIA R580+ 驱动及 Turing 或更新 GPU。

**核心能力与机制：**
- 将普通 Python 函数 JIT 编译为 CPU 或 GPU 可执行的高效内核代码，无需手写 CUDA。
- 提供物理仿真、机器人、几何处理等丰富原语，覆盖模拟与计算常见任务。
- 内核可微分，可接入 PyTorch、JAX、Paddle 等机器学习管线，支持可微分仿真。
- README 示例展示 100 万粒子引力吸引模拟，100 步迭代后输出位置，体现大规模并行能力。

- **技术生态**：Python / CUDA / JIT 编译 / PyTorch / JAX / Paddle
- **上手参考**：pip install warp-lang（需 Python 3.11+）；CUDA 加速需 NVIDIA R580+ 驱动及 Turing 或更新 GPU。可用 pip install "warp-lang[examples]" 安装示例与 USD 相关依赖。
- **适合人群**：适合需要 GPU 加速的仿真、机器人与机器学习开发者，尤其想用 Python 编写可微分并行计算。建议重点看安装与 CUDA 兼容性文档、JIT 内核与 wp.launch 示例，以及可微分模拟教程。
- **客观备注**：CUDA 加速依赖 NVIDIA 硬件与较新驱动，macOS 仅支持 CPU 执行；部分示例需 CUDA 设备，且依赖 CUDA 版本与平台适配。

---

## 每周趋势 #1 · [google/GNM](https://github.com/google/GNM) · `连续上榜`

⭐ 10,592 · 本周 +6,797 · Python · Apache-2.0

**定位：** Google 开源的 3D 人体参数化模型生态，提供高保真头部模型与单目图像/视频拟合推理，面向计算机视觉与图形开发者。

GNM（Generative aNthropometric Model）旨在构建最准确、完整的 3D 参数化人体模型，基于 3D 形变模型（3DMM）思路，用统计模型表示人体几何与外观。当前开放部分包括 GNM Shape（含 GNM Head 头部/面部模型，支持皮肤、眼球、牙齿、舌头等可控参数与语义采样，以及 GNM Body 预览的全身/头部/手部统一模型）与 GNM Head Prediction（把无约束 RGB 图像和单目视频拟合/重建为表达性 3D 头部网格）。代码库为 Python，形状模型库支持 NumPy、JAX、PyTorch、TensorFlow 多后端，预测与渲染依赖 Mitsuba 等；以 Apache 2.0 许可开源。

**核心能力与机制：**
- GNM Head 是高保真人类头部统计 3D 模型，覆盖头部/面部几何，并可控皮肤、眼球、牙齿、舌头等参数。
- GNM Body 预览提供统一全身、头部和手部几何，解耦骨架与软组织身份、面部表情与关节姿态。
- GNM Head Prediction 可将无约束 RGB 图像与单目视频转换为表达性 3D GNM Head 网格。
- GNM Shape 支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端，便于不同流程集成。

- **技术生态**：Python / 3D Morphable Models (3DMM) / Parametric statistical human models / NumPy / JAX / PyTorch
- **上手参考**：需 Python 3.12+（测试过 3.12/3.13），先创建并激活虚拟环境；GNM Prediction 使用 Mitsuba 渲染，默认 CPU 后端需 LLVM（NVIDIA CUDA 可选 GPU 后端），并需 ffmpeg；具体安装命令以 README 安装节为准。
- **适合人群**：适合做 3D 人体/头部重建、数字人、计算机视觉与图形算法的开发者或研究者。建议重点看 GNM Shape 模型参数与采样、GNM Head Prediction 的拟合/推理流程，以及多框架后端与渲染依赖的配置。
- **客观备注**：GNM Body 仅为预览；预测/渲染依赖 Mitsuba、LLVM、ffmpeg 等外部组件，安装与平台配置可能较复杂；具体性能与精度以 README 与技术报告为准。

---

## 每周趋势 #2 · [openhackai/OpenHack](https://github.com/openhackai/OpenHack) · `连续上榜`

⭐ 6,221 · 本周 +3,707 · TypeScript · AGPL-3.0

**定位：** 一款本地 AI 安全扫描器，连接 AI 服务商后可对代码库或授权 Web 目标进行漏洞审查，结果在浏览器仪表盘或终端查看。

OpenHack 是一个本地运行的 AI 安全扫描工具：先连接 AI 提供商，再选择代码项目或正在运行的 Web 目标。源码扫描会映射代码库、分阶段审查、挑战候选发现并判断证据，确认后的问题附带可自行运行的 PoC；渗透测试则在 Docker 沙箱中测试授权 Web 应用，每个发现由独立 agent 复现并编写运行 PoC。无需账号，扫描、发现与设置保存在本地，AI 提供商只会收到所需源码片段或审查请求。

**核心能力与机制：**
- 源码扫描先映射代码库，再用聚合审查轮次审查，并对候选发现挑战证据以确认问题
- 确认发现附带可自行运行的 PoC，便于复现和验证漏洞
- 渗透测试在 Docker 沙箱中测试授权 Web 应用，并用独立 agent 复现每个发现、编写运行 PoC
- 提供浏览器仪表盘和终端 CLI，扫描、发现与设置保存在本地，无需账号

- **技术生态**：TypeScript / AI 提供商/LLM / Docker / 浏览器仪表盘 / 终端 CLI / AGPL-3.0
- **上手参考**：在 macOS、Linux 或 WSL 2 执行 curl -fsSL https://install.openhack.com | sh 安装；随后运行 openhack，浏览器会打开 http://127.0.0.1:6969 引导连接提供商、选择模型与项目并开始扫描；也可在项目中运行 openhack scan。渗透测试需要 Docker。
- **适合人群**：适合安全研究、开发者和需要本地代码/授权 Web 安全审查的团队；进仓库可重点看源码扫描与渗透测试的工作流、PoC 生成以及 benchmark 说明，并注意 AI 提供商费用与 Docker 依赖。
- **客观备注**：依赖外部 AI 提供商，源码片段或审查请求会发给该服务商，可能产生 API 费用；渗透测试需 Docker，且仅支持授权目标。

---

## 每周趋势 #3 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 14,377 · 本周 +8,024 · TypeScript · MIT

**定位：** 面向编码代理的电影化启动片与动画设计技能：用自然语言需求生成可编辑的 Remotion 动画代码，并配套渲染与审查工具。

Cinetic Studio 是一个给编码代理用的动画设计技能：你提供发布片、功能演示或产品更新的创作 brief，代理负责写脚本、设计画面、配乐剪辑并检查导出，最终交付成片以及可修改的源码。项目以 Remotion 为核心，支持代码驱动的镜头、字体路径弯曲、逐词配时和动态字幕等能力；安装后可通过 Codex/Claude Code 插件或 skills 目录使用，也可在本地用 Python/FFmpeg 工具渲染与预览。

**核心能力与机制：**
- 代理可根据发布、功能演示或解说需求撰写脚本、制作动画、配乐剪辑并检查导出，输出成片和可编辑源码。
- 3.1 支持把动态镜头嵌入文字、沿路径弯曲字形，并按语音逐词调整时间，适合强调语气与节奏。
- 提供 Remotion 动画项目、分镜/剪辑参考、逐帧 Canvas 导出及 Python/FFmpeg 本地工具，便于复现和修改。
- 示例可改单词颜色或内容后重新渲染，便于快速试验配色、文字跳跃与墨水扩散等效果。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex 插件与 Skills / Python 3.10+ / FFmpeg（libx264/ffprobe） / numpy / scipy / skia-python / uharfbuzz / opencv-python-headless
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio 安装；或按 README 复制 skills/cinetic-studio 目录。也可用 Codex/Claude Code 插件命令安装，并按需安装 Python 渲染依赖。
- **适合人群**：适合需要代码驱动产品宣传片、演示动画或解释视频的开发者与创作团队。建议重点看 Cinetic Studio 技能说明、Remotion 套件、编辑/剪辑示例及本地渲染工具文档，先用短片验证流程。
- **客观备注**：依赖编码代理、Remotion/渲染环境与音频素材，本地渲染可能较耗时；具体功能与平台支持以 README 和安装说明为准。

---

## 每周趋势 #5 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `连续上榜`

⭐ 12,963 · 本周 +2,004 · C++ · MIT

**定位：** 面向 AI 训练与推理的高性能分布式文件系统，利用 SSD 与 RDMA 提供共享存储，兼容常用文件接口。

3FS（Fire-Flyer File System）为 AI 训练和推理设计的分布式文件系统，通过聚合数千块 SSD 与数百个存储节点的网络带宽，提供无需关心数据位置的共享存储层。它采用去中心化架构，基于 CRAQ 实现强一致性，元数据服务无状态并可由事务型 KV 存储（如 FoundationDB）支撑；同时提供 FUSE、USRBIO（用户态环形 I/O）以及原生文件系统和 blob 客户端，应用无需学习新存储 API。vnext 分支新增纠删码（EC）与专用 KVCache 客户端，后者通过 chunk API 直接访问存储服务，替代以往把 KVCache 存为普通文件的方式。

**核心能力与机制：**
- 去中心化架构汇聚大量 SSD 与存储节点网络带宽，应用以位置无关方式访问存储资源。
- 用 CRAQ 链式复制实现强一致性，配合无状态元数据服务与事务型 KV 存储，简化应用逻辑。
- 提供 FUSE、USRBIO 以及原生文件系统/blob 客户端，支持挂载使用或直接访问。
- 面向推理的 KVCache 服务可替代 DRAM 缓存，容量更大；vnext 提供直接走 chunk API 的专用客户端。

- **技术生态**：C++ / RDMA / SSD / FUSE / USRBIO / FoundationDB
- **上手参考**：克隆仓库后执行 git submodule update --init --recursive 初始化子模块；目标主机需 x86_64 的 SSE4.2/AVX2，或 ARM64 的 ARMv8-A 并含 LSE。README 还提供 Docker 构建环境等安装说明。
- **适合人群**：适合构建大规模训练数据准备、数据加载、检查点保存或推理 KVCache 的基础设施团队。建议重点看 vnext 的 EC 与 KVCache 客户端文档、Chunk Engine、Blob KV 客户端，以及 USRBIO fio 基准测试，评估集群规模与硬件需求。
- **客观备注**：需部署 RDMA 网络与大量 SSD 等硬件，性能数据依赖特定生产集群；KVCache 服务与专用客户端增加运维复杂度，具体功能以分支和版本为准。

---

## 每周趋势 #6 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 13,914 · 本周 +7,331 · Python · MIT

**定位：** 一款能把任意网站逆向为类型化 API 客户端的 CLI 工具，面向无官方 API 的开发者，自动分析页面请求并生成可验证的客户端代码。

rae（reverse-api-engineer）针对“网站没有可用 API”的场景：你可以自己浏览页面，也可以让 Agent 代为操作，工具会读取页面背后的网络请求，生成你指定语言的类型化 API 客户端，并运行校验确认可用。它可在本机运行，接入 Claude Code、Codex、Cursor、OpenCode、Copilot 等你已用的 Agent 工作流；默认会隐藏模型可见的凭据，并提供 purge 清理保存的录制与对话。

**核心能力与机制：**
- 读取网页背后的网络请求，反推出网站交互对应的接口调用，而不是手写爬虫或逆向工程。
- 生成你指定语言的类型化 API 客户端，并检查是否真正可用，减少“生成了但跑不通”的问题。
- 可配合 Claude Code、Codex、Cursor、OpenCode、Copilot 等已有 Agent 使用，运行在本地机器上。
- 默认隐藏可识别凭据，避免密钥泄露给模型；提供 purge 清理保存的录制与对话。

- **技术生态**：Python / CLI 工具 / Claude Code / Codex / Cursor / OpenCode
- **上手参考**：可用 uv 安装：uv tool install reverse-api-engineer，然后运行 reverse-api-engineer 启动；具体交互以 README 说明为准。
- **适合人群**：适合经常面对无官方 API 的网站、想用 Agent 自动生成 API 客户端的开发者。建议重点看其请求分析与客户端校验流程，以及与 Claude Code/Codex 等 Agent 的集成方式。
- **客观备注**：依赖第三方 Agent 与网站前端/网络请求变化，逆向结果可能随站点调整失效；需注意凭据与录制数据的清理。

---

## 每周趋势 #7 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 14,906 · 本周 +3,474 · Rust · MIT

**定位：** 一款开源、本地优先的 AI 笔记本，专为会议设计：无需机器人加入通话，能在本地转录并用 SQLite 保存笔记。

anarlog 是一个开源 AI 笔记本，面向会议记录：它不向通话加入机器人，而是监听设备音频，可在本机转写，并把笔记保存在本地 SQLite 数据库中。它定位为 Granola 的开源替代，强调隐私与 BYOK（自带密钥），并提供 macOS、Windows、Linux 的桌面安装方式（Windows/Linux 处于 beta）。README 提到实时设备端转写需要支持的 Apple Silicon Mac；内置 Whisper 模型也可在 Apple Silicon、Windows 和 Linux（x86-64 需支持 AVX2、FMA、F16C、BMI2 的 CPU）上批量转写，Intel Mac 需用本地转写服务器或自选提供商。

**核心能力与机制：**
- 无需机器人加入会议，直接监听设备音频来记录会议，避免占用通话参与者名额。
- 支持本地转写：Soniqo/Apple Speech 需 Apple Silicon；内置 Whisper 模型可在 Apple Silicon、Windows、Linux 上批量处理。
- 笔记与数据存于本地 SQLite，配合 BYOK 让用户自行选择/管理模型密钥，强调本地优先与隐私。
- 用 Rust + GPUI 构建原生桌面应用，提供 macOS/Windows/Linux 安装渠道（后两者为 beta）。

- **技术生态**：Rust / GPUI / SQLite / Whisper / macOS / Windows / Linux / BYOK
- **上手参考**：macOS 15+ 可执行 `brew install --cask anarlog`；Windows 10/11 x64 先装 VC++ 运行时再用 winget 安装（beta）；Linux 按 Debian/Ubuntu APT、Arch PKGBUILD 或 AppImage 等方式安装（beta），也可从 anarlog.so/download 获取。
- **适合人群**：适合重视会议隐私、不想在通话里加机器人、并希望本地保存笔记的用户。进仓库可重点看桌面安装/平台兼容文档、转写后端（Apple Speech/Soniqo/Whisper）与 BYOK 配置，以及 Windows/Linux beta 的实际表现。
- **客观备注**：Windows/Linux 仍为 beta，平台与安装适配可能不稳定；实时转写依赖 Apple Silicon，Intel Mac 需额外本地服务器或提供商，可能涉及 API 成本。

---

## 每周趋势 #8 · [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) · `连续上榜`

⭐ 55,449 · 本周 +2,930 · Python · MIT

**定位：** 一个含 4,009+ 可安装 AI 代理技能的库，面向 Claude Code、Codex、Cursor 等编码代理，提供可复用的任务流程。

AAS 把可复用的代理技能整理成每个 SKILL.md 文件，覆盖从审查拉取请求到规划数据库迁移等任务，代理可按任务重复使用。AAS Core 增加本地目录发现、由代理自主选择技能、栈校验和计划预览，支持 CLI、MCP 和插件，适合在 Codex、Claude Code、Cursor、Gemini CLI 等工具中使用；应用与恢复仍处实验阶段。

**核心能力与机制：**
- 提供 4,009+ 可安装技能，每个 SKILL.md 定义代理处理特定任务的可重复方法。
- AAS Core 支持本地目录发现、代理自主选择、栈校验和计划预览。
- 可通过 GitHub CLI 安装单个技能并固定到发布版本，也可通过 MCP 只读访问完整目录。
- 兼容 Codex、Claude Code、Cursor、Gemini CLI、GitHub Copilot、Antigravity、Kiro、OpenCode 等工具。

- **技术生态**：Python / SKILL.md / MCP / CLI / GitHub CLI / Claude Code / Codex / Cursor / Gemini CLI
- **上手参考**：README 提到可用 GitHub CLI 安装单个技能并固定到发布版本；也可运行 AAS Core 并连接 Codex 或 Claude Code。具体安装命令未在提供的节选中给出。
- **适合人群**：适合使用上述 AI 编码代理、希望复用大量代理工作流的开发者。建议重点看 AAS Core 的本地 MCP 设置与信任边界、技能选择与计划预览文档，以及稳定技能清单。
- **客观备注**：AAS Core 的应用与恢复仍为实验功能；npm 发布已永久禁用，自动更新检查默认关闭，更新需批准。

---

## 每周趋势 #9 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `连续上榜`

⭐ 44,300 · 本周 +3,217 · Python · MIT

**定位：** 面向个人与量化研究者的交易 Agent，用自然语言描述策略，接入回测、论文交易与基本面研究，帮助验证投资假设。

Vibe-Trading 是一个个人交易 Agent 项目，主打“一命令”赋能 Agent 完成交易相关任务。它把自然语言下的投资逻辑转成可检查的交易规则，并连接历史数据回测、模拟执行与论文交易，支持基本面与量化研究：从财报、业绩电话会等材料提取信号，生成或评估因子、训练预测模型，再把策略版本带入回测与模拟环境。运行形态以 Agent/CLI 式工作流为主，并提供 API/MCP 接口便于集成；README 还展示了银行模拟等玩具场景。核心差异在于把研究、回测与执行模拟串成可追溯闭环，而不只是聊天式荐股。

**核心能力与机制：**
- 用自然语言描述投资逻辑，生成并编辑交易规则，检查每只股票为何被选中。
- 用当时可得的历史指数成员与经济数据回测，尝试复现已公开策略并测试新因子。
- 支持从回测到论文交易：共享资金、净重叠订单、模拟执行约束并核对持仓、现金、费用与收益。
- 基本面研究可跨季报与业绩电话会提问，追溯答案到原文，并挑战投资假设。

- **技术生态**：Python / LLM / MCP / 多 Agent / 回测 / 论文交易
- **上手参考**：README 节选未给出明确安装命令或启动步骤；可先查看仓库 Quick Start / Docs 与示例，按其中环境与依赖配置后运行。
- **适合人群**：适合量化交易、金融研究与 AI Agent 爱好者，尤其想把自然语言策略落到回测与模拟执行。建议重点看 Quick Start、回测/论文交易文档、数据时点与前视偏差检查，以及 API/MCP 集成方式。
- **客观备注**：依赖历史数据与市场模拟，回测结果不代表真实收益；论文交易与执行约束可能受数据、费用与平台支持限制，需注意数据时点与前视偏差。

---

## 每周趋势 #10 · [mlflow/mlflow](https://github.com/mlflow/mlflow) · `连续上榜`

⭐ 30,631 · 本周 +1,320 · Python · Apache-2.0

**定位：** 面向 Agent、LLM 与 ML 模型的开源 AI 工程平台，提供追踪、评估、提示管理与 AI 网关，帮助团队调试、监控并优化生产应用。

MLflow 是一个开源 AI 工程平台，覆盖 LLM 应用与 Agent 的可观测性、系统评估、提示版本与优化，以及统一的 AI Gateway；同时也支持传统机器学习的实验跟踪、模型评估与模型注册。它可自托管，常通过本地 MLflow 服务器加 SDK 自动记录调用与指标的形式使用，界面用于查看追踪与结果，适合需要统一管理 AI 生命周期的团队。

**核心能力与机制：**
- 基于 OpenTelemetry 捕获 LLM 应用和 Agent 的完整追踪，支持多种 LLM 提供商与 agent 框架，并可监控生产质量、成本与安全。
- 提供 50+ 种内置评估指标与 LLM 评判者，也可定义自定义指标，用于跟踪质量变化并捕捉回归。
- 支持提示的版本化、测试与部署并保留完整 lineage，还能用算法自动优化提示以提升性能。
- AI Gateway 提供 OpenAI 兼容接口，支持路由、限流、fallback、凭据管理、护栏与 A/B 测试流量拆分，以控制成本和模型访问。

- **技术生态**：Python / TypeScript/JavaScript / Java / OpenTelemetry / MCP / Docker/Kubernetes
- **上手参考**：可用 `uvx mlflow server` 启动本地服务器，再在代码中设置 tracking 地址并调用 `mlflow.openai.autolog()`，运行应用后访问 http://localhost:5000 查看追踪与指标；也可使用 README 提供的 setup wizard 引导接入。
- **适合人群**：适合正在开发或上线 LLM/Agent 应用、需要统一追踪与评估的团队，以及希望自托管 AI 工程平台的组织。建议重点看 GenAI 追踪、评估、提示注册与 AI Gateway 的文档，并结合自建场景做对比测试。
- **客观备注**：主要依赖云服务或自建基础设施与多种外部模型/框架集成；自托管与网关配置、成本控制可能需要额外运维，具体能力以版本和部署方式为准。

---

## 每周趋势 #11 · [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) · `连续上榜`

⭐ 102,652 · 本周 +2,940 · Python · AGPL-3.0

**定位：** 一款用单张照片即可实时换脸和生成视频深度伪造的 Python 工具，面向内容创作者与演示者。

Deep-Live-Cam 是一个基于 Python 的实时面部交换与视频深度伪造工具，只需一张目标脸部图片即可通过摄像头或视频进行换脸。README 显示它提供简单界面，支持预览、实时直播、图片与视频导出，并包含额外功能如额头遮挡调整、嘴部遮挡保留、多人同时换脸等。手动安装需要 Python、pip、git、ffmpeg 以及部分 Windows 运行库，还需手动下载模型文件；也提供面向不同硬件的预构建版本。

**核心能力与机制：**
- 核心流程是选择一张脸、选择摄像头，直接按 live 开始实时换脸。
- 提供面部遮挡调整，如额头遮挡可保留目标发线和额头，0% 保持原换脸、100% 到眉毛处淡入。
- 支持 Mouth Mask 保留原始嘴部动作，以及 Face Mapping 让多个主体同时使用不同脸。
- 可处理实时摄像头、图片和视频导出，并附带内容检查以阻止裸露、图形敏感等内容。

- **技术生态**：Python / pip / git / ffmpeg / ONNX 模型 / Windows / macOS / Linux
- **上手参考**：README 的手动安装要求 Python 3.11-3.14（推荐 3.14）、pip、git、ffmpeg 及 Windows 运行库；克隆仓库后，将 gfpgan-1024.onnx 与 inswapper_128_fp16.onnx 放入 models 目录，再用 venv 安装 requirements.txt。README 也提示新手可考虑预构建快速启动版本。
- **适合人群**：适合对实时换脸、内容创作或本地深度伪造工具感兴趣的开发者和创作者。建议重点看手动安装与模型依赖、界面功能说明，以及 README 关于合法使用、内容检查和预构建版本的说明。
- **客观备注**：深度伪造易被滥用，README 要求使用真人脸前取得同意并标注输出；依赖外部模型与 ffmpeg，且手动安装需要技术能力。

---

## 7天新星 #1 · [fursonek/smooth](https://github.com/fursonek/smooth) · `连续上榜`

⭐ 8,733 · 7天新星 · Rust · GPL-3.0

**定位：** 一款用 Rust 编写的 Windows 11 系统外壳，替代任务栏、开始菜单、Alt+Tab 和快速设置，提供浮动玻璃条与居中药丸面板。

Smooth 是一个原生 Windows 11 程序，接管任务栏、开始菜单、Alt+Tab 和快速设置。界面由 Windows 自身的合成器绘制，无浏览器引擎、无后台服务、无账号。底部或顶部的浮动条上可放置应用、日期天气、内存、网络、GitHub 活动等岛屿，可拖拽重排；中间药丸显示音乐、定时、通知等，点击展开家庭面板，含播放器、剪贴板、待办、日历等。另有 Win+V 剪贴板、截图临时悬浮、启动搜索和实时窗口切换。

**核心能力与机制：**
- 任务栏被一个可拖拽重排的玻璃浮动条取代，支持每屏显示、自动隐藏，并随触摸/悬停做交互反馈。
- 居中药丸汇聚音乐、定时、下日程、通知、音量、麦克风/摄像头等状态，点击变为家庭面板。
- 家庭面板含带拖动的播放器、复制历史/拖放文件、待办、日历，并支持用自然语言添加日程。
- Win+V 剪贴板可搜索文本、链接、颜色、文件和图片，Enter 直接插入；Alt+Tab 支持实时预览、过滤、数字跳转和关闭。

- **技术生态**：Rust / Windows 11 / Windows 合成器/DirectComposition / CLI（smooth --try） / GitHub 活动集成 / AI 计划限额集成
- **上手参考**：从 GitHub Releases 下载并运行 Smooth；可用 `smooth --try` 让它与原任务栏并存试用，初始不会更改系统设置。
- **适合人群**：适合想替换 Windows 11 任务栏/开始菜单/切换器并注重自定义与触控交互的用户。早期 0.6 版本，建议先用 --try 试用，重点看任务栏兼容性、隐藏/显示行为、AI 限额数据来源及各平台/设置项文档。
- **客观备注**：版本 0.6 早期，任务栏兼容与稳定性可能有粗糙边缘；依赖 Windows 11 及部分第三方程序/文件提供 AI 限额数据，功能覆盖受限。

---

## 7天新星 #2 · [yetone/alma](https://github.com/yetone/alma) · `连续上榜`

⭐ 6,888 · 7天新星 · Go · MIT

**定位：** Alma 是 herdr 的 AI agent 桌面与移动 GUI 客户端，把 Claude Code、Codex、pi 等 agent 统一成聊天界面，并支持手机远程交互。

Alma 是一个 AI agent harness 及 herdr 的 GUI 客户端，面向 macOS、Windows、Linux、iPhone 与 Android。它把多个 Claude Code、Codex、pi agent 显示为聊天，并提示哪个需要你，便于在电脑或手机上回答。它还自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地记忆。桌面端为 Go + Mygo 原生窗口；headless Node 后端 alma-server 提供 REST/WebSocket、SQLite、AI SDK、channels、relay 与 push，server-go 为 Go 端口并运行 Node 子进程；iOS 与 Android 为原生应用，relay-server 提供端到端加密中继。

**核心能力与机制：**
- 把 Claude Code、Codex 和 pi agent 统一显示为聊天，并提示哪个需要用户处理。
- 支持在电脑或手机上回答 agent，连接手机与桌面需要端到端加密 relay。
- 自带 agent，支持主流模型提供商、skills、MCP、内置浏览器和本地记忆。
- 提供 macOS、Windows、Linux 安装包，以及 Android APK 与 iPhone TestFlight 测试版。

- **技术生态**：Go / Node.js / TypeScript / React Native? no / SQLite / SwiftUI
- **上手参考**：README 未给出直接运行命令，仅提供下载地址 alma.now 的 macOS、Windows、Linux 安装包、Android APK 与 iPhone TestFlight 测试版；无需构建。若从源码构建，需 Go、Node.js 22+、pnpm 10，执行 pnpm install、pnpm build:server，再进入 desktop-native 运行 go run .。
- **适合人群**：适合使用 Claude Code、Codex 或 pi 并希望统一管理多个 agent、能在手机上处理任务的开发者。建议重点看 herdr 集成、alma-server 的 REST/WebSocket 与 SQLite 架构、relay E2E 以及各平台原生客户端实现。
- **客观备注**：README 未明确说明商业 API 依赖、许可证限制或平台成熟度；移动端含 TestFlight 测试版与 Android APK，需自行确认分发与安全要求。

---

## 7天新星 #3 · [21ar/open-ui](https://github.com/21ar/open-ui) · `连续上榜`

⭐ 5,474 · 7天新星 · Python · 未标注 License

**定位：** 一个收集 2400+ 款真实 App 交互与动效的设计库，面向设计师和 AI 代理，帮助从录屏和 DESIGN.md 复用交互模式。

Open UI 汇集了 500+ 款真实产品中的 2400+ 条 UI 交互与动效，覆盖点击、滑动、拖拽等触发方式。每个条目配有交互录屏和 DESIGN.md 设计指南，说明触发条件、固定元素和过渡收敛方式，便于开发者按现有组件与设计 token 改造成交互。仓库提供在线画廊、按 App 浏览、标签检索、Shots/App Sites/Motion 分类，以及 AI 代理可读取的 AI.md 和 guides/index.json，适合设计与开发参考，也可直接交给 AI 代理分析示例并生成适配方案。

**核心能力与机制：**
- 收录 2400+ 条真实 App 交互，来自 500+ 款产品，覆盖 tap、swipe、drag 等常见手势与界面响应。
- 每个交互提供录屏和 DESIGN.md，记录触发、锚定元素及过渡收敛，便于复用到既有组件与设计 token。
- 提供在线画廊、App 目录、标签检索及 Shots、App Sites、Motion 等分类，便于按场景查找。
- 提供 AI.md 与 guides/index.json，支持 AI 代理读取示例、分析交互并生成适配方案。

- **技术生态**：Python / GitHub / DESIGN.md / AI.md / guides/index.json / 在线画廊
- **上手参考**：打开 https://github.com/21ar/open-ui 或 https://openui.lol/ 浏览画廊；可阅读 AI.md 和 guides/index.json，让 AI 代理查找示例并学习 DESIGN.md，再按现有组件与设计 token 适配。
- **适合人群**：适合需要参考真实交互与动效的设计师、前端开发者及使用 AI 代理构建 UI 的团队。建议重点看 AI.md、guides/index.json、DESIGN.md 示例及 Shots/App Sites/Motion 分类，比较真实录屏与实现差异。
- **客观备注**：主要是设计参考与文档库，未标注许可证；具体实现代码、许可条款和商业使用限制需自行确认仓库与相关文件。

---

## 7天新星 #4 · [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) · `连续上榜`

⭐ 4,587 · 7天新星 · C · MIT

**定位：** 用代码写电影的创作工具，把3D建模、路径追踪、模拟、2D合成、剪辑和音频混音整合到一个Blood代码库里，编译成单个原生可执行文件。

Bloodshot 面向想用代码而非点击多个应用制作电影的创作者，把3D建模与纹理、路径追踪与着色、模拟与特效、2D动画与合成、编辑与导出、声音与混音合并到一个代码库。每个电影编译成约5MB的原生二进制，依赖系统框架（macOS）或wgpu-native、FFmpeg与系统媒体/字体库（Linux、Windows），并可选用OIDN降噪。每一帧独立渲染、输出确定，可预览、校验或跨机器任意顺序拆分渲染，得到相同像素与音频。提供CLI与project命令，支持检查帧、选取像素、检索API、测量与QA、以--set调整类型化参数而无需重编译。

**核心能力与机制：**
- 用代码构建网格与纹理：支持车削、扫掠、移植、样条、细分、并行稀疏SDF雕刻与布尔运算（最高1024³），并可烘焙16位程序化PBR纹理与HDR环境，或导入导出glTF/GLB。
- 路径追踪与着色：Apple Silicon上用MetalRT硬件加速，Linux CPU/WGSL支持；含OpenPBR材质、色散、次表面散射、湿度、毛发纤维、物理相机（景深与快门运动模糊）、AgX/OCIO胶片评级及可选Open Image Denoise。
- 模拟与特效：流体、溅射、浅水与湿膜、火与烟、断裂、毛发修剪、程序化树与植被、粒子、电弧，以及带口型同步视音的角色绑定。
- 2D动画与合成：动态排版、独立图层、遮罩与遮蔽、平面与点跟踪、自定义GPU着色器及线性EXR底片。

- **技术生态**：Blood / C / CLI / MetalRT / wgpu-native / FFmpeg
- **上手参考**：macOS arm64或Linux x86_64可运行安装脚本：curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh；或用brew install anomalyco/tap/bloodshot；Arch可yay -S bloodshot-bin。源码构建需运行./scripts/bloodshot setup与./scripts/bloodshot build celadon，再用./target/celadon --still target/cup.png --at f57渲染单帧。
- **适合人群**：适合用代码制作3D/2D电影、需要可复现帧与批量渲染的创作者及Agent开发者。进仓库可重点看first-film指南、示例电影（celadon、copper_relay）与CLI/QA文档，并对比确定性渲染与导出流程。
- **客观备注**：版本0.1.0，早期且会频繁变更，1.0前不保证向后兼容；仅面向Blood 0.0.23，Windows x64为实验性，构建与依赖配置较复杂。

---

## 7天新星 #5 · [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · `新上榜`

⭐ 3,295 · 7天新星 · JavaScript · MIT

**定位：** 一个用 Blood 从零编写的 26 MB 无头浏览器，单文件提供 HTML、Markdown、截图、Playwright、Puppeteer、Selenium 与 MCP 能力，面向爬取与自动化。

它不内置 Chromium，而是从零用 Blood 语言实现一个无头浏览器，通过单个约 26 MB 的可执行文件提供浏览器内核与 CLI。典型流程是运行页面 JavaScript 后输出完整 HTML、纯文本、链接或 JSON，也可截图、生成 PDF，并用 extract 按指定规则抽取数据。运行形态以命令行工具为主，同时可启动 CDP/WebDriver 服务兼容现有脚本，或内置 MCP 供 AI 代理调用。与无头 Chromium 相比，其自述在内存、启动时间和体积上更小，但重负载站点差距会缩小。

**核心能力与机制：**
- 用 Blood 从零编写无头浏览器，单文件约 26 MB，无需内置 Chromium、浏览器驱动或额外安装。
- 支持运行页面 JavaScript 后导出 HTML、文本、链接或 JSON，并可截图、生成 PDF。
- 提供 extract 按 JSON 规范抽取指定数据，以及 eval 在页面执行 JavaScript。
- 可通过 serve 启动 CDP/WebDriver/HTTP 服务，让 Playwright、Puppeteer、Selenium 或任意语言脚本连接。

- **技术生态**：Blood / JavaScript / MCP / Playwright / Puppeteer / Selenium
- **上手参考**：Windows x64 可下载并运行 install.ps1 -AddToPath，然后执行 blood-browser html example.com；Linux/macOS 可执行 curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh 后新开终端使用。也可用 npx -y @context-dot-dev/blood-browser html example.com。
- **适合人群**：适合需要轻量无头浏览器、爬取或自动化浏览的开发者，以及希望让 AI 代理浏览的团队。建议重点看自带基准测试的运行脚本、CDP/WebDriver/MCP 接入文档，并在真实重负载站点验证性能与兼容性。
- **客观备注**：发布版对平台有约束：Windows 需 AVX2，Linux 需 x64+AVX2 或 Arm64+Armv8.2 并满足 glibc 版本，部分 Arm64 设备不支持；性能数据为自述基准，重负载站点优势会缩小。

---

## 7天新星 #6 · [arezoumarita2-spec/ai-image-video-generators-no-filter](https://github.com/arezoumarita2-spec/ai-image-video-generators-no-filter) · `连续上榜`

⭐ 2,961 · 7天新星 · 未知语言 · 未标注 License

**定位：** 一个对比 AI 图像与视频生成工具的指南仓库，提供可下载的测评表格和可重复的测试方法，帮助用户按质量、一致性与成本横向选型。

该仓库不托管任何生成模型，只聚焦工具选型与成本评估：它给出一套可复现的测试方案，用同一虚构成人角色、相同宽高比和相同尝试次数，分别测图像、编辑一致性与五秒视频，检查细节、身份和构图是否保持。配套 comparison.csv 可在表格中记录每次尝试、付费重试、升级与导出费用，并按“每个可用输出成本”“成功率”和“每可用秒成本”计算。README 还提醒：无过滤标签不代表一定具备特定功能或能绕过服务内容规则，购买前需核对免费额度是否覆盖导出、未使用额度是否过期以及取消后文件是否仍可访问。

**核心能力与机制：**
- 提供 downloadable comparison worksheet（comparison.csv）和 repeatable test，便于按同一条件比较不同图像与视频生成工具。
- 测试覆盖肖像生成、只改围巾的编辑一致性，以及将原图动画成五秒视频并检查首中末帧身份与构图变化。
- 用成本/可用输出、成功率和成本/可用秒量化比较，并要求记录付费重试、升级与导出费用，避免重复计算同一套餐费用。
- 明确说明无过滤标签不保证特定功能或能覆盖提供商内容规则，并提示仅使用有权限的素材。

- **技术生态**：comparison.csv / spreadsheet / AI image generators / AI video generators / affiliate links
- **上手参考**：打开仓库中的 comparison.csv，用表格软件查看或替换示例行；按 README 的同一角色、相同宽高比和相同尝试次数进行测试，再记录费用与可用输出，按公式计算成本与成功率。
- **适合人群**：适合正在比较免费或在线 AI 图像/视频生成工具、关注成本与输出一致性的用户。进仓库可重点看 comparison.csv 的字段与 README 的测试方法、成本公式，以及 aicompanionexplorer.com 的评测与 methodology 页面。
- **客观备注**：仓库不提供生成模型，主要依赖外部服务与 affiliate 链接，可能产生佣金；无过滤标签不代表可绕过提供商内容规则，且测试需人工执行并可能产生 API/订阅/导出费用。

---

## 7天新星 #7 · [User-fpj/-NSFW-AI-Image-Video-Generator](https://github.com/User-fpj/-NSFW-AI-Image-Video-Generator) · `新上榜`

⭐ 2,611 · 7天新星 · 未知语言 · 未标注 License

**定位：** 一个面向 AI 伴侣、NSFW 聊天与图像/视频生成平台的 2026 评测与对比网站，帮助用户按功能、价格、隐私与限制选服务。

该仓库并非生成模型本身，而是一个内容导向的评测与比较站点，聚焦 AI 伴侣、NSFW 聊天，以及 AI 图像与视频生成平台。README 显示其内容包括功能、价格、输出质量、隐私控制和限制等维度，并引导读者到 aicompaniondesk.com 查看完整指南。从描述看，它更像第三方平台信息汇总与选购参考，而不是可直接运行的生成工具。

**核心能力与机制：**
- 比较 AI 伴侣、NSFW 聊天及图像/视频生成平台，覆盖功能与价格差异
- 评估输出质量、隐私控制和使用限制，帮助用户筛选服务
- 提供 2026 年评测与对比内容，并链接完整指南站点

- **技术生态**：AI 图像生成 / AI 视频生成 / AI 聊天/伴侣 / 评测与比较 / Web 指南
- **适合人群**：适合正在比较 AI 伴侣与 NSFW 生成平台、希望先了解功能价格与限制的用户。建议重点看其评测维度、平台对比表及完整指南，并自行核对服务条款与隐私政策。
- **客观备注**：内容涉及 NSFW 与成人向服务，需注意平台合规、年龄限制与隐私风险；仓库未提供可运行代码或明确许可，信息可能随服务变化。

---
