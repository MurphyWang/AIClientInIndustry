# opencode Rollout — 工作包图 v2（Agent 任务卡 × 24）

> **v2 变更说明（相对 v1）**
> 基于 McKinsey 金融业 GenAI 经验、Mendo/Applied-AI/Stanford 企业 AI adoption playbook、Forcepoint 影子 AI 治理研究的对照审计：
>
> - 🆕 **新增 4 个工作包**（堵住 4 个行业反复验证的失败缺口）：
>   - WP21 组织级变更管理（adoption 死亡缺口）
>   - WP22 中层管理者赋能（被忽略的最大阻力/助力层）
>   - WP23 业务价值证明（不只是采用率，要业务结果）
>   - WP24 opencode 升级/供应商路径（开源 release 快 + 自托管网关决策）
> - 🔧 **修正 3 处依赖错误**：
>   - WP07 AUP 从 T1 前移到 T0（治理先于推广）
>   - WP14 看板拆为骨架（T1）+ 完善（T2），且成为 WP15/16/17/21 前置
>   - WP13 workshop 补依赖 WP12（靠 champion 去 deliver）
>
> 契约铁律不变：**没有「下游消费者」的产出不做；没有「输入」的 agent 必跑偏；「边界-不做」防越界。**

---

## 0. 工作包总览（24 个）

| ID   | 工作包 | 类型 | 波次 | 下游消费者 |
|------|--------|------|------|-----------|
| WP01 | 角色画像字典 | 信息建模 | T0 | WP05,06,09,13,15,21,22 |
| WP02 | opencode 能力与配置基线 | 技术 | T0 | WP05,06,18,24 |
| WP03 | 影子 AI 盘点与迁移路线 | 现状摸底 | T0 | WP08,15,19,21 |
| WP04 | 数据分级与出域路径 | 合规 | T0 | WP05,07,08,19 |
| WP07 | AUP 政策与签署流程 🔧前移 | 法务文档 | **T0** | WP09,19,21 |
| WP05 | 角色×场景卡矩阵 ⭐ | 内容 | T1 | WP06,09,10,13,17,23 |
| WP06 | 标准化配置包 | 技术 | T1 | 全员使用 |
| WP08 | ROI 与成本模型 | 财务测算 | T1 | CTO/CFO、kickoff、WP21 |
| WP14a | 度量埋点+看板骨架 🔧拆分 | 技术 | **T1** | WP14b,15,18,21 |
| WP21 | 组织级变更管理 🆕 | 变更管理 | T1 | 全员 adoption |
| WP09 | 培训课程体系 ⭐ | 内容 | T2 | WP11,12,13 |
| WP10 | 反面案例库 | 内容 | T2 | WP12,13,16,17 |
| WP11 | 新人 onboarding 模块 | 内容 | T2 | 新员工 |
| WP12 | champion 进阶营 | 内容 | T2 | WP13,17 |
| WP13 | 分角色 workshop 包 🔧补依赖 | 内容 | T2 | 各部门 rollout |
| WP14b | 看板完善+业务指标 🔧拆分 | 技术 | T2 | CTO、WP20,23 |
| WP15 | 采用率运营 playbook | 运营 | T2 | rollout 执行 |
| WP16 | Helpdesk+SLA+FAQ | 运营 | T3 | 全员支持 |
| WP17 | 内部 showcase 内容生产 | 运营 | T3 | 采用率 |
| WP18 | 风险与应急手册 | 风险 | T3 | CTO、应急 |
| WP19 | 法务与合同 | 法务 | T3 | CTO、采购 |
| WP22 | 中层管理者赋能 🆕 | 变更管理 | T3 | 中层、团队 adoption |
| WP23 | 业务价值证明 🆕 | 价值测量 | T3 | CTO、续约、WP20 |
| WP24 | opencode 升级/供应商路径 🆕 | 技术 | T3 | 长期可控性 |
| WP20 | 持续运营节奏 | 运营 | T4 | 长期 |

---

## 1. 依赖关系 DAG v2（Mermaid）

> 关键修复：WP07 前移到 T0；WP14 拆为 a/b；WP13→WP12 依赖；新增 WP21/22/23/24。

