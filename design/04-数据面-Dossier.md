# D4 · 数据面设计 · Dossier

> 把现行 spec §7 + pipeline 结合 §4.2 落地为 **Dossier single/multi schema + 读写契约 + 与控制面的接缝**。
> 数据面 = 车上的货:产物黑板。节点不直连,只跟 Dossier 读写(黑板式解耦)。
> 日期:2026-06-23 · 设计文档级。

---

## 0. 范围与铁律

**范围**:Dossier single/multi schema、批次台账结构、`persist`/`requires` 读写契约、就绪判定与待办的接缝、资源当前态存储。
**不含**:控制面就绪真相(那由待办状态表达,D1)、行业档案字段内容(方案层)。

**铁律(现行 spec §7 / 结合 §3)**:**Dossier 只存产物,不承担控制面。** 就绪真相由待办状态表达,Dossier 只答"产物有没有"。三面分清,不重蹈 ndot"Dossier 既当产物又当就绪账本"的覆辙。

---

## 1. Dossier schema

### 1.1 主表

```sql
create table dossier (
  id         uuid primary key default gen_random_uuid(),
  tenant_id  uuid not null,
  root_id    uuid not null,        -- 对应一个流程实例(= task.root_id,一棵任务树共享一个 Dossier)
  mode       text not null,        -- 'single' | 'multi'
  schema_ref text,                 -- 指向 pipeline.dossier 定义(D2 §8)
  data       jsonb not null default '{}', -- single:整箱字段;multi:批次级汇总字段
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index dossier_root on dossier (root_id);
```

- **single**(一单一档,如维修报修单):产物全写进 `data`。
- **multi**(批次台账,如新建项目多楼栋多工序):批次级字段写 `data`,每实体一行 `dossier_entity`。

### 1.2 批次实体子表(multi)

```sql
create table dossier_entity (
  id          uuid primary key default gen_random_uuid(),
  dossier_id  uuid not null references dossier(id),
  entity_type text not null,       -- 楼栋/楼层/工序…(本体 Entity 概念,D3 concept_ref)
  entity_key  text not null,       -- 业务标识,如 '3号楼-5层-防水'
  data        jsonb not null default '{}', -- 该实体的产物字段
  measure     jsonb,               -- ★计量(工程量/数量/进度…)
  qc_status   text,                -- ★质检状态:pending | pass | fail
  updated_at  timestamptz not null default now(),
  unique (dossier_id, entity_type, entity_key)
);
create index dossier_entity_lookup on dossier_entity (dossier_id, entity_type);
```

> `measure` + `qc_status` 是 multi 台账每实体必带的两维(现行 spec §7"每实体带计量+质检")。质检结果(如隐蔽验收)更新对应实体的 `qc_status`。

---

## 2. 读写契约

### 2.1 写(节点完成 → persist)

按 D2 节点的 `output.persist.dossier_fields` + `output.dossier_op`:

```
persist(task, node, output):
  if dossier.mode == 'single':
     UPDATE dossier SET data = data || output.fields, updated_at=now() WHERE root_id=task.root_id
  else:  # multi
     if node.output.dossier_op == 'create':
        INSERT INTO dossier_entity(dossier_id, entity_type, entity_key, data, measure, qc_status) ...
     elif node.output.dossier_op == 'update':
        UPDATE dossier_entity SET data=data||fields, measure=..., qc_status=..., updated_at=now()
          WHERE dossier_id=? AND entity_type=? AND entity_key=?
```

> 落盘是对外动作,**走动作账**(D1 §3.3,`action_type=write_memory`/落产物),崩溃重试不重不丢。写完投"内部唤醒"信号(D1)。

### 2.2 读(下游就绪判定)

```
ready?(task_down):
  reqs = task_down.node.input.requires        # 需要的概念集
  if mode==single:  所有 req 概念在 dossier.data 里有对应字段?
  else (multi):     所有 req 概念在 dossier_entity 里有对应实体产物?
  join==all:        跨多支线的 reqs 全部满足才就绪
  → 齐:推进循环转 task_down 为 ready
  → 不齐:task_down 继续睡 await,waiting_for='等输入'
```

---

## 3. 与控制面的接缝(三面分工的关键)

```
Dossier(数据面)  答「产物有没有」   ── 存产物内容
待办(控制面)     答「跑到哪了」     ── 存就绪/进度,不存产物内容(只存引用/标记)
信号(控制面)     答「通知谁产物到了」 ── 上游写完投内部唤醒
```

**时序**:上游 task 写产物 → Dossier 落库 → 投"内部唤醒"信号 → 推进循环检查下游 `input.requires` 是否齐(§2.2)→ 齐则下游 ready。

**Join 汇合**:下游 `input.join=all`,requires 跨多支线;每支线写自己那部分 entity 后各投一个唤醒信号(信号去重保证不漏不重,D1)→ Dossier 集齐 → 下游就绪。**Join 不需要新构件**:就是"待办睡等输入 + 多唤醒信号 + Dossier 同步"(结合 §4.3)。

---

## 4. 资源当前态(承 D2 §5)

资源状态机的**当前态属数据面**(占/放的动作属控制面):

```sql
create table resource_state (
  resource_id text primary key,    -- pipeline.resources 的 id(D2 §5)
  tenant_id   uuid not null,
  state       text not null,       -- 当前状态:空闲/占用/待清洁/维护
  held_by     uuid,                -- 当前持有的 task;null=未占用
  updated_at  timestamptz not null default now()
);
```

- 占用:`require_state` 满足 → `acquire`(动作账)→ `state=占用, held_by=task`。
- 释放:节点完成 → `release` → `state=on_release`(如待清洁)→ `held_by=null` → 投"资源释放"信号。
- **泄漏回收**(D1 §3.4c 巡检):`state=占用` 但 `held_by` 指向的 task 已非活动 → 释放。`资源≠产物` 铁律完整保留。

---

## 5. 回流不丢数据

回流(D2 §4.2,`route.to` 指向上游)时:**Dossier 已写内容保留,增量重做**。

- single:重做节点覆盖/补充自己负责的字段,其余字段不动。
- multi:回流只重做对应支线的 `dossier_entity`(如某楼层整改),其他实体产物原封不动。

对应现行 spec / 基线"回流不丢数据"。

> **决策 A6:不做 Dossier 版本/快照**。回流增量保留已满足"已知信息不丢";回看历史版本非当前需求(pipeline v2 §12 列为可选增强)。将来若需要,加 `dossier_version` 表,不影响现有 schema。

---

## 6. 事实 / 推断分界

**【事实:文档已写】** Dossier 黑板式解耦(节点不直连)、`mode` single/multi、multi 每实体带计量+质检、就绪由待办状态表达(数据面不碰控制面)、写后投内部唤醒、Join=睡等输入+多唤醒+Dossier同步、回流不丢数据、资源≠产物 —— 现行 spec §7 + 结合 §4.2/§4.3。

**【推断:我补的落地形态】**
| 推断 | 依据 | 置信 |
|---|---|---|
| `dossier` + `dossier_entity` 表结构、JSONB 存产物 | spec 给语义未给 schema;承 D1 PG 选型 | 高 |
| `root_id` 关联任务树共享一个 Dossier | spec"贯穿全程"+ D1 task.root_id | 高 |
| `measure`/`qc_status` 作为 multi 实体的固定两列 | spec"每实体计量+质检" | 中 |
| 就绪按概念查 Dossier 的实现 | spec"requires 是否已在 Dossier" | 中 |
| `resource_state` 独立表 | D2 资源态需落库 | 中 |

> 中置信项汇入 D7《未决问题清单》。
