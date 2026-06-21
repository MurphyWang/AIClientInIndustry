# opencode Rollout — 时间线、甘特与关键路径

> 基于 v2 的 24 个工作包和依赖 DAG，给出工期估算、甘特排程、关键路径分析。
> 所有工期是**乐观/中性/悲观**三档，建议按中性排期、按悲观备资源。
> 假设：1 个 rollout owner（你）+ 2-3 个兼职协作者（IT/HR/法务/业务代表）+ 每个工作包可丢给独立 agent。

---

## 1. 工期估算（按工作包）

| ID | 工作包 | 乐观 | 中性 | 悲观 | 主导方 | 备注 |
|----|--------|------|------|------|--------|------|
| WP01 | 角色画像字典 | 3d | 5d | 8d | owner+HR | 卡点：各部门访谈排期 |
| WP02 | opencode 能力基线 | 2d | 3d | 5d | owner+IT | 卡点：本环境验证 |
| WP03 | 影子 AI 盘点 | 4d | 6d | 10d | owner+IT | 卡点：问卷回收率 |
| WP04 | 数据分级 | 3d | 5d | 8d | 合规+安全 | 卡点：合规签字 |
| WP07 | AUP 政策 | 4d | 6d | 10d | 法务 | 卡点：法务终审（吃 WP04） |
| WP05 | 场景卡矩阵 ⭐ | 5d | 8d | 12d | owner+业务 | 卡点：每角色访谈 |
| WP06 | 配置包 | 2d | 3d | 5d | IT | 吃 WP05 产出 |
| WP08 | ROI 模型 | 2d | 3d | 5d | owner+财务 | 吃 WP03 |
| WP14a | 看板骨架 | 3d | 4d | 6d | owner+数据 | 要快，第一天埋点 |
| WP21 | 变更管理计划 | 4d | 6d | 9d | owner+HR | 新增，战略权重高 |
| WP09 | 培训课程体系 ⭐ | 4d | 6d | 9d | owner+HR | 吃 WP05/07 |
| WP10 | 反面案例库 | 2d | 3d | 5d | owner | 可半并行 |
| WP11 | 新人 onboarding | 1d | 2d | 3d | owner | 吃 WP09 |
| WP12 | champion 进阶营 | 2d | 3d | 5d | owner | 吃 WP09/10 |
| WP13 | workshop 包 ⭐ | 3d | 5d | 8d | owner+业务 | 吃 WP12，每角色一份 |
| WP14b | 看板完善 | 2d | 3d | 5d | owner+数据 | 吃 WP14a/05 |
| WP15 | 运营 playbook | 3d | 4d | 6d | owner | 吃 WP21/08/14a |
| WP16 | Helpdesk+FAQ | 2d | 3d | 5d | IT | 吃 WP09/10 |
| WP17 | showcase 内容 | 2d | 3d | 5d | owner | 吃 WP12 |
| WP18 | 应急手册 | 2d | 3d | 5d | owner+安全 | 吃 WP02/07/14a |
| WP19 | 法务合同 | 3d | 5d | 8d | 法务 | 吃 WP04/07 |
| WP22 | 中层赋能 | 3d | 5d | 8d | owner+HR | 新增，吃 WP21 |
| WP23 | 业务价值证明 | 3d | 5d | 8d | owner+业务 | 新增，吃试点数据 |
| WP24 | 升级/供应商路径 | 2d | 3d | 5d | owner+IT | 新增，吃 WP02 |
| WP20 | 持续运营节奏 | 2d | 3d | 5d | owner | T4，长期 |

> d = 工作日。中性排期下总工作量约 50-55 人日，但**并行后实际日历周期远小于之和**。

---

## 2. 甘特图（中性排期）

> 周起点 = T0 启动日。同一周内的多个工作包表示可并行。⭐ = 关键路径节点。

