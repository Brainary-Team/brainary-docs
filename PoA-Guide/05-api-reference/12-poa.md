# PoA

PoA 是 Working Memory 的入口：用它登记集合声明（schema），载入整份数据，得到读写各集合的句柄，以及读回、恢复和删除整份数据。它的 [memory](#memory) 属性直接调用宿主的 memory 接口，用于读取较早的快照和访问长期记忆。集合的声明方法、句柄和读写方法见 [Working Memory](10-working-memory.md)，从声明到读写的完整步骤见 [quickstart](10-working-memory/00-quickstart.md)。

PoA 和 Kind 从根入口导入。以下示例中的 `WorkingMemory` 是 quickstart 中生成的声明，只有一个 List 集合 `evidence`：

~~~ts
import { Kind, PoA } from "@brainary/poa-sdk";
import { WorkingMemory } from "../generated/memory.mjs";

const poa = new PoA({ agent_id: "wm-quickstart" });
const owner = await poa.register_schema(Kind.WM, WorkingMemory.to_schema());
const memory = await owner.load_data(Kind.WM, { evidence: { entries: [] } });
~~~

## 类型

### Kind

**作用**：数据的类别，每个 PoA 方法的第一个参数。

**类型定义**：

~~~ts
const Kind = { WM: "WM", LTM: "LTM" } as const;
type KindValue = (typeof Kind)[keyof typeof Kind];  // "WM" | "LTM"
~~~

| 成员 | 说明 |
| --- | --- |
| Kind.WM | Working Memory |
| Kind.LTM | 长期记忆。PoA 的类型化方法不受理，register_schema 传入 Kind.LTM 时报 KIND_NOT_IMPLEMENTED；长期记忆通过 [memory](#memory) 访问 |

**示例**：

~~~js
const owner = await poa.register_schema(Kind.WM, WorkingMemory.to_schema());
~~~

### RegisteredPoA

**作用**：register_schema 返回的已登记对象，按登记的声明载入、读回、恢复和删除数据。T 是声明的类型，load_data 的数据和返回的句柄都按它检查类型。

**类型定义**：

~~~ts
interface RegisteredPoA<T> {
  load_data(kind: KindValue, data: InitialData<T>): Promise<Handles<T>>;
  restore_data(kind: KindValue, snapshot: StoredData<T>): Promise<Handles<T>>;
  read_data(kind: KindValue): Promise<StoredData<T> | null>;
  delete_data(kind: KindValue): Promise<boolean>;
}
~~~

| 类型 | 说明 |
| --- | --- |
| InitialData<T> | 初始数据：声明中每个集合一组，形状随集合种类而定，见 [登记与载入](10-working-memory/01-memory.md#登记与载入) |
| StoredData<T> | 读回的整份数据。与 InitialData 的区别是 List 的每一项多一个 position，List 还多一个 position_high_water |
| Handles<T> | 句柄：声明中每个集合一个字段，见 [句柄](10-working-memory/01-memory.md#句柄) |

每个方法的 kind 须与登记时相同，否则抛出 TypeError。InitialData、StoredData 由 `@brainary/wm-sdk` 导出。

## 方法

### new PoA({ agent_id })

**作用**：创建 PoA 对象。

**输入类型**：agent_id: string，必填，不能为空字符串，只用作作者标签。

**返回值类型**：PoA。

**异常**：agent_id 不是非空字符串时抛出 TypeError。

**示例**：

~~~js
const poa = new PoA({ agent_id: "incident-review" });
~~~

### register_schema(kind, schema)

**作用**：把集合声明登记到 kind 名下，返回按这份声明读写数据的 [RegisteredPoA](#registeredpoa)。先登记，再载入数据。同一个 kind 只能登记一次，再次登记会被拒绝，不覆盖也不合并；删除数据不会解除登记。

**输入类型**：

- kind: [KindValue](#kind)，必填。
- schema: 必填，集合声明，通常是生成文件中的 `<根类>.to_schema()`。

**返回值类型**：Promise<[RegisteredPoA](#registeredpoa)<T>>，T 为声明的类型。

**异常**：kind 不是 "WM" 或 "LTM" 时抛出 TypeError；其余情况抛出 [WmRequestError](10-working-memory/06-errors.md#wmrequesterror)，按 code 区分：

- INVALID_SCHEMA：schema 不是一份 JSON 对象。
- SCHEMA_ALREADY_REGISTERED：本次运行已经登记过声明。
- SCHEMA_TOO_LARGE：声明超过大小上限。
- KIND_NOT_IMPLEMENTED：kind 为 "LTM"。

**示例**：

~~~js
const owner = await poa.register_schema(Kind.WM, WorkingMemory.to_schema());
~~~

### load_data(kind, data)

**作用**：RegisteredPoA 的方法，按登记的声明载入整份初始数据，返回读写各集合的句柄。数据须带齐声明中的全部集合，空集合也要写出空容器。再次调用会整份替换上一次的数据，之前的句柄不再使用。

**输入类型**：

- kind: [KindValue](#kind)，必填，与登记时相同。
- data: InitialData<T>，必填。List 的项只写 item_id 和 value，不写 position。

**返回值类型**：Promise<Handles<T>>。

**异常**：数据与声明不符时，SDK 在发出前抛出 [WmUsageError](10-working-memory/06-errors.md#wmusageerror) 或带 code 的错误，例如 INVALID_STRUCTURE；数据超过大小上限时为 DATA_TOO_LARGE。各错误码见 [错误码](10-working-memory/06-errors.md#错误码)。

**示例**：

~~~js
const memory = await owner.load_data(Kind.WM, { evidence: { entries: [] } });
await memory.evidence.append("ev-1", { title: "移动端复现" });
~~~

### read_data(kind)

**作用**：RegisteredPoA 的方法，读回当前已提交的整份数据。

**输入类型**：kind: [KindValue](#kind)，必填，与登记时相同。

**返回值类型**：Promise<StoredData<T> | null>，没有数据时为 null。

**示例**：

~~~js
const stored = await owner.read_data(Kind.WM);
~~~

### restore_data(kind, snapshot)

**作用**：RegisteredPoA 的方法，用 read_data 读回的整份数据恢复，返回新的句柄。之前的句柄不再使用。

**输入类型**：

- kind: [KindValue](#kind)，必填，与登记时相同。
- snapshot: StoredData<T>，必填，通常是 read_data 的返回值。

**返回值类型**：Promise<Handles<T>>。

**异常**：与 [load_data](#load_datakind-data) 相同。

**示例**：

~~~js
const stored = await owner.read_data(Kind.WM);
if (stored !== null) {
  const restored = await owner.restore_data(Kind.WM, stored);
  await restored.evidence.append("ev-2", { title: "恢复后继续记录" });
}
~~~

### delete_data(kind)

**作用**：RegisteredPoA 的方法，删除整份数据，保留已登记的声明。删除后之前的句柄不再使用，read_data 返回 null；需要继续使用时，再调用 load_data。

**输入类型**：kind: [KindValue](#kind)，必填，与登记时相同。

**返回值类型**：Promise<boolean>，删除了已有数据时为 true，本来没有数据时为 false。

**示例**：

~~~js
text(await owner.delete_data(Kind.WM));  // true
~~~

### PoA 上的 load_data、restore_data、read_data、delete_data

**作用**：与 RegisteredPoA 上的同名方法相同，供手写的、没有声明类型的 schema 使用：数据和返回值不做类型检查，返回的句柄类型为 `Record<string, unknown>`。调用前同样要先用这个 PoA 对象的 register_schema 登记该 kind 的声明，否则报 SCHEMA_NOT_REGISTERED。

**类型定义**：

~~~ts
class PoA {
  load_data(kind: KindValue, data: object): Promise<Record<string, unknown>>;
  restore_data(kind: KindValue, snapshot: object): Promise<Record<string, unknown>>;
  read_data(kind: KindValue): Promise<object | null>;
  delete_data(kind: KindValue): Promise<boolean>;
}
~~~

**示例**：

~~~js
await poa.register_schema(Kind.WM, handWrittenSchema);
const memory = await poa.load_data(Kind.WM, { evidence: { entries: [] } });
~~~

## 属性

### memory

**作用**：直接调用宿主的 memory 接口，不经过句柄和影子状态，用于类型化方法做不到的操作：读取较早的快照、访问长期记忆（LTM）。各方法返回的字段和 address 的取值规则见 [直接调用 memory 接口](10-working-memory/01-memory.md#直接调用-memory-接口)。

**类型定义**：

~~~ts
class PoA {
  readonly memory: MemoryApi;
}

interface MemoryAddress {
  partition: "wm" | "ltm";
  namespace?: string;  // 只用于 "ltm"，省略时为程序自己的命名空间
}

interface MemoryApi {
  register_schema(address: MemoryAddress, schema: Record<string, unknown>): Promise<MemoryRegisterReceipt>;
  write(address: MemoryAddress, data: Record<string, unknown>): Promise<MemoryWriteReceipt>;
  read(address: MemoryAddress, snapshot_seq?: number): Promise<MemoryReadResult>;
  delete(address: MemoryAddress): Promise<MemoryDeleteResult>;
  list(): Promise<MemoryListResult>;
}
~~~

MemoryApi、MemoryAddress 和各返回类型由 `@brainary/wm-sdk` 导出。

**异常**：address 不合法（例如给 "wm" 带 namespace）或数据不是 JSON 对象时，抛出 [WmUsageError](10-working-memory/06-errors.md#wmusageerror)；宿主拒绝时抛出 [WmRequestError](10-working-memory/06-errors.md#wmrequesterror)，按 code 区分，例如：

- SCHEMA_NOT_REGISTERED：还没有登记声明。
- SCHEMA_ALREADY_REGISTERED：已经登记过声明。
- PARTITION_READ_ONLY：写入、登记或删除其他命名空间的长期记忆。
- SNAPSHOT_NOT_FOUND：读取的快照已被淘汰或从未存在。

各错误码见 [错误码](10-working-memory/06-errors.md#错误码)。

**示例**：长期记忆在运行结束后保留，之后的运行可以读到。它的声明只登记一次，之后的运行再登记时报 SCHEMA_ALREADY_REGISTERED：

~~~js
const noteSchema = {
  $schema: "https://json-schema.org/draft/2020-12/schema",
  type: "object",
  properties: { note: { type: "string" } },
  additionalProperties: false,
};
try {
  await poa.memory.register_schema({ partition: "ltm" }, noteSchema);
} catch (error) {
  if (error.code !== "SCHEMA_ALREADY_REGISTERED") throw error;
}
const previous = await poa.memory.read({ partition: "ltm" });  // 第一次运行时 data 为 null
await poa.memory.write({ partition: "ltm" }, { note: "上次处理到 #42" });
~~~
