# EM document

每个 Thread 保存一份 EM document。SDK 在内存中读取、校验和修改完整 document，再通过一次 `memory.write` 整体写回。

## 顶层结构

```json
{
  "schema_version": 1,
  "wm_cursor": null,
  "deltas": {
    "entries": []
  },
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `schema_version` | `number` | EM document 结构版本，当前为 `1`。 |
| `wm_cursor` | `object \| null` | 当前 Thread 已消费到的 WM namespace 和 snapshot。 |
| `deltas` | `object` | Delta entry 集合。 |
| `deltas.entries` | `array` | 按生成顺序保存结构化 Delta 和 semantic Delta。 |
| `graph` | `object` | Episode Graph。 |
| `graph.nodes` | `array` | Episode 节点。 |
| `graph.edges` | `array` | Episode 之间的有向关系边。 |

## WM cursor

```json
{
  "namespace": "run-001",
  "snapshot_seq": 12
}
```

| 字段 | 类型 | 范围 | 说明 |
| --- | --- | --- | --- |
| `namespace` | `string` | 非空 | 已消费快照所属的 WM namespace。 |
| `snapshot_seq` | `number` | 正安全整数 | 最近一次消费到的 WM snapshot 序号。 |

`wm_cursor` 是消费进度，不代表 Episode 数量，也不代表 EM document 的 snapshot 序号。

## Delta entry

一个 Delta 由两个相邻 WM snapshot 产生。当前实现中，一个有结构变化的 Delta 产生一个 Episode node。

```json
{
  "delta_id": "delta-run-001-12",
  "wm_namespace": "run-001",
  "from_snapshot_seq": 11,
  "to_snapshot_seq": 12,
  "delta_json": {
    "schema_version": 1,
    "changes": [
      {
        "kind": "changed",
        "field_path": ["requirement"],
        "old_value": "两小时内送达",
        "new_value": "两小时内送达，并在到达前电话联系"
      }
    ]
  },
  "semantic_delta_json": {
    "schema_version": 1,
    "changes": [],
    "analysis": {
      "summary": "",
      "topics": [],
      "state_transition": {}
    }
  },
  "semantic_schema_version": 1,
  "created_at_ms": 1764560000000
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `delta_id` | `string` | Delta ID。 |
| `wm_namespace` | `string` | 来源 WM namespace。 |
| `from_snapshot_seq` | `number` | 前一个 WM snapshot 序号。 |
| `to_snapshot_seq` | `number` | 当前 WM snapshot 序号。 |
| `delta_json` | `object` | 纯代码生成的结构化 Diff。 |
| `semantic_delta_json` | `object` | SDK 生成的语义变化和证据路径。 |
| `semantic_schema_version` | `number` | semantic Delta 版本，当前为 `1`。 |
| `created_at_ms` | `number` | Delta 生成时间。 |

## Episode node

Episode 使用 SDK 已有的 `BNode` wire format：

```json
{
  "id": "episode-run-001-12",
  "node_class": "Episode",
  "props": {
    "episode_json": {
      "id": "episode-run-001-12",
      "text": "两小时内送达，并在到达前电话联系",
      "caption": "",
      "images": [],
      "original_observation": {
        "requirement": "两小时内送达，并在到达前电话联系"
      },
      "source": {
        "artifact_path": "wm_snapshot",
        "wm_namespace": "run-001",
        "from_snapshot_seq": 11,
        "to_snapshot_seq": 12,
        "delta_json": "{\"schema_version\":1,\"changes\":[]}"
      },
      "semantic_delta": {
        "schema_version": 1,
        "changes": [],
        "analysis": {}
      }
    },
    "delta_id": "delta-run-001-12",
    "text": "两小时内送达，并在到达前电话联系",
    "caption": "",
    "images": [],
    "importance": 0.8,
    "score": 0.8,
    "last_feedback_id": null,
    "score_updated_at_ms": null,
    "created_at_ms": 1764560000000
  }
}
```

| 字段 | 类型 | 范围 | 说明 |
| --- | --- | --- | --- |
| `id` | `string` | 非空 | Episode node ID。 |
| `node_class` | `string` | `Episode` | 节点类别。 |
| `props.episode_json` | `object` | — | 完整 Episode 载体。 |
| `props.delta_id` | `string` | 非空 | 对应的 Delta ID。 |
| `props.text` | `string` | — | 查询正文，包含图片 caption。 |
| `props.caption` | `string` | — | WM snapshot 顶层 caption。 |
| `props.images` | `array` | — | 原始图片对象。 |
| `props.importance` | `number` | `[0, 1]` | 创建时的重要性。 |
| `props.score` | `number` | `[0, 1]` | 当前评分。 |
| `props.last_feedback_id` | `string \| null` | — | 当前最后一次反馈 ID。 |
| `props.score_updated_at_ms` | `number \| null` | 非负整数 | 当前评分更新时间。 |
| `props.created_at_ms` | `number` | 非负整数 | Episode 创建时间。 |

`episode_json.original_observation` 保存过滤后的 WM 观察。`em_context` 和 `goal` 不进入 `episode_json`。图片 caption 进入 `text`，图片对象仍保存在 `episode_json.images` 和 `props.images`。

## Relation edge

Relation edge 使用 SDK 已有的 `BEdge` wire format：

```json
{
  "id": "relation-001",
  "edge_class": "temporal",
  "from_id": "episode-run-001-11",
  "to_id": "episode-run-001-12",
  "props": {
    "evidence": {
      "source_delta_id": "delta-run-001-11",
      "target_delta_id": "delta-run-001-12",
      "source_field_paths": [["status"]],
      "target_field_paths": [["status"]]
    }
  }
}
```

| 字段 | 类型 | 取值 | 说明 |
| --- | --- | --- | --- |
| `id` | `string` | 非空 | Relation edge ID。 |
| `edge_class` | `string` | `temporal`、`procedural`、`complementary`、`conflicting` | 关系类型。 |
| `from_id` | `string` | 已存在的 Episode ID | 有向边起点。 |
| `to_id` | `string` | 已存在的 Episode ID | 有向边终点。 |
| `props.evidence` | `object` | — | 关系判定依据。 |

同一源 Episode、目标 Episode 和关系类型只能存在一条边。边是有向的，`path_id` 不属于持久化 edge 字段。

## 数据关系

```text
WM snapshot N + WM snapshot N+1
              ↓
            Delta
              ↓
           Episode node
              ↓
        Relation edge
```

- 没有结构变化时，游标可以推进，但不追加 Delta 和 Episode。
- 一个 Delta 不拆分成多个 Episode。
- 一个 Episode 只关联一个生成它的 Delta。
- 多个 Episode 可以通过 Graph edge 建立四种关系。
- Feedback 只更新 Episode node 的当前评分状态。
