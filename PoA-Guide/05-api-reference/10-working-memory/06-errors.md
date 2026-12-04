# WmError、WmUsageError、WmRequestError、WmTransportError 与错误码

本页描述 Working Memory 的异常类层级、错误码和捕获方式。登记、载入与四类集合句柄的失败分成三类：不带错误码的本地使用错误，带错误码的拒绝，以及没有带回错误码的宿主调用失败。`kind` 参数无效或与登记对象不符、`new PoA` 的 agent_id 为空时，SDK 同步抛出 TypeError，不属于这三类。下面的示例以 incidentGraph 指代一个 graph 集合的句柄，以 node 和 edge 指代已构造好的 [BNode](05-elements.md) 与 [BEdge](05-elements.md)。

带码的拒绝有两个来源，catch 到的形状一样，产出它的位置不同。四类集合的读和检查在 SDK 的本地影子状态上执行，拒绝由 SDK 在调用当场抛出；写方法通过检查之后在提交点把整份文档发给宿主，见[提交点](01-memory.md#提交点)。register_schema、load_data、restore_data、read_data、delete_data、[poa.memory](01-memory.md#直接调用-memory-接口) 的方法和提交都经 `brainary:sys` 到达宿主，它们的拒绝部分在 SDK 本地判定，其余由宿主带码返回。所以分流的判据是有没有错误码，不是请求有没有发出。

### WmError

**作用**：Working Memory 异常的基类，不直接抛出。

**类型定义**：

~~~ts
interface WmError extends Error {
  message: string;
}
~~~

四个异常类都从 `@brainary/wm-sdk` 导出。用 instanceof 区分类别，用 code 区分原因，不要按 message 的内容判断。

**示例**：

~~~js
try {
  await incidentGraph.add_node(node);
} catch (error) {
  text(error.message);
}
~~~

### WmUsageError

**作用**：表示 SDK 在本地拒绝了不符合使用约定的调用，而且这次拒绝没有错误码。

**类型定义**：

~~~ts
interface WmUsageError extends WmError {
  message: string;
}
~~~

它的 code 为 undefined，这是与 WmRequestError 的区分点。下面这些都抛这个类：访问句柄上未声明的字段；使用已被替换的句柄；在写入被停用之后继续写（见[提交点](01-memory.md#提交点)）；选项、补丁或 filter 不是对象，枚举参数取值不在范围内，list、map 与 tree 的查询选项带未知字段；需要 BNode 或 BEdge 的位置传了普通对象；超出安全整数范围的 BigInt 值或 map 的数值 key。其余本地拒绝带码，走 WmRequestError，超出安全整数范围的 number 值取 INVALID_STRUCTURE。

**示例**：

~~~js
// mem 是 Working Memory 的句柄，取法见“声明、登记与句柄”
try {
  await mem.tsak_tree.add_child("plan-1", node);
} catch (error) {
  text("集合名未声明");
}
~~~

### WmRequestError

**作用**：表示一次带错误码的拒绝，无论这个码是 SDK 在本地抛出的，还是宿主带回的。

**类型定义**：

~~~ts
interface WmRequestError extends WmError {
  code: string;
  details?: object;
}
~~~

约束失败一律抛这个类，没有一条拒绝走返回值。code 的取值见下面的错误码。details 用于诊断。SDK 本地抛出的码带字段级定位路径：写入的值从集合名起，图与树形如 `$.<集合名>.props.title`，list 与 map 形如 `$.<集合名>.value.title`；选项与 filter 从方法参数起，形如 `$.filter.title`、`$.limit`；载入的数据从文档根起。宿主返回的 INVALID_SCHEMA 用 instance_path 给出声明内的位置。

details 的整体形状不作为调用依据，可据以分支的只是明文规定必返的那几项，它是一份白名单，而不是“凡 details 里有的都能读”。在册的是：CONSTRAINT_VIOLATION 与 STRUCTURE_CONFLICT 的 reason、CONSTRAINT_VIOLATION 在三条内置检查上的 constraint_id、tree_parent_mismatch 时的 actual_parent_id、RESULT_TOO_LARGE 的 max_items 与 actual_at_least、SCHEMA_TOO_LARGE 与 DATA_TOO_LARGE 的 limit 与 actual_at_least、宿主返回的 INVALID_SCHEMA 与 INVALID_DATA 的 problem 及其定位字段、SNAPSHOT_NOT_FOUND 的 snapshot_seq，宿主返回的 INVALID_ARGUMENT 的 problem，SDK 标出的 details.cause（malformed_response 与 dependent_submission_cancelled），以及 INVALID_ARGUMENT 与 INVALID_STRUCTURE 的字段级定位路径。本页各处写“details 里返回究竟是哪一条”时说的都是这几项，不是允许按别的键写分支。

宿主带回的码里，SCHEMA_TOO_LARGE 与 DATA_TOO_LARGE 的 details 是 { limit, actual_at_least }，按 UTF-8 字节计；INVALID_SCHEMA 与 INVALID_DATA 的 details 用 problem 说明原因并给出位置，见下面的错误码；SNAPSHOT_NOT_FOUND 的 details 是 { snapshot_seq }。不在上面白名单里的 details 不作为分支依据。

CONSTRAINT_VIOLATION 的两个字段各管一批约束。reason 管 schema 声明带来的约束和树、图的结构检查（例如 duplicate_edge、tree_cycle）；constraint_id 管三条不带参数的内置检查，取值是 wm.edge_endpoints_exist（边的端点必须存在）、wm.node_delete_no_dangling_edges（删节点不留悬空边）、wm.tree_parent_exists（树节点的父节点必须存在）。这三条有意不进 reason 的取值集合，constraint_id 因此是它们唯一的判别手段，缺它只能看到一个 CONSTRAINT_VIOLATION，分不出是哪一条；声明带来的那批则不占 constraint_id 这个字段。

**示例**：

~~~js
try {
  await incidentGraph.add_edge(edge);
} catch (error) {
  text(error.message);
}
~~~

### WmTransportError

**作用**：表示到达宿主的调用失败了，但失败里没有错误码。

**类型定义**：

~~~ts
interface WmTransportError extends WmError {
  message: string;
}
~~~

宿主的拒绝都带 code，走 WmRequestError；调用以不带 code 的异常失败时（例如通道中断）才是这个类。它的 code 为 undefined，以 Promise 拒绝的形式交付，结果按未知处理，见下面的结果未知时的处理。整份文档超过字节上限得到的是 DATA_TOO_LARGE 这个带码拒绝。

**示例**：

~~~js
try {
  await incidentGraph.add_node(node);
} catch (error) {
  if (error.code === undefined) text("本地拒绝或宿主调用失败");
}
~~~

## 失败的分流

本地使用错误的 code 为 undefined，带码的拒绝有 code。写方法的失败全部走异常，返回值不承载失败。

第三类是 WmTransportError，它同样没有错误码，用 instanceof 与本地使用错误区分。

宿主的拒绝以 { code, message, details } 对象交付，SDK 把它转成 WmRequestError，code 与 details 原样保留。宿主的成功返回形状不对时，SDK 抛 WmRequestError，code 取 INTERNAL_ERROR，details.cause 标 malformed_response，表示结果未知，不表示没发生。

message 不可据以分支。宿主的 message 不回显传入的声明或数据内容。

各方法条目列出的是该方法的主要特定失败，不是完整错误码全集。

## 本地拒绝的抛出时点

四类集合的方法、`batch` 和句柄字段的访问，本地拒绝都在调用点同步抛出，尚未创建可供 catch 方法处理的 Promise。这些方法实现为非 async 的、返回 Promise 的普通函数，同步段先做参数校验，之后才进入 Promise，同步段抛出时链尾的 catch 方法捕获不到。可用 try/catch 包住调用或 await。

register_schema、load_data、restore_data、read_data、delete_data 和 poa.memory 的方法，本地拒绝以 Promise 拒绝交付；`kind` 参数的 TypeError 例外，它同步抛出。

## 错误码

code 按产出位置分成三批：

- SDK 在本地抛出：INVALID_ARGUMENT、INVALID_STRUCTURE、STRUCTURE_CONFLICT、CONSTRAINT_VIOLATION、NOT_FOUND、RESULT_TOO_LARGE，以及登记与载入时的 INVALID_SCHEMA、SCHEMA_NOT_REGISTERED、KIND_NOT_IMPLEMENTED。
- 宿主的 memory 接口返回：INVALID_ARGUMENT、SCHEMA_TOO_LARGE、INVALID_SCHEMA、SCHEMA_ALREADY_REGISTERED、SCHEMA_NOT_REGISTERED、INVALID_DATA、DATA_TOO_LARGE、PARTITION_READ_ONLY、SNAPSHOT_NOT_FOUND、STORAGE_BUSY、STORAGE_ERROR、STORAGE_OUTCOME_UNKNOWN。
- `brainary:sys` 调用边界返回：INVALID_ARGUMENT、UNKNOWN_API、NOT_A_POA_PROGRAM、BUSY、CANCELLED、UNAVAILABLE、INTERNAL_ERROR。

收到未列出的 code 应按未知值记录，不要写进分支。

**示例**：

~~~js
try {
  await incidentGraph.add_node(node);
} catch (error) {
  if (error.code === "STRUCTURE_CONFLICT") text("这个 id 已经存在");
}
~~~

声明与载入一类由登记、载入、读回和删除产出，新写一个程序时最先遇到的是它们：

- SCHEMA_TOO_LARGE：声明的 JSON 文本超过上限，上限是[配置文件](../../02-configuration.md#记忆上限)里的 `max_schema_bytes`。量的是 UTF-8 字节数，不是 JS 的 String.length；恰好等于上限受理，多一个字节拒。不可重试，只能改声明。details 必返 limit 与 actual_at_least。
- INVALID_SCHEMA：声明不成立。SDK 编译声明失败时在本地抛出；宿主判声明不是一个 JSON 对象、或不是合法的 JSON Schema 2020-12 文档时返回。宿主返回时 details 的 problem 说明原因：malformed_json、expected_object 与 trailing_content 带 line 与 column；invalid_json_schema 带 keyword 与 instance_path，后者是声明内出错位置的 JSON Pointer。不可重试，改声明。
- SCHEMA_ALREADY_REGISTERED：本次运行已经登记过声明。第二次一律拒绝，不覆盖也不合并，提交一份完全相同的声明同样被拒。message 不回显已登记的那份声明。
- SCHEMA_NOT_REGISTERED：还没有登记声明就载入、读回或删除。读与删同样走这条拒绝：什么都没声明时的答案不是空结果。类型化的方法在本地判，poa.memory 由宿主判。
- INVALID_DATA：宿主判数据不是一个 JSON 对象，details 与 INVALID_SCHEMA 的前三种 problem 相同。这个码不表示数据与声明不符 —— 宿主不按声明校验数据，符合性由 SDK 在发出前检查，不符时取 INVALID_STRUCTURE 或 INVALID_ARGUMENT。
- DATA_TOO_LARGE：整份数据超过上限，上限是配置文件里的 `max_data_bytes`，度量与边界同 SCHEMA_TOO_LARGE。不可重试，只能减小数据。details 必返 limit 与 actual_at_least。
- KIND_NOT_IMPLEMENTED：用类型化的 register_schema 登记 `Kind.LTM`。长期记忆通过 poa.memory 访问。
- PARTITION_READ_ONLY：通过 poa.memory 写入、登记或删除其他命名空间的长期记忆。
- SNAPSHOT_NOT_FOUND：读取的快照已被淘汰或从未存在。details 返回 snapshot_seq。

输入与状态断言一类判的是调用内容和它对状态的假设。集合方法的这类拒绝由 SDK 在调用当场同步抛出；load_data、restore_data 与 read_data 的 INVALID_STRUCTURE 以 Promise 拒绝交付：

- INVALID_ARGUMENT：有三个来源。SDK 本地那一层管集合方法的用法：字段缺失、类型不符、参数组合非法、节点 id 与边 id 与 list 的 item_id 超过 256 个 UTF-8 字节、limit 取 0 或负数或非整数或超过 10000。它带字段级定位路径，根是本地方法的参数根。宿主那一层表示参数不符合接口的输入形状，没有字段级定位；memory 接口解不出参数时，details 的 problem 为 invalid_arguments，带 category、line 与 column。这两层都是确定性失败。第三个来源与参数无关：排队的提交因前一次提交被拒而取消，details.cause 为 dependent_submission_cancelled，见[提交点](01-memory.md#提交点)。
- INVALID_STRUCTURE：集合不存在、集合种类与操作不符，节点或边的类别未在所选集合声明，树父节点属于另一集合，以及 list 的 value 不符声明的 item_type、map 的 key 或 value 不符声明的类型。载入的数据与声明不符也取这个码。item_id 不在这一类里：它不由 item_type 约束，它的类型错判给 INVALID_ARGUMENT。
- STRUCTURE_CONFLICT：断言“目标不存在”而它实际存在，按调用时的状态求值，包括元素或条目的 id 已存在、put 以 create 模式遇到已存在的 key。set_parent 的期望父节点与实际当前父不符也取这个码，details 的 reason 为 tree_parent_mismatch，并返回实际父节点。反方向的那一支不在这里：put 以 replace 模式遇到不存在的 key 属于“目标不存在”，取 NOT_FOUND。
- CONSTRAINT_VIOLATION：图、树或 schema 约束在本次写入之后不满足。

存在性一类：

- NOT_FOUND：集合内的元素不存在，四类集合统一用这个码，覆盖 graph 的节点与边、tree 的节点、list 的 item_id、map 的 key，也含 put 以 replace 模式遇到不存在的 key。它只用于“目标必须存在”这一类前置条件，也就是写入与 set_parent；读路径取不到一律是合法空结果，返回空页或 null，不取这个码。

规模一类由请求规模决定，重试同一个请求不会变好：

- RESULT_TOO_LARGE：一次读的命中项数超过上限，由 SDK 在本地读的当场同步抛出。它不可重试，同一次读换个时候做还是同样的结果，处理方式是收窄 filter 或先减少数据；指定 limit 绕不过它，因为上限针对的是命中项数而不是返回项数。details 必返 max_items 与 actual_at_least 两项，前者是上限 10000，后者恒为 10001：数到这个界限就停，不再求精确总数，所以它只表示已确认超过上限，不是实际命中数，不得当作计数展示。上限的取值见[默认序与结果规模](01-memory.md)。

运行期故障一类，程序侧一般只需记录并把失败如实上报：

- STORAGE_BUSY：存储正被其他写入方占用，稍后重试可能成功。
- STORAGE_ERROR：存储读写失败，或保存的记录无法读取。
- STORAGE_OUTCOME_UNKNOWN：存储在提交过程中失败，无法确定写入是否生效。
- UNKNOWN_API：宿主不提供所调用的接口，通常是 SDK 与 Brainary 的版本不匹配。
- NOT_A_POA_PROGRAM：调用方不是 PoA 程序。
- BUSY：程序正在等待 ask 的回答，回答之前不能发起调用。
- CANCELLED：调用在完成之前被撤回，通常是因为程序正在结束。
- UNAVAILABLE：没有可以承载这次调用的通道，例如连接或程序已经不在。
- INTERNAL_ERROR：未归类的内部失败，例如宿主无法编码自己的输出、保存的文档无法读取。SDK 在成功返回的形状坏了时也取它，并在 details.cause 里标出。

类别定位用集合名和类别名共同完成。类别未在所选集合声明返回 INVALID_STRUCTURE，其他集合存在同名类别也不回退。写入、删除与 set_parent 的目标节点或边只在所选集合内查找，属于另一集合时按目标不存在返回 NOT_FOUND；边的端点只在所选 graph 内查找，属于另一集合时按端点不存在返回 CONSTRAINT_VIOLATION；邻接查询的起点不在所选 graph 内时返回空结果。普通查询的 filter 只在所选集合内筛选，未命中仍返回合法空结果，不改报集合归属错误。

## 结果未知时的处理

这一节只适用于到达宿主的调用，包括句柄的提交。集合方法在本地被拒绝时没有结果未知这个中间态。

宿主明确拒绝时文档没有改动，这包括 memory 接口的 SCHEMA_TOO_LARGE、INVALID_SCHEMA、SCHEMA_ALREADY_REGISTERED、SCHEMA_NOT_REGISTERED、INVALID_DATA、DATA_TOO_LARGE、PARTITION_READ_ONLY、SNAPSHOT_NOT_FOUND，以及调用边界的 INVALID_ARGUMENT、UNKNOWN_API、NOT_A_POA_PROGRAM、BUSY。其余的码、WmTransportError 和 malformed_response，SDK 一律按结果未知处理。

- 句柄的提交被明确拒绝：句柄停止写入，用 load_data 或 restore_data 换上新的文档。
- 句柄的提交、load_data、restore_data 或 delete_data 的结果未知：句柄不再可用，只能调用 read_data 与 delete_data。先用 read_data 查看宿主上的文档，再用 delete_data 清空，然后用 load_data 重新载入。
- register_schema 的结果未知：这个 PoA 对象的类型化方法不能再使用，poa.memory 仍可用。用新的 PoA 对象重新登记，得到 SCHEMA_ALREADY_REGISTERED 说明上一次已经生效，这次运行余下的部分只能通过 poa.memory 访问 Working Memory。

整份提交是替换而不是追加，所以重新载入同一份文档与只写一次等效，不会因为上一次其实已经生效而撞上 STRUCTURE_CONFLICT 或 NOT_FOUND。SDK 不提供幂等键，不自动重试，也不自动回滚；一个 batch 在提交之前崩溃时这一批写全部丢失，影子状态里的改动不会被补发。

## 相关文档

- [声明、登记与句柄](01-memory.md)：集合声明、登记与载入、句柄、作用域与保存、直接调用 memory 接口，以及默认序与结果规模。
- [BNode、BEdge 与读结果类型](05-elements.md)：构造类型、写方法返回值和读结果体。
