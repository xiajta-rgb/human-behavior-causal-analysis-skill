# 研究与项目阅读地图

本地图记录本 Skill 借鉴的公开计算项目、论文和书籍。它是选读索引，不是心理学理论的排名，也不表示本 Skill 的整合框架已经经过验证。外部资料核对日期：2026-11-27。只总结与分析流程有关的观点，不复制软件代码或书籍正文。

## 计算认知架构与开源项目

### ACT-R

- [ACT-R 官方研究站](https://act-r.psy.cmu.edu/)：把 ACT-R 介绍为模拟和理解人类认知的计算认知架构，并汇集研究、模型和软件资料。
- **借鉴方式：**用明确的表示与处理步骤，提醒分析者把“看见线索、提取信息、形成目标、选择行动、得到结果”拆开。
- **边界：**ACT-R 是有具体假设的架构，不是对每个真实个体的直接读心工具。个案中未观察到的模块活动只能作为候选机制。

### Soar

- [Soar 官方网站](https://soar.eecs.umich.edu/)；[Soar 开源代码仓库](https://github.com/SoarGroup/Soar)：用于建立具有智能行为的系统的通用认知架构。
- Laird, J. E. (2012). [*The Soar Cognitive Architecture*](https://mitpress.mit.edu/9780262122962/the-soar-cognitive-architecture/). MIT Press.
- **借鉴方式：**学习如何把目标、决策、知识和学习写成可追踪的过程，而不是只用人格标签描述结果。
- **边界：**Soar 的目标是计算架构与智能系统研究；借用其建模方式不等于证明人类心理与某一 AI 架构完全相同。

### pyactr 与可执行认知模型

- [pyactr 仓库](https://github.com/jakdot/pyactr)：Python ACT-R 建模项目，提供模型教程与示例；仓库标注 GPL-3.0 许可。
- Brasoveanu, A. & Dotlačil, J. (2020). [*Computational Cognitive Modeling and Linguistic Theory*](https://doi.org/10.1007/978-3-030-31846-8). Springer, open access.
- **借鉴方式：**用小型可执行模型训练“假设必须写成可运行的规则和预测”的习惯。
- **边界：**本项目没有复制 pyactr 代码，也不要求用户安装它。若未来引入代码，必须另行遵守其许可证并做相应归属。

## 行为与动机研究

### COM-B 与行为改变轮

- Michie, S., van Stralen, M. M., & West, R. (2011). [“The behaviour change wheel: A new method for characterising and designing behaviour change interventions.”](https://doi.org/10.1186/1748-5908-6-42) *Implementation Science*, 6, 42. Open access.
- **借鉴方式：**用能力、机会、动机三类互相作用的条件检查一个特定行为；该模型明确包含身体/心理能力、物理/社会机会以及反思性/自动动机。
- **边界：**COM-B 面向行为分析和干预设计，不能单凭一个分类表确认个体的因果机制。

### 习惯、情境与目标

- Wood, W. & Rünger, D. (2016). [“Psychology of Habit.”](https://doi.org/10.1146/annurev-psych-122414-033417) *Annual Review of Psychology*, 67, 289–314.
- **借鉴方式：**检查重复行为与稳定情境线索的联系，并允许习惯和有意识的目标追求共同影响行动。
- **边界：**该文是综述，不是一个能替代个案证据的万能习惯测验；重复频率不能单独证明意图或价值认同。

### 自动与审慎处理

- Evans, J. St. B. T. & Stanovich, K. E. (2013). [“Dual-Process Theories of Higher Cognition: Advancing the Debate.”](https://doi.org/10.1177/1745691612460685) *Perspectives on Psychological Science*, 8(3), 223–241.
- Keren, G. & Schul, Y. (2009). [“Two Is Not Always Better Than One: A Critical Evaluation of Two-System Theories.”](https://doi.org/10.1111/j.1745-6924.2009.01164.x) *Perspectives on Psychological Science*, 4(6).
- **借鉴方式：**当自动反应和审慎计划可能共同作用时，明确描述机制和预测。
- **边界：**不同双加工理论并不完全相同，且其概念与证据受到批评；本 Skill 因此优先记录觉察、意图、控制、速度和负荷等具体维度，不把所有行为硬分为两套系统。

### 目标调节与行动计划

- Deci, E. L. & Ryan, R. M. (2000). [“The ‘What’ and ‘Why’ of Goal Pursuits: Human Needs and the Self-Determination of Behavior.”](https://doi.org/10.1207/S15327965PLI1104_01) *Psychological Inquiry*, 11(4), 227–268.
- Gollwitzer, P. M. & Sheeran, P. (2006). [“Implementation Intentions and Goal Achievement: A Meta-analysis of Effects and Processes.”](https://doi.org/10.1016/S0065-2601(06)38002-1) *Advances in Experimental Social Psychology*, 38, 69–119.
- **借鉴方式：**把自主、胜任、关系联结作为可询问的候选需要；在目标已选且可行时，用“如果出现线索 X，那么先做动作 Y”的计划处理执行落差。
- **边界：**这些理论或研究不能说明某个人“真正想要什么”。群体层面的平均结果也不保证单个计划适合具体情境。

## 建议阅读顺序

1. 先看 COM-B 原文，建立能力、机会与动机的条件检查。
2. 读 Wood 与 Rünger 的习惯综述，再对照双加工理论的支持与批评，避免“重复即有意”或“自动即非理性”的跳跃。
3. 看 ACT-R、Soar 和 pyactr 示例，练习把一个机制写成可观察步骤；不要将架构直接套到个案。
4. 用自我决定理论与 if–then 计划研究补充目标质量和执行过程。
5. 回到个案证据：每个采用的镜头都必须产生可区分的预测，否则删去它。
