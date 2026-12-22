# Episodic Memory

Episodic Memory（EM）记录 PoA 在任务中观察到的状态变化、生成的情景、情景之间的关系，以及情景当前的评分。EM 由 `@brainary/poa-sdk` 管理，PoA 使用三个公开入口完成情景生产、关联召回和反馈更新。

本文对应 [brainary-poa-sdk PR #75](https://github.com/Brainary-Team/brainary-poa-sdk/pull/75)（含 `8c36c4c` 的快照/图片模型更新）。`notice()` 以 Working Memory（WM）的快照区间（支持 `until_seq`）和顶层 `episodic_images` 列表为基础生成情景；关联建边归位至 `associate()`；反思调分由 `reflect()` 承载。详见 [EM API 变更说明](11-episodic-memory/08-api-changes.md)。

## 选择策略

- 要决定**记录什么**，配置 `delta`（及可选入库阈值 `importance_threshold`）。省略时沿用内置算法。若只有阶段变化，可返回空变化；无变化或 `importance < importance_threshold` 时只推进游标。
- 要决定**与谁关联**，配置 `association`。在 `associate()` 中仅对新节点或 `outcome` 变更标脏的节点增量执行；返回 `{ relations: [] }` 会保留情景而不建边。省略时使用已弃用的旧规则。
- 要决定**如何加减分**，配置 `reflection`。策略直接输出 `delta` / `score` 及可选解耦的 `outcome`（`"success" | "failure" | "unknown"`）；省略时显式调用默认套用防马太效应公式（`k = 0.2`）。

三项独立，各自可传同步函数、异步函数或直接传 `Agent`，无需包装工厂。执行前请查看 [数据范围与等待限制](11-episodic-memory/01-notice.md)。

```text
WM snapshot interval
    └── Delta
          └── Episode node
                └── Graph edges
```

## 公开接口

| 接口 | 用途 |
| --- | --- |
| `WM.notice` | 生成 Delta 与裸 Episode，按 `importance_threshold` 决定是否写入 EM |
| `WM.associate` | 对新/脏节点增量建边（干净态纯读零写库），筛选 Episode 并沿边扩展返回证据 |
| `WM.reflect` | 支持 `reflection` 策略调分与显式 `outcome`（默认防马太效应），处理多轮幂等与局部标脏 |

此外，`stats()` 返回当前 EM 统计，`clear()` 会清除当前 Thread 的 EM 数据，不能用作只读检查。

七个内部阶段 `sense`、`link`、`activate`、`remind`、`contextualize`、`act` 和 `consolidate` 由 SDK 内部编排，不作为 PoA 公共运行时接口暴露。

## 文档索引

| 文件 | 内容 |
| --- | --- |
| [快速开始](11-episodic-memory/00-quickstart.md) | 从 WM 快照开始完成 notice、associate 和 reflect |
| [WM.notice](11-episodic-memory/01-notice.md) | 快照比较、Delta 与建边策略、评分和 `em.data` |
| [WM.associate](11-episodic-memory/02-associate.md) | 只读召回、种子预算、方向与证据匹配 |
| [WM.reflect](11-episodic-memory/03-reflect.md) | 反馈输入、评分更新和幂等行为 |
| [EM document](11-episodic-memory/04-document.md) | Delta、Episode node、Relation edge 和完整 JSON 结构 |
| [Memory API 存储协议](11-episodic-memory/05-memory-api.md) | Rust 宿主提供的 EM Schema、document 和 snapshot 操作 |
| [错误处理](11-episodic-memory/06-errors.md) | SDK 和 Memory API 错误码、details 与处理方式 |
| [完整示例](11-episodic-memory/07-examples.md) | 两个以上 Episode、关系边、反馈和最终 document |
| [API 变更说明](11-episodic-memory/08-api-changes.md) | PR #75 与 PR #69 的删除、替换、新增与迁移示例 |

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
