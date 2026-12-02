# AgentExecutor

AgentExecutor 启动、接管、等待、查询、追加消息、打断和关闭 agent，kind 为 "agent"。

- [start_session](#start_sessionagent-options)：由 [Agent](01-agent.md#agent) 启动 agent，返回可以运行多轮的 [AgentSession](01-agent.md#agentsession)。
- [run_once](#run_onceagent-message-message_items-options)：由 Agent 启动 agent，运行一轮并返回结果，结束后自动关闭。
- [attach_session](#attach_sessionsession_id)：按 ID 接管已经打开的 agent，例如之前启动、只保存了 session_id 的 agent。

按 ID 操作的方法（acquire_agent_result、get_status、append_message、interrupt、close）可以用于任何 agent，不限于本 AgentExecutor 启动的。使用 AgentExecutor 需要在 config.toml 中开启多 agent，见 [开启多 agent](../02-configuration.md#开启多-agent)。

以下示例中的 session 是 start_session 返回的会话：

~~~js
import { Agent, AgentExecutor, text } from "@brainary/poa-sdk";

const agentExecutor = new AgentExecutor();
const reviewer = Agent.create_agent({ name: "reviewer" });
const session = await agentExecutor.start_session(reviewer, { message: "检查 README" });
~~~

## 类型

### AgentStatus

**作用**：agent 的状态。

**类型定义**：

~~~ts
type AgentStatus =
  | "pending_init"
  | "running"
  | "interrupted"
  | "completed"
  | "errored"
  | "shutdown"
  | "not_found";
~~~

| 状态 | 含义 |
| --- | --- |
| pending_init | 已启动，尚未开始第一轮 |
| running | 正在运行一轮任务 |
| interrupted | 上一轮被打断 |
| completed | 上一轮已完成 |
| errored | 上一轮出错 |
| shutdown | 已停止 |
| not_found | 不存在或已关闭 |

处于 pending_init、interrupted、completed、errored 时，可以用 [AgentSession.run](01-agent.md#runmessage-message_items-timeout_ms) 开始新一轮。
completed 的最终回复和 errored 的错误信息用 [acquire_agent_result](#acquire_agent_resultsession_id-timeout_ms) 获取。

**示例**：

~~~js
if ((await agentExecutor.get_status(session.session_id)) === "completed") {
  text("finished");
}
~~~

### StartSessionOptions

**作用**：start_session 的选项。

**类型定义**：

~~~ts
interface StartSessionOptions {
  nickname?: string;
  ephemeral?: boolean;
  message?: string;
  message_items?: readonly MessageItem[];
}
~~~

| 字段 | 说明 |
| --- | --- |
| nickname | agent 的昵称，原样使用，不能与打开的 agent 重名，最长 64 字节；未传入时由 Brainary 分配 |
| ephemeral | 是否不保存这个 agent 的会话记录，覆盖 Agent 的 [agent_config.ephemeral](02-agent-config.md#agentconfig) |
| message | 第一轮的文本消息 |
| message_items | 第一轮的消息项，见 [MessageItem](04-message-item.md)。同时传入 message 时，message 作为第一个文本项排在消息项之前 |

传入 message 或 message_items 时，agent 启动后立即开始第一轮，用 [acquire_result](01-agent.md#acquire_resulttimeout_ms) 获取结果；都不传时 agent 处于 pending_init，等待 [run](01-agent.md#runmessage-message_items-timeout_ms)。

### RunOnceOptions

**作用**：run_once 的选项。

**类型定义**：

~~~ts
interface RunOnceOptions {
  timeout_ms?: number;
  nickname?: string;
  ephemeral?: boolean;
}
~~~

| 字段 | 说明 |
| --- | --- |
| timeout_ms | 最长等待时间，单位毫秒，与 [acquire_agent_result](#acquire_agent_resultsession_id-timeout_ms) 相同 |
| nickname | 与 [StartSessionOptions](#startsessionoptions) 的 nickname 相同 |
| ephemeral | 与 StartSessionOptions 的 ephemeral 相同 |

### Handle

**作用**：agent 的 ID、名称和状态，是 [AppendMessageResult](#appendmessageresult) 的一部分。

**类型定义**：

~~~ts
interface Handle {
  session_id: number;
  agent_name: string;
  agent_status: AgentStatus;
}
~~~

| 字段 | 说明 |
| --- | --- |
| session_id | agent 的 ID |
| agent_name | AgentExecutor.append_message：agent 的路径，如 `/root/reviewer_1`；[AgentSession.append_message](01-agent.md#append_messagemessage-message_items-immediately)：会话的 Agent 的 name，用 attach_session 接管的会话为 agent 的路径 |
| agent_status | 调用时 agent 的状态；之后的状态用 [get_status](#get_statussession_id) 获取 |

### AppendMessageResult

**作用**：append_message 的结果。

**类型定义**：

~~~ts
interface AppendMessageResult extends Handle {
  withdrawn: AgentResult[];
}
~~~

| 字段 | 说明 |
| --- | --- |
| session_id、agent_name、agent_status | 见 [Handle](#handle)；agent_status 为消息送达后 agent 的状态 |
| withdrawn | immediately 为 true 时，这个 agent 之前结束、程序还没有读取的各轮结果，按时间先后排列；之后 acquire_agent_result 返回的是新一轮的结果。immediately 为 false 时为空数组 |

**示例**：

~~~js
const appended = await agentExecutor.append_message(session.session_id, "改为检查 CHANGELOG", undefined, true);
for (const old of appended.withdrawn) text({ skipped: old.result });
~~~

### InterruptResult

**作用**：interrupt 的结果。

**类型定义**：

~~~ts
interface InterruptResult {
  session_id: number;
  interrupted: boolean;
  agent_status: AgentStatus;
}
~~~

| 字段 | 说明 |
| --- | --- |
| session_id | agent 的 ID |
| interrupted | 是否打断了正在运行的一轮；agent 本来没有在运行时为 false |
| agent_status | 打断后的状态：打断了一轮时为 interrupted，否则为原来的状态 |

### CloseResult

**作用**：close 的结果。

**类型定义**：

~~~ts
interface CloseResult {
  session_id: number;
  status: AgentStatus;
}
~~~

| 字段 | 说明 |
| --- | --- |
| session_id | agent 的 ID |
| status | Brainary 报告的关闭结果，为 shutdown；之后用 get_status 查询时为 not_found |

## 方法

### start_session(agent, options?)

**作用**：由 Agent 在 Brainary 中启动一个 agent，返回它的会话。agent 的路径为 `/root/<name>_<n>`，n 从 1 开始依次编号；同一个 Agent 可以启动多个会话，各自独立。agent 可以使用的工具见 [agent 的工具](02-agent-config.md#agent-的工具)。

**输入类型**：

- agent: [Agent](01-agent.md#agent-对象)，必填。
- options?: [StartSessionOptions](#startsessionoptions)。

**返回值类型**：Promise<[AgentSession](01-agent.md#agentsession-对象)>，agent 为传入的 Agent。

**异常**：

- options 中传入的 message 为空白字符串，或只传入空的 message_items：抛出 TypeError。
- Brainary 拒绝时抛出 [MultiAgentError](01-agent.md#multiagenterror)，agent 不会启动。例如：
  - 模型、profile 或推理强度不可用：UNKNOWN_MODEL、UNKNOWN_PROFILE、UNSUPPORTED_REASONING_EFFORT；
  - nickname 重名：AGENT_NICKNAME_CONFLICT；可分配的昵称已用完：AGENT_NICKNAMES_EXHAUSTED；
  - name 或 nickname 超过 64 字节、消息项不合法：INVALID_ARGUMENT；
  - 新 agent 的层级超过 [max_depth](../02-configuration.md#agent-层级和数量)：AGENT_DEPTH_LIMIT；
  - 打开的 agent 数已达到 max_concurrent_threads_per_session：AGENT_LIMIT_REACHED。

**示例**：

~~~js
const writer = Agent.create_agent({ name: "writer", agent_config: { model: "gpt-5.6-luna", reasoning_effort: "high" } });
const draft = await agentExecutor.start_session(writer, { nickname: "Ada" });
const first = await draft.run("写一段产品介绍", undefined, 300_000);
const second = await draft.run("缩短到 50 字以内", undefined, 300_000);
text(second.result);
await draft.close();
~~~

### attach_session(session_id)

**作用**：按 ID 得到一个已经打开的 agent 的会话，立即返回，不调用 Brainary。返回的会话与启动时得到的会话作用于同一个 agent，可以多次接管。

**输入类型**：session_id: number，必填。

**返回值类型**：[AgentSession](01-agent.md#agentsession-对象)，agent 为 undefined。

ID 不存在或 agent 已关闭时不抛出异常；之后调用会话的方法时，status 返回 "not_found"，run 抛出 [AgentNotIdleError](01-agent.md#agentnotidleerror)，append_message、interrupt 和 close 抛出 MultiAgentError（THREAD_NOT_FOUND）。

**示例**：

~~~js
const id = session.session_id;
// ……之后只有 ID 时
const attached = agentExecutor.attach_session(id);
const result = await attached.run("继续检查 CHANGELOG");
text(result.result);
~~~

### run_once(agent, message?, message_items?, options?)

**作用**：由 Agent 启动一个 agent，运行一轮并等待结果，结果返回前关闭这个 agent。同一个 Agent 可以同时调用多次 run_once，各自启动独立的 agent。

**输入类型**：

- agent: [Agent](01-agent.md#agent-对象)，必填。
- message?: string，任务的文本消息。
- message_items?: readonly [MessageItem](04-message-item.md)[]，任务的消息项。同时传入 message 时，message 作为第一个文本项排在消息项之前。
- options?: [RunOnceOptions](#runonceoptions)。不传 message_items 时，options 可以直接跟在 message 后面，如 `run_once(agent, "检查 README", { timeout_ms: 300_000 })`。

message 和 message_items 至少传入一项。

**返回值类型**：Promise<[AgentResult](01-agent.md#agentresult)>。这一轮被打断时 agent_status 为 interrupted；agent 在等待期间被关闭时为 not_found。

**异常**：

- message 和 message_items 都未传入，或 message 为空白字符串：抛出 TypeError，agent 不会启动。
- timeout_ms 不是正整数：抛出 RangeError，agent 不会启动。
- 超时：抛出 [AgentResultTimeoutError](01-agent.md#agentresulttimeouterror)。这个 agent 不会关闭，继续运行；用 `attach_session(error.session_id)` 接管它，获取结果或关闭。
- Brainary 拒绝时抛出 [MultiAgentError](01-agent.md#multiagenterror)，原因与 start_session 相同。

**示例**：

~~~js
const summarizer = Agent.create_agent({ name: "summarizer" });
const results = await Promise.all(
  ["src/", "docs/"].map((dir) => agentExecutor.run_once(summarizer, `总结 ${dir} 的内容`, { timeout_ms: 300_000 })),
);
text(results.map((result) => result.result));
~~~

### acquire_agent_result(session_id, timeout_ms?)

**作用**：等待指定 agent 的当前一轮结束并返回结果。这一轮已经结束时立即返回最近一轮的结果；agent 不存在或已关闭时立即返回。

**输入类型**：

- session_id: number，必填。
- timeout_ms?: number，最长等待时间，单位毫秒。省略时使用 config.toml 中的 [默认等待时间](../02-configuration.md#等待时间)，默认 30000。有效范围默认为 10000–3600000，超出范围按边界值处理。

**返回值类型**：Promise<[AgentResult](01-agent.md#agentresult)>。不存在或已关闭的 agent 返回 agent_status 为 not_found 的结果。

**异常**：

- timeout_ms 不是正整数：抛出 RangeError。
- 超时：抛出 [AgentResultTimeoutError](01-agent.md#agentresulttimeouterror)。agent 继续运行，可以再次调用本方法。
- Brainary 拒绝本次调用：抛出 [MultiAgentError](01-agent.md#multiagenterror)。

还没有开始第一轮的 agent（pending_init）不会结束，本方法会等到超时。

**示例**：

~~~js
const result = await agentExecutor.acquire_agent_result(session.session_id, 120_000);
text({ status: result.agent_status, answer: result.result, error: result.error });
~~~

### get_status(session_id)

**作用**：返回指定 agent 的当前状态，不等待。

**输入类型**：session_id: number，必填。

**返回值类型**：Promise<[AgentStatus](#agentstatus)>。不存在或已关闭的 agent 返回 "not_found"。

**示例**：

~~~js
const status = await agentExecutor.get_status(session.session_id);
if (status === "completed" || status === "errored") {
  const result = await agentExecutor.acquire_agent_result(session.session_id);
  text(result.result ?? result.error);
}
~~~

### append_message(session_id, message?, message_items?, immediately?)

**作用**：向指定 agent 追加消息，不等待处理结果。[AgentSession.append_message](01-agent.md#append_messagemessage-message_items-immediately) 是作用于该会话的同一操作。

**输入类型**：

- session_id: number，必填。
- message?: string，追加的文本消息。
- message_items?: readonly [MessageItem](04-message-item.md)[]，追加的消息项。同时传入 message 时，message 作为第一个文本项排在消息项之前。
- immediately?: boolean，默认为 false：
  - false：正在运行的一轮会读到这条消息；agent 空闲时，消息留到下一轮。
  - true：打断正在运行的一轮，立即开始新的一轮处理这条消息，用 acquire_agent_result 获取这一轮的结果；程序还没有读取的该 agent 之前的结果放在返回值的 withdrawn 中。

message 和 message_items 至少传入一项。

**返回值类型**：Promise<[AppendMessageResult](#appendmessageresult)>，agent_name 为 agent 的路径。

**异常**：

- message 和 message_items 都未传入，或 message 为空白字符串：抛出 TypeError。
- agent 不存在或已关闭：抛出 [MultiAgentError](01-agent.md#multiagenterror)，code 为 THREAD_NOT_FOUND。

**示例**：

~~~js
await agentExecutor.append_message(session.session_id, "补充一条风险", undefined, true);
const result = await agentExecutor.acquire_agent_result(session.session_id, 60_000);
text(result.result);
~~~

### interrupt(session_id)

**作用**：打断指定 agent 正在运行的一轮，等这一轮停止后返回。agent 没有在运行时不做任何操作。
打断后，之后用 acquire_agent_result 得到 agent_status 为 interrupted 的结果；用 append_message 默认方式留到下一轮的消息仍然保留。

**输入类型**：session_id: number，必填。

**返回值类型**：Promise<[InterruptResult](#interruptresult)>。

**异常**：agent 不存在或已关闭时抛出 [MultiAgentError](01-agent.md#multiagenterror)，code 为 THREAD_NOT_FOUND。

**示例**：

~~~js
const stopped = await agentExecutor.interrupt(session.session_id);
text({ interrupted: stopped.interrupted, status: stopped.agent_status });
~~~

### close(session_id)

**作用**：按 ID 关闭一个 agent。只关闭这一个 agent，它自己创建的子 agent 不会一起关闭，可以按各自的 ID 关闭。
关闭后 get_status 返回 "not_found"，并释放 max_concurrent_threads_per_session 的名额。

**输入类型**：session_id: number，必填。

**返回值类型**：Promise<[CloseResult](#closeresult)>。

**异常**：agent 不存在或已关闭时抛出 [MultiAgentError](01-agent.md#multiagenterror)，code 为 THREAD_NOT_FOUND。

**示例**：

~~~js
const result = await agentExecutor.acquire_agent_result(session.session_id, 300_000);
text(result.result);
const closed = await agentExecutor.close(session.session_id);
text(closed.status); // "shutdown"
~~~
