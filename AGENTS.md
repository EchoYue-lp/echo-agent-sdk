# Echo SDK 协作指南

## 工作方式

用户给出最终目标，智能体自行确定方案、步骤和验收场景，完成实现、验证与必要修复。评估类请求先给结论。小问题按项目惯例处理，优先可回退的方案。只有结果存在实质歧义或操作超出已有授权时才询问，说明影响和建议，继续可独立推进的部分。已确认的决定不重复问。

在 Echo 工作区中同时遵循根目录的协作约定。独立检出时在本仓内工作。每个文件同时只由一方写入，保护既有修改、数据和密钥。在途验证仅冻结实际依赖的输入，等命令自然退出再改这些文件。覆盖他人工作、破坏性操作、外部发送、扩大权限或新增风险接受需有相应授权。历史任务的临时分工、授权和限制只适用于原任务。

## SDK 边界

- SDK 依赖通用框架。Agent、运行、事件、重试、取消、恢复和持久化语义归框架所有。Host 负责 ACP、运行时适配、句柄和资源生命周期，保持身份、代际、顺序、期限、错误和终态原因。避免重复实现执行逻辑。
- `echo-sdk-protocol` 保持为独立的协议和 schema 层，不引入框架依赖。对外兼容范围以已接受的跨语言契约为准，完整 Rust 公开 API 清单只用于观察漂移。
- 公开接口变更同步协议、Host、TypeScript、Python、Java、测试数据、示例、文档与契约测试。生成物使用仓库生成入口，保留来源与历史基线。见 [SDK 文档](docs/sdk)、[架构决策](docs/adr) 和 [迁移记录](MIGRATION-SOURCE.md)。
- 新说明使用中文，代码和协议标识沿用项目惯例。统一用 `Subagent`。文本按字符安全截断，二进制和协议限制按字节处理。Rust 用 `Result`、`Option` 和安全算术，避免可能越界的索引、`unwrap`、`expect`、`panic!`、`unreachable!`、`todo!`。

## 验证与交付

- 开发时按改动选择定向验证，文档改动核对内容和引用。修复后复跑失败项。合并前在包含最新 `main` 的任务分支完成适用的完整检查。不得降低断言、跳过失败、篡改生成物或调整审计标准来取得通过。
- 使用任务独立的 `CARGO_TARGET_DIR`。同机最多五批定向 Rust 构建，每批最多五个 jobs，关闭 dev/test 调试信息。完整矩阵与性能测量串行。记录磁盘使用，可用空间低于 5 GiB 暂停新构建。批次结束后在 target 外保留日志、真实退出码和必要制品，确认无读取者再用 `cargo clean --target-dir "$CARGO_TARGET_DIR"` 清理本批目录。
- 只提交请求范围内的文件或代码段。在非 `main` 的任务分支上使用 `git -c commit.gpgsign=false commit`。用户只要求提交时留在本地。要求合入 `main` 时，验证通过后推送、开 PR、squash 合并，核对远端提交和对应 CI。发布、部署和绕过保护规则另需授权。
- 如实区分本地验证、真实环境、远端 CI 与发布状态。回报结果、重要取舍和未验证项。

## 合并检查入口

- 核对 `echo-sdk-host/Cargo.toml`、`Cargo.lock` 和实际依赖来源。框架 revision 独立于顶层子模块指针。只在授权范围内更新 pin，核对精确远端提交、契约和消费者。切换版本或锁后重新验证，不继承其他仓库的风险接受。
- 按 [Rust CI](.github/workflows/rust-ci.yml) 运行工作区格式、全目标全特性 Clippy、默认及最小特性、核心配置、扩展桥接、完整 facade、Host 端到端与平台检查。保留反向调用、取消与物理 EOF、跨平台路径、原始数据保真和生命周期断言。
- 使用 [固定工具链](contracts/sdk/toolchain.json) 和 [契约检查](scripts/check-sdk-contracts.sh)、[清单漂移报告](scripts/check-sdk-inventory-telemetry.sh)、[三语言验证](scripts/check-language-sdks.sh)。执行受影响的示例和快速入门，独立记录未能运行的平台项。
- 每次合并执行在线审计、来源核对、依赖策略测试和 [cargo-deny 四类检查](scripts/check-cargo-deny-baseline.py)。只有与[本仓精确基线](.cargo/cargo-deny-duplicate-baseline.json)一致的重复依赖和已批准的特定风险可按原范围接受。新增风险、锁或身份变化需复评，扫描错误和未知结果不放行。
- 旧版协作要求与历史授权可用 `git show 5bbaf9af09c7a8b232b1d7a2f3ebd3e1d193d7b4:AGENTS.md` 查阅。
