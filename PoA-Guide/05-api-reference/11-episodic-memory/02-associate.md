# WM.associate

`associate()` 读取当前 Thread 的 Episode Graph，并对尚未建边的新节点（`episode_json.associated !== true`）或因 `WM.reflect` 改写 `outcome` 而被标脏的节点增量（重）建入边；若图谱已处于干净态（或传入 `link_relations: false`），则 **0 策略调用、0 写库纯读**。随后筛选直接命中并沿关系扩展一跳。

## 接口

`associate(input?: AssociateInput): Promise<AssociateOutput>`

```typescript
interface AssociateInput {
  readonly query?: string;
  readonly episode_id?: string;
  readonly relation_types?: readonly RelationType[];
  readonly direction?: "outgoing" | "incoming" | "both";
  readonly limit?: number;
  readonly order?: AssociateOrder;
  readonly wm_namespace?: string;
  readonly tags?: readonly string[];
  readonly outcome?: EpisodeOutcome;
  readonly field_path?: string;
  /** 默认 true。传 false 可强制跳过增量建边，仅执行只读检索。 */
  readonly link_relations?: boolean;
}

interface AssociateEpisode {
  readonly episode_id: string;
  readonly delta_id: string;
  readonly episode_json: JsonObject;
  readonly caption: string;
  readonly images: JsonValue[];
  readonly importance: number;
  readonly score: number;
  readonly created_at_ms: number;
  readonly outcome?: EpisodeOutcome | null;
  readonly tags?: readonly string[];
}

interface AssociateEvidence {
  readonly path_id: string;
  readonly relation_id: string;
  readonly source_episode_id: string;
  readonly target_episode_id: string;
  readonly relation: RelationType;
  readonly evidence: JsonValue;
}

interface AssociateOutput {
  readonly episodes: readonly AssociateEpisode[];
  readonly evidence: readonly AssociateEvidence[];
  /** 仅在关联建边策略软失败时返回错误码，不中断检索返回。 */
  readonly association_error?: StrategyErrorCode;
}
```

### 输入字段

- `episode_id` 指定显式种子，当前 Thread 中不存在时抛出 `SCOPE_VIOLATION`。提供 ID 时，其他筛选条件不会移除该种子，也不用于过滤邻居。
- 未指定 ID 时，`query` 按 `episode_json.summary_zh` 与 `caption` 匹配，综合词项重合和完整子串命中。空查询不限制结果。`wm_namespace` 限定命名空间，`tags` 要求包含全部标签，`outcome` 可选 `success`、`failure` 或 `unknown`，`field_path` 匹配变化路径本身或其点分子路径。这些条件共同筛选直接命中，不限制扩展出的邻居。
- `link_relations` 默认 `true`；设为 `false` 跳过增量建边。脏节点重算遭遇策略软失败时返回 `association_error` 并保留原有合法入边。
- 有新增或替换边时，写入后上报 `em.data`（`operation: "associate", change: "relations_added"`）；干净态不写库、不上报。
- `relation_types` 默认包含 `temporal`、`procedural`、`complementary`、`conflicting`。传 `[]` 禁止扩展并清空证据，不排除无边的直接命中。
- `direction` 默认 `both`。相对种子，`outgoing` 从源到目标，`incoming` 从目标回溯源。方向不改变证据中的原始端点。
- `order` 默认 `relevance`，依次按相关性、评分、创建时间降序，最后按 ID 升序。仅扩展命中的相关性为 0。`recent` 按创建时间、终点快照序号、ID 依次降序。

### 数量限制与证据

`limit` 为非负安全整数，默认 64，超过 256 按 256 处理。显式种子固定排首位且不占邻居名额，`limit: 1` 最多返回两条，`limit: 0` 只返回种子。无显式种子时直接命中和邻居共用总量限制，0 返回空结果。

`episodes` 包含情景内容、原始记录 `episode_json`、初始重要性 `importance`、当前 `score` 和可选反馈结果。`evidence` 最多 `limit` 条，只保留两个端点均入选的边，优先为扩展邻居保留证据。一个节点可能对应多条边，也可能没有证据。用 `relation_id` 标识边，按端点 ID 查节点，不要按两个数组的下标配对。

## 示例

先找最近一次失败，再查看哪些旧事件与它冲突。第一次查询关闭扩展，避免把邻居误当成失败记录。

```typescript
import { WM } from "@brainary/poa-sdk";

async function find_conflicts() {
  const em = new WM();
  const { episodes: [failure] } = await em.associate({
    outcome: "failure", order: "recent", relation_types: [], limit: 1,
  });
  if (!failure) return [];
  const { episodes, evidence } = await em.associate({
    episode_id: failure.episode_id,
    direction: "incoming", relation_types: ["conflicting"], limit: 3,
  });
  const by_id = new Map(episodes.map(e => [e.episode_id, e] as const));
  return evidence.map(edge => ({
    source: by_id.get(edge.source_episode_id),
    target: by_id.get(edge.target_episode_id),
    evidence: edge.evidence,
  }));
}
```

即使没有冲突边，第二次查询仍会返回种子；示例函数只返回冲突证据，因此此时结果为 `[]`。
