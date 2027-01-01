# Web API：Agent 配置

> LLM Provider (text/image/embedding) CRUD。同类型只能一个 Active，激活时自动停用同类型其他 Provider。

## 1. Providers

LLM Provider (text/image/embedding) CRUD。同类型只能一个 Active，激活时自动停用同类型其他 Provider。

### GET /providers
列出所有 Provider。

**data** `ProviderResp[]`:

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | UUID |
| `name` | string | 名称 |
| `type` | ModelType | 类型 |
| `endpoint` | string | API 地址 |
| `token` | string | API token |
| `model` | string | 模型名 |
| `temperature` | float32 | 温度（默认 0.7） |
| `is_active` | bool | 是否激活 |
| `created_at` | time | 创建时间 |

### GET /providers/:id
获取单个 Provider。`data` `ProviderResp`。

### POST /providers
新增 Provider。若 `is_active=true` 自动停用同类型其他 Provider。

**Body** `AddProviderReq`: `name`、`type`、`endpoint`、`token`、`model`（均必填），`temperature` float32（可选），`isActive` bool（必填）。

**data** `ProviderResp`（含生成的 UUID）。

### PUT /providers/:id
覆盖更新。**Body** `UpdateProviderReq`（同 Add）。**data** `null`。

### DELETE /providers/:id
删除 Provider 并从运行时 ProviderGroup 移除。**data** `null`。

### PUT /providers/:id/toggle
启停 Provider。

**Body** `ToggleProviderReq`: `is_active` bool（必填）。**data** `null`。

---

## 2. MCP

MCP（Model Context Protocol，SSE 传输）服务器配置 CRUD，支持运行时连接/断开。

### GET /mcp
列出所有 MCP 服务器。注意：返回会合并运行时连接状态。

**data** `MCPServerResp[]`:

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | UUID |
| `name` | string | 名称 |
| `server_url` | string | SSE 端点 |
| `headers` | JSONMap | 自定义请求头 |
| `timeout` | int | 超时毫秒 |
| `retry_count` | int | 重试次数 |
| `tool_filter` | string[] | 工具白名单（空=全量） |
| `auto_reconnect` | bool | 自动重连 |
| `is_active` | bool | 是否激活 |
| `created_at` | time | 创建时间 |

### GET /mcp/:id
获取单个。**data** `MCPServerResp`。

### POST /mcp
新增 MCP。若 `is_active=true` 立即建立 SSE 连接。

**Body** `AddMCPServerReq`：`name`、`server_url`（必填）；`headers` JSONMap、`timeout` int、`retry_count` int、`tool_filter` string[]、`auto_reconnect` bool（可选）；`is_active` bool（必填）。

**data** `MCPServerResp`。

### PUT /mcp/:id
覆盖更新。断开旧连接，若 `is_active=true` 重新建立 SSE。**data** `MCPServerResp`。

### DELETE /mcp/:id
断开连接并删除。**data** `null`。

### GET /mcp/:id/check
实时检测指定 MCP SSE 连接状态。**data** `{"connected": bool}`。

> 注：`GET /mcp/:id/check` 与 `PUT /mcp/:id/toggle` 配合使用，前者探活，后者启停。

### PUT /mcp/:id/toggle
启停 MCP，对应建立/断开 SSE 连接。
**Body** `ToggleMCPServerReq`: `is_active` bool。**data** `null`。

---

## 3. Memory

Memory V1 API 已移除。通过 CLI `--migrate-memory-v2` 转换旧配置和历史数据，前端 `/memory` 重定向至 `/memory-v2`。核心人格归属 Prompt 的 `personality` 类型。

Memory V2 提供区域策略、条目、来源、插件策略、形成与索引队列管理。接口详见本页「Prompt V2 与证据接口」及 [迁移指南](../memory-v2-upgrade.md)。

## 4. Prompts

Prompt 模板 CRUD。

> SystemLocked 提示词：启动时 `EnsureSystemPrompt` 幂等播种名为 `__system_locked__`、`IsSystem=true` 的种子，不受 `IsActive` 影响强制拼接。Service 层 Update/Delete/Toggle 拒绝 `IsSystem` 行；新建 Prompt 禁止使用 `type=system`（返回 40029）。拼接顺序：**SystemLocked → system → personality → custom**。

### GET /prompts
列出所有 Prompt（含系统锁定，前端只读）。

