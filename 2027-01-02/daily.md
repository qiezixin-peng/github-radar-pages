# GitHub 每日趋势总榜 · 2027-01-02

> 数据来源：GitHub 每日趋势 15 + 每周趋势 10 + 7天新星 5（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) · `连续上榜`

⭐ 9,588 · 今日 +1,564 · Rust · GPL-2.0

**定位：** 一款 Rust 编写的 UEFI 预驱动工具，用于在 Windows/Linux/Hackintosh 等 EFI 启动系统中解锁被 NVIDIA 限制的 GeForce GPU 性能。

它在操作系统和驱动加载前运行，通过 UEFI 预驱动修复被厂商缩减的 GPU 计算单元：先用 SEC2 清理，再处理 FWSEC/WPR2，最后由签名 Booter 执行通用任意 PLM 攻击载荷。无需刷写 VBIOS，断电后恢复原状；README 称其已在多数 RTX 20/30/40 与 GTX 16 系列上验证，并报告张量吞吐最高约 2.6 倍、图像/视频生成提升 14–75% 等实测增益。

**核心能力与机制：**
- 从 U 盘启动，在驱动加载前修复被阉割的 GPU 计算单元，无需刷写 VBIOS，断电后恢复原状。
- README 称实测 FP16/BF16/TF32 张量吞吐最高约 2.6 倍，FP8 最高约 1.9 倍，图像/视频生成提升 14–75%，DirectML 推理算子最高 +94%，LLM prefill 最高 +19%。
- GTX 1650 TU106 版 1f0a 据称从 14 恢复到 36 SM，CUDA 核心 +157%，Tensor/RT 阵列随之恢复；RTX 20 支持 tpc_unlock 与 gpc_unlock，RTX 40 仅支持 plain [REC] 切口。

- **技术生态**：Rust / UEFI 预驱动 / NVIDIA GPU 解锁 / ReBAR / 大 BAR1 / Windows / Linux / Hackintosh / GPL-2.0
- **上手参考**：README 未给出具体安装命令；可按 Wiki 导航、GPU-Lookup 与 docs/faq.md 查找 USB 文件放置、回锁与睡眠、Secure Boot 等步骤。
- **适合人群**：适合希望恢复被缩减 GPU 计算性能的玩家、AI 推理/生成用户及 Hackintosh 用户；进仓库可重点看 docs/compatibility.md、逐卡实测与 Issue/Discussion 开核记录，并确认自己显卡型号与平台支持。
- **客观备注**：仅适用于 README 列出的部分 GPU/平台；增益受功耗墙、精度路径与硬件限制影响，可能存在不兼容、稳定性或安全约束风险。

---

## 每日趋势 #2 · [mattpocock/skills](https://github.com/mattpocock/skills) · `连续上榜`

⭐ 364,825 · 今日 +1,051 · Shell · MIT

**定位：** 一套面向真实工程师的 AI 编码代理技能集，用于对齐需求、控制流程并提升代码质量，适配多种模型与代理工具。

这是一个由作者日常使用、可裁剪可组合的代理技能集合，主打“真实工程”而非 Vibe Coding。README 指出，GSD、BMAD、Spec-Kit 等流程化方法可能夺走开发者控制权、让流程缺陷难排查，因此这些技能主张小而易适配、可组合，并声称可用于任何模型。安装方式因代理而异：Claude Code、Codex、GitHub Copilot、Gemini CLI 均有插件或命令入口，其他代理可用 npx skills 安装或直接编辑文件；通常还需在仓库中运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档保存位置。README 还强调先用 grill-me / grill-with-docs 进行深度提问对齐，再处理代理过度冗长等问题。

**核心能力与机制：**
- 以小型、可适配、可组合的技能形式提供工程流程，避免把整个开发流程完全交给某个框架。
- 提供 grill-me 与 grill-with-docs，先让代理向开发者提问对齐需求，减少需求理解偏差。
- 面向代理过度冗长等常见问题，主张用领域语言和领域模型约束表达与实现。
- 支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他代理，安装与更新方式因工具而异。

- **技术生态**：Shell / Claude Code / Codex / GitHub Copilot / Gemini CLI / npx skills
- **上手参考**：按代理安装：Claude Code 运行 claude plugin install mattpocock-skills@claude-plugins-official；Codex 运行 codex plugin marketplace add mattpocock/skills 并 codex plugin add mattpocock-skills@mattpocock；其他代理可用 npx skills@latest add mattpocock/skills -a。安装后在代理中运行 /setup-matt-pocock-skills 配置问题追踪器、标签和文档位置。
- **适合人群**：适合经常使用 Claude Code、Codex 等编码代理、希望减少需求对齐和流程失控问题的开发者。建议重点看 skills 下各技能的 SKILL.md、/setup-matt-pocock-skills 的配置说明，以及不同代理安装/更新差异。
- **客观备注**：技能依赖具体代理插件/安装器支持，更新与兼容性可能随工具版本变化；README 未说明许可证以外的商业或数据成本限制。

---

## 每日趋势 #3 · [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · `连续上榜`

⭐ 228,338 · 今日 +909 · TypeScript · AGPL-3.0

**定位：** 面向 AI Agent 的网页知识基础设施，能搜索、抓取网页并转成干净 Markdown 或结构化数据，接入现有 Agent 工作流。

Firecrawl 把网页接入 AI Agent：可搜索网页并获取结果全文，抓取任意页面，输出清洁 Markdown、结构化 JSON、截图等，减少 Agent 消耗的 token。它还能对已抓取页面进行交互，如点击、导航和操作，并提供自主数据收集的 Agent 能力。使用方式包括本地单二进制、云端服务和自托管服务器；本地模式提供 MCP 服务器和 localhost API，云端增加搜索、Alexandria 数据源、Interact 和 Agent。

**核心能力与机制：**
- 抓取网页并转为清洁 Markdown、结构化 JSON、截图等，适合减少 Agent 输入 token。
- 支持搜索网页并返回带 URL、标题和 Markdown 正文的结果，便于 Agent 直接消费。
- 提供 Interact 能力，可在已抓取页面上用提示或代码点击、导航和操作。
- 提供 Firecrawl Local、Cloud 和自托管三种形态，Local 含 MCP 服务器与 localhost API。

- **技术生态**：TypeScript / MCP / Markdown / REST API / CLI / SDK
- **上手参考**：可先无需注册或 API Key 试用：npx -y firecrawl-cli@latest scrape https://firecrawl.dev；也可用 Python/Node SDK、cURL 或 CLI 调用搜索、抓取等接口。
- **适合人群**：适合正在给 AI Agent 接入网页数据、需要可抓取内容与搜索结果的开发者。建议重点看 Local 与自托管部署文档、API 参数及搜索/抓取/交互能力的差异。
- **客观备注**：云端与数据源能力可能依赖付费 API 或额度；本地/自托管需自行基础设施，AGPL-3.0 许可也需在部署或分发时注意。

---

## 每日趋势 #4 · [t8y2/motty](https://github.com/t8y2/motty) · `新上榜`

⭐ 6,905 · 今日 +124 · Go · Apache-2.0

**定位：** 一款 Go 桌面 SSH 客户端，把终端、SFTP、端口转发、VNC/RDP 和 AI 助手整合进一个原生窗口，支持 Docker 浏览器版。

Motty 是一个桌面 SSH 客户端，面向需要频繁连接远程主机的开发者和运维人员。终端、SFTP 文件面板、端口转发、远程桌面和 AI 助手共用一个窗口，避免为文件或屏幕切换第二个应用或浏览器标签页。核心架构是原生 Go 桌面应用（无 webview），支持分屏、SSH 配置导入、AES-256-GCM 密码库、Mosh 终端，以及可通过 SSH 承载的 VNC/RDP。也提供 Docker 镜像的浏览器版，适合 NAS、无头服务器或不想装桌面环境的机器。

**核心能力与机制：**
- 终端、SFTP、端口转发、VNC/RDP 和 AI 助手在同一窗口内协同，AI 可读取同一终端会话。
- 支持分屏并在旁边显示主机 CPU、内存、磁盘和网络信息；主机可分组、打标签、上色并图标化，可从 OpenSSH、PuTTY、MobaXterm 等导入。
- 端口转发支持本地、远程、SOCKS5、HTTP CONNECT 和远程 SOCKS5，默认绑定回环地址，可保存并按需启动，隧道随所属 SSH 标签页停止。
- SSH 主机可使用 Mosh 保持会话，适应 Wi-Fi、热点和 VPN 变化，并在慢链路下提前显示输入；VNC/RDP 可通过 SSH 连接仅监听本机的服务器。

