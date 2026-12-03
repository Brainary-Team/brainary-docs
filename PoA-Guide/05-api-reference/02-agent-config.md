# AgentConfig

本页是 [Agent.create_agent](01-agent.md#agentcreate_agentspec) 的 agent_config 参数用到的类型。agent_config 在 [start_session](03-agent-executor.md#start_sessionagent-options) 或 [run_once](03-agent-executor.md#run_onceagent-message-message_items-options) 开启会话时才由 Brainary 检查；Brainary 拒绝时抛出 [MultiAgentError](01-agent.md#multiagenterror)，会话不会开启。

agent_config 只设置模型、推理强度、开发者指令和会话记录。agent 的沙箱、审批策略和工作目录与当前程序相同，见 [配置文件](../02-configuration.md)；agent 可以使用的工具见 [agent 的工具](#agent-的工具)。

### agent 的工具

agent 不能单独分配工具。start_session 和 run_once 开启的会话中，agent 按程序的配置拿到同一组工具：

| 工具 | 作用 |
| --- | --- |
| exec、wait | 在代码模式中运行 JavaScript，组合调用其他工具 |
| exec_command、write_stdin | 运行命令，与运行中的命令交互 |
| apply_patch | 新增、删除和修改文件 |
| view_image | 查看本地图片 |
| update_plan | 记录任务计划 |
| request_user_input | 向用户提问 |
| get_goal、create_goal、update_goal | 读取、设置和更新任务目标 |
| web_search | 搜索网页 |
| config.toml 中 `[mcp_servers]` 声明的 MCP server 的工具，以及 list_mcp_resources、list_mcp_resource_templates、read_mcp_resource | 调用 MCP 工具，列出和读取 MCP 资源；没有声明 MCP server 时没有这些工具 |

- 开启 [code_mode_only](../02-configuration.md#configtoml) 时，表中的工具除 exec、wait 和 web_search 外，都在 exec 中调用。
- agent 在 exec 中可以再创建和管理 agent，能否创建由 [max_depth](../02-configuration.md#agent-层级和数量) 决定：为默认的 1 时，agent 不能再创建 agent。
- 随包携带的 MCP server（manifest.toml 的 `[[capabilities.mcp]]`）只供程序自己用 [McpExecutor](05-executors.md#mcpexecutor) 调用，agent 拿不到。
- 执行命令和修改文件受程序的 [沙箱](../02-configuration.md#沙箱) 限制。

### AgentConfig

**作用**：agent 的配置。所有字段都可以省略，省略的部分与当前程序相同。

**类型定义**：

~~~ts
type AgentConfig = {
  reasoning_effort?: string;
  developer_instructions?: string;
  ephemeral?: boolean;
} & (
  | { model?: string; profile?: never }
  | { model?: never; profile?: string }
);
~~~

| 字段 | 说明 |
| --- | --- |
| model | 模型 ID，须是 config.toml 中 `model_provider` 指定的 provider 提供的模型，否则抛出 MultiAgentError（UNKNOWN_MODEL），见 [配置 provider](../02-configuration.md#配置-provider) |
| profile | config.toml 中 `[llm_profiles.<name>]` 的 name，agent 使用这个 profile 的 provider 和模型，见 [LLM profile](../02-configuration.md#llm-profile)；没有这个 profile 时抛出 MultiAgentError（UNKNOWN_PROFILE） |
| reasoning_effort | 推理强度，如 "low"、"medium"、"high"，须为 agent 的模型支持的取值，否则抛出 MultiAgentError（UNSUPPORTED_REASONING_EFFORT） |
| developer_instructions | agent 的开发者指令，代替当前程序的开发者指令；省略时与当前程序相同 |
| ephemeral | 为 true 时不保存用这个 Agent 开启的会话的记录，这些会话不能卸载，名额不足时直接关闭；默认为 false，即使程序本身不保存会话记录，这些会话也会保存，见 [会话记录](../02-configuration.md#会话记录)。start_session 和 run_once 的 ephemeral 选项可以覆盖这里的设置 |

model 和 profile 最多设置一个，同时设置时 [Agent.create_agent](01-agent.md#agentcreate_agentspec) 抛出 TypeError。两者决定 agent 的模型和省略 reasoning_effort 时的推理强度：

| 设置 | 模型 | 省略 reasoning_effort 时的推理强度 |
| --- | --- | --- |
| 都不设置 | 与当前程序相同 | 与当前程序相同 |
| model | model 指定的模型，provider 与当前程序相同 | config.toml 中的 `model_reasoning_effort`，须为该模型支持的取值；未设置时为该模型的默认值 |
| profile | profile 的 model，provider 为 profile 的 model_provider | profile 的 `model_reasoning_effort`；未设置时为 `"none"`，即不额外推理 |

**示例**：

~~~js
const config = {
  model: "gpt-5.6-luna",
  reasoning_effort: "high",
  developer_instructions: "只输出可执行的审查结论",
};
const byProfile = { profile: "fast" };
~~~
