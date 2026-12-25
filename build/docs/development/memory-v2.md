# Social Memory V2.1

> Social Memory V2.1 把聊天窗口、长期事实、关系经历、插件执行结果和 Agent 人格统一为一个可审计、
统一的记忆服务。它不增加模型：形成仍复用现有文本 Provider，向量检索仍使用
`bge-small-zh-v1.5 Q8_0 / 512d`。

# Social Memory V2.1

Social Memory V2.1 把聊天窗口、长期事实、关系经历、插件执行结果和 Agent 人格统一为一个可审计、
统一的记忆服务。它不增加模型：形成仍复用现有文本 Provider，向量检索仍使用
`bge-small-zh-v1.5 Q8_0 / 512d`。

## 隔离规则

| scope | 内容 | 可见范围 |
|---|---|---|
| `chat_area:<id>` | 工作窗口、摘要、事实、事件、群文化、插件输出/状态 | 当前群聊或私聊 |
| `agent:global` | 已激活表达风格、自传记忆（核心人格使用 personality Prompt） | 所有聊天 |

群聊、私聊严格使用 ChatArea UUID 隔离。即使 target ID 相同也不会共享记忆；
不存在跨群用户档案。同一个群里，成员级 `profile/relationship/episode` 也只会在
当前发言者或当前批次参与者的回合进入候选集，其他群员画像不会混入。聊天内容和
插件都不能修改核心人格。

## P0–P3 社交记忆模型

### P0：证据与边界

- `chat_records` 是 append-only 原文证据；普通业务只能追加，不能 Update。
- 用户要求遗忘时清空正文、tool calls 与 metadata，但保留内容哈希、时间、来源和
  `forgotten_at` tombstone，便于证明“曾有证据、现已撤销”。
- 可选 UUID 使用数据库 NULL，不使用空字符串；PostgreSQL 集成测试覆盖该约束。
- 成员隔离在 SQL 候选阶段完成，而不是取回后靠提示词过滤。

### P1：像人一样遗忘

每条派生记忆有 `layer`、`strength`、`decay_days`、`protection` 和
`reinforcement_count`。short 默认 30 天线性归零，long 默认 200 天；普通召回只
更新 `last_recalled_at`，不会让记忆越用越牢。只有新的独立证据会重置 strength，
同一 job/execution 重试不会重复强化。

`protection_line` 只影响排序和控制台提示，不停止衰减。低于
`dormant_threshold` 的条目进入 dormant、退出 RAG 和所有模型上下文；宽限期后才
expired。dormant 保留完整审计原文，不把“一字加省略号”的残片注入模型。只有用户
或管理员显式 pin（`protection=1`）才永久保护，并可恢复 dormant 条目。

### P2：画像、关系与自我连续性

| kind/layer | 用途 | 消费者 |
|---|---|---|
| `profile` | 稳定身份背景、偏好、沟通方式 | 主 Agent；相关性检测仅限当前成员 |
| `relationship` | 有证据的共同经历、机器人对关系的印象 | 仅主 Agent |
| `episode` | 值得延续的事件 | 主 Agent；相关性可读当前成员的非插件事件 |
| `group_culture` | 群称呼、黑话、协作习惯 | 三个消费者按各自白名单读取 |
| `state/fact` | 有效状态与槽位事实 | 主 Agent；分类器使用更窄白名单 |

Agent 人格中，核心部分使用 Prompt `personality`；Memory 只管理 `learned_style` 和 `autobiographical`。自传背景只能由
管理员维护；formation 不能从聊天生成或改写全局人格。关系记忆属于当前 ChatArea，
不会跨群共享。

### P3：查看、纠正与证据遗忘

- 用户相关记忆可以按 `ChatArea + subject_user_id` 查看。
- 纠正会创建新版本并把旧值标为 superseded，形成事实取代链，而非原地覆盖。
- pin/unpin 是明确的用户控制；非管理员只能操作自己的成员记忆。
- 撤销某条 ChatRecord 会级联标记 `memory_sources.revoked_at`。仍有独立来源时条目
  保留但降低置信度；来源全部撤销时条目 disabled，并通过 outbox 删除 RAG 索引。

## 存储分工

