# 声明、登记与句柄

Working Memory 的使用分三步：用一个 interface 声明集合，把生成的 schema 登记进 PoA 对象并载入整份数据，再通过声明里的字段读写。四类集合的句柄就是声明里的字段，字段名就是集合名。句柄上的读写都在 SDK 本地完成，整份文档在提交点写回一次。

## 声明

集合写成一个导出 interface 上的字段类型标注：字段名就是集合名，字段的类型说明它是哪一类集合，以及里面有哪些类别和值类型。schema 由 `wm-to-schema` 从这些类型里提取，生成的模块导出常量 `workingMemorySchema`，命令见 [quickstart](00-quickstart.md#3-生成-schema)。

~~~typescript
// 标记类型 Graph、Tree、List、KvMap 与具名标量 Int 由 @brainary/wm-sdk 提供
interface Task {
  title: string;
  priority?: Int;
}

interface Evidence {
  note: string;
}

export interface MyWorkingMemory {
  // 第一个类型参数：类别名 → 该类别的值类型
  // 第二个类型参数：graph 是“边类别 → [起点类别, 终点类别]”，tree 是“类别 → 允许的子类别”
  incident_graph: Graph<
    { Task: Task; Evidence: Evidence },
    { has_evidence: ["Task", "Evidence"] }
  >;

  task_tree: Tree<
    { Plan: Task; Milestone: Task; Task: Task },
    { Plan: ["Milestone", "Task"]; Milestone: ["Task"]; Task: [] }
  >;

  evidence_list: List<Evidence>;

  retry_by_status_code: KvMap<Int, Int>;
}
~~~

根类型必须是导出的 interface 或 type 别名，不能是 class，不能继承其他类型。它的每个字段都是一个集合，不能写成可选。

值类型用 interface 写。整数字段写成 `Int`，普通的 `number` 是浮点数。`@minLength`、`@minimum` 这类 JSDoc 约束标注不受支持，写了会在生成 schema 时报错。`Int` 的值必须在 JavaScript 的安全整数范围内，超出时写入被拒绝，错误类别见[异常](06-errors.md)。类别名是第一个类型参数里的键：类别名与值类型是两回事，多个类别可以引用同一个值类型，例如上面 task_tree 的 Plan、Milestone 与 Task 三个类别都引用 Task 这一个值类型。

两个类型参数的含义按集合种类定：graph 的第二个参数是边类别到起点与终点类别的映射；tree 的第二个参数是每个类别允许的子类别，写成空数组表示这个类别不接受子节点；list 只有一个参数，就是项的值类型；map 的两个参数分别是 key 与 value 的类型，key 只能是标量。

## 登记与载入

先登记声明，再载入整份数据，顺序不能颠倒。

~~~typescript
// PoA 与 Kind 由 @brainary/poa-sdk 提供；workingMemorySchema 由 wm-to-schema 从 MyWorkingMemory 生成
const poa = new PoA({ agent_id: "incident" });
const owner = await poa.register_schema(Kind.WM, workingMemorySchema);

const wm_data = {
  incident_graph: {
    nodes: [{ id: "n-task", node_class: "Task", props: { title: "排查移动端 401" } }],
    edges: [],
  },
  task_tree: {
    nodes: [{ id: "plan-1", node_class: "Plan", parent_id: null, props: { title: "排查移动端 401" } }],
  },
  evidence_list: { entries: [{ item_id: "ev-1", value: { note: "移动端复现" } }] },
  retry_by_status_code: { entries: [{ key: 401, value: 2 }] },
};
const mem = await owner.load_data(Kind.WM, wm_data);
~~~

register_schema 把一份 schema 登记到本次运行的 Working Memory，load_data 把一批数据按已登记的声明写入。未登记声明就载入、读回或删除数据一律以 SCHEMA_NOT_REGISTERED 拒绝。一次运行只能登记一次，第二次登记以 SCHEMA_ALREADY_REGISTERED 拒绝，不覆盖也不合并；清掉数据也不解除登记。

数据这一侧相反，可以反复写：再调一次 load_data 就整份替换上一次，所以没有单独的更新调用。句柄上的写方法也走这条路 —— 它们只改本地影子状态，到提交点把整份文档写回，见下面的提交点。

数据必须带齐声明里的全部集合。声明把每个字段都算必填，缺任何一个都会在发出之前被拒绝，所以上面那段把四个集合逐个写了出来，空集合也要写出空容器。

数据与声明的符合性由 SDK 在发出之前检查。宿主校验声明本身是一份合法的 JSON Schema 2020-12 文档，对数据只检查它是一个 JSON 对象、不超过字节上限，不按声明校验。通过 [poa.memory](#直接调用-memory-接口) 直接写入时没有 SDK 这一层检查，不符声明的数据会被原样收下且不报错。

整份数据按集合名分组，每组的形状随集合种类而定：graph 是 { nodes, edges }，tree 是 { nodes }（树没有边，父子关系写在节点的 parent_id 上，根的 parent_id 是 null），list 与 map 都是 { entries }，但元素不同形：list 的元素是 item_id 与 value，map 的元素是 key 与 value。

## 句柄

句柄就是声明里的那个字段，集合名只写在声明里，调用处不再传集合名。以下示例使用 mem 作为句柄变量名。

~~~js
// BNode 由 @brainary/wm-sdk 提供；mem 是上一段载入后得到的句柄
await mem.task_tree.add_child(
  "plan-1",
  new BNode({ id: "task-1", node_class: "Task", props: { title: "核对 token" } }),
);
const childPage = await mem.task_tree.children("plan-1");
await mem.evidence_list.append("ev-2", { note: "网关时间快 31 秒" });
await mem.retry_by_status_code.put(503, 1, "upsert");
~~~

字段的种类在声明里已经确定：声明为 graph 的字段是 [BGraph](02-bgraph.md)，tree 是 [BTree](03-btree.md)，list 是 [BList](04-blist-bmap.md)，map 是 [BMap](04-blist-bmap.md)。集合名绑在句柄上，业务代码不重复传入它。它只用于 SDK 本地寻址与分派，不作为调用参数传给宿主。

句柄对象上除了 `batch`，只有声明过的集合字段。访问未声明的名字抛 [WmUsageError](06-errors.md)，不会得到 undefined：集合名拼错时报的是这个名字没有声明，而不是在调用方法时得到一个原生 TypeError。

## 作用域与保存

Working Memory 的作用域是一次运行（Run）。程序每运行一次，宿主就分配一个新的 Run，这份 Working Memory 只属于它，其他 Run 读不到也写不了。同一个程序再运行一次，拿到的是一份新的、尚未登记的 Working Memory。程序开启的会话里的 agent 不共享它；这些 agent 自己运行 PoA 程序时，那次运行有自己的一份。

一个 Run 对应一个实例。实例是 id 唯一性的作用域，但四类 id 的作用域不是同一个：节点 id 在该实例的全部 graph 与 tree 之间共用一个空间，图节点与树节点因此不能重用同一个 id；边 id 是另一个实例级空间；list 的 item_id 只在该 list 内唯一；map 的 key 只在该 map 内唯一。

Working Memory 默认保存在 Brainary 主目录（`~/.brainary/`）下，turn 结束和进程退出都不影响它。运行所在的会话不保存记录时，Working Memory 也只在进程内存里，运行结束即丢弃：程序本身用 `--ephemeral` 运行是这样，程序开启的会话设了 `ephemeral: true`、其中的 agent 运行 PoA 程序也是这样。是否保存只看运行所在的会话自己的设置，与开启它的程序无关，见[会话记录](../../02-configuration.md#会话记录)。

登记、写入和删除都记录一个快照，编号 snapshot_seq 依次递增；删除一份本来没有数据的文档不记录。每份文档只保留最近的若干个快照，最新的一个总是保留；每个线程只保留最近若干个 Run 的 Working Memory，Run 登记声明时删除更早的。保留数量见[配置文件](../../02-configuration.md#记忆上限)。

## 同名概念

可选工具组 memories 和 [tools](../06-brainary-tool.md) 枚举里的 memory 工具类别是模型可见的工具，与本页的 Working Memory 同名不同物。

WM schema 与 input_schema 是两份不同的 schema，用途与可见性都不同：后者注册为 poa 工具时成为对模型可见的参数说明，WM schema 对模型不可见。

## 读回、恢复与删除

已登记的 owner 提供整份数据的读回、恢复和删除方法，都使用显式的 `Kind.WM` 参数。

~~~js
const stored = await owner.read_data(Kind.WM);
if (stored !== null) {
  const restored = await owner.restore_data(Kind.WM, stored);
  await restored.evidence_list.append("ev-2", { note: "恢复后继续记录" });
}
await owner.delete_data(Kind.WM);
~~~

`read_data` 返回当前已提交的整份数据或 `null`；数据与声明不符时（例如被 `poa.memory.write` 写过）抛 INVALID_STRUCTURE，之后句柄不再可用，只能调用 read_data 与 delete_data，delete_data 之后再用 load_data 载入。`restore_data` 成功后返回新的句柄，之前的句柄不再可用；`delete_data` 删除数据但保留已登记的声明，之前的句柄同样不再可用，之后用 load_data 重新载入。

## 直接调用 memory 接口

`poa.memory` 直接调用宿主的 memory 接口，不经过句柄和影子状态。它用于句柄做不到的操作，例如读取一个较早的快照：

~~~js
const current = await poa.memory.read({ partition: "wm" });
const previous = await poa.memory.read({ partition: "wm" }, current.snapshot_seq - 1);
text(previous.data);
~~~

| 方法 | 返回 |
| --- | --- |
| `register_schema(address, schema)` | `{ accepted, partition, namespace, accepted_bytes, snapshot_seq }` |
| `write(address, data)` | 同上，另加 `replaced_previous` |
| `read(address, snapshot_seq?)` | `{ partition, namespace, data, snapshot_seq }`，没有数据时 `data` 为 `null` |
| `delete(address)` | `{ partition, namespace, deleted, snapshot_seq? }`，原本没有数据时不带 `snapshot_seq` |
| `list()` | `{ entries: [{ partition, namespace, writable }], own_namespace }` |

`address` 的 `partition` 取 `"wm"` 或 `"ltm"`。`"wm"` 总是本次运行的 Working Memory，不能带 `namespace`。`"ltm"` 是长期记忆：每个 PoA 命名空间一份，所有程序都能读，只有同一命名空间的程序能写；`namespace` 省略时取程序自己的命名空间。类型化的 register_schema 不接受 `Kind.LTM`，长期记忆只能通过 `poa.memory` 访问。

读取的快照已被淘汰或从未存在时返回 SNAPSHOT_NOT_FOUND。通过 `poa.memory.write` 写入的内容不会进入已有句柄的影子状态，句柄下一次提交会整份覆盖它。

## 集合名

集合名就是声明里的字段名。四类集合共用一个命名空间，不得重名。`batch` 和 `then` 是保留名，纯数字的名字不被接受。中文这类非 ASCII 字母可以直接用作字段名；含连字符或空格的名字要在声明里加引号，调用时写成 `mem["my-field"]`。本文档对函数和方法的 snake_case 约定不约束集合名。

## 默认序与结果规模

四类集合的 query 和 [BGraph](02-bgraph.md) 的 neighbors 一次调用返回全部命中项。返回体只有 `items` 字段。

读和排序都在 SDK 本地完成。默认序是固定的，不由调用方选：graph 按元素 id 升序，tree 按 id 升序，list 按 position 升序，map 按规范化 key 升序。graph 与 tree 的 id 按原始 Unicode 标量序列比较，graph 的边按边 id；map 的整数 key 按数值比较，9 排在 401 之前。邻接读取也有稳定序。需要其他顺序时在客户端自行排序。

limit 省略时返回全部命中项，给出时按默认序取前 N 项。合法范围是 1 到 10000：取 0、负数、非整数或超过 10000 都返回 INVALID_ARGUMENT，不会被截到边界上。

limit 取的是默认序的前 N 项。要“按某个字段排序的前 N 项”，必须省略 limit、取回全部后自行排序再截断。写 limit: 10 再在客户端排序，得到的是 id 最小的 10 项按该字段重排，它不报错，但不是按该字段排序的前 10 项。

命中项数的上限是 10000。它针对的是命中项数而不是返回项数，所以指定 limit 不能绕过它：limit 为 10 而 filter 命中 5 万项时同样被拒绝。超限是确定性拒绝，返回 RESULT_TOO_LARGE，处理方式是收窄 filter 或先减少数据。

整份文档另有一个字节上限，与上面的命中项数上限各管一侧：提交时那份文档的 JSON 文本超过上限会被拒绝，上限见[配置文件](../../02-configuration.md#记忆上限)，返回 DATA_TOO_LARGE，见 [WmRequestError](06-errors.md)。它量的是 JSON 文本的 UTF-8 字节数，不是 JS 的 String.length。

两项上限互不替代。命中项数在 10000 以内而读回来的对象很大时 RESULT_TOO_LARGE 不会触发，字节一侧也没有对应的错误码 —— 那一侧的闸门只在提交时才有。读取大对象时应当先用 filter 收窄范围，不能只按项数估算。

## 提交点

句柄上的写方法不各自跨进程。它们只改本地影子状态，到提交点才把整份文档写回一次。

提交点是一个 batch 的结束：batch 里的 N 次写只改影子状态，batch 结束时整份写回一次。不放进 batch 的单发调用各自成一个隐式 batch，所以写一处就写回一次 —— 把本该一个 batch 的写拆成多个单发，就把一次整份提交变成了 N 次，客户端会看到中间状态。

Working Memory 的每次改动（包括 `poa.memory` 的写入）同时报告给订阅了报告的客户端，例如 Brainary 的图形界面（终端界面不显示报告），不限于发起这次运行的那一个；客户端据此展示运行中的 Working Memory。报告失败不影响提交本身。

单发写入在本地被拒绝时不改影子状态，之后可以继续写。不 await 连发的单发写入依次排队提交，其中一次被宿主拒绝时，排在它后面的写入以 INVALID_ARGUMENT 拒绝，details.cause 为 dependent_submission_cancelled。

batch 里的每个操作仍逐个检查，不放行批内的非法中间态。其中一个操作失败时整批不提交，batch 抛出那个操作的异常；回调自己捕获了异常时，batch 抛 WmUsageError。batch 不回滚影子状态：之前的操作已经改了影子状态，读得到，但宿主上没有。此后句柄拒绝一切写入，直到用 load_data 或 restore_data 换上新的文档；一次提交被宿主拒绝时也是这样。提交之前崩溃时这一批写全部丢失。

## 不提供的能力

不提供把多个写入合并成一次原子提交 —— batch 给的是一个提交边界，不是原子性。BatchBuilder 这个登记器不提供。

## 完整示例

下面的示例覆盖一次完整流程：声明、登记与载入、按字段读写、新建一条边、取回全部命中项后在客户端排序。

~~~typescript
// PoA、Kind、text 由 @brainary/poa-sdk 提供；标记类型、BNode 与 BEdge 由 @brainary/wm-sdk 提供
// workingMemorySchema 由 wm-to-schema 从 MyWorkingMemory 生成
interface Task { title: string }
interface Evidence { note: string }

export interface MyWorkingMemory {
  incident_graph: Graph<
    { Task: Task; Evidence: Evidence },
    { has_evidence: ["Task", "Evidence"] }
  >;
  evidence_list: List<Evidence>;
}

const poa = new PoA({ agent_id: "incident" });
const owner = await poa.register_schema(Kind.WM, workingMemorySchema);
const mem = await owner.load_data(Kind.WM, {
  incident_graph: { nodes: [], edges: [] },
  evidence_list: { entries: [] },
});

// 边不能先于端点存在：两个端点先写，边后写
await mem.incident_graph.add_node(
  new BNode({ id: "node-1", node_class: "Task", props: { title: "排查移动端 401" } }),
);
await mem.incident_graph.add_node(
  new BNode({ id: "node-2", node_class: "Evidence", props: { note: "网关时间快 31 秒" } }),
);
await mem.incident_graph.add_edge(
  new BEdge({ id: "edge-1", edge_class: "has_evidence", from_id: "node-1", to_id: "node-2", props: {} }),
);

const appended = await mem.evidence_list.append("ev-1", { note: "网关时间快 31 秒" });
text(appended.position);

const page = await mem.incident_graph.query({ target: "nodes", filter: { node_class: "Task" } });
const titles = page.items.map((item) => item.props.title).sort();
text(titles);
~~~

上面的写都没放进 batch，所以每个 await 各自成一个隐式 batch、各自整份写回一次；任何一次失败都以异常抛出，前面几次写回的内容不会回滚，中间状态对客户端可见。最后的 query 在本地执行，不带 limit，取回全部命中项之后在程序里按 title 排序；默认序只给 id 升序。

## 相关文档

- [BGraph](02-bgraph.md)：图的节点与边读写、一跳邻接和查询。
- [BTree](03-btree.md)：树的读写、约束模型和层级查询。
- [BList 与 BMap](04-blist-bmap.md)：有序项追加与键值读写。
- [BNode、BEdge 与读写返回类型](05-elements.md)：构造类型、写方法返回值和读结果体。
- [WmError](06-errors.md)：异常类层级、错误码和捕获方式。
