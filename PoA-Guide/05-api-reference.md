# PoA SDK API 参考

`@brainary/poa-sdk` 是 ESM 包，用 `npm install @brainary/poa-sdk` 安装；从 [PoA 模板](https://github.com/Brainary-Team/brainary-poa-template) 创建的项目已包含它。全部 API 都可以从根入口导入，部分 API 也可以从子入口导入：

| 入口 | 导出 |
| --- | --- |
| `@brainary/poa-sdk` | 全部 API |
| `@brainary/poa-sdk/io` | POA_INPUT、text、image、audio、yield_control、notify、ask 及其类型 |
| `@brainary/poa-sdk/global` | exit、Logger、get_usage、PoaApiError 及其类型 |
| `@brainary/poa-sdk/helper` | parse_json_reply、map_limit、shape_of |
| `@brainary/poa-sdk/executor` | AgentExecutor、FileExecutor、TerminalExecutor、McpExecutor、BrainaryTool、ShellCommandError 及其类型 |

Agent、AgentSession、AgentResult、AgentStatus、InterruptResult、CloseResult、MessageItem、TextElement、AgentConfig、AgentNotIdleError、AgentResultTimeoutError、MultiAgentError 及其类型只从根入口导出。定时器、计时和随机数等标准 Web API 由运行时直接提供，见 [运行环境](07-runtime.md)。

调用约定：

- 方法按位置传参。跳过中间的可选参数时传 `undefined`，例如 `session.run("检查 README", undefined, 120_000)`。
- Agent.create_agent 接收一个对象参数；start_session 和 run_once 的最后一个参数是选项对象。

## 文件索引

| 文件 | 内容 |
| --- | --- |
| [Agent 与 AgentSession](05-api-reference/01-agent.md) | Agent.create_agent 和 CreateAgentSpec；AgentSession 的 run、acquire_result、append_message、interrupt、close、status；AgentResult 和错误类型（含 MultiAgentError） |
| [AgentConfig](05-api-reference/02-agent-config.md) | agent 的工具和 AgentConfig |
| [AgentExecutor](05-api-reference/03-agent-executor.md) | start_session、attach_session、list_sessions、run_once、acquire_agent_result、wait_sessions、get_status、append_message、interrupt 和 close，以及 AgentStatus、StartSessionOptions、RunOnceOptions、Handle、AppendMessageResult、InterruptResult、CloseResult、ListSessionsOptions、SessionInfo、WaitSessionsOptions 和 WaitSessionsResult |
| [MessageItem](05-api-reference/04-message-item.md) | ImageDetail、TextElement，以及文本、图片、音频、skill 和 mention 消息项 |
| [Executor](05-api-reference/05-executors.md) | FileExecutor、TerminalExecutor、McpExecutor、ShellCommandError、McpToolResult 和 tools |
| [BrainaryTool](05-api-reference/06-brainary-tool.md) | 宿主工具枚举 |
| [IO](05-api-reference/07-io.md) | POA_INPUT、text、image、audio、yield_control、notify、ask |
| [global](05-api-reference/08-global.md) | exit、Logger、get_usage，以及 TokenUsage、UsageSnapshot 和 PoaApiError |
| [helper](05-api-reference/09-helper.md) | parse_json_reply、map_limit、shape_of |
| [PoA](05-api-reference/12-poa.md) | Working Memory 的入口：PoA、Kind、RegisteredPoA，登记声明，载入、读回、恢复和删除整份数据，以及直接调用 memory 接口的 memory 属性 |

### Working Memory

使用步骤见 [quickstart](05-api-reference/10-working-memory/00-quickstart.md)。入口页 [Working Memory](05-api-reference/10-working-memory.md) 汇总以下七篇的共同约定。

| 文件 | 内容 |
| --- | --- |
| [quickstart](05-api-reference/10-working-memory/00-quickstart.md) | 声明、生成、载入和一次 List 读写 |
| [声明、登记与句柄](05-api-reference/10-working-memory/01-memory.md) | 集合声明、register_schema 与 load_data、句柄与集合名，以及 Working Memory 的作用域、保存、默认序与结果规模 |
| [BGraph](05-api-reference/10-working-memory/02-bgraph.md) | 图的节点与边读写、一跳邻接和查询 |
| [BTree](05-api-reference/10-working-memory/03-btree.md) | 树的读写、约束模型和层级查询 |
| [BList 与 BMap](05-api-reference/10-working-memory/04-blist-bmap.md) | 有序项追加与键值读写 |
| [Working Memory 元素与返回类型](05-api-reference/10-working-memory/05-elements.md) | BNode、BEdge、BPage 和三个项类型 |
| [Working Memory 异常](05-api-reference/10-working-memory/06-errors.md) | WmError、WmUsageError、WmRequestError、WmTransportError 和错误码 |

### Episodic Memory

[Episodic Memory](05-api-reference/11-episodic-memory.md) 介绍 EM 与 Working Memory 的关系、`WM.notice`、`WM.associate`、`WM.reflect`、EM document、Episode Graph 和 Memory API 存储协议。

| 文件 | 内容 |
| --- | --- |
| [快速开始](05-api-reference/11-episodic-memory/00-quickstart.md) | 从 WM 快照开始完成 notice、associate 和 reflect |
| [WM.notice](05-api-reference/11-episodic-memory/01-notice.md) | 情景生产、Diff、semantic Delta、图片、评分和 `em.data` |
| [WM.associate](05-api-reference/11-episodic-memory/02-associate.md) | 关系建立、候选召回、关系扩展和 evidence |
| [WM.reflect](05-api-reference/11-episodic-memory/03-reflect.md) | 反馈输入、评分更新和幂等行为 |
| [EM document](05-api-reference/11-episodic-memory/04-document.md) | Delta、Episode node、Relation edge 和完整 JSON 结构 |
| [Memory API 存储协议](05-api-reference/11-episodic-memory/05-memory-api.md) | Rust 宿主提供的 EM Schema、document 和 snapshot 操作 |
| [错误处理](05-api-reference/11-episodic-memory/06-errors.md) | SDK 和 Memory API 错误码、details 与处理方式 |
| [完整示例](05-api-reference/11-episodic-memory/07-examples.md) | 两个以上 Episode、关系边、反馈和最终 document |

## 类型索引

| 类型或对象 | 对应文档 |
| --- | --- |
| Agent、CreateAgentSpec | [Agent](05-api-reference/01-agent.md#agent) |
| AgentSession | [AgentSession](05-api-reference/01-agent.md#agentsession) |
| AgentResult | [AgentResult](05-api-reference/01-agent.md#agentresult) |
| AgentNotIdleError、AgentResultTimeoutError、MultiAgentError、MultiAgentErrorCode、MultiAgentErrorDetailsMap、InvalidArgumentDetails | [Agent 错误类型](05-api-reference/01-agent.md#错误) |
| AgentConfig | [AgentConfig](05-api-reference/02-agent-config.md#agentconfig) |
| AgentExecutor、StartSessionOptions、RunOnceOptions、InterruptResult、CloseResult | [AgentExecutor](05-api-reference/03-agent-executor.md) |
| AgentStatus | [AgentStatus](05-api-reference/03-agent-executor.md#agentstatus) |
| Handle、AppendMessageResult | [Handle](05-api-reference/03-agent-executor.md#handle)、[AppendMessageResult](05-api-reference/03-agent-executor.md#appendmessageresult) |
| ListSessionsOptions、SessionInfo | [ListSessionsOptions](05-api-reference/03-agent-executor.md#listsessionsoptions)、[SessionInfo](05-api-reference/03-agent-executor.md#sessioninfo) |
| WaitMode、WaitSessionsOptions、WaitSessionsResult | [WaitSessionsOptions](05-api-reference/03-agent-executor.md#waitsessionsoptions)、[WaitSessionsResult](05-api-reference/03-agent-executor.md#waitsessionsresult) |
| ImageDetail、TextElement、MessageItem | [MessageItem](05-api-reference/04-message-item.md) |
| Executor | [Executor](05-api-reference/05-executors.md#executor) |
| FileExecutor、ViewImageResult、ViewImageDetail | [FileExecutor](05-api-reference/05-executors.md#fileexecutor) |
| TerminalExecutor、ExecCommandOptions、ExecOutput、EnvironmentReady、ShellCommandError | [TerminalExecutor](05-api-reference/05-executors.md#terminalexecutor) |
| McpExecutor、McpResourcePage、McpResourceTemplatePage、McpResourceRead | [McpExecutor](05-api-reference/05-executors.md#mcpexecutor) |
| McpToolResult、McpContentBlock | [McpToolResult](05-api-reference/05-executors.md#mcptoolresult) |
| BrainaryTool | [BrainaryTool](05-api-reference/06-brainary-tool.md) |
| POA_INPUT、JsonValue | [POA_INPUT](05-api-reference/07-io.md#poa_input) |
| ImageInput、ImageContent、AudioInput、AudioContent | [IO](05-api-reference/07-io.md) |
| AskQuestionOption、AskQuestion、AskRequest | [AskRequest 类型](05-api-reference/07-io.md#askrequest-类型) |
| AskAnswer、AskResult | [AskResult 类型](05-api-reference/07-io.md#askresult-类型) |
| Logger、LogLevel、LogWriteResult | [Logger](05-api-reference/08-global.md#logger) |
| UsageTarget | [get_usage](05-api-reference/08-global.md#get_usagetarget) |
| TokenUsage | [TokenUsage](05-api-reference/08-global.md#tokenusage) |
| UsageSnapshot、UsageTotal、ExitedUsageSnapshot、SessionUsageBreakdown | [UsageSnapshot](05-api-reference/08-global.md#usagesnapshot) |
| PoaApiError、PoaApiErrorCode | [PoaApiError](05-api-reference/08-global.md#poaapierror) |
| JsonReply | [helper](05-api-reference/09-helper.md) |
| PoA、Kind、KindValue、RegisteredPoA | [PoA](05-api-reference/12-poa.md) |
| MemoryApi、MemoryAddress | [PoA.memory](05-api-reference/12-poa.md#memory) |
| WM、SenseInput、SenseOutput | [WM.notice](05-api-reference/11-episodic-memory/01-notice.md) |
| AssociateInput、AssociateOutput、AssociateEpisode、AssociateEvidence | [WM.associate](05-api-reference/11-episodic-memory/02-associate.md) |
| ReflectInput、ReflectItem、ReflectOutput、ReflectAdjustment | [WM.reflect](05-api-reference/11-episodic-memory/03-reflect.md) |
| BGraph | [BGraph](05-api-reference/10-working-memory/02-bgraph.md) |
| BTree | [BTree](05-api-reference/10-working-memory/03-btree.md) |
| BList、BMap | [BList 与 BMap](05-api-reference/10-working-memory/04-blist-bmap.md) |
| BNode、BEdge、BPage、BListItem、BMapItem、BNeighborItem | [Working Memory 元素与返回类型](05-api-reference/10-working-memory/05-elements.md) |
| WmError、WmUsageError、WmRequestError、WmTransportError、错误码 | [Working Memory 异常](05-api-reference/10-working-memory/06-errors.md) |
