# Agent 0 - Before Agent

> [!NOTE]
> 预计耗时：60 天

## 学习目的

在正式开始 Agent 方向学习之前，你需要先弄明白一件事 —— 与 Research 方向不同，Agent（以及广义上的 AI 应用工程）侧重的是实际工程落地。

相比于让模型单打独斗，更多时候它需要和传统的前后端、数据库、缓存、客户端以及各种工具环境打交道。因此，想把 Agent 写好，前提是你得先有基本的工程思维和架构直觉。

举个最简单的例子：一个完全没接触过工程开发的同学，大概率会写出一个文件塞上千行代码、所有逻辑全部堆在一起、甚至数据直接放内存里重启就全没了的东西。这种代码在工程上是没法看的，这样的作业也没法通过考核。

因此就有了 Agent 0。整轮作业围绕同一个 Python 视频网站后端项目展开，拆成两份递进的作业：

- 作业 1：先把核心接口跑起来 —— 建立三层架构直觉，把 HTTP、数据库建模、双 Token、分页搜索和基础文件上传做通。
- 作业 2：在作业 1 的代码上继续迭代 —— 补上热门排行榜、AI 对话 SSE 与会话历史、异步任务与健康探针、`X-Request-Id` 中间件、异步阻塞与超时重试实验，引入 Redis 与 Docker，规范配置管理 / PR 流程 / 基础测试，把一个「能跑的 Demo」升级成「像样的后端项目」。

