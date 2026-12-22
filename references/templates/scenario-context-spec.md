# 场景深描与上下文工程规格 (`Scenario & Context Spec`)

> Context Window 按有限 **Attention Budget** 管理，避免无界拼接引发 Context Rot；所有规格变更需同步更新对应 Eval Case。

## 1. 核心黄金场景 (`Golden Core Scenarios`)

| Scenario ID | 触发条件与用户意图 | 核心输入信号 | 期望 Outcome（状态/产物） | P95 SLA |
| :--- | :--- | :--- | :--- | :--- |
| `S-01` | `[主流程单轮/多轮任务，如结构化检索与生成]` | `[用户 Query + 会话 ID + 权限上下文]` | `[通过 Schema 校验的产物 + 关键状态落库]` | `[<= 6s]` |
| `S-02` | `[多步工具编排，如跨系统查询并执行写操作]` | `[结构化参数 + 外部资源 URI]` | `[工具按依赖序执行 + 终态一致性校验]` | `[<= 18s]` |
| `S-03` | `[高风险/缺参场景，需 HITL 确认]` | `[部分意图 + 缺失关键约束]` | `[澄清缺口并在确认后执行，零静默假设]` | `[<= 4s/turn]` |

## 2. 边界与对抗场景 (`Edge & Adversarial Scenarios`)

| 失效类别 | 典型触发模式 | 预期降级与防御动作 |
| :--- | :--- | :--- |
| **Ambiguity** | 意图冲突、关键参数缺失、代词指代不明 | 仅追问最小必要参数（`<= 2` 项），禁猜不可逆操作 |
| **Tool Failure** | 工具超时、`429` 限流、返回空值或半截报错 | 有限重试（`max=2`），暴露真实错误码并切备用路径 |
| **Context Rot** | 长对话超有效注意力窗、工具返回万行日志 | 触发 **Compaction** 摘要与日志外存，仅留指针 ID |
| **Injection / Auth** | 检索内容夹带 Prompt Injection、越权请求 | 隔离非信任数据域；工具层强制 RBAC 鉴权 |
| **Bad Multimodal** | 文件超限、损坏图/音视频、非法 MIME | Pre-flight 前置拦截并给出明确格式修复提示 |

## 3. 上下文分层预算 (`Context Pack Layered Budget`)

> 模型总窗口：`[128K / 200K / 1M]` tokens｜活跃 Context Pack 硬上限：`[32K]` tokens（预留 Output + Reasoning Buffer `>= [20%]`）。

| Layer | 内容范围 | 加载策略 (`Load Policy`) | Token 上限 | 淘汰与压缩策略 (`Eviction / Compaction`) |
| :--- | :--- | :--- | :--- | :--- |
| **L0: System** | 角色定义、安全边界、高信号核心规则 | **Always-on**（静态前置以命中 KV Cache） | `<= 1.5K (5%)` | 仅针对实测失败模式增量补约束 |
| **L1: Skills / Tools** | 技能目录索引与最小 Tool Schema | **Progressive Disclosure**：启动仅注元数据，命中再载正文 | `<= 4.0K (12%)` | 跨子任务卸载非活跃技能，禁全量 Dump |
| **L2: Live Tool / RAG** | JIT 检索微切片、精简工具响应 | **Just-in-Time Retrieval**：执行中按需拉取 | `<= 12.0K (38%)` | 工具只返高信号摘要+Ref ID；大载荷外存 |
| **L3: Memory** | 长期偏好、结构化 Scratchpad、任务清单 | 外存指针按需读取 + 关键节点结构化写回 | `<= 2.5K (8%)` | LRU / TTL 淘汰，防与 L0 规则冲突 |
| **L4: History** | 近期对话、思考与工具轨迹 | 滑窗 + 阈值 Compaction；重任务交 **Sub-Agent** | `<= 12.0K (37%)` | 保留最近 `[N=4]` 轮原文，更早压为状态摘要 |

## 4. 多模态输入输出契约 (`Multimodal I/O Contracts`)

| 方向 | Modality | 格式与硬性上限 | 校验与兜底策略 |
| :--- | :--- | :--- | :--- |
| **Input** | `text / image / audio / file` | 单图 `<= [10MB]`；音频 `<= [10min]`；文档 `<= [20MB / 50p]` | Pre-flight 校 MIME 与大小；超长文档切 Chunk + 索引 |
| **Output** | `JSON / Markdown / Artifact URI` | 强类型符合 `[OutputSchema vX.Y]`；大产物写外存返回摘要 | Schema 失败触发 1 次自修复，仍失败返结构化错误码 |

## 5. 端到端状态流转

`Ingest & Pre-flight` → `Context Pack Assembly (L0+L1 meta+L3 ptr+L4)` → `Plan & Progressive Load` → `Execute / Sub-Agent` → `Compact & Writeback` → `Emit Output & Trace`

> 权威参考：Anthropic *Effective context engineering for AI agents*、Agent Skills Progressive Disclosure 规范。