**data** `PromptResp[]`:

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | UUID |
| `name` | string | 名称 |
| `content` | string | 内容 |
| `type` | PromptType | 类型 |
| `is_active` | bool | 是否激活 |
| `is_system` | bool | 系统锁定（禁改/删/停用） |
| `created_at` | time | 创建时间 |

### POST /prompts
新增 Prompt。**禁止 `type=system`**。

**Body** `AddPromptReq`: `name`、`content`、`type`（personality/custom）、`is_active`（均必填）。

**data** `PromptResp`。

### PUT /prompts/:id
更新。若目标行 `IsSystem=true` 或请求 `type=system` 返回 40029。**Body** `UpdatePromptReq`（同 Add）。**data** `PromptResp`。

### DELETE /prompts/:id
删除。`IsSystem=true` 返回 40029。**data** `null`。

### PUT /prompts/:id/toggle
启停。系统锁定提示词**允许启用、不允许停用**（停用返回 40029）。
**Body** `TogglePromptReq`: `is_active` bool。**data** `null`。

---

## 5. Sessions

每个 ChatArea 对应一个 Session。

### GET /sessions
列出所有 Session（Preload ChatArea）。

**data** `SessionResp[]`: `id`、`chat_area_id`、`model`、`token_usage` int64、`meta_data` JSONMap、`created_at`。

### GET /sessions/:id
**data** `SessionResp`。

### DELETE /sessions/:id
删除 Session，同时清除 Redis 短期消息缓存。**data** `null`。

---

## 6. Skills

Skill = 关键词/正则触发的 Prompt+Tool 组合配置。`priority` 越大越优先。`prompt_refs` 支持引用多个 Prompt。

### GET /skills
**data** `SkillResp[]`: `id`、`name`、`description`、`keywords` string[]、`regex_pattern`、`prompt_refs` string[]、`tool_refs` string[]、`mcp_refs` string[]、`is_active`、`is_system`、`priority` int、`created_at`。

### POST /skills
**Body** `AddSkillReq`: `name`（必填）；`description`、`keywords`、`regex_pattern`、`prompt_refs`、`tool_refs`、`mcp_refs`（可选）；`is_active`（必填）；`is_system`、`priority`（可选）。

**data** `SkillResp`。

### PUT /skills/:id
覆盖更新。**Body** `UpdateSkillReq`（同 Add）。**data** `SkillResp`。

### DELETE /skills/:id
**data** `null`。

---

## 7. Tools

工具配置查看与启停。

> `GET /tools` 合并两份数据源：运行时 `ToolRegistry.List()` 中的内置工具（ID 形如 `builtin:<name>`，`is_builtin=true`，常驻不可启停）+ DB 中 `ToolConfig` 表（自定义工具与历史条目）。同名条目用 DB 的 ID/`is_active`/`admin_only`/`created_at`，但 `is_builtin` 与 `parameters` 以运行时注册表为准。

### GET /tools
**data** `ToolConfigResp[]`: `id`、`name`、`description`、`parameters` JSONMap、`timeout` int、`is_active`、`is_builtin`、`admin_only`（仅管理员可调用）、`created_at`。

### PUT /tools/:id/toggle
启停 Tool。**内置工具（`id` 以 `builtin:` 开头）运行时常驻，不支持启停**，返回 40030。

**Body** `ToggleToolReq`: `is_active` bool。**data** `null`。

### PUT /tools/:id/admin-only
更新工具"仅管理员"标志（内置/自定义工具均可）。开启后该工具只能由 Admins 列表内用户触发，防止提示词注入诱导 Agent 执行敏感操作；内置群管理工具（踢人/禁言/全员禁言/群名片/好友与加群请求/撤回）默认开启。

**Body** `UpdateToolAdminOnlyReq`: `admin_only` bool。**data** `null`。

---

## 8. ACL

访问控制规则管理。规则以 ChatArea 为单位组织。

### GET /acl
**data** `ACLRuleResp[]`: `id` int64、`chat_area_id`、`scope`、`permission`、`target_type`、`user_ids` string[]、`created_at`。

### POST /acl
新增或覆盖规则（同 ChatArea + Scope 已存在则覆盖）。

**Body** `AddACLRuleReq`: `chat_area_id`、`scope`、`permission`、`target_type`（均必填）；`user_ids` string[]（`target_type=list` 时有效）。**data** `ACLRuleResp`。

### DELETE /acl/:id
删除规则并同步运行时 ACL 管理器。**data** `null`。

---

## 9. Agent 活跃循环

