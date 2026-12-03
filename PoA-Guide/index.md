# PoA 开发文档

PoA（Program of Agent）用一段 TypeScript 程序编排多个 AI agent：程序负责拆分任务、并发派发和汇总结果，agent 负责读懂内容、做出判断。

程序在 [PoA 模板](https://github.com/Brainary-Team/brainary-poa-template) 创建的项目中基于 `@brainary/poa-sdk` 编写，用模板的 `pnpm package` 打包成 `.poa` 包后由 Brainary 运行。下面的程序为当前目录的每个子目录开启一个 agent 会话，最多 3 个同时运行，最后把结果汇成一张表：

```ts
import { Agent, AgentExecutor, TerminalExecutor, map_limit, parse_json_reply, text } from "@brainary/poa-sdk";

const terminal = new TerminalExecutor();
const agents = new AgentExecutor();
const reader = Agent.create_agent({ name: "reader" });

const folders = await terminal.shell_lines("ls -d */");
const rows = await map_limit(folders, 3, async (folder) => {
  const reply = await agents.run_once(reader, `阅读目录 ${folder}，只回复一行 JSON：{"purpose": "这个目录的用途"}`, {
    timeout_ms: 300_000,
  });
  return { folder, summary: parse_json_reply(reply.result).value };
});

text(rows);
```

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [快速开始](01-quickstart.md) | 从模板创建项目，编写、打包并运行第一个程序 |
| [配置文件](02-configuration.md) | `config.toml`：provider、LLM profile、token 价格、多 agent 开关和等待时间、默认沙箱、agent 层级和数量、会话记录；`manifest.toml`：包信息和随包携带的 MCP server |
| [输入与输出](03-input-output.md) | 接收业务输入、输出结果、向用户提问，以及 CLI、TUI 和 Python SDK 三种运行方式 |
| [示例](04-examples.md) | 完整程序：代码审查（业务输入 + 多轮会话）、随包携带 MCP 工具 |
| [API 参考](05-api-reference.md) | 全部对象、方法和类型 |
| [使用模板开发 PoA](06-template-workflow.md) | 克隆独立模板，检查、打包和运行 PoA，以及模板目录和内部流程 |
| [运行环境](07-runtime.md) | 运行时直接提供的定时器、计时、随机数、编码、URL 和流等 Web API，console 输出和未捕获错误的处理 |
| [更新日志](08-changelog.md) | 各版本的变化，以及从 0.2.0 升级到 0.3.0 的方法 |
