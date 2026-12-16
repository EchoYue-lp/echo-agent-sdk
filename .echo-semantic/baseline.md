---
{
  "schema_version": 1,
  "id": "baseline.repository",
  "kind": "baseline",
  "source_snapshot": {
    "base_revision": "5bbaf9af09c7a8b232b1d7a2f3ebd3e1d193d7b4",
    "content_digest": "6beb79a4ea2875c7b4ccbb923fb00d615ee592d2ae0288a6e6d1b9b7490c1998"
  },
  "inventory_closure": "closed",
  "behavior_model_closure": "closed",
  "map_refs": [
    "map.sdk-product-boundary",
    "map.sdk-acp",
    "map.sdk-agent-session-run",
    "map.sdk-task-subagent",
    "map.sdk-events-recovery",
    "map.sdk-resources-streams",
    "map.sdk-extension-bridge",
    "map.sdk-integrations",
    "map.sdk-language-clients"
  ],
  "regions": [
    {
      "path": ".cargo",
      "status": "supporting"
    },
    {
      "path": ".github",
      "status": "supporting"
    },
    {
      "path": ".gitignore",
      "status": "supporting"
    },
    {
      "path": "AGENTS.md",
      "status": "supporting"
    },
    {
      "path": "Cargo.lock",
      "status": "supporting"
    },
    {
      "path": "Cargo.toml",
      "status": "in_scope"
    },
    {
      "path": "LICENSE",
      "status": "supporting"
    },
    {
      "path": "MIGRATION-SOURCE.md",
      "status": "supporting"
    },
    {
      "path": "README.md",
      "status": "supporting"
    },
    {
      "path": "README.zh.md",
      "status": "supporting"
    },
    {
      "path": "contracts",
      "status": "in_scope"
    },
    {
      "path": "deny.toml",
      "status": "supporting"
    },
    {
      "path": "docs",
      "status": "supporting"
    },
    {
      "path": "echo-sdk-host",
      "status": "in_scope"
    },
    {
      "path": "echo-sdk-protocol",
      "status": "in_scope"
    },
    {
      "path": "rust-toolchain.toml",
      "status": "supporting"
    },
    {
      "path": "scripts",
      "status": "supporting"
    },
    {
      "path": "sdks",
      "status": "in_scope"
    },
    {
      "path": ".gitattributes",
      "status": "supporting"
    }
  ],
  "boundaries": [
    {
      "id": "boundary.sdk-product",
      "map_ref": "map.sdk-product-boundary",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-acp",
      "map_ref": "map.sdk-acp",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-agent-session-run",
      "map_ref": "map.sdk-agent-session-run",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-events-recovery",
      "map_ref": "map.sdk-events-recovery",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-extension-bridge",
      "map_ref": "map.sdk-extension-bridge",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-integrations",
      "map_ref": "map.sdk-integrations",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-language-clients",
      "map_ref": "map.sdk-language-clients",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-resources-streams",
      "map_ref": "map.sdk-resources-streams",
      "risk": "high"
    },
    {
      "id": "boundary.sdk-task-subagent",
      "map_ref": "map.sdk-task-subagent",
      "risk": "high"
    }
  ],
  "coverage": [
    {
      "region": "echo-sdk-host",
      "lens": "trigger_input",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-trigger-input",
        "audit.sdk-task-memory-workflow-finite-trigger-input",
        "audit.sdk-tools-bridge-finite-trigger-input",
        "audit.sdk-integrations-finite-trigger-input",
        "audit.sdk-acp-agent-run-finite-trigger-input",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-host",
      "lens": "result_side_effect",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-result-side-effect",
        "audit.sdk-task-memory-workflow-finite-result-side-effect",
        "audit.sdk-tools-bridge-finite-result-side-effect",
        "audit.sdk-integrations-finite-result-side-effect",
        "audit.sdk-acp-agent-run-finite-result-side-effect",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-host",
      "lens": "state_authority",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-state-authority",
        "audit.sdk-task-memory-workflow-finite-state-authority",
        "audit.sdk-tools-bridge-finite-state-authority",
        "audit.sdk-integrations-finite-state-authority",
        "audit.sdk-acp-agent-run-finite-state-authority",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-host",
      "lens": "data_durability",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-data-durability",
        "audit.sdk-task-memory-workflow-finite-data-durability",
        "audit.sdk-tools-bridge-finite-data-durability",
        "audit.sdk-integrations-finite-data-durability",
        "audit.sdk-acp-agent-run-finite-data-durability",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-host",
      "lens": "time_lifecycle",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-time-lifecycle",
        "audit.sdk-task-memory-workflow-finite-time-lifecycle",
        "audit.sdk-tools-bridge-finite-time-lifecycle",
        "audit.sdk-integrations-finite-time-lifecycle",
        "audit.sdk-acp-agent-run-finite-time-lifecycle",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-host",
      "lens": "failure_concurrency",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-failure-concurrency",
        "audit.sdk-task-memory-workflow-finite-failure-concurrency",
        "audit.sdk-tools-bridge-finite-failure-concurrency",
        "audit.sdk-integrations-finite-failure-concurrency",
        "audit.sdk-acp-agent-run-finite-failure-concurrency",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-host",
      "lens": "permission_external",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-permission-external",
        "audit.sdk-task-memory-workflow-finite-permission-external",
        "audit.sdk-tools-bridge-finite-permission-external",
        "audit.sdk-integrations-finite-permission-external",
        "audit.sdk-acp-agent-run-finite-permission-external",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-host",
      "lens": "contract_evidence",
      "status": "covered",
      "refs": [
        "audit.sdk-events-resources-finite-contract-evidence",
        "audit.sdk-task-memory-workflow-finite-contract-evidence",
        "audit.sdk-tools-bridge-finite-contract-evidence",
        "audit.sdk-integrations-finite-contract-evidence",
        "audit.sdk-acp-agent-run-finite-contract-evidence",
        "map.sdk-agent-session-run",
        "map.sdk-task-subagent",
        "map.sdk-events-recovery",
        "map.sdk-resources-streams",
        "map.sdk-integrations",
        "map.sdk-extension-bridge"
      ],
      "review_scope": "Host具名主路径：Agent/Session/Run、Task/Subagent、events/resources、builtins/reverse和integrations各有限故障假设已实际审；这里只投影已审范围。",
      "limitations": "历史格的原B诊断不由covered自动消除；当前具名B缺陷沿其repair/verification/rereview有界闭合，managed/Linux与全局模型/main单独，详见当前剩余验收。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "trigger_input",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-trigger-input",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "result_side_effect",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-result-side-effect",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "state_authority",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-state-authority",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "data_durability",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-data-durability",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "time_lifecycle",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-time-lifecycle",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "failure_concurrency",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-failure-concurrency",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "permission_external",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-permission-external",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "echo-sdk-protocol",
      "lens": "contract_evidence",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-acp"
      ],
      "review_scope": "Protocol纯合同/codec、协商/feature/error/wire与已列官方ACP消费者；对应SDKcap原8lens真实源码审和修后广告/初始化子切片。",
      "limitations": "纯值持久含义仅字段/编码与可恢复源；不拥有Host执行终态/业务store。Windows native未执行，完整producer12未批准。"
    },
    {
      "region": "sdks",
      "lens": "trigger_input",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-trigger-input",
        "audit.sdk-protocol-finite-trigger-input",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "sdks",
      "lens": "result_side_effect",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-result-side-effect",
        "audit.sdk-protocol-finite-result-side-effect",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "sdks",
      "lens": "state_authority",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-state-authority",
        "audit.sdk-protocol-finite-state-authority",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "sdks",
      "lens": "data_durability",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-data-durability",
        "audit.sdk-protocol-finite-data-durability",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "sdks",
      "lens": "time_lifecycle",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-time-lifecycle",
        "audit.sdk-protocol-finite-time-lifecycle",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "sdks",
      "lens": "failure_concurrency",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-failure-concurrency",
        "audit.sdk-protocol-finite-failure-concurrency",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "sdks",
      "lens": "permission_external",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-permission-external",
        "audit.sdk-protocol-finite-permission-external",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "sdks",
      "lens": "contract_evidence",
      "status": "covered",
      "refs": [
        "audit.sdk-language-client-lifecycle-contract-evidence",
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-language-client-lifecycle-current",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-language-clients"
      ],
      "review_scope": "三客户端官方transport、DTO/error/wire、ACK消费、factory与close-owner具名审查，加622d协商修复和真实初始化退出事实。",
      "limitations": "不把客户端typedcause保证泛化到Rust转换；旧运行receipt按原cut，最新完整语言另ref；Windows未验/main未交付。"
    },
    {
      "region": "contracts",
      "lens": "trigger_input",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "精确 defining-source/ItemKind seed 与已批准 delta 校验；新路由、错kind、unknown新增、draft/substr退役反例已真实审。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "contracts",
      "lens": "result_side_effect",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "producer apply 在正式输出写入前；invalid/missing seed 原子拒绝不 mutation；不承诺任意输出I/O全部事务。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "contracts",
      "lens": "state_authority",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "唯一 accepted seed/canonical producer；inventory telemetry、alias/signature变化不接新能力，完整缺失正确阻写。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "contracts",
      "lens": "data_durability",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "已提交 seed/catalog/digest 属可恢复 artifact；snapshot tags 与 fresh remote proof保各观察版本，不是运行持久化。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "contracts",
      "lens": "time_lifecycle",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "CLI生成一次性验证→apply→输出；没有运行调度器、租约或后台状态；生命周期仅生成前失败不写。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "contracts",
      "lens": "failure_concurrency",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "错delta/缺失 source 在 mutation 前拒绝，完整 missing集合与 partial retire不掩余项；没有新增并发生成序列化承诺。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "contracts",
      "lens": "permission_external",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "精确human-approved接受边界；输出仅用户指定本地artifact，无新增网络/运行执行权限；12source仍未批准。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "contracts",
      "lens": "contract_evidence",
      "status": "covered",
      "refs": [
        "audit.sdk-protocol-finite-contract-evidence",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary",
        "finding.sdk-accepted-source-continuity"
      ],
      "review_scope": "具名八scope及producer测试真实05/08，当前seed不改；库存数不作完成分母，full28未通过不冒通过。",
      "limitations": "InventoryAcceptance旧autoaccept逻辑局部已修资格，与12 accepted-source continuity待人选择独立；不自动retire、不声称full28生成通过。"
    },
    {
      "region": "Cargo.toml",
      "lens": "trigger_input",
      "status": "covered",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "根manifest精确members/default-members为Protocol和Host、resolver3；不是动态输入validator。原feature接线与后继正式14配置门禁覆盖真实workspace构建准入。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。"
    },
    {
      "region": "Cargo.toml",
      "lens": "result_side_effect",
      "status": "covered",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "根manifest只选择构建成员；运行副作用仍由各实际Host/Protocol模型拥有。实际fmt/lint/tests/examples按正式收据来源通过，不从成员清单制造执行成功。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。"
    },
    {
      "region": "Cargo.toml",
      "lens": "state_authority",
      "status": "covered",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "Workspace成员与解析模式唯一来自此manifest；没有第二业务Registry/Session/Task状态，依赖框架pin在Host manifest属于原唯一来源。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。"
    },
    {
      "region": "Cargo.toml",
      "lens": "data_durability",
      "status": "covered",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "该文本和依赖graph由真实Git/locked输入保全；当前source provenance tags有remote恢复证据。不推应用运行持久化。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。"
    },
    {
      "region": "Cargo.toml",
      "lens": "time_lifecycle",
      "status": "not_applicable",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "纯workspace声明，无运行actor、租约、deadline或后台工作；运行生命周期由Host子路径已有审查负责。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。",
      "reason": "纯workspace声明，无运行actor、租约、deadline或后台工作；运行生命周期由Host子路径已有审查负责。"
    },
    {
      "region": "Cargo.toml",
      "lens": "failure_concurrency",
      "status": "not_applicable",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "纯workspace声明不维护并发状态或恢复流程；编译特性/config错误由实际feature矩阵返回失败，不产生第二调度器。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。",
      "reason": "纯workspace声明不维护并发状态或恢复流程；编译特性/config错误由实际feature矩阵返回失败，不产生第二调度器。"
    },
    {
      "region": "Cargo.toml",
      "lens": "permission_external",
      "status": "covered",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "根manifest无运行权限/凭据/网络端点；现Cargo依赖来源/license/advisory检查与50exact例外另具独审，不由该文件授予或放宽本地Agent权限。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。"
    },
    {
      "region": "Cargo.toml",
      "lens": "contract_evidence",
      "status": "covered",
      "refs": [
        "audit.sdk-feature-wiring-rereview",
        "audit.sdk-dependency-duplicate-policy-rereview",
        "evidence.sdk-current-reviewed-rust-gates",
        "evidence.sdk-feature-wiring-verification",
        "evidence.sdk-dependency-duplicate-policy-verification",
        "evidence.sdk-protocol-finite-observation",
        "map.sdk-product-boundary"
      ],
      "review_scope": "Protocol无framework依赖、Host精确依赖框架，两个成员/默认成员的构建边界与已接受SDK独立产品规则一致；full28生成12缺失不被workspace编译代替。",
      "limitations": "仅根workspace构建元数据与已审build/dependency/feature证据；不自动覆盖Host runtime/newGit I1/B/12/平台/main。"
    }
  ]
}
---