```mermaid
gantt
    title opencode Rollout 甘特图（中性排期）
    dateFormat YYYY-MM-DD
    axisFormat %m-%d

    section T0 基石
    WP01 角色画像 ⭐            :crit, wp01, 2026-06-22, 5d
    WP02 能力基线              :wp02, 2026-06-22, 3d
    WP03 影子AI盘点 ⭐         :crit, wp03, 2026-06-22, 6d
    WP04 数据分级 ⭐           :crit, wp04, 2026-06-22, 5d
    WP07 AUP政策 ⭐            :crit, wp07, after wp04, 6d

    section T1 构建
    WP05 场景卡矩阵 ⭐         :crit, wp05, after wp01, 8d
    WP06 配置包                :wp06, after wp05, 3d
    WP08 ROI模型               :wp08, after wp03, 3d
    WP14a 看板骨架 ⭐          :crit, wp14a, after wp08, 4d
    WP21 变更管理 ⭐           :crit, wp21, after wp14a, 6d

    section T2 内容+度量
    WP09 培训体系 ⭐           :crit, wp09, after wp05, 6d
    WP10 反面案例              :wp10, after wp05, 3d
    WP11 onboarding            :wp11, after wp09, 2d
    WP12 champion营            :wp12, after wp09, 3d
    WP13 workshop ⭐           :crit, wp13, after wp12, 5d
    WP14b 看板完善             :wp14b, after wp14a, 3d
    WP15 运营playbook          :wp15, after wp21, 4d

    section T3 保障+支柱
    WP16 Helpdesk              :wp16, after wp09, 3d
    WP17 showcase              :wp17, after wp12, 3d
    WP18 应急手册              :wp18, after wp14a, 3d
    WP19 法务合同              :wp19, after wp07, 5d
    WP22 中层赋能              :wp22, after wp21, 5d
    WP23 业务价值证明          :wp23, after wp14b, 5d
    WP24 升级供应商            :wp24, after wp02, 3d

    section T4 持续
    WP20 运营节奏              :wp20, after wp16, 3d
```

**中性排期下：约 7-8 周（~38 工作日）完成全部 24 个工作包，进入持续运营。**

---

## 3. 关键路径分析

### 3.1 什么是关键路径

关键路径 = **最长的依赖链**，它决定整个项目的最短完成时间。关键路径上的任何工作包延期，整个 rollout 就延期。非关键路径上的工作包有 slack（浮动时间），延期不致命。

### 3.2 本项目的关键路径

逐条回溯每个 T4 工作包的最长前置链，找出最长那条：

```
候选关键链（从 WP20 倒推）：
  链A: WP20 ← WP16 ← WP09 ← WP05 ← WP01              = 5+8+6+3+3 = 25d（+WP20 自己）
  链B: WP20 ← WP23 ← WP14b ← WP14a ← WP08 ← WP03    = 6+3+3+4+3+6 = 25d（+WP20 自己）
  链C: WP20 ← WP17 ← WP12 ← WP09 ← WP05 ← WP01      = 5+8+6+3+3+3 = 28d ⬅ 最长
  链D: WP20 ← WP22 ← WP21 ← WP14a ← WP08 ← WP03     = 5+6+6+4+3+6 = 30d ⬅⬅ 真正最长
```

**关键路径（中性）= 链 D：**
```
WP03(6d) → WP08(3d) → WP14a(4d) → WP21(6d) → WP22(5d) → WP20(3d) = 27 工作日
```

加上各阶段交接缓冲（每阶段 1-2 天），**关键路径约 30-32 工作日 ≈ 6-7 周**。

### 3.3 关键路径上的工作包（必须重点保障）

| 优先级 | 工作包 | 为什么在关键路径上 | 保障措施 |
|--------|--------|-------------------|----------|
| 🔴 P0 | **WP03 影子 AI 盘点** | 起点之一，问卷回收慢 | 第 1 天就发问卷，给 2 周回收期 |
| 🔴 P0 | **WP08 ROI 模型** | 喂给 WP14a 和 WP21 | 财务数据提前要齐 |
| 🔴 P0 | **WP14a 看板骨架** | CTO 满意度核心，多下游 | 第一天埋点，不等 |
| 🔴 P0 | **WP21 变更管理** | adoption 地基，喂 WP22 | HR 早介入 |
| 🟠 P1 | **WP22 中层赋能** | adoption 瓶颈/催化剂 | 中层名单早定 |
| 🟠 P1 | **WP01/WP05/WP09/WP13** | 另一条关键链（培训链） | 见 3.4 |

