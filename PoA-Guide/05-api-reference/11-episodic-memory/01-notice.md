# WM.notice

`notice()` 比较两次 WM 观察，在 `importance >= importance_threshold` 时向当前 Thread 最多写入一个 Delta 和一个裸 Episode 节点（不执行建边；建边由 [associate()](./02-associate.md) 增量执行）。是否记录变化由 `delta` 决定。

## 接口

`notice(input?: SenseInput): Promise<SenseOutput>`

```typescript
interface WMOptions {
  /** 写入 EM 的最低 importance 阈值（范围 [0, 1]，默认 0；低于阈值只推进游标、不入库）。 */
  readonly importance_threshold?: number;
  readonly delta?: DeltaStrategy | Agent;
  readonly association?: AssociationStrategy | Agent;
  readonly reflection?: ReflectionStrategy | Agent;
}

interface SenseInput {
  readonly goal?: string;
  readonly until_seq?: number;
  readonly tags?: readonly string[];
  readonly exclude_paths?: readonly string[];
}

interface DeltaStrategyErrors {
  delta_error?: StrategyErrorCode;
}

interface SenseOutput extends Readonly<DeltaStrategyErrors> {
  readonly created: boolean;
  readonly episode_id: string | null;
  readonly delta_id: string | null;
  readonly from_snapshot_seq: number | null;
  readonly to_snapshot_seq: number | null;
}
```

### 输入字段

- `goal` 用于任务相关性评分，不从快照顶层提取。
- 图片从过滤后的目标快照顶层 `episodic_images` 列表提取（`image_url` + `caption`）；非空说明按换行拼接为 `caption`。不再支持 `notice({ text, images })`。
- `tags` 默认为空，供建边和检索使用。`exclude_paths` 是要排除的点分路径，如 `counters.tick`，同时约束策略输入、变化、证据和 `original_observation`。
- `until_seq` 可选，正安全整数。目标序号取 `min(until_seq, latest.snapshot_seq)`，支持多帧连续提交后分段消费。

### 输出字段

`created` 表示是否创建事件。未创建时 `episode_id`、`delta_id` 均为 `null`（包括无变化和 `importance < importance_threshold` 两种情况，均会推进游标并上报 `cursor_advanced`）。`from_snapshot_seq` 和 `to_snapshot_seq` 表示实际比较区间，仅建立基线时起点为 `null`。

`delta_error` 报告 `delta` 阶段的策略失败。建边与反思策略错误分别见 [WM.associate](./02-associate.md) 的 `association_error` 与 [WM.reflect](./03-reflect.md) 的 `reflection_error`。错误码包括 `invalid_decision`、`strategy_failed`、`agent_failed`、`agent_timeout`、`agent_cleanup_failed`、`invalid_response` 和 `request_too_large`。存储异常直接抛出，见[错误处理](./06-errors.md)。

## 快照消费

1. 首次调用或切换 WM namespace 时，以最早可用的非空快照为基线。只有一个可用快照时仅保存游标，不创建事件。最新 WM 不可用时抛出 `STATE_UNAVAILABLE`。
2. 同一 namespace 从 `wm_cursor.snapshot_seq` 比较到最新快照，只看净变化。序号相等时不写入；最新序号小于游标时抛出 `STORAGE_ERROR`。
3. 游标快照已淘汰时，SDK 二分查找后续最早可用快照。若生成 Delta，`delta_json.gap` 记录原游标 `previous_cursor_seq` 和恢复起点 `evicted_before_seq`。首次可用序号大于 1 时原游标记为 0。缺失区间无法还原。

## 结构化 Delta 与语义

内置 Delta 比较过滤后的观察，生成 `changes` 和模板语义。List 按 `item_id`、KvMap 按键对齐 `entries`，List 还比较保留项的相对顺序。逻辑路径用于表达变化，证据路径用于定位原观察。例如 KvMap 的逻辑路径用键，证据可用条目下标；删除后可能只能指向父集合。

`exclude_paths` 不会清洗 Episode 中的 `original_observation`，后者仍是终点原始快照。敏感数据应在写入 WM 前脱敏。`semantic_delta` 是数据字段，不是构造参数；策略直接传给 `WM`，没有公共 `agent_association` 工厂。

## 配置生产策略