- **技术生态**：Go / Docker / SSH / SFTP / Mosh / VNC/RDP
- **上手参考**：从 Releases 下载对应平台包（macOS .dmg/.zip，Windows 安装程序或便携 zip，Linux .deb/.rpm/.tar.gz/.AppImage）后安装启动；也可用 Docker 运行 t8y2/motty-web:latest，映射 8090 端口并挂载 /data 数据卷，随后打开 http://localhost:8090 登录使用。
- **适合人群**：适合经常连接多台服务器、希望在一个窗口管理文件、终端、隧道和远程桌面的开发者/运维。建议重点看 docs/remote-desktop.md 了解 VNC/RDP 限制，以及 docs/mosh.md 了解 Mosh 会话不携带的内容，并核对发布说明中各平台实测情况。
- **客观备注**：VNC/RDP 实现有明确功能限制，Mosh 会话不携带部分状态；Linux 包未签名，Docker 暴露前需配置 TLS 与安全 Cookie，AI 功能可能依赖外部模型服务。

---

## 每日趋势 #5 · [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) · `连续上榜`

⭐ 42,474 · 今日 +45 · Rust · MIT

**定位：** 一款 Rust 编写的终端工具，自动检测 CPU、内存、GPU 与 VRAM，推荐适合你硬件运行的开源 LLM 模型与量化方案。

llmfit 通过读取系统配置（CPU 核心、内存、GPU 显存、统一内存及加速器）来评估各开源 LLM 的可行性，结合参数量、上下文长度与量化格式（GGUF、AWQ、GPTQ、EXL2）估算显存占用与吞吐，按质量、速度、适配与上下文维度打分。它提供交互式 TUI（默认）与经典 CLI，也有 Web 面板与 REST API，支持多 GPU、MoE 架构及动态量化选择，并可接入 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时。

**核心能力与机制：**
- 自动检测 CPU、内存、GPU 显存与统一内存，覆盖 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI 等加速环境。
- 基于模型参数量、上下文长度与量化格式估算内存占用与 tokens/s，并在适配表中用实测测量结果替换估算值。
- 内置集群模式，可对接 Kubernetes、Ray 仪表盘或 cluster.toml，排列模型副本并估算并发会话占用的 GPU。
- 提供 TUI、CLI、Web 面板与 REST API（/api/v1/system、/api/v1/models），便于自动化与编排集成。

- **技术生态**：Rust / TUI / Web Dashboard / REST API / GGUF / Ollama / llama.cpp / MLX
- **上手参考**：README 截断仅显示安装方式：Windows 可用 winget install --exact --id AlexsJones.llmfit 或 scoop install llmfit；macOS/Linux 提供 Homebrew 等预构建二进制安装，具体命令在 README 其余部分。
- **适合人群**：适合希望在本地或集群上部署开源 LLM、想先判断硬件能跑哪些模型与量化级别的开发者与运维。建议重点看硬件检测与模型兼容引擎的实现、benchmark 贡献流程，以及 cluster 模式的调度逻辑。
- **客观备注**：性能与适配结论依赖硬件与运行时配置，估算可能不准；基准测试需下载模型并实际服务，耗费磁盘、网络与计算资源。

---

## 每日趋势 #6 · [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) · `连续上榜`

⭐ 28,371 · 今日 +362 · Python · Apache-2.0

**定位：** MiniCPM-o 5.5 是 OpenBMB 推出的 35B-A3B MoE 全双工多模态 Agent 模型，可边听边看边说、边推理边调用工具，面向实时交互与自主行动。

MiniCPM-o 5.5 面向需要实时感知与行动的场景：它持续处理实时视频和音频，同时进行语音交互、推理和工具调用，并用 OmniAgent-Flow 通过时分复用把多模态输入、语音、推理与工具调用编排到同一时间轴，支持用户插话或意图变化时即时调整。它可作为实时前端，把电脑操作和长任务交给后端模型或 Agent 协作；README 还提到本地 M4 iPad 推理与多种推理/硬件生态，但明确其自身尚不支持端到端电脑操作，需配合 CPM-o Desktop 等后端能力。

**核心能力与机制：**
- 用 OmniAgent-Flow 与时分复用把实时视频、音频、语音、推理和工具调用交错到一条时间轴，并在工具运行时继续观看和对话。
- README 称其在 Omni-StreamingEval 得 76.6、FDB v1.5 得 86.4、FDB v3 得 60.0，并称超越多个实时/全双工模型。
- 通过 DuFlex 调整多模态上下文、提示和工具，可改变监控内容、说话或静默时机，以及输出语音或结构化 UI。
- 可把电脑使用和长任务交给后端模型/agents，并经 CPM-o Desktop 与 AgentBus 共享内存派发、更新或取消任务。

- **技术生态**：Python / PyTorch Transformers / MoE 35B-A3B / vLLM / vLLM-Omni / SGLang-Omni / llama.cpp-omni
- **上手参考**：README 提供模型权重（Hugging Face/ModelScope，含 BF16、GGUF、AWQ、GPTQ）与推理方式（Transformers、llama.cpp-omni、SGLang-Omni、vLLM/vLLM-Omni），并指向 API、平台、Desktop App 与本地 demo SKILL；具体安装命令未在节选中给出。
- **适合人群**：适合关注实时全双工多模态交互、语音/视频/工具调用和本地/服务端部署的开发者。建议重点看 OmniAgent-Flow、DuFlex、CPM-o Desktop/AgentBus 的说明，以及 README 给出的基准与硬件/推理生态对照。
- **客观备注**：README 称其自身不支持端到端电脑操作，需配合后端模型/agent；依赖特定推理框架、硬件与量化/内存优化，基准与本地延迟数据以 README 宣传为准。

---

## 每日趋势 #7 · [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) · `连续上榜`

⭐ 56,463 · 今日 +444 · TypeScript · AGPL-3.0

**定位：** 面向 Web 应用与 API 的自主 AI 渗透测试工具：先分析源码找攻击路径，再用浏览器自动化和 CLI 工具对运行中的目标发起真实利用，只有能复现的漏洞才进报告。

Shannon 由 Keygraph 开发，定位是自主 AI 渗透测试员。它结合源码分析与实时攻击：读取代码识别潜在攻击向量，再用浏览器自动化和命令行工具对正在运行的应用及 API 执行真实利用，最终只包含有可用 PoC 的漏洞，口号是“No exploit, no report”。它以本地 CLI 形式开源运行，可通过 npx 启动交互式向导完成设置与首次渗透测试；同一 agent 也支撑 Keygraph 的 Pro/Enterprise 商业版本。README 强调它用于补充而非替代人类渗透测试与红队，适合在每次构建或发布前按需做自动化安全检查。

**核心能力与机制：**
- 结合源码分析与浏览器自动化、命令行工具，识别攻击路径并对运行中的 Web 应用和 API 执行真实利用。
- 只报告有可用证明概念（PoC）的漏洞，强调“No exploit, no report”，减少误报。
- 可按构建或发布触发，主张弥补年度渗透测试与持续交付之间的安全覆盖缺口。
- 提供 GitHub Actions 等 CI/CD 集成方向，并支持本地 CLI 运行；README 还提到工作树直接扫描、扫描限额与 OpenAI 网络访问检查等注意事项。

- **技术生态**：TypeScript / AI Agent / LLM / 浏览器自动化 / 命令行工具（CLI） / CI/CD（GitHub Actions） / Web 应用与 API 安全
- **上手参考**：安装 Node 环境后，在终端运行 `npx @keygraph/shannon@latest`，由交互式启动向导引导设置并执行首次渗透测试；具体前置依赖与配置以 README/文档为准。
- **适合人群**：适合 DevSecOps、AppSec 与希望把自动化渗透测试纳入构建/发布流程的团队；建议重点看源码分析与浏览器/CLI 利用如何协同、报告与 PoC 校验，以及 CI/CD 集成与安全范围限制。
- **客观备注**：需对运行中的目标发起真实利用，可能影响业务与数据；依赖 AI/模型服务与网络访问，扫描成本与时长需控制，且不应替代人工渗透测试。

---

## 每日趋势 #8 · [soxoj/maigret](https://github.com/soxoj/maigret) · `连续上榜`

⭐ 43,753 · 今日 +684 · Python · MIT

**定位：** 仅凭用户名就能在 30,000+ 网站上查找账户并汇总个人资料的 OSINT 命令行工具，面向调查人员与开发者。

