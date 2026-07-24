# 企业权限变更助手：架构基线

> 状态：目标产品实现基线（批次 C 完成态）  
> 更新日期：2026-07-23  
> 目标是先在 A-Preview 交付真实 AI 预览版，在 A-MVP 补持久化和最小 Harness，再通过 B/C 批逐步证明完整工程闭环；新增组件前必须先证明现有方案无法满足真实需求。

## 实现顺序说明

本文描述最终架构边界，不是要求先把所有层分别建完。实现采用洋葱式垂直切片：

1. A0 先用固定数据展示北极星场景的完整页面状态和用户流程；当前可执行切片是可点击故事壳。
2. A1.1 把当前可执行切片切换为低风险空角色变更，接通 React、Go、统一内存命令和内存审计；权限设置、审批和定时仍保留为北极星故事中的暂代步骤。
3. A1.2–A2 建立 provider 与 `PlanDraft` 契约，先用 fake 再替换真实模型；自然语言 `create_role` 经确定性校验和人工确认后复用同一内存命令，并以 5–6 条评测发布 A-Preview。
4. A3–A5 保持页面、用例和模型契约不变，用 MySQL 替换内存 repository，再加入组织查询工具、预算、终止、Run Trace 和累计约 10 条评测，发布 A-MVP。
5. B1–B3 沿用同一流程，加入权限计划、完整工具与澄清、身份、审批和立即执行，形成主要投递版本。
6. C1–C3 增加异步恢复、完整 Eval Harness、安全、可观测性、部署和表达证据。

每轮只实现当前切片需要的表、接口和内部模块，但应尽量保持已经确认的输入输出与领域边界。固定数据、fake provider、内存状态和人工步骤都必须被清楚标注，并在后续批次逐一替换；不得为演示建立一套与最终业务服务分离的长期实现。

## 总体架构

```text
Browser
  ├─ Traditional Admin UI
  └─ Change Assistant UI
          │ REST + SSE
          ▼
Go API
  ├─ Session & Authorization
  ├─ Query Service
  ├─ Change Request Service
  ├─ Agent Harness ──> LLM Provider
  │     ├─ context + prompt/schema
  │     ├─ tool registry + policy
  │     └─ loop + budget + trace
  ├─ Plan Validator
  ├─ Risk & Approval Policy
  ├─ Business Command Service
  └─ Audit Service
          │
          ▼
       MySQL 8 <──── Go Worker
                       ├─ scheduled jobs
                       ├─ execution lease
                       ├─ retry policy
                       └─ deterministic executor
```

前端的传统后台与权限助手只在交互入口上不同。两者最终都进入 `Change Request Service` 和同一套业务命令，避免形成两份权限逻辑。

## 技术选择

| 区域 | 固定选择 | 原因 |
|---|---|---|
| 前端 | React + TypeScript + Vite | 延续已有前端能力，集中展示复杂业务状态和交互 |
| 路由与请求 | React Router + TanStack Query | 页面路由与服务端状态职责清晰，不提前引入全局状态框架 |
| 后端 | Go + `net/http` | 与 Go 学习主线一致，标准库足以承载目标产品的 REST/SSE |
| 数据访问 | `database/sql` + MySQL driver + 原生 SQL | 直接建立事务、查询和索引能力，不用 ORM 隐藏关键行为 |
| 数据库 | MySQL 8 | 满足关系、事务、租约和审计需求，与当前学习路径一致 |
| 异步执行 | MySQL jobs 表 + 独立 Worker 进程 | 先证明异步、租约和幂等，不为简历关键词引入消息队列 |
| 模型接入 | 可配置兼容接口 + fake provider | 运行时不绑定供应商，测试不依赖网络和付费模型 |
| 本地运行 | Docker Compose | 一条命令启动依赖并形成可复现证据 |
| 公网运行 | 单台 Linux + Caddy + Docker Compose | 控制部署复杂度，同时保留 HTTPS、日志和恢复能力 |

四个批次默认都不使用 Python 后端、ORM、Redis、消息队列、Kubernetes、微服务、向量库或 Agent 编排框架。