# echo-agent-sdk 语义基线

## 源码快照

`base_revision`保留已发布SDK `30d7e219cc7d3aef0f75a19217c82898c363f50d` 作为可恢复祖先谱系。最终来源观察为SDK Git `e75e607a7f4e956399c9d3b4ed14213e6f303ef5`；官方source_digest(workingtree)与source_digest_at_revision(该Git)均为 `473fb206df1cb4ee900ca23e54c955e7956c1e6363079d22d78acd35d4a3e334`，4516个非语义文件逐树可恢复、没有剩余未入Git的摘要文件。内容摘要提供当前完整性，不冒称它是30d7树摘要。各Evidence/Audit继续按自身真实观察Git及运行输入读取，不因最终baseline更新而全部改成同一版本。

## 仓库区域

现有路径区域不变。根Cargo.toml、contracts、Protocol、Host及三语言SDK为五个in_scope；docs、脚本、CI、锁和其它根配置承担各自supporting角色。当前官方逐路径分类无缺失/重叠；历史归档中的源码、实验夹具和raw日志是取证材料，不成为新runtime authority。Git已跟踪及未忽略未跟踪路径均纳分类，路径数量不作能力完成分母。

## 能力图与边界

九张既有Map映射八个能力owner和仓库产品边界；既有41族索引不新增第二registry或第42族。Protocol/Host/语言/合同生成、框架执行权威与SDK薄转换的关系由现有Behavior/Rule及具名风险Audit/Evidence记录。已接受合同以唯一seed和accepted产物为准，完整Rustinventory只遥测；不知道或未接受的能力不得暗转accepted。

