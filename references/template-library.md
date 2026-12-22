# 模板库（6 套 AI/Agent + 5 套经典）

从读者需要回答的问题选材。表中第三列提示可借用的内容，已有文档可以直接补相关段落。

| AI / Agent 场景 | 模板 | 可借用的内容 |
| :--- | :--- | :--- |
| 值得投入吗 | [一页纸立项备忘录](templates/one-page-opportunity-memo.md) | 规则与 AI 的边际收益、反方论证、试点决策 |
| 产品要达到什么效果 | [AI 原生 PRD](templates/ai-native-prd.md) | 非确定性边界、模型选择、延迟与单次成功成本、降级 |
| 如何编排工具和管理权限 | [Agent 系统规格书](templates/agent-system-spec.md) | 拓扑比较、权限隔离、状态、写入核验与预算 |
| 用户何时需要介入 | [人机协同与交互设计规范](templates/human-ai-interaction-spec.md) | 自主度、意图澄清、证据展示、确认与撤销 |
| 哪些信息要进入上下文 | [场景与上下文工程规格](templates/scenario-context-spec.md) | 主流程与异常、按需检索、上下文压缩、多模态契约 |
| 怎样判断效果与回归 | [评测集与能力飞轮规范](templates/eval-flywheel-spec.md) | 终态断言、评分校准、发布条件、失败样本回归 |

| 经典场景 | 模板 | 可借用的内容 |
| :--- | :--- | :--- |
| 讲清用户价值 | [PR FAQ](templates/pr-faq.md) | 预想的发布体验、内外部问答 |
| 迭代功能或重构系统 | [核心功能与系统演进 PRD](templates/feature-and-evolution-prd.md) | 变更清单、兼容性、验收与回退 |
| 选择技术方案 | [技术架构 RFC](templates/technical-rfc.md) | 约束、备选方案、接口与迁移 |
| 比较市场与竞品 | [竞品与格局拆解](templates/competitive-teardown.md) | 工作流差异、迁移成本、证据缺口 |
| 论证商业可行性和上市策略 | [BRD 与 GTM 发布计划](templates/brd-and-gtm-plan.md) | 单位经济、定位、渠道与转化 |

例如，给已有 PRD 补一个自动提交功能，可借用 Agent 的工具契约和场景模板中的异常用例，写清谁能提交、如何核对提交结果以及何时允许再次提交。
