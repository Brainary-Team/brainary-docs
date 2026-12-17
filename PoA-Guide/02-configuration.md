# 配置文件

PoA 用到两个配置文件：

| 文件 | 作用 |
| --- | --- |
| `~/.brainary/config.toml` | Brainary 的运行配置：模型、LLM profile、token 价格、沙箱、多 agent 开关、agent 层级和数量，对本机运行的所有 PoA 生效 |
| `manifest.toml` | 包的配置：名称、入口、随包携带的 MCP server，随包分发 |

## config.toml

`config.toml` 位于 `~/.brainary/`；设置了 `BRAINARY_HOME` 环境变量时，位于该变量指定的目录。下面是一份完整示例，各部分的说明见后文：

```toml
model = "gpt-5.6-luna"
model_provider = "vendor"
sandbox_mode = "workspace-write"
suppress_unstable_features_warning = true

[model_providers.vendor]
name = "主模型服务"
base_url = "https://api.example.com/v1"
env_key = "VENDOR_API_KEY"
wire_api = "responses"

[model_providers.deepseek]
name = "DeepSeek"
base_url = "https://api.deepseek.com/anthropic/v1"
env_key = "DEEPSEEK_API_KEY"
wire_api = "anthropic"

[llm_profiles.deepseek_pro]
model_provider = "deepseek"
model = "deepseek-v4-pro"

[features]
code_mode_only = true
multi_agent_v3 = true

[agents]
max_depth = 2
max_concurrent_threads_per_session = 8
```

