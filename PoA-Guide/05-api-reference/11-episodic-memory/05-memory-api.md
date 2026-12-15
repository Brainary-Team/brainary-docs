# Memory API 存储协议

Rust 宿主通过统一 Memory API 保存 EM document。SDK 负责情景生产、Diff、semantic Delta、评分和 Graph 更新，Rust 负责作用域、Schema、document、snapshot 和 Thread 删除清理。

EM 使用：

```json
{
  "partition": "em"
}
```

调用者不传入 EM namespace。Rust 根据当前可信运行上下文中的 Thread 生成 document key。

## 作用域

| 分区 | document owner | namespace 来源 | 调用者是否可传 namespace |
| --- | --- | --- | --- |
| `wm` | 当前 Run | 当前 Run | 按 WM 规则 |
| `em` | 当前 Thread | 当前 Thread | 不允许伪造 |
| `ltm` | PoA namespace | 调用者 namespace | 按 LTM 规则 |

同一 Thread 的多个 Run 共享 EM document。不同 Thread 不能读取、写入或删除彼此的 EM。

## memory.register_schema

注册当前 Thread 的 EM Schema。一个 document 只能注册一次 Schema，后续重复注册返回 `SCHEMA_ALREADY_REGISTERED`。

### 输入

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `partition` | `string` | 当前为 `em`。 |
| `schema` | `object` | JSON Schema 2020-12 Schema。 |

```json
{
  "partition": "em",
  "schema": {
    "type": "object",
    "required": ["schema_version", "wm_cursor", "deltas", "graph"],
    "properties": {
      "schema_version": { "type": "integer", "const": 1 },
      "wm_cursor": { "type": ["object", "null"] },
      "deltas": { "type": "object" },
      "graph": { "type": "object" }
    },
    "additionalProperties": false
  }
}
```

### 返回

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `accepted` | `boolean` | 成功时为 `true`。 |
| `partition` | `string` | `em`。 |
| `namespace` | `string` | 当前 Thread 的 EM namespace。 |
| `accepted_bytes` | `number` | Schema 的 UTF-8 字节数。 |
| `snapshot_seq` | `number` | 注册产生的初始 document snapshot。 |

```json
{
  "accepted": true,
  "partition": "em",
  "namespace": "thread-001",
  "accepted_bytes": 2048,
  "snapshot_seq": 1
}
```

SDK 在第一次 `WM.notice` 时先调用 `memory.read_schema`。只有在返回 `SCHEMA_NOT_REGISTERED` 时才调用 `memory.register_schema`。

## memory.read

读取当前 EM document 或指定历史 document snapshot。

### 输入

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `partition` | `string` | 当前为 `em`。 |
| `snapshot_seq` | `number \| undefined` | 未提供时读取当前 document，提供时读取指定历史 snapshot。 |

当前协议不接受 `encoding` 字段。`data` 以原始 JSON value 返回。

```json
{
  "partition": "em",
  "snapshot_seq": 3
}
```

### 返回

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `partition` | `string` | `em`。 |
| `namespace` | `string` | 当前 Thread 的 EM namespace。 |
| `data` | `object \| null` | Document 内容，刚注册或被 delete 后可以为 `null`。 |
| `snapshot_seq` | `number` | 实际读取到的 snapshot 序号。 |
| `updated_at_ms` | `number` | snapshot 提交时间。 |

```json
{
  "partition": "em",
  "namespace": "thread-001",
  "data": {
    "schema_version": 1,
    "wm_cursor": {
      "namespace": "run-001",
      "snapshot_seq": 3
    },
    "deltas": { "entries": [] },
    "graph": { "nodes": [], "edges": [] }
  },
  "snapshot_seq": 3,
  "updated_at_ms": 1764560000000
}
```

指定的历史 snapshot 不存在或已经被 retention 淘汰时返回：

```json
{
  "code": "SNAPSHOT_NOT_FOUND",
  "details": {
    "snapshot_seq": 3
  }
}
```

## memory.read_schema

读取当前作用域已经注册的 Schema。它不读取 document data，不创建 snapshot，也不修改 document。

### 输入

```json
{
  "partition": "em"
}
```

### 返回

```json
{
  "partition": "em",
  "namespace": "thread-001",
  "schema": {
    "type": "object",
    "required": ["schema_version", "wm_cursor", "deltas", "graph"]
  }
}
```

Schema 在 document 生命周期中保持不变，因此 `memory.read_schema` 不读取历史 Schema snapshot。未注册时返回：

```json
{
  "code": "SCHEMA_NOT_REGISTERED",
  "details": {
    "partition": "em"
  }
}
```

## memory.write

整体替换当前 EM document。SDK 必须先读取 document，在内存中完成修改，再将完整 document 传入 `memory.write`。

### 输入

```json
{
  "partition": "em",
  "data": {
    "schema_version": 1,
    "wm_cursor": {
      "namespace": "run-001",
      "snapshot_seq": 3
    },
    "deltas": { "entries": [] },
    "graph": { "nodes": [], "edges": [] }
  }
}
```

### Rust 检查

Rust 在写入前检查：

- 当前 Thread 的 EM Schema 已注册。
- data 的 UTF-8 大小不超过 Memory API 限制。
- data 是合法的 JSON object。
- 当前请求没有跨 Thread 作用域访问。

`delta` 和 `association` 是 SDK 构造选项，函数和 Agent 实例不随 document 写入。更换策略不会重算历史图。

Rust 保存 SDK 传入的 JSON，不负责生成或解释 Delta、Episode、关系和评分。EM document 的完整结构校验由 SDK 执行。

### 返回

```json
{
  "accepted": true,
  "partition": "em",
  "namespace": "thread-001",
  "accepted_bytes": 3072,
  "replaced_previous": true,
  "snapshot_seq": 4
}
```

## memory.delete

清空当前 Thread 的 EM document，但保留已经注册的 Schema。

### 输入

```json
{
  "partition": "em"
}
```

### 返回

```json
{
  "partition": "em",
  "namespace": "thread-001",
  "deleted": true,
  "snapshot_seq": 5
}
```

删除 document 不会自动删除 Schema。Thread 删除生命周期会进一步清理该 Thread 的 EM document、Schema、全部历史 snapshot 和索引。

## memory.list

列出当前运行时可见的 Memory document。SDK 可用它判断当前 Thread 是否已经存在 EM document。

### 输入

```json
{}
```

### 返回

```json
{
  "entries": [
    {
      "partition": "em",
      "namespace": "thread-001",
      "writable": true
    }
  ],
  "own_namespace": "program-namespace"
}
```

`memory.list` 不返回完整 document，也不返回 Graph 内容。需要读取内容时使用 `memory.read`，需要读取 Schema 时使用 `memory.read_schema`。

## 存储边界

```text
SDK
  ├── 读取 WM snapshot
  ├── 执行内置或自定义 Delta 策略，生成结构与语义变化
  ├── 构造 Episode
  ├── 计算 importance 和 score
  ├── notice 写入关系；associate 只读召回节点和证据
  └── 读改写完整 EM document

Rust Memory API
  ├── Thread scope
  ├── Schema 注册和读取
  ├── document 读写
  ├── snapshot 保留和读取
  ├── 大小和 JSON object 检查
  └── Thread 删除清理
```

Rust 只提供统一 Memory API 的整份 document 读写，不提供历史的分表存储接口或局部更新入口。
