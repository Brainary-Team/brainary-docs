# 更新日志

## 0.3.0

0.3.0 的 agent 接口改用 Brainary 的多 agent v3，并按「Agent 定义 + 会话」重新设计：[Agent](05-api-reference/01-agent.md#agent) 只定义 agent，[AgentSession](05-api-reference/01-agent.md#agentsession) 是开启后可以运行多轮的会话。IO、helper、FileExecutor、TerminalExecutor、McpExecutor 和 PoA 的接口不变。

### 从 0.2.0 升级

1. 更新依赖：

   ```bash
   npm install @brainary/poa-sdk@0.3.0
   ```

2. 在 `config.toml` 中开启多 agent，见 [开启多 agent](02-configuration.md#开启多-agent)：

   ```toml
   [features]
   multi_agent_v3 = true
   ```

   `[agents]` 中的 `default_subagent_model` 不再生效：没有设置 model 和 profile 的 agent 使用与程序相同的模型。

3. 按下文修改程序。

### 创建和运行 agent

0.2.0：

```ts
const agentExecutor = new AgentExecutor();
const reviewer = await agentExecutor.create_agent({
  name: "reviewer",
  agent_config: { model: { model_id: "gpt-5.6-luna", provider: "vendor" }, system_prompt: "只报告可复现的问题" },
});
const result = await reviewer.run("检查 README", undefined, null, 120_000);
text(result.result);
await reviewer.close();
```

0.3.0：

```ts
const agentExecutor = new AgentExecutor();
const reviewer = Agent.create_agent({
  name: "reviewer",
  agent_config: { model: "gpt-5.6-luna", developer_instructions: "只报告可复现的问题" },
});
const session = await agentExecutor.start_session(reviewer);
const result = await session.run("检查 README", undefined, 120_000);
text(result.result);
await session.close();

// 只运行一轮时，run_once 开启会话、返回结果并关闭会话
const once = await agentExecutor.run_once(reviewer, "检查 README", { timeout_ms: 120_000 });
```

| 0.2.0 | 0.3.0 |
| --- | --- |
| `await agentExecutor.create_agent(spec)` | [Agent.create_agent(spec)](05-api-reference/01-agent.md#agentcreate_agentspec)：静态方法，同步返回，不调用 Brainary；再用 [start_session](05-api-reference/03-agent-executor.md#start_sessionagent-options) 开启会话 |
| `agentExecutor.spawn_agent(spec)`，SpawnSpec | [run_once(agent, message)](05-api-reference/03-agent-executor.md#run_onceagent-message-message_items-options)，或 `start_session(agent, { message })` |
| `agent.run(message, items, output_schema, timeout_ms)` | [session.run(message, message_items, timeout_ms)](05-api-reference/01-agent.md#runmessage-message_items-timeout_ms)，删除 output_schema 参数 |
| `agent.close()`、`agent.status()` | `session.close()`、`session.status()` |
| `agent.resume()`、`agentExecutor.resume(agent_id)` | 删除 |
| `AgentExecutor.tools` | 删除 |
| `agent_id: string` | `session_id: number`，包括 AgentResult、Handle、AgentNotIdleError、AgentResultTimeoutError 和 AgentExecutor 按 ID 操作的方法 |

行为变化：

- run 和 acquire_agent_result 不传 timeout_ms 时，等待 config.toml 中的 [默认等待时间](02-configuration.md#等待时间)（默认 30000 毫秒），不再固定为 30 秒。
- close 只关闭指定的会话，其中 agent 创建的子 agent 不再一起关闭；返回 [CloseResult](05-api-reference/03-agent-executor.md#closeresult)，不再返回关闭前的状态。
- [AgentResult](05-api-reference/01-agent.md#agentresult) 删除 schema_result，新增 turn_id 和 truncated。
- [CreateAgentSpec](05-api-reference/01-agent.md#createagentspec) 的 agent_config 可以省略；name 只能使用小写字母、数字和 `_`，不能为 "root"。

### AgentConfig

| 0.2.0 | 0.3.0 |
| --- | --- |
| `model: { model_id, provider, reasoning_effort }`，必填 | `model?: string` 或 `profile?: string`（二选一），以及 `reasoning_effort?: string`；都可以省略。使用其他 provider 的模型时，在 config.toml 中声明 [LLM profile](02-configuration.md#llm-profile)，用 profile 选用 |
| `system_prompt` | 改名为 `developer_instructions` |
| `capabilities`（brainary_tool、mcp） | 删除。agent 可以使用的工具见 [agent 的工具](05-api-reference/02-agent-config.md#agent-的工具) |
| `runtime`（workspace、sandbox、approval_policy） | 删除。agent 使用与程序相同的沙箱、审批策略和工作目录 |

删除的类型：ModelSpec、Capabilities、McpGrant、RuntimeSpec、Sandbox、ApprovalPolicy、SpawnSpec。

新增 `ephemeral`：为 true 时不保存会话记录，见 [会话记录](02-configuration.md#会话记录)。

### MessageItem

- 删除 local_image 和 local_audio。图片和音频改用 image、audio 项，以 data URL 传入，见 [MessageItem](05-api-reference/04-message-item.md#messageitem)。
- text 项新增可选的 text_elements，见 [TextElement](05-api-reference/04-message-item.md#textelement)。

### BrainaryTool

删除 web_search、request_user_input、clock__sleep，以及 spawn_agent、create_agent、send_input、wait_agent、resume_agent、close_agent、get_agent_status。

### global

删除 set_timeout、clear_timeout、timed 及类型 TimeoutId、TimedResult。改用运行时直接提供的 setTimeout、clearTimeout 和 performance.now()，见 [运行环境](07-runtime.md)：

```ts
// 0.2.0
const { value, ms } = await timed(() => work());

// 0.3.0
const start = performance.now();
const value = await work();
const ms = performance.now() - start;
```

### 新增

- [AgentSession](05-api-reference/01-agent.md#agentsession)：run、acquire_result、append_message、interrupt、status、close。
- [AgentExecutor](05-api-reference/03-agent-executor.md)：start_session、run_once、attach_session、list_sessions、wait_sessions、append_message、interrupt。
- [get_usage](05-api-reference/08-global.md#get_usagetarget)：查询程序和会话的 token 用量与估算费用，价格在 config.toml 中设置，见 [token 价格](02-configuration.md#token-价格)。
- 会话卸载：会话名额已满时，Brainary 卸载空闲的会话，再次发送消息时自动载入，见 [agent 层级和数量](02-configuration.md#agent-层级和数量)。
- [MultiAgentError](05-api-reference/01-agent.md#multiagenterror)：Brainary 拒绝 agent 相关调用时抛出，按 code 判断原因；[PoaApiError](05-api-reference/08-global.md#poaapierror)：Brainary 拒绝 get_usage 时抛出。