- Postgres 是事实来源：append-only 证据、原子记忆、来源、版本、formation job、RAG outbox、人格和策略。
- Redis 保存 TTL 工作窗口，丢失后可由 ChatRecord 重建。
- RAG 只保存可重建索引。Memory namespace 使用 `chat_area:<uuid>`，全局人格使用
  `agent:global`；旧索引继续留在 `default`。

RAG 与 Provider 故障不会阻断聊天：召回在消费者 deadline 内降级，outbox 稍后重试。

## 自动压缩与手动触发

启用 V2 的 ChatArea 使用 formation 队列生成工作摘要和有来源的记忆条目。默认累计 20 条尚未处理、允许提取的消息后可以立即运行。低于阈值时，任务默认等待约 120 秒。管理员运行 `/system memory compact` 可将当前会话的待处理任务提前。命令返回的是排队结果，后台 worker 负责调用模型和持久化。

一次压缩只标记已读取的工作窗口快照。模型运行期间新追加的消息留给后续任务，工作窗口按配置的容量和 TTL 保留。V1 自动压缩链路已移除，所有区域按 V2 策略形成。

### 从反馈学习应答方式

私聊或群内 @ 卷娘时，用户可以说「以后简短一点」「下次排查先给最可能的原因」或「刚才用例子讲得清楚，以后也这样」。Compact 用同一次形成调用提取应答策略，当前支持回复详略、组织方式、澄清和例子偏好。一次性要求、单纯夸赞和旁听消息不会生成策略。

每条 `response_strategy` 绑定当前 ChatArea、发出反馈的成员和相应的 ChatRecord。系统按固定槽位保存标准化的应答方式。同一成员在同一会话给出新值时，旧策略保留为被替换的版本。相同反馈可增加来源和强化记忆，撤销最后一条证据后该策略离开召回。默认沿用短层衰减策略。

主 Agent 在识别当前用户后可取得这些策略，包括与本次问题没有字面重合的表达偏好。它按本轮要求和场景判断是否采用。相关性检测和违禁检测使用各自的记忆白名单。Web 的 Memory V2 页面可以筛选、固定或禁用应答策略，用户通过新的反馈修正具体方式。

## 三类消费者

- 主 Agent：当前 ChatArea 与当前成员的工作记忆、画像、关系、事实、事件、有效插件状态，以及全局人格/style/自传背景。
- 相关性检测：当前话题、机器人称呼、互动习惯和用户已看到的近期插件输出。
- 违禁检测：当前群上下文、群黑话和管理员确认的审核样例。记忆永远不能覆盖硬规则。

所有记忆以只读证据注入；低置信或过期信息应以不确定措辞使用。

## 管理控制台

Web 侧栏的 **Agent Memory V2** 页面支持：

- 查看/新增/禁用当前 ChatArea 的记忆及来源；
- 查看 effective strength、layer、成员归属和 dormant/pin 状态；
- pin/unpin、生成纠正版本、按 ChatRecord 撤销原文证据并级联失效；
- 按 PPID、execution ID 和 kind 筛选插件记忆；
- 修改全局/ChatArea policy；
- 在 Prompt 页管理核心人格、表达风格候选和自传；
- 按 PPID 设置单插件工作/长期策略覆盖，并查询 execution 审计链；
- ChatArea 遗忘、namespace 重建、outbox 查看与手工重试；
- 查看 V1 导入数量以及 formation/outbox 是否收敛。

策略按“最严格者生效”合并：单次 `memory=none`、插件级 `none` 或 ChatArea
`plugin_output=none` 任一个都会阻止写入；自动提取则要求 manifest、插件级覆盖和
ChatArea policy 都允许 `extract`。

旧 `/memory` 前端路径重定向到 `/memory-v2`，V1 API、双写与灰度配置已移除。

## 升级与运行

V2 总是装配，失败时阻止启动；各区域由 policy 管理启停。升级请按 [迁移指南](memory-v2-upgrade.md) 运行 CLI，旧表只读保留。核心人格归属 Prompt 的 personality 类型，Memory 人格仅接受表达风格、自传，不会再次注入 core。

## 数据安全

OTP、密码、Token、Cookie、验证码、支付信息、精确位置等强制拒绝。图片、文件、
合并转发只存安全摘要，不保存 base64、临时 URL、本地路径或完整节点原文。
