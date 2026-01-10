# MCP+A2A 从0到1构建类 Manus 多Agent 全栈应用——实施指南

本指南基于课程目录与要求，为每一章提供：技术选型、使用工具、交付物（deliverables）以及如何利用这些工具达成目标的简要步骤。默认技术栈以 Python + FastAPI 为后端，Redis + Postgres 为基础设施，Docker 提供沙箱与部署，Playwright/BrowserUse 实现浏览器自动化，MCP 与 A2A 负责工具与多Agent协作。

## 全局前置
- 技术选型：
  - 后端：Python 3.10+，FastAPI，Pydantic，SQLAlchemy/asyncpg，httpx
  - 消息与缓存：Redis（含 Streams）
  - 数据库：Postgres（Alembic 迁移）
  - 浏览器自动化：Playwright（首选），必要时 BrowserUse（CDP 驱动）
  - LLM 提供商：DeepSeek（Chat/Reasoning），OpenAI（多模态 GPT）
  - 协议：MCP（工具与外部环境统一协议），A2A（Agent 间通信协议）
  - 部署与沙箱：Docker，Supervisor，Xvfb、x11vnc、websockify、socat、Chrome
- 环境工具：uv（Python 包管理器）、Postman、pytest
- 配置与可观测：.env、统一日志、统一异常响应、健康检查

---

## 第1章 课程介绍与安排
- 技术选型：无需编码，明确整体架构与目标。
- 工具：README 与项目路线图文档。
- 交付物：项目 README（目标、架构草图、章节与里程碑、依赖清单）。
- 操作要点：在仓库根目录建立 README，阐明后续每章可验证的产物与接口。

## 第2章 Agent 应用开发全景
- 技术选型：选定核心 LLM 提供商（DeepSeek + OpenAI），统一通过 OpenAI SDK（或兼容接口）抽象调用。
- 工具：OpenAI Python SDK、DeepSeek API、Postman。
- 交付物：
  - 简单单 Agent Demo（一个最小的 ChatAgent：对话、工具调用占位）。
  - 技术路线文档（LLM、工具、沙箱、MCP、A2A 的协作关系）。
- 操作要点：用 SDK 初始化客户端，编写最小对话与工具调用的示例，确认 API 密钥与配置可控。

## 第3章 多Agent协作系统探索
- 技术选型：多Agent 架构（Planner + Executor + Tools），消息总线（Redis Streams），持久层（Postgres）。
- 工具：架构图（文本/PlantUML）、用例清单、ReACT 模式分析。
- 交付物：
  - 架构设计文档（组件关系、状态流转、事件模型）。
  - 核心领域模型草案（Task、Agent、Event、Tool、Plan）。
- 操作要点：明确 Planner 负责分解与分配，Executor 负责执行与汇总，工具作为外部能力被调度。

## 第4章 技术栈与环境准备
- 技术选型：uv 管理依赖，统一用 OpenAI SDK 对接多模型，httpx 做通用 HTTP 客户端。
- 工具：uv、OpenAI SDK、DeepSeek API、Pydantic、FastAPI。
- 交付物：
  - 依赖清单与锁（pyproject.toml / uv.lock）
  - LLM 调用最小可运行示例（含流式事件输出与 JSON 输出）。
- 操作要点：
  - 使用 uv 初始化项目与安装依赖；在 FastAPI 中暴露一个“echo + LLM”路由以验证调用与流式输出。

## 第5章 项目初始化（目录结构 & 开发范式）
- 技术选型：DDD 分层（domain/application/infrastructure/interfaces），Python 异步（asyncio），FastAPI。
- 工具：FastAPI、Pydantic、依赖注入（可选）、路由模块化。
- 交付物：
  - 目录结构初始化（api、domain、application、infrastructure、tools、agents、configs）。
  - 基本 API 文档（OpenAPI），COT/ReACT 初步示例。
- 操作要点：定义统一的请求/响应模型、错误处理与日志中间件，保证后续模块即插即用。

## 第6章 通用模块开发（数据源、统一响应、日志、跨域）
- 技术选型：
  - 配置：pydantic-settings + .env
  - 日志：结构化日志（JSON 或人类可读），请求链路标识
  - 数据库：SQLAlchemy + asyncpg（或 psycopg2），Alembic 迁移
  - 缓存：Redis（连接池 + 健康检查）
  - 对象存储：腾讯云 COS SDK
