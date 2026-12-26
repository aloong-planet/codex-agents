# Architecture decision records

This directory records Codex-Weixin's architecture decisions.

## Rules

- **What goes in an ADR**: a decision that is hard to reverse, would puzzle a future reader without its context, and came out of a real trade-off — all three. Architecture decisions, and the trade-offs behind product behavior, go here. Product behavior itself goes in the feature's spec, rules for people changing the code go in `AGENTS.md`, incidents go in a postmortem, and how code implements a decision goes in that code's comments.
- **Sections**: every entry has Context (the problem and its constraints, at most 3 sentences), Options (one numbered item per option, the chosen one in bold, at most 2 sentences each), Decision (the rule in force, in the active voice), Consequences (`Positive:`, `Negative:` and `Neutral:` items, at most 2 sentences each, every kind present) and Sources (pointers to evidence, and the key numbers with their conditions).
- **Never written in an entry**: how the rule came about; how it was verified or rolled out; one-off costs already paid; how code implements it, or interface details; how a measurement was taken; line numbers or lists of places; restatements of other ADRs, specs or skills; options about how to record the decision.
- **Length**: at most 5,000 characters per entry, title and status line excluded.
- **Status**: `Accepted (YYYY-MM-DD)` only, dated with the day the user confirmed the decision in force. A decision the user has not confirmed is not written. A direction whose evidence is not closed is accepted too, and each missing piece of evidence is a `Negative:` consequence.
- **Changes**: an entry states only the decision in force and is edited in place. A change to what it chose, rejected or accepted needs the user's confirmation first; the abandoned way becomes a rejected option with its reason. A new decision that makes a sentence of an entry's Decision untrue changes that entry; only a decision no entry covers opens a new one.
- **Retiring a number**: an entry merged into another, or withdrawn, is deleted; every reference to it points to the entry it merged into, or is removed; and its number is listed under Retired numbers. Numbers are never reused.

Entries written under earlier rules, `Proposed` and superseded ones included, keep their form until a change touches what they state.

| # | Decision | Status |
|---|---|---|
| [0001](0001-durable-bounded-workflow-engine.md) | 使用持久化、有界的工作流引擎承载副作用 | 已被 ADR-0005 取代 |
| [0002](0002-install-time-module-permissions.md) | 模块权限在安装和设置阶段配置 | 已被 ADR-0010 取代 |
| [0003](0003-generic-file-query-capabilities.md) | Separate generic file discovery, content search, and reading | 已被 ADR-0007 取代 |
| [0004](0004-use-trusted-pending-responses.md) | Resume workflows through trusted pending responses | Accepted (2026-08-26) |
| [0005](0005-model-directed-workflow-tool-routing.md) | 由主微信 Codex 回合选择工作流工具 | 已被 ADR-0007 取代 |
| [0006](0006-use-domain-workflow-tools.md) | 使用领域工作流工具而非万能入口 | 已被 ADR-0007 取代 |
| [0007](0007-main-agent-direct-file-tools.md) | 主微信 Codex 直接使用受限文件工具 | 已被 ADR-0008 取代 |
| [0008](0008-separate-inline-file-operations-from-terminal-workflows.md) | 分离内联文件操作与终止型工作流 | 已接受(2026-09-03) |
| [0009](0009-model-owned-iterative-file-search.md) | 由主模型迭代文件查询，宿主不作语义改写 | 已接受(2026-09-04) |
| [0010](0010-write-permission-includes-read.md) | 写入授权包含读取 | 已接受(2026-09-07) |
| [0011](0011-local-bounded-otel-diagnostics.md) | 使用本地有界 OTel 证据，不另建诊断平台 | 已被 ADR-0012 取代 |
| [0012](0012-scoped-network-instrumentation.md) | 定向自动网络观测与集中渠道协议诊断 | 已被 ADR-0013 取代 |
| [0013](0013-preserve-local-diagnostic-values.md) | 本地诊断保留已采集原值 | 已接受（2026-09-13） |
| [0014](0014-runtime-metrics-without-fs-tracing.md) | 保留运行时指标，不启用 fs 自动追踪 | 已接受（2026-09-14） |
| [0015](0015-durable-scheduled-reminders.md) | Separate scheduled occurrences from chat reply ownership | Accepted (2026-10-14) |
| [0016](0016-daily-news-owner-handoff.md) | Transfer daily news to one durable scheduled-task owner | Accepted (2026-10-16) |
| [0017](0017-daily-news-results-and-archives.md) | Preserve article results and decouple user-readable archives | Accepted (2026-10-16) |
| [0018](0018-separate-channel-messages-from-delivery.md) | Separate channel messages from trusted delivery | Proposed |
| [0019](0019-preserve-owner-state-across-channel-bindings.md) | Preserve owner state across explicit channel bindings | Proposed |
| [0020](0020-freeze-notification-destinations-per-occurrence.md) | Freeze notification destinations per occurrence | Proposed |
| [0021](0021-isolate-diagnostic-persistence.md) | Isolate diagnostic persistence from user-requested work | Accepted (2026-11-01) |
| [0022](0022-schedule-file-query-batches.md) | Schedule file-query batches without consuming execution time while waiting | Accepted (2026-11-01) |
| [0023](0023-isolate-feishu-group-authority.md) | Separate group authority from shared discussion | Accepted (2026-11-05) |
| [0024](0024-coordinate-independent-group-agents.md) | Coordinate independent group agents without changing group authority | Superseded by ADR-0026 |
| [0025](0025-isolate-private-financial-authority.md) | Isolate private financial authority from assistant memory | Accepted (2026-11-07) |
| [0026](0026-coordinate-group-work-through-isolated-teams.md) | Coordinate work through isolated domain teams | Accepted (2026-11-07) |
| [0027](0027-bind-host-enforced-agent-profiles.md) | Bind a host-enforced profile to each agent | Accepted (2026-11-08) |
| [0028](0028-manage-agent-teams-from-the-local-console.md) | Manage agent teams, MCP servers and skills from the local console | Accepted (2026-11-07) |
| [0029](0029-keep-service-state-outside-every-file-grant.md) | Keep service state outside every file grant | Accepted (2026-11-08) |
| [0030](0030-offer-isolated-runtimes-only-granted-tools.md) | Offer an isolated runtime only the tools its host grants | Proposed |
| [0031](0031-compact-executor-runtime-homes-to-their-rollouts.md) | Compact Executor runtime homes to their rollouts | Accepted (2026-11-08) |
| [0032](0032-narrow-a-file-grant-by-every-scope-saved-below-it.md) | Narrow a file grant by every scope saved below it | Accepted (2026-11-11) |