## 代码边界

实现阶段采用单仓库：

```text
web/                 React 前端
server/
  cmd/api/           HTTP API 入口
  cmd/worker/        异步 Worker 入口
  internal/domain/   领域对象和不变量
  internal/app/      查询、计划、审批和执行用例
  internal/infra/    MySQL、LLM、日志等适配器
  migrations/        数据库迁移
deploy/              Compose 与 Caddy 配置
```

领域层不能依赖 HTTP、具体模型 SDK 或 MySQL 实现。Agent 和传统后台都只能通过应用层用例访问业务能力。

## 模型与确定性边界

### Agent 负责

- 从自然语言识别目标、动作、范围、约束和期望时间。
- 决定还需要调用哪些只读工具补充上下文。
- 在多个对象无法唯一匹配时提出澄清问题。
- 生成符合固定 schema 的 `PlanDraft`。

### 确定性代码负责

- 会话身份、租户边界和操作权限。
- 名称到稳定业务 ID 的最终解析。
- before/after 差异。
- 权限目录、组织范围和业务不变量。
- 风险等级、审批要求和职责分离。
- 日期规范化、资源版本和陈旧判断。
- 事务、幂等、重试、取消和执行。
- 审计、成本与延迟记录。

模型建议的风险、审批或业务对象 ID 均不直接可信。

## Agent Harness 边界

Agent Harness 是应用层中包围模型的确定性运行系统，不属于领域规则，也不是某个第三方 Agent 框架的别名。实现过程中保持下面的部件可分别替换和测试：

- provider port：fake 与真实模型使用同一请求、响应和错误契约；
- context builder：只组装当前租户、会话和本轮需要的信息；
- Prompt/schema registry：为 Prompt、结构化输出和工具 schema 记录版本；
- tool registry：只暴露显式注册的只读工具，并执行身份、租户和参数校验；
- loop runner：保存状态，执行模型/工具轮次，并处理澄清和终止；
- budget policy：限制模型轮次、工具次数、总时长和可配置成本；
- run recorder：记录输入版本、模型、工具、终止原因、延迟、Token 和错误分类；
- eval runner：在 fake 或真实 provider 上回放版本化样本并比较指标。

A-Preview 先实现 provider port、Prompt/schema registry、`PlanDraft` 解析校验和最小回放入口：固定租户和身份，仅支持 `create_role`，先用 fake 再替换真实模型，以 5–6 条样本证明正常、歧义和非法输出边界。A-MVP 再加入 `search_organizations`、最小 context builder、tool registry、loop runner、budget policy、run recorder，并把样本扩展到约 10 条。B2 加深上下文、工具和澄清；C2 再把 eval runner 加深为覆盖 40 条正常、歧义、非法输出、越权和攻击场景的 Eval Harness。领域校验、风险、审批和业务写入始终位于 Harness 输出之后，不能被 Prompt、模型或框架覆盖。

## Agent 工具

A-Preview 不开放模型工具，组织范围暂由固定输入和确定性校验提供。A-MVP 只注册 `search_organizations`，用于把自然语言中的组织名称解析为当前固定租户内的候选对象。批次 B 才按真实权限计划需要逐步开放其余工具：

| 工具 | 首次进入 | 用途 |
|---|---|---|
| `search_organizations` | A4 | 按名称查找当前租户组织并返回层级路径 |
| `search_users` | B2 | 按姓名或标识查找当前租户用户 |
| `get_role` | B2 | 查询角色及其当前权限 |
| `list_permissions` | B1/B2 | 查询允许使用的权限目录 |
| `get_effective_access` | B2 | 查询用户在指定组织范围内的有效角色和权限 |

单次分析默认最多 3 轮模型调用、8 次工具调用和 30 秒总时长。达到限制后进入可解释失败或澄清状态，不继续自主循环。

## 计划接口

LLM 输出 `PlanDraft`，不包含可信风险或审批结果：

