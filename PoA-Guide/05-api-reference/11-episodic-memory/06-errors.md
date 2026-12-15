# 错误处理

先区分 `notice` 正常返回的策略错误和调用抛出的异常。前者可能已经写入事件，不要仅因看到错误码就重试。

## 策略错误：检查返回值

- `delta_error`：本次改用内置 Delta，仍可能进入建边阶段。
- `association_error`：保留新事件，本批不建边，也不调用旧规则补边。两个字段可能同时出现。
- 合法的空 `changes` 或 `relations` 不是错误。是否生成事件看 `created` 和 `episode_id`，而不是错误字段。

两阶段共用以下错误码：

- `invalid_decision`：决策不符合约束，例如虚构变化、引用候选之外的节点。
- `strategy_failed`：策略函数抛错或异步失败。
- `invalid_response`：Agent 没有返回可解析的有效响应；`agent_failed`：执行失败或未正常完成。
- `agent_timeout`：执行器单次等待超过 10 秒；超时后清理失败则为 `agent_cleanup_failed`。10 秒不是整个 `notice` 的耗时上限。
- `request_too_large`：Agent 请求超过 8 KiB。Delta 不截断前后观察，直接回退；建边先按完整字段和候选裁剪。

## SDK 异常

按异常的 `code` 分支，结合 `details` 定位。SDK 保留宿主错误码和详情。

| code | 触发条件 | details 示例 |
| --- | --- | --- |
| `STATE_UNAVAILABLE` | 当前 WM document 不存在，或 `notice.goal` 不是字符串。 | `{ "field": "goal" }` |
| `INVALID_ARGUMENT` | `notice` 图片不合规，或 `until_seq` 不是正安全整数。 | `{ "field": "images[0].image_url" }` |
| `SNAPSHOT_NOT_FOUND` | 直接读取不存在的历史 snapshot。 | `{ "snapshot_seq": 12 }` |
| `STORAGE_ERROR` | EM document 不是合法对象、结构不完整、Graph 引用不存在或数据关系损坏。 | `{ "reason": "missing_wm_cursor" }` |
| `STORAGE_RESPONSE_INVALID` | Rust 返回的 response 缺少字段或字段类型错误。 | `{ "name": "memory.read.snapshot_seq" }` |
| `SCOPE_VIOLATION` | Episode ID 不属于当前 Thread，或尝试跨 Thread 访问。 | `{ "episode_id": "episode-001" }` |

## Memory API 错误

| code | 触发条件 |
| --- | --- |
| `INVALID_ARGUMENT` | 请求字段类型、分区或参数形状非法。 |
| `INVALID_DATA` | `memory.write` 的 data 不是顶层 JSON object，或 data 不满足 Memory API 的基础输入规则。 |
| `INVALID_SCHEMA` | `memory.register_schema` 的 Schema 不是合法 JSON Schema 2020-12。 |
| `SCHEMA_ALREADY_REGISTERED` | 当前 document 已经注册 Schema。 |
| `SCHEMA_NOT_REGISTERED` | 当前分区没有注册 Schema。 |
| `SNAPSHOT_NOT_FOUND` | 指定历史 snapshot 不存在或已经被 retention 淘汰。 |
| `DATA_TOO_LARGE` | document 超出 Memory API 数据大小限制。 |
| `SCHEMA_TOO_LARGE` | Schema 超出 Memory API Schema 大小限制。 |
| `PARTITION_READ_ONLY` | 对只读分区执行写操作。 |
| `STORAGE_BUSY` | 存储暂时不能接受请求。 |
| `STORAGE_ERROR` | 底层存储失败或记录损坏。 |

## 常见错误示例

### 当前 WM 不可用

```json
{
  "code": "STATE_UNAVAILABLE",
  "message": "WM document is unavailable",
  "details": {}
}
```

`WM.notice` 无法从没有 WM document 的运行上下文生产情景。调用方需要先完成 WM Schema 注册和数据写入。

### 历史 snapshot 不存在

```json
{
  "code": "SNAPSHOT_NOT_FOUND",
  "message": "snapshot 12 was not found",
  "details": {
    "snapshot_seq": 12
  }
}
```

直接读取历史版本可能抛出此异常。`notice` 查找基线时会处理该错误：游标快照被淘汰后，从游标之后最早可用的快照重新比较。若生成 Delta，`delta_json.gap` 记录 `previous_cursor_seq` 和 `evicted_before_seq`；若只剩目标快照，就只推进游标。

### EM document 损坏

```json
{
  "code": "STORAGE_ERROR",
  "message": "EM document is invalid",
  "details": {
    "reason": "missing_wm_cursor"
  }
}
```

SDK 不会用损坏 document 覆盖现有数据。需要修复或删除当前 Thread 的 EM document 后重新开始。

### 显式图片参数非法

```json
{
  "code": "INVALID_ARGUMENT",
  "message": "WM.notice images item image_url must be a non-empty string",
  "details": {
    "field": "images[0].image_url"
  }
}
```

`notice({ images })` 接受普通数组，每项的 `image_url` 必须是非空字符串，图片对象中的字段值必须是字符串。

## 处理原则

- 先按 `code` 分类，再读取 `details`。
- 不把 `message` 当作稳定协议字段。
- `STORAGE_BUSY` 可以由上层决定是否稍后重试。
- `SCOPE_VIOLATION` 不应通过修改 ID 或 namespace 绕过。
- `STORAGE_RESPONSE_INVALID` 表示宿主响应与协议不一致，需要检查运行时版本。
