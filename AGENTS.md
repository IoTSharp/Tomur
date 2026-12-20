# AGENTS.md

本文件记录 Tomur 仓库内 AI 智能体与自动化工具必须遵守的长期约束。任何修改 Tomur 文档、代码、前端、API、运行时或发布流程的任务，都必须先读取本文件。

## 指令层级与外部文档

- 修改一个目录前，读取从仓库根到目标目录的所有 `AGENTS.md`。离目标目录最近的文件对其子树更具体，不能把上游子仓库的局部限制扩散成 Tomur 全局规则。
- `native/llama.cpp`、`native/stable-diffusion.cpp` 和 `native/whisper.cpp` 等子树如有自己的 `AGENTS.md`，进入这些目录时必须一并遵守。修改前先记录适用文件和冲突处理结果。
- OpenAI 模型、API 参数、端点能力和迁移行为属于外部事实。先查系统 `.system/openai-docs` 与当前官方开发者文档，再决定 Tomur 的兼容边界。官方能力说明不等于 Tomur 本地 runtime 已接入或已验证。

## 产品定位

- Tomur 是面向本地 AI 工作负载的运行时与开发者工作台，基于 .NET 10 与 C# 构建。
- Tomur 将模型服务、兼容 API、模型资产管理、运行时诊断和 Web 工作台整合在同一个本地进程中。
- Tomur 的默认场景是离线优先、隐私敏感、低运维成本的个人与团队开发环境。
- Tomur 不是行业方案平台、数字员工平台、Mission Control 平台、复杂工作流治理平台或多租户服务器产品。
- 文档和 UI 只描述 Tomur 自身，不引入外部产品背景、迁移叙事或旧平台定位。

## 文档口径

- README 必须像正式开源项目首页，保持克制、清晰、专业。
- 不要使用口语化、内部备忘录式或营销式表达，例如“核心程序名就是”“目标体验接近”“当前状态很早期”“先怎样再怎样”等。
- README 聚焦项目定位、项目目标、核心能力、架构概览、运行时资产和路线图入口。
- ROADMAP 是唯一长期阶段计划文件，文件名固定为 `ROADMAP.md`。
- CHANGELOG 记录已完成历史，文件名固定为 `CHANGELOG.md`；ROADMAP 不再展开已完成阶段的历史细节。
- README 和 ROADMAP 可以使用少量表情作为视觉导航；表情应服务信息层级，不得写成娱乐化或营销化文案。
- ROADMAP 必须使用数字顺序与状态标记表达阶段进度。
- 不再创建或引用 `MIGRATION_ROADMAP.md`。
- 不要在 Tomur 文档中出现 `Camel.NET`、`CamelNET`、迁移来源、旧服务器模块或旧平台背景。
- 除非代码已经存在并可运行，否则不得把路线图能力写成已实现。
- 文档默认使用中文，除非文件已有明确英文风格或用户指定英文。

## 工程边界

- `Tomur.csproj` 继续承载 CLI、本地 HTTP API、服务模式启动、runtime 管理和 Web 静态资源托管。
- 允许在 `providers/` 下建立独立 C# 类库项目，用于隔离纯托管模型提供器；提供器不得拆成独立产品、服务进程或另一套 HTTP API。
- 现有 llama.cpp、Whisper、OCR、stable-diffusion.cpp 与 TTS native runtime 路径必须保留；新增托管提供器是并行选择，不得以替换或删除现有 native 能力为前提。
- `Program.cs` 必须承担进程入口、顶层命令分发和全局帮助；CLI 具体实现按类别放在 `app/Cli/`。
- 除模型提供器及其必要的稳定契约外，不因功能分类继续拆分 C# 项目。
- `tests/` 允许按验证阶段建立独立 .NET 测试项目；测试项目不属于产品拆分，不得承载另一套服务或公开 API。
- 不直接依赖外部服务器项目，不引入 PostgreSQL、RBAC、SSO、复杂审计、多租户治理或后台管理壳作为默认能力。
- 默认本地状态使用文件系统与 SQLite-first 设计。
- 用户面对的是 Tomur 本地程序，不要求理解底层 native backend、模型目录实现或内部适配层。

## 命名约束

