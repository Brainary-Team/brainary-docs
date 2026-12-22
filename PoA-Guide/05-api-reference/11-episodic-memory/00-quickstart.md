# 快速开始：记录变化并召回情景

假设配送请求从 `waiting` 变为 `processing`。要记录这一变化，在同一个 Run 中先提交等待状态，再提交处理状态。两次写入之间可以调用 `notice()` 建立基线；如果首次调用时已有多个快照，SDK 会比较最早可用状态与最新状态。写入方法见 [Working Memory 快速开始](../10-working-memory/00-quickstart.md)。

## 记录与检索

以下示例在具备 WM 宿主的 PoA 内执行。它保留内置 Delta，用函数明确选择不建边，不调用模型。请在提交处理状态后运行；若游标已追上最新快照，重复调用不会再创建事件。

```typescript
import { WM, text } from "@brainary/poa-sdk";

const em = new WM({ association: () => ({ relations: [] }) });
const event = await em.notice({
  goal: "处理配送延迟",
  tags: ["delivery"],
});

if (event.episode_id !== null) {
  const { episodes, evidence } = await em.associate({
    episode_id: event.episode_id,
    order: "recent",
    limit: 3,
  });
  // episodes[0] 是指定的情景。沿已有关系最多再取三个邻居。
  text({ seed: episodes[0].episode_id, neighbors: episodes.length - 1, edges: evidence.length });
}
```

`associate()` 会仅对新节点或 `outcome` 变更标脏的节点增量建边；干净态重复调用不会触发策略或写库。需要暂不建边时，在单次 `associate` 传 `link_relations: false`。若只想知道当前规模，调用 `await em.stats()`。

## 反馈与重试

延续上例。业务确认这条记忆有帮助后，使用稳定的反馈 ID。重试同一次反馈时复用原 ID，不要生成一个新 ID。

```typescript
if (event.episode_id !== null) {
  const result = await em.reflect({
    episode_id: event.episode_id,
    feedback_id: `delivery-helpful-${event.episode_id}`,
    outcome: "success",
  });
  // result.adjustments 包含分数和本次反馈是否幂等。
}
```

## 下一步

- [自定义 Delta 与阈值](01-notice.md)：配置 `importance_threshold` 和 `delta` 策略，并检查 `delta_error`。
- [增量建边、召回与证据](02-associate.md)：检查 `association_error`，按边的两个端点匹配情景，而不是按数组下标匹配。
- [反馈与反思策略](03-reflect.md) · [完整示例](07-examples.md) · [API 变更说明](08-api-changes.md)
