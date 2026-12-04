# 错误处理

EM 错误分为 SDK 错误和 Rust Memory API 错误。调用方应根据稳定的 `code` 判断错误类型，不应依赖 `message` 文本。

SDK 会保留 Rust 返回的错误 `code` 和 `details`。存储响应格式错误时，SDK 返回 `STORAGE_RESPONSE_INVALID`。

## SDK 错误

| code | 触发条件 | details 示例 |
| --- | --- | --- |
| `STATE_UNAVAILABLE` | 当前 WM document 不存在，或 goal、`em_context.images` 结构非法。 | `{ "field": "em_context.images" }` |
| `SNAPSHOT_NOT_FOUND` | `WM.notice` 需要读取的 WM snapshot 不存在，或 Memory API 读取的 EM 历史 snapshot 不存在。 | `{ "snapshot_seq": 12 }` |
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

SDK 不会把缺失的历史 snapshot 当作空基线，也不会推进 EM 游标。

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

### 图片上下文非法

```json
{
  "code": "STATE_UNAVAILABLE",
  "message": "em_context.images must be a WM list",
  "details": {
    "field": "em_context.images"
  }
}
```

`em_context.images` 必须使用已有 WM list 结构，entry 的 `value.image_url` 必须是非空字符串，图片对象中的字段值必须是字符串。

## 处理原则

- 先按 `code` 分类，再读取 `details`。
- 不把 `message` 当作稳定协议字段。
- `SNAPSHOT_NOT_FOUND` 时不推进游标。
- `STORAGE_BUSY` 可以由上层决定是否稍后重试。
- `SCOPE_VIOLATION` 不应通过修改 ID 或 namespace 绕过。
- `STORAGE_RESPONSE_INVALID` 表示宿主响应与协议不一致，需要检查运行时版本。
