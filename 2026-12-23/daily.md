# GitHub 每日趋势总榜 · 2026-12-23

> 数据来源：GitHub 每日趋势 20 + 每周趋势 10（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · `新上榜`

⭐ 8,739 · 今日 +2,518 · Python · Apache-2.0

**定位：** NVIDIA 实验性计算机使用 Agent 工具包，通过 CLI 在隔离沙箱中运行桌面、浏览器与终端任务，并支持多机并行与行为审计。

NOCA 面向安全研究与评估，用于让 AI Agent 在隔离目标机器上操作桌面、浏览器和终端。CLI（Go）负责创建与管理目标 VM（Multipass 或 SSH 机器）及 OpenShell 沙箱，路由模型请求并监控任务；Python Agent 在沙箱内规划、执行并评估结果，通过 HTTPS 调用目标机器上的屏幕、浏览器与终端服务。模型凭据由 CLI 路由器保留在沙箱外，任务状态与执行事件可记录、审查和批准，适合多机并行实验。

**核心能力与机制：**
- CLI 可创建与管理目标 VM 和 OpenShell 沙箱，路由模型请求，并启动、监控任务。
- Agent 提供计算机、浏览器与终端工具，在 OpenShell 沙箱内进行规划、工具执行与结果评估。
- 目标机上的 HTTPS 服务控制屏幕、浏览器和终端，Agent 通过会话访问，沙箱与目标机器分离。
- 记录任务状态与执行事件，支持查看日志、响应输入请求、审查工具批准并控制执行。

- **技术生态**：Python / Go / OpenShell / Multipass / SSH / HTTPS
- **上手参考**：按 README 快速开始文档设置 NOCA，运行首个任务并检查答案与记录动作；再从可重复示例中选择任务。具体安装命令以 README 截断内容为准。
- **适合人群**：适合研究 Agent 安全、沙箱策略、模型规划执行与计算机使用评估的开发者与研究者；建议重点看架构文档、CLI 参考、安全/工具批准机制及基准测试与示例对比。
- **客观备注**：实验性研究工具，依赖目标 VM/SSH、OpenShell 沙箱与配置的模型端点；多机并行可能带来资源与成本开销，需关注隔离与凭据控制。

---

## 每日趋势 #2 · [google/GNM](https://github.com/google/GNM) · `连续上榜`

⭐ 8,205 · 今日 +2,312 · Python · Apache-2.0

**定位：** Google 开源的参数化人体模型生态，提供高保真头部/身体几何模型与单目图像视频拟合工具，面向计算机视觉与图形开发者。

GNM（Generative aNthropometric Model，读作 genome）是一个 3D 可参数化人体模型生态，基于 3DMM 统计模型描述人体几何与外观。当前开放部分包括 GNM Shape（GNM Head 头部/面部模型，含可控皮肤、眼球、牙齿、舌头及语义参数采样；GNM Body 预览版覆盖全身、头部与手部，解耦骨架与软组织身份、面部表情与关节姿态）与 GNM Head Prediction（把无约束 RGB 图像与单目视频拟合/推理为表达性 3D 头部网格）。形态库支持 NumPy、JAX、PyTorch、TensorFlow 多后端；预测与渲染依赖 Mitsuba 等，项目以 Apache 2.0 许可开源。

**核心能力与机制：**
- GNM Head 提供高保真人头/面部几何，含可控皮肤、眼球、牙齿、舌头及语义参数采样。
- GNM Body 预览版统一建模全身、头部与手部，解耦骨架与软组织身份、面部表情与关节姿态。
- GNM Head Prediction 可将无约束 RGB 图像与单目视频转换为表达性 3D GNM Head 网格。
- 形状模型支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端。

- **技术生态**：Python / 3DMM / 参数化人体模型 / NumPy / JAX / PyTorch / TensorFlow
- **上手参考**：需 Python 3.12+（测试过 3.12/3.13），先建干净虚拟环境；GNM Prediction 渲染依赖 Mitsuba，默认 CPU 后端需 LLVM（NVIDIA CUDA 可选 GPU 后端），并需 ffmpeg；具体安装命令以 README 安装节为准。
- **适合人群**：适合做 3D 人体/头部重建、数字人、生成式几何与计算机视觉的开发者与研究者。建议重点看 GNM Shape 与 GNM Head Prediction 的 README、技术报告，以及多框架后端与渲染/拟合示例的对照。
- **客观备注**：GNM Body 仍为预览；预测与渲染依赖 Mitsuba、LLVM、ffmpeg 等外部组件，安装与平台适配可能较复杂。

---

## 每日趋势 #3 · [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · `连续上榜`

⭐ 12,125 · 今日 +568 · C++ · MIT

**定位：** 面向 AI 训练与推理的高性能分布式文件系统，利用 SSD 与 RDMA 提供共享存储，兼顾强一致性与 KVCache 缓存。

3FS（Fire-Flyer File System）是 DeepSeek 开发的分布式文件系统，面向 AI 训练与推理的海量数据、检查点和 KV 缓存需求。它采用解耦架构，汇聚大量 SSD 与存储节点的网络带宽，提供类似本地文件系统的接口，并支持 FUSE、USRBIO 以及原生文件系统/blob 客户端。元数据服务无状态，基于事务性键值存储（如 FoundationDB）实现，通过 CRAQ 提供强一致性。vnext 分支新增纠删码（EC）与专用 KVCache 客户端，可直接通过分块 API 访问存储服务。

**核心能力与机制：**
- 解耦架构结合数千 SSD 与数百存储节点的网络带宽，应用可无视存储位置访问资源。
- 使用 CRAQ 实现强一致性，文件接口熟悉，适合分布式应用开发。
- 提供 FUSE、USRBIO 原生文件系统和 blob 客户端，支持无挂载直接访问。
- KVCache 作为推理缓存替代 DRAM，容量更大且吞吐高；vnext 提供专用客户端直连分块 API。

- **技术生态**：C++ / 分布式文件系统 / RDMA / SSD / 纠删码（EC） / FoundationDB
- **上手参考**：克隆仓库后执行 git submodule update --init --recursive 初始化子模块；目标主机需 x86_64 的 SSE4.2/AVX2 或 ARM64 的 ARMv8-A LSE。仓库提供 Docker 构建环境，具体安装与运行步骤以 README 及 docker 文档为准。
- **适合人群**：适合构建大规模 AI 训练/推理共享存储、检查点和 KV 缓存的工程师。建议重点看解耦架构与 CRAQ 一致性设计、KVCache 客户端/分块 API、FUSE/USRBIO 客户端，以及 240 节点与 300 节点生产性能测试。
- **客观备注**：依赖 RDMA 网络与高速 SSD 等硬件，部署复杂度高；KVCache 场景需专用集群并受缓存命中率与 TTL 影响。

---

## 每日趋势 #4 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `新上榜`

⭐ 7,817 · 今日 +324 · Python · MIT

**定位：** 用浏览器抓取网站网络流量，自动生成可用的类型化 API 客户端，省去手动查 DevTools 和拼接 cURL。

Reverse API Engineer 把“访问网站”变成“获取 API 客户端”：你给出网站和目标（如抓取 Apple 招聘岗位），浏览器会话由你操作或由 AI 代理驱动，捕获网络请求到 HAR 文件，再由配置的模型读取流量并生成 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C 或 PowerShell 客户端。支持 agent 模式（默认，经 Node 浏览器工具/Playwright 或 Chrome DevTools MCP、Vercel agent-browser 捕获）和 manual 模式（本地 Playwright）。它还提供 RAE Desktop 演示，可将 Airbnb 搜索转为返回 18 条纽约住宿的 Python 客户端。

**核心能力与机制：**
- 通过浏览器访问网站并捕获 HAR，基于真实网络请求生成客户端，而不是靠猜测或手工整理接口。
- 可生成多种语言的类型化客户端：Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell。
- 支持 agent 模式自动驱动浏览器捕获，也支持 manual 模式由用户操作；可用 engineer 模式对已有 HAR 重新生成。
- 可接入 Claude Code、Codex、Cursor、OpenCode 等编码代理，通过安装 skill 让代理驱动 CLI 完成任务。