## 覆盖网格

五个in_scope区域均有八风险格，38个covered具已有实际有界源码审、故障假设和Evidence，根manifest无运行actor/并发状态的两格not_applicable有明确理由。库存闭合只确认路径分类、能力/权威/生命周期/失败的建模范围和有据风险审查已建立，不表示无缺陷或全族verified。covered允许保留已识别未解决Finding；不按测试或identity数量决定。

## 未知与缺口

行为模型闭合仍open：12项已接受source/kind处置待人；cleanup/Sandbox/Task resume三个宽Finding共享5秒物理结算B残余。它们属于两个待裁决单位，不风险接受或隐性退约。Windows原生消费者及适用远端SDK CI/main另需真实验收，不从本地三语言证明推断。原完整合同只读检查退出1的13项连续性错误保持，另1项已独立批准Curator保存的原依据不由本模型重作决定。未到达生成后续命令不算通过。

## 闭合结论

inventory_closure=closed表示本次有据的库存/风险建模闭合；behavior_model_closure=open保上述具体残余，41个Behavior不批量升verified。SDK pin00782的实际14Rust、完整三语言793输入及Git84消费者补证分别按正式包的原sourcecut证明有限行为，SDK main/registry交付独立。最终strict源码摘要验证使用真实fresh预检currentTaskBase `e75e607a7f4e956399c9d3b4ed14213e6f303ef5`，并保原30d全goal差异/36依据闭环、1032历史引用及Runtime793支持核对。原483task的8MiB/current锚、任务输入闭包和真实缺口分类保留；原30d诊断失败不被改写成成功。该门禁仍校验全项目对象、所有路径分类、当前摘要与变更依据，不只是本轮单字段或测试计数。

