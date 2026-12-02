# KAMCHIU｜广告出价算法工程师

3 年工作经验 · 香港科技大学电子工程硕士 · 中山大学本科

我做**广告出价与转化响应建模**，关注 pCVR 发生偏移、转化反馈尚未回传时，怎样在预算与 CPA 约束下做出价决策。我的公开研究用可复现的模拟实验比较条件生成模型、简单反馈与控制策略，衡量它们对转化、投放成本和约束违约的实际影响。

Advertising algorithms engineer focused on conversion response modeling, budget- and CPA-constrained bidding, and reproducible evaluation.

## 从这里开始

| 想了解什么 | 推荐入口 |
| --- | --- |
| 30 秒了解研究问题与结论 | [TrajectoryLab 中文介绍](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/README.zh-CN.md) |
| 3 分钟核对核心结果 | [确认结果、对照与适用边界](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-findings.md) |
| 本地运行、预期输出与复现限制 | [CPU 回放指南](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/reproduce.md) |
| 生成模型怎么实现、为何没有直接带来更好决策 | [Flow 实现](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/src/trajectorylab/bidding_generative_learning.py) · [复核与机制诊断](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-generative-findings.md) |
| 问题、假设和对照如何逐步演进 | [14 阶段研究记录](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-research-journal.md) |

## 代表项目 · [TrajectoryLab](https://github.com/KAMCHIU-LAB/trajectory-lab)

基于公开 AuctionNet 构建的独立研究。公开仓库覆盖模型实现、控制策略、实验设计与结果复核，重点包括：

- **拆开预测与控制**：在同一响应模型下比较出价规则，检查转化、预算消耗与 CPA 违约的取舍。
- **实现条件生成模型**：用 Flow Matching 联合采样不同候选动作的响应，比较分布决策、点预测和简单反馈。
- **建立证据链**：冻结比较方案，在新模拟市场按市场配对统计；保留失败实验、停止规则和来源哈希。

**局部确认结果**：pCVR 高估 50% 时，3 个冻结响应模型在 24 个新模拟市场相对冻结反馈基线，CPA 惩罚 score **+17.6%**、转化 **+8.4%**、CPA 违约频率 **−24.8 个百分点**。

以上是自定义固定对手模拟器中的场景结论。低估场景仍有不足；Flow 相对强对照的额外决策价值尚未确认。完整记录区分开发集发现与独立确认，不将模拟提升解释为线上收益。

### 近期研究：延迟反馈与决策价值

将研究延伸到尚未回传的转化：建立事件级回传边界，在同一控制器下比较后验补回与简单基线，并用相同轨迹区分估计误差和决策收益。独立 24 市场确认的 score 增益为 **+1.21%**，未达预设 **+3%** 实用门槛；长延迟、高估场景仍有退化。后续 12 个控制配置均未通过晋级门槛，保留停止决定与失败分析。

[延迟反馈结果与边界](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-findings.md) · [控制策略对照](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-delayed-strategy-findings.md)

## 独立研究与工程实践

[美股与全球指数投资研究](https://github.com/KAMCHIU-LAB/us-market-index-research)比较长期指数策略、美国与全球宽基、股息与动量风格，以及高估值下的十年实际回报。研究附 Python 脚本、可复算结果和数据出处。

Stock Monitor 涵盖多市场数据接入、数据质量检查、规则分析与结构化终端报告。项目记录了各项评分能支持的判断和适用样本。[Stock Monitor](https://github.com/KAMCHIU-LAB/Stock_Monitor) · [数据质量说明](https://github.com/KAMCHIU-LAB/Stock_Monitor/blob/main/AUDIT.md)

[工作流、Skill 与提示词资源库](toolkit/README.md) 收录学习文档、实验设计和 Agent 交接等可复用模板与样例。

## 技术与交流

Python · PyTorch · SQL · Flow Matching · RTB / oCPX · 预算与 CPA 约束优化 · 仿真与实验设计

欢迎通过 [项目 Issue](https://github.com/KAMCHIU-LAB/trajectory-lab/issues) 交流出价建模、实验设计和复现问题。

公开研究使用公开来源与独立实现，不含雇主代码、业务数据或内部系统；方法来源、实验边界及 AI 编程辅助说明见项目文档。
