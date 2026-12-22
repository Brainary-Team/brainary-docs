# EM API 变更说明（关联建边归位与评分反思策略化）

本文汇总 `brainary-poa-sdk` [PR #75](https://github.com/Brainary-Team/brainary-poa-sdk/pull/75)（以及同期合并的 [PR #69 `8c36c4c`](https://github.com/Brainary-Team/brainary-poa-sdk/commit/8c36c4c)）对 Episodic Memory（EM）公开 API 与行为的变更，供下游 PoA 适配参考。

关联技术设计：[TD][Draft]EM 关联建边归位与反思策略化（https://ncn30t7bl7ly.feishu.cn/wiki/MgPewe51Iid5ejkhgEwcjtJnnde）

## 一、删除

以下字段与类型不再提供，无兼容别名，下游需直接删除或迁移：

- **`ReflectResult` 类型**（原 7 个英文枚举值：`helpful`、`success`、`correct`、`misleading`、`failure`、`incorrect`、`harmful`）。
- **`ReflectInput.result`、`ReflectInput.feedback`、`ReflectItem.result`**（统一改为 `outcome: EpisodeOutcome`）。
- **`SenseInput.link_relations`、`SenseOutput.association_error`**（已迁移至 `AssociateInput` / `AssociateOutput`）。
- **PR #69 `8c36c4c` 已移除**：`SenseInput.text`、`SenseInput.images`、`props.text`、`episode_json.text` 及 `em_context.images` 采集（改从 WM 顶层 `episodic_images` 列表读取）。

## 二、替换与行为调整

| 变更前 | 变更后 | 说明 |
| --- | --- | --- |
| `WM.notice()` 内执行增量建边，`em.data` 的 `notice` 事件携带 `relation_ids` | `WM.notice()` 仅产出裸 Episode 与 Delta（`relation_ids: []`）；建边归位至 `WM.associate()` | 高频写入不再被耗时的建边 `Agent` 阻塞；有新增/替换边时上报 `operation: "associate", change: "relations_added"` |
| `WM.associate()` 始终纯只读 | 仅对新节点或 `outcome` 变更标脏的节点增量建边；干净态 **0 策略调用、0 写库纯读** | `associated?: true` 存在开放对象 `episode_json` 内，零 `EM_SCHEMA` 升级；脏节点重算软失败时保留原入边 |
| `EpisodeOutcome = "success" \| "failure"` | `EpisodeOutcome = "success" \| "failure" \| "unknown"` | `"unknown"` 表示已评估但结果不确定，不调分，可在 `WM.associate({ outcome: "unknown" })` 中筛选 |
| `WM.reflect()` 显式传 `result` / `feedback`；`failure` 不扣分（`+0.1` / `0`） | 显式传 `outcome: EpisodeOutcome`，默认套用**防马太效应调分曲线**（`k = 0.2`） | `success → s + 0.2*(1-s)`，`failure → s - 0.2*s`，`unknown → s`；`importance` 与 `score` 严格保持在 `[0, 1]` 闭区间 |
| `WM.notice({ until_seq })` 仅校验不生效 | 按 `min(until_seq, latest.snapshot_seq)` 分段消费 | 可在多帧连续提交后按序分段生产情景 |
| 从 `em_context.images` 或 `notice({ images })` 采集图片 | 从 WM 顶层 `episodic_images` 列表提取（`image_url` + `caption`） | 仅写入当帧图片；非空说明按换行拼接为 `caption` |

## 三、新增

- **`WMOptions.importance_threshold?: number`**（默认 `0`，范围 `[0, 1]`）：`WM.notice()` 产出情景的 `importance` 低于该阈值时，仅推进 `wm_cursor`（上报 `cursor_advanced`），不写入 Episode 和 Delta。
- **`AssociateInput.link_relations?: boolean`**（默认 `true`）：传 `false` 可强制跳过本次 `WM.associate()` 的增量建边，仅执行只读检索。
- **`AssociateOutput.association_error?: StrategyErrorCode`**：关联策略软失败错误码，不中断检索返回。
- **`WMOptions.reflection?: ReflectionStrategy | Agent`**：对称于 `delta` 与 `association` 的反思策略扩展点，支持自定义函数或隔离 `Agent`（不可信数据防注入、短别名、8 KiB 自动分批、入参无损深拷贝隔离）。
- **`ReflectionRequest` / `ReflectionDecision` / `ReflectionStrategy`**：
  - `ReflectionDecision = { episode_id, delta?, score?, outcome? }`；
  - `delta`（相对增减，最终 `clamp(0, 1)`）与 `score`（绝对 `[0, 1]`）互斥，至少提供 `delta / score / outcome` 之一；
  - `outcome` 与 `score` 彻底解耦：省略 `outcome` 时保持原有 `outcome` 不变，且**不触发** `associated` 局部标脏；仅当 `outcome` 实际变化（含 `"failure" → "unknown"`）时标脏同 `wm_namespace` 后续节点。
- **`ReflectOutput.reflection_error?: StrategyErrorCode`**：策略反思软失败错误码（含非法决策、超时、超限等），不抛未捕获异常。
- **策略模式多轮调分（`input.feedback_id`）**：不传时默认使用 `reflection:{episode_id}` 并跳过已有任意 `feedback_ids` 的节点；显式传入 `feedback_id`（内部统一加 `reflection:` 前缀隔离前台显式反馈）可对未应用过该轮 ID 的节点持续加减分。

## 四、迁移示例

```typescript
import { WM } from "@brainary/poa-sdk";

const wm = new WM({
  importance_threshold: 0.4,
  association: ({ incoming, candidates }) => {
    const failed = candidates.find((c) => c.outcome === "failure");
    return {
      relations: failed && incoming.tags.includes("retry")
        ? [{ source_episode_id: failed.episode_id, relation: "conflicting" }]
        : [],
    };
  },
  reflection: ({ candidates }) =>
    candidates.map((ep) => ({
      episode_id: ep.episode_id,
      delta: ep.tags?.includes("verified") ? 0.15 : -0.1,
      outcome: ep.tags?.includes("verified") ? "success" : "unknown",
    })),
});

// 1. 仅生产裸节点；importance < 0.4 时只推进游标
const ep = await wm.notice({ goal: "完成登录", tags: ["retry", "verified"] });

// 2. 增量建边 + 检索（干净态 0 策略调用、0 写库）
const recalled = await wm.associate({ query: "登录" });

// 3a. 策略模式（单轮幂等；换 feedback_id 可多轮调分）
await wm.reflect({ wm_namespace: "run-001" });
await wm.reflect({ wm_namespace: "run-001", feedback_id: "eval-round-2" });

// 3b. 显式反馈模式（不再使用 result，统一传 outcome）
if (ep.episode_id !== null) {
  await wm.reflect({
    episode_id: ep.episode_id,
    feedback_id: "manual-1",
    outcome: "success", // 默认防马太效应：s + 0.2 * (1 - s)
  });
}
```
