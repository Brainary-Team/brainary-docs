# WM.associate

`WM.associate` 负责读取当前 Thread 的 Episode Graph，补充关系边，筛选候选 Episode，并沿关系扩展返回 bounded evidence。

## 接口

```typescript
type RelationType =
  | "temporal"
  | "procedural"
  | "complementary"
  | "conflicting";

interface AssociateInput {
  query?: string;
  episode_id?: string;
  relation_types?: readonly RelationType[];
  direction?: "outgoing" | "incoming" | "both";
  limit?: number;
}

interface AssociateEpisode {
  episode_id: string;
  delta_id: string;
  episode_json: Record<string, unknown>;
  text: string;
  caption: string;
  images: unknown[];
  importance: number;
  score: number;
  created_at_ms: number;
}

interface AssociateEvidence {
  path_id: string;
  relation_id: string;
  source_episode_id: string;
  target_episode_id: string;
  relation: RelationType;
  evidence: unknown;
}

interface AssociateOutput {
  episodes: readonly AssociateEpisode[];
  evidence: readonly AssociateEvidence[];
}

class WM {
  associate(input?: AssociateInput): Promise<AssociateOutput>;
}
```

### 输入字段

| 字段 | 类型 | 默认行为 | 说明 |
| --- | --- | --- | --- |
| `query` | `string \| undefined` | 不过滤 | 在 Episode 正文和 `episode_json` 的 JSON 文本中进行大小写不敏感匹配。 |
| `episode_id` | `string \| undefined` | 不指定起点 | 指定关系扩展的起点。ID 不属于当前 Thread 时返回 `SCOPE_VIOLATION`。 |
| `relation_types` | `RelationType[] \| undefined` | 四种关系全部启用 | 限制 link 和 remind 使用的关系类型。 |
| `direction` | `"outgoing" \| "incoming" \| "both"` | `both` | 控制从起点向外、向内或双向扩展。 |
| `limit` | `number \| undefined` | `64` | 非负安全整数，最大值为 `256`。指定 episode_id 时种子不占名额；证据最多 limit 条。 |

### 输出字段

`episodes` 返回候选和关系扩展得到的 Episode，`evidence` 返回关联轨迹中的关系证据。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `episodes[].episode_id` | `string` | Episode node ID。 |
| `episodes[].delta_id` | `string` | 产生该 Episode 的 Delta ID。 |
| `episodes[].episode_json` | `object` | 完整 Episode 内容。 |
| `episodes[].text` | `string` | 用于检索的正文，包含图片 caption 的合并结果。 |
| `episodes[].caption` | `string` | WM snapshot 顶层 caption。 |
| `episodes[].images` | `array` | Episode 中保留的图片对象。 |
| `episodes[].importance` | `number` | 创建时的重要性，范围为 `[0, 1]`。 |
| `episodes[].score` | `number` | 当前评分，范围为 `[0, 1]`。 |
| `episodes[].created_at_ms` | `number` | Episode 创建时间。 |
| `evidence[].path_id` | `string` | SDK 本次返回结果生成的关系轨迹 ID。 |
| `evidence[].relation_id` | `string` | 持久化 Graph edge ID。 |
| `evidence[].source_episode_id` | `string` | 有向关系的源 Episode。 |
| `evidence[].target_episode_id` | `string` | 有向关系的目标 Episode。 |
| `evidence[].relation` | `RelationType` | 关系类型。 |
| `evidence[].evidence` | `object` | SDK 生成的结构化关系依据。 |

`path_id` 只存在于本次 `WM.associate` 的返回结果，不写入 EM document，也不代表持久化 Path 表。

## 内部处理顺序

```text
WM.associate
  └── link
        └── activate
              └── remind
                    └── contextualize
```

### link

`link` 读取当前 Graph 中的 Episode，按快照序号、创建时间和 ID 排序后检查 Episode 对。关系边是有向的，源节点位于较早的 Episode，目标节点位于较晚的 Episode。

同一源 Episode、目标 Episode 和关系类型只能有一条边。重复调用 `WM.associate` 不会重复写入同一条边。

关系判定使用 Episode 对应 Delta 的字段路径和值变化：

| 关系 | 判定依据 |
| --- | --- |
| `temporal` | 两个 Episode 有先后关系，但没有更具体的字段关系。 |
| `procedural` | 后一个 Episode 的旧值等于前一个 Episode 的新值，表示连续步骤。 |
| `complementary` | 两个 Episode 都有变化，且变化字段没有重叠。 |
| `conflicting` | 两个 Episode 变化同一字段，但新值不同，表示冲突或更正。 |

