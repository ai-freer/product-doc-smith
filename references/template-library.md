# 模板库与组合路由（6 新 + 5 经典）

不要一次性套满 11 份模板。按**当前最关键的未知问题**挑选 1 份主骨架 + 按需挂载 1–2 份专项模块：

| 当前任务 | 推荐主模板 | 按需叠加模块 |
| :--- | :--- | :--- |
| 早期想法拍板、验证值不值得做 AI | [一页纸立项备忘录](templates/one-page-opportunity-memo.md) | 确定立项后再进 `AI-Native PRD` |
| 定义完整的 AI 产品或新版本 | [AI 原生 PRD](templates/ai-native-prd.md) | + `human-ai-interaction-spec`（有交互）+ `eval-flywheel-spec`（要上线） |
| 设计单/多 Agent、工具编排与记忆 | [Agent 系统规格书](templates/agent-system-spec.md) | + `scenario-context-spec`（控上下文预算）+ `eval-flywheel-spec` |
| 重点打磨人机协作、审批与人探体验 | [人机协同与人探交互设计规范](templates/human-ai-interaction-spec.md) | + `scenario-context-spec`（定义黄金/边界场景） |
| 设计长上下文、Skill 按需加载或 RAG | [场景深描与上下文工程规格](templates/scenario-context-spec.md) | + `agent-system-spec` |
| 建立评测集、上线门禁或 Badcase 飞轮 | [评测集与能力飞轮规范](templates/eval-flywheel-spec.md) | — |
| 外部视角对齐、讲清用户价值 | [PR FAQ](templates/pr-faq.md) | — |
| 传统功能迭代 / 系统重构演进 | [核心功能与系统演进 PRD](templates/feature-and-evolution-prd.md) | 若含 AI 环节，局部并入 `Model Routing` 与 `Fallback` 表 |
| 系统架构与接口选型 | [技术架构 RFC](templates/technical-rfc.md) | 若为 Agent 后端，叠加 `agent-system-spec` 第 4–5 节 |
| 市场与竞品分析 | [竞品与格局拆解](templates/competitive-teardown.md) | — |
| 商业论证与上市策略 | [BRD 与 GTM 发布计划](templates/brd-and-gtm-plan.md) | — |

## 裁剪原则

- **单页文档就写单页**：早期讨论不必套完整 `PRD`，直接用 `one-page-opportunity-memo.md`。
- **允许跨模板抽章节**：比如传统 `feature-and-evolution-prd.md` 里只加一个小能力用 LLM，只抽 `ai-native-prd.md` 的第 2/3/5 节嵌入即可，不必拆成两份冗余文档。
- **标明证据等级**：一手实测、外部文档引用、团队假设三者必须在文中可区分（推荐 `[实测]` / `[来源: ...]` / `[假设: 待验证]`）。