Maigret 是一个 Python 编写的 OSINT 工具：给定一个用户名，它会在大量站点上检查账户存在性，并从个人主页或站点 API 提取公开信息、关联其他账户，支持递归搜索发现的用户名与 ID。默认运行只检查流量排名前 500 的站点，可用 -a 扫描全部站点或用 --tags 按站点分类/国家筛选；它内置并可自动更新站点数据库，支持 Tor/I2P、检测并部分绕过限流/屏蔽/CAPTCHA，提供 Web 界面以图形浏览结果并导出报告，也可通过 --ai 调用 OpenAI 兼容 API 生成简要调查摘要。

**核心能力与机制：**
- 支持 30,000+ 网站；默认检查流量排名前 500 站点，-a 扫描全部，--tags 按分类或国家筛选。
- 从个人资料页和站点 API 提取账户持有人公开信息，并发现并链接其他账户。
- 可基于发现的用户名和其他 ID 递归搜索；可检测并部分绕过屏蔽、审查与 CAPTCHA。
- 每 24 小时从 GitHub 自动更新站点数据库，离线时回退内置数据库；支持 Tor/I2P 并能检查域名。

- **技术生态**：Python 3.10+ / CLI / OSINT / Web 界面 / OpenAI 兼容 API / Tor/I2P
- **上手参考**：确保 Python 3.10 或更高，然后执行 pip install maigret，运行 maigret YOUR_USERNAME；也可用 Telegram bot 或 Cloud Shell，无需本地安装。
- **适合人群**：适合需要批量用户名账户排查的 OSINT/安全调查人员与开发者；建议重点看站点数据库与自动更新、-a/--tags 扫描范围、提取与递归搜索逻辑，以及 Web 界面和报告导出。
- **客观备注**：依赖公开网页与站点接口，可能受反爬、CAPTCHA、地区限制或站点变更影响；--ai 需自备 OpenAI 兼容 API 并产生调用成本。

---

## 每日趋势 #9 · [google/osv-scanner](https://github.com/google/osv-scanner) · `新上榜`

⭐ 12,631 · 今日 +144 · Go · Apache-2.0

**定位：** Go 编写的开源漏洞扫描器，基于 OSV.dev 数据库，扫描项目依赖、容器镜像与 Linux 系统包，找出影响项目的已知安全问题。

OSV-Scanner 是 Google 维护的 CLI 安全扫描工具，作为 OSV 数据库的官方前端，结合 OSV-Scalibr 库解析项目依赖并比对已知漏洞。它可递归扫描源码目录中的 lockfile 与包文件（如 package.json、go.mod、pom.xml），也支持容器镜像分层感知扫描以及 Linux 系统包检测，并提供基于依赖深度、最低严重程度、修复策略等条件的升级建议。适合在 CI 或本地开发流程中集成，覆盖多种语言与包管理器。

**核心能力与机制：**
- 基于 OSV.dev 开放漏洞数据库，每个告警来自 GitHub Security Advisories、RustSec、Ubuntu 安全通知等权威来源。
- 使用 OSV-Scalibr 解析依赖，支持 11+ 语言生态与 19+ 锁文件类型，并可检测 vendored C/C++ 代码。
- 提供调用分析，判断漏洞函数是否实际被项目使用，以减少误报；支持容器镜像分层感知扫描。
- 给出包版本升级建议，可按依赖深度、最低严重程度、修复策略等条件筛选。

- **技术生态**：Go / OSV-Scanner / OSV-Scalibr / OSV.dev / CLI / 容器镜像扫描
- **上手参考**：从 GitHub Releases 下载对应平台预构建二进制，或执行 CGO_ENABLED=0 go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest 安装；然后运行 osv-scanner scan source -r /path/to/your/dir 递归扫描。
- **适合人群**：适合使用开源依赖并希望把依赖漏洞检查接入 CI/CD 的开发者与安全团队；建议重点看支持的语言/锁文件列表、容器扫描与调用分析误报处理文档，并对比实际项目误报与修复建议。
- **客观备注**：依赖 OSV.dev 数据库与外部服务数据，扫描结果受支持生态、锁文件完整性及调用分析覆盖范围影响；容器与系统包扫描可能需要相应环境或权限。

---

## 每日趋势 #10 · [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird) · `新上榜`

⭐ 73,615 · 今日 +161 · Rust · BSD-2-Clause

**定位：** 一个基于 Web 标准的独立浏览器引擎项目，主打多进程沙箱架构，面向希望体验独立浏览器的用户。

Ladybird 是一个自研、独立的 Web 浏览器，核心是基于 Web 标准的新式渲染引擎，目标是构建可用于现代 Web 的完整浏览器。它采用多进程架构：主 UI 进程、WebContent 渲染进程，以及负责网络、图片解码、合成和媒体的辅助进程；不同站点的文档运行在各自渲染进程中并沙箱隔离，图片解码和网络连接也按站点出进程，旨在降低恶意内容影响。许多底层库源自 SerenityOS，包括 LibWeb、LibJS、LibWasm、LibTLS、LibHTTP、LibGfx、LibMedia、LibCore、LibIPC 等。当前为 alpha 阶段，部分网站可能不可用、也可能崩溃。

**核心能力与机制：**
- 采用多进程架构，包含主 UI、WebContent 渲染及网络、解码、合成、媒体等辅助进程。
- 不同站点文档分属独立渲染进程并沙箱隔离，图片解码和网络连接按站点出进程以增强鲁棒性。
- 核心组件包括 LibWeb 渲染、LibJS JavaScript、LibWasm WebAssembly、LibTLS/HTTP、LibGfx、LibMedia、LibCore、LibIPC 等。

- **技术生态**：Rust / LibWeb / LibJS / LibWasm / LibTLS / LibHTTP
- **上手参考**：从 ladybird.org/download 下载 Linux、macOS 或 Windows 的 alpha 版本；也可按 Documentation/BuildInstructionsLadybird.md 自行构建。
- **适合人群**：适合关注独立浏览器、浏览器引擎与多进程安全架构的开发者；建议重点看 ProcessArchitecture、BuildInstructions 及贡献文档，并了解 alpha 阶段的兼容性与崩溃表现。
- **客观备注**：仍为 alpha 软件，部分网站可能无法工作且会偶发崩溃；构建或使用可能依赖平台工具链，需自行评估稳定性。

---

## 每日趋势 #11 · [unslothai/unsloth](https://github.com/unslothai/unsloth) · `连续上榜`

⭐ 86,599 · 今日 +200 · Python · Apache-2.0

**定位：** 一款桌面应用，可在 Windows、Linux 与 macOS 上本地运行和训练 LLM、扩散模型，面向个人开发者与研究者。

Unsloth 提供桌面应用，用于本地运行与训练大语言模型、扩散及其他模型，支持 GGUF、MLX、NVFP4、FP8 等格式，并覆盖 Qwen、DeepSeek、Gemma、FLUX 等模型。README 称其可通过自定义内核与自动 MoE/engram 卸载提升推理速度，并支持多 GPU、NVIDIA、AMD、Intel、CPU 与 Vulkan 后端；训练方面主张 2 倍更快、70% 更低显存且无精度损失。它还连接 Claude Code、Codex、MCP、浏览器与电脑使用、RAG、LAN/远程访问与 OpenAI 兼容 API，运行形态以桌面应用为主，另有安装脚本、Docker 与 Homebrew 等方式。

**核心能力与机制：**
- 支持本地运行和训练 LLM、扩散、决策、嵌入、视频与音频模型，覆盖 Qwen4、DeepSeek-V4.1、Gemma 4、FLUX 3 等。
- 称使用自定义内核和自动 MoE/engram 卸载提升推理速度，并给出 RTX 5090 上 Qwen4 400 tok/s 的示例。
- 提供 Claude Code、Codex、MCP、工具调用与代码执行，以及沙箱限制模型命令文件访问。
- 训练支持 LoRA、QLoRA、全参数微调、预训练、RL、GRPO、DPO 与 FP8，并主张 2 倍速度、70% 更低显存。

- **技术生态**：Python / LLM 微调 / GGUF / MLX / NVFP4 / FP8
- **上手参考**：从 Unsloth 官网或 GitHub Releases 下载桌面应用；也可使用 macOS/Linux/WSL 的 curl 安装脚本、Windows 的 irm 脚本、Docker 镜像、Homebrew 或 Winget 安装。
- **适合人群**：适合希望在本地运行/微调模型、并连接 Claude Code 等代理工具的开发者与研究者。可重点看桌面应用功能、模型与训练支持列表，以及推理/训练速度与显存对比的原始文档。
- **客观备注**：README 含大量版本与性能宣传，具体效果取决于硬件、模型与配置；部分功能依赖云服务或外部集成，安装与兼容性需按平台核实。