- **技术生态**：Python / Node.js / Playwright / Chrome DevTools MCP / HAR / LLM/模型驱动代码生成
- **上手参考**：可用 uv tool install reverse-api-engineer 或 pip install reverse-api-engineer 安装；agent 模式默认通过 Node 浏览器工具捕获，无需额外 Python 包。若用 manual 模式，安装 reverse-api-engineer[manual] 并运行 playwright install chromium。安装后运行 reverse-api-engineer，输入目标，如“fetch all apple jobs from their careers page”，浏览器打开后操作并关闭，生成 ./scripts/apple_jobs_api/ 下的客户端文件。
- **适合人群**：适合希望快速把网站变成可调用接口、减少手动抓包和客户端拼接的开发者。进仓库可重点看 How it works、模式与 provider 配置、skills 说明，以及生成的客户端示例和 HAR 重新生成流程。
- **客观备注**：依赖配置的模型与浏览器/Node 环境，agent 模式可能需 Chrome 远程调试或额外安装；部分平台受 cryptography 依赖支持限制，且 chrome-mcp 运行不保存 HAR，无法用 engineer 模式重新生成。

---

## 每日趋势 #5 · [google/skills](https://github.com/google/skills) · `新上榜`

⭐ 26,723 · 今日 +117 · Python · Apache-2.0

**定位：** Google 提供的 Agent Skills 技能库，面向使用 Google Cloud 与 AI 产品的开发者，通过可安装的技能提示包辅助代理完成云端与 AI 任务。

这是一个聚合 Google 产品与技术 Agent Skills 的技能仓库，主要覆盖 Google Cloud、Agent Platform、BigQuery、Gemini API 等场景。每个技能以可安装的目录/说明形式存在，供 AI 代理在对应任务中读取并遵循。安装与更新通过 npx skills 命令完成，用户可选择技能、目标代理及项目或全局范围；仓库不直接替代云控制台，而是把操作流程、最佳实践和工具使用提示交给代理执行。

**核心能力与机制：**
- 提供 Google Cloud 身份与授权、基础搭建、云上 onboarding 等入门与运维类技能
- 包含多产品解决方案，如 solution architecture、Pub/Sub 解耦、AlloyDB 混合搜索、RAG 与 GKE 部署等
- 覆盖 Agent Platform 的模型部署、注册表、提示、评估、RAG 引擎与排障等管理能力

- **技术生态**：Agent Skills / Google Cloud / Python / Node.js/npm/npx / Google Cloud Agent Platform / BigQuery/Gemini/AlloyDB/GKE 等 Google 产品生态
- **上手参考**：安装 Node.js（含 npm/npx）后运行 npx skills add google/skills；按提示选择技能、目标代理与安装范围（项目或全局）。已安装时可用 npx skills update 更新，并可移除过期技能。
- **适合人群**：适合正在用 AI 代理处理 Google Cloud 部署、数据与 AI 任务的开发者或团队；建议重点看 skills 目录下具体技能的说明与适用场景，并结合自身云账号权限与目标代理支持情况验证。
- **客观备注**：技能内容依赖 Google 产品与云环境，实际操作可能需要账号、权限或付费服务；安装与代理兼容性以命令提示和目标代理支持为准。

---

## 每日趋势 #6 · [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) · `连续上榜`

⭐ 42,413 · 今日 +838 · Python · MIT

**定位：** 一个用一行命令就能赋能 Agent 的个人交易 Agent，面向量化与算法交易用户，提供回测、模拟交易与多 Agent 研究能力。

Vibe-Trading 是一个面向个人与研究者的交易 Agent 系统，核心目标是让 LLM Agent 能执行完整交易流程：从策略设定、数据与因子研究，到回测、模拟盘（Paper）与经纪商连接。README 提到可通过 Research Lab 做 Alpha Zoo 因子选择、样本外测试，再用 Paper 账户验证同一策略；也支持 Web UI、交互式 CLI 与 API/MCP 接入。其特点是把研究、回测、组合与交易执行整合到同一 Agent 工作流中，并强调交易安全与回测结果可追溯。

**核心能力与机制：**
- 用 Alpha Zoo 选因子、按规则选股并做日频回测，信号收盘生成、次日开盘下单，订单受成交量与费用/滑点约束。
- 提供 Research Lab 的训练/选择/冻结/测试流程，强调样本外验证后再启用 Paper 账户。
- 支持 Web UI、交互式 CLI、API/MCP，并可切换模型、查看回测报告与组合/经纪商数据。
- 内置交易安全与恢复机制，如全局交易暂停时确认保留、失败原因脱敏、回测阶段进度与结果跳转。

- **技术生态**：Python / LLM Agent / Multi-Agent / Backtesting / MCP / Web UI / CLI / Paper Trading / Broker Connectors
- **上手参考**：README 显示可通过 pip 安装：pip install -U vibe-trading-ai==0.1.21；并参考 Quick Start、CLI/API 与 Web 文档启动。
- **适合人群**：适合关注量化交易、Agent 自动化与回测研究的开发者；建议重点看 Research Lab 工作流、回测/滑点/费用说明、Paper 与经纪商连接，以及 CLI/API/MCP 文档。
- **客观备注**：涉及真实交易与经纪商连接，需注意资金风险、数据/费用/滑点假设及平台与账户适配；README 未充分披露全部成本与限制。

---

## 每日趋势 #7 · [NVIDIA/garak](https://github.com/NVIDIA/garak) · `连续上榜`

⭐ 12,518 · 今日 +1,025 · Python · Apache-2.0

**定位：** NVIDIA 出品的 LLM 漏洞扫描器 garak，借助 190+ 探针测试模型与应用，发现幻觉、数据泄露、提示注入、越狱等风险。

garak 是一款面向 LLM 应用的红队与评估工具，类似安全领域的 nmap/Metasploit，用于检查 LLM 系统是否会以不可控方式失效。它由生成器、探针、检测器、buffs、harnesses 与 evaluators 等插件构成：生成器连接待测模型或应用，探针发送诱导性提示，检测器判断响应是否命中预期失败，buffs 可对提示编码、改写或翻译，harnesses 与 evaluators 组织执行并打分。支持本地模型与多种 API、框架及 REST/WebSocket 应用，CLI 运行，适合对模型、护栏和工具链做自动化安全评估。

**核心能力与机制：**
- 内置 190 多个探针，覆盖幻觉、数据泄露、提示注入、错误信息、毒性生成、越狱等多类弱点。
- 采用生成器、探针、检测器、buffs、harnesses 与 evaluators 插件架构，可组合测试流程与评分。
- 支持 Hugging Face、Ollama、llama.cpp/GGUF，以及 OpenAI 兼容、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、IBM watsonx、Replicate 等后端。
- 可测试裸模型，也可测试带护栏和工具的完整应用，支持 REST/WebSocket、LangChain Serve 与 Python 函数等接口。

- **技术生态**：Python / CLI / LLM 评估 / AI 安全 / Hugging Face / Ollama
- **上手参考**：使用 pip 安装：python -m pip install -U garak。然后运行 garak 扫描目标；可用 --list_probes 查看探针，并用 --target_type/--target_name 指定模型或端点，部分后端需设置 API 环境变量。
- **适合人群**：适合做 LLM 安全评估、红队测试和模型/应用合规检查的开发者与安全团队。建议重点看生成器与探针文档、检测器评分逻辑，以及不同模型/应用接入方式的对比示例。
- **客观备注**：依赖多种模型 API 或本地运行环境，部分服务需 API Key 并可能产生调用成本；扫描范围与结果质量受探针、检测器和目标配置影响。

---

## 每日趋势 #8 · [google-research/harness2](https://github.com/google-research/harness2) · `连续上榜`

⭐ 32,430 · 今日 +510 · Python · Apache-2.0

**定位：** Harness² 是 Google 研究的递归智能体框架，通过任务级与 harness 级双层递归优化提示、工具与记忆等组件，提升模型在未见任务上的代理表现。

Harness² 是一个可插拔的递归智能体 harness 框架：harness 指围绕模型的提示、工具、记忆、技能、编排等系统。框架在固定模型权重的同时做两层递归：任务级用对比式 Propose–Probe–Compose 提出编辑、在同一任务上探针效果并根据执行行为差异组合成改进 harness，无需真值反馈；harness 级则把采纳的 harness 和有证据的经验教训写入持久改进 harness，指导后续任务。它暴露系统提示、护栏、记忆、工具指引、子代理、技能、脚本和插件八个可编辑组件，支持并行与顺序递归、OpenCode 与 Codex 执行器，并可在 JobBench、LAB、WorkBuddy-Bench 上运行。

