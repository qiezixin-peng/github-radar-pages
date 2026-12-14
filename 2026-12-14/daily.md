# GitHub 每日趋势总榜 · 2026-12-14

> 数据来源：GitHub 每日趋势 12 + 每周趋势 10 + 7天新星 8（共 30 个项目，按官方榜单顺序排列）

## 每日趋势 #1 · [mksglu/context-mode](https://github.com/mksglu/context-mode) · `连续上榜`

⭐ 39,685 · 今日 +1,059 · JavaScript · 未标注 License

**定位：** 编码 Agent 本地插件：工具输出存沙箱与 SQLite 索引，回传所需片段省上下文。

编码 Agent 读取文件、执行命令和抓取页面时，结果会占用上下文窗口。该插件在本地沙箱运行这些工作，把输出写入每项目的 SQLite 索引，Agent 只取回需要的部分；Code Mode 让 Agent 写短脚本处理数据，脚本打印结果进入上下文。插件本地运行、零遥测、离线可用，支持 11 个 Agent。

**核心能力与机制：**
- 本地沙箱执行工具调用，完整输出存入每项目一个的 SQLite 索引，Agent 按需检索片段而非全量载入。
- Code Mode 写短脚本处理数据，仅打印结果入上下文；36 行大输出基准中位回复比原文小 99.4%。
- 支持 11 个编码 Agent，本地进程运行且零遥测，安装后可离线沙箱与检索，含 Claude Code。

- **技术生态**：SQLite FTS5 / 本地沙箱 / MCP / Hooks / Node.js 24.15+ / Claude Code
- **上手参考**：需 Node 24.15.0+，Windows 需 Git for Windows。执行 npm i -g context-mode，再按所用 Agent 对应的安装块完成插件配置。
- **适合人群**：适合上下文易溢出的编码 Agent 用户，重点看仓库的基准对比与 Code Mode 工作原理章节。
- **客观备注**：源码可用许可；Gateway 单独订阅，需 Node 24.15+，Windows 需 Git Bash。

---

## 每日趋势 #2 · [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) · `连续上榜`

⭐ 212,640 · 今日 +1,316 · JavaScript · 未标注 License

**定位：** 面向 AI Agent 的极简技能，让其只写必需代码，减少冗余与 Token 成本。

Ponytail 是注入 AI Agent 的单条 Prompt 技能，解决 Agent 乱装库、手写整套组件导致代码膨胀的问题。它先读改动涉及的代码与真实流程，再选最简方案，优先复用已有组件和浏览器原生能力；但不删校验、错误处理、安全与无障碍，关键逻辑须留小测试。以 Claude Code 技能和斜杠命令运行。

**核心能力与机制：**
- 实测代码降53%、耗时降41%、成本降26%、Token降45%，风险逻辑带测试达98%，无技能时仅68%。
- /ponytail-review 查 bug、安全、负载、缺测与速度；audit 全仓映射并按优先级排序。
- task-to-pr 独立 worktree 写代码开 PR，多轮审查至无问题或第10轮停，永不自动合并。

- **技术生态**：Claude Code / JavaScript / SKILL.md 技能 / Claude Desktop
- **上手参考**：在 Claude Code 加载 skills/ponytail/SKILL.md 使用；band 需 2.1.290+，用 /ponytail band 开关。
- **适合人群**：适合常让 Agent 写代码又苦于膨胀的开发者，重点看 benchmarks 对比表与 examples 前后案例。
- **客观备注**：band需 Claude Code 2.1.290+，VS Code面板、云会话、claude -p不显示。

---

## 每日趋势 #3 · [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · `连续上榜`

⭐ 87,336 · 今日 +820 · JavaScript · 未标注 License

**定位：** 为编码Agent打造的安全审计技能，面向全仓审查并以独立复核输出可验证的机器可读漏洞报告

该技能把通用编码Agent变成安全审计员，解决单次阅读易漏检、结论未经独立核查的问题。它按单元分派只读审查子Agent，再做二次独立核查与跨单元关联，默认不执行代码；进阶六阶段流程用隔离Agent在沙箱复现发现。形态是安装到Agent Harness的Skill，输出带攻击路径、影响与修复建议的机器可读报告。

**核心能力与机制：**
- 按单元分派只读审查子Agent，每条发现再由第二个独立Agent复核，并做跨单元与依赖、入口、历史专项检查。
- 进阶六阶段工作流用隔离Agent在沙箱复现发现；同一套规则也用于CI中对分支变更相对主干审计结果做安全评审。
- 每条报告含攻击路径、影响、修复建议与独立核查结论；中型仓库约需1-2.5小时、17-51美元（medium）。

- **技术生态**：Node.js 18+ / git / Claude Code / OpenCode / Codex / Pi / oh-my-pi
- **上手参考**：需Node.js 18+、git及支持子Agent的Harness；克隆后把security-audit技能目录复制到对应skills目录，开启新会话让Agent执行安全审计即可。
- **适合人群**：适合用编码Agent做全仓审计的团队；重点看SKILL.md工作流、DELEGATION.md配置与双跑合并说明。
- **客观备注**：默认审计不执行代码，发现只是线索需人工确认；两次运行结果不同，重要代码建议双跑，成本与耗时随仓库规模上升。

---

## 每日趋势 #4 · [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) · `新上榜`

⭐ 13,433 · 今日 +1,646 · TypeScript · 未标注 License

**定位：** 面向成年用户的跨平台成人内容聚合客户端，统一检索图集、视频、音声、小说与游戏并支持追更下载。

解决多站找资源、切换阅读播放器麻烦的问题，HentaiPark汇聚本子、里番、JAV、写真、视频、小说与游戏，内容来自第三方站点、自身不托管。提供跨站检索、粘贴链接或番号直达、漫画滚动翻页双页、视频选集倍速续播、小说书签朗读等统一体验，并整合收藏追更、离线下载、榜单反搜与隐私保护。形态覆盖Android、iOS、Windows、Linux与Web，但仅Android手机版经真机实测。

