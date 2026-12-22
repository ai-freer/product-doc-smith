# AI 原生产品需求文档 (`AI-Native PRD`)

> `Evals are the new PRD`：量化容错边界、延迟/成本预算与降级路径，禁止空泛形容词描述。

| 项目 | `[名称]` | Owner | `[PM / Tech Lead]` | 基线模型 | `[Model / Status]` |
| :--- | :--- | :--- | :--- | :--- | :--- |

## 1. 问题与非确定性边界 (`Problem & Value Boundary`)
- **AI 必要性**：`[痛点与目标用户]`；`Deterministic Code` 失效原因：`[非结构化输入 / 多步推理 / 开放语义]`。
- **容错与自主权**：可容忍 `[草稿偏差 / 一键编辑]`；**零容忍**：`[虚构引用 / 未确认写入]`；自主边界：`[只读 / HITL / 可逆自动]`。
- **端云分工（如涉端侧）**：端侧承担 `[低延迟/离线/隐私脱敏]`；云端承担 `[长上下文/复杂推理]`。

## 2. `Model-Product Fit` 与模型路由 (`Model Routing Tiers`)

| Tier | 模型类型 | 适用任务 | 升级 / 回退触发 |
| :--- | :--- | :--- | :--- |
| **T1: Router** | `SLM` / 轻量模型 | 意图分类、护栏预检、结构抽取 | 置信度 `< [0.8]` 升 T2 |
| **T2: Core** | 均衡主力模型 | 常规生成、`RAG` 综合、`JSON` 输出 | 校验失败重试后升 T3 |
| **T3: Frontier** | 旗舰推理模型 | 复杂规划、多步调试、高价值综合 | 超日预算则限流降级 |
| **T4: Fallback** | 规则 / 模板 / 人工 | 超时、连续 `429` 或高风险场景 | 熔断触发，保底可用 |

## 3. 延迟与 `Token` 单位经济 (`TTFT & Unit Economics`)

| 指标 | 目标预算 (`SLA / Budget`) | 工程与体验约束 |
| :--- | :--- | :--- |
| **`TTFT` / `E2E`** | `TTFT P95 < [1.5s]`；`E2E < [6s]` | `Streaming` + 骨架屏；超 `[10s]` 转异步 |
| **`Token` & 步数** | In `<= [8k]`、Out `<= [1.5k]`、`<= [5]` 步 | `RAG` 裁剪 + `Prompt Caching` |
| **单次成功成本** | `<= [$0.02]`（含 `[1.2x]` 重试损耗） | 控 `Tool Call` 损耗；毛利 `>= [60%]` |

## 4. 数据飞轮与冷启动 (`Data Flywheel & Cold Start`)
- **冷启动**：`[Day 0 种子集 / Synthetic Data / 领域 RAG]`。
- **飞轮闭环**：`Accept / Edit / Undo` + 负反馈 → 脱敏入 `Golden Dataset` → 回归评测与路由/`Fine-tuning`。

## 5. 兜底与降级状态 (`Fallback & Degraded States`)
- **低置信度 / 幻觉**：灰显“需人工核对”，禁发无 `Citation` 的关键结论。
- **超时 / `429`**：退回可编辑模板/草稿态，**禁报错白屏**；有限重试后切 `Fallback`。
- **Agent 连败（`>= 3` 次）**：冻结留快照，触发 `HITL` 转人工或单步重试。

## 6. 安全、隐私与合规 (`Safety, Privacy & Compliance`)
- **解耦护栏 (`Guardrails`)**：输入防 `Prompt Injection`；输出强类型 `Schema` 校验 + 敏感内容拦截。
- **隐私审计**：送模前 `PII` 脱敏；全链路 `Trace`（输入、上下文、路由、成本）按合规周期留存 `[90]` 天。

## 7. 上线门禁与熔断 (`Launch Gates & Kill Criteria`)
- **上线 `Eval`**：`[ ]` 黄金集（`N >= [100]`）通过 `>= [90%]`、安全 `>= [99%]`；`[ ]` 故障注入演练通过。
- **硬性 `Kill Criteria`**：上线 `[30]` 天若留存 `< [X%]`、幻觉率 `> [Y%]` 或单任务成本超 `[2x]`，立即下线或 `Pivot`。

## 8. 待验证假设 (`Open Assumptions`)

| 假设 | 最小验证方式 | 截止日 / Owner |
| :--- | :--- | :--- |
| `[例：85% 准确率草稿可带来正留存]` | `[Shadow Mode / 10 名内测]` | `[YYYY-MM-DD / Name]` |

> 方法论参考：Anthropic *Building Effective Agents* / *Demystifying Evals*、OpenAI *Practical Guide to Building Agents*、Google PAIR、Vercel Eval-Driven Development。