**核心能力与机制：**
- 任务级递归通过 Propose–Probe–Compose 提出 harness 编辑、在同一任务上探针效果，并利用执行行为对比组合成改进版 harness，不依赖真值反馈。
- harness 级递归把每任务采纳的 harness 与证据支持的经验教训写入持久改进 harness，用于指导后续任务的自动改进。
- 支持并行与顺序递归、OpenCode 与 Codex 执行器，以及 JobBench、LAB、WorkBuddy-Bench 三个专业基准；README 称在三个专业基准和四个模型-harness配置中，单步提升 GLM-5 与 Gemini 3.5 Flash，最高分别达 11.5 分、4.5 分与 11.8 个百分点。

- **技术生态**：Python 3.12 / uv / Node.js 20+ / Google Cloud CLI / Vertex AI / Docker / OpenCode / Codex 执行器
- **上手参考**：需 Linux、Python 3.12 与 uv：运行 uv venv --python 3.12 .venv、source .venv/bin/activate、uv pip install -e '.[render]'，再执行 harness2-demo --output runs/demo --k 2。本地 demo 用确定性编辑器与真实 Python 执行，无需模型凭据；模型基准还需 Node.js 20+、Google Cloud CLI 及各基准依赖。
- **适合人群**：适合关注智能体工程、模型 harness 优化与基准评估的开发者与研究者；进仓库可重点看八个可编辑组件、Propose–Probe–Compose 实现、并行/顺序递归开销，以及 docs/SETUP.md 与 docs/BENCHMARKS.md 的执行与评分配置。
- **客观备注**：模型基准运行会产生 API 费用，LAB 需 Pandoc/Poppler、WorkBuddy-Bench 需 Docker；README 未说明全部平台支持，需按文档配置模型与认证。

---

## 每日趋势 #9 · [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · `新上榜`

⭐ 59,987 · 今日 +63 · Go · Apache-2.0

**定位：** 阿里开源的 AI 代码审查 CLI 工具，面向开发者与 CI 场景，用确定性流水线加 LLM Agent 生成精确到代码行的审查意见。

Open Code Review 读取 Git  diff，经由具备工具调用能力的 Agent 发送待审文件，调用可配置的 LLM（OpenAI 与 Anthropic 兼容），输出带行号精确位置的结构化审查评论。其核心是“确定性工程 + Agent”混合架构：文件筛选、规则匹配、文件打包与定位/反思等步骤由工程逻辑保证，Agent 负责动态决策；相关文件被打包成审查单并以隔离上下文的子 Agent 并行处理，适合大型变更集。另有 ocr scan 可审查整个文件，适用于无有效 diff 的代码库或目录。

**核心能力与机制：**
- 读取 Git diff 并让 Agent 读取完整文件、搜索代码库、检查其他变更文件获取上下文，生成行级精确的结构化评论。
- 确定性模块负责精确文件筛选、相关文件打包（如中英文文案文件合并）与模板引擎规则匹配，减少遗漏与噪音。
- 独立的定位与反思模块用于提升评论位置与内容准确性；ocr scan 可对整个文件进行审查，适用于无 diff 的场景。

- **技术生态**：Go / LLM Agent / 工具调用 / OpenAI 兼容 API / Anthropic 兼容 API / Git diff / CLI
- **上手参考**：按 README 配置一个模型端点即可使用；具体安装与启动命令以 README 完整内容为准（节选未给出）。
- **适合人群**：适合需要代码审查自动化、CI 集成或大代码库审查的团队与开发者；建议重点看确定性流水线与 Agent 的分工、文件打包与并行策略，以及 AACR-Bench 的 F1、精确率、召回率、耗时与 token 消耗对比。
- **客观备注**：依赖可配置的 LLM 服务，可能产生 API 费用与审查耗时；具体功能与命令以 README 完整内容为准。

---

## 每日趋势 #10 · [openhackai/OpenHack](https://github.com/openhackai/OpenHack) · `连续上榜`

⭐ 4,993 · 今日 +1,089 · TypeScript · AGPL-3.0

**定位：** 一款本地 AI 安全扫描器，既审查源码，也对授权的运行中 Web 应用进行渗透测试，结果在浏览器仪表盘或终端查看。

OpenHack 是面向开发者的本地 AI 安全工具：源码扫描会映射代码库、分配针对性审查、挑战候选发现并判断证据，确认问题附带可自行运行的 PoC；渗透测试则在 Docker 沙箱中从外部测试授权的运行中 Web 应用，每个发现由独立 agent 复现并编写运行 PoC。扫描历史、发现、备注与配置保存在本地工作区，无需账号；需接入 AI 提供商处理源码片段或请求。运行形态为本地 CLI（openhack），自动打开本地仪表盘（默认 http://127.0.0.1:6969），也可终端使用。

**核心能力与机制：**
- 源码扫描映射代码库、分配针对性审查、挑战候选发现并判断证据，确认发现附带可自行运行的 PoC。
- 渗透测试在 Docker 沙箱中从外部测试运行中 Web 应用，每个发现由独立 agent 复现并编写运行 PoC。
- 扫描历史、发现、备注与配置保存在本地工作区，无需账号；AI 提供商仅处理每次审查所需的源码片段或请求。

- **技术生态**：TypeScript / Bun / Docker / AI 提供商（OpenAI/Anthropic/OpenRouter 等） / 浏览器仪表盘 / CLI
- **上手参考**：macOS/Linux 可执行 curl -fsSL https://install.openhack.com | sh 安装（当前 v2.1.1，放入 ~/.local/bin，无需 sudo），然后运行 openhack；按向导连接 AI 提供商、选择模型与项目并开始扫描。
- **适合人群**：适合关注开源渗透测试与代码审查的开发者和安全团队；建议重点看源码扫描与 Docker 沙箱渗透测试的文档、benchmarks，以及 AI 提供商与计费方式。
- **客观备注**：需接入 AI 提供商并可能产生 API 费用；渗透测试依赖 Docker，且当前仅支持 macOS/Linux，Windows 发布延后。

---

## 每日趋势 #11 · [MengTo/Skills](https://github.com/MengTo/Skills) · `连续上榜`

⭐ 13,154 · 今日 +920 · HTML · MIT

**定位：** 面向设计师与开发者的 AI 技能包，提供可直接交给 Codex、Claude Code、Cursor 的 SKILL.md，辅助构建网页、3D 场景与游戏。

该仓库汇集了作者 DesignCode 课程与作品中沉淀的 Agent Skills：每个技能以 SKILL.md 形式呈现，用户把它连同目标页面或场景交给 AI 编码代理，由代理按说明生成代码。内容覆盖网页交互、Three.js 3D 场景、程序化关卡与角色动作等，运行形态是给 AI 代理用的提示/技能文件，而非独立应用；部分示例配有可尝试页面与工作代码示例。

**核心能力与机制：**
- 技能以 SKILL.md 形式提供，可链接给 Codex、Claude Code 或 Cursor，并附上希望构建的页面或场景。
- 涵盖网页设计、3D 交互与游戏开发，例如雨水落在按钮上、悬停时墨水显现、滚动控制的鱼眼镜头等。
- 包含程序化 dungeons、Boss 战、角色 rig 与 VFX 等游戏技能，并配有作品构建说明与可复现示例。
- README 展示了多个 3D 场景技能，每个技能含场景描述与可工作代码示例。

- **技术生态**：SKILL.md / Codex / Claude Code / Cursor / Three.js / HTML
- **上手参考**：从仓库目录选择一个 SKILL.md，按 README 方式将其链接给 Codex、Claude Code 或 Cursor，并附上希望构建的页面或场景；部分技能还提供安装说明与工作代码示例。
- **适合人群**：适合想用 AI 代理做网页、3D 交互或游戏原型的设计师与开发者。建议重点看 SKILL.md 的具体指令、示例代码，以及 README 中各作品的构建流程与对比。
- **客观备注**：主要依赖 AI 编码代理与第三方模型/工具，生成质量与成本可能受模型和任务影响；README 未说明完整许可细节与所有示例的可复现性。

---

## 每日趋势 #12 · [1jehuang/jcode](https://github.com/1jehuang/jcode) · `连续上榜`

⭐ 23,741 · 今日 +338 · Rust · MIT

**定位：** 用 Rust 编写的高性能编码代理 harness，支持多代理并行运行并共享后台进程，面向重度多代理开发工作流。

