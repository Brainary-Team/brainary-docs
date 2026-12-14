# global

以下示例从 `/global` 入口导入，也可以从根入口 `@brainary/poa-sdk` 导入：

~~~js
import { Logger, exit, get_usage } from "@brainary/poa-sdk/global";
import { POA_INPUT, text } from "@brainary/poa-sdk/io";
~~~

定时器、计时和随机数等标准 Web API 由运行时直接提供，无需导入，见 [运行环境](../07-runtime.md)。

### exit()

**作用**：立即结束程序，本次运行按成功处理。已追加的输出照常返回。

**输入类型**：无。

**返回值类型**：never。

exit() 通过抛出异常结束程序。在 try 块中调用时，catch 须把不处理的异常重新抛出，否则程序会继续运行。

**示例**：

~~~js
if (POA_INPUT.dry_run) {
  text("dry run，不执行修改");
  exit();
}
~~~

### Logger

**作用**：记录开发者日志，分 debug、info、warn、error 四个级别。日志随[会话记录](../02-configuration.md#会话记录)保存，并以 `poa/log` 通知发给 app-server 的客户端，不进入程序输出和模型上下文。

~~~ts
interface Logger {
  debug(message: string, data?: unknown): Promise<LogWriteResult>;
  info(message: string, data?: unknown): Promise<LogWriteResult>;
  warn(message: string, data?: unknown): Promise<LogWriteResult>;
  error(message: string, data?: unknown): Promise<LogWriteResult>;
}

type LogLevel = "debug" | "info" | "warn" | "error";

interface LogWriteResult {
  recorded: boolean;
  data_truncated_bytes: number | null;
  budget_exhausted: boolean;
}
~~~

**输入类型**：message: string，必填；data?: unknown，可选，须能被 JSON 序列化。

**返回值类型**：Promise<LogWriteResult>，Brainary 对这条日志的处理结果。可以不 await：不 await 的日志同样在程序结束前发出，出错时也不会使程序失败。

| 字段 | 说明 |
| --- | --- |
| recorded | 是否已保存并发出。超过[日志上限](../02-configuration.md#日志上限)、同时等待发送的日志过多或发送超时时为 false，这条日志被丢弃 |
| data_truncated_bytes | data 超过单条上限时为它的字节数，这时日志中的 data 为 null；没有超过时为 null |
| budget_exhausted | 本次运行的日志已达到条数或字节数上限，这条和之后的日志都被丢弃 |

message 超过单条上限时被截断，末尾加上 `… [truncated]`。

**异常**：await 时，message 不是字符串，或 data 不能被 JSON 序列化，抛出 [PoaApiError](#poaapierror)，code 为 INVALID_ARGUMENT。

**示例**：

~~~js
Logger.info("开始处理", { files: 3 });

try {
  JSON.parse(raw);
} catch (error) {
  Logger.error("解析失败", { error: String(error) });
}

const logged = await Logger.debug("模型回复", reply);
if (logged.data_truncated_bytes !== null) {
  Logger.debug("模型回复过大，只记录长度", { bytes: logged.data_truncated_bytes });
}
~~~

### get_usage(target?)

**作用**：返回 token 用量和按 [token 价格](../02-configuration.md#token-价格) 估算的费用，不等待，也不载入已卸载的会话。不需要开启多 agent。

**输入类型**：target?: UsageTarget，统计范围：

~~~ts
type UsageTarget = { session_id: number } | { path: string };
~~~

- 省略：程序本身，以及它开启的全部会话和其中 agent 创建的各层子 agent。
- `{ session_id }`：ID 为 session_id 的会话，如 [AgentSession](01-agent.md#agentsession-对象) 或 [SessionInfo](03-agent-executor.md#sessioninfo) 的 session_id。
- `{ path }`：路径为 path 的会话，如 `/root/reviewer_1`；不以 `/` 开头时相对于程序自己的路径。

session_id 和 path 只能传一个。传入 target 时只统计这个会话本身和它已关闭的子 agent，不含仍打开的子 agent。已卸载的会话也可以查询。

**返回值类型**：Promise<[UsageSnapshot](#usagesnapshot)>。

**异常**：

- target 不是对象，或同时传入 session_id 和 path：抛出 TypeError。
- path 为空或不是合法的 agent 路径：抛出 [PoaApiError](#poaapierror)，code 为 INVALID_ARGUMENT。
- 会话不存在、已关闭，或不是程序及其会话开启的：抛出 PoaApiError，code 为 THREAD_NOT_FOUND。已关闭的会话的用量计入创建它的会话或程序本身的 exited。

**示例**：

~~~js
const usage = await get_usage();
text({ tokens: usage.run?.token_usage.total_tokens, cost_usd: usage.run?.cost_usd });

for (const s of usage.sessions) {
  text(`${s.path ?? "程序本身"} ${s.model} ${s.token_usage.total_tokens}`);
}

const reviewer = await get_usage({ path: "/root/reviewer_1" });
text(reviewer.total.output_tokens);
~~~

### TokenUsage

**作用**：累计使用的 token 数。

**类型定义**：

~~~ts
interface TokenUsage {
  input_tokens: number;
  cached_input_tokens: number;
  cache_write_input_tokens: number;
  output_tokens: number;
  reasoning_output_tokens: number;
  total_tokens: number;
}
~~~

| 字段 | 说明 |
| --- | --- |
| input_tokens | 输入 token 数 |
| cached_input_tokens | 命中缓存的输入 token 数 |
| cache_write_input_tokens | 写入缓存的输入 token 数 |
| output_tokens | 输出 token 数 |
| reasoning_output_tokens | 输出中用于推理的 token 数 |
| total_tokens | token 总数 |

### UsageSnapshot

**作用**：get_usage 的结果。

**类型定义**：

~~~ts
interface UsageSnapshot {
  total: TokenUsage;
  cost_usd: number | null;
  run: UsageTotal | null;
  exited: ExitedUsageSnapshot;
  sessions: SessionUsageBreakdown[];
}

interface UsageTotal {
  token_usage: TokenUsage;
  cost_usd: number | null;
}

interface ExitedUsageSnapshot {
  token_usage: TokenUsage;
  cost_usd: number | null;
  unpriced_with_usage: boolean;
  thread_count: number;
}

interface SessionUsageBreakdown {
  session_id: number | null;
  path: string | null;
  profile: string | null;
  model_provider: string;
  model: string;
  token_usage: TokenUsage;
  cost_usd: number | null;
}
~~~

| 字段 | 说明 |
| --- | --- |
| total | 统计范围内累计使用的 token，为 sessions 与 exited 之和，包括本次运行之前使用的 |
| cost_usd | total 的估算费用，单位美元。统计范围内有使用了 token 但没有设置价格的模型时为 null |
| run | 省略 target 时，为本次运行开始以来使用的 token（token_usage）和估算费用（cost_usd）；传入 target 时为 null |
| exited | 统计范围内已关闭的会话合计使用的 token 和估算费用。thread_count 为这些会话的数量；unpriced_with_usage 为 true 表示其中有使用了 token 但没有设置价格的会话，这时 cost_usd 为 null |
| sessions | 统计范围内每个打开的会话（含已卸载的）各自的用量，按路径排序，见下表 |

SessionUsageBreakdown 的字段：

| 字段 | 说明 |
| --- | --- |
| session_id | 会话的 ID；程序本身为 null |
| path | 会话的路径，如 `/root/reviewer_1`；没有时为 null |
| profile | 使用的 [LLM profile](../02-configuration.md#llm-profile)；没有使用时为 null |
| model_provider、model | 使用的 provider 和模型 |
| token_usage | 这个会话本身累计使用的 token，不含其子 agent |
| cost_usd | token_usage 的估算费用；模型没有设置价格时为 null |

### PoaApiError

**作用**：Brainary 拒绝 get_usage 或 Logger 的调用时抛出。按 code 判断原因，details 是附带的信息。

**类型定义**：

~~~ts
class PoaApiError extends Error {
  readonly code: PoaApiErrorCode;
  readonly details: Readonly<Record<string, unknown>>;
}

type PoaApiErrorCode =
  | "INVALID_ARGUMENT"
  | "UNKNOWN_API"
  | "NOT_A_POA_PROGRAM"
  | "BUSY"
  | "CANCELLED"
  | "UNAVAILABLE"
  | "THREAD_NOT_FOUND"
  | "INTERNAL_ERROR";
~~~

| code | 原因 |
| --- | --- |
| INVALID_ARGUMENT | 参数不合法，例如 path 不是合法的 agent 路径，或日志的 data 不能被 JSON 序列化 |
| UNKNOWN_API | 当前的 Brainary 不支持这个调用 |
| NOT_A_POA_PROGRAM | 调用方不是 PoA 程序 |
| THREAD_NOT_FOUND | 会话不存在、已关闭，或不在统计范围内 |
| BUSY | 程序正在等待提问的回答，暂时不能发起调用 |
| CANCELLED | 调用被取消，通常是程序正在结束 |
| UNAVAILABLE | Brainary 暂时无法处理，例如程序正在结束 |
| INTERNAL_ERROR | Brainary 内部错误 |

**示例**：

~~~js
import { PoaApiError } from "@brainary/poa-sdk/global";

try {
  text((await get_usage({ path: "reviewer_1" })).total.total_tokens);
} catch (error) {
  if (error instanceof PoaApiError && error.code === "THREAD_NOT_FOUND") text("reviewer_1 已关闭");
  else throw error;
}
~~~