**核心能力与机制：**
- 跨站检索按二次元、三次元与媒体类型筛选，支持多站搜索、粘贴链接或番号直达作品，并可按标签屏蔽内容。
- 阅读观看覆盖漫画滚动、翻页与双页，视频选集、倍速与续播，小说书签、标注与朗读，另有网页游戏全屏虚拟按键。
- 收藏可分组并保留进度、查看新章节、订阅作者频道与关键词，支持离线下载多类资源及CBZ导入导出、PDF导出。

- **技术生态**：TypeScript / Android 7.0+ / iOS 15+ / Windows / Linux / Web
- **上手参考**：下载Releases安装包：Android用arm64-v8a APK，iOS需签名IPA，Windows选x64/ARM64，Web自行部署，Linux本地构建。
- **适合人群**：适合多站统一管理成人内容的Android用户，重点看SITES.md站点清单与PLATFORMS.md平台适配说明。
- **客观备注**：仅Android手机版成熟，其他端仍原型验证且无自动同步；内容依赖第三方站点，能力与可用性以原站为准。

---

## 每日趋势 #5 · [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · `连续上榜`

⭐ 94,537 · 今日 +604 · TypeScript · 未标注 License

**定位：** 开源实时全球情报仪表盘，聚合新闻、冲突、航运与市场数据，为态势分析提供统一界面。

它把分散的全球新闻、地缘冲突、军事航班、航运、市场与气候信号汇入同一界面，用AI合成简报并做跨流关联，识别军事、经济、灾害与升级信号汇聚。产品覆盖Web、Tauri桌面、终端仪表盘、CLI、REST API、MCP Server及多语言SDK，同一代码库派生多站点变体，本地可用Ollama运行。

**核心能力与机制：**
- 双地图引擎：globe.gl 3D地球与deck.gl平面图共享图层目录，叠加冲突与航班等实时图层。
- 跨流关联与CII：汇聚军事、经济、灾害信号，31个一级国家提供CII v14评分、等级带及24小时变动。
- 多形态接入：Web、桌面、终端、CLI、API与MCP共用实时数据，终端版无需API Key。

- **技术生态**：TypeScript / Tauri 2 / globe.gl / deck.gl / Docker / Ollama
- **上手参考**：无需API Key：npx worldmonitor运行终端仪表盘；Docker全栈执行官网install.sh后访问localhost:3000，本地开发需Node.js 24。
- **适合人群**：适合地缘、市场与开源情报爱好者及需要MCP数据的开发者，进仓库重点看文档中的架构、数据源与CII算法说明。
- **客观备注**：仓库未标注License；部分功能数据源需凭据，本地开发要求Node.js 24，旧版Node可能安装失败。

---

## 每日趋势 #6 · [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) · `连续上榜`

⭐ 53,703 · 今日 +83 · TypeScript · 未标注 License

**定位：** 面向Web与API的自主AI渗透测试工具，结合源码分析与真实利用验证，弥补年度测试空白

Shannon由Keygraph开发，解决代码持续交付但渗透测试一年一次的覆盖缺口。它先分析Web应用源码识别攻击路径，再用浏览器自动化和命令行工具对运行中的应用与API执行真实利用，只有可工作的PoC才进入最终报告。开源版以本地CLI运行，可按构建节奏在预发布环境按需测试，定位为辅助人类专家而非替代。

**核心能力与机制：**
- 源码分析定位攻击向量后，用浏览器自动化与命令行工具对运行中应用执行真实利用，无PoC不报告
- 可按每次构建或发布节奏运行，覆盖内部应用、API与快速迭代服务等长期未测的长尾系统
- 引用Doyensec对Photoview 2.4.0的对比研究，附同版本扫描报告与评估方法供复核

- **技术生态**：TypeScript / npx CLI / 浏览器自动化 / GitHub Actions
- **上手参考**：本地运行：执行 npx @keygraph/shannon@latest，交互式启动器将引导完成设置并启动首次渗透测试。
- **适合人群**：适合需频繁测试Web/API且人工渗透覆盖不足的团队，建议看Quick Start、架构与Photoview对比报告
- **客观备注**：不能替代理解业务的人类专家；开源版与Pro/Enterprise版的差异需看Editions说明

---

## 每日趋势 #7 · [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) · `连续上榜`

⭐ 40,445 · 今日 +202 · Rust · 未标注 License

**定位：** Rust本地LLM适配工具，面向开发者自动检测硬件并推荐可舒适运行的模型与量化版本

针对跑LLM不知参数、上下文与量化格式是否适配显存内存的痛点，llmfit检测CPU、系统内存、GPU/VRAM及加速器配置，结合模型参数量与GGUF/AWQ/GPTQ/EXL2估算内存占用和tok/s，并按质量、速度、适配度、上下文评分。提供TUI、CLI、Web仪表盘和REST API，支持多GPU、MoE与动态量化选择。

**核心能力与机制：**
- 自动检测CPU、RAM、GPU/VRAM与统一内存架构，并据此筛选可运行模型
- 分析参数量、上下文长度与GGUF/AWQ/GPTQ/EXL2量化格式，估算内存占用和tok/s并多维评分
- 新增集群规划与实测基准：可按空闲GPU规划vLLM布局，也可实测tok/s并回馈社区数据

- **技术生态**：Rust / Ollama / llama.cpp / MLX / LM Studio / Kubernetes / vLLM
- **上手参考**：macOS/Linux用brew install AlexsJones/llmfit/llmfit安装，或curl脚本安装；Windows可用winget安装
- **适合人群**：适合本地部署LLM的开发者，进仓库重点看how-it-works评分逻辑与benchmarking实测流程
- **客观备注**：仓库元数据未标注License；tok/s与适配度为估算，准确结果需下载模型实测后回馈校准

---

## 每日趋势 #8 · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · `连续上榜`

⭐ 271,916 · 今日 +576 · Python · 未标注 License

**定位：** 自改进AI智能体，面向长期使用者，通过记忆与技能学习实现跨会话经验积累与个性化建模。

针对通用Agent无长期记忆的问题，Hermes内置闭环学习：从复杂任务创建技能、使用中自我改进、定期提醒存知识，并用FTS5检索会话结合LLM摘要召回，配合Honcho用户建模。它以CLI/TUI和单网关运行，可部署在本地、$5 VPS或云VM，通过Telegram平台操控，支持多模型切换与子Agent并行。