jcode 是一个用 Rust 编写的编码代理运行环境，核心特点是让多个代理并行运行，并由一个共享的后台进程统一管理。它面向需要同时处理多个代理、多个会话的重度开发场景，强调低内存占用与快速启动；README 给出的测试显示，10 个无头会话总内存仅 62.02 MiB，新增每会话成本约 0.67 MiB，首次输入时间约 19.1 ms。产品以终端 CLI 形式使用，安装后可直接在现有终端中运行，并支持更新通道与视频输入等能力。

**核心能力与机制：**
- 多个代理可在同一仓库中并行运行，由服务器自动管理并支持原生协作。
- 当一个代理编辑另一个代理已读取的文件时，服务器会通知后者，可忽略或检查 diff 避免冲突。
- 代理之间支持消息能力，可私聊、广播或仅通知同一仓库中的代理，并能自主生成 swarm。
- README 称其在无头会话内存与首次输入时间上优于 OpenCode、pi、Claude Code 和 Codex CLI 的测试数据。

- **技术生态**：Rust / CLI / MCP / LLM / AI Agent / Coding Agent
- **上手参考**：macOS 与 Linux 可执行 curl -fsSL https://jcode.sh/install | bash 安装；Windows 需在 PowerShell 中运行 irm https://jcode.sh/install.ps1 | iex 并执行 jcode。安装器会自动选择 x64 或 ARM64，可使用现有终端。
- **适合人群**：适合关注多代理编码协作、终端代理工具与 Rust 性能优化的开发者。建议重点看 Swarm 协作与冲突通知机制、会话内存基准测试方法，以及 Windows 设置与更新通道文档。
- **客观备注**：README 未明确说明商业 API 依赖与完整限制；视频输入提到需 OpenAI API key 或 ChatGPT/Codex 登录，且模型与帧/音频能力可能受限。

---

## 每日趋势 #13 · [twbs/bootstrap](https://github.com/twbs/bootstrap) · `新上榜`

⭐ 175,389 · 今日 +22 · JavaScript · MIT

**定位：** Bootstrap 是最流行的 HTML、CSS 与 JavaScript 前端框架，面向 Web 开发者，帮助快速搭建响应式、移动优先的网页项目。

Bootstrap 是一个成熟的前端 UI 框架，提供预编译与压缩的 CSS、JS 组件及网格、排版、实用工具类，能快速构建响应式移动优先页面。默认分支正在开发 Bootstrap 6（当前为 6.0.0-alpha.2），Bootstrap 5 代码位于 v5-dev 分支。下载或安装后可直接使用 CSS/JS 文件，也可通过 npm、yarn、Bun、Composer 或 NuGet 引入；文档用 Astro 构建并提供本地运行方式。CSS 支持 LTR 与 RTL，通过逻辑属性和 dir="rtl" 适配。

**核心能力与机制：**
- 提供编译版、压缩版 CSS/JS 及源码映射，便于直接引入或调试。
- JS 捆绑包包含 Floating UI 与 Vanilla Calendar Pro，减少部分额外引入。
- CSS 使用逻辑属性，支持 LTR 与 RTL，设置 dir="rtl" 即可切换布局。
- 通过 npm、yarn、Bun、Composer、NuGet 等多种方式安装，并提供下载与克隆选项。

- **技术生态**：HTML / CSS / JavaScript / Sass / SCSS / npm
- **上手参考**：可下载最新发布、克隆仓库，或执行 npm install bootstrap@6.0.0-alpha.2；也可用 yarn add、bun add 或 composer require 安装。文档另有本地运行说明。
- **适合人群**：适合正在搭建响应式网页或需要成熟 UI 组件的前端开发者。建议重点看 Bootstrap 6 变更说明、v5-dev 分支对照，以及文档中的快速开始和组件使用示例。
- **客观备注**：当前默认分支为 Bootstrap 6 alpha 开发版本，可能不适合生产使用；需关注版本与兼容性变化。

---

## 每日趋势 #14 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `新上榜`

⭐ 167,322 · 今日 +432 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，帮助开发者在多平台、多框架下生成专业级界面与设计系统。

这是一个可接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等 AI 编码工具的设计技能，核心是把设计知识与推理能力交给 AI：根据项目目标、平台与风格需求，推荐布局模式、配色、字体、交互效果与需避免的反模式，并可生成一整套设计系统。README 展示 v2.0 的 Design System Generator 示例，例如为美容/预约类项目给出 Hero-Centric + Social Proof 结构、Soft UI Evolution 风格及具体配色字体。主要语言为 Python，MIT 许可，适合希望 AI 直接产出可落地 UI 规范而非泛泛建议的开发者。

**核心能力与机制：**
- v2.0 设计系统生成器会分析项目需求，输出布局模式、风格、配色、字体、关键效果与避免项
- 示例覆盖从目标、转化策略到分区结构、CTA 位置和性能/无障碍风险的建议
- 支持多平台与多框架，并面向 Claude Code、Cursor、Codex、Copilot、Antigravity等 AI 工具
- 提供具体配色字体与 Google Fonts 链接等可参考的设计规范内容

- **技术生态**：Python / AI Skill / Claude Code / Cursor AI / Codex / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可按仓库与所用 AI 工具的技能/插件接入方式配置后，在提示中说明项目目标、平台与设计需求。
- **适合人群**：适合希望让 AI 辅助生成 UI 规范与设计系统的前端、移动端及产品开发者；建议重点看 v2.0 设计系统生成器示例、平台/框架支持说明，以及不同项目类型下的输出与无障碍/性能提示。
- **客观备注**：设计建议需结合项目实际验证，README 示例标注无障碍与性能可能需条件检查；具体安装与集成步骤以完整 README 为准。

---

## 每日趋势 #15 · [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · `连续上榜`

⭐ 13,262 · 今日 +802 · Rust · MIT

**定位：** 面向会议的本地优先 AI 笔记本，免 Bot 加入会议，设备端转写并存入 SQLite，替代 Granola。

anarlog 是一款开源、本地优先的会议 AI 笔记工具，面向希望保护会议隐私的用户。它不向通话加入机器人，而是监听设备音频，可在本机转写，并把笔记保存在本地 SQLite 数据库中，支持 BYOK。macOS 15+ 提供原生应用，Linux 与 Windows 仍为 beta；Apple Silicon 上可使用 Soniqo/Apple Speech 实时转写，内置 Whisper 模型也可在设备上批量转写，Intel Mac 需自建转写服务器或选择提供商。

**核心能力与机制：**
- 不向会议加入 Bot，直接监听设备音频，避免第三方会议参与者看到机器人。
- 转写可在本机完成，内置 Whisper 模型支持 Apple Silicon、Windows 和 Linux；x86-64 需 AVX2、FMA、F16C、BMI2。
- 笔记与数据存入本地 SQLite，配合 BYOK 让用户自行选择模型/提供商，强调本地优先与隐私。
- 定位为 Granola 的开源替代，提供 macOS、Linux（Debian/Ubuntu、AppImage、.deb、Arch）和 Windows x64 安装方式。

- **技术生态**：Rust / GPUI / SQLite / Whisper / MCP / BYOK
- **上手参考**：macOS 15+ 可执行 brew install --cask anarlog；Linux 与 Windows 见 anarlog.so/download，Linux Debian/Ubuntu 也提供签名 APT 源。每版附 SHA-256 校验值。
- **适合人群**：适合重视会议隐私、希望本地转写和存笔记的开发者与职场用户；可重点看本地转写条件、BYOK 模型接入、SQLite 数据结构及与 Granola 的差异与安装限制。
- **客观备注**：Linux 与 Windows 仍为 beta；实时转写依赖 Apple Silicon，Intel Mac 需自建服务器或外部提供商，可能涉及算力与成本。

---

## 每日趋势 #16 · [earendil-works/pi](https://github.com/earendil-works/pi) · `新上榜`

⭐ 128,529 · 今日 +321 · TypeScript · MIT

**定位：** 一个极简可扩展的 AI agent 工具包，提供统一 LLM API、agent 循环、TUI 与编码代理 CLI，适配你的工作流。