## 原治理阶段文字（历史，原字节保留）

下列旧“全视角未审”“Channel静态缺口”“Git I1开放”“候选未安装”等只描述原阶段。当前以前述精确范围和对应Finding为准，不抹旧source/time/raw，也不拿旧未跟踪草稿当长期当前事实源。


# echo-agent-sdk 语义基线

## 源码快照

当前观察绑定SDK治理工作树、可恢复base30d7与排除.semantic后的实际源码摘要。历史Candidate receipts已仓库原字节归档；observed_at current仅定位材料观察，不重命名原fc63/6711/cb9/c52运行或声明最终pin/main。

## 仓库区域

Rust protocol/Host、合同和三语言 SDK 是生产范围；文档、CI、脚本和根配置是支撑范围。

## 能力图与边界

SDK ownership、protocol/Host边界及明确accepted合同已映射。八组主路径与41个family已逐项展开入口、唯一权威、生命周期、失败处置、具名证据或开放原因；主路径mapped不等于Behavior verified或全部风险lens covered。

## 覆盖网格

库存和行为模型保持 open，尚未声称八个风险视角全覆盖。

## 未知与缺口

capability inventory与八视角审查保持open，动态入口见Discovery；缺口按Finding和有限能力处置表列明。历史protocol/pin/contract验证只按其原证据snapshot读取，不能外推当前后继全套通过。

## 闭合结论

该基线可用于迁移预检和严格源码快照校验；独立 Host、合同与三语言门禁由
`evidence.sdk-framework-pin` 证明，发布状态仍由后续仓库交付决定。

## 当前观察保持开放

41个family Behavior与风险lens仍needs_review，八组主路径mapped仅记录已审模型。Finding按自己的repair/verification/rereview处置；family route和stream局部bug已resolved，#120新ACK窗口与Channel inbound等缺口保留open。历史sourceepoch不可恢复时保存原Evidence及原始日志/输入hash，不制造Git提交。当前历史审计只引用可恢复归档；changedworkflow/tools拥有各自有界successorEvidence，新Channelinbound明确staticFinding。正式accepted supporting字段生成、无patch独立build、最后已接受合同的具名失败义务、真实publishedpin/CI/main仍未完成。

## 最终有限风险覆盖候选（尚未安装）

本40格覆盖四个生产目录及第五个in_scope根Cargo.toml。原32格材料已有限审查；新增根manifest八格只陈述其两个成员/default-members/resolver3的构建元数据，引用真实build/dependency/feature收据；没有运行actor与并发状态的两个视角明确not_applicable，非屏蔽Host风险。各格仅映射已审的有界义务，新Git分支切换I1、B与12问题仍明确open。covered 是有范围的风险审查事实，不表示没有 Finding；B 与12合同处置、平台/远端交付明确保留。原“全Host未审”的未知属于建模早期历史，不再用全部未知掩盖已完成源码审。库存/模型闭合标志与实际源码摘要须在本候选独审并最终冻结后分别判定，不按41数量或测试总数自动变更。