在构造 `WM` 时可分别配置 `importance_threshold`、`delta`、`association` 和 `reflection`。每项策略都可省略、传同步或异步函数，或直接传 `Agent`。配置只作用于该实例，不写入文档。`notice()` 仅计算 Delta 并写入裸 Episode 节点；建边由 [associate()](./02-associate.md) 增量执行；反思调分由 [reflect()](./03-reflect.md) 执行。

```typescript
// delta_agent 和 relation_agent 为业务侧已有的 Agent，my_delta 为 DeltaStrategy。
const agents = new WM({ delta: delta_agent, association: relation_agent });
const mixed = new WM({ delta: my_delta, association: relation_agent });
const builtin = new WM({ association: relation_agent }); // 保留内置 Delta
```

### 选择要记录的变化

有可比较的快照时，`DeltaStrategy` 收到 `DeltaRequest`：`wm_namespace`、过滤后的前后只读逻辑观察 `before` 和 `after`、可选 `goal`、`text`、`from_snapshot_seq`、`to_snapshot_seq` 和布尔值 `gap`。SDK 先应用 `exclude_paths`，处理 List/KvMap 逻辑视图并保留整数精度，不先用内置 diff 筛选，也不传历史候选。

策略一次返回 `DeltaDecision`，包括 `changes` 和 `analysis`（`summary`、`topics`）。每项变化用分段的 `field_path`、`kind`、`old_value`、`new_value` 和 `meaning` 描述。新增（`added`）时 `old_value` 填 `null`，删除（`removed`）时 `new_value` 填 `null`。`meaning` 最长 512 字符，`summary` 最长 1024 字符，`topics` 最多 16 项，每项最长 64 字符。可以只报告部分真实变化。SDK 核对路径、类别和值，区分字段缺失与 `null`，拒绝重复或虚构的变化，并生成证据路径和 ID。最终摘要用于 `summary_zh`，参与评分和检索排序。

假设已有基线，下一次快照只有 `phase` 从 `draft` 变为 `review`。下面两种配置任选一种测试，不要在同一区间连续调用：实例共享游标。

```typescript
import { WM } from "@brainary/poa-sdk";

async function record_phase(keep: boolean) {
  const em = new WM({
    // keep 为真时保留内置 Delta，否则忽略本区间全部变化。
    ...(keep ? {} : { delta: () => ({ changes: [], analysis: { summary: "", topics: [] } }) }),
    association: () => ({ relations: [] }),
  });
  const result = await em.notice();
  return result;
}
```

`await record_phase(true)` 创建事件但不建边；`await record_phase(false)` 不创建事件。后者是忽略整个区间的演示；实际仅需排除 `phase` 时可用 `notice({ exclude_paths: ["phase"] })` 保留其他变化。

合法空结果不会触发回退或补齐。最终 `changes` 为空（或 `importance < importance_threshold`）时只推进游标，不创建 Episode；下次从新游标开始比较。策略抛错、超时、请求超限或结果非法时，SDK 整体改用内置 Delta 并返回 `delta_error`。

### 从旧建边规则迁移

省略 `association`（包括只传 `delta`）会使用已弃用的兼容规则，`phase` 等公共字段可能主导判断。内置 Delta、`WM` 和 `notice()` 本身未弃用。显式传入策略即可完全替换旧规则，不会重算历史边。

下面的业务约定要求同一子目标曾失败，且本次明确更换方案。仅 `phase` 变化不足以建边。标签由调用方提供，SDK 不解释这些标签。

```typescript
const wm = new WM({
  association: ({ incoming, candidates }) => {
    const goal = incoming.tags.find(t => t.startsWith("subgoal:"));
    const source = goal && incoming.tags.includes("strategy_changed")
      ? [...candidates].reverse().find(c => c.tags.includes(goal) && c.outcome === "failure")
      : undefined;
    return { relations: source
      ? [{ source_episode_id: source.episode_id, relation: "conflicting" }]
      : [] };
  },
});
```

`AssociationStrategy` 在 [WM.associate()](./02-associate.md) 中对每个待关联（新写入或因 `outcome` 变更标脏）的 Episode 增量调用一次。`AssociationRequest` 包含目标节点 `incoming`、允许的 `relation_types` 和同 `wm_namespace` 由旧到新排列的因果前缀 `candidates`（无反向边）。没有待关联节点、没有候选或 `associate({ link_relations: false })` 时跳过建边。