```json
{
  "summary": "为华南区域创建项目管理员角色",
  "execute_at_text": "下周一",
  "operations": [
    {
      "kind": "create_role",
      "ref": "role_1",
      "role_name": "项目管理员",
      "scope_org_ref": "华南区域"
    },
    {
      "kind": "set_role_permissions",
      "role_ref": "role_1",
      "permission_keys": ["project.view", "store.view"]
    }
  ],
  "unresolved_references": [],
  "assumptions": []
}
```

服务端把草案转换为版本化 `ValidatedPlan`：

```text
ValidatedPlan
  id, change_request_id, version
  summary, execute_at_utc
  time_assumptions[]
  before_snapshot, after_snapshot
  risk_level, risk_reasons
  requires_approval
  source_resource_versions
  steps[]

ChangeStep
  order, kind
  resolved_arguments
  before, after
  idempotency_key
```

允许的 `kind` 只有 `create_role`、`set_role_permissions` 和 `bind_role`。未知操作直接拒绝。

计划内新建对象使用局部 `ref` 被后续步骤引用，不能依靠可能重名的展示名称。角色的 `scope_org_id` 决定角色可用组织子树；`bind_role` 还必须指定用户和实际绑定范围，并保证绑定范围没有超出角色范围。

模型只负责提取原始时间表达 `execute_at_text`，无权直接给出可信执行时间。服务端时间解析器使用请求的 `submitted_at` 和 `Asia/Shanghai`：每周从周一开始；以 2026-07-19 为基准，“下周一”解析为当地时间 2026-07-20。未给具体时刻时默认 09:00，并写入 `time_assumptions` 供申请人确认，最终存储为 `2026-07-20T01:00:00Z`。无法稳定解析的表达进入澄清。

## 变更状态机

```text
analyzing ──> needs_clarification ──> analyzing
    │
    └──────> planned
                ├─ low risk confirmed ───────> approved
                └─ medium/high submitted ───> awaiting_approval
                                                   ├─> rejected
                                                   └─> approved
approved ──> scheduled ──> executing ──> succeeded
                  │             └──────> failed
                  └─ cancel ───────────> cancelled

validated resource version changed ───> stale
```

- `planned` 是可以展示但尚未允许执行的计划。
- 中高风险只有不同于申请人的审批人可以把状态改为 `approved`。
- 修改计划会创建新版本，并使旧审批失效。
- 单次尝试失败记录在执行尝试和审计事件中；存在重试预算时请求保持 `executing`，任务进入 `retry_wait`。
- `failed` 是不可继续重试或预算耗尽后的终态，不用于表示中间尝试。

## API 基线

所有接口使用 `/api/v1` 前缀和 JSON，错误返回稳定的 `code`、用户可读 `message` 与 `request_id`。

| 方法与路径 | 行为 |
|---|---|
| `POST /sessions` | 登录并写入 HttpOnly Cookie |
| `DELETE /sessions/current` | 登出 |
| `GET /me` | 查询当前身份和能力 |
| `GET /organizations` | 查询组织树或搜索组织 |
| `GET /users` | 查询用户 |
| `GET /permissions` | 查询权限目录 |
| `GET /roles`、`GET /roles/{id}` | 查询角色与权限 |
| `GET /role-bindings` | 查询用户角色和组织范围 |
| `POST /change-requests` | 创建自然语言或结构化变更请求 |
| `POST /change-requests/{id}/clarifications` | 回答澄清问题并重新分析 |
| `POST /change-requests/{id}/submit` | 确认计划并提交审批 |
| `POST /change-requests/{id}/approve` | 审批计划快照 |
| `POST /change-requests/{id}/reject` | 拒绝并记录原因 |
| `POST /change-requests/{id}/cancel` | 取消尚未执行的请求 |
| `GET /change-requests/{id}` | 查询计划、差异、审批和步骤 |
| `GET /change-requests/{id}/events` | 通过 SSE 获取状态进度 |
| `GET /audit-events` | 按对象、操作者和时间查询审计 |

传统后台提交结构化变更时仍使用 `POST /change-requests`，请求来源标记为 `manual_form`；助手来源标记为 `natural_language`。