---

## 每日趋势 #12 · [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech) · `新上榜`

⭐ 14,752 · 今日 +195 · Python · Apache-2.0

**定位：** 一个可在本地全程运行的低延迟语音对话代理，用开源模型构建，无需 API key 或云服务。

它把 VAD、语音识别、语言模型和语音合成串成一条可替换的本地管线，默认使用 Silero VAD、Parakeet TDT、Qwen3.5-4B 和 Qwen3-TTS；一条命令启动后可直接对话，首次运行会下载模型。服务端通过 WebSocket/WebRTC 提供 OpenAI Realtime 协议，兼容面向该协议构建的应用；它也被用作 Reachy Mini 机器人的对话后端。

**核心能力与机制：**
- 默认管线为 Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS，且各阶段可替换。
- 通过 WebSocket 和 WebRTC 提供 OpenAI Realtime 协议，适配面向 OpenAI Realtime API 的应用。
- 支持本地音频对话，可用 --echo-cancellation 减少扬声器回声并保持语音打断；headphones 不需要。
- README 称其已在生产中作为数千个 Reachy Mini 机器人的对话后端。

- **技术生态**：Python / Silero VAD / Parakeet TDT / Qwen3.5-4B / Qwen3-TTS / WebSocket / WebRTC
- **上手参考**：使用 CPython 3.11–3.14（推荐 3.11），创建并激活 venv，执行 pip install speech-to-speech，再运行 speech-to-speech local 开始对话；首次运行会下载模型，Linux 可能需先安装 libportaudio2 和 libsndfile1。
- **适合人群**：适合希望在本地搭建语音助手、或复用 OpenAI Realtime 协议应用的开发者；建议重点看管线与组件替换文档、音频设备与回声取消说明，以及 Linux/macOS 兼容与模型后端限制。
- **客观备注**：依赖本地模型与音频设备，首次运行需下载模型并耗时；Linux 默认 TTS  wheel 面向 CUDA 12.8 和 Ubuntu 24.04，Windows 不在兼容矩阵内，平台与后端支持需自行核对。

---

## 每日趋势 #13 · [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) · `连续上榜`

⭐ 9,134 · 今日 +309 · Go · MIT

**定位：** 面向后台任务、AI 代理与耐用工作流的编排引擎，支持 Python、TypeScript、Go、Ruby，云端或自托管使用。

Hatchet 是一个用于大规模编排后台任务、AI 代理和耐用工作流的平台，提供队列、自动重试、持久化、实时监控、告警与日志。它支持 Python、TypeScript、Go、Ruby 应用，可通过 Hatchet Cloud 或自托管使用；其核心设计是用 Postgres 作为任务运行时和可观测性的持久层，便于自托管。典型形态是服务端/云平台加 SDK/CLI，用户定义任务与工作流，由 Hatchet 调度执行。

**核心能力与机制：**
- 支持一次性后台任务，含 fire-and-forget 与带订阅的 fire-and-wait 模式。
- 可配置重试策略，支持可选指数退避，并提供 cron 与定时运行。
- 用 DAG 构建数据管道与简单工作流，并支持耐用任务、耐用睡眠和事件等待等暂停/恢复条件。
- 提供优先级、限流、基于动态键的并发策略与 worker slots，用于调度与资源控制。

- **技术生态**：Go / Postgres / Docker / Hatchet CLI / Python / TypeScript / Ruby SDK / Hatchet Cloud
- **上手参考**：安装 Hatchet CLI（需本地 Docker）：curl -fsSL https://install.hatchet.run/install.sh | bash，然后 hatchet --version 检查，hatchet server start 启动本地服务；也可注册使用 Hatchet Cloud。
- **适合人群**：适合需要可靠后台任务、AI 代理编排和可观测性的开发者与团队；建议重点看自托管文档、任务/DAG 与重试/调度能力，以及 Cloud 与自托管的差异。
- **客观备注**：自托管需 Docker 等基础设施，云方案可能涉及商业服务依赖；具体功能与成本以官方文档和部署方式为准。

---

## 每日趋势 #14 · [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) · `新上榜`

⭐ 5,871 · 今日 +177 · Python · Apache-2.0

**定位：** NVIDIA 的多层 AI Agent 技能与插件评估框架，面向开发者，通过质量、安全、兼容性和实际影响检查，帮团队把评估集成到 CI。

SkillEvaluator 用于评估 AI Agent 技能与插件：技能是按 Agent Skills 规范组织的指令与支持文件夹。它提供多层校验，先做静态质量与安全检查，再比较有无技能的运行差异，衡量技能对任务结果的实际影响。CLI 可在终端、CI 或 agent 中使用；无 API key 时可运行静态质量检查，完整安全与代码完整性检查可用 SkillSpector、Gitleaks、Bandit 及可选 Semgrep 等工具补充，并提供可复用 CI 模板。

**核心能力与机制：**
- 提供 500+ 条静态规则与检测模式，可在无 LLM key 的情况下检查技能质量、schema、版本、PII、许可证、Unicode 与脚本问题。
- Harness check 无需 API key 或 agent 运行，检查 agent 是否加载技能，并展示 Claude Code、Codex、OpenCode、Hermes、OpenClaw、Copilot CLI 等版本化 profile 的兼容结果。
- 完整模式可做去重与 live agent evaluation，通过比较有/无技能的运行来测量技能提升；另有 synthetic evaluation dataset generation 等能力。
- 提供 CI 模板与 `skillevaluator ci init`，可在 GitHub 仓库生成 setup PR，把质量与安全检查放到合并前自动执行。

- **技术生态**：Python / CLI / GitHub Actions / CI 模板 / Agent Skills 规范 / SkillSpector / Gitleaks / Bandit / Semgrep
- **上手参考**：Python 3.12–3.14 环境下执行 `pip install skillevaluator`（或 `uv tool install --python 3.13 skillevaluator`），然后运行 `skillevaluator validate ./my-skill --tiers 1` 做基础检查；无 key 时也可运行 `skillevaluator quality-check ./my-skill`。
- **适合人群**：适合使用 Agent Skills 的开发者、CI 维护者和安全/质量团队，重点看 Tier 1 检查清单、Harness compatibility 输出，以及如何用 CI 模板把检查接入现有仓库；live evaluation 需按文档配置 NVIDIA Build 等额外依赖。
- **客观备注**：完整安全与真实 agent 评估可能依赖外部工具、NVIDIA Build key 或运行环境；静态质量检查不能替代发布证据与实际影响验证。

---

## 每日趋势 #15 · [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) · `新上榜`

⭐ 56,690 · 今日 +397 · JavaScript · Other

**定位：** 面向 React/Next.js 开发者的动画组件库，提供 220+ 免费可定制组件与背景，并支持通过 MCP 让 AI 代理查找安装。

React Bits 是一个开源 React 动画组件库，主打让网页更有记忆点。组件按文本动画、通用动画、组件、微交互和背景六类组织，每个组件都带带交互演示，并提供 JavaScript/TypeScript、CSS/Tailwind 两种实现方式。使用 shadcn CLI 或 jsrepo 按需添加，也可通过 MCP 服务器让 Claude Code、Cursor、Codex 等编码代理查找并安装组件；另有付费 Pro 版，含更多组件、营销区块、模板和 Agent Kit。

**核心能力与机制：**
- 提供 220+ 免费动画组件与背景，覆盖文本动画、交互动画、卡片/轮播/画廊、按钮开关等小组件及渐变/粒子/网格/着色器背景。
- 每个组件均带带实时控制演示，并支持 JS/TS 与 CSS/Tailwind 两种样式与语言组合，便于按项目技术栈接入。
- 通过 shadcn CLI 或 jsrepo 按需添加组件，也可配置 MCP 服务器，让 Claude Code、Cursor、Codex、VS Code、Antigravity 等代理查找和安装。
- 附带 Background Studio、Center Stage、Shape Magic、Texture Lab、Sound Lab 等浏览器工具，可预览、调参并导出代码、图片、视频、音频等素材。

