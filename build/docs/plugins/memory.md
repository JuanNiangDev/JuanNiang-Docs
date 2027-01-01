# 插件记忆

> 插件成功发送的结果可以进入实际目标 ChatArea 的工作记忆，让 Agent 知道“机器人
刚通过插件做了什么”。默认不会自动成为长期事实。

# 插件记忆

插件成功发送的结果可以进入实际目标 ChatArea 的工作记忆，让 Agent 知道“机器人
刚通过插件做了什么”。默认不会自动成为长期事实。

## Manifest

```yaml
permissions:
  - onebot11
  - memory
memory:
  output: working       # working | none
  long_term: explicit   # explicit | extract
```

- `working`：成功发送的输出进入目标 ChatArea 工作窗口。
- `none`：输出完全不进入记忆。
- `explicit`：只有 `jn.memory.remember` 可提交长期候选。
- `extract`：Memory Service 可从非敏感输出提取候选，仍需验证和去重。

未声明时默认 `working + explicit`，旧插件保持兼容。

管理员还可以在 Memory V2 控制台按 PPID 设置插件级覆盖。覆盖和 ChatArea policy
只能进一步收紧 manifest：任一层为 `none` 都不记录输出，自动长期提取必须各层
都为 `extract`。插件显式调用 `remember` 仍会经过 ChatArea 启用状态、敏感检查、
scope、TTL 和幂等校验。

## 单次发送覆盖

```lua
jn.onebot11.send_group_msg(group_id, "一次性结果", {
  reply_to = message_id,
  memory = "none",
})
```

原数字形式的 `reply_to` 仍有效。命令 handler 也可以返回结构化回复：

```lua
return true, {
  message = "本次临时验证码是……",
  memory = "none",
}
```

## 显式长期候选

```lua
local ok, err = jn.memory.remember({
  kind = "state", -- fact | episode | state
  content = "本轮海龟汤正在进行中",
  dedupe_key = "turtle-soup:current",
  ttl_seconds = 7200,
  subject_user_id = event.user_id,
  importance = 0.5,
})
```

候选只能写当前 execution 所属 ChatArea，不能写其他聊天或 `agent:global`。
`state` 必须有 TTL（最长 180 天）；`fact` 必须提供稳定 dedupe key；单条默认最多
500 字。Memory 只是对话摘要，不能替代插件自己的业务数据库。

## 执行与异步语义

用户命令即使被插件 `Consumed`，触发消息仍会和发送成功的插件结果组成一轮工作
记忆。异步回调在启动 goroutine 前快照事件与 execution ID；同一执行的多条输出
共用 execution，跨目标发送只写实际目标 ChatArea。cron/webhook 没有触发用户，
因此不会生成用户偏好。

敏感数据不受 manifest 或单次覆盖影响：OTP、密码、Token、Cookie、验证码、支付
信息和精确位置一律拒绝；图片、文件和合并转发只保存安全摘要。