当前正在执行的 Agent ReAct 循环（监控展示，原后台任务页改造）。对应前端页面 `web/src/views/AgentLoopsPage.vue`，实现见 `internal/agent/loop_tracker.go`。

### GET /agent/loops
返回当前所有活跃的 Agent ReAct 循环。

**data** `AgentLoopResp[]`:

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 循环 ID |
| `chat_area_id` | string | 所属 ChatArea |
| `message_type` | string | `private` / `group` |
| `target_id` | int64 | 私聊: user_id；群聊: group_id |
| `user_id` | int64 | 发起者 QQ |
| `user_msg` | string | 触发消息（批内合并） |
| `current_tool` | string | 当前正在执行的工具；空=思考/生成中 |
| `started_at` | time | 开始时间 |

---

## 10. 回复策略

系统回复策略（单例，仅一行）。控制群聊中 Agent 对消息的回复行为。

**策略已收敛为仅 `relevance`**（`never_reply` / `at_only` / `always` 已移除，存量行启动时幂等迁移；`strategy` 字段保留仅作返回展示，PUT 不再接受）。

| 值 | 含义 |
|----|------|
| `relevance` | 按相关性回复：@/命令/提及名字必回；噪音消息规则过滤；其余候选批量合并为一次 LLM 判断（受 `relevance_threshold` 影响），带结果缓存/冷却与刷屏降级 |

### GET /reply-strategy
获取配置。首次 GET 不存在时自动创建（`strategy=relevance, relevance_threshold=0.5`）。

**data** `ReplyStrategyResp`: `strategy`、`relevance_threshold` float64、`bot_name`、`strip_markdown` bool、`agent_lite` bool、`relevance_prompt` string、`relevance_model` string、`relevance_timeout` int（相关性判断超时秒，默认 10）、`judge_fail_policy` string（`drop`=判断失败不回复（默认）/ `reply`=照常回复）。

### PUT /reply-strategy
更新（**`strategy` 字段不再接受，策略固定为 `relevance`**）。

**Body** `UpdateReplyStrategyReq`: `relevance_threshold`（必填）；`bot_name`、`strip_markdown`、`agent_lite`（可选）；`relevance_prompt`（相关性检测自定义提示词，空=默认）、`relevance_model`（相关性检测 Text Provider ID，空=默认）、`relevance_timeout`（相关性判断超时秒，0=默认 10s，范围 1-120）、`judge_fail_policy`（`drop`/`reply`，空=默认 `drop`）。

**data** `ReplyStrategyResp`。

```bash
curl -X PUT http://localhost:8090/api/v1/reply-strategy \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"relevance_threshold":0.6,"bot_name":"小卷","judge_fail_policy":"reply"}'
```

---

## ChatArea 交互与统计

管理面板按 ChatArea 提供交互审计、Session 快照和统计查询。路径、筛选参数与证据撤销见 [ChatArea 交互审计与统计](../chat-area.md)。

### Prompt V2 与证据接口

| 方法 | 路径 | 说明 |
|---|---|---|
| GET/POST | `/memory-v2/persona` | 列表/创建表达风格、自传候选 |
| GET/PUT/DELETE | `/memory-v2/persona/:id` | 详情/修改/软删除；核心人格不接受 |
| PUT | `/memory-v2/persona/:id/toggle` | `{is_active}` 激活/停用 |
| GET | `/memory-v2/plugin-policies/catalog` | 已安装、停用及卸载后留存策略；返回 manifest、override、current 与策略来源 |
| PUT | `/memory-v2/plugin-policies/:ppid` | 保存覆盖，不得突破 manifest 或区域策略限制 |
| GET | `/chat-areas/:id/evidence` | 全部新旧原文的分页脱敏投影 |
| GET | `/chat-areas/:id/evidence/:recordID` | 同时校验区域和记录 ID 的详情 |
| POST | `/chat-areas/:id/evidence/:recordID/forget` | 撤销原文，级联派生记忆、摘要及审计投影 |
| GET | `/memory-v2/status` | 最近 CLI 运行、导入数量、形成及索引队列 |

证据列表支持 `source=user/agent/plugin/groupmgr/legacy`、`status=visible/revoked`、RFC3339 `from/through`（左闭右开）、`limit=1..100` 和非负 `offset`。正文与工具摘要先脱敏再限长；敏感内容仅元数据，已撤销记录正文屏蔽。证据不是仅从 memory_sources 反查的子集，也不受历史归档切换点截断。
