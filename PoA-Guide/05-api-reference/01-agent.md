# Agent 与 AgentSession

- [Agent](#agent)：用 [Agent.create_agent](#agentcreate_agentspec) 定义的 agent，只保存名称和配置，不调用 Brainary。同一个 Agent 可以在模块顶层定义，供多个会话和多次 [run_once](03-agent-executor.md#run_onceagent-message-message_items-options) 同时使用。
- [AgentSession](#agentsession)：用 [start_session](03-agent-executor.md#start_sessionagent-options) 开启或用 [attach_session](03-agent-executor.md#attach_sessionsession_id) 接管的会话，即用 Agent 在 Brainary 中打开的一个 agent 实例，可以运行多轮，对话在各轮之间保留。

## Agent

### Agent 对象

**作用**：Agent.create_agent 返回的 agent 定义。Agent 对象只能用 Agent.create_agent 创建，创建后不能修改。

**类型定义**：

~~~ts
class Agent {
  readonly name: string;
  readonly description: string | undefined;
  readonly agent_config: Readonly<AgentConfig> | undefined;
}
~~~

| 属性 | 说明 |
| --- | --- |
| name、description | 调用 Agent.create_agent 时传入的值 |
| agent_config | 传入的 agent_config 的副本；之后修改传入的对象不影响 Agent |

### CreateAgentSpec

**作用**：Agent.create_agent 的参数。

**类型定义**：

~~~ts
interface CreateAgentSpec {
  name: string;
  description?: string;
  agent_config?: AgentConfig;
}
~~~

| 字段 | 说明 |
| --- | --- |
| name | 必填，agent 的名称，决定会话的路径 `/root/<name>_<n>`。只能使用小写字母、数字和 `_`，不能为 "root"，最长 64 字节。多个 Agent 可以使用同一个 name |
| description | agent 的说明，只保存在 Agent 对象上 |
| agent_config | 模型、推理强度、开发者指令等，见 [AgentConfig](02-agent-config.md)；省略时与当前程序相同 |

### Agent.create_agent(spec)

**作用**：定义一个 agent，立即返回 Agent，不调用 Brainary。调用 [start_session](03-agent-executor.md#start_sessionagent-options) 或 [run_once](03-agent-executor.md#run_onceagent-message-message_items-options) 时才在 Brainary 中开启会话，模型、profile 和推理强度也在那时检查。

**输入类型**：spec: [CreateAgentSpec](#createagentspec)。

**返回值类型**：[Agent](#agent-对象)。

**异常**：以下情况抛出 TypeError：

- name 不是字符串、含 `[a-z0-9_]` 以外的字符或为 "root"；
- agent_config 不是对象；
- agent_config 同时设置了 model 和 profile。

**示例**：

~~~js
import { Agent } from "@brainary/poa-sdk";

const reviewer = Agent.create_agent({
  name: "reviewer",
  description: "审查代码",
  agent_config: { model: "gpt-5.6-luna", reasoning_effort: "high", developer_instructions: "只报告可复现的问题" },
});
const helper = Agent.create_agent({ name: "helper" }); // 与程序使用相同的模型
~~~

## AgentSession

以下示例中的 session 均按如下方式开启：

~~~js
import { Agent, AgentExecutor, text } from "@brainary/poa-sdk";

const agentExecutor = new AgentExecutor();
const reviewer = Agent.create_agent({ name: "reviewer", agent_config: { model: "gpt-5.6-luna" } });
const session = await agentExecutor.start_session(reviewer);
~~~

### AgentSession 对象

**作用**：一个打开的会话。run 只运行一轮，不关闭会话；不再使用时调用 [close](#close)。

**类型定义**：

~~~ts
class AgentSession {
  readonly session_id: number;
  readonly agent: Agent | undefined;
}
~~~

| 属性 | 说明 |
| --- | --- |
| session_id | 会话的 ID，可以传给 [AgentExecutor](03-agent-executor.md) 中按 ID 操作的方法 |
| agent | 开启会话所用的 Agent；用 attach_session 接管的会话为 undefined |

**示例**：

~~~js
text({ id: session.session_id, name: session.agent?.name });
~~~

### run(message?, message_items?, timeout_ms?)

**作用**：开始新的一轮，并等待这一轮结束。

**输入类型**：

- message?: string，本轮的文本消息。
- message_items?: readonly [MessageItem](04-message-item.md)[]，本轮的消息项。同时传入 message 时，message 作为第一个文本项排在消息项之前。
- timeout_ms?: number，最长等待时间，单位毫秒，与 [acquire_agent_result](03-agent-executor.md#acquire_agent_resultsession_id-timeout_ms) 相同。

message 和 message_items 至少传入一项。会话的状态为 pending_init、completed、errored 或 interrupted 时才能运行。

**返回值类型**：Promise<[AgentResult](#agentresult)>。

**异常**：

- message 和 message_items 都未传入，或 message 为空白字符串：抛出 TypeError。
- timeout_ms 不是正整数：抛出 RangeError。
- 会话的状态为 running、shutdown 或 not_found：抛出 [AgentNotIdleError](#agentnotidleerror)，消息不会发送。
- 超时：抛出 [AgentResultTimeoutError](#agentresulttimeouterror)。这一轮继续运行，之后用 [acquire_result](#acquire_resulttimeout_ms) 获取结果。
- Brainary 拒绝本次调用：抛出 [MultiAgentError](#multiagenterror)。例如会话已卸载，且没有名额重新载入时，code 为 AGENT_LIMIT_REACHED，见 [agent 层级和数量](../02-configuration.md#agent-层级和数量)。

**示例**：

~~~js
const result = await session.run("检查 README", undefined, 120_000);
text({ status: result.agent_status, answer: result.result });

const next = await session.run("结合截图说明问题", [{ type: "image", image_url: "data:image/png;base64,iVBORw0KGgo..." }]);
text(next.result);
~~~

### acquire_result(timeout_ms?)

**作用**：等待当前一轮结束并返回结果；这一轮已经结束时立即返回最近一轮的结果。与 [AgentExecutor.acquire_agent_result](03-agent-executor.md#acquire_agent_resultsession_id-timeout_ms) 相同，作用于当前会话。

**输入类型**：timeout_ms?: number，最长等待时间，单位毫秒，与 acquire_agent_result 相同。

**返回值类型**：Promise<[AgentResult](#agentresult)>。会话已关闭时返回 agent_status 为 not_found 的结果。

**异常**：

- timeout_ms 不是正整数：抛出 RangeError。
- 超时：抛出 [AgentResultTimeoutError](#agentresulttimeouterror)。这一轮继续运行，可以再次调用本方法。
- Brainary 拒绝本次调用：抛出 [MultiAgentError](#multiagenterror)。

**示例**：

~~~js
const started = await agentExecutor.start_session(reviewer, { message: "检查 src/ 中的错误处理" });
const result = await started.acquire_result(300_000);
text(result.result);
~~~

### append_message(message?, message_items?, immediately?)

**作用**：向会话追加消息，不等待处理结果。与 [AgentExecutor.append_message](03-agent-executor.md#append_messagesession_id-message-message_items-immediately) 相同，作用于当前会话。

**输入类型**：

- message?: string，追加的文本消息。
- message_items?: readonly [MessageItem](04-message-item.md)[]，追加的消息项。同时传入 message 时，message 作为第一个文本项排在消息项之前。
- immediately?: boolean，默认为 false：
  - false：正在运行的一轮会读到这条消息；会话空闲时，消息留到下一轮。
  - true：打断正在运行的一轮，立即开始新的一轮处理这条消息，用 acquire_result 获取这一轮的结果。

message 和 message_items 至少传入一项。

**返回值类型**：Promise<[AppendMessageResult](03-agent-executor.md#appendmessageresult)>，agent_name 为开启会话所用的 Agent 的 name；用 attach_session 接管的会话为会话的路径。

**异常**：

- message 和 message_items 都未传入，或 message 为空白字符串：抛出 TypeError。
- 会话已关闭、会话已卸载且没有名额重新载入等 Brainary 拒绝本次调用的情况：抛出 [MultiAgentError](#multiagenterror)。

**示例**：

~~~js
await session.append_message("优先检查认证逻辑", undefined, true);
const result = await session.acquire_result(60_000);
text(result.result);
~~~

### interrupt()

**作用**：打断会话正在运行的一轮，等这一轮停止后返回。与 [AgentExecutor.interrupt](03-agent-executor.md#interruptsession_id) 相同，作用于当前会话。

**输入类型**：无。

**返回值类型**：Promise<[InterruptResult](03-agent-executor.md#interruptresult)>。

**异常**：会话已关闭等 Brainary 拒绝本次调用的情况，抛出 [MultiAgentError](#multiagenterror)。

**示例**：

~~~js
const stopped = await session.interrupt();
text({ interrupted: stopped.interrupted, status: stopped.agent_status });
~~~

### close()

**作用**：关闭会话。只关闭这一个会话，其中 agent 创建的子 agent 不会一起关闭。关闭后 status() 返回 "not_found"，并释放 [max_concurrent_threads_per_session](../02-configuration.md#agent-层级和数量) 的名额。开启会话所用的 Agent 不受影响，可以再开启新的会话。

**输入类型**：无。

**返回值类型**：Promise<[CloseResult](03-agent-executor.md#closeresult)>。

**异常**：会话已关闭时抛出 [MultiAgentError](#multiagenterror)，code 为 THREAD_NOT_FOUND。

**示例**：

~~~js
const closed = await session.close();
text(closed.status); // "shutdown"
~~~

### status()

**作用**：返回会话的当前状态，不等待。

**输入类型**：无。

**返回值类型**：Promise<[AgentStatus](03-agent-executor.md#agentstatus)>。已关闭的会话返回 "not_found"。

**示例**：

~~~js
if ((await session.status()) === "completed") {
  text("上一轮已完成");
}
~~~

## AgentResult

**作用**：一轮运行的结果，由 run、acquire_result、run_once、acquire_agent_result 和 wait_sessions 返回。

**类型定义**：

~~~ts
interface AgentResult {
  session_id: number;
  turn_id: string | null;
  result: string | null;
  error: string | null;
  truncated: boolean;
  agent_status: AgentStatus;
}
~~~

| 字段 | 说明 |
| --- | --- |
| session_id | 会话的 ID |
| turn_id | 这一轮的 ID，每一轮各不相同；会话不存在或已关闭时为 null |
| result | agent_status 为 completed 时为 agent 的最终回复；agent 没有回复或为其他状态时为 null |
| error | agent_status 为 errored 时为错误信息；其他状态为 null |
| truncated | result 或 error 是否被截断。超过约 900 token 的文本只保留开头和结尾，中间删去的部分换成 `…N tokens truncated…` 这样的标记 |
| agent_status | 本轮结束时的状态：completed、errored、interrupted、shutdown 或 not_found |

需要结构化结果时，让 agent 回复 JSON，再用 [parse_json_reply](09-helper.md#parse_json_replyraw) 解析 result。

**示例**：

~~~js
import { parse_json_reply } from "@brainary/poa-sdk";

const result = await session.run('只回复 JSON：{"issues": string[]}');
if (result.agent_status === "completed") {
  const parsed = parse_json_reply(result.result);
  text(parsed.error === null ? parsed.value : result.result);
} else {
  text({ status: result.agent_status, error: result.error });
}
~~~

## 错误

### AgentNotIdleError

**作用**：run 发现会话正在运行（running）或已关闭（shutdown、not_found）时抛出。

**类型定义**：

~~~ts
class AgentNotIdleError extends Error {
  readonly session_id: number;
  readonly agent_status: AgentStatus;  // 抛出时会话的状态
}
~~~

### AgentResultTimeoutError

**作用**：run、acquire_result、run_once 或 acquire_agent_result 超时时抛出。这一轮继续运行，可以用 session_id 再次获取结果。

**类型定义**：

~~~ts
class AgentResultTimeoutError extends Error {
  readonly session_id: number;
}
~~~

**示例**：

~~~js
import { AgentNotIdleError, AgentResultTimeoutError } from "@brainary/poa-sdk";

try {
  text((await session.run("继续检查")).result);
} catch (error) {
  if (error instanceof AgentNotIdleError) text({ busy: error.agent_status });
  else if (error instanceof AgentResultTimeoutError) text(`${error.session_id} 仍在运行`);
  else throw error;
}
~~~

### MultiAgentError

**作用**：Brainary 拒绝 AgentSession 或 AgentExecutor 的一次调用时抛出，例如参数不合法、会话已关闭、打开的会话数达到上限。按 code 判断原因，details 是该原因附带的信息。

**类型定义**：

~~~ts
class MultiAgentError extends Error {
  readonly code: MultiAgentErrorCode;
  readonly details: MultiAgentErrorDetailsMap[MultiAgentErrorCode];  // 判断 code 后收窄为对应的类型
}
~~~

| code | details | 原因 |
| --- | --- | --- |
| INVALID_ARGUMENT | [InvalidArgumentDetails](#invalidargumentdetails) | 参数不合法 |
| UNKNOWN_MODEL | {} | model 不是当前 provider 提供的模型 |
| UNKNOWN_PROFILE | { profile: string } | config.toml 中没有这个 [LLM profile](../02-configuration.md#llm-profile) |
| UNSUPPORTED_REASONING_EFFORT | { supported: string[] } | 模型不支持该推理强度，supported 为支持的取值 |
| AGENT_LIMIT_REACHED | { max_threads: number } | [max_concurrent_threads_per_session](../02-configuration.md#agent-层级和数量) 的名额已满，且没有可以卸载的会话 |
| AGENT_DEPTH_LIMIT | { max_depth: number } | 新会话的层级超过 [max_depth](../02-configuration.md#agent-层级和数量) |
| AGENT_PATH_CONFLICT | { path: string } | 新会话的路径已被打开的会话占用 |
| AGENT_NICKNAME_CONFLICT | { nickname: string } | 打开的会话中已有同名 nickname |
| AGENT_NICKNAMES_EXHAUSTED | {} | 未传入 nickname，且可分配的昵称已用完 |
| SELF_TARGET | {} | 操作的是调用方自己 |
| THREAD_NOT_FOUND | {} | 会话不存在或已关闭 |
| THREAD_UNAVAILABLE | {} | 会话正在关闭 |
| RESULT_CAPACITY | { max_results: number } | 程序还没有读取的 agent 结果已有 max_results 个（默认 128），不能再开始新的一轮；用 acquire_result、acquire_agent_result 或 wait_sessions 读取结果后再试 |
| PERSISTENCE_FAILED | {} | 关闭前保存会话记录失败，会话仍处于打开状态 |
| UNAVAILABLE | {} | Brainary 暂时无法处理，通常是会话正在结束 |
| BUSY | {} | 程序正在等待提问的回答，暂时不能发起调用 |
| CANCELLED | {} | 调用被取消，通常是程序正在结束 |
| INTERNAL_ERROR | {} | Brainary 内部错误 |

**示例**：

~~~js
import { MultiAgentError } from "@brainary/poa-sdk";

try {
  await agentExecutor.start_session(reviewer, { message: "检查 README", nickname: "Ada" });
} catch (error) {
  if (error instanceof MultiAgentError && error.code === "AGENT_NICKNAME_CONFLICT") text(`${error.details.nickname} 已被使用`);
  else throw error;
}
~~~

### InvalidArgumentDetails

**作用**：code 为 INVALID_ARGUMENT 时的 details，field 指出不合法的参数，reason 说明原因。

**类型定义**：

~~~ts
type InvalidArgumentDetails = { field: string } & (
  | {
    reason:
      | "malformed" | "missing" | "empty" | "invalid_name" | "invalid_path" | "not_supported"
      | "conflicting_model_and_profile" | "persona_differs" | "unsupported_module" | "unknown_module"
      | "invalid_ltm" | "invalid_namespace" | "ltm_namespace_taken" | "unknown_mcp_server" | "duplicate_mcp_server";
  }
  | { reason: "too_long"; max_bytes: number }
  | { reason: "too_many_attachments"; max_attachments: number }
  | { reason: "too_many_modules"; max_modules: number }
  | { reason: "out_of_range"; min: number; max: number }
);
~~~

| reason | 含义 |
| --- | --- |
| malformed | 类型或格式不对 |
| missing | 缺少必填参数 |
| empty | 为空或只有空白，例如图片的 image_url 为空 |
| invalid_name | 不是合法的名称 |
| invalid_path | 不是合法的 agent 路径 |
| not_supported | 不支持的取值，例如 Brainary 不接受的消息项类型 |
| too_long | 超过 max_bytes 字节，例如 Agent 的 name、nickname 超过 64 字节 |
| too_many_attachments | 一条消息中的图片和音频超过 max_attachments 个 |
| out_of_range | 数值超出 [min, max] |
| conflicting_model_and_profile | 同时指定了 model 和 profile；Agent.create_agent 已先抛出 TypeError，PoA SDK 当前不会用到 |
| persona_differs、unsupported_module、unknown_module、too_many_modules、invalid_ltm、invalid_namespace、ltm_namespace_taken、unknown_mcp_server、duplicate_mcp_server | 内联 PoA 包的参数不合法，PoA SDK 当前不会用到 |
