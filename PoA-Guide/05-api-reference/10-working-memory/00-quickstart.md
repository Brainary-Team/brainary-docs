# 快速开始

本篇在按[快速开始](../../01-quickstart.md)创建的项目里接入 Working Memory：声明集合、生成 schema、登记并载入，再做一次读写。

## 1. 安装

在项目根目录安装 Working Memory SDK：

```bash
pnpm add @brainary/wm-sdk
```

集合的标记类型（`List`、`Graph`、`Tree`、`KvMap`）和生成 schema 的命令 `wm-to-schema` 都由它提供。`PoA` 与 `Kind` 从 `@brainary/poa-sdk` 导入。

## 2. 声明集合

新建 `src/memory.ts`，用一个导出的 interface 声明集合：

```typescript
// src/memory.ts
import type { List } from "@brainary/wm-sdk";

export interface Evidence {
  title: string;
  verified?: boolean;
}

export interface WorkingMemory {
  evidence: List<Evidence>;
}
```

`WorkingMemory` 是根类型，每个字段是一个集合，字段名就是集合名。这里只有一个 List 字段 `evidence`，项的形状是 `Evidence`。根类型叫什么、声明哪些集合，由作者决定。

根类型的写法限制见[声明](01-memory.md#声明)。

## 3. 生成 schema

```bash
pnpm exec wm-to-schema src/memory.ts --id urn:example:wm-quickstart --root WorkingMemory --out src/generated/memory.ts
```

- `--id` 是 schema 的 `$id`，取一个不带 `#` 片段的绝对 URI。
- `--root` 指定根类型。
- `--out` 写出一个 TypeScript 模块，导出常量 `workingMemorySchema`。

修改 `src/memory.ts` 或它引用的类型之后，重新执行这条命令。生成的文件不要手工编辑。

## 4. 登记并载入

把 `src/main.ts` 替换为：

```typescript
// src/main.ts
import { Kind, PoA, text } from "@brainary/poa-sdk";
import { workingMemorySchema } from "./generated/memory.js";

const poa = new PoA({ agent_id: "wm-quickstart" });
const owner = await poa.register_schema(Kind.WM, workingMemorySchema);

const memory = await owner.load_data(Kind.WM, {
  evidence: { entries: [] },
});
```

- `PoA` 是入口，构造参数为 `{ agent_id: string }`。`agent_id` 只做作者标签。
- `register_schema` 成功后返回带声明类型的登记对象 `owner`。
- `load_data` 成功后返回按声明字段生成的 `memory` 句柄。

初始数据的顶层字段必须与 schema 完全一致。List 的初始形状是 `{ entries: [] }`。

## 5. 写入并查询

接着在 `src/main.ts` 中写入一项并查回：

```typescript
await memory.evidence.append("first", {
  title: "verified source",
  verified: true,
});
const page = await memory.evidence.query({
  filter: { item_id: "first" },
});
text(page.items);
```

`append` 返回 `{ position }`，位置从 0 起。`filter` 的多个条件取交集，这里只按 `item_id` 查询。

打包并运行：

```bash
pnpm package
brainary poa dist/my-poa.poa
```

在 Git 仓库外运行时加 `--skip-git-repo-check`。输出中包含查到的那一项：

```text
[{"item_id":"first","position":0,"value":{"title":"verified source","verified":true}}]
```

## 6. 多笔写入

单独一次写入会自己提交。多笔写入放进 `memory.batch`，回调成功后整批最多提交一次。回调必须同步执行并返回 `undefined`，不能 `await`、不能嵌套调用、不能返回 Promise。写操作返回 Promise，在回调里用 `void` 丢掉它。

```typescript
await memory.batch(() => {
  void memory.evidence.append("second", { title: "follow-up" });
  void memory.evidence.append("third", { title: "closed" });
});
```

同一根类型还可以声明 `Graph`、`Tree` 和 `KvMap`。字段名就是句柄名，载入后从 `memory` 的同名字段调用。