Pi 是一个最小化、可扩展的 agent harness：核心由 pi-ai 提供多提供商统一 LLM API，pi-agent-core 负责带工具调用与状态管理的 agent 运行时，pi-coding-agent 交互式编码 CLI 搭配 pi-tui 差分渲染终端界面。你可用扩展、技能、提示模板与主题定制，并打包成 Pi package 经 npm 或 git 分享；也支持交互、print/JSON 自动化、RPC 控制或用 TypeScript SDK 构建应用。它刻意不内置子代理与计划模式，默认由你或安装包补齐。

**核心能力与机制：**
- 统一多提供商 LLM API（OpenAI、Anthropic、Google 等），并提供可复用的 agent 运行时与工具调用/状态管理。
- 编码代理 CLI 支持交互使用、print/JSON 自动化与 RPC 控制，也可用 TypeScript SDK 构建应用。
- 可用扩展、技能、提示模板与主题定制，并可打包为 Pi package 经 npm 或 git 分享。
- monorepo 另含 chord 对象运行时、durable 运行时、telemetry 契约与 TUI 库等配套组件。

- **技术生态**：TypeScript / Node.js 22.19+ / Terminal UI (TUI) / npm / Nix / LLM API 集成
- **上手参考**：先安装：curl -fsSL https://pi.dev/install.sh | sh（Windows 用 PowerShell 安装脚本），或 npm install -g --ignore-scripts @earendil-works/pi-coding-agent；需要 Node.js 22.19+。进入目标目录运行 pi，输入 /login 连接提供商订阅或 API Key 后给任务。
- **适合人群**：适合希望用统一 agent 基础设施构建或定制编码工作流的开发者与团队。建议重点看 coding-agent 的扩展/技能/CLI/RPC/SDK 文档，并结合权限与容器化文档评估默认无权限系统带来的风险。
- **客观备注**：默认不含文件/进程/网络/凭据权限限制，会以启动用户权限运行；需自行容器化或沙箱。另依赖外部模型服务与 API 密钥，新贡献者 issue/PR 默认自动关闭。

---

## 每日趋势 #17 · [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) · `新上榜`

⭐ 7,452 · 今日 +127 · HTML · Other

**定位：** 一个可交互的 CSS 过渡库，提供 43+ 精心设计的动画卡片和可复制片段，面向 UI 设计与开发者。

Transitions.dev 是一个交互式 CSS 过渡集合：每个卡片演示一种交互模式（如卡片缩放、数字翻转、弹窗缩放、图标替换等），并附带自包含 CSS 片段，包含 :root 自定义属性、t-* 命名规则和 reduced-motion 保护，可直接粘贴到任意项目。提供 CLI 通过 npm 按需拉取过渡，Pro 内容需密码less 浏览器登录；也可作为 agent skill 安装，供 Cursor、Claude Code、Codex 等 AI 编程工具在项目中直接应用。

**核心能力与机制：**
- 每个卡片带复制按钮，输出自包含 CSS：:root 语义自定义属性、t-* 命名规则及 prefers-reduced-motion 守卫，可无标记依赖地应用到任意组件。
- CLI 支持 npx transitions-dev add 单个或批量拉取过渡，list 查看全部；免费项无需账号，Pro 经浏览器设备流登录后获取 CSS + React。
- 同样打包为 agent skill，含 SKILL.md、18 个过渡参考文件和 _root.css，可让 AI 编程工具直接在项目中应用动画。
- 另含 ui-generation 技能：用点阵线框生成 UI 再揭示真实界面，支持 skeleton、text、small-text、image、auto、transform、scan、analyze 等模式。

- **技术生态**：CSS / CSS 自定义属性 / React / npm / CLI / AI Agent Skill / HTML
- **上手参考**：可访问 https://transitions.dev/ 浏览卡片；或运行 npx transitions-dev add card-resize 拉取单个过渡，npx transitions-dev add --free 批量拉取免费项；也可用 npx skills add Jakubantalik/transitions.dev 安装 agent skill。
- **适合人群**：适合做 UI 设计、前端开发或希望 AI 编程工具生成更自然动画的开发者。建议重点看 CLI 与 skill 文档、过渡参考文件，以及免费/Pro 内容的获取方式，并对比片段在真实项目中的兼容性。
- **客观备注**：Pro 过渡需浏览器登录并经认证 API 获取，CLI 依赖网络；部分功能为 agent 生成效果，具体表现可能因项目与框架而异。

---

## 每日趋势 #18 · [vitejs/vite](https://github.com/vitejs/vite) · `新上榜`

⭐ 84,781 · 今日 +42 · TypeScript · MIT

**定位：** Vite 是一个面向现代 Web 项目的构建工具，通过原生 ES 模块开发服务器和基于 Rolldown 的生产打包，提供快速启动与高效 HMR。

Vite 面向现代前端项目，核心由两部分组成：一个基于原生 ES 模块的开发服务器，在启动时无需打包，能快速响应并提供 HMR 等增强；一个生产构建命令，使用 Rolldown 打包代码，并预配置为输出高度优化的静态资源。它通过插件 API 和 JavaScript API 扩展，提供完整类型支持，适合需要快速开发体验和优化构建的前端项目。

**核心能力与机制：**
- 开发服务器依赖原生 ES 模块，避免传统开发中的整体打包，支持极快的热模块替换 HMR。
- 生产构建使用 Rolldown 进行打包，并预配置输出高度优化的静态资源。
- 提供插件 API 与 JavaScript API，项目可通过插件和脚本扩展功能，且 API 完全类型化。

- **技术生态**：TypeScript / ES Modules / Rolldown / HMR / Plugin API / MIT
- **上手参考**：README 未提供具体安装或启动命令，仅说明 Vite 包含开发服务器与构建命令，并指向官方文档 https://vite.dev 学习。
- **适合人群**：适合前端开发者、使用现代 Web 项目的团队以及关注构建与开发体验的用户。建议重点看官方文档中的开发服务器、HMR、构建和插件 API 部分，并对比现有构建流程。
- **客观备注**：主要依赖现代浏览器原生 ES 模块与构建工具链，生产构建涉及 Rolldown；具体版本兼容性与项目配置需按官方文档确认。

---

## 每日趋势 #19 · [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · `连续上榜`

⭐ 10,433 · 今日 +1,949 · TypeScript · MIT

**定位：** 面向编码代理的电影化启动片与动画设计技能：用代码生成可编辑的 1920×1080 60fps 影片，交付成片与源码。

Cinetic v3 是一个给编码代理用的 motion design 技能：你提供发布片、功能演示、产品更新或解说的 brief，代理据此写脚本、制作画面、配乐剪辑并检查导出，最终得到成片和可改的代码。典型形态是通过 Claude Code/Codex 插件或 skills 安装，在本地或代理环境中渲染；默认横屏 1920×1080、60fps，也可指定尺寸与时长。与只生成静态图或一次性视频不同，它强调可编辑源码、分镜与剪辑节奏，并提供示例项目供研究切镜与文字动画。

**核心能力与机制：**
- 代理可按 brief 撰写脚本、设计动画、配乐剪辑并检查导出，输出成片及可修改的源代码。
- 默认 1920×1080、60fps 横屏，支持指定其他尺寸与时长，适合 20 秒左右的发布或演示片。
- 提供 launch、type-and-vfx、effects 等方向指南，含文字基线、八种合成特效、节奏复盘与本地试听。
- 可参考本地片段研究节奏与动作，再原创制作画面；也可不设参考直接开始。

- **技术生态**：TypeScript / Remotion / Claude Code / Codex 插件与 skills / FFmpeg / libx264 / ffprobe / Python 3.10+（numpy、scipy、skia-python、uharfbuzz、opencv-python-headless） / MIT 许可
- **上手参考**：可运行 npx skills add Leonxlnx/cinetic --skill cinetic-studio；或用 codex plugin marketplace add Leonxlnx/cinetic 后 codex plugin add cinetic@cinetic；Claude Code 则依次执行 /plugin marketplace add Leonxlnx/cinetic 与 /plugin install cinetic@cinetic。再按 brief 让代理用 $cinetic-studio 制作片段。
- **适合人群**：适合想用代码制作产品发布片、功能演示或解说的开发者与设计团队。进仓库可重点看 skills/cinetic-studio/SKILL.md、docs/studio.md 与 examples/launch、examples/jump 的编辑与改色示例，并对比代理生成的剪辑节奏与可编辑性。
- **客观备注**：依赖编码代理与渲染环境，本地工具需 Python 3.10+、FFmpeg 及部分 Python 包；生成影片可能涉及音乐/音频与导出耗时，具体成本取决于时长与分辨率。

