# 完整示例

本示例使用一个配送处理场景，连续写入三个 WM 状态，生成两个 Episode，再建立关系、执行召回和提交反馈。

## 1. 三个 WM 状态

业务先写入以下三个相邻 WM snapshot。WM 的写入方式见 [Working Memory 快速开始](../10-working-memory/00-quickstart.md)。

### Snapshot 1

```json
{
  "status": "waiting",
  "retry_count": 0,
  "requirement": "两小时内送达"
}
```

### Snapshot 2

```json
{
  "status": "processing",
  "retry_count": 1,
  "requirement": "两小时内送达"
}
```

### Snapshot 3

```json
{
  "status": "completed",
  "retry_count": 1,
  "requirement": "两小时内送达，并在到达前电话联系"
}
```

## 2. 第一次 notice

```typescript
import { WM, text } from "@brainary/poa-sdk";

const em = new WM();

const first = await em.notice({
  goal: "处理配送延迟",
});

text(first);
```

返回：

```json
{
  "created": true,
  "episode_id": "episode-run-001-2",
  "delta_id": "delta-run-001-2",
  "from_snapshot_seq": 1,
  "to_snapshot_seq": 2
}
```

此次调用消费 Snapshot 1 和 Snapshot 2，并生成第一条 Delta 和 Episode。

## 3. 第二次 notice

```typescript
const second = await em.notice({
  goal: "处理配送延迟",
});

text(second);
```

返回：

```json
{
  "created": true,
  "episode_id": "episode-run-001-3",
  "delta_id": "delta-run-001-3",
  "from_snapshot_seq": 2,
  "to_snapshot_seq": 3
}
```

此次调用消费 Snapshot 2 和 Snapshot 3，并生成第二条 Delta 和 Episode。

第二个 Episode 的 Delta 可能包含：

```json
{
  "schema_version": 1,
  "changes": [
    {
      "kind": "changed",
      "field_path": ["status"],
      "old_value": "processing",
      "new_value": "completed"
    },
    {
      "kind": "supplemented",
      "field_path": ["requirement"],
      "old_value": "两小时内送达",
      "new_value": "两小时内送达，并在到达前电话联系"
    }
  ]
}
```

## 4. associate 建立关系和召回

```typescript
const associated = await em.associate({
  episode_id: first.episode_id,
  relation_types: ["procedural", "temporal"],
  direction: "outgoing",
  limit: 8,
});

text(associated);
```

Graph 中可以出现：

```json
{
  "nodes": [
    {
      "id": "episode-run-001-2",
      "node_class": "Episode",
      "props": {
        "delta_id": "delta-run-001-2",
        "score": 0.8
      }
    },
    {
      "id": "episode-run-001-3",
      "node_class": "Episode",
      "props": {
        "delta_id": "delta-run-001-3",
        "score": 0.85
      }
    }
  ],
  "edges": [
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
  ]
}
```

返回的 evidence 使用临时 `path_id`：

```json
{
  "episodes": [
    {
      "episode_id": "episode-run-001-3",
      "delta_id": "delta-run-001-3",
      "text": "两小时内送达，并在到达前电话联系",
      "caption": "",
      "images": [],
      "importance": 0.85,
      "score": 0.85,
      "created_at_ms": 1764560000000,
      "episode_json": {}
    }
  ],
  "evidence": [
    {
      "path_id": "path-em-relation-episode-run-001-2:episode-run-001-3:procedural",
      "relation_id": "em-relation-episode-run-001-2:episode-run-001-3:procedural",
      "source_episode_id": "episode-run-001-2",
      "target_episode_id": "episode-run-001-3",
      "relation": "procedural",
      "evidence": {}
    }
  ]
}
```

## 5. reflect 更新评分

```typescript
const feedback = await em.reflect({
  episode_id: second.episode_id,
  feedback_id: "feedback-delivery-001",
  result: "helpful",
});

text(feedback);
```

返回：

```json
{
  "updated": true,
  "adjustments": [
    {
      "episode_id": "episode-run-001-3",
      "feedback_id": "feedback-delivery-001",
      "score": 0.95,
      "score_updated_at_ms": 1764560000100,
      "idempotent": false
    }
  ]
}
```

重复提交：

```typescript
const repeated = await em.reflect({
  episode_id: second.episode_id,
  feedback_id: "feedback-delivery-001",
  result: "helpful",
});

text(repeated);
```

返回：

```json
{
  "updated": false,
  "adjustments": [
    {
      "episode_id": "episode-run-001-3",
      "feedback_id": "feedback-delivery-001",
      "score": 0.95,
      "score_updated_at_ms": 1764560000100,
      "idempotent": true
    }
  ]
}
```

## 6. em.data 事件顺序

一次完整流程可能产生以下事件：

```json
[
  {
    "topic": "em.data",
    "operation": "notice",
    "change": "episode_created",
    "delta_ids": ["delta-run-001-2"],
    "episode_ids": ["episode-run-001-2"]
  },
  {
    "topic": "em.data",
    "operation": "notice",
    "change": "episode_created",
    "delta_ids": ["delta-run-001-3"],
    "episode_ids": ["episode-run-001-3"]
  },
  {
    "topic": "em.data",
    "operation": "associate",
    "change": "relations_added",
    "relation_ids": ["em-relation-episode-run-001-2:episode-run-001-3:procedural"]
  },
  {
    "topic": "em.data",
    "operation": "reflect",
    "change": "feedback_applied",
    "episode_ids": ["episode-run-001-3"]
  }
]
```

重复反馈不会再产生 `feedback_applied` 成功事件。

## 7. 最终 document 结构

```json
{
  "schema_version": 1,
  "wm_cursor": {
    "namespace": "run-001",
    "snapshot_seq": 3
  },
  "deltas": {
    "entries": [
      {
        "delta_id": "delta-run-001-2",
        "wm_namespace": "run-001",
        "from_snapshot_seq": 1,
        "to_snapshot_seq": 2,
        "delta_json": { "schema_version": 1, "changes": [] },
        "semantic_delta_json": { "schema_version": 1, "changes": [], "analysis": {} },
        "semantic_schema_version": 1,
        "created_at_ms": 1764560000000
      },
      {
        "delta_id": "delta-run-001-3",
        "wm_namespace": "run-001",
        "from_snapshot_seq": 2,
        "to_snapshot_seq": 3,
        "delta_json": { "schema_version": 1, "changes": [] },
        "semantic_delta_json": { "schema_version": 1, "changes": [], "analysis": {} },
        "semantic_schema_version": 1,
        "created_at_ms": 1764560000000
      }
    ]
  },
  "graph": {
    "nodes": [
      {
        "id": "episode-run-001-2",
        "node_class": "Episode",
        "props": {
          "delta_id": "delta-run-001-2",
          "importance": 0.8,
          "score": 0.8,
          "last_feedback_id": null,
          "score_updated_at_ms": null
        }
      },
      {
        "id": "episode-run-001-3",
        "node_class": "Episode",
        "props": {
          "delta_id": "delta-run-001-3",
          "importance": 0.85,
          "score": 0.95,
          "last_feedback_id": "feedback-delivery-001",
          "score_updated_at_ms": 1764560000100
        }
      }
    ],
    "edges": [
      {
        "id": "em-relation-episode-run-001-2:episode-run-001-3:procedural",
        "edge_class": "procedural",
        "from_id": "episode-run-001-2",
        "to_id": "episode-run-001-3",
        "props": { "evidence": {} }
      }
    ]
  }
}
```

完整字段定义见 [EM document](04-document.md)，Memory API 的存储行为见 [Memory API 存储协议](05-memory-api.md)。
