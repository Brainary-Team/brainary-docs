# 快速开始

本篇展示一个最小的 Episodic Memory 流程。WM 的快照写入沿用 [Working Memory 快速开始](../10-working-memory/00-quickstart.md) 中的方式。这里重点展示三个 EM 公开接口。

## 1. 创建 EM 入口

```typescript
import { WM, text } from "@brainary/poa-sdk";

const em = new WM();
```

`WM` 是 SDK 中的 EM 公开入口。它的三个方法分别对应情景生产、关联召回和反馈更新。

## 2. 准备两个 WM 快照

PoA 先通过 WM 句柄写入两个相邻状态。下面的内容表示业务状态先处于等待，再进入处理中。

```json
{
  "status": "waiting",
  "retry_count": 0,
  "requirement": "两小时内送达"
}
```

```json
{
  "status": "processing",
  "retry_count": 1,
  "requirement": "两小时内送达"
}
```

两个状态必须属于同一个 WM namespace，并且由宿主保存为相邻快照。WM 的具体写入方法、集合声明和提交规则见 [Working Memory](../10-working-memory.md)。

## 3. 调用 `WM.notice`

```typescript
const noticed = await em.notice({
  goal: "处理配送延迟",
});

text(noticed);
```

返回结果类似于：

```json
{
  "created": true,
  "episode_id": "episode-run-001-2",
  "delta_id": "delta-run-001-2",
  "from_snapshot_seq": 1,
  "to_snapshot_seq": 2
}
```

当前调用会消费快照 `1` 和 `2`，生成一条 Delta 和一个 Episode。若当前只有一个快照，调用会推进 EM 游标并返回 `created: false`。若当前已经存在两个可消费的快照，第一次 `notice` 就可以直接生成 Episode。

## 4. 调用 `WM.associate`

```typescript
const associated = await em.associate({
  query: "配送",
  direction: "both",
  limit: 16,
});

text(associated);
```

返回结果包含候选 Episode 和关系 evidence：

```json
{
  "episodes": [
    {
      "episode_id": "episode-run-001-2",
      "delta_id": "delta-run-001-2",
      "text": "",
      "caption": "",
      "images": [],
      "importance": 0.8,
      "score": 0.8,
      "created_at_ms": 1764560000000,
      "episode_json": {}
    }
  ],
  "evidence": []
}
```

只有至少两个 Episode，且它们满足关系判定条件时，`evidence` 才会包含关系边。完整的关系示例见 [完整示例](07-examples.md)。

## 5. 调用 `WM.reflect`

```typescript
const feedback = await em.reflect({
  episode_id: noticed.episode_id,
  feedback_id: "feedback-001",
  result: "helpful",
});

text(feedback);
```

返回结果类似于：

```json
{
  "updated": true,
  "adjustments": [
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

再次提交相同的 `feedback_id`：

```typescript
const repeated = await em.reflect({
  episode_id: noticed.episode_id,
  feedback_id: "feedback-001",
  result: "helpful",
});

text(repeated);
```

这次返回 `idempotent: true`，Episode 的评分不会重复增加。

## 相关文档

- [WM.notice](01-notice.md)
- [WM.associate](02-associate.md)
- [WM.reflect](03-reflect.md)
- [EM document](04-document.md)