- 工具：Docker（本地服务）、Alembic、pytest。
- 交付物：
  - 统一响应/异常中间件与日志输出格式
  - Redis/Postgres/COS 连接与健康检查 API
  - Alembic 初始迁移与一张示例业务表
  - 基础集成测试用例（pytest）
- 操作要点：先本地 docker 起 Postgres/Redis，完成健康检查端点；以 Alembic 同步表结构；写 2-3 个 API 流水线测试用例。

## 第7章 MCP 协议初识
- 技术选型：MCP Host/Client/Server。优先使用官方 MCP SDK（Python/Node 任一），在项目中抽象 MCP 客户端管理器与工具统一接口。
- 工具：MCP SDK、Bash/Code Interpreter MCP 服务、三方 MCP 服务站点。
- 交付物：
  - MCP 客户端管理器（根据配置发现/连接 MCP Server，获取工具信息）
  - MCP 工具适配层（统一工具调用返回格式，与内置工具对齐）
  - Claude/自定义客户端联通演示（可选）
- 操作要点：从配置中心动态增删 MCP Server；在执行 Agent 中通过事件触发 MCP 工具调用，返回统一结果用于上下文。

## 第8章 LLM 模块开发（动态配置与后台运行）
- 技术选型：
  - LLM Provider 抽象（可视化配置 + 运行时切换）
  - Redis Streams 做事件与队列，后台 Task Runner 处理长任务
- 工具：FastAPI、Redis、OpenAI SDK、DeepSeek、Pydantic、httpx。
- 交付物：
  - LLM Provider 模块（多模型路由、参数模板、流式输出）
  - 状态检查 API（Redis/Postgres/LLM Provider）
  - 任务域模型与队列消费者（后台运行）
- 操作要点：设计 Provider 接口（send_messages、stream_events、structured_output），将任务事件推入 Redis Streams，后台读写与状态持久化。

## 第9章 Agent 模块开发（事件与后台运行）
- 技术选型：Plan Agent + ReAct Executor；JSON 修复解析器；工具装饰器与事件机制；消息列表状态回滚。
- 工具：Pydantic（结构化输出）、正则与 JSON 修复、统一工具装饰器。
- 交付物：
  - Planner Agent：规划、更新计划、生成结构化任务
  - Executor Agent：按 ReAct 执行工具链，汇总结果
  - 应用与任务的基础 CRUD API + 基本对话 API
- 操作要点：为 Agent 设计 Prompt 模板与消息顺序策略；实现错误/中断后状态回滚与重试；工具事件统一上报。

## 第10章 工具模块开发（外部环境能力）
- 技术选型：工具统一结果封装，内置搜索工具（bing、Jina.ai），MCP 工具接入。
- 工具：httpx、BeautifulSoup4、正则、MCP 客户端管理器。
- 交付物：
  - 统一工具接口与返回结构（status/data/cost/trace）
  - bing/Jina 搜索工具实现与 API 暴露
  - MCP 工具列表与调用 API（前端可视化）
- 操作要点：实现分页检索、抽取标题+摘要+链接；对 MCP 工具进行发现、描述与调用；所有工具遵循统一接口便于 Agent 池化使用。

## 第11章 Playwright 与 BrowserUse（浏览器自动化）
- 技术选型：优先 Playwright（稳定、生态好）；需理解 CDP 协议以便高级操控；为无多模态模型设计启发式元素点击方案。
- 工具：Playwright（Python）、BrowserUse（可选）、Chrome。
- 交付物：
  - 浏览器工具：初始化/清理、导航、等待加载、执行 JS、滚动、截图、点击、输入、选择
  - 浏览器会话管理（重启、持久化）与参数描述
- 操作要点：为工具参数写清楚 schema 与约束；通过 JS 抽取可交互元素并在无视觉情况下选择最相关目标；对关键操作写断言或截图用于可观测。

## 第12章 沙箱模块开发（隔离运行保障安全）
- 技术选型：Docker 沙箱；Shell 工具箱与 File 工具箱；Chrome 预装；异步命令执行与结果轮询。
- 工具：Docker、FastAPI、asyncio、Shell 执行模块、文件 API。
- 交付物：
  - 沙箱 API：创建/销毁、Shell 运行/查询/会话、文件读写
  - 进程管理与日志采集（基础）
