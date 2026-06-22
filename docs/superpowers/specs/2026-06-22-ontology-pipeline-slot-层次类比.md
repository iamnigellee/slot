# ontology × pipeline × slot · 层次类比(地图 → 路线 → 开车)

> 厘清三者关系的一份短 note。配套图见 `slot-类比栈-地图到开车.html`。
> 日期:2026-06-22

---

## 一句话

> **Ontology 是地图,pipeline 元模型是画在地图上的路线,slot 是真把这趟车开完的司机。**

- **Ontology**:有哪些东西、怎么连(可能性空间,本身不指路)。
- **pipeline 元模型**:在地图上画好的行程(带岔路/并行/绕行/备胎)。
- **slot**:把路线真开完——能中途停、能续、过路费只交一次。

---

## 1. Ontology ↔ pipeline:词典/语法 与 造句

Ontology 的四种概念类型,1:1 落到 pipeline 节点字段:

| Ontology 概念 | 回答 | pipeline 里就是 |
|---|---|---|
| Entity 实体 | 是什么东西 | Dossier 里流动的产物/批次实体(`output.deliverable`/`input.requires`) |
| Action 动作 | 做什么 | 节点 `capability` + `role.action` |
| Resource 资源 | 用什么 | pipeline `Resource` + `tool`(Connector) |
| Constraint 约束 | 守什么规则 | `gate.eval`/`precondition`/Policy |

概念间的关系也一一对应:

| Ontology 关系 | pipeline 体现 |
|---|---|
| `produces`(Action→Entity) | 节点执行 → `output` 写实体进 Dossier |
| `requires`(Action→Entity) | `input.requires` |
| `uses`(Action→Resource) | `input.uses_resource`/`tool` |
| `applies_to`(Constraint→…) | `gate`/`precondition` 门控节点 |

**看穿它的一句话:**
```
一个 pipeline 节点 =
  「某角色(Actor)用某能力(Action)对某些实体(Entity)、
    占用某资源(Resource)、在某约束(Constraint)下,产出新实体」
  ── 每个名词都是一个 ontology 概念。
```
所以 **pipeline 是 ontology 的"造句",ontology 是 pipeline 的"词典 + 语法"**。节点的每个字段都打在 ontology 概念上(类型系统)。

**闭环:切片是被 pipeline 派生的**
```
数字员工在 pipeline 里当哪些节点的 owner
  → 这些节点引用的 Entity/Action/Resource/Constraint 概念取并集
  = 这个数字员工的 Ontology 切片(认知边界)
```
要干哪些活 → 决定要懂哪些概念。切片不是手工划的,是从 pipeline 角色分工派生的。

---

## 2. 层次类比栈

| 类比 | 概念/构件 | 面 | 职责一句话 |
|---|---|---|---|
| 🗺️ 地图 | **Ontology** | 语义面 | 有哪些东西、怎么连(不指路) |
| 🧭 路线规划 | **pipeline 元模型** | 定义面 | 画好的行程(岔路/并行/绕行/备胎),事先画好 |
| 🔍 实时找路(可选) | **AI 编排 Orchestrator** | —— | 没有预制路线时按意图现算一条 |
| 🚚 开这趟车 | **slot 待办/信号/动作账** | 控制面 | 真开完:停-续-不重复收费 |
| 📦 车上的货 | **Dossier** | 数据面 | 产物是什么、流到哪 |
| 🔊 导航说人话 | **harness 组装** | 跨层 | 切片+技能+记忆拼成 prompt,让 Model 看懂这段路 |

---

## 3. 三个关键区别(别混)

1. **地图 ≠ 路线**:地图(Ontology)是所有可能;路线(pipeline)是选定的走法(带分支)。地图不指路,路线才指路。
2. **预制路线 ≠ 实时找路**:pipeline 事先画死(成熟业务,稳);Orchestrator 现算(新场景)。产出都是"带分支的路线",一个画好、一个现算。
3. **规划 ≠ 实际开**:路线画好只是计划;slot 待办才是真开的这一趟——会堵车(等资源)、中途停车(挂起)、熄火重启(恢复),过路费只交一次。

---

## 4. 四个面(这次讨论补出的总框架)

```
语义面  Ontology              ── 有哪些东西、怎么连(地图)
定义面  pipeline 元模型        ── 应该怎么走(路线)
控制面  待办/信号/动作账        ── 跑到哪了、稳不稳(开车)
数据面  Dossier               ── 产物是什么、流到哪(货)
```
四面各有唯一职责,互不越界。ndot 的病就是把它们糊在一起;slot×pipeline×ontology 把四面分干净了。

---

## 5. 一个请求穿过全栈 ——「每周费用汇总,中途遇大额需审批」

| 面 | 发生什么 |
|---|---|
| 语义面 地图 | 地图上有 [费用/汇总/审批/金额阈值] 概念和关系 |
| 定义面 路线 | pipeline 选定"汇总路线",中途有"金额>阈值→审批"岔路 |
| 控制面 开车 | 立待办开车;到审批岔路停车睡两天,主管批了再续 |
| 数据面 货 | 汇总产物写进 Dossier;发卡/发汇总走动作账只一次 |
| 跨层 导航 | 全程把财务切片+Skill+记忆注入,让 Model 看懂这段路 |

---

## 一句话总括

**Ontology 是地图,pipeline 是地图上画好的行程(含岔路与备胎),slot 是真把这趟车开完、还能停-续-不重复收费的司机。** 路线是预先画的(不是每次现找),开车跑稳是另一层(slot)。四面分清:语义(地图)/定义(路线)/控制(开车)/数据(货)。
