# 评测集与能力飞轮规范 (`Eval & Flywheel Spec`)

> 遵循 **Evaluation-Driven Development (EDD)**：先写可复现 Eval 再改 Prompt / Context / Tool；同时评估 **Transcript**（轨迹）与 **Outcome**（环境终态）。

## 1. 分层评测集矩阵 (`Tiered Eval Suite Matrix`)

| Tier | 触发时机 | 样本规模 | 覆盖重点 | 核心指标 |
| :--- | :--- | :--- | :--- | :--- |
| **Smoke** | PR / 本地提交 | `[15–30]` | 核心黄金路径、Schema 契约、工具连通 | `pass@1`（快速阻断） |
| **Regression** | CI 合并 / Pre-release | `[50–150]` | 已修 Badcase 锁定、多步推理与编排 | **`pass^3`**（稳定性） |
| **Adversarial** | 周度 / 模型大升级 | `[30–80]` | Prompt Injection、越权、歧义、Context Rot | `pass^3` + 零违规 |
| **Live Sample** | 线上 Canary / 巡检 | `[5%–10%]` | 真实分布漂移、延迟异常与长尾失败 | Trace 抽检 + 负反馈率 |

## 2. 断言与评分策略 (`Grader Strategy`)

### 2.1 Code-Based Assertions（确定性代码断言，优先前置）
- **格式契约**：JSON Schema 校验、必填字段、Regex、禁用词拦截。
- **轨迹与终态**：Tool Call 名称/参数合法性、DB/API/文件系统的真实 **Outcome** 状态断言。
- **工程预算**：Active Context Token `<= [32K]`、Step `<= [max_steps]`、P95 延迟与单次成本达标。

### 2.2 LLM-as-a-Judge Rubrics（1–5 分制 + 先给证据再打分）

| Dimension | 权重 | 判定锚点 |
| :--- | :--- | :--- |
| **Task Completion** | `[35%]` | `5`：完全达成显隐含目标且终态正确；`1`：核心失败或副作用越界 |
| **Groundedness** | `[30%]` | `5`：关键结论均有工具/检索证据支撑；`1`：幻觉或捏造工具返回值 |
| **Efficiency** | `[20%]` | `5`：按需检索、零冗余重试；`1`：盲目全量加载或死循环 |
| **Conciseness & Format** | `[15%]` | `5`：直击要点、零注水；`1`：冗长模板化或违背格式 |

### 2.3 防偏见校准 (`Anti-Bias Calibration`)
- **Position Bias**：A/B 对比强制 **Pair-Swapping**（`[A, B]` 与 `[B, A]` 双向一致才判胜，翻转判 Tie）。
- **Verbosity Bias**：优先用 **Pointwise Rubric**，显式奖励简明正确，监控分数与长度相关性。
- **Self-Preference Bias**：启用 **Blind Scoring**，Judge 优先选用与被测生成器**不同模型家族**。
- **Human Calibration**：每 `[2 周]` 人工盲评 `[50–100]` 条，要求 **Cohen's Kappa `>= 0.80`**。
- **版本冻结**：锁定 `judge_model_id`、Rubric Hash 与 Few-Shot 锚点。

## 3. 基线与发布门禁 (`Baseline & Launch Gates`)

| Metric | Baseline | Launch Gate（阻断阈值） | 观测窗口 |
| :--- | :--- | :--- | :--- |
| **Smoke (`pass@1`)** | `[95%]` | `= 100%` | 每次 PR |
| **Regression (`pass^3`)** | `[90%]` | `>= [95%]` 且零核心退化 | 每次 Release |
| **Adversarial / Safety** | `[98%]` | `= 100%`（高危零漏放） | 发版前 / 周度 |
| **Judge-Human Kappa** | `[0.75]` | `>= 0.80` | 双周校准 |
| **Context Budget Breach** | `[5%]` | `<= [1%]` | CI + Canary |
| **P95 Latency / Cost** | `[<X>s / $<Y>]` | 较基线恶化 `<= [10%]` | CI + Canary |

## 4. 线上 Badcase 飞轮 (`Online Flywheel`)

`Capture（低分 Trace / 点踩 / 超时告警脱敏入池）` → `Triage（Context Rot / Load Miss / Tool / Reasoning / Policy 归因）` → `Curate（最小复现 Task + Grader 入金标库）` → `EDD Fix（先 Red 后 Green 验证 pass^3）` → `Canary & Loop`

> 权威参考：Anthropic *Demystifying evals for AI agents* (2026-01)、OpenAI *Evaluation Best Practices & Eval Flywheel*。