- **技术生态**：React / Next.js / JavaScript / TypeScript / CSS / Tailwind CSS
- **上手参考**：可使用 shadcn CLI 添加组件，例如 npx shadcn@latest add @react-bits/SplitText-TS-TW；也可用 npx jsrepo@latest add https://reactbits.dev/r/SplitText-TS-TW。若需代理协助，可按文档配置 shadcn MCP 并连接 Claude Code、Cursor 等客户端。
- **适合人群**：适合正在构建需要动画和视觉细节的 React/Next.js 网页产品，或希望让 AI 代理直接组装组件的开发者。建议重点看组件分类与安装/ MCP 文档，比较 JS/TS、CSS/Tailwind 组合及免费与 Pro 版差异。
- **客观备注**：免费组件与付费 Pro 版范围不同，部分功能、模板或 Agent 能力可能需付费；使用前需确认组件许可、依赖与项目兼容性。

---

## 每周趋势 #1 · [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · `连续上榜`

⭐ 16,702 · 本周 +9,273 · Python · MIT

**定位：** 面向 AI 编程助手的 2D 游戏素材技能包，用自然语言生成像素角色、精灵表、动画、瓦片地图和可玩游戏，并导出到 Godot、Unity 与 Tiled。

ASF 是一套可安装到 Claude Code、Codex、Grok、Antigravity 等 AI 编程工具中的“agent skills”，让 AI 按风格指令生成 2D 游戏美术与关卡，而不是只生成图片。README 称其由 Claude 负责编排与逐像素修正、Codex 负责绘制，生成角色、动作、场景、特效并组合成可在浏览器播放的小游戏；用户先让 agent 用三到四种风格试画一小块场景，再选定风格后统一延续。输出可导出到 Godot、Unity 和 Tiled，适合游戏原型、像素素材与可玩演示。

**核心能力与机制：**
- 同一场战斗可生成 8 种风格，含 8 位/16 位像素、可爱手持、HD-2D、移动端 RPG、黑白与墨水等风格，并强调风格有自己的角色、地点、动作与特效。
- 以逐帧绘制方式生成动作：README 称 AI 绘制每一帧，并展示八张绘图并排后播放；角色可有多个外观、武器和待机动作。
- 可组装完整战斗场景：README 提到背景、地面、门、树、灯、植物、月亮、Boss、伙伴、主角与特效等多层，以及可拆分再组合的资产。
- 提供浏览器可玩游戏与免费试用：README 提到 HUNDRED BONES 的浏览器试玩版含两个 Boss，并支持英文与中文；但该游戏代码与艺术不属于本仓库或许可证。

- **技术生态**：Python / Claude Code / Codex / Grok / Antigravity / Godot / Unity / Tiled
- **上手参考**：README 给出安装命令：npx skills add 0x0funky/agent-sprite-forge -g --skill "*" -a claude-code codex；安装后开启新会话并描述想要的 2D 游戏素材或游戏。README 未列出更多前置依赖或具体启动步骤。
- **适合人群**：适合正在用 Claude Code、Codex 等工具做像素游戏原型、游戏素材或可玩演示的开发者；进仓库可重点看风格生成、逐帧动画、资产导出与浏览器游戏示例的文档，并核对其与自己工作流的兼容性。
- **客观备注**：依赖所用 AI 订阅或服务，README 称一个 AI 订阅即可、无需 API key；生成质量与风格一致性可能受模型与提示影响，且示例游戏不属于本仓库许可范围。

---

## 每周趋势 #2 · [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · `连续上榜`

⭐ 25,279 · 本周 +7,767 · Python · MIT

**定位：** Horizon 是一款用 AI 构建的个人新闻雷达，聚合多源信息并按你的偏好筛选、去重，生成中英文每日简报。

Horizon 把分散在 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等来源的内容集中起来，经过评分、阈值过滤、话题去重与配额平衡，再用 LLM 生成带背景、影响和社区讨论的本地化 Markdown 简报。核心是“Processing Profiles”：为技术新闻、工程深度、财经、AI 创作者、飞行模拟、科学研究等内容分别设定评分标准与输出结构，可按来源绑定或让 AI 自动选择，也可复制配置文件用 Markdown 编辑。可通过 CLI 运行全流程，也可通过 MCP 供 AI 助手调用单个阶段；结果可发布到 GitHub Pages，或推送到邮件、微信、Webhook 等。

**核心能力与机制：**
- 支持 RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等多源聚合，并可抓取部分评论或正文。
- 可自定义 0–10 评分标准与单项阈值，按 profile 去重合并重复报道，并控制总长度及分类/profile 配额。
- 用 Markdown 提示词与 JSON 块定义摘要、背景、解决方案或要点，并可调用历史简报检索、网页背景和社区讨论补充上下文。
- 生成中英文 Markdown 简报，支持 GitHub Pages、邮件、微信和 Webhook 等投递方式。

- **技术生态**：Python / LLM / MCP / RSS/Atom / Markdown / GitHub Pages
- **上手参考**：README 节选未给出具体安装命令；可参考仓库配置指南与 MCP 集成文档，按 config.json 配置来源与 profile 后运行 CLI，或通过 MCP 客户端调用。
- **适合人群**：适合希望把多源信息聚合、筛选和解读成可读每日简报的开发者与信息爱好者；建议重点看 Processing Profiles 配置、来源支持与 MCP 集成文档，并对比不同评分标准下的简报质量。
- **客观备注**：依赖 LLM 服务与多源抓取，可能涉及 API 成本、网络访问及各平台抓取限制；具体部署与费用需按配置确认。

---

## 每周趋势 #3 · [opendatalab/MinerU](https://github.com/opendatalab/MinerU) · `连续上榜`

⭐ 91,011 · 本周 +5,320 · Python · Other

**定位：** MinerU 能把 PDF、Office、扫描件等复杂文档转成 LLM 友好的 Markdown 或结构化 JSON，适合 Agent 读取和解析。

MinerU 面向文档解析，支持 PDF/OFD、Office、WPS、OpenDocument、Apple iWork、LaTeX、EPUB、网页及扫描图片，OCR 后输出 Markdown 或结构化 JSON，可提取文本、表格、公式和图形，并按长文档分段处理、保留原页或块引用。它可本地运行，也提供 Web 预览和 AI Agent 技能；解析分 flash、basic、standard、advanced 等层级，权衡质量、速度与资源。

**核心能力与机制：**
- 支持不先转 PDF 直接解析 Office、WPS、OpenDocument 和 Apple iWork 文件，并处理 RTF、CSV/TSV、LaTeX、EPUB 和网页文档。
- 可对扫描件和图片运行 OCR，自动校正扫描/照片的倾斜与透视变形，处理超高、超宽和折叠文档。
- 输出 Markdown 或结构化 JSON，提取文本、表格、公式和图形，适合长文档分段读取并引用原页或块。
- README 称 MinerU 4.5 Basic 在 OmniDocBench 1.6 得 93.07，模型包约 400 MB，并称默认基础包在部分 GPU/CPU 场景提升解析速度。

- **技术生态**：Python / OCR / 布局分析 / Markdown/JSON / ONNX / WebUI
- **上手参考**：README 提供在线演示与本地快速开始；也可通过 `npx skills add opendatalab/MinerU --skill mineru --global --yes` 安装 Agent Skill，再用 MinerU CLI 解析文档。具体安装命令以 README 完整内容为准。
- **适合人群**：适合需要把 PDF、扫描件和 Office 文档交给 AI Agent 做摘要、表格/公式提取和引用的开发者。建议重点看解析层级与格式限制文档、CLI 安装与本地运行配置，并对比不同层级的质量与速度。
- **客观备注**：README 未列明明确限制；但解析质量与速度取决于文档类型、层级和硬件，且在线演示受 ZeroGPU 限制，仅提供 flash/basic 层级。

---

## 每周趋势 #4 · [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · `连续上榜`

⭐ 18,372 · 本周 +7,012 · Python · MIT

**定位：** rae 能把无 API 网站逆向成类型化 API 客户端，适合想自动调用网页数据、无需手工抓包的开发者。

rae 面向没有官方 API 的网站：用户说明需求后，工具会读取页面背后的网络请求，生成你指定语言的类型化 API 客户端，并验证其能正常工作。它可在本地运行，并接入 Claude Code、Codex、Cursor、OpenCode、Copilot 等你已用的代理/编辑环境，核心价值是把“浏览网站”转为可复用的 API 调用。README 未展开具体架构与输出格式。

**核心能力与机制：**
- 能读取网页背后的请求，推断网站交互对应的接口调用。
- 可生成用户指定语言的类型化 API 客户端，便于代码中直接调用。
- 内置校验步骤，检查生成的客户端是否真正可用。
- 默认隐藏模型可见的已识别凭据，降低密钥泄露风险。