```mermaid
graph LR
    subgraph T0[T0 - 基石 可立即并行]
        WP01[WP01 角色画像]
        WP02[WP02 能力基线]
        WP03[WP03 影子AI盘点]
        WP04[WP04 数据分级]
        WP07[WP07 AUP政策 🔧前移]
    end

    subgraph T1[T1 - 依赖 T0]
        WP05[WP05 场景卡矩阵 ⭐]
        WP06[WP06 配置包]
        WP08[WP08 ROI模型]
        WP14a[WP14a 看板骨架 🔧]
        WP21[WP21 变更管理 🆕]
    end

    subgraph T2[T2 - 依赖 T1]
        WP09[WP09 培训体系 ⭐]
        WP10[WP10 反面案例]
        WP11[WP11 onboarding]
        WP12[WP12 champion营]
        WP13[WP13 workshop包 🔧]
        WP14b[WP14b 看板完善 🔧]
        WP15[WP15 运营playbook]
    end

    subgraph T3[T3 - 依赖 T2]
        WP16[WP16 Helpdesk]
        WP17[WP17 showcase]
        WP18[WP18 应急手册]
        WP19[WP19 法务合同]
        WP22[WP22 中层赋能 🆕]
        WP23[WP23 业务价值证明 🆕]
        WP24[WP24 升级供应商路径 🆕]
    end

    subgraph T4[T4 - 持续]
        WP20[WP20 运营节奏]
    end

    WP01 --> WP05
    WP01 --> WP21
    WP01 --> WP22
    WP01 --> WP13
    WP02 --> WP05
    WP02 --> WP06
    WP02 --> WP18
    WP02 --> WP24
    WP04 --> WP05
    WP04 --> WP07
    WP04 --> WP08
    WP04 --> WP19
    WP07 --> WP09
    WP07 --> WP21
    WP07 --> WP19
    WP03 --> WP08
    WP03 --> WP15
    WP03 --> WP19
    WP03 --> WP21
    WP05 --> WP06
    WP05 --> WP09
    WP05 --> WP10
    WP05 --> WP13
    WP05 --> WP17
    WP05 --> WP14b
    WP05 --> WP23
    WP08 --> WP21
    WP08 --> WP14a
    WP08 --> WP15
    WP14a --> WP15
    WP14a --> WP16
    WP14a --> WP17
    WP14a --> WP18
    WP14a --> WP21
    WP14a --> WP14b
    WP21 --> WP15
    WP21 --> WP22
    WP09 --> WP11
    WP09 --> WP12
    WP09 --> WP13
    WP10 --> WP12
    WP10 --> WP13
    WP10 --> WP16
    WP10 --> WP17
    WP12 --> WP13
    WP12 --> WP17
    WP14b --> WP23
    WP16 --> WP20
    WP17 --> WP20
    WP22 --> WP20
    WP23 --> WP20
    WP24 --> WP20

    classDef t0 fill:#e8f5e9,stroke:#2e7d32
    classDef t1 fill:#fff3e0,stroke:#ef6c00
    classDef t2 fill:#e3f2fd,stroke:#1565c0
    classDef t3 fill:#fce4ec,stroke:#c62828
    classDef t4 fill:#f3e5f5,stroke:#6a1b9a
    class WP01,WP02,WP03,WP04,WP07 t0
    class WP05,WP06,WP08,WP14a,WP21 t1
    class WP09,WP10,WP11,WP12,WP13,WP14b,WP15 t2
    class WP16,WP17,WP18,WP19,WP22,WP23,WP24 t3
    class WP20 t4
```

**波次说明**：
- **T0（基石，~第 1 周）**：5 个工作包全部可并行（含前移的 WP07）。
- **T1（构建，~第 2-3 周）**：5 个。新增的 WP21 变更管理和 WP14a 看板骨架都要在这里启动。
- **T2（内容+度量完善，~第 3-5 周）**：7 个。非编码用户满意度主战场。
- **T3（保障+长期支柱，~第 5-7 周）**：7 个。新增的 3 个长期支柱（WP22/23/24）在此完成。
- **T4（持续，第 7 周起）**：长期运营循环。

---

## 2. 工作包契约卡

> 每张卡 8 字段：目标 / 输入 / 边界-做 / 边界-不做 / 产出物 / 验收标准 / 下游消费者 / 依赖。
> 🆕 = v2 新增；🔧 = v2 修改。

---

### WP01 · 角色画像字典