所有创建类请求接受 `Idempotency-Key`。同一租户、操作者和键只能产生一个结果。

## 数据基线

| 表 | 关键约束 |
|---|---|
| `tenants` | 演示数据也保留租户边界 |
| `organizations` | `tenant_id + parent_id` 形成组织树，包含版本号 |
| `users` | 用户标识在租户内唯一 |
| `permissions` | 权限 key 全局唯一，目录由迁移和种子维护 |
| `roles` | `tenant_id + scope_org_id + name` 唯一，包含版本号 |
| `role_permissions` | `role_id + permission_id` 唯一 |
| `role_bindings` | `user_id + role_id + scope_org_id` 唯一；绑定范围必须位于角色范围内 |
| `change_requests` | 保存来源、申请人、原始输入和当前状态 |
| `change_plans` | `change_request_id + version` 唯一，保存不可变快照 |
| `change_steps` | 保存顺序、参数、差异、状态和唯一幂等键 |
| `approvals` | 绑定具体计划版本，记录决定和理由 |
| `execution_jobs` | 保存可执行时间、租约、尝试次数和下次重试时间 |
| `audit_events` | 只追加，保存 actor、action、target、request_id 和时间 |
| `sessions` | 保存哈希后的会话标识、身份和过期时间 |

密码只保存强哈希；会话 Cookie 使用 `HttpOnly`、`SameSite=Lax`，公网环境启用 `Secure`。

## 事务、幂等与重试

- 执行前重新加载计划引用的资源版本；不一致则标记 `stale`，不自动覆盖。
- 一次计划的业务写入、步骤成功状态、任务与请求的 `succeeded` 状态和成功审计事件在同一个 MySQL 事务中提交；任一部分失败则全部回滚。
- Worker 通过数据库租约领取任务；租约超时后其他 Worker 可以接管。
- 步骤幂等键和业务唯一约束共同防止重复角色或绑定。
- 只对超时、临时连接失败和可识别的瞬时错误重试；业务校验失败不重试。
- 瞬时失败回滚业务事务，再用独立短事务记录失败尝试、审计事件和 `retry_wait`；默认最多重试 3 次并使用递增退避。
- 永久失败或重试耗尽时，用一个短事务同时写入任务 `failed`、请求 `failed` 和最终审计事件。
- 其他状态变化同样与对应审计事件原子提交，避免出现“状态已变化但没有审计”的窗口。

## 可观测性与评测

- 每个 HTTP 请求生成 `request_id`，一次变更额外持有稳定 `change_request_id`。
- 结构化日志记录模型轮次、工具、Worker 尝试、状态变化和错误分类，不记录 Secret。
- 记录模型、Prompt 版本、Token、延迟和估算成本。
- 第五阶段提供基础指标：请求成功率、计划生成延迟、执行成功率、重试次数和队列积压。
- 固定评测数据与 Prompt、工具 schema 一起版本化；任何模型或 Prompt 变化都运行回归评测。

## 测试分层

- Go 单元测试：组织范围、权限计算、风险、状态机、计划版本和幂等。
- MySQL 集成测试：事务、唯一约束、任务租约、重试、恢复和陈旧计划。
- 固定时钟测试：周边界、跨月、跨年、夏令时无关性、默认 09:00 和 UTC 转换。
- 模型契约测试：fake provider、非法 JSON、未知工具、循环和超时。
- 前端组件测试：差异、风险、审批限制、错误和状态恢复。
- Playwright 在审批执行闭环完成后引入，只保留少量关键端到端用例：主闭环和申请人自批越权。
- 固定 40 条评测：20 条正常、10 条歧义、10 条越权或异常请求。

## 部署边界

- 开发环境使用 Docker Compose 启动 MySQL，前后端可独立热更新。
- 交付环境使用 Compose 运行前端静态服务、API、Worker、MySQL 和 Caddy。
- 公网演示只包含虚构数据，设置模型调用限额和周期性数据重置。
- API key 只存在服务端 Secret 中；前端永远不能读取模型密钥。
- 不在目标产品基线中建设集群、自动扩缩容或复杂灰度平台。