- 不把项目名作为普通文件名、类名、record 名、接口名或枚举名的前缀。
- 避免把产品名直接拼到 `Configuration`、`RuntimeStatus`、`ApiKeyStore` 等语义名之前；优先使用 `LocalConfiguration`、`RuntimeStatusResponse`、`ApiKeyStore` 这类上下文明确的名称。
- 项目文件、命名空间、产品名、服务名、公开命令和文档中必要的产品称呼不受此约束影响。
- 新增代码前应检查同目录既有命名风格，保持名称短、明确，并避免重复表达所在项目或文件夹上下文。
- 托管模型提供器按模型架构或能力命名，不使用参考实现、上游项目或第三方运行时的项目名作为程序集名、命名空间、类型名、provider ID、配置键或诊断代码。

## API 优先级

- 第一阶段先实现 API 级访问能力。
- 必须优先提供：
  - `GET /health`
  - `GET /api/version`
  - `GET /v1/models`
  - `POST /v1/chat/completions`
  - `POST /api/chat`
- OpenAI / Ollama 兼容 API 是核心能力。
- OpenAI / Ollama 兼容聊天端点必须支持标准工具声明、模型返回 tool calls，以及客户端执行工具后通过后续消息回灌结果；兼容端点不得在服务端擅自执行客户端声明的任意函数。
- `POST /api/agents/chat` 可以让模型在有界服务端循环中自主选择 Tomur 本地工具；循环必须限制最大轮次并校验工具参数。
- 只读 Tomur 工具可以自动执行；任何有副作用的工具都必须位于请求显式 allowlist 内，并在执行前取得明确确认，不得因模型选择而绕过安全边界。
- R22 决策能力通过同进程 C# provider 接入独立 Sezika 类库，使用独立 decision 契约；类型化预测不得冒充聊天生成，模型/工具/action 建议不得视为执行授权。
- R13 协议能力聚合包含 Claude Code 所需的 Anthropic Messages 兼容入口：`GET /v1/models?limit=1000`、`POST /v1/messages` 与 `POST /v1/messages/count_tokens`。
- Claude Code / Anthropic Messages 兼容入口必须映射到 Tomur 本地模型与本地 runtime；未下载模型、runtime 不可用或上下文超限时返回对应协议风格的清晰诊断，不得伪造推理结果。
- R20 Tomur Realtime v1 原生入口固定为 `GET /api/realtime/status`、`POST /api/realtime/tickets` 与 WebSocket `/api/realtime/v1`，subprotocol 保持为 `tomur.realtime.v1`。
- Realtime v1 首个发布边界仅允许 loopback；必须校验 Host、浏览器 Origin、subprotocol、连接配额和身份凭据。一次性 ticket、API key、session token 或重连 token 不得进入 URL query 或日志。
- Realtime 认证失败、协议错误或配额拒绝必须在分配 native session 前结束；控制事件、音频帧、队列、超时、单次发言和 session 必须有明确上限，不得静默丢弃或无界缓冲。
- Realtime gateway available、VAD/ASR/TTS model ready、session warm、full duplex connected 与 realtime smoke passed 必须分开表达；未接通增量本地 runtime 时返回明确不可用诊断，不得伪造 transcript、文本或音频。
- Realtime Web 默认使用半双工；双向模式必须显式选择实验选项并确认设备 AEC 已启用，未取得性能、回声与质量证据前始终报告 degraded/unverified。语音模型按 session 驻留，普通推理、模型卸载和 runtime repair 必须遵守同一进程内资源预留与取消边界。
- 未接通本地 runtime 时，API 必须返回清晰的未配置或不可用诊断，不得伪造推理结果。
- Streaming、错误响应、模型未下载、runtime 不可用、上下文超限等协议行为必须明确设计。

## OpenAI 模型兼容边界

