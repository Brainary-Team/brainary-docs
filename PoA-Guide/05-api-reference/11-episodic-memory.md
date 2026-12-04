# Episodic Memory

Episodic Memory（EM）记录 PoA 在任务中观察到的状态变化、生成的情景、情景之间的关系，以及情景当前的评分。EM 由 `@brainary/poa-sdk` 管理，PoA 使用三个公开入口完成情景生产、关联召回和反馈更新。

当前版本的情景来源只有 Working Memory（WM）快照。DMN 和独立的场景环境信息不参与情景生产。SDK 读取相邻 WM 快照，用纯代码逻辑生成 Delta 和 Episode，再把它们写入当前 Thread 的一份 EM document。

```text
WM snapshot pair
    └── Delta
          └── Episode node
                └── Graph edges
```

## 公开接口

| 接口 | 用途 |
| --- | --- |
| `WM.notice` | 从 WM 快照生产 Delta 和 Episode，计算重要性并写入 EM |
| `WM.associate` | 建立 Episode 之间的关系，筛选候选并返回关系证据 |
| `WM.reflect` | 根据反馈更新 Episode 当前评分，并处理重复反馈 |

七个内部阶段 `sense`、`link`、`activate`、`remind`、`contextualize`、`act` 和 `consolidate` 由 SDK 内部编排，不作为 PoA 公共运行时接口暴露。

## 文档索引

| 文件 | 内容 |
| --- | --- |
| [快速开始](11-episodic-memory/00-quickstart.md) | 从 WM 快照开始完成 notice、associate 和 reflect |
| [WM.notice](11-episodic-memory/01-notice.md) | 情景生产、Diff、semantic Delta、图片、评分和 `em.data` |
| [WM.associate](11-episodic-memory/02-associate.md) | 关系建立、候选召回、关系扩展和 evidence |
| [WM.reflect](11-episodic-memory/03-reflect.md) | 反馈输入、评分更新和幂等行为 |
| [EM document](11-episodic-memory/04-document.md) | Delta、Episode node、Relation edge 和完整 JSON 结构 |
| [Memory API 存储协议](11-episodic-memory/05-memory-api.md) | Rust 宿主提供的 EM Schema、document 和 snapshot 操作 |
| [错误处理](11-episodic-memory/06-errors.md) | SDK 和 Memory API 错误码、details 与处理方式 |
| [完整示例](11-episodic-memory/07-examples.md) | 两个以上 Episode、关系边、反馈和最终 document |

## 与 Working Memory 的关系

Working Memory 保存当前 Run 的业务状态。WM 的写入会产生带有 `snapshot_seq` 的快照，EM 通过当前 Thread 读取这些快照。WM 的集合声明、登记、载入和写入方式见 [Working Memory 快速开始](10-working-memory/00-quickstart.md) 与 [声明、登记与句柄](10-working-memory/01-memory.md)。

EM 复用 WM SDK 的 `BNode` 和 `BEdge` wire format。它不创建 Path 表、独立 Feedback 表或评分历史表。`path_id` 只在 `WM.associate` 返回的 evidence 中表示本次关系扩展轨迹。

## 作用域

| 内容 | 作用域 |
| --- | --- |
| WM document | 当前 Run |
| EM document | 当前 Thread |
| EM Schema | 当前 Thread |
| `WM.notice` 的 `goal` | 当前一次调用 |
| `path_id` | 当前一次 `WM.associate` 返回结果 |

同一 Thread 的多个 Run 共享一份 EM document。不同 Thread 不能读取或修改彼此的 EM。