- 操作要点：定义会话与命令的生命周期；对输出进行缓冲与分页；提供写入/读取文件的最小权限控制。

## 第13章 沙箱 API 与部署（独立服务并集成）
- 技术选型：Supervisor 管理额外进程（Chrome、Xvfb、x11vnc、websockify、socat），区分 dev/prod Dockerfile，健康检查与保活。
- 工具：Docker、Supervisor、Chrome、Xvfb、x11vnc、websockify、socat。
- 交付物：
  - 完整 Dockerfile（开发/生产）、镜像与容器构建脚本
  - 进程状态监测 API 与其他管理接口
  - 保活中间件与资源配额策略
- 操作要点：
  - 为 CDP 通信引入 socat 转发；VNC 与 websockify 提供远程可视管理
  - 健康检查端点用于外部 Agent 发现与连接

## 第14章 A2A 协议集成（分布式 Agents 网络）
- 技术选型：A2A SDK，Postman/ADK/httpx；将远程 Agent 作为可发现与可调用的服务。
- 工具：A2A SDK、Postman、httpx。
- 交付物：
  - A2A 快速接入示例（连接远程 Agent、调用其 API）
  - Manus 项目中的 A2A 适配层（配置驱动）
- 操作要点：实现远程 Agent 的发现、鉴权与调用；用统一工具接口把 A2A Agent 纳入执行链。

## 第15章 A2A 模块开发（扩展 Planner/Executor 的多Agent 调用）
- 技术选型：A2A 客户端管理器（多服务管理）、A2A 工具包封装（与内置/MCP 工具对齐）。
- 工具：A2A SDK、FastAPI。
- 交付物：
  - A2A 客户端管理器与配置 CRUD API
  - 一键调用远程 Agent 的工具类与可视化接口
- 操作要点：把远程 Agent 抽象为工具，归一化到 Executor 的工具池；支持启用/禁用与状态展示。

## 第16章 上下文工程（优化响应与成本）
- 技术选型：Prompt 工程、记忆压缩、上下文腐化对策；长工具内容裁剪；文件系统替代消息列表。
- 工具：片段检索与摘要、向量化（可选）、轻量记忆存储（Postgres/文件）。
- 交付物：
  - Prompt 模板与上下文策略文档
  - 记忆压缩与上下文拼接中间件
- 操作要点：对工具长输出进行摘要与要点提取；对 Planner/Executor 的提示词按阶段化组织，避免上下文漂移；建立对话历史的文件化/结构化存储方案。

---

## 快速实践命令示例
以下命令用于初始化与本地依赖安装（示例）：

```bash
# 使用 uv 初始化（如未安装：pip install uv）
uv init mcp-manus
cd mcp-manus

# 安装核心依赖（示例，根据实际补充）
uv add fastapi uvicorn[standard] pydantic pydantic-settings httpx sqlalchemy asyncpg redis alembic pytest
uv add playwright
# LLM 提供商 SDK（示例）
uv add openai

# Playwright 浏览器安装
python -m playwright install chromium

# 生成 Alembic 基线
alembic init migrations
alembic revision -m "init schema" --autogenerate
alembic upgrade head

# 启动 FastAPI（示例）
uvicorn app.main:app --reload
```

---

## 验收与度量建议
- API 层：OpenAPI 文档完整、健康检查可用、错误统一格式
- LLM 层：流式输出稳定、结构化 JSON 故障可修复、可切换 Provider
- Agent 层：Planner/Executor 可独立压测、状态回滚可验证
- 工具层：内置工具 & MCP & A2A 均走统一接口，返回一致
- 浏览器层：关键操作可视化与日志留存、无多模态点击策略可用
- 沙箱层：生命周期清晰、进程受管控、资源配额与保活生效
- 部署层：镜像构建与运行稳定、监控与日志可观测

---

## 后续扩展建议
- 引入前端可视化（工具列表、Agent 状态、沙箱会话）
- 增加对多模态输入（文件/图片/视频）的统一处理管线
- 加入安全策略（限流、鉴权、审计日志、隔离策略）