## 2026-10-19当前有限收口

当前运行来源SDK8481/Host098212，完整本地14Rust、原完整三语言及3quickstarts真实通过；四条具名Finding按既有三链resolved，managed原Linux被动退出超时仍open。inventory_closure保持closed，behavior_model_closure保持open；41family及原风险lens状态不批量提升，历史格的covered只保持其具名范围。当前状态统一见`docs/sdk/governance/capability-review-remaining.md`，原阶段“仍待”的正文与失败均保历史。当前机器source引用只在显式8481 Audit challenges，Evidence旧header与旧运行切点分别保留；source83无损改绑公开410已冷取回，current8481必要tag也已空冷仓仅remote main+tag验证。当前accepted intrinsic/helper、source_operation实际consumer/生命周期、ContextInheritance承诺分类三组证据对账仍待，PR5维持draft不merge；41族mapped与56examined及全套计数不能代替accepted义务审结。最终精main CI、only-remote-main+必要tag strict、nativeHook/Stop分别验收，不以本地通过冒发布。

## 2026-10-19 模型与retained投影仍开放

新增两项具名Finding均open：SDK仅拥有原模型配置载荷/Result/Session query适配，retained transcript重复identity由framework唯一修复。旧pin live04具名wiring断言通过不证明无重投影；原模型HTTP反例与01/02/03 fixture失败分开保留。Behavior不批量升verified，inventory_closure保持closed、behavior_model_closure保持open；新F精main/CI、SDK新pin/生成、消费者after、完整门禁和SDK main仍待。此次仅登记义务，不改变accepted合同、生产源码、示例或官网行为；后继模型公开说明由对应owner同步。

## 2026-10-19 accepted三组有限分类承接

原处置表、两个已有Evidence及三个相关Behavior归并intrinsic/source_operation/ContextInheritance既有证据与准确承诺边界；原全套与新focused不混sourcecut，未新测试/对象/接口或批量verified。模型与retained两个open、预算/compressor after、条件Sink、managed历史Linux未知、最新pin/生成/完整门禁/native/main均继续独立。inventory_closure与behavior_model_closure标志不变。

## 2026-10-19 Session base prompt视图新反例

新增finding.sdk-session-base-prompt-view原Host真实before1，准确区分live Traitbase、effective current与definition快照，保持open/空三链；原模型、retained及managed未知仍独立。最小getter修复与消费者after待，未变source及既有C0证明不重审；inventory与behavior_model闭合标志、所有Behavior状态不批量改变。

## 2026-10-19 忙时读权威新增明确反例

新增finding.sdk-busy-session-read-authority由原Host1249B屏障native失败确认：busy不可取不等不存在。可失败authority读及Agent/Context回调重入候选设计未通过最后独审/未after；不伪缓存/改F同步Trait。原prompt/model/retained与managed独立，不批量提升任何Behavior/Audit，inventory/behavior_model闭合标志不变。

## 2026-10-19 新增Finding发现源的必要引用保存

e31/88a/4f三actualdiscovery revision已由Root显式annotated refs正常推送及空冷仓仅remote main+三exact tags取回核字节。正式provenance追加三行原commit/tag/tree与有限资格；不修改observed_at/发现时间或把其当当前SDK main/Host/nativeHook/strict行为通过。当前所有open、Behavior/Audit状态及闭合标志保留，最终新main全必要ref冷strict独立。

## 2026-10-20 精main356源码与finite consumer检查点

当前候选消费已接受Fmain356、真实lock11Git源only、原完整28producer/117及fullcontract实际0；新Host0bbc的具名模型/scalar/三语compressor/base/busy/core/live03 finite after与各自原source/typed/raw/独审对应，原before/fixturecompile01及Clientselfwait02失败保留。只声明这些具体范围，不以绿色计数或原邻例源码carry代替执行。三lead时态与deferred2534真实边界已同步；新named Rust身份未接受、opaqueString不建第二cursor。原14Rust/唯一完整语言3qs/依赖/currentsemantic/preciseSDKmain等仍待，五open Finding按其各自三链后再结算；所有Behavior/Audit状态和闭合标志不批量提升，PR5 Draft/Plan ready不变。


## 2026-10-20：同源完整工程与四source三链

公开208a同源原14Rust、唯一完整语言3qs与fresh锁依赖实际完成；四sourceFinding由两精确Evidence/两rereview按原义务本地resolved，当前73resolved/1open。source refs保208a实际源码，原03filtered与后whole05执行分cut；原fetch失败、deny49例外及Java21范围不抹。原50Behavior/95Audit历史不批量改状态，新2Audit只审四条；managed历史Linux根因未知、最终具名结算/平台/main/nativeHook与冷历史仍独立。inventory_closure closed、behavior_model_closure open、Plan ready及PR5 Draft保持，未接受接口/示例/官网行为无变化；三个原quickstart已实际验，跨仓官网由Root所有者统一，不在本SDK复制。