**核心能力与机制：**
- 闭环学习：自维护记忆、定期提醒沉淀知识，复杂任务后自动建技能并在使用中改进，兼容开放技能标准。
- 单网关多端：接入Telegram、Discord等平台与CLI，含语音转录、跨平台会话连续及定时任务投递。
- 六种终端后端含本地、Docker、SSH与云沙箱，闲置可休眠降本；支持子Agent并行及多模型一键切换。

- **技术生态**：Python / FTS5 / Docker / Honcho / agentskills.io / Modal/Daytona
- **上手参考**：Linux/macOS/WSL2运行curl安装脚本，Windows在PowerShell运行对应命令；安装后source重载shell，执行hermes启动对话。
- **适合人群**：适合想长期用Agent、关注记忆与技能自进化及多平台远程操控的开发者，建议重点看学习闭环、网关与终端后端文档。
- **客观备注**：未标注License，依赖外部模型API；云后端按量付费，Windows下uv.exe可能被杀毒误报需验证加白。

---

## 每日趋势 #9 · [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) · `连续上榜`

⭐ 49,203 · 今日 +67 · Python · 未标注 License

**定位：** Kronos是面向金融K线序列的开源基础模型，为量化研究者提供高噪声行情的统一预测能力。

Kronos针对通用时序模型难处理金融K线高噪声、多维OHLCV数据的痛点，采用两阶段框架：Tokenizer先将K线量化为分层离散Token，再用Decoder-only自回归Transformer在Token上预训练。以Python库提供KronosPredictor，封装预处理、归一化与预测并支持概率采样，区别于通用TSFM。

**核心能力与机制：**
- Tokenizer将OHLCV量化为分层离散Token，自回归Transformer在其上预训练学习K线语言。
- 首个开源金融K线基础模型，训练数据覆盖45个全球交易所，提供4.1M至102.3M开源模型。
- Predictor支持T、top_p、sample_count概率采样，封装预处理归一化并自动截断长上下文。

- **技术生态**：Python 3.10+ / Hugging Face Hub / pandas / Decoder-only Transformer / KronosTokenizer / KronosPredictor
- **上手参考**：Python 3.10+下执行pip install -r requirements.txt，再从Hugging Face加载模型与Tokenizer进行预测。
- **适合人群**：适合量化研究与金融时序建模者，重点看Tokenizer分层量化、模型Zoo选型及微调脚本与论文对比。
- **客观备注**：License未标注且large未开源，small/base上下文上限512，商用与选型需先确认。

---

## 每日趋势 #10 · [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) · `连续上榜`

⭐ 10,444 · 今日 +31 · Python · 未标注 License

**定位：** 面向银行、医院等强监管团队及本地用户的开源Python智能体框架，支持完全离线运行。

解决数据不能出域、强监管需审计的痛点，PraisonAI是Python智能体框架，含团队协作、工作流、记忆与工具。形态覆盖核心库、CLI编码助手、聊天机器人、MCP、训练与Dashboard。差异是五层栈覆盖提示、上下文、执行、循环与图编排，支持Ollama离线运行，Private AI按测试逐步交接并记录每步。

**核心能力与机制：**
- 五层智能体栈：提示、上下文、执行框架、循环控制与图编排，含护栏、审批、钩子与沙箱。
- 离线运行：通过Ollama、vLLM或LM Studio用本地模型，无需API Key，数据不出本机。
- Private AI交接机制：任务通过测试才移至自有AI，质量下滑自动回退，每步记录供监管审计。

- **技术生态**：Python / Ollama / MCP / Docker / vLLM / LM Studio
- **上手参考**：pip install praisonai 并设置 OPENAI_API_KEY，或用 praisonaiagents 轻量核心；离线先 ollama pull llama3.2。
- **适合人群**：适合需本地离线部署、数据不出域的团队，进仓库重点看五层栈文档、Ollama离线指南与Private AI交接说明。
- **客观备注**：Private AI标注为早期访问阶段；离线模式需预先联网拉取本地模型，效果依赖本机模型能力。

---

## 每日趋势 #11 · [antoniaci/blackbird](https://github.com/antoniaci/blackbird) · `连续上榜`

⭐ 11,101 · 今日 +67 · Python · 未标注 License

**定位：** 面向OSINT调查者的CLI工具，按用户名或邮箱在600多个平台检索账号并生成画像报告

解决手动逐个平台查用户名效率低、误报多的问题，Blackbird以单CLI整合WhatsMyName社区维护的600+站点库，支持用户名与邮箱两种检索模式，并提供智能过滤降低假阳性。命中站点后可调用免费AI引擎，仅发送站点名生成行为与技术画像，结果可导出PDF/CSV，AI分析也会写入PDF报告。

**核心能力与机制：**
- 整合WhatsMyName的600+站点库做用户名反查，README称可降低假阳性并提升结果质量
- 支持用户名和邮箱双模式检索，带智能过滤，并可将结果导出为PDF或CSV报告
- 免费AI画像仅发送命中站点名，不共享敏感数据，生成行为与技术画像并写入PDF

- **技术生态**：Python / WhatsMyName 600+站点库 / CLI / AI画像引擎 / PDF/CSV导出
- **上手参考**：pip install -r requirements.txt后运行python blackbird.py --username johndoe；AI需先--setup-ai生成密钥。
- **适合人群**：适合OSINT、安全研究与社工防御学习者，重点看WhatsMyName集成方式、过滤逻辑与AI画像的站点名输入边界。
- **客观备注**：License未标注，AI免费但有每日公平限额，README声明仅供教育用途，未经许可勿使用。

---

## 每日趋势 #12 · [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) · `连续上榜`

⭐ 4,493 · 今日 +134 · Go · 未标注 License

**定位：** 开源自托管客服工单系统，单二进制部署，统一处理邮件、在线聊天与WhatsApp会话。

