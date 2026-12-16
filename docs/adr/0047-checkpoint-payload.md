# ADR 0047  保留 SDK 检查点接口并迁移 Rust 字段来源

## 状态

已批准

## 背景

SDK Host 从框架 `3413d64d` 切换到 `3496f854083e1605f2015a113e02c1d36a49dd1c`。
原 `AgentCheckpoint::messages_json` 已从框架移除。原有 SDK 调用者仍通过字符串传递
检查点内容。完整来源检查会拒绝已经消失的字段。

## 方案与取舍

直接把三种语言的检查点参数改成 Rust 对象会破坏调用代码。在清单中保留旧 Rust 符号会
使 SDK 与上游脱节。

## 决策

采用 Host 边界转换，保留既有三种语言的调用方式、构造参数和
`messages_json` 传输字段，契约来源只替换下列一对字段。沿用 `value:state`，
不新增方法、别名、存储或恢复逻辑。

## 影响与验证

框架增加的 Rust 序列化派生不改变 `SubagentAccessMode` 已有句柄分类。
`StoredMessage` 三个可选 JSON 字符串的序列化属性和检查点时间戳属性随上游记录，
保留已有值类型、操作和三语接口。新增或移除的派生只更新清单元数据。

普通检查点与托管持久化都使用框架当前的 v4 负载和校验，保留消息及待处理的转录投影。
无效 JSON、旧格式和不符合框架约束的负载应明确失败，禁止把失败解释为空会话。
不自动改写旧数据。验证正常和非法输入、原调用方式、Host 往返、三语分发资源和完整契约。
回退时整体恢复原 SDK、框架 pin、依赖锁和生成物，保留新格式数据，避免旧 Host 写入。
恢复旧依赖用于构建或交付前仍须独立通过安全审计。

## retire-messages-json

- Action: retire
- Kind: struct_field
- Source: echo_agent::state::AgentCheckpoint::messages_json
- Reason: 锁定的框架已删除此字段，改为持有类型化负载。
- Compatibility: 仅退役 Rust 来源，三语仍沿用检查点字符串和既有调用方式。
- Replacement: echo_agent::state::AgentCheckpoint::payload
- Rollback: 连同 Host 适配、框架 pin 和生成物一起回退，不转换用户数据。

## accept-payload

- Action: accept
- Kind: struct_field
- Source: echo_agent::state::AgentCheckpoint::payload
- Reason: 框架由该字段保存和校验检查点消息及待处理的转录投影。
- Compatibility: Host 在原字符串边界上编解码 v4 负载，不兼容的输入返回错误。
- Rollback: 撤回本次来源替换并恢复对应版本的 Host 和清单，保留原始检查点。
