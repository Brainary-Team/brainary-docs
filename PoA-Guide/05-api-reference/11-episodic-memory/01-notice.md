# WM.notice

`WM.notice` 是 EM 的情景生产入口。它读取当前 WM 的快照，根据 WM 游标消费相邻快照，生成结构化 Delta、semantic Delta 和 Episode，并按重要性计算结果写入当前 Thread 的 EM document。

## 接口

```typescript
interface SenseInput {
  budget?: number;
  goal?: string;
}

interface SenseOutput {
  created: boolean;
  episode_id: string | null;
  delta_id: string | null;
  from_snapshot_seq: number | null;
  to_snapshot_seq: number | null;
}

class WM {
  notice(input?: SenseInput): Promise<SenseOutput>;
}
```

### 输入字段

| 字段 | 类型 | 默认行为 | 说明 |
| --- | --- | --- | --- |
| `budget` | `number \| undefined` | `64` | 非负安全整数，最大值为 `256`。`0` 时不访问 EM。 |
| `goal` | `string \| undefined` | 未提供 | 只参与本次 task relevance 计算，不写入 EM。 |

`goal` 不是 WM 字段，也不会进入 `em_context`、Delta、Episode 或 EM document。未提供 `goal` 时 task relevance 为 `0`，importance 会去除 task relevance 权重并重新归一化其它评分项。

### 输出字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `created` | `boolean` | 本次是否创建 Episode。 |
| `episode_id` | `string \| null` | 新 Episode 的 ID。没有创建时为 `null`。 |
| `delta_id` | `string \| null` | 新 Delta 的 ID。没有创建时为 `null`。 |
| `from_snapshot_seq` | `number \| null` | 本次消费的前一个快照序号。 |
| `to_snapshot_seq` | `number \| null` | 本次消费到的快照序号。 |

## 情景来源

当前版本只读取 `Kind::Wm` 的 WM snapshot。

- DMN 不参与情景生产。
- OS、ENV 等独立场景信息不参与情景生产。
- SDK 不调用其它 agent 生成 Diff 或 semantic Delta。
- 结构化 Diff 和 semantic Delta 都由 SDK 的纯代码逻辑生成。

WM document 属于当前 Run，EM document 属于当前 Thread。EM document 中的 `wm_cursor` 保存最近一次已经消费的 WM namespace 和 snapshot 序号。

## 快照消费

### 单个快照

如果当前 WM 只有一个可用快照，SDK 没有前后状态可以比较。`WM.notice` 只把游标推进到该快照，不创建 Delta 和 Episode：

```json
{
  "created": false,
  "episode_id": null,
  "delta_id": null,
  "from_snapshot_seq": null,
  "to_snapshot_seq": 1
}
```

### 已有两个快照

如果当前 WM 已经有两个相邻快照，第一次 `WM.notice` 会直接消费这两个快照，生成一个 Delta 和一个 Episode。游标不是必须先经过一次空初始化调用的门槛。

### 落后多个快照

如果 WM 已经比 EM 游标领先多个快照，每次 `WM.notice` 只消费下一对相邻快照。它不会跳过中间状态：

```text
cursor = 3
available = 4, 5, 6

notice 1 处理 3 → 4
notice 2 处理 4 → 5
notice 3 处理 5 → 6
```

如果 WM namespace 发生变化，SDK 将新 Run 的快照序列作为新的消费序列，同时保留当前 Thread 中已有的 Delta 和 Episode Graph。

## 情景生产阶段

一次有变化的 `WM.notice` 按以下顺序执行：

```text
读取当前 WM snapshot
    ↓
读取 cursor 对应的历史 snapshot
    ↓
过滤 Case 级字段和 em_context
    ↓
读取 em_context.images
    ↓
生成结构化 Delta
    ↓
生成 semantic Delta
    ↓
构造 Episode JSON
    ↓
计算 importance 和初始 score
    ↓
整体写入 EM document
    ↓
上报 em.data
```

### 过滤字段

以下字段不进入 `original_observation`，也不参与结构化 Diff：

- `question`
- `question_zh`
- `evaluation`
- `checkpoints`
- `title`
- `subtitle`
- `dataset`
- `source`
- `em_context`

`em_context` 只提供情景生产所需的图片数据。`goal` 从 `WM.notice` 参数读取，因此不会出现在 WM 快照或 Episode 中。

## 结构化 Delta

Delta 表示两个 WM snapshot 之间的代码级变化：

```json
{
  "schema_version": 1,
  "changes": [
    {
      "kind": "increased",
      "field_path": ["retry_count"],
      "old_value": 0,
      "new_value": 1
    }
  ]
}
```

变化类型由字段值和字段类型决定：

| `kind` | 触发条件 |
| --- | --- |
| `added` | 字段在新快照中出现，旧快照中不存在。 |
| `removed` | 字段在旧快照中出现，新快照中不存在。 |
| `increased` | 数值字段增加。 |
| `decreased` | 数值字段减少。 |
| `supplemented` | 字符串字段内容补充。 |
| `changed` | 其它值变化。 |

字段路径使用字符串数组，例如：

```json
["profile", "status"]
```

## semantic Delta

semantic Delta 不使用模型或其它 agent 做推断。SDK 根据结构化变化生成稳定的文字说明和证据路径：

```json
{
  "schema_version": 1,
  "changes": [
    {
      "kind": "supplemented",
      "field_path": ["original_observation", "requirement"],
      "old_value": "两小时内送达",
      "new_value": "两小时内送达，并在到达前电话联系",
      "meaning": "字段 original_observation.requirement 由“两小时内送达”补充为“两小时内送达，并在到达前电话联系”",
      "evidence_paths": [["original_observation", "requirement"]]
    }
  ],
  "analysis": {
    "summary": "字段发生补充",
    "topics": [],
    "state_transition": {
      "fields": [
        {
          "field_path": ["original_observation", "requirement"],
          "kind": "supplemented",
          "from": "两小时内送达",
          "to": "两小时内送达，并在到达前电话联系"
        }
      ]
    }
  }
}
```

`meaning` 由字段变化堆叠生成，不依赖固定的字段名主题映射。图片字段变化继续使用同一套字段变化逻辑。

## 图片和 caption

图片数据放在 WM snapshot 的 `em_context.images` 中。它使用已有的 WM list 结构，不在 SDK 中重新定义图片专用类型：

```json
{
  "em_context": {
    "images": {
      "entries": [
        {
          "item_id": "image-1",
          "value": {
            "image_url": "image-token-or-url",
            "caption": "仓库等待区",
            "image_type": "photo"
          }
        }
      ]
    }
  }
}
```

当前校验规则如下：

- `em_context.images` 必须是 WM list。
- 每个 entry 的 `value` 必须是 object。
- 图片对象的字段值必须是字符串。
- `image_url` 必须是非空字符串。
- 没有图片时不写入 `em_context.images`。
- SDK 不下载图片，不做 OCR，不做像素识别，也不调用视觉模型。

图片对象会按原始顺序保存到 Episode。每个图片对象的 `caption` 会按顺序追加到 `episode.text`：

```text
原始正文
仓库等待区
订单箱外观
```

空 caption 不产生空行。图片仍然保存在 `episode_json.images` 和 node 的 `props.images` 中。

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

- `novelty` 使用当前 `episode.text + episode.caption` 与历史 Episode 文本的 token Jaccard 相似度计算。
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

只推进游标时，`change` 为 `cursor_advanced`，`delta_ids` 和 `episode_ids` 为空。预算为 `0`、没有写入或写入失败时不发送成功事件。