- **技术生态**：Python / Claude Code / Codex / Cursor / OpenCode / Copilot
- **上手参考**：可用 uv 安装：uv tool install reverse-api-engineer，然后运行 reverse-api-engineer 启动。
- **适合人群**：适合经常爬取无 API 网站、希望把网页操作变成可复用客户端的开发者。建议重点看其请求分析、客户端生成与验证流程，以及凭据隐藏与 purge 记录清理机制。
- **客观备注**：依赖第三方网站及代理/编辑环境，目标站点变化可能导致逆向失败；README 未说明成本与平台支持细节。

---

## 每周趋势 #5 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `连续上榜`

⭐ 34,241 · 本周 +9,949 · Python · Apache-2.0

**定位：** 面向红队的自主渗透测试 Agent，能按真实攻击链执行侦察、漏洞利用、权限提升与横向移动，区别于只跑扫描的工具。

Decepticon 是一个面向授权红队的自主攻击代理，主打端到端攻击链执行，而非单纯扫描与出报告。它基于 Docker Compose 运行，提供终端 CLI 作为 OSS 支持入口，并可通过 MCP 接入 Claude Code、Codex 等编码代理，也提供 PyPI SDK 供二次开发；内部结合多 Agent、知识图谱攻击链与技能/扩展机制编排任务。README 称其在 XBOW 104 个验证挑战中解出 102 个（98.08%），且仅给出漏洞标签提示、无应用源码。

**核心能力与机制：**
- 以真实对手思路串联侦察、利用、权限提升、横向移动和 C2，而非只执行端口扫描并生成报告。
- 提供终端 CLI 作为主要 OSS 接口，支持 macOS、Linux 与 WSL2，并有 Windows PowerShell 安装流程。
- 可通过 MCP 服务器接入 Claude Code 或 Codex，并用 decepticon skill install 注入操作指南。
- 提供 PyPI SDK，可组合代理构建产品或编排器；安装 decepticon[neo4j] 可启用知识图谱攻击链工具。

- **技术生态**：Python / Docker / Docker Compose v2 / Claude Code / OpenAI Codex / Model Context Protocol (MCP) / PyPI SDK / Neo4j 知识图谱
- **上手参考**：先确保 Docker 及 Compose v2 运行。macOS、Linux 或 WSL2 可执行 curl -fsSL https://decepticon.red/install | bash，然后运行 decepticon onboard 配置模型与 API key，最后执行 decepticon 启动；Windows PowerShell 使用 install.ps1 并执行 onboard 与 decepticon。
- **适合人群**：适合关注自主渗透测试、AI 安全代理与红队工作流的开发者和安全团队；建议重点看架构与沙箱设计、Agent/技能/扩展机制、MCP 与 SDK 集成，以及 XBOW 评测细节和授权边界。
- **客观备注**：仅应在获得系统所有者明确书面授权时使用；依赖 Docker、模型服务与 API key，可能涉及外部模型成本与平台适配，且旧 Web 仪表盘支持已结束。

---

## 每周趋势 #6 · [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) · `连续上榜`

⭐ 132,200 · 本周 +8,655 · Python · MIT

**定位：** 一个免费开源的 CLI 工具，让 AI Agent 能直接读取和搜索 Twitter、Reddit、YouTube、GitHub、B站、小红书等平台内容，零 API 费用。

Agent Reach 面向需要获取社交平台、视频、论坛等非通用网页内容的 AI Agent，解决通用搜索只能拿到标题或碎片、登录内容和视频字幕难以获取的问题。它提供本地 CLI 安装，接入 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等 Agent 后，可用自然语言查询；开源版覆盖 14 个渠道，默认渠道无需登录，部分平台需登录或 API Key，另有官方云端版提供更多数据源且不碰用户账号。

**核心能力与机制：**
- 开源版支持 14 个渠道，包括 GitHub 仓库/README/Issue/PR 评论、B站与 YouTube 信息、搜索及字幕，V2EX 帖子与回复等。
- 默认渠道装好即可用；小红书、Reddit、Twitter 等需登录，YouTube 语音转文字需 Groq 或 OpenAI Key，实验渠道可能因反爬失效。
- 提供免费本地版和官方云端版：本地版只读不发帖、登录态留本机；云端版由作者团队托管，支持 60+ 数据源且不接触用户平台账号。
- 可通过一句话安装或接入，Agent 按文档配置；也支持网页/手机端用远程 MCP 或 HTTP API Key 连接云端版。

- **技术生态**：Python / CLI / MCP / Claude Code / GitHub / MIT 开源
- **上手参考**：可把“帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md”发给 Agent 完成安装和升级；也可按 README 免费本地安装步骤操作。云端版可通过远程 MCP 地址 https://agent-reach.ai/mcp/ 并完成 OAuth 授权接入。
- **适合人群**：适合希望让编程 Agent 读取社交、视频、论坛和 GitHub 内容的开发者；建议重点看 14 个渠道的登录/API Key 要求、安装文档，以及开源版与云端版的数据源和隐私差异。
- **客观备注**：开源版部分平台需登录或 API Key，实验渠道可能随时失效；云端版按量计费，虽成功调用才扣费，仍需关注成本与平台适配。

---

## 每周趋势 #7 · [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) · `连续上榜`

⭐ 14,006 · 本周 +2,851 · TypeScript · MIT

**定位：** 一个开源 AI 角色参考工作台，把 1,000 张原创角色卡、1,439 张姿势与深度图、3,224 套服装和 1,499 张人像整合进中文/英文/泰文/韩文界面。

它把原本分散在多个日文站点的姿势、服装、人像参考图合并成一个本地高清图库（约 14,022 张图），并加入 1,000 张原创三视图角色卡。运行形态是 React 19 + TypeScript 的响应式 Web 应用，提供自由组合与角色卡两种生成模式，接入 Gemini、GPT Image、Qwen、Doubao 和本地 ComfyUI 生成；同时提供 Cloudflare Workers 上的零安装 Remote MCP 接口，以及可放入 ComfyUI custom_nodes 的自定义节点插件。

**核心能力与机制：**
- 内置 1,000 张 1536×1024 原创角色卡，采用正/侧/背三视图加隐形人台服装拆解、材质特写和 5 色色卡版式，覆盖 13 个分类。
- 姿势库提供 1,439 张素体白模与同量深度图，可一键切换预览和下载，并支持接入 ControlNet Depth。
- Web 工作台支持自由组合与角色卡模式，拖拽、剪贴板粘贴或 URL 添加参考图，并用 IndexedDB 保存生成记录。
- ComfyUI 插件提供姿势、服装、人像和三合一角色配方 4 个自定义节点，以及 6,162 条中文可视化选图弹窗。

- **技术生态**：TypeScript / React 19 / Tailwind CSS 4 / shadcn/ui / TanStack Router / Cloudflare Workers
- **上手参考**：在线演示与 Remote MCP 端点可直接访问；如使用 ComfyUI 插件，可将仓库 clone 到 ComfyUI/custom_nodes/ 后在画布中使用。Web 工作台需自行部署或运行，README 节选未给出完整本地启动命令。
- **适合人群**：适合做 AI 角色设计、人物/姿势/服装参考检索和 ComfyUI 工作流的开发者。建议重点看四大图库的元数据与多语检索、双模式工作台的提示词组装，以及 ComfyUI 节点与 Remote MCP 的接入文档。
- **客观备注**：图库含部分 18+ 成人向内容，默认安全模式隐藏且未成年人禁止访问；仅限学习、研究与合法艺术创作，禁止违法或侵权使用，图片版权归原作者。

---

## 每周趋势 #8 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · `连续上榜`

⭐ 177,976 · 本周 +6,816 · Python · MIT

**定位：** 面向 AI 编码助手的 UI/UX 设计智能技能，帮助开发者在多平台多框架下生成专业级界面设计。

这是一个可接入 Claude Code、Cursor、Codex、Copilot、Antigravity 等 AI 编程工具的设计技能，核心是提供设计知识与推理能力，根据项目需求生成针对性的设计系统。v2.0 强调 Design System Generator：分析目标、风格、配色、字体、效果与需避免的反模式，输出可落地的设计方案；README 示例显示其可为美容/健康类项目给出 Hero-Centric 布局、软 UI 配色与字体组合。主要语言为 Python，MIT 许可，适合在构建界面前借助 AI 快速对齐设计方向。