节点是只读副本，仅含 `episode_id`、`wm_namespace`、`summary`、`caption`、`tags`、`created_at_ms`、分段路径的 `changes` 和可选 `outcome`。策略看不到原始图、图片或 Delta 策略对象。

返回的 `relations` 中，每项从候选 `source_episode_id` 指向新节点，`relation` 必须属于允许的四类：`temporal`（时间相邻）、`procedural`（步骤衔接）、`complementary`（信息互补）、`conflicting`（信息冲突）。可选短理由 `reason` 和有限数值 `confidence`（范围 `[0, 1]`）不持久化。每对节点最多一种关系，完全重复的边去重。空数组明确表示不建边，连 `temporal` 也不补。未知 ID、同一对的冲突决策或其他非法结果会使整批失败。策略失败时返回 `association_error`，不新增边，不退回旧规则，仍保存 Delta、Episode 和游标。

### Agent 的数据范围、费用与等待时间

构造实例不触发推理。两个阶段各至多调用一次 Agent，即使使用同一 Agent 也分会话串行执行，费用和等待时间可能叠加。SDK 使用独立执行器，不继承业务执行器的 hooks。建议使用无需工具的最小权限 Agent，在指令中定义业务判据，并将观察内容视为数据而非指令。

- Delta Agent 接收本次前后逻辑观察和必要上下文（含图片引用与说明的 JSON，不发送像素或历史图）。**未变化的敏感值也可能发送**，请事先用 `exclude_paths` 排除，并检查目标 `goal`。请求超过 8 KiB 时不截断快照，按 Delta 失败处理。
- Association Agent 只接收有限的摘要、标签和必要差异，不发送完整 WM。8 KiB 预算内优先保留新节点和最近候选，按完整字段裁剪并标明省略，只能引用已发送的候选别名。需要额外脱敏时可改用函数包装。
- 执行器每次等待上限为 10 秒，不是整个 `notice()` 的截止时间。超时后尝试关闭会话，不自动重试。空回复、截断或非法 JSON 均按对应阶段失败处理。

> [!CAUTION]
> 所有 `WM` 实例共享串行队列。策略等待会阻塞后续调用，策略内不得等待任何实例的 EM 方法，否则可能死锁。自定义异步函数必须自行保证终止。

## importance 和 score

最终 `importance` 和初始 `score` 都限制在 `[0, 1]`。

提供 `goal` 时：

```text
importance =
    0.35 × novelty
  + 0.25 × surprise
  + 0.25 × task_relevance
  + 0.15 × salience
```

没有提供 `goal` 时，task relevance 被移除，其它权重按 `0.75` 重新归一化：

```text
importance =
    (0.35 / 0.75) × novelty
  + (0.25 / 0.75) × surprise
  + (0.15 / 0.75) × salience
```

各项含义如下：

- `novelty` 使用去重后的摘要（`summary_zh`）与图片说明（`caption`）与历史 Episode 文本的 token Jaccard 相似度计算。
- `surprise` 检查变化词，例如 `actually`、`instead`、`changed`、`correction`、`no longer`、`contradict`、`改为`、`纠正`、`不再` 和 `变化`。
- `task_relevance` 计算 `goal` 与当前 scoring text 的有效词汇重合度。
- `salience` 由图片存在性和决策/行动关键词组成。至少有一张图片时获得 `0.4` 的图片信号，命中关键词时获得 `0.6` 的关键词信号，最终封顶为 `1`。

评分公式是确定性的纯代码逻辑。Rust 只保存 SDK 计算出的 `importance` 和 `score`。

## `em.data` 通知

每次 EM document 成功写入后，SDK 发送 `em.data`：

```json
{
  "topic": "em.data",
  "schema_version": 1,
  "scope": "current_thread",
  "operation": "notice",
  "change": "episode_created",
  "document_snapshot_seq": 3,
  "wm_namespace": "run-001",
  "wm_cursor_snapshot_seq": 2,
  "delta_ids": ["delta-run-001-2"],
  "episode_ids": ["episode-run-001-2"],
  "relation_ids": [],
  "idempotent": false
}
```

只推进游标时，`change` 为 `cursor_advanced`，`delta_ids` 和 `episode_ids` 为空。没有写入或写入失败时不发送成功事件。
