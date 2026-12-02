# KAMCHIU｜广告出价算法工程师

3 年工作经验 · 香港科技大学电子工程硕士 · 中山大学本科

**广告出价与转化响应建模**，关注 pCVR 发生偏移、转化反馈尚未回传时，怎样在预算与 CPA 约束下做出价决策。公开研究用可复现的模拟实验比较条件生成模型、简单反馈与控制策略，衡量它们对转化、投放成本和约束违约的实际影响。

Advertising algorithms engineer focused on conversion response modeling, budget- and CPA-constrained bidding, and reproducible evaluation.

## 代表项目 · [TrajectoryLab](https://github.com/KAMCHIU-LAB/trajectory-lab)

基于公开 AuctionNet 构建的独立研究。公开仓库覆盖模型实现、控制策略、实验设计与结果复核，重点包括：

- **拆开预测与控制**：在同一响应模型下比较出价规则，检查转化、预算消耗与 CPA 违约的取舍。
- **实现条件生成模型**：用 Flow Matching 联合采样不同候选动作的响应，比较分布决策、点预测和简单反馈。
- **建立证据链**：冻结比较方案，在新模拟市场按市场配对统计；保留失败实验、停止规则和来源哈希。

**局部确认结果**：pCVR 高估 50% 时，3 个冻结响应模型在 24 个新模拟市场相对冻结反馈基线，CPA 惩罚 score **+17.6%**、转化 **+8.4%**、CPA 违约频率 **−24.8 个百分点**。

以上是自定义固定对手模拟器中的场景结论。低估场景仍有不足；Flow 相对强对照的额外决策价值尚未确认。完整记录区分开发集发现与独立确认，不将模拟提升解释为线上收益。

[中文总览](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/README.zh-CN.md) · [主要结果与适用边界](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-findings.md) · [CPU 复现](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/reproduce.md)

### 延迟反馈与决策价值

将研究延伸到尚未回传的转化：建立事件级回传边界，在同一控制器下比较后验补回与简单基线，并用相同轨迹区分估计误差和决策收益。独立 24 市场确认的 score 增益为 **+1.21%**，未达预设 **+3%** 实用门槛；长延迟、高估场景仍有退化。后续 12 个控制配置均未通过晋级门槛，保留停止决定与失败分析。

[延迟反馈结果与边界](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-findings.md) · [控制策略对照](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-strategy-findings.md)

## 其他项目

| 方向 | 入口 |
| --- | --- |
| 指数投资研究 | [美股与全球指数投资研究](https://github.com/KAMCHIU-LAB/us-market-index-research)。长期配置、因子与估值回测、标普信用风险专题和相关监测工具从这里开始。 |
| AI 编辑工作流 | [三平台图文编辑工作流](https://github.com/KAMCHIU-LAB/wechat-editorial-workflow)。从选题、查证、审校到公众号草稿和小红书、抖音图文交付，附可离线运行的演示。 |
| 可复用资源 | [工具箱](toolkit/README.md)。收录实验设计、Agent 交接与学习模板。 |

## 技术与交流

Python · PyTorch · SQL · Flow Matching · RTB / oCPX · 预算与 CPA 约束优化 · 仿真与实验设计

欢迎通过 [项目 Issue](https://github.com/KAMCHIU-LAB/trajectory-lab/issues) 交流出价建模、实验设计和复现问题。

公开研究使用公开来源与独立实现，不含雇主代码、业务数据或内部系统；方法来源、实验边界及 AI 编程辅助说明见项目文档。