LibreDesk解决客服会话分散在邮件、网站聊天和WhatsApp多渠道的问题，以单二进制自托管服务端运行，后端Go、前端Vue.js 3。它提供统一收件箱、团队标签与搜索、帮助中心和AI助手，并支持自动化路由、SLA提醒与CSAT分析，定位为Intercom、Zendesk、Chatwoot的轻量开源替代。

**核心能力与机制：**
- 统一收件箱整合邮件、网站聊天与经Meta Cloud API接入的WhatsApp，支持标签与搜索。
- 帮助中心发布可搜索多语言知识库，AI助手基于知识库回答聊天问题，Copilot可起草回复与总结会话。
- 自动化规则可打标签、分配与路由会话，支持宏、按容量自动分配、SLA风险提醒及CSAT与响应分析。

- **技术生态**：Go / Vue.js 3 / Shadcn UI / PostgreSQL / Redis / Docker
- **上手参考**：通过Docker下载compose文件与示例配置，复制为config.toml后执行docker compose up -d，设置System密码后访问localhost:9000。
- **适合人群**：适合想自托管替代Intercom/Zendesk的客服团队，进仓库重点看安装文档、渠道接入与AI助手实现。
- **客观备注**：License未标注，使用前需确认授权；WhatsApp接入依赖Meta Cloud API。

---

## 每周趋势 #1 · [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) · `新上榜`

⭐ 19,259 · 本周 +8,800 · Rust · 未标注 License

**定位：** 开源本地推理引擎，把大模型摊到GPU、内存与SSD，让普通Mac和PC也能本地跑。

Magnitude针对显存不足，利用稀疏MoE每token仅约5%专家激活的特点分层存放：共享层和常用专家放GPU显存，次常用放系统内存，其余放NVMe SSD，并提前预测预取。它提供桌面应用、无头CLI和Docker，自动按芯片调优内核，可一键接入Pi、OpenCode、Codex等Agent，也支持OpenAI兼容API。

**核心能力与机制：**
- 三级分层存储：GPU存共享层和高频专家，RAM存次高频专家，SSD存其余，逐token提前预取。
- 下载模型时按具体芯片自动编译调优内核，并为每个模型匹配最佳推测解码草稿模型，而非通用内核。
- 面向并发Agent弹性分配KV内存并共享前缀缓存，空闲时动态收缩KV，直读SSD避免占用系统交换。

- **技术生态**：Rust / GGUF / Hugging Face / OpenAI兼容API / Docker / Apple Silicon / NVIDIA / AMD / Intel / NVMe SSD分层流式加载
- **上手参考**：桌面版下载安装包；CLI版执行 curl -fsSL https://magnitude.dev/install.sh | sh（macOS/Linux），Windows用.ps1脚本。
- **适合人群**：本地跑大模型并接Pi、Codex等Agent的开发者适合看，重点核对benchmarks与推荐模型。
- **客观备注**：仅支持部分GGUF模型家族，显存至少需容纳激活专家，SSD速度影响流式性能。

---

## 每周趋势 #2 · [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · `新上榜`

⭐ 12,129 · 本周 +5,251 · Python · 未标注 License

**定位：** 面向Agent用户的技能包，将流程或现有文件夹重构成文件夹结构承载上下文的ICM工作区。

它解决多Agent编排代码复杂、状态不可见的问题，用编号文件夹表示顺序、层级限定上下文、纯Markdown文件保存状态，单个Agent按需读文件即可完成工作。技能提供Build新建和Restructure重构两种模式，生成以AGENTS.md为入口的普通文件夹工作区，不依赖单一厂商，任何人打开文件夹即可看清系统状态。

**核心能力与机制：**
- 三原语：sequence编号串联步骤、shelf同构文件架、catalog索引文件，可嵌套成五种工作区形态。
- Build提取阶段与检查点建最小工作区；Restructure审计分类文件并生成迁移图，批准后迁移验证。
- 每步设check由人、脚本或小模型把关，并用walk test验证无记忆Agent仅凭文件能行动报状态。

- **技术生态**：Agent Skills (SKILL.md) / Markdown / AGENTS.md / Python 3 标准库脚本 / Codex / Claude Code / Gemini CLI / Cursor / GitHub Copilot
- **上手参考**：将icm-architect文件夹放入Agent的skills目录，如~/.agents/skills/或~/.claude/skills/，再对Agent说ICM this即可启动。
- **适合人群**：适合想用单Agent替代多Agent编排或整理仓库知识库者；重点看SKILL.md与walk test验证方法。
- **客观备注**：依赖Agent读取SKILL.md按结构行动；无Shell时可选Python脚本不可用，校验需check。

---

## 每周趋势 #3 · [langbot-app/LangBot](https://github.com/langbot-app/LangBot) · `新上榜`

⭐ 24,606 · 本周 +4,981 · Python · 未标注 License

**定位：** 多平台AI机器人框架，把大模型接入微信、QQ、飞书等聊天应用，自动答疑并处理日常任务。

LangBot解决AI与聊天工具割裂的问题：用户无需切换应用，在Discord、Telegram、微信、QQ、飞书、钉钉等渠道即可调用AI。它提供云端、桌面端与自托管服务端形态，用统一面板管理多平台机器人，可直连主流大模型，也可接入Dify、Coze、n8n等现有应用，并通过知识库、工作流和插件完成答疑、提醒与自动化任务。

**核心能力与机制：**
- 统一面板管理多平台机器人，官方支持Discord、Telegram、微信、QQ、飞书、钉钉等聊天应用。
- 可直连主流云端与本地大模型，也可接入Dify、Coze、n8n等现有Agent应用并通过MCP连接外部工具。
- 支持知识库问答、工作流自动化与插件扩展，可用定时或平台事件触发提醒、报名、告警转发等重复任务。

- **技术生态**：Python / Docker Compose / Dify / n8n / Ollama / MCP
- **上手参考**：可直接用云端版免部署，或下载桌面端免装Python/Docker；自托管可用一行脚本安装lbctl，或用Docker Compose启动后访问localhost:5300。
- **适合人群**：适合需要多渠道客服、社群运营或内部助手用户，进仓库后重点看平台适配说明、知识库与工作流配置及Dify/n8n接入文档。
- **客观备注**：桌面端仍为Beta且需开机运行，社区适配器不在官方测试内，自托管需自行配置各平台账号与API密钥。