---

## 每日趋势 #20 · [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) · `新上榜`

⭐ 100,643 · 今日 +417 · Python · AGPL-3.0

**定位：** 基于单张图片的实时面部替换与视频深度伪造工具，面向创作者和内容制作者，支持摄像头实时换脸及一键视频处理。

Deep-Live-Cam 是一款用 Python 编写的实时面部替换与深度伪造工具，只需一张目标脸部图片即可通过摄像头实时换脸，也可处理图片与视频。README 介绍其提供简单视图的预览/直播模式，支持额头遮挡调整、保留原始嘴部动作的 Mouth Mask、多人同时使用不同脸部映射等功能；手动安装需 Python、pip、git、ffmpeg 及 Visual Studio 运行库，并下载两个 ONNX 模型到 models 目录后用 venv 安装依赖。另有面向 Windows、Mac Silicon、CPU、NVIDIA、AMD 的预构建版本，主张零手动安装与优化配置。

**核心能力与机制：**
- 仅凭一张脸部图片即可实现摄像头实时面部替换，并支持图片与视频导出。
- 提供简单视图的 Preview/Live 模式，可调节 Face Masking → Forehead，0% 保持原状、100% 至眉毛处淡入。
- Mouth Mask 用于保留原始嘴部动作，Face Mapping 可让多个主体同时使用不同脸部。
- README 称其面向 AI 生成媒体行业，用于角色动画、内容创作和服装设计等生产场景。

- **技术生态**：Python / ONNX / ffmpeg / pip / venv / NVIDIA/CPU/AMD 优化构建
- **上手参考**：README 的手动安装面向有技术基础者：克隆仓库、进入目录、下载 gfpgan-1024.onnx 与 inswapper_128_fp16.onnx 到 models 目录，用 venv 激活后执行 pip install -r requirements.txt；README 还提到预构建的 Ultimate 一键安装版本。
- **适合人群**：适合对实时换脸、虚拟主播或内容创作感兴趣的开发者与创作者；进仓库可重点看模型依赖、安装脚本、实时摄像头流程及内容检查实现，并注意 README 提到的预构建版本与官方下载渠道差异。
- **客观备注**：深度伪造易被滥用，README 要求合法合规并取得本人同意、标注生成内容；内置内容检查与可能的水印/关停条款构成限制，且手动安装需技术能力。

---

## 每周趋势 #2 · [openai/plugins](https://github.com/openai/plugins) · `连续上榜`

⭐ 12,792 · 本周 +3,920 · JavaScript · 未标注 License

**定位：** OpenAI 维护的 Codex 插件示例集，提供 Figma、Notion、移动端与 Web 开发等可安装插件，帮助开发者扩展 Codex 工作流。

这是一个收录 Codex 插件示例的精选仓库，每个插件位于 plugins/ 下，需带 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、agents、commands、hooks.json、assets 等文件。默认市场在 .agents/plugins/marketplace.json，API 密钥登录用户另有 .agents/plugins/api_marketplace.json。示例覆盖 Figma 设计、Notion 知识与会议、iOS/macOS SwiftUI 开发、Web 部署与支付、Expo/React Native 等，偏向可直接参考的插件与技能/MCP 组合。

**核心能力与机制：**
- plugins/figma 示例覆盖 use_figma、Code to Canvas、Code Connect 与设计系统规则，面向设计与代码协作。
- plugins/notion 示例覆盖规划、研究、会议与知识捕获，适合文档与信息整理场景。
- plugins/build-ios-apps 与 build-macos-apps 提供 SwiftUI/AppKit 实现、重构、性能、调试与打包指导。
- plugins/build-web-apps 涉及部署、UI、支付与数据库工作流；plugins/expo 覆盖 Expo/React Native、SDK 升级与 EAS 流程。

- **技术生态**：JavaScript / Codex / Plugin / MCP / Skills / SwiftUI
- **适合人群**：适合使用 Codex 并希望了解插件结构、技能与 MCP 集成的开发者。建议重点看 plugins/ 下各示例的 plugin.json、skills/ 与 MCP 配置，并对比 Figma、Notion、移动端与 Web 场景的实现差异。
- **客观备注**：仓库主要是示例与市场配置，未标注许可证；实际使用可能依赖 Codex、MCP 服务或各平台账号与 API，需按插件要求配置。

---

## 每周趋势 #3 · [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · `连续上榜`

⭐ 75,182 · 本周 +5,211 · HTML · MIT

**定位：** 面向 Claude Code 的实践手册与示例库，收集代理、命令、技能、工作流等配置，帮开发者从 vibe coding 走向 agentic engineering。

这是一个聚焦 Anthropic Claude Code 的实践资料库，主要用 HTML 页面组织概念、热门功能与报告，便于查阅。内容覆盖子代理、命令、技能、工作流、钩子、MCP、插件、设置、记忆、会话与上下文管理等，并提供示例文件与外部文档链接，适合按功能逐项学习和配置。README 信息以概念表与链接为主，具体使用方式需查看 How to Use 章节及相关文档。

**核心能力与机制：**
- 按功能整理 Claude Code 的子代理、命令、技能、工作流、钩子、MCP、插件与设置等概念及对应文件位置。
- 提供 .claude/agents、commands、skills、hooks 等示例结构，便于参考配置与组织方式。
- 收录 Ultrareview、Eval Builder、Devcontainers、Channels、Auto Mode、No Flicker Mode 等热门功能与用法入口。
- 包含记忆、规则、会话恢复、分支、上下文压缩与检查点等工作流说明，帮助管理长任务与上下文。

- **技术生态**：Claude Code / Agentic Coding / MCP / Skills / Hooks / HTML
- **上手参考**：克隆仓库后阅读 How to Use 章节，按需查看概念表与示例文件；具体安装与启动命令以 README 及官方文档为准。
- **适合人群**：适合正在用 Claude Code 做代理编码、希望系统化配置与工作流的开发者。建议重点看 How to Use、概念表中的 Agents/Commands/Skills/Hooks/MCP 部分，以及 reports 里的深入报告。
- **客观备注**：主要是文档与示例聚合，功能依赖 Claude Code 及相关服务/配置；内容随官方版本更新，需核对版本兼容性。

---

## 每周趋势 #4 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 22,649 · 本周 +7,614 · Python · Apache-2.0

**定位：** 面向红队的开源自主渗透测试 Agent，基于 Python CLI 与 Docker Compose 运行，能自主执行攻击性任务并生成报告。

Decepticon 是一个自主红队渗透测试 Agent，面向安全研究与红队人员，旨在减少手工反复执行工具、整理攻击路径的工作。当前可安装的 OSS 版本是 Python CLI 加 Docker Compose 栈：启动后拉起 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 和沙箱等本地核心服务，专项工具如 BloodHound CE、Sliver C2、REA/Ghidra 按需启动；用户在终端用 onboard 配置提供商与 API key，再通过 CLI 发起任务。README 称其为 autonomous hacking agent，但明确 Rust 运行时只是源码预览，桌面与移动端尚未发布，当前默认运行时仍用 Python LangGraph。

**核心能力与机制：**
- 以自主 Agent 方式推进红队任务，而非只运行 nmap 后写报告；CLI 提供 /plan、/mode red、/mode blue 等交互入口。
- 安装器用 Docker Compose 拉起本地核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、沙箱），专项负载按需启动。
- 支持 macOS、Linux、Windows（含 WSL2/Ubuntu/Kali）的 Docker Compose 部署，并提供 onboard 向导配置模型与 API key。
- README 提到计划迁移到 Rust 与 Quantum Agent，并整合 AutoBot 形成持续攻防交互；这些多为路线或预览，当前 OSS 安装版不含桌面/移动端。

- **技术生态**：Python / LangGraph / Docker Compose / LiteLLM / PostgreSQL / Neo4j
- **上手参考**：macOS/Linux/WSL2：先下载并阅读安装脚本，再执行 bash 安装；运行 decepticon onboard 交互配置提供商、API key 与模型配置，最后运行 decepticon 启动核心栈并进入终端 CLI。需 Docker 与 Docker Compose v2。
- **适合人群**：适合关注 AI 驱动自主渗透测试、红队工作流与本地 Docker 部署的开发者与安全研究者；进仓库可重点看 CLI 命令与模式、Docker Compose 服务组成，以及 v3/Rust/Quantum 与 AutoBot 的路线与兼容性说明。
- **客观备注**：当前 OSS 版为 Python CLI 与 Compose 栈，Rust/桌面/移动端或 AutoBot 集成多为预览或未完成；自主执行攻击性任务需合法授权，并依赖外部模型 API 与本地资源。