- **目标**：产出公司全员各角色的标准化画像，作为后续所有内容的地基
- **输入**：组织架构、各部门职责说明、HR 岗位描述、与各部门负责人的访谈纪要
- **边界-做**：定义 8-12 个角色群组；每个角色记录职责/日常工具/典型痛点/技能水平/对 AI 的接受度
- **边界-不做**：不做具体场景设计（WP05）；不评估技术可行性（WP02）
- **产出物**：`role-personas.md`，每角色一节，含字段模板
- **验收标准**：≥8 角色；每角色经该部门负责人确认；含「技能水平」和「AI 接受度」标签
- **下游消费者**：WP05 场景卡、WP09 培训、WP13 workshop、WP15 运营、WP21 变更管理、WP22 中层赋能
- **依赖**：无（T0）

---

### WP02 · opencode 能力与配置基线

- **目标**：把 opencode desktop 的能力和推荐配置写成事实清单
- **输入**：opencode 官方文档（含 [Enterprise SSO/Private AI Gateway 文档](https://open-code.ai/en/docs/enterprise)）、当前 release notes、公司网络/认证环境说明
- **边界-做**：列出 desktop 可用功能（chat/agents/工具/MCP）、Windows+Mac 差异、推荐默认设置、已验证能用的模型列表、企业 SSO/网关接入方式
- **边界-不做**：不做最终部署决策（IT 决策）；不写安装脚本（运维写）；不做升级路径规划（WP24）
- **产出物**：`opencode-capability-baseline.md` + `recommended-config.json`
- **验收标准**：功能清单与官方文档交叉验证；含「本环境可用性」标注；IT 技术审过
- **下游消费者**：WP05 场景卡、WP06 配置包、WP18 应急手册、WP24 升级路径
- **依赖**：无（T0）

---

### WP03 · 影子 AI 盘点与迁移路线

- **目标**：摸清公司里谁在偷偷用什么 AI 工具，并给出统一收编路线
- **输入**：匿名问卷设计、IT 费用报销记录（找订阅痕迹）、各部门 informally 了解
- **边界-做**：统计现有工具/人数/月花费；分类（个人订阅/团队订阅/免费）；迁移到 opencode 的路径；可砍掉的订阅清单
- **边界-不做**：不执行砍订阅（采购执行）；不点名（匿名统计）
- **产出物**：`shadow-ai-inventory.md`（含费用表）+ `migration-roadmap.md`
- **验收标准**：覆盖 ≥80% 可查的付费订阅；迁移路线每条有 owner；费用测算可复核
- **下游消费者**：WP08 ROI 模型、WP15 运营、WP19 法务、WP21 变更管理
- **依赖**：无（T0）

---

### WP04 · 数据分级与出域路径

- **目标**：确认低敏感基线，并明确哪些数据能进 opencode、哪些不能、走哪条路径
- **输入**：policy v1、数据资产清单、监管要求、与合规/安全负责人确认
- **边界-做**：定义 3-4 级数据分类；每级标注「能否进 opencode / 需脱敏 / 禁止」；标注模型出域路径
- **边界-不做**：不改 policy v1（高层定）；不做技术实现（WP06）
- **产出物**：`data-classification-matrix.md`
- **验收标准**：合规负责人签字；每个数据类型有明确归属；非技术岗能看懂
- **下游消费者**：WP05 场景卡、WP07 AUP、WP08 ROI、WP19 法务
- **依赖**：无（T0）

---

### WP07 · AUP 政策与签署流程 🔧（T1→T0）

- **目标**：产出全员签署版的可接受使用政策
- **输入**：policy v1、WP04 数据分级、行业 AUP 模板参考、监管要求
- **边界-做**：政策正文、签署流程 SOP、常见违规情形示例、Q&A
- **边界-不做**：不做法务终审（法务做）；不产培训内容（WP09）
- **产出物**：`aup-policy.md`（可签署）+ `signing-sop.md` + `aup-faq.md`
- **验收标准**：法务签字通过；非技术岗可读懂；有签署闭环设计
- **下游消费者**：全员签署、WP09 培训、WP19 法务、WP21 变更管理
- **依赖**：WP04（T0）

> **v2 修正理由**：McKinsey 金融业经验明确——governance 必须先于大规模推广。AUP 是培训/签署的前置，不能等到 T1。

---

### WP05 · 角色×场景卡矩阵 ⭐核心

- **目标**：为每个角色产出 5-10 个高价值 opencode 使用场景卡
- **输入**：WP01 角色画像、WP02 能力清单、WP04 数据分级、各部门真实工作样本
- **边界-做**：每张卡 = 场景名 + 触发时机 + 示例 prompt + 期望产出 + 省时估算 + 数据合规注意
- **边界-不做**：不产培训课件（WP09）；不建 prompt 模板库（WP06）
- **产出物**：`scenario-cards.md`，矩阵结构（角色 × 场景）
- **验收标准**：≥8 角色 × 每角色 ≥5 卡；每卡省时估算可量化；每卡标注数据合规等级
- **下游消费者**：WP06 配置包、WP09 培训、WP10 案例、WP13 workshop、WP14b 看板、WP17 showcase、WP23 价值证明
- **依赖**：WP01, WP02, WP04（T1）

---

### WP06 · 标准化配置包

- **目标**：产出一键导入的 opencode 配置，让所有人开箱即用且合规
- **输入**：WP02 能力基线、WP05 场景卡（提取高频 prompt 模式）、WP04 合规要求
- **边界-做**：统一 system prompt、规则文件（rules）、快捷指令、agents 定义、MCP 配置模板
- **边界-不做**：不做部署自动化（运维做）；不写培训文档（WP09）
- **产出物**：`opencode-config-pack/` 目录（含 config.json、rules.md、agents/、snippets/）
- **验收标准**：新装机器导入后默认设置即合规；含中英文 prompt 模板；IT 技术验证通过
- **下游消费者**：全员开箱使用、WP13 workshop
- **依赖**：WP02, WP05（T1）

---

### WP08 · ROI 与成本模型

- **目标**：产出可向 CTO/CFO 汇报的 ROI 测算
- **输入**：HR 人数（分角色）+ 时薪、WP03 订阅清单、API 定价、培训+运营成本估算、行业 ROI 呟基准
- **边界-做**：成本测算、节省估算、回本周期、敏感性分析（乐观/中性/悲观）
- **边界-不做**：不做预算决策（人定）；不评技术可行性
- **产出物**：`roi-model.xlsx`（动态）+ `roi-executive-summary.md`（一页）+ `assumptions.md`
- **验收标准**：能当场回答「投多少/省多少/几月回本/最坏情况」；假设全部可追溯
- **下游消费者**：CTO/CFO 决策、kickoff 叙事、WP14a 看板、WP15 运营、WP21 变更管理
- **依赖**：WP03, WP04（T1）

---

### WP14a · 度量埋点 + 看板骨架 🔧（v1 拆分前半）

- **目标**：从第一天就能采集数据，给 CTO 一个能用的看板骨架
- **输入**：WP08 ROI 假设、opencode 可采集的遥测字段、现有 BI 工具
- **边界-做**：定义核心指标（采用漏斗/人均会话/成本/满意度）、埋点方案、看板原型 v0（先跑起来）、周/月汇报模板
- **边界-不做**：不设 KPI 目标值（治理委员会定）；不做最终 BI 实施（数据团队做）；不覆盖业务结果指标（WP23/14b）
- **产出物**：`metrics-definition-v1.md` + `instrumentation-spec.md` + `cto-dashboard-mockup.md` + `reporting-cadence.md`
- **验收标准**：每个指标有定义+数据源+采集方式；看板原型 CTO 认可；rollout 第一天即可采集
- **下游消费者**：WP14b 完善、WP15 运营、WP16/17/18/21
- **依赖**：WP08（T1）

> **v2 修正理由**：「第一天就埋点」是我自己写的原则，却没在 DAG 里体现。把度量拆成两阶段——T1 先把骨架和埋点跑起来（不能等），T2 再补业务指标。

---

### WP21 · 组织级变更管理 🆕

- **目标**：把 rollout 当作变更项目而非技术项目来管理（堵住 adoption 死亡缺口）
- **输入**：WP01 角色画像、WP03 影子 AI 现状、WP07 AUP、WP08 ROI 叙事、WP14a 看板、公司沟通渠道与组织文化
- **边界-做**：变更管理计划（ADKAR/Kotter 八步法择一）、stakeholder 地图与影响力矩阵、沟通计划（分受众/分阶段的信息）、阻力预判与应对剧本、adoption 北极星指标与里程碑、与 HR/内部沟通的协作机制
- **边界-不做**：不替代运营执行（WP15 做）；不做中层培训内容（WP22）；不设奖金金额（管理层定）
- **产出物**：`change-management-plan.md` + `stakeholder-map.md` + `communication-plan.md` + `resistance-playbook.md` + `adoption-milestones.md`
- **验收标准**：有明确的变更方法论引用；stakeholder 地图覆盖高管/中层/一线三层；沟通计划分阶段（启动/试点/规模化/固化）；含阻力应对 ≥5 种典型场景
- **下游消费者**：WP15 运营、WP22 中层赋能、全员 adoption、CTO 看板叙事
- **依赖**：WP01, WP03, WP07, WP08, WP14a（T1）

> **v2 新增理由**：Mendo playbook 原话——"Most enterprises have a GenAI deployment plan, almost none have a change management plan. That gap is where adoption dies." v1 把变更动作碎片化塞进 WP15，没有独立 Owner，这是头号风险。

---

### WP09 · 培训课程体系 ⭐核心

- **目标**：产出分层的培训课程（非技术用户重头）
- **输入**：WP05 场景卡、WP07 AUP、opencode 操作手册、公司培训基础设施
- **边界-做**：4 个模块——AI 素养 / prompt 工程 / 工具操作 / 数据安全；每模块含目标+大纲+时长+前后测
- **边界-不做**：不做具体某次培训的排期（HR/PMO 做）；不产 showcase（WP17）
- **产出物**：`training-curriculum.md` + `module-*/` 各模块课件大纲 + 测题库
- **验收标准**：4 模块齐全；含中英文；每模块有可量化的学习目标；总时长 ≤4 小时（分层可选）
- **下游消费者**：WP11 onboarding、WP12 champion 营、WP13 workshop
- **依赖**：WP05, WP07（T2）

---

### WP10 · 反面案例库（翻车集锦）

- **目标**：收集 AI 误用的真实/拟真案例，培养批判性使用
- **输入**：公开的 AI 翻车案例、WP05 场景卡（推导可能的误用）、行业事故、合规警示
- **边界-做**：每案例 = 情境 + 错误用法 + 后果 + 正确做法 + 教训
- **边界-不做**：不点名公司内具体人（脱敏）；不做警示培训排期（WP09/13）
- **产出物**：`anti-patterns.md`，按严重度分级
- **验收标准**：≥15 案例；覆盖幻觉/数据泄露/过度依赖/合规违规；有「正确做法」对照
- **下游消费者**：WP12 champion、WP13 workshop、WP16 Helpdesk、WP17 showcase
- **依赖**：WP05（T2）

---

### WP11 · 新人 onboarding 模块

- **目标**：让新员工入职即能上手 opencode
- **输入**：WP09 培训体系（精简版）、WP07 AUP、WP06 配置包
- **边界-做**：30/60/90 分钟版 onboarding 流程、必读清单、自测题、首次使用 checklist
- **边界-不做**：不做通用入职流程（HR 做）；不覆盖老员工（WP13 workshop）
- **产出物**：`newcomer-onboarding.md` + `first-use-checklist.md`
- **验收标准**：新员工独立完成首日 setup；自测通过率 ≥90%；含中英文
- **下游消费者**：新员工、HR onboarding 流程
- **依赖**：WP09（T2）

---

### WP12 · champion 进阶营

- **目标**：培养每部门的 champion/ambassador
- **输入**：WP09 培训体系（进阶版）、WP10 反面案例、WP05 场景卡
- **边界-做**：champion 选拔标准、进阶课程、答疑话术、内部推广工具包
- **边界-不做**：不指定具体 champion 人选（部门定）；不做绩效挂钩（HR 定）
- **产出物**：`champion-program.md` + `champion-toolkit/`（答疑模板/推广素材）
- **验收标准**：每部门 ≥1 champion；进阶课程 ≥2 小时；含答疑 SOP
- **下游消费者**：WP13 workshop、WP17 showcase
- **依赖**：WP09, WP10（T2）

---

### WP13 · 分角色 workshop 包 🔧（补依赖 WP12）

- **目标**：为每个角色群定制可执行的 workshop
- **输入**：WP05 场景卡、WP09 培训体系、WP10 反面案例、**WP12 champion**（靠 champion 去 deliver）、各部门时间约束
- **边界-做**：每角色一个 90 分钟 workshop 设计：议程/prompt 实操/分组练习/带走清单
- **边界-不做**：不做全公司统一培训（WP09）；不排期（部门定）
- **产出物**：`workshop-<role>.md` × N（每角色一份）
- **验收标准**：≥8 角色各一份；每份含可现场跑的 prompt 演练；含省时测算反馈表
- **下游消费者**：各部门 rollout、WP17 showcase
- **依赖**：WP05, WP09, WP10, **WP12**（T2）

> **v2 修正理由**：workshop 实际靠 champion 去 deliver，没 champion 营就跑不起来。补 WP12 依赖。

---

### WP14b · 看板完善 + 业务指标 🔧（v1 拆分后半）

- **目标**：在看板骨架上补齐场景分布、部门渗透、业务结果钩子
- **输入**：WP14a 骨架、WP05 场景卡（定义场景标签）、试点期真实数据
- **边界-做**：补场景分布/部门渗透看板；为 WP23 业务价值证明预留数据接口；定义预警阈值
- **边界-不做**：不重复 WP14a 已做的核心指标
- **产出物**：`metrics-definition-v2.md` + `dashboard-v2-mockup.md` + `alert-thresholds.md`
- **验收标准**：看板能下钻到角色/部门/场景；含预警阈值；与 WP23 数据接口对齐
- **下游消费者**：WP23 价值证明、WP20 运营节奏、CTO 看板
- **依赖**：WP14a, WP05（T2）

---

### WP15 · 采用率运营 playbook

- **目标**：把 rollout 的推广动作做成可执行 playbook
- **输入**：WP03 迁移路线、WP08 ROI、WP14a 度量、**WP21 变更管理计划**、公司沟通渠道
- **边界-做**：kickoff 发布会设计、试点方案（1-2 部门×4 周）、激励计划、office hour、阻力管理
- **边界-不做**：不执行 kickoff（PMO 执行）；不设奖金金额（管理层定）；不重复变更管理计划（WP21）
- **产出物**：`adoption-playbook.md` + `pilot-plan.md` + `incentive-design.md`
- **验收标准**：试点有明确进入/退出标准；激励方案与度量挂钩；含阻力应对剧本
- **下游消费者**：rollout 执行、WP20 运营
- **依赖**：WP03, WP08, WP14a, WP21（T2）

---

### WP16 · Helpdesk 工单流程 + SLA + FAQ 知识库

- **目标**：让全员出问题时有人帮
- **输入**：WP09 培训（常见问题来源）、WP10 反面案例、WP14a 度量（高频痛点）、现有 Helpdesk 系统、IT 人力
- **边界-做**：工单分类与路由、SLA 定义、FAQ 知识库结构、升级路径
- **边界-不做**：不接管 IT 全部工单系统（仅 opencode 专项）；不做一线值守排班（Helpdesk 定）
- **产出物**：`helpdesk-sla.md` + `faq-kb-structure.md` + `ticket-routing.md`
- **验收标准**：SLA 分级（紧急/常规）；FAQ ≥30 条且可搜索；升级路径清晰
- **下游消费者**：全员支持、WP20 运营
- **依赖**：WP09, WP10, WP14a（T3）

---

### WP17 · 内部 showcase 内容生产

- **目标**：持续生产「真实省时案例」内容维持热度
- **输入**：WP05 场景卡、WP10 反面案例、WP12 champion、WP14a 试点数据、各部门投稿
- **边界-做**：newsletter 模板、午餐分享议程、短视频脚本模板、案例征集机制
- **边界-不做**：不做强制投稿（自愿）；不点名批评（WP10 已脱敏）
- **产出物**：`showcase-templates/` + `newsletter-issue-template.md` + `lunch-learn-agenda.md`
- **验收标准**：≥3 种内容形态模板；含征集+审核+发布 SOP；首期内容已备好
- **下游消费者**：采用率维持、WP20 运营
- **依赖**：WP05, WP10, WP12, WP14a（T3）

---

### WP18 · 风险与应急手册

- **目标**：让 CTO 对「最坏情况」心里有底
- **输入**：WP02 能力（故障模式）、WP07 AUP（违规应对）、WP14a 度量（预警阈值）、监管要求
- **边界-做**：风险登记册（技术/业务/数据/声誉/合规）、每风险的触发条件+影响+应对+责任人
- **边界-不做**：不做合规自检（合规做）；不买保险（采购做）
- **产出物**：`risk-register.md` + `incident-response-runbook.md`
- **验收标准**：覆盖 5 类风险；每风险有可执行的 runbook；含「模型全停」应急方案
- **下游消费者**：CTO、应急响应、治理委员会
- **依赖**：WP02, WP07, WP14a（T3）

---

### WP19 · 法务与合同

- **目标**：把供应商合同和 IP 责任理清
- **输入**：WP04 数据分级、WP07 AUP、各模型供应商合同/DPA、知识产权法规
- **边界-做**：供应商 DPA/SLA 核对清单、生成物 IP 归属说明、保密覆盖确认、责任界定备忘录
- **边界-不做**：不谈判合同条款（法务/采购谈）；不做最终签署（授权人签）
- **产出物**：`vendor-dpa-checklist.md` + `ip-ownership-memo.md` + `liability-matrix.md`
- **验收标准**：每个在用模型供应商有 DPA 核对；IP 归属明确；法务签字
- **下游消费者**：CTO、采购、合规留痕
- **依赖**：WP04, WP07（T3）

---

### WP22 · 中层管理者赋能 🆕

- **目标**：武装中层管理者——他们是 adoption 的最大阻力或最大助力
- **输入**：WP01 角色画像（中层视角）、WP21 变更管理（阻力分析）、WP09 培训（基础层）、WP14a 度量
- **边界-做**：中层专项简报（如何带团队用 AI/如何识别阻力/如何给时间/如何不对抗）、manager toolkit（1:1 谈话模板/团队 rituals 设计/绩效语言建议）、中层圆桌议程、常见恐惧答疑（替代工作/质量下滑/责任归属）
- **边界-不做**：不替 HR 定绩效考核标准（HR 定）；不做一线培训（WP09/13）；不指名哪些中层抗拒
- **产出物**：`manager-briefing.md` + `manager-toolkit/`（谈话模板/rituals/FAQ）+ `manager-roundtable-agenda.md`
- **验收标准**：覆盖「如何带团队用」「如何识别阻力」「如何回应『AI 会取代我』」三类核心恐惧；含可复用的 1:1 谈话模板；经 ≥3 位中层试讲反馈
- **下游消费者**：中层管理者、团队 adoption、WP20 运营
- **依赖**：WP01, WP09, WP14a, WP21（T3）

> **v2 新增理由**：Applied-AI/Stanford playbook 都强调中层是 adoption 的瓶颈或催化剂——他们决定团队是否真用、是否给时间、是否公开支持。v1 只覆盖高管（buy-in）和 champion，漏了中间这层。

---

### WP23 · 业务价值证明 🆕

- **目标**：证明 opencode 带来真实业务结果，不只是采用率
- **输入**：WP05 场景卡（定义每个场景的预期业务价值）、WP14a/14b 看板、试点期定量+定性数据、各部门 KPI
- **边界-做**：业务结果指标框架（每个高价值场景定义 before/after 可测指标）、案例研究模板（情境/介入/结果/可复制性）、定量抽样测量（选 5-10 个场景做计时对照）、定性访谈集、对外/对上汇报素材
- **边界-不做**：不做 ROI 财务模型（WP08 做，这里供数给 WP08）；不设 KPI 目标值（治理委员会定）
- **产出物**：`business-outcome-framework.md` + `case-study-<scenario>.md` × N + `value-evidence-report.md`
- **验收标准**：≥5 个场景有 before/after 定量数据；≥10 个定性案例；每个案例含可复制性评级；能支撑续约/扩张决策
- **下游消费者**：CTO/董事会汇报、续约决策、WP20 运营、对外 PR（可选）
- **依赖**：WP05, WP14b（T3）

> **v2 新增理由**：McKinsey 和 Stanford playbook 都强调——只看采用率是 pilot purgatory 的典型症状。要证明 business outcomes（业务流程周期缩短、错误率下降、交付质量提升）才能跳出试点陷阱、支撑续约和扩张。v1 的 WP14 只有采用/成本指标，缺业务结果证据收集。

---

### WP24 · opencode 升级 / 供应商路径 🆕

- **目标**：管理开源工具的快速迭代和供应商依赖，保持长期可控
- **输入**：WP02 能力基线、opencode release 节奏与 changelog、公司依赖锁定政策、自托管 AI 网关可行性（[Enterprise 文档](https://open-code.ai/en/docs/enterprise)）
- **边界-做**：版本策略（LTS 锁定 vs 跟进节奏）、升级测试流程（回归测试清单）、模型供应商退出/中断应对、自托管 Private AI Gateway vs 直连供应商的决策框架、fork/分叉风险预案、社区贡献策略（要不要回馈上游）
- **边界-不做**：不替代运维执行升级（运维做）；不谈判供应商合同（WP19）
- **产出物**：`versioning-strategy.md` + `upgrade-test-checklist.md` + `supplier-exit-plan.md` + `gateway-decision-framework.md`
- **验收标准**：有明确的版本锁定策略；每次升级有可执行回归清单；含「主模型供应商中断」的 30 天应急路径；gateway 决策有量化权衡
- **下游消费者**：CTO、IT/运维、WP20 运营节奏
- **依赖**：WP02（T3）

> **v2 新增理由**：opencode 是开源、release 快，但 v1 把升级塞进 WP02 一笔带过。搜索确认 opencode 有企业 SSO + Private AI Gateway——这意味着有真实的部署架构决策（自托管网关 vs 直连），且伴随供应商锁定风险。这是 CTO 最在意的「可控性」落到实处的部分。

---

### WP20 · 持续运营节奏

- **目标**：rollout 不是一次性事件，建立长期运营循环
- **输入**：WP14a/14b 看板、WP16 Helpdesk 数据、WP17 showcase 反馈、WP22 中层反馈、WP23 价值证据、WP24 升级动态、opencode 社区动态
- **边界-做**：双周 review 议程、月度报告模板、成本监控告警阈值、社区联动机制（issue/release 跟进）、定义「rollout 何时算成功」的毕业标准
- **边界-不做**：不做具体某次 review 的召集（PMO 做）；不设预算（管理层定）
- **产出物**：`operations-rhythm.md` + `monthly-report-template.md` + `cost-alerting.md` + `graduation-criteria.md`
- **验收标准**：运营节奏写入日历；告警阈值可配置；毕业标准量化（如 MAU≥70%、NPS≥40、业务价值案例≥20）
- **下游消费者**：长期运营、治理委员会、CTO
- **依赖**：WP14b, WP16, WP17, WP22, WP23, WP24（T4）

---

## 3. v2 vs v1 变更摘要

| 变更 | 类型 | 理由 |
|------|------|------|
| WP07 AUP | 🔧 T1→T0 | McKinsey: governance 必须先于大规模推广 |
| WP14 | 🔧 拆为 14a(T1)+14b(T2) | 「第一天埋点」原则要在 DAG 体现 |
| WP13 | 🔧 补依赖 WP12 | workshop 靠 champion deliver |
| WP21 变更管理 | 🆕 新增 | adoption 死亡缺口，需独立 Owner |
| WP22 中层赋能 | 🆕 新增 | 中层是 adoption 最大变量 |
| WP23 业务价值证明 | 🆕 新增 | 只看采用率会陷 pilot purgatory |
| WP24 升级/供应商路径 | 🆕 新增 | CTO 在意的可控性落地 |

## 4. 执行建议（更新）

1. **第一周 T0 并行启动 5 个**：WP01-04 + WP07（AUP 前移了）。其中 WP07 现在要跟 WP04 数据分级并行，数据分级出结论后 AUP 才能定稿。
2. **T1 新增两个要尽早**：WP21 变更管理和 WP14a 看板骨架。它们是 adoption 和 CTO 满意度的双地基。
3. **T2 七个是主战场**，但要注意 WP13 现在 gate 在 WP12——没有 champion 营，workshop 跑不起来。
4. **T3 新增三个长期支柱**（WP22/23/24）是 v1 完全没有的，决定 rollout 能否从「试点成功」走到「全公司固化」。

---

## 参考来源

- [Change Management for AI Adoption: The Enterprise Playbook — Mendo](https://mendo.cloud/blog-de-mendo/change-management-for-ai-adoption-the-enterprise-playbook)
- [AI Adoption & Enablement: A Practitioner's Playbook — Applied AI](https://www.applied-ai.com/briefings/ai-adoption-enablement-playbook/)
- [The Enterprise AI Playbook — Stanford Digital Economy Lab (Pereira, Graylin & Brynjolfsson)](https://digitaleconomy.stanford.edu/app/uploads/2026/03/EnterpriseAIPlaybook_PereiraGraylinBrynjolfsson.pdf)
- [One Year In: Lessons Learned in Scaling Up Generative AI for Financial Services — McKinsey](https://www.mckinsey.com/industries/financial-services/our-insights/banking-matters/one-year-in-lessons-learned-in-scaling-up-generative-ai-for-financial-services)
- [What Is Shadow AI? Detection, Risks and Governance — Forcepoint](https://www.forcepoint.com/blog/insights/what-is-shadow-ai)
- [Enterprise: SSO, Private AI Gateway — OpenCode Docs](https://open-code.ai/en/docs/enterprise)