---

## 每周趋势 #5 · [jesdga95/basalt](https://github.com/jesdga95/basalt) · `新上榜`

⭐ 6,924 · 本周 +3,397 · C++ · 未标注 License

**定位：** 为NVIDIA Blackwell显卡打造的本地大模型推理引擎，解决MoE显存不足痛点

Basalt是本地大模型推理服务端，专为NVIDIA Blackwell GPU（sm_120/sm_121）优化，支持Linux/Windows x64与DGX Spark等Arm64设备。它把放不进VRAM的MoE专家权重放到系统内存，可选多GPU运行，服务端兼容OpenAI与Anthropic API。

**核心能力与机制：**
- 针对Blackwell（sm_120/121）优化，支持x64与Arm64的DGX Spark等设备
- MoE专家权重放不进VRAM时卸载到系统内存，可选多GPU扩展，缓解显存容量限制
- 兼容OpenAI与Anthropic API，支持Qwen、DeepSeek、Gemma、GLM等多个模型

- **技术生态**：C++ / CUDA 13 / cuBLAS / NVIDIA Blackwell sm_120/121 / CMake + Ninja / OpenAI / Anthropic API / uv / Python 3.12+
- **上手参考**：解压预编译包用uv sync，或git clone后cmake --workflow --preset release构建，再basalt doctor检查、basalt serve启动。
- **适合人群**：适合有Blackwell显卡、想本地跑MoE大模型的开发者，建议重点看平台、模型与配置文档。
- **客观备注**：仅支持Blackwell与CUDA 13，需R580+驱动和足够系统内存，预编译包需glibc 2.38+。

---

## 每周趋势 #6 · [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `新上榜`

⭐ 12,666 · 本周 +3,924 · Python · 未标注 License

**定位：** 面向红队人员的开源自主黑客Agent，以终端CLI自动执行攻击任务并整合多种安全工具链

Decepticon是开源自主红队Agent，针对仅跑nmap写报告的浅层自动化，用Docker Compose拉起LiteLLM、Neo4j、LangGraph与沙箱等本地服务，在交互式终端CLI中运行。BloodHound CE、Sliver C2、Ghidra按需启动，并提供MCP与Python SDK供外部Agent复用。

**核心能力与机制：**
- XBOW基准Easy级45/45全通过，Medium级50/51、Hard级7/8通过，体现自主攻击完成能力
- 专业负载按需启动：BloodHound CE、Sliver C2与Ghidra，默认仅拉起核心本地服务栈
- 支持MCP接入Claude Code或Codex，pip SDK可复用Agent工厂、中间件与工具链

- **技术生态**：Docker Compose / LangGraph / LiteLLM / Neo4j / PostgreSQL / MCP
- **上手参考**：需Docker与Compose v2，macOS/Linux/WSL2执行curl安装脚本后运行decepticon onboard配置模型，再运行decepticon启动CLI
- **适合人群**：适合红队与安全研究人员，重点看XBOW基准复现、CLI的plan与双模式设计及MCP外部Agent集成文档
- **客观备注**：需自备模型API密钥并运行多项Docker服务，项目正移植Rust且桌面端未完成，License未标注需留意

---

## 每周趋势 #7 · [thesysdev/openui](https://github.com/thesysdev/openui) · `新上榜`

⭐ 23,523 · 本周 +4,643 · TypeScript · 未标注 License

**定位：** 面向开发者的全栈生成式UI框架，用紧凑流式语言让大模型直接输出可渲染的结构化界面

解决模型只能输出文本、前端手动拼界面的痛点。核心OpenUI Lang是紧凑流式语言：由组件库自动生成系统提示词，模型流式返回结构化UI，渲染器边收边解析。提供React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose运行时，React含内置组件库与聊天界面，同一输出可转Slack等平台原生卡片。

**核心能力与机制：**
- OpenUI Lang比JSON最多减少67% token，专为流式输出设计，模型边生成边被解析渲染
- 组件库驱动提示词生成：定义允许组件即生成系统提示词，内置图表、表单、表格、布局等组件可直接复用扩展
- 一套输出多端渲染：支持React等六种前端运行时，并输出Slack、Teams等平台原生交互卡片

- **技术生态**：OpenUI Lang / TypeScript / React / Vue/Svelte/Angular / SwiftUI/Jetpack Compose / LangChain/LangGraph
- **上手参考**：运行npx @openuidev/cli@latest create --name genui-chat-app，即可生成含流式渲染、内置UI与OpenUI Lang支持的聊天应用。
- **适合人群**：适合做AI助手、Copilot或聊天产品开发者，重点看组件库定义、提示词生成、多框架渲染器与Playground实测。
- **客观备注**：依赖外部LLM流式输出质量，组件库需自行定义或复用；仓库未标注License，商用前需确认授权。

---

## 每周趋势 #8 · [Niko1221/Strata](https://github.com/Niko1221/Strata) · `新上榜`

⭐ 62,983 · 本周 +9,653 · C++ · 未标注 License

**定位：** 跨平台本地大模型推理工具，面向消费级电脑用户，解决大模型在多品牌显卡上本地运行的适配问题。

Strata针对大模型依赖高显存服务器、普通电脑难以本地运行的问题，提供推理引擎与分档模型包。产品包括Windows、Linux、Mac桌面应用和终端应用，首次启动按显卡下载引擎，选模型即可聊天、编程和处理图片。差异在于按显存与内存提供不同规格模型包，并通过兼容接口连接多种编程工具。

**核心能力与机制：**
- 覆盖NVIDIA、AMD、Intel与Apple Silicon硬件，并为各平台提供专用安装适配指南。
- 按显存分档提供模型包，6GiB显卡或16GiB内存Mac即可起步，内存越大运行越快。
- 提供OpenAI与Anthropic兼容接口连接编程工具，运行strata connect查看具体配置方法。

