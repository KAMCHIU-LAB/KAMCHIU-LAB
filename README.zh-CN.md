# KAMCHIU

[English](README.md) · **简体中文**

**广告出价算法工程师** · 3 年工作经验

专业方向为转化响应建模、预算与单次转化成本（CPA）约束下的出价优化。工作涵盖拍卖回放、线上实验和模型部署。

香港科技大学 · 电子工程硕士 ｜ 中山大学 · 电子信息科学与技术学士

**项目直达**　[TrajectoryLab 广告出价研究](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/README.zh-CN.md) · [Obsidian AI 工作流](https://github.com/KAMCHIU-LAB/obsidian-ai-workflow) · [股票指数研究](https://github.com/KAMCHIU-LAB/equity-index-research) · [股票市场监测](https://github.com/KAMCHIU-LAB/equity-market-monitor/blob/main/README_zh.md)

## 代表研究

**[TrajectoryLab](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/README.zh-CN.md)** 研究转化率估计出现偏差、转化反馈延迟时，出价策略如何控制成本。在转化概率高估 50% 的固定对手仿真中，3 个冻结响应模型在 24 个新模拟市场上与冻结反馈基线对照，转化数提高 8.4%，CPA 违约频率下降 24.8 个百分点。[主要结果与适用范围](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/bidding-findings.md) · [CPU 回放说明](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/reproduce.md)

## 按主题浏览

| 方向 | 研究与实践 | 推荐入口 |
| --- | --- | --- |
| [广告出价算法](topics/ad-bidding/README.md) | 在可复现的拍卖仿真中研究转化响应估计、延迟反馈和约束出价。 | [TrajectoryLab 中文总览](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/README.zh-CN.md) · [广告研究笔记](topics/industry-insights/README.md#广告技术与研究) |
| [AI 工作流与业务交付](topics/solo-business/README.md) | 将原始材料整理成可核验的交付物。可看公开案例，也可在样例笔记库中试用审阅工具。 | [信息产品工作台案例](topics/solo-business/README.md#信息产品工作台) · [Obsidian 审阅样例](https://github.com/KAMCHIU-LAB/obsidian-ai-workflow) |
| [投资研究与市场监测](topics/investment/README.md) | 比较股票指数，检验标普风险信号，核对美股、A 股与港股的个股指标。 | [股票指数研究](https://github.com/KAMCHIU-LAB/equity-index-research) · [股票市场监测工具](https://github.com/KAMCHIU-LAB/equity-market-monitor/blob/main/README_zh.md) |

### 工具与阅读

[开发工具](topics/tools/README.md) · [本地模型路由](https://github.com/KAMCHIU-LAB/omx-claude-router) · [行业阅读笔记](topics/industry-insights/README.md)

## 主页架构

```mermaid
flowchart LR
    Visitor["GitHub 访问者"] --> Profile["中文或英文主页"]
    Profile --> Topics["主题导览与公开案例"]
    Profile --> Repos["代表性公开项目"]
    Topics --> Repos
    Topics --> Toolkit["工作流工具箱"]
    Repos --> Evidence["项目方法、复现步骤与结果"]
    Toolkit --> Example["已填写样例与复用模板"]
```

GitHub 渲染中英文 Markdown 主页，通过相对链接进入对应语言的主题导览与工具箱。各公开项目独立维护依赖、运行命令和产物。主页依赖 GitHub 的 Markdown 渲染，工具箱采用可公开的资料与虚构样例。[主题导览](topics/tools/README.md) · [工作流工具箱](toolkit/README.md)

## 技术与交流

Python · PyTorch · SQL · RTB / oCPX · 约束优化 · 仿真与实验设计

公开研究采用公开来源与独立实现，各项目文档说明方法来源和实验边界。出价建模、实验设计和复现问题可以发到 [TrajectoryLab Issues](https://github.com/KAMCHIU-LAB/trajectory-lab/issues)。