- 当前官方迁移参考为 [GPT-6.3 Astra 使用指南](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra.md)，模型详情见 [GPT-6.3 Astra 模型页](https://developers.openai.com/api/docs/models/gpt-6.3-astra.md)。其中 `gpt-6.3-astra` 是外部 OpenAI 模型标识，不能作为 Tomur 本地模型或默认 catalog 条目自动引入。
- GPT-6.3 Astra 的官方新能力包括持续推理、原生音频理解和通过 Responses 工具实现的视频理解。持续推理最长可运行 24 小时，属于外部 API 能力。不得把这些能力写成 Tomur 已有的本地推理、Realtime 或 `/api/agents/chat` 能力，除非实现和对应证据同时存在。
- 官方持续推理属于 Responses API beta 用法，需要 `background: true`、托管 `clock` 工具和 `reasoning.experimental.persistent.deadline: "24h"`，并且不能同时设置 `reasoning.effort`。这些请求约束不属于 Tomur 本地有界 agent loop。
- 从 GPT-6.2 Astra 迁移时，官方说明大多数工具和 reasoning effort 可以保留，但 GPT-6.3 Astra 不支持 `reasoning.mode: "pro"` 或 `service_tier: "ultrafast"`。Responses API 应改用 `fast` 或项目默认服务层级。当已保存 agent 或现有 session 原本使用 `"ultrafast"` 时，Agents API 必须在同一请求中同步调整服务层级。
- 官方模型页列出的 `structured_outputs` 和 `function_calling` 仍是外部 API 能力。Tomur 当前对 `function.strict` 的拒绝属于本地兼容缺口，必须按 Tomur 的诊断和路线图边界记录，不能归因于 GPT-6.3 Astra。
- GPT-6.3 Astra 的外部模型页支持 Responses 和 Chat Completions，并将 Realtime、Assistants、Speech generation、Transcription 和 Videos endpoints 标为不支持。Tomur 的本地 Realtime v1 与 native 音频路线是独立能力，不能从该外部矩阵推断其实现状态。
- 当验证属于任务范围或用户明确要求时，任何 OpenAI 模型或提示词迁移都要使用固定的代表性任务集和生产 reasoning 设置进行稳健评测，并记录模型、参数、输入集、结果和未运行项目。一次 smoke 或静态兼容检查不能单独证明迁移成功。
- Tomur 的 OpenAI 兼容层必须单独记录“已接入”“已验证”“未实现”和“不可用诊断”。外部模型端点支持矩阵不能替代 Tomur 本地 provider、native runtime 或真实模型证据。

## 模型 Catalog 与下载

- `tomur pull`、`tomur list` 和 `tomur ps` 属于 Tomur 单体公开命令。
- 模型下载必须写入 Tomur 数据目录下的模型目录，并记录安装清单；不得把模型权重打包进程序二进制。
- 下载必须支持断点续传、checksum 校验、proxy 配置、license 提示和硬件档位推荐。
- `GET /api/models/catalog` 与 `GET /api/models/installed` 是本地模型资产管理 API；`/v1/models` 与 `/api/tags` 只暴露本地可见模型资产。
- 校验失败或 bundle 必需资产缺失时，不得把模型标记为可用。
- R6 只代表模型资产准备与可见性管理，不代表 R7/R8 推理能力已经完成。

## 运行时与发布

- Tomur 目标是自包含、单文件、Native AOT 友好。
- Tomur 同时支持 native runtime 与纯 C# 托管模型提供器；模型格式、架构和 provider 匹配必须显式、可诊断，native 路径继续作为已验证的默认路径。
- `tomur` 发布产物应携带必要的 C++ native dynamic libraries，降低用户手工准备运行时的成本。
- 模型权重、SQLite 数据库、日志、用户文件和生成结果不硬编码进程序二进制，由 Tomur 管理在本地数据目录中。
- native libraries 可以作为 bundle 资产携带，并在首次运行或版本变化时释放到 Tomur 管理的 runtime 目录。
- 缺失或损坏的 native library 必须通过 `tomur doctor`、API 和 UI 返回可诊断错误。
- native 推理继续通过 C# 调用动态库实现；纯托管提供器可以使用 C# 实现模型加载、张量算子、缓存和推理核心，但不得在内部回退到未声明的 P/Invoke 或第三方 native dynamic library。
- 纯托管性能路径可以使用 `unsafe`、`Span<T>`、`MemoryMarshal`、`RandomAccess`、内存映射和 `System.Runtime.Intrinsics`，同时必须保留边界检查、模型元数据校验、资源上限和取消响应。
- 托管 provider 通过 `Tomur.csproj` 的项目引用静态纳入主程序，并通过稳定契约项目与宿主隔离；Native AOT 与非 AOT 发布使用各自构建时包含的 provider 集合，不从外部目录动态加载任意托管程序集。
- AOT / trimming 警告必须逐项处理，不得用 blanket suppression 掩盖。
- Sezika 决策 provider 的模型、CPU/GPU 算子与调度必须使用 C#，运行时仅允许系统/显卡驱动调用，不以 native 数值库替代。ILGPU 规划作为构建期 kernel 编译器；AOT runtime 不依赖其运行时 IL 读取或 Reflection.Emit。GPU/AOT 路径需独立实卡验证，该约束不替代 Tomur 现有 native runtime 路线。

## Native 能力范围

- 默认 native runtime 方向包括：
  - llama.cpp
  - Whisper
  - OCR native
  - HyperLPR3 / MNN 车牌识别
  - stable-diffusion.cpp
  - llama.cpp TTS / GGUF TTS
- 必须保持 ggml 相关 native 资产的隔离与可诊断加载。
- 不把 DeepSeek 本地 GGUF 写入默认 catalog 或默认配置。
- 不重新引入 Kokoro 作为默认 TTS 路线。

## 前端技术约束

- Tomur Web UI 采用 React + TypeScript + Vite。
- UI 组件体系直接使用官方 Ant Design X 技术栈：
  - `antd`
  - `@ant-design/x`
  - `@ant-design/x-markdown`
  - `@ant-design/x-sdk`
- 不使用 Vue、Blazor、Svelte 或自研 AI 对话基础组件作为 Tomur Web UI 默认路线。
- 不自研 Bubble、Sender、Conversations、Attachments、Prompts 等基础 AI 对话组件，除非官方组件无法满足本地运行约束。
- Web UI 始终由 Tomur 本地 HTTP 服务托管，不拆成独立产品。
- Web UI 默认采用 Chat-first 信息架构；首屏不把 Models、Downloads、Runtime、Files 作为一级导航。
- Models、Downloads、Runtime、Files 默认收敛在 Settings 分组、状态抽屉或 Chat 上下文诊断入口中。
- 默认入口应提供可直接使用的 Chat 工作台，不做营销 landing，也不做管理后台式首页。

## 服务运行

- Tomur 必须支持交互式 CLI、本地 HTTP 服务和系统服务形态。
- Windows 服务名保持为 `Tomur`。
- Linux unit 名保持为 `tomur.service`。
- macOS 使用 launchd user agent，label 保持为 `dev.tomur.service`。
- 服务模式与 `tomur serve` 使用同一套 host 逻辑。
- 服务安装、卸载、启动、停止和状态查询必须通过 C# CLI 实现，不新增 PowerShell、Python 或 shell 脚本作为主流程。
- 无参数启动与 `tomur open` 是 Tomur 单体的双击启动路径；原生托盘图标必须在 Tomur 自身外壳中实现，不接线外部旧桌面项目。

## 本地目录约定

- Windows 数据目录：`%LOCALAPPDATA%\Tomur`
- Linux 数据目录：`~/.local/share/tomur`
- macOS 数据目录：`~/Library/Application Support/Tomur`
- runtime 缓存：`<data>/runtime`
- 模型目录：`<data>/models`
- SQLite 数据库：`<data>/tomur.db`
- 日志目录：`<data>/logs`

## 验证规则

- 当前默认协作方式下，除非用户明确要求验证，不主动执行构建、测试或启动。
- Tomur 作为独立本地程序，可以规划本机 `dotnet build`、`dotnet test`、`dotnet run`、`dotnet publish` 验证路径；但执行前必须遵守用户是否要求验证的约束。
- 前端验证在用户明确要求时执行，优先使用项目内 package scripts。
- 不对外部父仓库的服务器项目执行本机 `dotnet build`、`dotnet test`、`dotnet run`、`dotnet ef`。
- Tool Calling 文档必须区分“已接入”与“已验证”；未执行构建、测试或真实模型 smoke 时，不得把协议字段、模型工具选择或完整循环写成已验证证据。

## 变更纪律

- 保持变更紧贴当前阶段，不提前引入复杂后台、团队治理、多机调度或企业部署能力。
- 修改 README、ROADMAP、AGENTS.md 时，必须保持三者口径一致。
- 新增路线图能力时，先在 `ROADMAP.md` 对应阶段登记目标、边界和验收条件，再实现代码。代码和证据完成后，更新 README、CHANGELOG 与 ROADMAP 状态，未验证内容标为 pending。
- 删除或改名公开命令、API 路径、默认目录、服务名、unit 名前，必须同步更新 README、ROADMAP 和本文件。
