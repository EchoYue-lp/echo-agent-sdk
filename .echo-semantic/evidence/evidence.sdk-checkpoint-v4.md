---
schema_version: 1
id: evidence.sdk-checkpoint-v4
kind: evidence
observed_at: source:6beb79a4ea2875c7b4ccbb923fb00d615ee592d2ae0288a6e6d1b9b7490c1998
source_refs:
- docs/adr/0047-checkpoint-payload.md
- echo-sdk-host/src/core_profile/wire.rs
- echo-sdk-host/src/core_profile/facade/state_delivery.rs
- echo-sdk-host/src/core_profile/facade/tools.rs
- echo-sdk-host/src/core_profile/extension_bridge.rs
- echo-sdk-protocol/src/facade.rs
- contracts/sdk/accepted-external-contract.json
- scripts/check-sdk-contracts.sh
- sdks/shared/testing/test_managed_persistence_backend.py
supports:
- map.sdk-product-boundary
- map.sdk-extension-bridge
- map.sdk-events-recovery
- rule.framework-runtime-authority
limitations:
- 记录本次源码、依赖和契约边界。平台 CI、生产凭据和发布状态分别验收。
- 语言测试使用本地 Host 和受控服务。旧版检查点不自动迁移。
---

# 框架 3496f854 与 SDK 检查点兼容性

## 支持的结论

[ADR 0047](../../docs/adr/0047-checkpoint-payload.md) 只替换一对 Rust 字段来源。
普通保存和托管存储都保留三语检查点的字符串字段。Host 调用框架的 v4 校验，
旧数组和不支持的版本不能写入，反序列化失败保留原运行时错误。转录投影批次按 v2 校验，
测试用持久化后端仍独立核对回执、重启、重复操作和错误版本的零写入。代际退役仍使用 v1。

直连自定义 Agent 保留 ACP 会话身份，运行窗口和执行状态仍由框架管理。
SQL 位置参数保留已有 URL、查询、行数和游标的顺序，末尾接受绑定参数。
测试只解析自建数据库文件的真实路径，保留 SQLite 的禁止跟随符号链接和只读检查。
Chat 客户端同时识别已知新旧构造路径。框架依赖固定到授权 revision，实际锁和原始来源
独立审计，重复依赖按精确清单核对。文档保留历史来源和本次兼容边界。

## 来源与范围

下列清单对应与上次 main 的业务文件差异。契约文件由 export_schema 及语言目录导出工具生成。
对照脚本继续按原基准逐项核对来源与路由，禁止自动接受其他新增来源。

- `.cargo/audit.toml`
- `.cargo/cargo-deny-duplicate-baseline.json`
- `AGENTS.md`
- `Cargo.lock`
- `Cargo.toml`
- `README.md`
- `contracts/sdk/accepted-external-contract.json`
- `contracts/sdk/facade-operation-catalog.json`
- `contracts/sdk/inventory-telemetry.json`
- `contracts/sdk/parity-manifest.json`
- `contracts/sdk/public-api.txt`
- `contracts/sdk/source-contract.json`
- `deny.toml`
- `docs/adr/0047-checkpoint-payload.md`
- `docs/sdk/README.md`
- `docs/sdk/governance/a2a-lsp-retirement-boundary.md`
- `docs/sdk/governance/dependency-warning-policy-proposal.md`
- `docs/sdk/governance/framework-development-pin-status.md`
- `docs/sdk/native-messages.md`
- `echo-sdk-host/Cargo.toml`
- `echo-sdk-host/src/core_profile/extension_bridge.rs`
- `echo-sdk-host/src/core_profile/facade/state_delivery.rs`
- `echo-sdk-host/src/core_profile/facade/tools.rs`
- `echo-sdk-host/src/core_profile/wire.rs`
- `echo-sdk-host/src/lib.rs`
- `echo-sdk-host/tests/core_profile_e2e.rs`
- `echo-sdk-protocol/src/facade.rs`
- `echo-sdk-protocol/src/inventory.rs`
- `echo-sdk-protocol/tests/facade_inventory.rs`
- `scripts/check-a2a-lsp-retirement.py`
- `scripts/check-sdk-contracts.sh`
- `scripts/tests/test_sdk_contract_preflight.py`
- `sdks/java/src/main/resources/com/echoagent/sdk/contracts/contract-digests.json`
- `sdks/python/src/echo_agent_sdk/contracts/contract-digests.json`
- `sdks/shared/contract-digests.json`
- `sdks/shared/testing/current_checkpoint_payloads.json`
- `sdks/shared/testing/managed_persistence_backend.py`
- `sdks/shared/testing/state_trace_delivery_fixture.py`
- `sdks/shared/testing/test_managed_persistence_backend.py`
- `sdks/shared/testing/tool_behavior_fixture.py`
- `sdks/typescript/contracts/contract-digests.json`

## 已知缺口

本地 macOS 不覆盖 Windows 原生路径。真实模型端点、用户历史数据和部署均未用于本次检查。