- **技术生态**：C++ / GGUF模型包 / OpenAI兼容API / Anthropic兼容API / Docker
- **上手参考**：桌面版从Releases下载对应系统安装包，终端版用README提供的curl或PowerShell命令安装后运行strata launch。
- **适合人群**：适合想在自有电脑本地运行大模型并接入编程工具的开发者，重点看模型选型与工作原理文档。
- **客观备注**：未标注开源协议，部分硬件如RX 6800/6900为实验支持，模型包体积较大且首次启动需下载对应引擎。

---

## 每周趋势 #10 · [stablyai/orca](https://github.com/stablyai/orca) · `新上榜`

⭐ 181,271 · 本周 +19,830 · TypeScript · 未标注 License

**定位：** Orca是桌面Agent IDE，用自有订阅调度多机器人并行开发与远程审查。

Orca定位为Agent IDE，解决单Agent串行开发、离开工位无法跟进的问题。它以桌面端为中心，兼容任意终端CLI Agent，可在Chat UI与原始CLI间无损切换；通过并行Worktree隔离多Agent工作区，支持远程服务器、SSH或云VM运行，并以移动端、Slack触发Bot，用Diff审查与Git集成回传反馈闭环。

**核心能力与机制：**
- 从Slack或GitHub触发Bot，用自有Claude Code订阅修Bug并返回已测试PR供审查。
- 主Agent可拆分大任务并启动独立Worktree的Worker Agent并行执行，再汇总结果交回用户。
- 可配对远程Orca Server、SSH主机或为Worktree开云VM，笔记本休眠时Agent仍持续运行。

- **技术生态**：TypeScript / Claude Code / Codex / Git Worktree / SSH远程主机 / Slack/GitHub/Linear集成
- **上手参考**：从官网下载Orca桌面端，自备Claude Code或Codex等CLI Agent订阅，可选配对远程Orca Server与移动App后启动使用。
- **适合人群**：适合同时跑多个CLI Agent的开发者与小团队，重点看Bots安全文档、编排CLI与远程运行对比。
- **客观备注**：需自备Claude Code/Codex等订阅，成本与可用性受第三方限制；仓库未标注License。

---

## 每周趋势 #11 · [andrewyng/openworker](https://github.com/andrewyng/openworker) · `新上榜`

⭐ 23,517 · 本周 +2,385 · Python · 未标注 License

**定位：** 桌面AI同事应用，面向日常办公，自选云端或本地模型，跨工具执行任务并受审批管控。

OpenWorker是本机桌面AI同事，解决整理资料、写文档、审代码和汇报的痛点。它以Agent循环调用工具，连接GitHub、Slack等工具并以MCP扩展，可在Slack中@OpenWorker委派任务执行。差异在治理：危险操作硬底线、默认审批、授权逐步升级为规则或白名单，并以OpenShell沙箱隔离命令。

**核心能力与机制：**
- 治理四层设计：危险不可逆操作设硬底线永不自动放行，默认审批，授权可升级为规则或白名单且可撤销。
- 自选云端或Ollama本地模型，连接GitHub、Slack等并以MCP扩展，Slack中@即可委派。
- 可做调研成稿、安全扫描与复扫、晨报周报，并提供TypeScript SDK与Rust引擎构建Agent应用。

- **技术生态**：TypeScript SDK / Rust 引擎 / Ollama / MCP / NVIDIA OpenShell / Python
- **上手参考**：下载桌面版打开，在Settings→Models&Keys加Key或连Ollama，选文件夹下达任务；SDK用npm install @openworkerai/harness-sdk。
- **适合人群**：适合在本机用AI处理办公、审代码与定时任务的团队，重点看治理审批、OpenShell沙箱与harness SDK文档。
- **客观备注**：仍为open beta，Windows未签名触发SmartScreen警告，需自备模型Key或Ollama。

---

## 每周趋势 #12 · [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) · `新上榜`

⭐ 8,813 · 本周 +3,362 · TypeScript · 未标注 License

**定位：** 本地AI桌面工作室，集聊天、图像视频生成与编程Agent于一体，免终端免云端开箱即用。

针对想本地用AI却被终端、Docker和配置文件劝退的用户，它把聊天、编程Agent、图像与视频生成整合为单个桌面应用，本地模式全程在本机运行、无需账号。编程Agent先展示diff并支持逐块审查、运行中纠偏与回退，图像视频可在同一窗口完成，硬件不足时可切换可选的LU Cloud托管GPU。

**核心能力与机制：**
- 编程Agent先展示diff，支持逐块审查变更、运行中调整任务方向，并可回退到任意消息之前。
- 聊天窗口内直接生成图像与视频，支持多训练角色同框、场景转视频与长视频拼接，运行前自动释放显卡。
- 本地模式免Docker、终端与配置文件，聊天8GB内存可跑，图像需6-8GB显存，大视频模型需12GB以上。

- **技术生态**：TypeScript / Windows / macOS / Linux / Android / Whisper / Parakeet / NSIS / AppImage / DMG / AGPL-3.0
- **上手参考**：从Releases下载平台安装包，Windows运行setup.exe、macOS打开.dmg、Linux用AppImage，安装后选模型即可，无需终端配置。
- **适合人群**：适合想免折腾本地跑AI的用户，进仓库重点看平台支持、模型硬件要求与CHANGELOG中Agent的更新说明。
- **客观备注**：macOS版为Beta且仅支持Apple Silicon，部分功能未完全测试，大视频模型需较高显存。

---

## 7天新星 #1 · [tiann/iDroid](https://github.com/tiann/iDroid) · `新上榜`

⭐ 12,144 · 7天新星 · C++ · GPL-3.0

**定位：** 面向arm64手机，在普通Android应用内原生运行未修改iOS，无需刷机Root。

iDroid在Android应用内运行未修改iOS至主屏幕，不刷机、不Root、不模拟CPU。因与iPhone同为arm64，它只替换内核：ikernel用seccomp拦截调用，模拟XNU的BSD、Mach IPC与IOKit，iOS进程以Linux进程在沙箱运行并共享内存。Metal转Vulkan加速，触摸、声音与传感器直通。