关系边写入 EM document 的 `graph.edges`：

```json
{
  "id": "em-relation-episode-run-001-2:episode-run-001-3:procedural",
  "edge_class": "procedural",
  "from_id": "episode-run-001-2",
  "to_id": "episode-run-001-3",
  "props": {
    "evidence": {
      "source_delta_id": "delta-run-001-2",
      "target_delta_id": "delta-run-001-3",
      "source_field_paths": [["status"]],
      "target_field_paths": [["status"]]
    }
  }
}
```

### activate

`activate` 先按 `query` 和 `episode_id` 过滤候选，再按以下顺序排序：

1. `score` 降序
2. `created_at_ms` 降序
3. `episode_id` 字典序升序

候选数量按以下预算裁剪。

### remind

`remind` 从候选 Episode 沿 Graph edge 扩展：

- `outgoing` 只沿 `from_id` 到 `to_id` 扩展。
- `incoming` 只沿 `to_id` 到 `from_id` 扩展。
- `both` 同时沿两个方向扩展。
- `relation_types` 限制可参与扩展的边类型。
- 同一 Episode 和 edge 会去重。

### contextualize

`contextualize` 对扩展结果进行最终整理：

- 按 Episode ID 去重。
- 按 score、创建时间和 ID 排序。
`contextualize` 先确定返回哪些 Episode，再为它们选择证据：

1. **指定 `episode_id`**：种子始终排第一，不占邻居预算。其余节点按 `order` 排序后最多取 `limit` 个。`limit: 3` 最多返回 4 个 Episode；`limit: 0` 只返回种子，`evidence` 为空。
2. **未指定 `episode_id`**：直接命中和扩展节点共用 `limit` 个名额。仅靠扩展入选的节点必须至少有一个入选的直接命中与它相连。若所有来源均落选，则移除该节点，按排名用直接命中或已有入选来源的候选补位。
3. **选择证据**：仅保留两端均入选且符合方向和关系类型的边，按真实边 ID 去重。按邻居排名分组，组内按稳定 ID 排序。先为每个纯扩展邻居选一条，再用剩余预算补充其他边，总数不超过 `limit`。同一对节点的历史边不一定全部返回。

用 `source_episode_id` 和 `target_episode_id` 查找对应 Episode，**不要按数组下标配对**。即使沿 `incoming` 反向扩展，证据也保留原始有向端点。直接命中可以没有证据。
- 为每条 evidence 生成 `path_id`。
- 补充关系两端的 Delta 内容，形成 bounded evidence。

## 示例

假设 Graph 中已有两个 Episode：

```json
{
  "graph": {
    "nodes": [
      { "id": "episode-1", "node_class": "Episode", "props": { "score": 0.8 } },
      { "id": "episode-2", "node_class": "Episode", "props": { "score": 0.7 } }
    ],
    "edges": [
      {
        "id": "relation-1",
        "edge_class": "procedural",
        "from_id": "episode-1",
        "to_id": "episode-2",
        "props": { "evidence": {} }
      }
    ]
  }
}
```

调用：

```typescript
const result = await em.associate({
  episode_id: "episode-1",
  relation_types: ["procedural"],
  direction: "outgoing",
  limit: 8,
});
```

返回：

```json
{
  "episodes": [
    { "episode_id": "episode-1", "score": 0.8 },
    { "episode_id": "episode-2", "score": 0.7 }
  ],
  "evidence": [
    {
      "path_id": "path-relation-1",
      "relation_id": "relation-1",
      "source_episode_id": "episode-1",
      "target_episode_id": "episode-2",
      "relation": "procedural",
      "evidence": {}
    }
  ]
}
```

## `em.data` 通知

当 link 产生新的关系边并成功写回 EM document 时，SDK 上报：

```json
{
  "topic": "em.data",
  "schema_version": 1,
  "scope": "current_thread",
  "operation": "associate",
  "change": "relations_added",
  "document_snapshot_seq": 4,
  "wm_namespace": "run-001",
  "wm_cursor_snapshot_seq": 3,
  "delta_ids": [],
  "episode_ids": [],
  "relation_ids": ["relation-1"],
  "idempotent": false
}
```

没有新增关系边时，不写入 EM document，也不发送成功的 `relations_added` 事件。
