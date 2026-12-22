# 人机协同与人探交互设计规范 (`Human-AI Interaction Spec`)

> 核心目标：**Calibrated Trust**（校准信任）、**Progressive Disclosure**（渐进披露）与 **Reversible Control**（可逆控制）。

## 1. 自主性光谱与任务映射 (`Autonomy Spectrum`)

| 等级 | 交互模式 | 典型场景 | 门禁与控制 | 行业标杆 |
| :--- | :--- | :--- | :--- | :--- |
| **L1 建议** | Copilot | 行内补全、润色、只读检索 | 人类主动 Accept / Dismiss | Cursor Tab |
| **L2 共创草稿** | Mixed-Initiative | 多文件重构、SQL / 大纲起草 | Plan / Diff 预览，行内编辑采纳 | Composer |
| **L3 门禁执行** | HITL Agent | Shell、写库、发信、提 PR | 载荷透明审批 + 回滚 | Claude Code / Codex |
| **L4 后台托管** | Async Autopilot | Issue 分诊、调研、修测 | 沙箱隔离、预算上限、终稿验收 | Linear / Antigravity |

- **升级 (`Escalation`)**：连续高采纳、沙箱可逆且目标明确时提示授权升档，**严禁静默提权**。
- **降级 (`Demotion`)**：低置信、不可逆操作（Delete / Deploy / Pay）或连续打断时，强制降回 `L2` / `L3`。

## 2. 意图澄清与人探交互 (`Intent Elicitation & Exploration`)

- **零审讯默认 (`Zero-Interrogation`)**：模糊输入直接先给上下文默认产出 + **Intent Chips**（受众/范围/格式可切换），不做问卷盘问。
- **高杠杆追问 (`High-Leverage Clarification`)**：仅在高代价歧义时暂停，每次最多抛 **1–3 个聚焦问题**并附 Smart Default Pills。
- **可预览计划与差异 (`Previewable Plans / Diffs`)**：批量变更前先出步骤清单或 Side-by-Side Diff，支持删改后再执行。

## 3. 推理与证据透明 (`Reasoning & Evidence Transparency`)

- **默认折叠态 (`Collapsed Focus`)**：主视图流式展示高层进度（如 `1. 查鉴权 → 2. 定位异常`），屏蔽裸 Token 刷屏。
- **按需展开链路 (`Expandable Trace & Citations`)**：点击展开 Tool Calls 与 **Inline Citations**，让用户核查依据而不被迫读日志。
- **可验证终稿 (`Verifiable Deliverable`)**：交付物自带 Git Diff、测试状态或来源锚点，支撑快速验收。

## 4. HITL 控制、纠偏与可逆保障 (`Control & Rollback`)

- **载荷透明门禁 (`Payload-Transparent Gates`)**：确认卡展示精确命令、目标文件、接收人或金额，禁用笼统的“允许继续”。
- **即时打断与纠偏 (`Interrupt & Inline Correction`)**：常驻 `Stop / Pause`；支持中途改写指令或局部 Diff 并从当前节点续跑。
- **快照回溯 (`Checkpoint Rewind & Undo`)**：保存 Checkpoint 支持回退分叉与一键 Undo；明确区分可逆、可补偿与不可逆操作。

## 5. 延迟体验、置信校准与信任修复 (`Latency & Trust Recovery`)

- **流式状态 (`Streaming States`)**：用动态 Step Checklist 替代静态 Spinner，将等待转为可预期进展。
- **置信校准 (`Uncertainty Signaling`)**：遵循 HAX G10（Scope when uncertain），对低置信或冲突信源做明显标记而非强行肯定。
- **无废话降级 (`Graceful Error Recovery`)**：禁用情绪化道歉，客观说明“已完成 / 阻塞点 / 状态影响”，直给 `[重试]` `[切工具]` `[人工接管]`。

> 权威参考：Google PAIR *People + AI Guidebook*、Microsoft *HAX Toolkit (18 Guidelines)*、*Shape of AI*。