**核心能力与机制：**
- ikernel用seccomp拦截iOS调用并模拟XNU的BSD、Mach IPC与IOKit，无CPU模拟。
- arm64原生直跑无指令翻译，后续启动一分钟内进主屏幕，Metal经Vulkan最高120FPS。
- 普通应用形态保留Android系统，切后台继续运行，支持全屏触摸手势、声音与网络，并可安装未加密.ipa。

- **技术生态**：ikernel / seccomp/XNU / Metal转Vulkan / reims-vgpu / arm64 / Docker
- **上手参考**：下载Releases的iDroid-*.apk安装打开，按向导检查设备、解除子进程限制，下载约11GB固件或选本地IPSW，准备后启动iOS。
- **适合人群**：适合arm64系统虚拟化爱好者，重点看architecture.md、gpu说明与KNOWN-ISSUES兼容性。
- **客观备注**：项目仍在开发中，功能不完整；需6GB内存、50GB存储及特定内核，App Store加密应用无法运行。

---

## 7天新星 #2 · [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) · `新上榜`

⭐ 6,419 · 7天新星 · Python · MIT

**定位：** 面向本地用户的CLI工具，一键检测硬件自动选装无审查模型，离线运行避免云端拒答与隐私外传

解决云端AI拒答、聊天数据上传服务器，以及自选本地模型需对比上百模型量化与显存适配的痛点。工具以终端CLI形态运行，先读取GPU、内存与剩余磁盘，再按UGI等排名推荐适配的无审查模型与原厂模型供对比选择，随后安装Ollama并构建my-ai，按可用内存调至8K-64K上下文，最后测速并用20个问题做拒答测试。

**核心能力与机制：**
- 自动读取GPU、RAM与磁盘空间，筛选能装下的最强无审查模型，不适配时提示最接近的替代型号。
- 自动安装Ollama并构建my-ai，按空闲内存把上下文从默认4K提升到8K至64K，缓解长对话遗忘。
- uai test以20题测拒答，RTX 3060 12GB实测20/20通过，约38.5至41 tokens/s。

- **技术生态**：Python 3.9+ / Ollama / GGUF / CLI / UGI Leaderboard
- **上手参考**：macOS/Linux执行curl安装脚本，Windows用PowerShell命令，或clone后运行python3 uai.py，需Python 3.9+。
- **适合人群**：适合想本地离线用无审查模型的桌面与手机用户，重点看README对比表、PHONE.md与uai test实测。
- **客观备注**：README称Mac、Linux与手机尚未实测，仅RTX 3060 12GB有数据，跨设备适配需自行验证。

---

## 7天新星 #3 · [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) · `新上榜`

⭐ 4,540 · 7天新星 · Python · Other

**定位：** 面向量化交易初学者的免费开源课程工具包，用Claude辅助从入门概念学到回测与风控实盘。

它解决交易新手不知学什么、易在回测中自欺的问题，以GitHub文档仓库形态组织7阶段学习地图与30天计划，含44个源自论文的策略讲解和13个可离线运行的Python回测。页面内置Ask Claude与Open in Claude Code按钮，可直接调用Claude读文档、跑脚本，并配MCP、技能与护栏工作流。

**核心能力与机制：**
- 44个策略均按思路、原理、规则、失效场景与原论文结构讲解，覆盖股票、加密、期权波动等类别。
- 13个Python回测可离线运行，强调无未来函数、计入真实成本并保留样本外验证，避免过拟合自欺。
- 集成Claude工作流：100个可复制提示词、MCP与技能代理配置、安全护栏及/learn等斜杠命令。

- **技术生态**：Python / Claude Code / Claude / MCP / GitHub
- **上手参考**：在GitHub按身份选路径：新手走Stage 0与30天计划，开发者先看Foundations再跑回测；点击Open in Claude Code在仓库内用Claude学习。
- **适合人群**：适合量化新手、转行程序员与备考者，建议重点看学习地图、回测陷阱清单与Claude工作流章节。
- **客观备注**：内容依赖Claude与Claude Code服务，策略仅供学习研究，实盘前需按仓库护栏与回测清单自查风险。

---

## 7天新星 #4 · [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) · `新上榜`

⭐ 3,838 · 7天新星 · Python · MIT

**定位：** 面向量化交易者的Python数学库，含50公式与百余个测试函数，解决策略检验与定价计算

该库针对量化公式分散、AI心算易错、回测难辨真假的问题，按概率、统计、线代、优化、时序等10层组织50个公式。每式配简释、盈利算例、面试问法和可导入的Python函数，并以226个单元测试锁定数值。形态包括Python库、qtmath-check体检工具和MCP服务端，供Claude、Cursor、Codex调用函数计算。

**核心能力与机制：**
- 50个公式配152个测试函数，仅用numpy与scipy，覆盖Kelly仓位、期权定价与VaR计算
- qtmath-check输入日收益CSV，输出Sharpe显著性、PSR/DSR、VaR、ES与三档结论
- MCP提供150个工具供Claude、Cursor、Codex调用，含公式与示例，避免AI心算估算

- **技术生态**：Python / numpy / scipy / MCP / Claude Code / Cursor
- **上手参考**：执行pip install git+仓库地址安装qtmath，import qtmath as qm调用函数，或运行qtmath-check加CSV文件体检策略
- **适合人群**：适合量化交易开发者、回测者与面试备考者，重点看10层公式文档、qtmath-check示例与MCP工具说明
- **客观备注**：仅做统计检验不能证明策略有效，无法发现前视偏差、遗漏交易成本或市场状态变化，需结合回测审查

---

## 7天新星 #5 · [anshpay/simbox](https://github.com/anshpay/simbox) · `新上榜`

⭐ 3,230 · 7天新星 · Python · MIT

**定位：** Linux上运行Apple模拟器与Mac-free开发的CLI编排工具，免macOS虚拟机

解决Linux开发Apple应用需嵌套虚拟机、40+GiB Xcode与3分钟冷启动的问题。simbox是零依赖Python CLI，以x86sim零VM直跑ARM64版27.2模拟器并用Metal-over-Vulkan加速；以reims-vgpu+QEMU/KVM提供macOS虚拟机，支持无Mac的SwiftUI/XCTest构建。

