# WM.reflect

`WM.reflect` 根据实际使用结果更新 Episode 的当前评分和反馈状态。它记录已应用的反馈 ID 和当前结果，不保存逐次评分历史，也不重算历史边。

下列示例假设 `em` 为已创建的 `WM` 实例，示例 ID 请替换为当前 Thread 的真实 ID。

## 接口

```typescript
type EpisodeOutcome = "success" | "failure" | "unknown";

interface ReflectInput {
  readonly episode_id?: string;
  readonly feedback_id?: string;
  readonly outcome?: EpisodeOutcome;
  readonly items?: readonly ReflectItem[];
  readonly from_snapshot_seq?: number;
  readonly to_snapshot_seq?: number;
  readonly wm_namespace?: string;
}

interface ReflectItem {
  readonly episode_id: string;
  readonly feedback_id: string;
  readonly outcome: EpisodeOutcome;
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
  /** 仅在策略反思失败时返回错误码，不抛未捕获异常。 */
  reflection_error?: StrategyErrorCode;
}

interface ReflectionRequest {
  readonly candidates: readonly AssociateEpisode[];
  readonly evidence: readonly AssociateEvidence[];
}

interface ReflectionDecision {
  readonly episode_id: string;
  /** 相对增减分（正加负减），与 score 互斥；最终按 [0, 1] clamp。 */
  readonly delta?: number;
  /** 直接设定绝对分值（必须在 [0, 1] 内），与 delta 互斥。 */
  readonly score?: number;
  /** 可选、与 score 解耦的事实标签；省略时不改原 outcome、不触发 associated 标脏。 */
  readonly outcome?: EpisodeOutcome;
}

type ReflectionStrategy = (
  request: ReflectionRequest,
) => readonly ReflectionDecision[] | Promise<readonly ReflectionDecision[]>;

class WM {
  reflect(input?: ReflectInput): Promise<ReflectOutput>;
}
```

### 单条输入

单条反馈使用以下字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `episode_id` | `string` | 当前 Thread 中的 Episode ID。 |
| `feedback_id` | `string` | 本次反馈的幂等 ID。 |
| `outcome` | `EpisodeOutcome` | 评估结果：`success`（加分）、`failure`（扣分）、`unknown`（不变分）。 |

调用单条反馈时，`episode_id`、`feedback_id` 和 `outcome` 必须同时提供。

```typescript
const result = await em.reflect({
  episode_id: "episode-run-001-2",
  feedback_id: "feedback-001",
  outcome: "success",
});
```

### 批量输入

批量反馈使用 `items`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `items` | `ReflectItem[]` | 每项包含 `episode_id`、`feedback_id` 和 `outcome`。 |
| `items[].episode_id` | `string` | 当前 Thread 中的 Episode ID。 |
| `items[].feedback_id` | `string` | 当前项的幂等 ID。 |
| `items[].outcome` | `EpisodeOutcome` | 当前项的评估结果。 |

```typescript
const result = await em.reflect({
  items: [
    {
      episode_id: "episode-1",
      feedback_id: "feedback-1",
      outcome: "success",
    },
    {
      episode_id: "episode-2",
      feedback_id: "feedback-2",
      outcome: "failure",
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
| `reflection_error` | `StrategyErrorCode \| undefined` | 策略反思软失败时返回的错误码。 |

### 策略模式（`WMOptions.reflection`）

未传显式反馈（`outcome` / `items` / `snapshot` 区间）且配置了 `WMOptions.reflection`（函数或 `Agent`）时，自动评估候选 Episode：

- 默认跳过已有任意 `feedback_ids` 的节点；显式传 `input.feedback_id`（内部自动加 `reflection:` 前缀隔离前台显式反馈）可支持多轮持续加减分与同 ID 幂等去重；
- 策略自由返回 `delta`（相对增减，最终 `clamp(0, 1)`）或 `score`（绝对 `[0, 1]`），两者互斥；
- `outcome` 与 `score` 解耦：省略 `outcome` 不改原值、**不触发** `associated` 标脏；仅当 `outcome` 实际变化（含 `"failure" → "unknown"`）时标脏同 `wm_namespace` 后续节点；
- 无策略且无显式反馈时安全返回 `{ updated: false, adjustments: [] }`。
- `Agent` 模式自动添加防注入指令、短别名（`c1, c2, ...`）与 8 KiB 分批调用；入参经无损深拷贝隔离，防止篡改内部节点状态。

### 按快照区间反馈

优先级为非空 `items`、区间、单条；传空数组会报错。区间按 Episode 的终点快照序号匹配，两个端点均为正安全整数，包含边界，起点不能大于终点。省略 `wm_namespace` 会覆盖当前 Thread 内所有匹配的命名空间。

```typescript
const range = await em.reflect({
  wm_namespace: "run-001", from_snapshot_seq: 2, to_snapshot_seq: 5,
  feedback_id: "review-001", outcome: "success",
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
- outcome 是否属于 `EpisodeOutcome`（`"success" | "failure" | "unknown"`）。

跨 Thread 使用 Episode ID 会返回 `SCOPE_VIOLATION`。

### consolidate

显式调用路径仅接受 `EpisodeOutcome` 三态枚举；非法值抛出 `INVALID_ARGUMENT`。默认调分策略采用对称的**防马太效应（均值回归）**公式（`k = 0.2`，严格保持在 `[0, 1]` 闭区间内）：

| `outcome` | `outcome` 落盘值 | 默认评分公式（`k = 0.2`） |
| --- | --- | --- |
| `"success"` | `"success"` | `s + 0.2 * (1 - s)`（高分加分难、低分易恢复） |
| `"failure"` | `"failure"` | `s - 0.2 * s`（高分扣分狠、低分难扣；负向不隐藏召回） |
| `"unknown"` | `"unknown"` | `s`（保持不变） |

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
