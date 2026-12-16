# TypeScript 类型

JS 程序可以直接读写字段 , 但编辑器不一定知道 document 的形状 . TS 可以为这些调用提供静态类型 .

在同一个服务器练习目录添加编译工具 :

```bash
npm install --save-dev --save-exact typescript@5.5.4 @types/node@22.10.0
```

本篇使用 `main.mts` , 编译后得到 `main.mjs` . 不要把前一篇 `main.mjs` 与它当成两个需要同时执行的入口 .

## 完整程序

```typescript
import { MongoClient, type WithId } from "mongodb";

interface Book {
  _id: string;
  title: string;
  category: string;
  available: number;
  note?: string;
}

const uri = process.env.MONGODB_URI;
if (!uri) throw new Error("MONGODB_URI is required");
const client = new MongoClient(uri, {
  serverSelectionTimeoutMS: 5000,
  readPreference: "primary"
});

try {
  await client.connect();
  const books = client.db("mongodb_tutorial_app").collection<Book>("books");
  const book: WithId<Book> | null = await books.findOne({ _id: "b1" });
  if (book !== null) {
    console.log(book.title, book.available);
    console.log(book.note ?? "no note");
  }
} finally {
  await client.close();
}
```

在练习目录编译并执行 :

```bash
npx tsc main.mts --target ES2022 --module NodeNext --moduleResolution NodeNext --strict
node main.mjs
```

## 类型从哪里来

`collection<Book>` 指定这个 collection 在程序中按 `Book` 处理 . `Book` 主动声明 `_id: string` , 与本教程数据一致 . 不声明时 , 驱动的默认 ID 推断通常按 ObjectId 处理 .

`WithId<Book>` 表示返回结果带有 `_id` . `findOne` 还可能没有结果 , 所以类型包含 null , 访问字段前必须先排除它 .

`note?: string` 表示字段可以缺失 . `??` 在值为 null 或 undefined 时使用右侧默认值 . 如果业务允许显式 null , 应把字段类型写成 `note?: string | null` .

## TS 不校验数据库内容

`Book` 在编译后不会作为运行时校验器保留下来 . collection 里即使存在 `available: "two"` , 也不会仅因为传了泛型就自动纠正或拒绝解码 .

需要对外部数据作运行时验证时 , 应显式验证字段 , 并结合第四章的数据库结构校验 . TS 类型、应用验证和数据库 validator 不能互相冒充 .

返回 [本目录](./README.md) .