### 3.4 第二关键链（培训链，不可忽视）

```
WP01(5d) → WP05(8d) → WP09(6d) → WP12(3d) → WP13(5d) = 27 工作日
```

这条链虽比主关键路径短几天，但**它是全员满意度的命门**——workshop 跑不起来，adoption 就起不来。两条链几乎并行，**任何一条延期都会拖累整体**。

### 3.5 Slack 较大的工作包（可延后/降级）

| 工作包 | Slack | 处理建议 |
|--------|-------|----------|
| WP02 能力基线 | 大 | 可半并行于 WP01，早做完早解脱 |
| WP06 配置包 | 中 | 吃 WP05，但 WP05 完成后 2-3 天即可 |
| WP11 onboarding | 大 | 吃 WP09，但新员工不是天天来，可延后 |
| WP10 反面案例 | 中 | 可半并行于 WP09 |
| WP24 升级供应商 | 大 | 长期事务，不卡 rollout 启动 |
| WP19 法务合同 | 中 | 外部供应商谈判慢，可滞后启动 |

### 3.6 关键路径可视化

```mermaid
graph LR
    WP03[WP03 影子AI<br/>6d 🔴] --> WP08[WP08 ROI<br/>3d 🔴]
    WP08 --> WP14a[WP14a 看板骨架<br/>4d 🔴]
    WP14a --> WP21[WP21 变更管理<br/>6d 🔴]
    WP21 --> WP22[WP22 中层赋能<br/>5d 🟠]
    WP22 --> WP20[WP20 运营节奏<br/>3d]

    WP01[WP01 角色画像<br/>5d 🟠] --> WP05[WP05 场景卡<br/>8d 🟠]
    WP05 --> WP09[WP09 培训体系<br/>6d 🟠]
    WP09 --> WP12[WP12 champion<br/>3d 🟠]
    WP12 --> WP13[WP13 workshop<br/>5d 🟠]

    WP13 -.并入.-> WP20

    style WP03 fill:#ffcdd2,stroke:#c62828
    style WP08 fill:#ffcdd2,stroke:#c62828
    style WP14a fill:#ffcdd2,stroke:#c62828
    style WP21 fill:#ffcdd2,stroke:#c62828
    style WP22 fill:#ffe0b2,stroke:#ef6c00
    style WP01 fill:#ffe0b2,stroke:#ef6c00
    style WP05 fill:#ffe0b2,stroke:#ef6c00
    style WP09 fill:#ffe0b2,stroke:#ef6c00
    style WP12 fill:#ffe0b2,stroke:#ef6c00
    style WP13 fill:#ffe0b2,stroke:#ef6c00
```

🔴 = 主关键路径；🟠 = 培训副关键路径。

---

## 4. 给 CTO 的时间线叙事（一句话版）

> "用 7 周完成准备（T0-T3），第 8 周起进入试点+持续运营。决定整体进度的关键是 **影子 AI 盘点 → ROI → 看板 → 变更管理 → 中层赋能** 这条链（约 6 周），以及并行的 **角色画像 → 场景库 → 培训 → champion → workshop** 这条培训链。两条链并行推进，任何一条都不容有失。"

---

## 5. 风险与缓冲建议

1. **法务/合规签字（WP04/WP07/WP19）是典型外部卡点**——建议 T0 启动时就给法务发预警，预留 2 倍时间。
2. **问卷回收率（WP03）**——给激励（抽奖/小礼品），否则回收率低会拖垮关键路径。
3. **IT 环境验证（WP02）**——提前协调 IT 资源，避免排在关键路径上时等 IT 排期。
4. **试点期数据（WP23）**——业务价值证明依赖试点真实数据，所以试点启动时间不能晚于第 5 周。
5. **整体缓冲**——建议在关键路径末端预留 1 周浮余，吸收法务/问卷/IT 排期的不确定性。