## 2026-10-20 媒体双alias首源码检查点（04eb历史）

两accepted拼写到原Tool的薄适配、同原真实反例after及三语12ops19call只支持新媒体focused后继。新增一项同根因Finding open/空三链保存真实历史，当前73resolved/2open；原四sourceclosed不复活，managed历史Linux未知不伪repair。原50Behavior/旧Audit状态与inventoryclosed/behavioropen不变；新源最终完整门禁、精machine refs/冷main/nativeHook仍须结算。README精356与必要208a ref事实已同步，SDKwebsite无镜像/新增入口，三quickstart代码不改，仍待最后新源入口实际执行，未跨仓部署或registry发布。


## 2026-10-20 逐项具名Behavior与原Audit后继（9ef材料阶段历史）

原18core/17integrations/15values具体Evidence/Audit bindings已逐项落原Behavior：45个有限named单元verified、五项整体hold needs_review（extension-bridge/family-bridge/resources-streams/language-clients/media）。每项原model观察版本存正文，原Evidence runtime cut不重标；当前04eb源码观察与媒体受控增量另列，未借208a14给新Host整体验收。97个Audit主revision/freshness不提升，仅其指定named challenge新增，maps仍mapped；04eb修复源已公开，联合repair Evidence已绑定两alias Finding；Finding仍open，verification/rereview及最终新冻结源完整门禁/精审继续待。inventoryclosed/behavior_modelopen、Planready/PRDraft及main/platform/Hook/managed条件保留，最后新源适用完整门禁统一一次。


## 2026-10-20 媒体三链与最终本地工程后验

9ef/1222冻结的新源码原14Rust/最终fullHost/唯一whole三语及3quickstart全部actual0并各精scope独审C0；源码与04eb生产/测试/依赖/合同逐字同。两alias Finding现repair/verification/rereview三链齐、本地resolved，74resolved/1managedunknownopen；媒体有限verified后46verified/4wholehold。inventoryclosed/behavior_modelopen、原97Audit主revision/freshness/maps和Planready/PRDraft不批量变。后归档floor事件和同字节稀疏副本恢复保实际记录；currentlocalpass不替SDK精main9CI、平台/nativeHook/必要ref冷strict或managed历史原因。


## 2026-10-22 默认stderr共同义务的有限结算

新增`finding.sdk-default-stderr-backpressure`一项，Python19/20与TS21B/22独立真实因果及有界native after，
24真实PY1/Java1/TS3退出/ACK/flush支持其原五场范围；既有Evidence与language failure-concurrency Audit新challenge闭三链。
实际76 Findings=75resolved+managed历史UNKNOWN1open，46finite verified/4whole needs_review不变。
本次官方committable digest为`a92b96b149d204822aa6ffdb42b512e7257293e2eb1a9511d46a169c87da578b`；原base30d、inventoryclosed/behavior_modelopen及旧历史切点保。
原whole1/21a01 UNKNOWN不改，完整三语/3quickstarts/平台/main仍另验；只有本具体子项局部resolved，非全SDK完成。


## 2026-10-22 a584f5b完整语言入口的有限后继

原30 Ruff I001自然1、31仅2测试空行AST等价与33新原完整入口自然0分别保留。
33 TS363/PY450另18subtests/Java380通过，三语各1精Windows平台未运行，76freshJava XML/451普通Python节点声明469及三quickstart齐。
原guard OBSERVED，96采样4大墙钟缺口资源覆盖UNKNOWN；观测样本未越线，不冒连续2秒/全时峰值。
五telemetry真Host/proxy自然0仅限五场；Channel和protectedWorkflow保真实不完整close/原receipt未知边界。
旧stderr challenge以同a92b工程摘要的Git01ef33保存原观察；当前摘要仅续入实际MASTER-PLAN支持文档后继，非旧runtime重标。
75resolved/managedUNKNOWN1open、46finiteverified/4wholehold、inventoryclosed/behavior_modelopen不变；final strict/必要refs冷检/mainCI仍待。


## 2026-10-22 最终accepted范围闭合结论

精main a9/tree01ac、PR7、原九CI attempt1与GitHub-only36refs冷strict已独审接受，真实Windows三case和LinuxJava17边界已验。
四个整体Behavior按其原accepted义务逐项结算，与原46合为50verified；原75resolved保持，唯一managed历史首Host10秒原因UNKNOWN
由真实人的唯一decision接受为risk_accepted，0open。无虚构repair/首Host退出码0，不放宽10秒或未来失败门禁。
Active Discovery header unresolved=[]、97Audit原具名examined不改、Map场景和全原证据/风险限制保；本closure只指accepted SDK模型，
不是所有Rust库存/所有可能后端/故障组合证明。取消的插件专项不作为本SDK阻断条件；不生成额外native流程。
source_snapshot摘要按当前唯一MASTER-PLAN支持文稿后继精算，旧runtimecut/失败不重标。inventory_closure与behavior_model_closure
在上述明确范围closed；registry发布/官网部署不含。最终材料由同一快照的独审、严格门禁与正常主线交付验证，精确提交CI和冷恢复分别验收；语义flag不等同包发布。

