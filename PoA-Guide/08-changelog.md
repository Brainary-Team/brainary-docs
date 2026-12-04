# 更新日志

## 0.3.0

0.3.0 的 agent 接口改用 Brainary 的多 agent v3，并按「Agent 定义 + 会话」重新设计：[Agent](05-api-reference/01-agent.md#agent) 只定义 agent，[AgentSession](05-api-reference/01-agent.md#agentsession) 是开启后可以运行多轮的会话。

升级时先把 Brainary 更新到 0.3.0，再更新依赖，并在 `config.toml` 中开启多 agent（见 [开启多 agent](02-configuration.md#开启多-agent)），然后按下文修改程序：

```bash
npm install @brainary/poa-sdk@0.3.0
# 用到 Working Memory 时
npm install @brainary/wm-sdk@0.3.0
```

```toml
[features]
multi_agent_v3 = true
```

### 删除

以下功能没有替代，用到它们的代码需要删除：

- `agent.resume()` 和 `agentExecutor.resume(agent_id)`。
- `AgentExecutor.tools`。
- run 的 `output_schema` 参数，以及 AgentResult 的 `schema_result`。
- AgentConfig 的 `capabilities`（brainary_tool、mcp）和 `runtime`（workspace、sandbox、approval_policy），以及类型 Capabilities、McpGrant、RuntimeSpec、Sandbox、ApprovalPolicy。agent 使用与程序相同的沙箱、审批策略和工作目录，可以使用的工具见 [agent 的工具](05-api-reference/02-agent-config.md#agent-的工具)。
- Handle 的 `meta`。
- BrainaryTool 的 web_search、request_user_input、clock__sleep，以及 spawn_agent、create_agent、send_input、wait_agent、resume_agent、close_agent、get_agent_status。

### 替换

| 0.2.0 | 0.3.0 |
| --- | --- |
| `await agentExecutor.create_agent(spec)` | [Agent.create_agent(spec)](05-api-reference/01-agent.md#agentcreate_agentspec)：静态方法，同步返回，只定义 agent；再用 [start_session](05-api-reference/03-agent-executor.md#start_sessionagent-options) 开启会话 |
| `agentExecutor.spawn_agent(spec)`，SpawnSpec | [run_once(agent, message)](05-api-reference/03-agent-executor.md#run_onceagent-message-message_items-options)，或 `start_session(agent, { message })` |
| `agent.run(message, items, output_schema, timeout_ms)` | [session.run(message, message_items, timeout_ms)](05-api-reference/01-agent.md#runmessage-message_items-timeout_ms) |
| `agent.close()`、`agent.status()` | [session.close()](05-api-reference/01-agent.md#close)、[session.status()](05-api-reference/01-agent.md#status) |
| `agent_id: string` | `session_id: number`，包括 Agent 的 agent_id（改为 [AgentSession](05-api-reference/01-agent.md#agentsession) 的 session_id）、[AgentResult](05-api-reference/01-agent.md#agentresult)、[Handle](05-api-reference/03-agent-executor.md#handle)、[AgentNotIdleError](05-api-reference/01-agent.md#agentnotidleerror)、[AgentResultTimeoutError](05-api-reference/01-agent.md#agentresulttimeouterror) 和 AgentExecutor 按 ID 操作的方法 |
| close 返回关闭前的状态，并一起关闭其中 agent 创建的子 agent | [close](05-api-reference/03-agent-executor.md#closesession_id) 返回 [CloseResult](05-api-reference/03-agent-executor.md#closeresult)，只关闭指定的会话 |
| run 和 acquire_agent_result 不传 timeout_ms 时固定等待 30 秒 | 等待 config.toml 中的 [默认等待时间](02-configuration.md#等待时间)，默认 30000 毫秒 |
| CreateAgentSpec 的 agent_config 必填 | [CreateAgentSpec](05-api-reference/01-agent.md#createagentspec) 的 agent_config 可以省略；name 只能使用小写字母、数字和 `_`，不能为 "root" |
| AgentConfig 的 `model: { model_id, provider, reasoning_effort }`，必填，以及类型 ModelSpec | [AgentConfig](05-api-reference/02-agent-config.md#agentconfig-1) 的 `model?: string` 或 `profile?: string`（二选一），以及 `reasoning_effort?: string`，都可以省略。使用其他 provider 的模型时，在 config.toml 中声明 [LLM profile](02-configuration.md#llm-profile)，用 profile 选用 |
| AgentConfig 的 `system_prompt`，省略时 agent 不继承创建者的 | [AgentConfig](05-api-reference/02-agent-config.md#agentconfig-1) 的 `developer_instructions`，省略时与当前程序相同 |
| config.toml 中 `[agents]` 的 `default_subagent_model` | 没有设置 model 和 profile 的 agent 使用与程序相同的模型，见 [AgentConfig](05-api-reference/02-agent-config.md#agentconfig-1) |
| MessageItem 的 local_image、local_audio 项 | [MessageItem](05-api-reference/04-message-item.md#messageitem-1) 的 image、audio 项，以 data URL 传入 |
| set_timeout、clear_timeout、timed，以及类型 TimeoutId、TimedResult | 运行时直接提供的 setTimeout、clearTimeout 和 performance.now()，见 [定时器](07-runtime.md#定时器) 和 [计时](07-runtime.md#计时) |
| Working Memory 的根类型用 class 声明，字段加 `declare` | 用导出的 interface 或 type 别名声明，写成 class 会被拒绝，见 [声明](05-api-reference/10-working-memory/01-memory.md#声明) |
| wm-to-schema 的 `--class` 和 wm.json 的 `class`；生成的模块提供 `<Name>.to_schema()` | `--root` 和 `root`；生成的模块导出常量 `workingMemorySchema`，登记时写 `register_schema(Kind.WM, workingMemorySchema)`，见 [生成 schema](05-api-reference/10-working-memory/00-quickstart.md#3-生成-schema) |
| Working Memory 值类型字段上的 JSDoc 约束（如 `@minLength`、`@minimum`）被忽略 | 生成 schema 时报错，需要删除 |

创建和运行 agent，0.2.0：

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

计时，0.2.0 与 0.3.0：

```ts
// 0.2.0
const { value, ms } = await timed(() => work());

// 0.3.0
const start = performance.now();
const value = await work();
const ms = performance.now() - start;
```

### 新增

- [AgentSession](05-api-reference/01-agent.md#agentsession)：[run](05-api-reference/01-agent.md#runmessage-message_items-timeout_ms)、[acquire_result](05-api-reference/01-agent.md#acquire_resulttimeout_ms)、[append_message](05-api-reference/01-agent.md#append_messagemessage-message_items-immediately)、[interrupt](05-api-reference/01-agent.md#interrupt)、[status](05-api-reference/01-agent.md#status)、[close](05-api-reference/01-agent.md#close)。
- [AgentExecutor](05-api-reference/03-agent-executor.md) 的 [start_session](05-api-reference/03-agent-executor.md#start_sessionagent-options)、[run_once](05-api-reference/03-agent-executor.md#run_onceagent-message-message_items-options)、[attach_session](05-api-reference/03-agent-executor.md#attach_sessionsession_id)、[list_sessions](05-api-reference/03-agent-executor.md#list_sessionsoptions)、[wait_sessions](05-api-reference/03-agent-executor.md#wait_sessionstargets-options)、[append_message](05-api-reference/03-agent-executor.md#append_messagesession_id-message-message_items-immediately)、[interrupt](05-api-reference/03-agent-executor.md#interruptsession_id)。
- [AgentResult](05-api-reference/01-agent.md#agentresult) 的 turn_id 和 truncated。
- [AgentConfig](05-api-reference/02-agent-config.md#agentconfig-1) 的 `ephemeral`：为 true 时不保存会话记录，见 [会话记录](02-configuration.md#会话记录)。
- [MessageItem](05-api-reference/04-message-item.md#messageitem-1) 中 text 项可选的 text_elements，见 [TextElement](05-api-reference/04-message-item.md#textelement)。
- [get_usage](05-api-reference/08-global.md#get_usagetarget)：查询程序和会话的 token 用量与估算费用，价格在 config.toml 中设置，见 [token 价格](02-configuration.md#token-价格)。
- [MultiAgentError](05-api-reference/01-agent.md#multiagenterror)：Brainary 拒绝 agent 相关调用时抛出，按 code 判断原因；[PoaApiError](05-api-reference/08-global.md#poaapierror)：Brainary 拒绝 get_usage 时抛出。
- [PoA.memory](05-api-reference/12-poa.md#memory)：直接调用 Brainary 的 memory 接口，读取较早的快照、访问长期记忆。
- 会话卸载：会话名额已满时，Brainary 卸载空闲的会话，再次发送消息时自动载入，见 [agent 层级和数量](02-configuration.md#agent-层级和数量)。
