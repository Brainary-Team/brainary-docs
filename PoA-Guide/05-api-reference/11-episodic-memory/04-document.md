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

`notice` 比较基线与最新 WM snapshot，两者不必相邻。下面以显式传入配送要求正文、策略选择记录要求补充为例。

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
        "kind": "supplemented",
        "field_path": [
          "requirement"
        ],
        "old_value": "两小时内送达",
        "new_value": "两小时内送达，并在到达前电话联系"
      }
    ]
  },
  "semantic_delta_json": {
    "schema_version": 1,
    "changes": [
      {
        "kind": "supplemented",
        "field_path": [
          "original_observation",
          "requirement"
        ],
        "old_value": "两小时内送达",
        "new_value": "两小时内送达，并在到达前电话联系",
        "meaning": "新增到达前电话联系的要求",
        "evidence_paths": [
          [
            "original_observation",
            "requirement"
          ]
        ]
      }
    ],
    "analysis": {
      "summary": "新增到达前电话联系的要求",
      "topics": [],
      "state_transition": {
        "fields": [
          {
            "field_path": [
              "original_observation",
              "requirement"
            ],
            "kind": "supplemented",
            "from": "两小时内送达",
            "to": "两小时内送达，并在到达前电话联系"
          }
        ]
      }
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
| `from_snapshot_seq` | `number` | 实际比较基线的 WM snapshot 序号。 |
| `to_snapshot_seq` | `number` | 当前 WM snapshot 序号。 |
| `delta_json` | `object` | 内置或自定义 Delta 策略选出的结构变化；有快照缺口时还含 `gap`。 |
| `semantic_delta_json` | `object` | 与结构变化对应的语义解释、证据路径和分析。 |
| `semantic_schema_version` | `number` | semantic Delta 版本，当前为 `1`。 |
| `created_at_ms` | `number` | Delta 生成时间。 |

## Episode node

以下展示同一事件的 `BNode` 主要字段（省略部分元数据）：

```json
{
  "id": "episode-run-001-12",
  "node_class": "Episode",
  "props": {
    "episode_json": {
      "id": "episode-run-001-12",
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
        "delta_json": "{\"schema_version\":1,\"changes\":[{\"kind\":\"supplemented\",\"field_path\":[\"requirement\"],\"old_value\":\"两小时内送达\",\"new_value\":\"两小时内送达，并在到达前电话联系\"}]}"
      },
      "semantic_delta": {
        "schema_version": 1,
        "changes": [
          {
            "kind": "supplemented",
            "field_path": [
              "original_observation",
              "requirement"
            ],
            "old_value": "两小时内送达",
            "new_value": "两小时内送达，并在到达前电话联系",
            "meaning": "新增到达前电话联系的要求",
            "evidence_paths": [
              [
                "original_observation",
                "requirement"
              ]
            ]
          }
        ],
        "analysis": {
          "summary": "新增到达前电话联系的要求",
          "topics": [],
          "state_transition": {
            "fields": [
              {
                "field_path": [
                  "original_observation",
                  "requirement"
                ],
                "kind": "supplemented",
                "from": "两小时内送达",
                "to": "两小时内送达，并在到达前电话联系"
              }
            ]
          }
        }
      },
      "summary_zh": "新增到达前电话联系的要求"
    },
    "delta_id": "delta-run-001-12",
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
| `props.caption` | `string` | — | 按顺序换行连接的非空图片说明（来自 WM 顶层 `episodic_images`）。 |
| `props.images` | `array` | — | 目标快照 `episodic_images` 提取的原始图片对象。 |
| `props.importance` | `number` | `[0, 1]` | 创建时的重要性。 |
| `props.score` | `number` | `[0, 1]` | 当前评分。 |
| `props.last_feedback_id` | `string \| null` | — | 当前最后一次反馈 ID。 |
| `props.score_updated_at_ms` | `number \| null` | 非负整数 | 当前评分更新时间。 |
| `props.created_at_ms` | `number` | 非负整数 | Episode 创建时间。 |

- `episode_json.original_observation` 保存过滤后的目标快照观察（`exclude_paths` 同时约束策略输入、变化、证据与 `original_observation`）。节点的 `props.images`、`props.caption` 必须与 `episode_json` 内相应字段一致。`query` 匹配 `episode_json.summary_zh` 和 `caption`，不搜索整个原始观察。
- `episode_json.associated?: true`（可选内部标记）：存在于开放对象 `episode_json` 中，不改变 `EM_SCHEMA`（`schema_version: 1`）。未设置或被 `WM.reflect` 改写 `outcome` 清除时，表示该节点待下次 `WM.associate` 增量（重）建入边。
- `episode_json.outcome`（可选）：`"success" | "failure" | "unknown"`，与 `score` 解耦。
- `episode_json.source.delta_json` 是 Delta entry 的 `delta_json` 的 JSON 字符串；`episode_json.semantic_delta` 则是 `semantic_delta_json` 的对象副本。SDK 读取时核对两组内容。
- List/KvMap 的逻辑路径可使用条目 ID 或键；语义路径以 `original_observation` 开头。回查原始快照请用 `evidence_paths`，删除项可指向仍存在的祖先。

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
      "target_field_paths": [["requirement"]]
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

`notice` 为每对候选与新 Episode 最多选择一种关系。边是有向的，`path_id` 不属于持久化 edge 字段。

## 数据关系

```text
基线快照 + 最新快照
              ↓
            Delta
              ↓
           Episode node
              ↓
        Relation edge
```

- 有可比较的快照时，只有结构变化、正文和图片全为空才只推进游标；单独的标签不生成事件。
- 一个 Delta 不拆分成多个 Episode。
- 一个 Episode 只关联一个生成它的 Delta。
- 多个 Episode 可以通过 Graph edge 建立四种关系。
- Feedback 只更新 Episode node 的当前评分状态。
