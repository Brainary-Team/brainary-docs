# WM.reflect

`WM.reflect` 根据实际使用结果更新 Episode 的当前评分和反馈状态。它记录已应用的反馈 ID 和当前结果，不保存逐次评分历史，也不重算历史边。

下列示例假设 `em` 为已创建的 `WM` 实例，示例 ID 请替换为当前 Thread 的真实 ID。

## 接口

```typescript
type ReflectResult =
  | "helpful"
  | "success"
  | "correct"
  | "misleading"
  | "failure"
  | "incorrect"
  | "harmful";

interface ReflectInput {
  readonly episode_id?: string;
  readonly feedback_id?: string;
  readonly result?: ReflectResult;
  readonly feedback?: ReflectResult;
  readonly items?: readonly ReflectItem[];
  readonly from_snapshot_seq?: number;
  readonly to_snapshot_seq?: number;
  readonly wm_namespace?: string;
}

interface ReflectItem {
  readonly episode_id: string;
  readonly feedback_id: string;
  readonly result: ReflectResult;
}

interface ReflectAdjustment {
  episode_id: string;
  feedback_id: string;
  score: number;
  score_updated_at_ms: number;
  idempotent: boolean;
}

interface ReflectOutput {
  updated: boolean;
  adjustments: readonly ReflectAdjustment[];
}

class WM {
  reflect(input: ReflectInput): Promise<ReflectOutput>;
}
```

### 单条输入

单条反馈使用以下字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `episode_id` | `string` | 当前 Thread 中的 Episode ID。 |
| `feedback_id` | `string` | 本次反馈的幂等 ID。 |
| `result` | `string` | 反馈结果。仅支持下列七种值。 |
| `feedback` | `string` | `result` 的兼容别名。 |

调用单条反馈时，`episode_id`、`feedback_id` 和 `result` 必须同时提供。`result` 未提供时可以使用 `feedback`。

```typescript
const result = await em.reflect({
  episode_id: "episode-run-001-2",
  feedback_id: "feedback-001",
  result: "helpful",
});
```

### 批量输入

批量反馈使用 `items`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `items` | `ReflectItem[]` | 每项包含 `episode_id`、`feedback_id` 和 `result`。 |
| `items[].episode_id` | `string` | 当前 Thread 中的 Episode ID。 |
| `items[].feedback_id` | `string` | 当前项的幂等 ID。 |
| `items[].result` | `string` | 当前项的反馈结果。 |

```typescript
const result = await em.reflect({
  items: [
    {
      episode_id: "episode-1",
      feedback_id: "feedback-1",
      result: "helpful",
    },
    {
      episode_id: "episode-2",
      feedback_id: "feedback-2",
      result: "misleading",
    },
  ],
});
```

### 输出字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `updated` | `boolean` | 是否至少有一项反馈实际更新了 Episode。 |
| `adjustments` | `array` | 每项反馈的评分结果。 |
| `adjustments[].episode_id` | `string` | 被更新的 Episode ID。 |
| `adjustments[].feedback_id` | `string` | 本次反馈 ID。 |
| `adjustments[].score` | `number` | 更新后的当前评分，范围为 `[0, 1]`。 |
| `adjustments[].score_updated_at_ms` | `number` | 评分更新时间。重复反馈时返回已有时间。 |
| `adjustments[].idempotent` | `boolean` | 是否因为重复提交当前反馈 ID 而没有再次更新。 |

### 按快照区间反馈

优先级为非空 `items`、区间、单条；传空数组会报错。区间按 Episode 的终点快照序号匹配，两个端点均为正安全整数，包含边界，起点不能大于终点。省略 `wm_namespace` 会覆盖当前 Thread 内所有匹配的命名空间。

```typescript
const range = await em.reflect({
  wm_namespace: "run-001", from_snapshot_seq: 2, to_snapshot_seq: 5,
  feedback_id: "review-001", result: "success",
});
```

## 内部处理顺序

```text
WM.reflect
  └── act
        └── consolidate
              └── 整体写回 EM document
```

### act

`act` 检查：

- Episode ID 是否非空。
- Episode 是否属于当前 Thread。
- feedback ID 是否非空。
- result 是否非空。

跨 Thread 使用 Episode ID 会返回 `SCOPE_VIOLATION`。

### consolidate

当前反馈结果按以下规则计算评分变化：

| `result` | `outcome` | 评分变化 |
| --- | --- | ---: |
| `helpful`、`success`、`correct` | `success` | `+0.1` |
| `misleading`、`failure`、`incorrect`、`harmful` | `failure` | `0` |

不支持的结果抛出 `INVALID_ARGUMENT`。失败反馈不扣分，但新反馈仍更新 `outcome` 和时间，可用 [associate()](./02-associate.md) 检索。

更新结果始终限制在 `[0, 1]`：

```text
new_score = min(1, max(0, current_score + adjustment))
```

Episode node 保存以下当前状态：

```json
{
  "score": 0.9,
  "last_feedback_id": "feedback-001",
  "score_updated_at_ms": 1764560000100
}
```

`episode_json` 另存当前 `outcome` 和已应用的 `feedback_ids`。

## 幂等行为

同一个 Episode 重复提交任一已应用的 `feedback_id` 时，返回当前评分和时间，例如：

```json
{
  "updated": false,
  "adjustments": [
    {
      "episode_id": "episode-run-001-2",
      "feedback_id": "feedback-001",
      "score": 0.9,
      "score_updated_at_ms": 1764560000100,
      "idempotent": true
    }
  ]
}
```

评分不会再次增加或减少，EM document 也不会因为这次重复反馈产生新写入。

例如依次提交 A、B、A，第三次不会覆盖 B 的结果。不同 Episode 可以共用同一个反馈 ID。

## `em.data` 通知

至少一项反馈实际更新时，SDK 上报：

```json
{
  "topic": "em.data",
  "schema_version": 1,
  "scope": "current_thread",
  "operation": "reflect",
  "change": "feedback_applied",
  "document_snapshot_seq": 5,
  "wm_namespace": "run-001",
  "wm_cursor_snapshot_seq": 3,
  "delta_ids": [],
  "episode_ids": ["episode-run-001-2"],
  "relation_ids": [],
  "feedback": [
    {
      "episode_id": "episode-run-001-2",
      "feedback_id": "feedback-001",
      "score": 0.9,
      "score_updated_at_ms": 1764560000100,
      "idempotent": false
    }
  ]
}
```

只有重复反馈时，不发送新的成功事件。