## 2026-10-23 Session 父关闭本地子订阅的有限后继

当前 source_snapshot 绑定真实 SDK main
`4acd5b81cf3f64b17a7aed546d4aaa2e145e52cb`（tree
`42891bc3e8f61b0c09b4545859b44dee374d9c0e`）。其原 CI
[39954703736](https://github.com/EchoYue-lp/echo-agent-sdk/actions/runs/39954703736)
的 semantic job `120417516242` 在既有公开 action `c0bc306` 上实际报告当前源码摘要
`02777d702f5c96ea9b2bb980318b7b3a0f2e1c7e698fb954d947591a864b19f1`；
同时报告材料旧摘要和未更新同次语义对象，原失败不改写为成功。此处只更新已存在的
source_snapshot 和 `behavior.sdk-language-clients`，新增
`evidence.sdk-session-parent-close-current` 记录真实修复、验证输入及限制。

本次唯一行为增量是三语言 Session 成功关闭后终止本地返回的 Run/feed scope，包含
晚到 start、同 wire 不同本地 alias、ACK/close 观察者及原操作所有权；不合成业务终态，
失败保留重试。Host、Protocol、framework pin、accepted5621/454 合同与依赖均未改动。
原完整语言命令在本地 macOS 实际退出0；61项工程输入与当前Git逐文件一致，具体计数、
独审与三平台限制由该新 Evidence 说明。这里只续接本具名能力，不新增全局 coverage、
不批量重标其余 Behavior/Audit，不重标旧 epoch 或原首 Host10秒 UNKNOWN 的因果。

原 inventory/behavior_model 的 accepted 范围闭合状态、历史 UNKNOWN 的人类
`risk_accepted` 裁决及所有证据限制保持。更新摘要不代表本次修复提交的精确 main CI
已通过，也不代表 Linux/Windows、Temurin17、冷缓存、registry 发布或官网部署已有新验收。

## 2026-10-24 Tokio I/O safety 候选的有限来源后继

source_snapshot.base_revision 保留真实已发布SDK main
`3daaa573a60d83e7064ff0796c48bc67ddd6297b` 作为当前比较祖先；它仍含Tokio1.53.1，
不能冒称该Git包含新补丁。content_digest独立绑定本次非.echo工作树候选，
新 `evidence.sdk-tokio-io-safety-current` 的 observed_at 使用合同已有的
`source:<同一摘要>`，诚实表示此候选，未借短命分支commit伪造永久Git来源。
主代理会在精确Tokio squash main CI通过后，以独立metadata后继将此临时摘要锚点
续为真实公开main SHA；新的业务增量不得留下不可解析的旧source摘要。

本切片只将Tokio1.53.1升级为官方patched1.53.3，655其它锁包和Tokio依赖边不变，
旧framework pin、Host/Protocol源码、合同、CI和风险范围不变。新鲜audit自然0，
49组107项duplicate精身份和四类deny检查实际0，原14policy tests实际0。
HTTPS抓取网络失败、offline缺新crate和主动磁盘中断的原件各保留，不能当通过。
运行门禁/新Tokio Host/全语言与精main CI的实际状态见该具名Evidence，旧语言结果不续称新锁。

原accepted范围closure、其它Behavior/Audit主状态、旧Evidence epoch及历史UNKNOWN的
原人类risk_accepted保留；本次未新增ignore、扩duplicate集合或接受Tokio unsound。


## 2026-10-24 已续接公开的 Tokio 源码提交

[SDK PR12](https://github.com/EchoYue-lp/echo-agent-sdk/pull/12) 已实际 squash 为公开 main `449934d22f3ab69b867f02cfb64565e073c8660e`。
本次 source_snapshot.base_revision 续接该真实祖先；非.echo 源码摘要仍为 `56b1a7e62931cc9edb5c58e3a7be71bd34baf408d9860101da82f8def8e6da9c`，与已完成16项本地执行的候选源码一致。
`evidence.sdk-tokio-io-safety-current` 的 observed_at 同步续为该公开 Git 提交，避免将当前树 source: 锚永久保留。
只是来源观察归档；不重写原执行 HEAD、时间、失败或平台限制，不扩大任何行为／审计／风险接受。最后的纯元数据提交须另行核验精确 main CI。


## 2026-11-04：正式83工作树的本轮来源

当前HEAD仍为 `83ae59e407313d7130811478a74646865d9e8bd3`，分支仍为 `chore/Echoyue/root-workspace-convergence`，
本轮仅接收四测试154行及一份SDK说明。933个业务文件的原版校验器摘要为
`source:0e84c61ef79502743c58bf928b9a9ff208621580323d7ca6efb01a21f242731b`；installed0.5和固定c0bc原算法两读一致。候选7978仍属原接收根，
不冒当前摘要。原base_revision、closure字段及旧执行资格不变，不宣main747合并或发行完成。
当前Rust589及三语言定向各2的原件见本仓local的 `sdk-candidate-landing-20261104-r01/settlement.json`。


## 2026-11-08：综合分支的主线语义移植来源

本轮在 `0025d84e1a5a08634c9596092c46ca37eed0304c` 的综合分支工作树上，保留已有十份语义 WIP，
只移植 main `6cd2e1b` 的生成前实际来源预检，以及 `747be937` 的来源便携校准意图。
顶层 content_digest 改为固定 canonical c0bc 原 `source_digest` 函数实际得到的 `72b0eaf85279c30d8c46ffbe7e2c5fadf6f48a602ea8e2c9dda67eab2c195be8`，
业务路径数为 934；该算法排除 `.echo-semantic`，包括本次正式检查脚本及新的静态回归测试。
原 `base_revision`、inventory/behavior closure、Map 清单和全部历史段落保持，旧 `0e84c61ef79502743c58bf928b9a9ff208621580323d7ca6efb01a21f242731b`、
`56b1a7e6…` 与 main StageA 的 `e1864cc8…` 均只代表各自旧来源，不能重签当前组合源码。

当前 SDK 继续使用 Framework `340993201cc937fc8e4783b66be399ef9f14e3d5`、锁 `c4488065…`、
accepted 5344 项及 430 条 route，原 49 组／107 身份 duplicate 合同未变。
生成前预检复用当前精确 13 包 name/version/source，增加实际 checkout HEAD、跟踪源码 clean 与所有
manifest 同 checkout 验证；原 native_message_contract 和退役检查保留，不回退 main 的 008/e151。

本轮只运行无模型命令替身的六项预检回归及脚本语法检查，未执行真实 Cargo、rustdoc、生成器、
三语言、Host 或 fresh scanner。固定 canonical c0bc 工具原件已由 Root 从原 Git 对象恢复到主根，SHA256 为
`950a606e3b8225c802d61f1b0a6ce4b71ed0949d7b12ad73aec1cf76dbfd9c66`。本轮只执行其原
source_digest/git_file_paths/run_git 三函数和原常量的 AST，算法未改，结果与 installed 0.5 原函数相同。
完整 validator 的相对模块尚未恢复，旧删除预检接口缺口与原失败继续保留，完整 Source/Final 为 not_reached；
来源摘要不代表全 SDK semantic 通过、main 已合流、精确 main CI 或发布完成。


## 2026-11-09：本次整合工作源快照维护

仅按固定 c0bc 原严格命令本次实际计算的业务摘要更新当前 content_digest，原摘要与完整写入前正文在本任务恢复材料中保留。当前业务源的本地合同、Rust 与三语言结果另有逐次原件；此快照维护不把历史 Source/Final、旧运行或未完成的 SDK main CI 改成通过，不提升现有库存／行为模型之外的全局闭合资格。原 source_snapshot 的 base_revision 若仍属于真实 main 祖先则保留。


### 2026-11-09 原ADR章节补全后的实际摘要

原producer实际拒绝ADR0046缺少候选章节。只将原取舍中已有的方案比较与影响边界补成具名章节，四条处置和API/生成记录不改。业务摘要从`source:6c9e273cf32e32ac8af48541dba9a4285fbd03ce1d91e1e8581252a0748d7048`更新为实际`source:3f52c537ef3dcccc7d3fa7f6c04236ae36ea968b94df9e0c5862d78adf2a0b64`；旧原件和失败保留，不重标先前矩阵的输入。


### 2026-11-09 冷CI薄适配后的最终输入

本次仅新增并验证CI原预检回放工程适配；原Action/producer/外部schema不变，Root将当前业务摘要从`source:3f52c537ef3dcccc7d3fa7f6c04236ae36ea968b94df9e0c5862d78adf2a0b64`更新为实际`source:745a7f65f51b53af86dd57528eab64cf4956c6b9600a4a99c64d50bf46a677d9`。两组历史strict原件与全部早先失败保留；新快照须执行原完整strict。

## 2026-12-16 SDK 检查点来源迁移

原业务摘要 `f3bbd9c3ae4a6e0c2132f00d1f39be88a0855eb1d8b00265936ddfb0295dfde7` 经固定校验器核对，与 SDK
`5bbaf9af09c7a8b232b1d7a2f3ebd3e1d193d7b4` 的业务树一致。历史证据的观察版本改为该提交，
原结果和覆盖范围保持不变。本轮检查点、Host 和跨语言验证分开记录在
[本次依据](evidence/evidence.sdk-checkpoint-v4.md)。
