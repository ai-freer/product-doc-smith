# Agent 与多智能体系统规格书 (`Agent System Spec`)

> **System**: `[project-agent]` | **Ver**: `v0.1` | **Owner**: `[owner]` | **Topology**: `[Single Loop | Workflow | Subagents]`

## 1. 拓扑决策矩阵 (`Topology`)

原则：Start Simple——固定流可解不用 Multi-Agent（避免 4×–15× Token 与协调开销）。

| 拓扑 | 适用场景 | 控制流与上下文 | 禁用阈值 |
| :--- | :--- | :--- | :--- |
| **Single Loop** | 有限步动态调用 | 单 `Context Window` 循环 | 2–3 步确定 Pipeline 可解不用 |
| **Deterministic Workflow** | 可预知路径（Chain / Router） | 硬编码 DAG，低方差 | 仅分支无法穷举时升级 |
| **Parallel / Subagents** | 开放调研、并行独立子任务 | Orchestrator 控全局；Subagent 隔离上下文回传摘要 | 强串行或高频共享状态不用 |

**选型依据**：`[填写选定拓扑、原因及升/降级条件]`

## 2. 角色与权限边界 (`Roles & Isolation`)

| 角色 | 核心职责 | 权限等级 | 隔离机制 |
| :--- | :--- | :--- | :--- |
| `orchestrator` | 拆解、路由、收敛交付 | `Plan / Dispatch` | 仅收精炼摘要，隔离原始大日志 |
| `explorer` | 检索、审计、核验 | `Read-Only` | 独立只读窗口，禁止写操作 |
| `worker` | 实现、修复、测试产物 | `Scoped R/W` | 独立 `git worktree` / 沙箱，避免并发写冲突 |

## 3. 状态机与记忆分层 (`State & Memory`)

状态流：`INIT` → `PLAN / ROUTE` → `EXECUTE` → `VERIFY` → `DONE | ESCALATE`

| 层级 | 载体 | 写入时机 | 读取与裁剪 |
| :--- | :--- | :--- | :--- |
| **Working Context** | Prompt / Scratchpad | 动态组装 | `Prompt Caching` + Compaction |
| **Session Transcript** | `Events` 流 | 自动落盘 | 滑窗读取，支持 Checkpoint |
| **Persistent Memory** | KV / `MemoryService` | 会话后蒸馏 | `search_memory` 按需召回 |
| **On-Demand RAG** | 文档 / 代码索引 | 增量索引 | 按需检索 Top-K 与引用锚点 |

## 4. 工具契约表 (`Tool Contracts`)

| Tool | 输入/输出 Schema | Side-Effect 分级 | Idempotency | 审批门禁 | 错误恢复 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `[search]` | `{q, k} -> {chunks}` | `L0: Read` | 天然幂等 | 自动 | 重试 `<= 2` 次，降级关键词 |
| `[patch]` | `{tree, diff} -> {sha}` | `L1: Reversible Local Write` | 路径+哈希 | 自动（沙箱） | `git checkout` 回滚报 stderr |
| `[publish]` | `{dst, body} -> {url}` | `L2: Irreversible External Write` | `idempotency_key` | **HITL** | 拒批/超时留草稿，禁自动重试 |

## 5. 运行时预算与防死循环护栏 (`Budgets & Guardrails`)

- **硬预算**：`max_turns: [15]` | `max_depth: [1]` | `max_threads: [4]` | `cap: [150k / $X]` | `timeout: [180s]`
- **Guardrails**：Input/Output 拦截注入与 `PII`；Tool 执行层强制 Schema 与路径白名单校验。
- **熔断与停机**：同 Tool 连续失败/重复 `[3]` 次熔断；Straggler 超 `[60s]` 取消子任务收敛。**Stop 条件**：验收通过 / Schema 达标 / 预算触顶。

## 6. 可观测性与人工接管 (`Observability & Handoff`)

- **Tracing**：记录 `trace_id`、`handoff`、Token/延迟与 `Events` 轨迹（支撑 Trajectory Eval）。
- **Handoff 载荷**：命中 `L2`、熔断或置信度 `< [threshold]` 时，输出 `{trace_id, state, diff, reason, next_actions[]}` 移交人工或恢复 Checkpoint。

> 权威参考：Anthropic *Building Effective Agents* / *Multi-agent research system*、OpenAI *Agents SDK & Codex Subagents*、Google *ADK / Agent Engine*。