---

## 每周趋势 #6 · [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) · `连续上榜`

⭐ 3,774 · 本周 +2,253 · Rust · MIT

**定位：** 用 Rust 编写的原生 Microsoft Teams 客户端，面向日常聊天与会议用户，提供离线全文搜索、丰富消息与 MCP 代理等功能。

Rusty Teams 是一个非官方、由 Rust 编写的原生 Microsoft Teams 桌面客户端，支持 Windows、Linux 和 macOS，用户只需用工作账号登录即可使用。它通过与 Teams Web 应用相同的 Web API 实现聊天、频道、消息、表情、文件、日历等功能，界面和交互尽量贴合 Teams。调用与会议功能仍不稳定，README 明确提醒可能出现音视频丢失、加入失败或崩溃，重要会议建议保留网页版或官方应用。

**核心能力与机制：**
- 支持聊天与频道、置顶顺序、聊天文件夹、隐藏团队、静音与会议聊天分区，以及活动 feed 汇总消息、@提及和反应。
- 消息与编辑器支持发送、编辑、删除、回复、引用、转发、保存、置顶、@提及、图片文件、链接预览、GIF、贴纸、自适应卡片和 Markdown 快捷输入。
- 内置离线全文搜索与 Ctrl+K 快速切换，并提供日历、MCP 本地服务器、Claude Code/Codex/VS Code 等一键配置和消息转交给编码代理。

- **技术生态**：Rust / GPUI / Microsoft Teams Web API / MCP / Claude Code / Codex CLI / VS Code / Cursor / WebView2 / 系统浏览器登录
- **上手参考**：Linux/macOS 可执行 curl -fsSL https://rusty-teams.app/install.sh | sh；macOS 也可用 brew tap danieldaeschle/rusty-teams 并 brew install --cask；Windows 从 Releases 运行安装包，随后用工作账号登录。
- **适合人群**：适合希望在桌面获得更原生 Teams 体验的开发者、IT 用户和需要接入 MCP 编码代理的用户；进仓库可重点看其 Web API 适配、MCP 权限与审批流程，以及调用/会议功能的稳定性说明。
- **客观备注**：非官方且依赖 Teams Web API，API 可能变动；调用与会议不稳定，重要会议建议用官方或网页版；macOS 尚未公证，首次启动可能被系统拦截。

---

## 每周趋势 #7 · [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · `连续上榜`

⭐ 32,880 · 本周 +11,708 · Rust · AGPL-3.0

**定位：** 一款用 Rust 与 GPUI 构建的现代 Windows 任务管理器，替换系统任务管理器，提供更快响应、历史追踪与硬件读数。

Argus 直接用 Rust 调用 Windows 原生接口，基于 GPUI Kit 搭建原生桌面界面，图表随屏幕刷新率连续流动。它面向日常管理 Windows 进程、性能与系统状态的用户，核心痛点是系统任务管理器切换慢、历史只留约 60 秒，且不显示 CPU 温度与磁盘健康。产品以桌面应用/任务管理器形式运行，可替换系统任务管理器并响应 Ctrl+Shift+Esc，支持进程、性能、历史回溯、文件占用、连接端口、服务与启动项等页面；另有 MCP 只读接入，默认关闭。

**核心能力与机制：**
- 页面切换与排序在空闲电脑上测量为 28–52 ms，系统任务管理器为 127–871 ms；冷启动 739 ms 对 2970 ms，繁忙时系统排序需约 2.5 秒而 Argus 仍在 100 ms 以内。
- 默认保留 30 天历史，选定时间范围后点击曲线任意时刻可查看当时最忙进程，系统任务管理器性能页仅显示最近 60 秒。
- 显示 CPU 每核心、频率、温度与功耗、网络速率、内存、磁盘 SMART 与显卡详情；可拖入文件或文件夹列出占用进程，并按端口查找连接及所属进程。
- 支持进程树、搜索排序、批量结束、调整优先级与 CPU 核心、进程检查，并标出 32 位、未签名、未响应与疑似资源泄漏程序；可替换系统任务管理器。

- **技术生态**：Rust / GPUI Kit / windows-rs / Windows 10/11 / DirectX 11 / MCP
- **上手参考**：从 GitHub Releases 或官网下载页获取安装版或免安装版，按安装与更新文档安装后运行；可替换系统任务管理器并响应 Ctrl+Shift+Esc。源码构建需 Rust 1.100.0+（MSVC x86_64/aarch64）、Node.js 26.x 或 24.x LTS 与 pnpm 12.30.1、Visual Studio Build Tools 的 C++ 桌面开发工作负载，并在仓库根目录用 PowerShell 运行 .
start.bat。
- **适合人群**：适合重视 Windows 系统管理速度、进程排查与硬件信息的桌面用户，尤其想替换系统任务管理器者。进仓库可重点看 docs/start/comparison.md 的测量条件、docs/architecture/README.md 的分层数据流，以及 docs/guide/hardware-data.md 关于硬件读数与兼容范围的说明。
- **客观备注**：仅面向 Windows 10 22H2 及以上与 x64/ARM64，需 DirectX 11 图形设备；CPU 温度等传感器依赖内核传感器或 PawnIO 驱动，覆盖与权限有差异。

---

## 每周趋势 #8 · [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · `连续上榜`

⭐ 7,760 · 本周 +2,379 · Python · Apache-2.0

**定位：** 面向 Gemini API 与 SDK 开发者的技能库，通过可安装的上下文提示补充模型知识，减少 API 代码与最佳实践错误。

该仓库提供一组可安装的“skills”，用于给 AI 代理或编码助手补充 Gemini API 相关上下文，弥补模型训练时点过旧、无法及时了解 SDK 变化与最佳实践的问题。技能覆盖 Gemini API 开发、命令行调用、嵌入与 RAG、实时音视频流、视频生成及 3D/视频世界模拟等场景，主要面向使用 Gemini API、SDK 或代理构建应用的开发者。README 称，加入相关技能后，代理生成符合最佳实践的 API 代码准确率在评估中达到 87%（Gemini 3 Flash）和 96%（Gemini 3.1 Pro）。

**核心能力与机制：**
- gemini-api-dev 技能覆盖 Interactions API、Decisions API、函数调用、结构化输出、图像/音乐/语音/转写等 Gemini API 能力，并支持 Python 与 TypeScript SDK。
- gemini-api-cli 技能指导通过 gemini-api 命令行调用 API，支持文本与媒体生成、文件/YouTube 分析、转写、Deep Research、Antigravity 沙箱及 --jq/--body 脚本。
- gemini-embeddings-rag 技能聚焦 Gemini 嵌入与 File Search 的 RAG 构建，涵盖嵌入模型、检索设计、向量库、元数据过滤与引用。
- gemini-live-api-dev 与 genie-4-live-world 技能分别覆盖实时双向音视频流，以及基于 Genie 4 的实时 3D/视频世界生成与模拟，涉及 WebRTC/WebSocket、临时令牌与会话内控制。

- **技术生态**：Python / TypeScript / Gemini API / Gemini SDK / RAG / File Search / WebRTC / WebSocket
- **上手参考**：可通过 Vercel skills CLI 安装：npx skills add google-gemini/gemini-skills --skill gemini-api-dev；也可用 npx skills add ... --list 浏览技能。README 另提及 Context7 skills CLI。
- **适合人群**：适合正在用 Gemini API/SDK 开发应用或让 AI 助手生成相关代码的开发者。建议重点看各 skill 目录的说明、版本与模型/SDK 适配，并对比无技能与有技能时的代码生成与 API 调用表现。
- **客观备注**：技能主要提升模型上下文与代码生成质量，仍依赖 Gemini API/SDK 及相关服务；具体模型、参数与限制需以官方文档和技能版本为准。

---

## 每周趋势 #9 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `连续上榜`

⭐ 24,365 · 本周 +7,768 · TypeScript · AGPL-3.0

**定位：** 面向成年人的跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏，提供统一搜索、阅读播放、订阅与离线下载。

