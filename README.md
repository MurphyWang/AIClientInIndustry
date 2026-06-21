# AIClientInIndustry

私募公司 opencode（sst/opencode）全公司 rollout 的完整规划与执行材料。

## 背景

- **场景**：私募公司全员使用 opencode desktop，以非编码场景为主
- **数据敏感度**：低敏感
- **现状**：零星个人自用 AI 工具（影子 AI），无统一策略
- **目标**：CTO 满意 + 全员满意

## 文件清单

| 文件 | 内容 |
|------|------|
| `opencode-rollout-mindmap.md` | 思维导图（Mermaid + Markdown 大纲，12 个一级分支，可直接转 Markmap/XMind） |
| `opencode-rollout-workpackages.md` | 24 个工作包（Agent 任务卡）的契约定义 + 依赖 DAG（v2，含审计修正） |
| `opencode-rollout-timeline.md` | 工期估算（乐观/中性/悲观）+ Mermaid 甘特图 + 关键路径分析 |
| `opencode-rollout-agent-cards.md` | 24 张可执行 Agent 任务卡全量（8 字段契约，含 WP05 示范卡 + agent 执行指令模板） |

## 如何使用

1. **看全局** → `opencode-rollout-mindmap.md`（粘到 https://markmap.js.org/repl 渲染交互式脑图）
2. **看计划** → `opencode-rollout-workpackages.md`（24 个工作包 + 依赖图）
3. **看时间** → `opencode-rollout-timeline.md`（甘特 + 关键路径）
4. **执行** → `opencode-rollout-agent-cards.md`（每张卡可独立丢给 agent 执行）

## 方法论依据

本规划对照了企业 AI adoption 与变更管理的行业研究，详见各文件末尾的参考来源，主要包括：
- McKinsey《金融业 Gen AI 规模化经验》
- Mendo / Applied-AI / Stanford 的企业 AI adoption playbook
- Forcepoint 影子 AI 治理研究
- opencode 官方企业部署文档（SSO / Private AI Gateway）

## 关键路径

决定整体 rollout 时长的依赖链（中性约 6 周）：

```
WP03 影子AI盘点 → WP08 ROI → WP14a 看板骨架 → WP21 变更管理 → WP22 中层赋能 → WP20 运营
```