**核心能力与机制：**
- 零VM运行ARM64版27.2全系模拟器，Metal-over-Vulkan加速，含折叠屏与Face ID
- 无Mac闭环：3.1GiB SDK，SwiftUI重建1.16s，XCTest 8.30s，支持RN/Flutter
- 完整macOS KVM：16.2s冷启动至SSH，316ms中位唤醒，0% CPU待机，60fps Metal与13种显示预设

- **技术生态**：Python CLI / x86sim / QEMU/KVM / reims-vgpu / Metal-over-Vulkan / Darling
- **上手参考**：通过simbox native/dev/turbo运行模拟器，simbox vm/iphone启动macOS KVM，安装见Quickstart，前置x86_64 Linux与KVM
- **适合人群**：适合Linux上做Apple多端开发测试者，重点看Benchmarks与Architecture核对实测数据和硬件要求
- **客观备注**：Apple限制Xcode仅限Apple硬件macOS，违规或致下架、证书撤销与资格终止，须读NOTICE

---

## 7天新星 #6 · [Misakago/banana-live2d-studio](https://github.com/Misakago/banana-live2d-studio) · `新上榜`

⭐ 3,177 · 7天新星 · TypeScript · AGPL-3.0

**定位：** 开源WebGL2虚拟形象工作室，面向主播与创作者，提供本地面捕、物理与角色制作工具。

针对传统Live2D依赖闭源Cubism SDK、制作门槛高的问题，该项目用零SDK自研WebGL2 2.5D引擎实现贝塞尔曲面变形与Body→Neck→Head前向运动学，配合Physics3多段摆锤物理和本地MediaPipe面捕。产品为Web工作室，可试玩角色、调参数、面捕说话、导出快照，并支持桌宠与GitHub扩展包。

**核心能力与机制：**
- 零SDK WebGL2引擎用4×4贝塞尔FFD与Stencil蒙版，实现透眉透眼、刘海投影等二次元渲染。
- Physics3十组耦合摆锤驱动头发猫耳裙摆，本地MediaPipe ARKit52面捕带隐私点云模式。
- Agent Skill将设定图四轮拆件为47层部件，?pkg=链接可加载GitHub角色与插件扩展包。

- **技术生态**：TypeScript / WebGL2 / MediaPipe Face Landmarker / Physics3 / Cloudflare Workers / ARKit 52
- **上手参考**：执行 npm install 与 npm run dev 本地启动；npm run build 生成离线静态产物，npm run deploy 部署至Cloudflare Workers。
- **适合人群**：适合虚拟主播与Live2D创作者，重点看src/engine渲染物理、面捕源码及Agent Skill拆件流程。
- **客观备注**：AGPL-3.0协议，角色素材多为CC BY-NC-ND商用需授权；云端朗读会发送文本与密钥。

---

## 7天新星 #7 · [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) · `新上榜`

⭐ 3,165 · 7天新星 · 未知语言 · 未标注 License

**定位：** 用单个SVG代码文件统一生成图像、视频、文字与音频，为多模态模型提供可解释的共享表示。

针对视觉、语言、音频映射到隐空间后难以解释的问题，Qwen-SVG提出用纯代码的共享表示统一生成三类模态。单个SVG文件内组合CodeImage绘制静态画面、CodeVideo添加动画、CodeLanguage排版或描绘文字、CodeAudio编码声音，浏览器直接渲染画面并由JavaScript解码音频，结果可编辑、可定位元素。

**核心能力与机制：**
- CodeImage用路径和基本形状定轮廓、渐变表现光影材质、分组组织对象部件，便于定位和修改单个元素。
- CodeVideo用动画元素或CSS关键帧控制移动、旋转、缩放与时序，分别管理翅膀扇动、姿态和漂移轨迹。
- CodeLanguage支持多语言排版与笔画书法，CodeAudio用量化余弦系数与噪声编码，JS解码声音。

- **技术生态**：SVG / JavaScript / CSS @keyframes / CodeImage / CodeVideo / CodeLanguage / CodeAudio
- **上手参考**：下载README链接中的SVG源文件，用浏览器打开即可渲染，点击场景播放音频。
- **适合人群**：适合研究多模态统一表示、SVG生成与可编辑媒体的开发者，建议重点看四类Code模块的示例文件与Paper说明。
- **客观备注**：仓库未标注License，README以概念示例为主，未见模型权重或生成命令，复用前需确认授权与完整实现。

---

## 7天新星 #8 · [sai2fast/zword](https://github.com/sai2fast/zword) · `新上榜`

⭐ 2,874 · 7天新星 · Rust · Apache-2.0

**定位：** 为AI Agent打造的Rust逆向引擎，数秒反编译整个二进制并给出可溯源的伪代码证据

Zword读取可执行文件、库、固件和应用包，定位函数、追踪引用并将机器码反编译为带类型的C代码。它提供终端CLI `zword`与可多Agent共享的MCP服务端`zword-mcp`，一次调用返回函数、调用者、伪代码及证据，并区分直接读取与推断内容，在IPSW、APK、IPA等容器内保留原始坐标。

**核心能力与机制：**
- 全二进制高速反编译：12000函数二进制7秒内完成，5个真实二进制34063个函数18秒生成伪代码且无失败
- 原生MCP一调用工具：支持查找、反编译、调用者、字符串与差异查询，分页紧凑返回，中断的扫描可续跑
- 结果可验证：DecBench三组Union居非LLM工具首位，区分直接读取与推断，伪代码引用原始指令

- **技术生态**：Rust / MCP Server / zword CLI / IPSW/APK/IPA容器 / DecBench基准
- **上手参考**：无需JVM、Python或项目配置，单Rust二进制可在Linux、macOS或Windows运行；终端使用zword，Agent通过zword-mcp服务端接入。
- **适合人群**：适合AI Agent开发者与逆向工程师，重点看Benchmarks中DecBench准确率与全二进制速度对比。
- **客观备注**：部分函数为partial状态需核对原始字节；官方注明Ghidra/Kuna对比测试日期不同且未重跑。

---