当然，Agent 不只是后端，也可以偏向前端和交互层（GUI Agent、对话式界面等）。如果你对前端更感兴趣，可以先去写 [前端开发](https://github.com/west2-online/learn-frontend) 的考核。

如果这项任务依然让你感到非常吃力，不希望你在这里死磕太久。你可以尝试转向 Research 方向进行学习，或者先去完成后端组 / 客户端组等方向的入门考核。

> 如果你已经完成过前端 / 后端组 / 客户端组的相关考核，或者手里已经有一个符合基本工程规范的项目，请联系当年的负责人面议，我们会据此判断你是否需要完成本轮作业。
>
> 如果你以前写过 Go / Java 等后端（熟悉三层架构、数据库、Redis 和 Docker，但没亲手写过 FastAPI），不用再重做一遍视频网站的 12 个核心接口。可以跳过作业 1、跳过业务接口，只手敲作业 2 里的「AI 应用开发必补三项」以及一个带 Pydantic 校验和 `Depends` 依赖注入的接口即可。
>
> 例如把 Go 的 goroutine 抢占式并发和 Python `asyncio` 单线程事件循环的差别摸透。

## 学习内容

- HTTP 协议与 Web 基本工作原理
- 现代 Python HTTP 框架（FastAPI，Flask 仅作了解）开发流程
- 关系型数据库表设计、CRUD 与基础 SQL 优化
- RESTful API 接口规范与接口文档撰写
- 三层架构、配置管理、Git 分支与 PR 协作习惯
- SSE 流式响应、WebSocket 实时通信（选学 / Bonus）、Redis 缓存与 Docker 容器化部署
- `asyncio` 事件循环与 FastAPI `def` / `async def` 阻塞边界、外部请求超时重试
- 基础自动化测试（`pytest`）与项目文档复盘

## 学习要求

1. 请勿抄袭。
2. 适当借助 AI 查文档、排查报错、理清思路是完全可以的；但如果整份项目明显是 AI 一键糊出来、答辩时核心逻辑和分层一问三不知，将会直接判定为不通过。
3. 使用 `uv` 管理 Python 依赖和虚拟环境（提交 `pyproject.toml` 与 `uv.lock`）。
4. 仓库里必须备好 `.gitignore`（作业 2 还需 `.dockerignore`），忽略 `.env`、本地数据库文件、上传的视频 / 头像文件、虚拟环境和缓存目录。
5. 返回尽量使用规范的 HTTP 状态码（如 `200` / `201` / `400` / `401` / `403` / `404` / `500`），并遵循接口文档约定的 JSON 结构。
6. 按照 [作业提交说明](../../commit/work-commit.md) 提交：本阶段只需在自己的 GitHub 仓库维护完整代码，向 `collection-ai` 提交仓库链接即可。

## 推荐教程与参考资料

### 框架与工程工具

1. Flask 文档：<https://dormousehole.readthedocs.io/en/latest/>
2. Flask 视频教程：<https://www.bilibili.com/video/BV1v7411M7us>（主要讲接口开发，适合前后端分离场景）
3. FastAPI 文档：<https://fastapi.tiangolo.com/zh/>（文档体系完善，建议优先阅读官方文档）
4. `uv` 文档：<https://docs.astral.sh/uv/>
5. 接口测试工具：[Apifox](https://www.apifox.cn/) / [Apipost](https://www.apipost.cn/) / [Postman](https://www.postman.com/)
6. `pytest` 文档：<https://docs.pytest.org/>
7. `httpx` 文档：<https://www.python-httpx.org/>

### 接口规范、数据库与进阶组件

1. REST 风格 API：<https://juejin.cn/post/7025222833798119454>（优先用规范的 HTTP 状态码，返回体可包含 `code`、`msg`、`data` 等业务字段）
2. RESTful API 前置知识：<https://cloud.tencent.com/developer/article/1448167>、<https://blog.csdn.net/D_R_L_T/article/details/82562902>
3. SQLAlchemy 文档：<https://docs.sqlalchemy.org/>
4. Redis 官网：<https://redis.io/>
5. Docker 入门文档：<https://docs.docker.com/get-started/>
6. MinIO 官网：<https://min.io/>
7. 视频网站接口文档：<https://doc.west2.online/>
8. 多种传参方式（Query / Path / Body / Form）与 WebSocket 用法，请直接查阅对应框架官方文档。
9. GitHub 是很好的学习平台，多看看别人规范的项目结构，能很快发现自己的问题。

## 作业

本轮作业统一使用 FastAPI 完成（Flask 文档仅作对照了解，不建议一上来用 Django）。现在前后端分离是主流，后端主要通过接口和前端通信；FastAPI 类型提示友好、原生支持异步和 SSE、自带 Swagger / OpenAPI 文档，后面写 AI 工具链和 Agent 服务也最常见。

视频网站业务接口参照以下接口文档；作业 2 新增的 AI、任务与运维接口按本篇约定实现：

<https://doc.west2.online/>

### 作业 1 - 把 AcFun 跑起来（基础单体版）

[Schariac125](https://github.com/Schariac125) 喜欢看番剧，她的家长认为这是 Japan 文化入侵的表征，于是把她手机里的 AcFun 卸载了。

为了让 Schariac125 可以快乐看片，请你写一个基于「三层架构」的 Python 视频网站后端（使用 FastAPI），让 Schariac125 能够享受到番剧的快乐！

你不必完成接口文档里的全部功能，以下是作业 1 的最低要求（共 12 个核心接口，不重复练同类 CRUD）：

| 模块名 | 最低需要完成的接口 | 数量 |
| --- | --- | --- |
| 用户 | 注册、登录、用户信息 | 3 |
| 视频 | 投稿、发布列表、搜索视频 | 3 |
| 互动 | 点赞操作、评论、评论列表、删除评论 | 4 |
| 社交 | 关注操作、关注列表 | 2 |

#### 提醒你需要完成的内容

- 分页管理：参数带有 `page_num` 和 `page_size` 时，需要正确识别并进行分页
- 视频搜索：考察基本的 SQL 组合条件，搜索条件需要全部满足
- 删除评论：不可删除其他人的评论
- 双 Token：需要支持 Access Token + Refresh Token 刷新机制
- 密码安全：禁止明文存密码，请做好哈希加盐（如 `pwdlib` / `passlib` / `bcrypt`）
- 数据持久化：使用关系型数据库（SQLite / MySQL / PostgreSQL 均可），禁止纯内存存储
- 接口测试：写完记得用 Apifox 把接口实际测通（也可以使用 Apipost / Postman）
- 基础交付物：提供项目目录树、SQL 建表语句、`README.md` 与 API 接口文档

#### Bonus - 作业 1

- 其余业务接口：点赞列表、粉丝列表、好友列表、上传头像、视频流、获取 / 绑定 MFA
- 互动增强：评论支持对评论回复（`comment_id` 字段），点赞支持对评论点赞

### 作业 2 - 让 AcFun 真的能用（工程进阶版）

作业 1 刚搭完没多久，Schariac125 就把网站地址偷偷发给了班里的一群番剧同好。

结果人一多，问题全冒出来了：热门视频每次都现查数据库卡得要命，大家还想要一个能流式回复、能翻看历史记录的 AI 番剧助手；遇到耗时慢的任务也没法让页面干等；而且项目只能靠你在自己电脑上手动敲命令跑起来，服务挂没挂也不知道。

为了保住这份快乐追番体验，请你**在作业 1 的同一个仓库和代码基础上继续迭代**（不要推倒新建一个仓库糊弄过去，真实项目都是这么演进的），完成以下升级。

#### 接口与业务补全

在作业 1 的 12 个接口基础上，作业 2 需要完成以下任务：

| 模块名 | 本次新增 / 升级内容 |
| --- | --- |
| 视频 | 新增热门排行榜（必须引入 Redis 缓存） |
| AI | 新增 AI 对话 SSE 流式接口（见下方三项要求）；新增会话列表与历史消息查询（`GET /api/chat/sessions`、`GET /api/chat/sessions/{id}/messages`）。以上接口均需登录鉴权并绑定当前用户，仅允许本人读写自己的会话 |
| 任务 | 新增异步任务提交与状态查询（`POST /api/jobs` 返回 `202` 与 `job_id`，`GET /api/jobs/{id}` 返回 `pending` / `running` / `done` / `failed`） |
| 运维 | 新增存活与就绪探针（`GET /health`、`GET /health/ready`，后者真实探测 DB 与 Redis，异常返回 `503`） |

#### AI 应用开发必补三项

这三项后面写 LLM 接口、Agent 服务和 RAG 都会天天用到，全部必做：

1. FastAPI 异步边界：写一个小实验对比 `async def` 里误放同步阻塞调用（比如 `time.sleep` 或同步请求）和普通 `def` 放线程池，同时发 5 个请求看总耗时。顺便弄明白为什么调 LLM API（I/O 密集）适合 `async def`，而本地 CPU 计算或同步库不能直接塞进 `async def` 堵住事件循环。
2. AI 对话 SSE 流式接口：用 `StreamingResponse` 加异步生成器实现一个 AI 对话 SSE 接口（模拟逐字吐出或接 OpenAI 兼容模型流式返回），用 `curl` 连上后中途 `Ctrl + C` 断开，观察服务端能不能通过 `request.is_disconnected()` 或 `asyncio.CancelledError` 及时感知断连并取消下游任务。
3. 超时与重试：用 `httpx.AsyncClient` 模拟调用一个会超时或返回 429 的外部接口，加上显式超时和指数退避重试，记录失败后的降级返回值。

计算机基础八股参考：[小林coding](https://xiaolincoding.com/)。

#### 架构、缓存与工程规范升级

- 目录结构优化：回头审视作业 1 的分层是否还干净（路由层里有没有混入 SQL、业务逻辑有没有全堆在控制器里），用 `tree` 命令更新目录树（列到目录和关键文件即可）。
- 配置与建表脚本规范：把配置抽到环境变量或 `config.yaml`（配合 `.env.example` 示例文件），禁止把密钥和数据库密码写死在代码里；把数据库建表语句统一放到 `sql/` 目录（或规范的迁移脚本如 Alembic）里。
- Redis 缓存落地：热门排行榜至少要做到合理的 Redis 读写与过期更新策略，答辩时能讲明白缓存失效或 Redis 异常时会发生什么（若做了 Bonus 的 WebSocket 聊天，一并理清在线状态缓存和数据库持久化边界）。
- Docker 容器化部署：编写 `Dockerfile`、`docker-compose.yml` 与 `.dockerignore`，做到一条命令把 API 服务、数据库和 Redis 一起拉起来（不要求把镜像推送到 Docker Hub）。
- 源代码管理规范：保护 `main` 分支，禁止直接往 `main` 硬推；作业 2 的所有改动尽量通过分支 + Pull Request 完成（哪怕只有你一个人维护，也要把 PR 标题和提交粒度写清楚），答辩时会抽查 PR 记录和仓库整洁度。
- 基础自动化测试：用 `pytest` 为核心链路补一套测试（至少覆盖注册登录与双 Token、投稿鉴权、点赞/取消点赞、越权删评论、越权查对话历史等关键场景）。
- 请求追踪中间件：沿用或生成 `X-Request-Id` 响应头，并在异常日志里带上它，方便排查跨层报错。

#### 复盘报告

除了代码之外，你需要写一份答辩复盘报告（Markdown 放在仓库里，或用飞书文档链接都可以），不需要凑字数、不用写套话。答辩重点看四件事（先写清接口和边界再动代码、附核心链路测试结果、讲清分层和缓存失效取舍、当场能做 10 分钟小改动），报告里至少包含：

1. 问题重述：用最简短的话说明这份作业你要解决什么问题。
2. 完成情况：用复选框列清楚全部完成项；只做了一半的不要打勾，如实写当前进度。
3. 项目亮点（如有）：你觉得自己做得比较巧妙的设计或踩坑记录。
4. 进阶完成项（如有）：完成了哪些 Bonus 内容。
5. 吐槽（如有）：觉得这份文档哪里写得不清楚或安排不合理，直接说，别客气。

#### Bonus - 作业 2

- 基于 WebSocket 的实时聊天（Redis + 数据库持久化）
- 对话反馈接口（如 `POST /api/chat/feedback`，收集点赞/点踩与 Bad Case 供后续评测）
- 自己设计并实现视频的分片上传与存储（或接入 MinIO 等对象存储）
- 引入消息队列（如 RabbitMQ / Kafka）或异步任务队列（如 Celery / ARQ）处理点赞、评论计数等异步落库
- 对缓存一致性、缓存穿透 / 击穿 / 雪崩做针对性处理，并在文档中写清楚方案
- 尝试拆分服务（如独立出某个业务服务或引入 gRPC），并在报告中对比单体与微服务在本项目里的利弊
- 引入结构化日志或基础可观测性组件（如 Prometheus / OpenTelemetry）
- 对核心接口（如排行榜、视频搜索、AI 对话 SSE）做一次优化前后的压测对比，附数据与说明
