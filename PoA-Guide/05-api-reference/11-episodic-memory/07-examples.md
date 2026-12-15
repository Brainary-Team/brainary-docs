# 完整示例

## 函数策略：只关联同一次登录流程

不需要模型。先在新 Run 中写入一份[工作记忆](../10-working-memory/00-quickstart.md)作为基线。将业务写入函数传给 `record_login`，每次调用它都应写入并等待一个新的 WM 快照。示例假定当前 Run 只有一次登录流程。

```typescript
import { WM } from "@brainary/poa-sdk";

export async function record_login(write_phase: (phase: string) => Promise<void>) {
  const wm = new WM({
    association: ({ incoming, candidates }) => {
      const failed = candidates.find(item => item.tags.includes("login-failed"));
      if (!failed || !incoming.tags.includes("login-retry")) {
        return { relations: [] };
      }
      return { relations: [{
        source_episode_id: failed.episode_id,
        relation: "procedural",
        reason: "登录失败后重试",
      }] };
    },
  });
  await wm.notice(); // 消费初始快照
  await write_phase("failed");
  const failure = await wm.notice({ text: "登录失败", tags: ["login-failed"] });
  await write_phase("download");
  const download = await wm.notice({ text: "下载帮助文档", tags: ["download"] });
  await write_phase("retry");
  const retry = await wm.notice({ text: "重新登录", tags: ["login-retry"] });
  if (!retry.episode_id) return { failure, download, retry };

  const recall = await wm.associate({
    episode_id: retry.episode_id, direction: "incoming",
    relation_types: ["procedural"], limit: 3,
  });
  const evidence = recall.evidence.filter(edge =>
    edge.source_episode_id === failure.episode_id &&
    edge.target_episode_id === retry.episode_id);
  return { failure, download, retry, recall, evidence };
}
```

省略 `delta` 使用内置差异计算。即使三个快照都改变了 `phase`，下载事件也只记节点，不连边。重试的 `notice` 创建从失败到重试的边，`em.data` 的 `episode_created` 通知在 `relation_ids` 中带回边 ID。[associate](02-associate.md) 只读，不再发建边通知。种子不占三个邻居的名额，本例只有一个匹配邻居。证据按两个端点匹配，不能按节点数组下标取。

业务确认重试有帮助后再提交反馈；相同反馈 ID 的立即重试不会再次加分或再次发出 `feedback_applied`。

```typescript
import { WM } from "@brainary/poa-sdk";

export function mark_helpful(wm: WM, episode_id: string) {
  return wm.reflect({ episode_id, feedback_id: `helpful-${episode_id}`, result: "helpful" });
}
```

## 空 Delta：不记录阶段切换

如果只关心显式正文或图片，可以主动忽略所有结构变化。下面的函数在已有基线、仅 `phase` 变化后调用。

```typescript
import { WM } from "@brainary/poa-sdk";

export async function skip_phase() {
  const wm = new WM({
    delta: async () => ({ changes: [], analysis: { summary: "", topics: [] } }),
    association: () => ({ relations: [] }),
  });
  return wm.notice();
}
```

此时 `created` 为 `false`，两个 ID 均为 `null`，只发 `cursor_advanced`。若在消费同一变化前改用 `wm.notice({ text: "用户确认重试" })`，则创建事件但不建边。已消费后补调不会重新处理同一快照。若只想跳过单次建边，用 `link_relations: false`，Delta 仍会执行。

## 混合策略与双 Agent

直接传入业务已配置的 Agent。以下两种配置任选一种，不要用两个实例重复消费相同快照。

```typescript
import { WM, type Agent } from "@brainary/poa-sdk";

export function mixed(delta: Agent) {
  return new WM({ delta, association: () => ({ relations: [] }) });
}

export function dual(delta: Agent, association: Agent) {
  return new WM({ delta, association });
}
```

双 Agent 分临时会话串行执行，每阶段至多一次。没有事件或候选时不调用建边 Agent。Delta 的前后观察可能包含未变化的敏感字段，应在写入 WM 前脱敏。策略内部不要等待同一队列上的 EM 操作，否则可能相互等待。

分别检查 `delta_error` 和 `association_error`，两者可能同时出现。前者表示回退内置 Delta，后者表示本批不建边。请求大小、超时及存储异常见[错误处理](06-errors.md)。

## 迁移旧调用

- `new WM()` 仍可用；弃用的是省略 `association` 时的隐式旧建边规则，不是内置 Delta。替换策略不会重算历史图。
- 使用 `delta` 同时决定结构与语义。`semantic_delta` 是[节点数据](04-document.md)，不是构造参数；没有公开的 `agent_association` 工厂。
- 图片改用 `notice({ images: [{ image_url: "https://example.org/receipt.png", caption: "回执" }] })`，不再从 `em_context.images` 自动采集。
- 删除旧的 `budget` 参数。SDK `554121e` 仅校验 `until_seq` 为正安全整数，实际仍以最新快照为目标。需要逐步记录时，每次写入后都应等待 [notice](01-notice.md) 完成，再写下一份快照。
