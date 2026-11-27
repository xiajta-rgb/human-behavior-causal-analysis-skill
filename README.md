# Human Behavior Causal Analysis & Self-Evolution

一个面向 Hermes Agent 的可选 Skill：从具体行为出发，建立可检验的因果解释，并设计由现实反馈验证的改变路径。它用于分析，不替代心理咨询、诊断或危机服务。

## 安装

将仓库添加为技能源并安装：

```text
hermes skills tap add xiajta-rgb/human-behavior-causal-analysis-skill
hermes skills install xiajta-rgb/human-behavior-causal-analysis-skill/human-behavior-causal-analysis
```

也可以直接安装单个 Skill：

```text
hermes skills install xiajta-rgb/human-behavior-causal-analysis-skill/skills/human-behavior-causal-analysis
```

安装后在新会话中使用。若要在当前会话立即加载，请显式使用 Hermes 支持的 `--now` 选项。

## 项目结构

```text
skills/human-behavior-causal-analysis/
├── SKILL.md
├── examples/
├── references/
└── templates/
```

## 方法概览

现实条件 → 心理生成 → 行为实现 → 结果与体验 → 学习与演化 → 下一轮行为。

这是可回溯、可并行的因果分析框架，不是僵化问卷或线性心理流程。分析要区分事实、当事人的主观报告、推断与待验证假设；结果由行为与环境共同产生；同一行为可以由不同机制导致。条件允许时，先比较竞争性解释，再寻找能够区分它们的证据和预测。

自主演化指人在现实约束内观察、质疑并调整自己的心理机制、行为策略和环境条件。它不是保证改变成功，也不把所有结果归咎于个人。

## 内容

- `skills/human-behavior-causal-analysis/SKILL.md`：触发条件、操作流程、边界和质量检验。
- `skills/human-behavior-causal-analysis/references/`：因果模型、理论镜头、假设验证、自主演化、安全边界和研究阅读地图。
- `skills/human-behavior-causal-analysis/templates/`：案例分析与行为实验模板。
- `skills/human-behavior-causal-analysis/examples/`：个体行为与团队情境的多假设示例，均为虚构。

## 版本

当前版本：1.1.0。修订记录见 [CHANGELOG.md](CHANGELOG.md)。

## 理论与研究来源

研究和开源项目的选择理由、限制及阅读顺序见 [研究与项目阅读地图](skills/human-behavior-causal-analysis/references/research-reading-map.md)。实际分析镜头见 [认知与行为分析镜头](skills/human-behavior-causal-analysis/references/analysis-lenses.md)。本项目只整合这些来源中的分析启发，不声称它们共同构成已验证的统一理论。

## 贡献

请保留证据分级、多假设比较、环境与个体共同分析、可证伪预测和安全边界。新概念应标明其来源、适用范围和证据状态；文化传统可作为反思视角，但不能直接包装成实证心理学变量。

## 许可

MIT，见 [LICENSE](LICENSE)。