**核心能力与机制：**
- Design System Generator 分析项目需求，生成包含模式、风格、配色、字体、效果与反模式的完整设计系统。
- 支持多平台与多框架的 UI/UX 设计建议，可用于网页、应用等不同界面场景。
- 提供设计知识库与推理式建议，帮助 AI 编码助手输出更专业、一致的界面方案。

- **技术生态**：Python / AI Skill / Claude Code / Cursor / Codex / GitHub Copilot
- **上手参考**：README 节选未给出明确安装命令；可按项目仓库与所用 AI 工具的技能集成方式接入后，在提示中调用该设计技能。
- **适合人群**：适合正在用 AI 编码工具搭建界面、希望减少设计发散的开发与设计者。建议重点看 v2.0 设计系统生成示例、支持的平台/框架范围，以及与人工设计流程的对比。
- **客观备注**：设计建议可能依赖具体项目信息与 AI 工具集成效果，生成的配色、字体与可访问性仍需人工验证；README 未说明完整成本与平台限制。

---

## 每周趋势 #9 · [shinyobjectz/raea](https://github.com/shinyobjectz/raea) · `连续上榜`

⭐ 10,300 · 本周 +3,557 · TypeScript · Other

**定位：** 面向 AI 代理的 TypeScript 视频/图形/3D/游戏渲染引擎，让你用自然语言描述内容，由 agent 编辑并在本地 GPU 生成成片。

raea（Render Anything Engine）把创作流程交给 AI 代理：你说要剪成 15 秒广告、换开场或改尺寸，agent 调用 raea 命令完成渲染。场景用 TSX 代码编写，可混合文字、素材、音频与 3D，基于 Solid 和 Three.js 构建；raea serve 可在浏览器预览，raea page 生成网页，raea play 跑游戏，raea render 导出视频或图片。渲染走本地 GPU，视频导出无需浏览器；Linux 依赖系统 FFmpeg 与音频库。

**核心能力与机制：**
- 用自然语言/代理指令驱动剪辑与渲染：按话语匹配镜头，agent 选行而非时间码，字幕随剪辑变化。
- 一个场景源可生成多版本：开场、报价、时长和比例共用素材，单次修改同步到所有变体。
- 可导出网页、运行游戏和导出视频：raea page 构建浏览器场景，raea play 窗口运行游戏，raea render --all 输出全部版本与尺寸。
- 支持路径追踪：rays=on 开启光线追踪，Slang 编写的渲染器可走 Metal/Vulkan/WebGPU，代价是更慢。

- **技术生态**：TypeScript / SolidJS / Three.js / Slang / FFmpeg / GPU 渲染（Metal/Vulkan/WebGPU）
- **上手参考**：macOS Apple silicon/Linux 可执行 curl -fsSL https://raea.io/install | sh；Windows 10/11 在 PowerShell 执行 irm https://raea.io/install.ps1 | iex。免费无账号，Linux 需先装 ffmpeg 与音频库；可用 raea render flight.tsx out.mp4 --in rays=on 渲染，raea page 预览，raea play 运行游戏。
- **适合人群**：适合需要批量广告/短视频变体、3D 场景或小型游戏的开发者与 AI agent 工作流用户。建议重点看版本/多尺寸渲染、GPU 导出与基准测试文档，并用自己素材做单帧路径追踪对比，确认速度与平台适配。
- **客观备注**：依赖本地 GPU 与平台图形栈，路径追踪更慢；Linux 依赖 FFmpeg/音频系统，其他系统可能经 FFmpeg 且更慢；许可证为 Other，使用前需确认。

---

## 每周趋势 #10 · [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · `连续上榜`

⭐ 9,961 · 本周 +3,072 · Python · MIT

**定位：** 面向 LinkedIn 内容创作者的 Claude Code/Codex 技能包，12 个技能帮你写帖子、评论并制定发布节奏，发布前需人工审批。

这是一个面向 LinkedIn 营销内容的 Claude Code 与 Codex 技能集合，共 12 个技能，用于撰写贴文、评论与回复，并按个人语气生成内容、去除 AI 痕迹，发布前等待用户批准。主要面向不想写代码、希望在终端或 Claude 环境中完成 LinkedIn 内容工程的用户。运行形态是 Claude/Codex 插件或技能，通过 SKILL.md 指令驱动；README 还提到可配合 OpenClaw、Hermes Agent 或通用 skills CLI 使用，并提供 URL 解析、帖子/评论/互动者读取及发布相关客户端库。

**核心能力与机制：**
- 12 个 Claude Code 与 Codex 技能，覆盖写 LinkedIn 帖子、评论和回复，并按用户语气生成内容。
- 设计上会剔除 AI 常见表达，并在内容发布前等待用户审批，减少未经确认的自动发布。
- README 还提到可分析信息流、打造发布节奏，并提供 X、Instagram、YouTube、TikTok、Threads、Facebook 等对应技能包。
- 安装方式覆盖 Codex CLI、claude.ai 插件、Claude Desktop、OpenClaw、Hermes Agent、Claude Code 及通用 skills CLI。

- **技术生态**：Python / Claude Code / Codex / Claude plugins/skills / SKILL.md / MIT
- **上手参考**：Claude Code 可执行 /plugin marketplace add sergebulaev/linkedin-skills 后 /plugin install linkedin-skills@linkedin-skills；也可克隆仓库到工作目录让技能自动加载。Claude Desktop 或 claude.ai 需通过插件市场添加仓库并同步安装。
- **适合人群**：适合经常在 LinkedIn 发布内容、希望用 AI 辅助写作但又希望保留个人语气和人工审核的用户。建议重点看 12 个技能的 SKILL.md 说明、内容审批流程，以及与其他平台技能包的差异。
- **客观备注**：README 提到使用 Claude 插件/技能需付费计划并启用代码执行；具体 API、数据读取与发布能力依赖所列客户端或服务，需按配置确认。

---

## 7天新星 #1 · [zhinea/tinydroid](https://github.com/zhinea/tinydroid) · `连续上榜`

⭐ 5,344 · 7天新星 · Rust · Other

**定位：** 一个用 50 MB 内存运行 Android 11 应用的兼容层，无需虚拟机，面向开发者与个人用户，替代传统 Android 模拟器。

Tinydroid 不是传统模拟器，而是面向 Android 应用的兼容层，类似 Wine 之于 Windows。它不启动手机内核或虚拟机，直接在一个进程中运行 AOSP 11 框架与 APK：ARM64 库在运行时翻译为 x86-64，系统调用由 Tinydroid 回答，窗口、文本、OpenGL ES、视频解码等按需用 Rust/Java 实现。典型应用内存约 6 MB，磁盘约 120 MB，且无需硬件虚拟化即可运行，适合快速试用和开发。

**核心能力与机制：**
- 同一 Markor 应用在 Android 11 上，Tinydroid 约 6 MB 内存，Android Studio 模拟器约 2,962 MB；磁盘约 120 MB 对 3.2 GB。
- 一个进程运行 AOSP 11 框架与 DEX 代码，含 JIT；ARM64 库运行时翻译到 x86-64，无 guest kernel，系统调用由 Tinydroid 处理。
- 系统服务、窗口、文本、OpenGL ES 和视频解码按需实现，未触及内存可被打包压缩，仅在使用时解压。
- 支持拖拽 APK 启动，提供 adb 连接、安装、logcat、am instrument、run-as、forward/reverse，开发者可像使用普通设备调试。

- **技术生态**：Rust / Java / Android 11 / AOSP / ARM64 到 x86-64 翻译 / JIT / WebAssembly / 浏览器运行
- **上手参考**：Windows 64 位下载 Releases ZIP 后解压，运行 tinydroid-v.exe 并拖入 APK；Linux x86-64 解压 tar.xz 后运行 ./tinydroid --serve 8080 --net 并打开 http://localhost:8080，或运行 ./tinydroid 拖入 APK。
- **适合人群**：适合想低成本试用、开发或调试 Android 应用的个人开发者；进仓库可重点看 architecture.md、usage.md 中的测量与兼容性说明，以及与官方模拟器的对比测试。
- **客观备注**：实验性项目，部分开源应用可能无法运行；需付费许可的公司使用场景受限，且不支持 Google 服务、root 或认证手机要求。

---

## 7天新星 #2 · [DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels) · `连续上榜`

⭐ 5,275 · 7天新星 · Python · MIT

**定位：** 面向游戏开发者的像素画 AI 技能与 Python 工具包，用同一套像素在 2D 画布和游戏引擎中智能使用，并在 Godot 中提供实时 3D 光照与天气。