HentaiPark 是一个成人内容聚合客户端，面向成年用户，用于发现、阅读、观看与收藏多来源的二次元、三次元及媒体资源。它把多个第三方站点的内容整合到一个界面中，支持按站点、标签和媒体类型搜索，粘贴链接或番号直达作品，并提供漫画滚动/翻页/双页阅读、视频选集与倍速、音声朗读、小说书签标注等功能。应用可在 Android、iOS、Windows、macOS、Linux 和 Web 上使用，但 README 明确说目前只推荐 Android 手机版日常使用，其他端多为原型或试用阶段；各端之间没有自动同步。内容来自第三方站点，应用不托管原站内容。

**核心能力与机制：**
- 跨站检索：可按二次元、三次元和媒体类型筛选，多站搜索，并支持粘贴链接或番号直达作品。
- 阅读与观看：支持漫画滚动、翻页与双页阅读，视频选集、倍速和续播，小说书签、标注与朗读。
- 收藏与追更：可分组整理收藏、保留阅读进度、查看新章节，并订阅作者、频道与关键词。
- 离线与导出：可下载漫画、视频、音声、小说、帖子与文章附件及游戏资源，导入导出 CBZ，并导出已完成图集章节的 PDF。

- **技术生态**：TypeScript / Android / iOS / Windows / macOS / Linux
- **上手参考**：从 GitHub Releases 下载稳定版 v0.18.1（Android 推荐手机版，需 Android 7.0+，多数设备选 arm64-v8a）；iOS 需 iPadOS/iOS 15+ 并签名安装；Windows/macOS/Linux 按设备下载安装包或 ZIP；Web 可自行部署供一人使用。安装后在“发现”浏览或搜索，打开作品阅读/播放，收藏或下载。
- **适合人群**：适合需要在一个客户端聚合多个成人内容站点、并希望统一搜索、阅读/播放、订阅追更和离线下载的成年用户。进仓库可重点看 docs/PLATFORMS.md、docs/SITES.md 与功能/限制文档，确认各站点支持能力、登录/代理需求及备份与隐私边界。
- **客观备注**：内容来自第三方站点，功能与可用性因站点而异；需遵守当地法律与站点规则。部分功能依赖登录、代理或外部服务，图片反搜会发送图片，备份可能含凭据，需加密妥善。

---

## 每周趋势 #11 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 355,448 · 本周 +7,707 · Shell · MIT

**定位：** 一套面向真实工程师的 AI 编码代理技能集，用于对齐需求、控制流程并提升代码质量，适配多种编码代理。

这是一组可组合、可裁剪的代理技能（skill），由作者日常使用并从 .agents 目录提取，旨在解决编码代理常见失效：需求对齐不足、输出冗余、流程过重。与 GSD、BMAD、Spec-Kit 试图全面掌控流程不同，这些技能保持小而灵活，适用于任何模型，先用 grill-me 或 grill-with-docs 通过提问澄清需求，再配合其他技能处理领域建模、实现与审查。安装后需在每个仓库运行 /setup-matt-pocock-skills，配置问题追踪器、标签与文档存放位置；形态上可作为 Claude Code、Codex、GitHub Copilot、Gemini CLI 等代理的插件或通过 npx 安装到项目中。

**核心能力与机制：**
- /grill-me 与 /grill-with-docs 通过让代理先向开发者提问来对齐需求，减少代理误解后续开发导致的偏差。
- 技能设计为小、易适配、可组合，并声明可用于任何模型，便于按需修改和组合使用。
- 提供多代理安装方式：Claude Code、Codex、GitHub Copilot、Gemini CLI，以及通用 npx 安装器；部分插件可自更新。
- 安装后运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档保存位置，为后续代理工作提供上下文。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills 安装器
- **上手参考**：按代理安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 codex plugin add mattpocock-skills@mattpocock；其他代理可用 npx skills@latest add mattpocock/skills -a。安装后在代理中运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置。
- **适合人群**：适合经常使用 Claude Code、Codex 等编码代理、希望减少需求误解和流程过度约束的开发者。建议重点看 grill-me/grill-with-docs 的使用方式、/setup-matt-pocock-skills 的配置说明，以及各代理安装与更新差异。
- **客观备注**：依赖各编码代理的插件/市场机制，安装与更新方式不同；部分代理需手动更新或配置市场，技能内容需自行适配。

---

## 每周趋势 #12 · [commaai/openpilot](https://github.com/commaai/openpilot) · `连续上榜`

⭐ 66,568 · 本周 +2,160 · Python · MIT

**定位：** 面向汽车的开源机器人操作系统，主要升级325+款车型的驾驶辅助系统，需配合comma four硬件与车辆适配。

openpilot是comma开发的机器人操作系统，当前用于升级汽车驾驶辅助系统。它需要comma four等支持设备、车辆挂接线、兼容车辆和安装软件；普通用户可通过comma four安装包接入，开发者可在GitHub贡献代码或使用工具。README称其遵循ISO26262指南，并在每次提交运行软件在环测试，安全模型相关代码用C编写；实际用车前需确认车型支持与安装流程。

**核心能力与机制：**
- 定位为机器人操作系统，当前用于升级325+款支持车型的驾驶辅助系统。
- 使用需comma four设备、兼容车辆、车辆连接线和安装URL，普通车载安装非即插即用。
- 提供release、staging、nightly等分支，分别面向稳定发布、提前体验和开发版本。
- 强调安全与测试：遵循ISO26262指南，每次提交运行软件在环测试，opendbc为每款支持车型提供软件在环安全测试。

- **技术生态**：Python / C / Linux / ISO26262 / 软件在环测试 / 硬件在环测试
- **上手参考**：README未给出通用安装命令。车载使用需comma four、兼容车辆、车辆连接线，并按comma.ai/setup安装；可通过openpilot.comma.ai安装release版本，其他硬件运行不即插即用。
- **适合人群**：适合关注自动驾驶/驾驶辅助开源系统、硬件与车型兼容性的开发者和爱好者。建议重点看docs/CARS.md、安装与安全文档、opendbc及panda的代码严谨说明，并对比release与nightly分支。
- **客观备注**：需特定硬件、兼容车辆与连接线，安装和适配门槛高；仅README摘录，功能与安全表现不应脱离官方文档与测试结论判断。

---

## 每周趋势 #13 · [horizon-rust/horizon](https://github.com/horizon-rust/horizon) · `连续上榜`

⭐ 15,766 · 本周 +2,217 · Rust · Other

**定位：** 用 Rust 从零重写的 Minecraft 26.4.1 客户端与服务器，可打开原存档和接入现有 Java 服务器。

Horizon 是 Minecraft 26.4.1 的 Rust 全新实现，面向希望在现有世界和服务器上游玩的玩家。它提供生存、创造与硬核模式，包含相同地形、怪物、村民和红石；支持多人联机、LAN、邀请码与自建服务器，并自带模组系统、着色器包、更远地形、HDR、控制器支持和动态光。需要玩家自备 Minecraft: Java Edition 26.4.1 并启动一次，Horizon 会据此构建所需游戏文件。

**核心能力与机制：**
- 从零用 Rust 重写 Minecraft 26.4.1，可打开原有存档，并在 Horizon 或 Java 版服务器上联机。
- 提供专用服务器软件，主打高性能、低内存占用和接近即时的启动，并公开服务器基准测试。
- 支持模组、着色器包、1024 区块范围地形、HDR、控制器、图形预设和动态光等超越原版特性。
- 官方社区服务器 play.playhorizon.dev 运行在 Horizon Rust 上，Horizon 或任意 Java 26.3 客户端均可加入，无需模组。

- **技术生态**：Rust / Minecraft: Java Edition / 游戏模组系统 / 着色器包 / Voxel 引擎 / Linux / Windows / macOS
- **上手参考**：从 playhorizon.dev 或官方 Releases 获取 Horizon，安装 Minecraft: Java Edition 26.4.1 并启动一次；支持 Windows x64/ARM64、macOS 12+、Linux x86-64。README 未给出具体安装命令。
- **适合人群**：适合 Minecraft Java 玩家、服务器运营者和 Rust 游戏引擎关注者。建议重点看官方安装与托管文档、模组/着色器说明，以及服务器基准测试和性能对比。
- **客观备注**：需自备 Minecraft: Java Edition 并遵守 EULA；Horizon 并非 Mojang 官方产品，且 README 未说明所有平台/功能的成熟度。

---