| 配置 | 说明 |
| --- | --- |
| `model` | 默认模型 ID |
| `model_provider` | 使用的 provider 的 id，即 `[model_providers.<id>]` 中的 `<id>` |
| `[llm_profiles.<name>]` | agent 可以选用的 provider 和模型，见 [LLM profile](#llm-profile) |
| `input_cost_per_1m_tokens` 等 | token 价格，用于估算费用，见 [token 价格](#token-价格)；不设置时不估算 |
| `sandbox_mode` | 默认沙箱，见 [沙箱](#沙箱) |
| `suppress_unstable_features_warning` | 不显示实验功能提示；`code_mode_only` 和 `multi_agent_v3` 是实验功能 |
| `[features]` 中的 `code_mode_only` | 开启代码模式，并让模型只通过代码模式调用工具，同时开启 `code_mode`。PoA 程序在代码模式中运行；`code_mode_only` 和 `code_mode` 都未开启、模型也不默认使用代码模式时，运行失败，报 `unsupported custom tool call: exec` |
| `[features]` 中的 `multi_agent_v3` | 开启多 agent，见 [开启多 agent](#开启多-agent) |

### 配置 provider

每个 `[model_providers.<id>]` 分组声明一个模型服务：

| 字段 | 说明 |
| --- | --- |
| `name` | 显示名称 |
| `base_url` | API 根地址，不含末尾的 `/responses` 或 `/messages` |
| `env_key` | 保存 API Key 的环境变量名 |
| `wire_api` | 接口类型：Responses 接口填 `"responses"`，Anthropic Messages 接口填 `"anthropic"` |

可以声明多个模型服务，用 `model_provider` 选择使用哪一个，并分别设置各自的 API Key：

```bash
export VENDOR_API_KEY="替换为主模型服务的 API Key"
export DEEPSEEK_API_KEY="替换为 DeepSeek 的 API Key"
```

也可以把 API Key 写入 `config.toml` 同目录下的 `.env` 文件，Brainary 启动时自动读取，不必每次在终端设置：

```dotenv
VENDOR_API_KEY=替换为主模型服务的 API Key
DEEPSEEK_API_KEY=替换为 DeepSeek 的 API Key
```

程序使用 `model_provider` 指定的 provider 和 `model` 指定的模型。agent 默认与程序相同；在 [AgentConfig](05-api-reference/02-agent-config.md) 中可以用 `model` 指定该 provider 提供的其他模型，或用 `profile` 选用 [LLM profile](#llm-profile) 中的 provider 和模型：

```ts
import { Agent, AgentExecutor, text } from "@brainary/poa-sdk";

const agents = new AgentExecutor();
const writer = Agent.create_agent({ name: "writer", agent_config: { model: "gpt-5.6-terra" } });
const editor = Agent.create_agent({ name: "editor", agent_config: { profile: "deepseek_pro" } });

const draft = await agents.run_once(writer, "写一段 100 字以内的介绍：PoA 用程序编排多个 AI agent。", { timeout_ms: 300_000 });
const final = await agents.run_once(editor, `把下面这段介绍改得更简洁：\n${draft.result}`, { timeout_ms: 300_000 });
text(final.result);
```

### LLM profile

LLM profile 给一组 provider 和模型起一个名字。agent 在 [AgentConfig](05-api-reference/02-agent-config.md#agentconfig) 中用 `profile` 选用它，就能使用与程序不同的 provider，例如程序用 `vendor`，某个 agent 用 DeepSeek。配置分三步：

1. 在 `config.toml` 中声明 profile 要用的 provider，并按 [配置 provider](#配置-provider) 设置它的 API Key。provider 不必是 `model_provider` 选中的那个：

   ```toml
   [model_providers.deepseek]
   name = "DeepSeek"
   base_url = "https://api.deepseek.com/anthropic/v1"
   env_key = "DEEPSEEK_API_KEY"
   wire_api = "anthropic"
   ```

2. 在 `config.toml` 中用 `[llm_profiles.<name>]` 声明 profile，`<name>` 是 profile 的名称：

   ```toml
   [llm_profiles.deepseek_pro]
   model_provider = "deepseek"
   model = "deepseek-v4-pro"
   ```

   | 字段 | 说明 |
   | --- | --- |
   | `model_provider` | 必填，第 1 步声明的 provider 的 id，即 `[model_providers.<id>]` 中的 `<id>` |
   | `model` | 必填，该 provider 提供的模型 ID |
   | `model_reasoning_effort` | 可选，agent 没有设置 reasoning_effort 时使用的推理强度，如 `"high"`；未设置时为 `"none"`，即不额外推理 |

3. 在程序中用 profile 的名称定义 agent：

   ```ts
   import { Agent, AgentExecutor, text } from "@brainary/poa-sdk";

   const reviewer = Agent.create_agent({ name: "reviewer", agent_config: { profile: "deepseek_pro" } });
   const result = await new AgentExecutor().run_once(reviewer, "用一句话介绍你自己。", { timeout_ms: 300_000 });
   text(result.result);
   ```

配置有误时：

- `model_provider` 不是 `[model_providers]` 中声明的 provider：Brainary 启动时报错退出，例如 ``Error: llm_profiles.deepseek_pro: unknown model_provider `deepseek` ``。
- 程序用了 `config.toml` 中没有的 profile：[start_session](05-api-reference/03-agent-executor.md#start_sessionagent-options) 和 [run_once](05-api-reference/03-agent-executor.md#run_onceagent-message-message_items-options) 抛出 [MultiAgentError](05-api-reference/01-agent.md#multiagenterror)，code 为 `UNKNOWN_PROFILE`，details.profile 为该名称。

### token 价格

设置 token 价格后，[get_usage](05-api-reference/08-global.md#get_usagetarget) 返回 token 用量的同时按价格估算费用。价格可以写在 `config.toml` 顶层（须在第一个 `[...]` 表之前），也可以写在 `[llm_profiles.<name>]` 中：

```toml
input_cost_per_1m_tokens = 1.25
cached_input_cost_per_1m_tokens = 0.125
output_cost_per_1m_tokens = 10.0

[llm_profiles.deepseek_pro]
model_provider = "deepseek"
model = "deepseek-v4-pro"
input_cost_per_1m_tokens = 0.5
output_cost_per_1m_tokens = 2.0
```

| 配置 | 说明 |
| --- | --- |
| `input_cost_per_1m_tokens` | 每百万输入 token 的价格，单位美元 |
| `cached_input_cost_per_1m_tokens` | 每百万命中缓存的输入 token 的价格；未设置时同 `input_cost_per_1m_tokens` |
| `cache_write_input_cost_per_1m_tokens` | 每百万写入缓存的输入 token 的价格；未设置时同 `input_cost_per_1m_tokens` |
| `output_cost_per_1m_tokens` | 每百万输出 token 的价格，单位美元 |

- 顶层的价格用于不使用 LLM profile 的程序和 agent；profile 中的价格用于使用该 profile 的 agent，profile 中未设置的项使用顶层的值。
- `input_cost_per_1m_tokens` 和 `output_cost_per_1m_tokens` 都有值时才估算费用，否则 get_usage 中对应的 cost_usd 为 null。
- 价格须为非负数。

### 开启多 agent

[AgentExecutor](05-api-reference/03-agent-executor.md) 和 [AgentSession](05-api-reference/01-agent.md#agentsession) 需要在 `config.toml` 中开启多 agent：

```toml
[features]
multi_agent_v3 = true
```

未开启时，程序可以正常运行，[Agent.create_agent](05-api-reference/01-agent.md#agentcreate_agentspec) 和 [attach_session](05-api-reference/03-agent-executor.md#attach_sessionsession_id) 也照常返回，但调用 AgentExecutor 或 AgentSession 的其他方法会抛出 ReferenceError，例如 `PoA runtime function "agents.start_thread" is not available in this cell`。

### 等待时间

[acquire_agent_result](05-api-reference/03-agent-executor.md#acquire_agent_resultsession_id-timeout_ms)、[wait_sessions](05-api-reference/03-agent-executor.md#wait_sessionstargets-options)、[run_once](05-api-reference/03-agent-executor.md#run_onceagent-message-message_items-options)、[AgentSession.run](05-api-reference/01-agent.md#runmessage-message_items-timeout_ms) 和 [acquire_result](05-api-reference/01-agent.md#acquire_resulttimeout_ms) 等待 agent 的时间，可以在 `[features.multi_agent_v3]` 中调整。这种写法用 `enabled = true` 开启多 agent，代替 `[features]` 中的 `multi_agent_v3 = true`：

```toml
[features.multi_agent_v3]
enabled = true
default_wait_timeout_ms = 60000
min_wait_timeout_ms = 10000
max_wait_timeout_ms = 3600000
```

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `default_wait_timeout_ms` | `30000` | 调用时不传 timeout_ms 时的等待时间，单位毫秒 |
| `min_wait_timeout_ms` | `10000` | timeout_ms 的下限，传入更小的值时按下限等待 |
| `max_wait_timeout_ms` | `3600000` | timeout_ms 的上限，传入更大的值时按上限等待 |

`default_wait_timeout_ms` 须在下限和上限之间。

### 沙箱

`sandbox_mode` 决定程序和 agent 执行命令、修改文件的权限：

| 取值 | 说明 |
| --- | --- |
| `read-only` | 默认值。只能读取文件 |
| `workspace-write` | 可以修改工作目录内的文件；agent 需要写文件时使用 |
| `danger-full-access` | 不做限制 |

`workspace-write` 默认不能访问网络。agent 需要联网时，例如安装依赖，加上：

```toml
[sandbox_workspace_write]
network_access = true
```

会话中的 agent 使用与程序相同的沙箱、审批策略和工作目录。

### agent 层级和数量

```toml
[agents]
max_depth = 2
max_concurrent_threads_per_session = 8
```

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `max_depth` | `1` | agent 的最大层级。程序开启的会话中的 agent 是第 1 层：为 `1` 时它们不能再创建子 agent，为 `2` 时可以再创建一层 |
| `max_concurrent_threads_per_session` | `6` | 同时载入的会话数量上限，`start_session` 和 `run_once` 开启的会话以及其中 agent 创建的子 agent 都计入，已卸载的会话不计入。会话用 [close](05-api-reference/03-agent-executor.md#closesession_id) 关闭后释放名额；`run_once` 取得结果后自动关闭它开启的会话 |

名额已满时，开启新会话或向已卸载的会话发送消息之前，Brainary 先卸载一个会话来腾出名额：

- 只卸载开启它的程序已经运行结束、当前空闲（没有在运行一轮）的会话；创建它的会话已关闭的优先，其次是最久没有收到消息的。
- 卸载的会话保留对话、ID 和最近一轮的结果。[list_sessions](05-api-reference/03-agent-executor.md#list_sessionsoptions)、get_status、acquire_agent_result、wait_sessions、interrupt 和 close 照常可用，不会载入它；用 run 或 append_message 向它发送消息时自动重新载入，同样占用一个名额。
- 不保存记录（`ephemeral` 为 true）的会话不能卸载，满足同样条件时直接关闭，见 [会话记录](#会话记录)。

超过上限时，`start_session` 和 `run_once` 抛出 [MultiAgentError](05-api-reference/01-agent.md#multiagenterror)：层级超过 `max_depth` 时 code 为 `AGENT_DEPTH_LIMIT`；名额已满且没有可以卸载的会话时为 `AGENT_LIMIT_REACHED`，这时向已卸载的会话发送消息也会抛出这个错误。程序开启的会话较多时，取得结果后及时关闭会话，或调高 `max_concurrent_threads_per_session`。

### 记忆上限

[Working Memory](05-api-reference/10-working-memory/01-memory.md#作用域与保存) 与长期记忆的上限在 `[poa.memory]` 中调整，不写时使用默认值：

```toml
[poa.memory]
max_data_bytes = 10485760
max_snapshots_per_document = 200
```

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `max_schema_bytes` | `5242880`（5 MiB） | 一份声明的最大字节数，超过时登记返回 `SCHEMA_TOO_LARGE` |
| `max_data_bytes` | `5242880`（5 MiB） | 一次写入的整份数据的最大字节数，超过时返回 `DATA_TOO_LARGE` |
| `max_snapshots_per_document` | `100` | 每份文档保留的快照数，最大 10000 |
| `max_snapshot_bytes_per_document` | `67108864`（64 MiB） | 每份文档的快照合计字节数。超过时先淘汰最旧的快照，最新的一个总是保留 |
| `max_runs_per_thread` | `100` | 每个线程保留 Working Memory 的运行数。新的运行登记 Working Memory 时删除更早的 |

字节数按 JSON 文本的 UTF-8 字节计。每一项至少为 1，写 0 时配置文件无法加载。

### 日志上限

[Logger](05-api-reference/08-global.md#logger) 的上限在 `[poa.logs]` 中调整，不写时使用默认值：

```toml
[poa.logs]
max_data_bytes = 131072
max_records_per_cell = 4096
```

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `max_message_bytes` | `8192`（8 KiB） | 一条日志 message 的最大字节数，超过时截断 |
| `max_data_bytes` | `65536`（64 KiB） | 一条日志 data 的最大字节数，超过时 data 记为 null，并在 data_truncated_bytes 中返回它的字节数 |
| `max_records_per_cell` | `1024` | 一次运行最多保存的日志条数 |
| `max_bytes_per_cell` | `1048576`（1 MiB） | 一次运行保存的日志合计字节数。超过条数或字节数上限后，这次运行之后的日志都被丢弃，返回 `budget_exhausted: true` |
| `delivery_timeout_ms` | `5000` | 一条日志的发送超时，单位毫秒，超时的这一条被丢弃 |
| `max_in_flight` | `128` | 同时等待发送的日志条数，超出的日志被丢弃 |

字节数按 UTF-8 字节计。每一项至少为 1，写 0 时配置文件无法加载。

### 命令行参数

运行 `brainary poa` 时，命令行参数优先于 `config.toml`：

```bash
brainary poa dist/my-poa.poa -s workspace-write -c agents.max_depth=2
```

| 参数 | 说明 |
| --- | --- |
| `-m <模型>` | 覆盖 `model` |
| `-s <模式>` | 覆盖 `sandbox_mode` |
| `-c <键>=<值>` | 覆盖任一配置项，值按 TOML 解析，例如 `-c agents.max_depth=2`、`-c features.multi_agent_v3=true` |
| `-C <目录>` | agent 的工作目录，默认为执行命令的目录 |
| `--skip-git-repo-check` | 允许在 Git 仓库外运行 |
| `--json` | 以 JSONL 输出运行事件 |
| `--ephemeral` | 不保存程序本身的会话记录，Working Memory 也只在内存中 |

完整参数用 `brainary poa --help` 查看。

### 会话记录

程序本身，以及它用 `start_session`、`run_once` 开启的每个会话（包括其中 agent 创建的各层子 agent），各自的完整对话默认保存在 `~/.brainary/sessions/`：

- 程序本身：`brainary poa` 加 `--ephemeral`，或用 Python SDK 时在 `thread_start` 中传 `ephemeral=True`，不保存程序本身的会话记录，Working Memory 也只在内存中。
- 程序开启的会话：在 [AgentConfig](05-api-reference/02-agent-config.md#agentconfig) 中设 `ephemeral: true`，或在 [start_session](05-api-reference/03-agent-executor.md#startsessionoptions)、[run_once](05-api-reference/03-agent-executor.md#runonceoptions) 的选项中传 `ephemeral: true`（覆盖 AgentConfig 的设置），不保存这个会话的记录，其中的 agent 运行 PoA 程序时 Working Memory 也只在内存中。都不设置时照常保存，Working Memory 也照常保存，即使程序本身不保存。

程序所在的 Brainary 会话恢复（resume）后，保存了记录、之前没有关闭的会话随之恢复，处于卸载状态，并分配新的 session_id；用 [list_sessions](05-api-reference/03-agent-executor.md#list_sessionsoptions) 查找，用 [attach_session](05-api-reference/03-agent-executor.md#attach_sessionsession_id) 接管。

## manifest.toml

`manifest.toml` 放在项目根目录，`pnpm package` 按它打包：

```toml
[poa]
namespace = "demo"
name = "repo_scan"
version = "0.1.0"
description = "扫描仓库并汇总每个目录的用途"
runtime = "codex-v8"
poa_api_version = 1
entry = "main.js"

[[capabilities.mcp]]
name = "echo"
type = "stdio"
shell = "node mcp/echo.mjs"
description = "回显消息"
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `namespace`、`name` | 是 | 包的命名空间和名称 |
| `version` | 是 | 包的版本 |
| `description` | 否 | 包的说明；PoA 作为工具提供给模型时，它就是工具说明 |
| `runtime` | 是 | 固定为 `"codex-v8"` |
| `poa_api_version` | 是 | 固定为 `1` |
| `entry` | 是 | 包内的入口文件，固定为 `"main.js"`，由 `pnpm package` 从 `src/main.ts` 构建 |
| `[[capabilities.mcp]]` | 否 | 随包携带的 MCP server，可以写多个 |

程序接收业务输入时，在项目根目录放一个 `input_schema.ts`，打包时会自动编译并写入包中，不用在 manifest 中声明，见 [输入与输出](03-input-output.md#接收输入)。

### 随包携带 MCP server

把 MCP server 放进项目的 `mcp/` 目录，并在 manifest 中用 `[[capabilities.mcp]]` 声明，它就会随包分发，运行时自动启动：

| 字段 | 说明 |
| --- | --- |
| `name` | server 名，只能使用字母、数字、`_` 和 `-`；调用工具时用这个名字 |
| `type` | 固定为 `"stdio"` |
| `shell` | 启动命令，在包的根目录执行 |
| `description` | 可选，server 的说明 |

程序用 [McpExecutor](05-api-reference/05-executors.md#mcpexecutor) 调用这些 server 的工具；会话中的 agent 用不到它们，agent 需要的 MCP server 在 config.toml 的 `[mcp_servers]` 中声明，见 [agent 的工具](05-api-reference/02-agent-config.md#agent-的工具)。完整的 server 实现和调用方式见 [示例](04-examples.md#随包携带-mcp-工具)，返回结构见 [McpToolResult](05-api-reference/05-executors.md#mcptoolresult)。