Wet Pixels 把像素画资产接入 AI 代理工作流：用户在 Claude Code 或 Codex 中调用 /pixel 或 $pixel，让代理使用本地 Python 工具完成绘制、动画、精灵表导出和布局生成，无需 Godot 也能运行；在 Godot 里，这些像素可作为智能对象参与场景，并驱动实时 3D 光照、天气与时间变化。它还提供像素追踪与修正机制，能把屏幕上的像素追溯回原始绘制，查看哪些姿势使用过该像素，再限定在特定重叠区域修正，减少逐帧手工调整。

**核心能力与机制：**
- 同一批像素可在 2D 画布和游戏引擎中作为智能对象使用，支持 Godot 及其他引擎的精灵表导出。
- 在 Godot 中可跨整个场景控制实时 3D 光照、天气和时间 of day，并让反射、阴影随光源移动。
- 提供像素追踪与修正：从屏幕像素追溯到原始绘制，查看相关姿势并限定修正范围，适合修复动态动画中的颜色错误。
- 支持导入 ZIP 或 Aseprite 导出，读取艺术家设定的帧尺寸与时序，并生成可用于引擎的精灵数据与布局。

- **技术生态**：Python / Pillow / Godot / Aseprite / Claude Code / Codex
- **上手参考**：需 Python 与 Pillow：在源码目录创建虚拟环境并安装，运行 pixel doctor；可用 pixel import、pixel proof、pixel export 导出自带 ghost 的精灵图与帧数据。Claude Code 中可用 /pixel，Codex 中可用 $pixel 调用 AI 技能。
- **适合人群**：适合做像素游戏、使用 Godot 或希望用 AI 代理辅助像素资产与动画的开发者。建议重点看 Agent 技能安装与健康检查、精灵表导出格式，以及 Godot 光照/天气示例和 Last Train 的四视图说明。
- **客观备注**：当前为 0.3.0 alpha.1，可能存在不稳定或接口变化；效果依赖所用 LLM 与代理配置，且部分功能需 Godot 环境。

---

## 7天新星 #3 · [everettjf/PocketNT](https://github.com/everettjf/PocketNT) · `连续上榜`

⭐ 5,231 · 7天新星 · C++ · GPL-3.0

**定位：** 一款在 Android 上无虚拟机运行 Windows 程序的用户态 NT 内核，ARM64 原生执行，x64/x86 借用 Windows 翻译层。

PocketNT 是一个用户模式 NT 内核：把未修改的 Windows 程序和微软 DLL 装进普通进程，ARM64 代码直接在手机 CPU 上运行，并由它响应系统调用；无需虚拟机，仅 macOS 运行 Linux 版时需一个小虚拟机。x64 与 32 位 x86 程序可运行，因为 Windows 11 for Arm 的 Prism 翻译器被纳入。Android 提供 APK，Linux 与 macOS 处于 beta 阶段。

**核心能力与机制：**
- 无虚拟机：Windows 程序与微软 DLL 被加载到普通进程，ARM64 代码直接在手机 CPU 执行。
- x64 与 32 位 x86 支持：运行 Windows 11 for Arm 的 Prism 翻译器。
- Android 已可用，Linux 与 macOS 处于 beta；0.6.5 增加任务栏、摄像头、屏幕录制与共享、SD/USB 驱动等。

- **技术生态**：C++ / Android (ARM64) / Linux / macOS / Vulkan / Direct3D
- **上手参考**：README 提供 Android APK 下载链接，以及 Linux 与 macOS 的 beta 使用文档（docs/linux.md、docs/macos.md）；具体安装命令未在节选中给出。
- **适合人群**：适合想在手机上运行 Windows 程序、关注无虚拟机兼容层的开发者与爱好者；进仓库可重点看兼容/翻译层实现、GPU 图形支持与各平台 beta 文档，并核对自己常用程序的兼容性。
- **客观备注**：项目仍年轻，许多程序可能无法启动；仅在两款 Pixel 机型上测试，且 Linux/macOS 处于 beta，存在兼容与平台适配风险。

---

## 7天新星 #4 · [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony) · `连续上榜`

⭐ 3,638 · 7天新星 · Kotlin · AGPL-3.0

**定位：** 在无 root、无虚拟机的情况下，让 HarmonyOS 7 直接运行在 arm64 Android 手机上，面向想体验鸿蒙系统的用户。

Droidmony 是一个 Android 应用，能在 arm64 手机上启动华为 HarmonyOS 7（也可运行 MateBook Pro 桌面版），无需 root 或虚拟机。每个 HarmonyOS 进程都是普通 Linux 进程，Droidmony 的运行时替代内核，处理 Android 内核缺失或应用无法执行的系统调用；图形经 Mesa Turnip（Adreno）或 PanVK（Mali）连上手机 GPU，并加 HarmonyOS 专用层，显示、触控、声音、摄像头、传感器、振动、Wi-Fi 和 SIM 由自有驱动连接 Android。目前为工作进度中，仅支持部分机型与 GPU，且多项功能未完成。

**核心能力与机制：**
- 可同时保留手机版与桌面版 HarmonyOS 容器，各自有独立应用与数据，但同一时间只运行一个容器。
- 界面、玻璃效果和 WebGL 由手机 GPU 绘制，支持 120 Hz 屏幕；Adreno 用 Mesa Turnip，Mali 用 PanVK。
- 可安装 .hap 应用（含未签名应用，由 Droidmony 在手机上签名），并可修改型号与序列号、打开 root shell、读取日志或启动华为恢复模式。
- 使用手机扬声器、麦克风、摄像头、闪光灯、振动、运动传感器和 GNSS；网络、SIM 状态、电池、亮度、时钟和时区跟随 Android。

- **技术生态**：Kotlin / Android / HarmonyOS / Linux / Mesa Turnip / PanVK
- **上手参考**：README 仅显示先下载 APK，具体安装与启动步骤在截断内容中，未提供完整命令。
- **适合人群**：适合想在 Android 手机上体验 HarmonyOS、关注无 root 系统运行与容器化的开发者。建议重点看 docs/how-it-works.md 的运行时与驱动架构，以及 docs/mali.md 的 GPU 兼容列表和机型支持情况。
- **客观备注**：仍在开发中，仅支持部分机型与 Adreno/Mali GPU；Xclipse、PowerVR及部分旧 Mali 不可用，通话、短信、指纹、USB、睡眠时闹钟等不支持，可能受硬件与系统限制。

---

## 7天新星 #5 · [constantterm/gln](https://github.com/constantterm/gln) · `连续上榜`

⭐ 3,145 · 7天新星 · Lean · Apache-2.0

**定位：** Lean 4 形式化数学项目，尝试把 Langlands 互反、Ramanujan、Selberg 等深刻猜想与 GL_n 情形、Maass 形式代数性、grand Riemann 及 motives 相关定理纳入可检验的 Lean 证明。

这是一个用 Lean 编写的数学形式化探索仓库，README 把目标概括为：在数域上的 GL_n 情形下研究 Langlands 互反、Ramanujan、Selberg 等问题，以及 λ=1/4 Maass 形式的代数性、grand Riemann、motives 的 Riemann 与自守性、Fontaine–Mazur 对阿贝尔簇的猜想等。这些内容集中在 Challenge.lean 中，README 还提到“cusp forms as covers”和 anabelian reciprocity 等趣味性主题。从描述看，它更像一个面向高阶数论与表示论的形式化挑战/学习项目，而不是提供普通计算工具的软件；具体实现范围、进度与可运行接口在节选中未充分说明。

**核心能力与机制：**
- 以 Lean 形式化数学为核心，尝试把 Langlands 互反、Ramanujan、Selberg 等数论猜想纳入可检验的 Lean 证明。
- 覆盖数域上 GL_n 情形的 Langlands 互反，并涉及 λ=1/4 Maass 形式的代数性。
- 延伸到 grand Riemann、motives 的 Riemann 与自守性，以及 Fontaine–Mazur 对阿贝尔簇的相关猜想。
- README 还提到 cusp forms as covers 与 anabelian reciprocity 等 eclectic 数学趣味主题。

- **技术生态**：Lean / Lean 4 / 形式化数学 / 数论 / 表示论
- **适合人群**：适合关注 Lean 形式化数学、Langlands 纲领与高级数论的研究者或爱好者；建议重点看 Challenge.lean 的具体命题、已完成范围与文档，判断哪些猜想已被形式化、哪些仍只是待办。
- **客观备注**：README 信息有限，具体形式化进度、依赖与编译/运行方式未说明；涉及的深层猜想可能极难或尚未完全覆盖。

---
