# 增删改查

沿用 [连接篇](./01-connect.md) 的依赖和环境变量 , 先完成 [数据初始化](../00-example-data.md) .

将练习项目的 `main.mjs` 替换为 :

```javascript
import { MongoClient } from "mongodb";

const uri = process.env.MONGODB_URI;
if (!uri) throw new Error("MONGODB_URI is required");
const client = new MongoClient(uri, {
  serverSelectionTimeoutMS: 5000,
  readPreference: "primary"
});

try {
  await client.connect();
  const books = client.db("mongodb_tutorial_app").collection("books");

  await books.deleteOne({ _id: "crud-demo" });
  const inserted = await books.insertOne({
    _id: "crud-demo",
    title: "Driver Practice",
    category: "database",
    available: 2
  });
  console.log("inserted", inserted.insertedId);

  const book = await books.findOne({ _id: "crud-demo" });
  console.log(book);

  const changed = await books.updateOne(
    { _id: "crud-demo", available: { $gt: 0 } },
    { $inc: { available: -1 } }
  );
  console.log("matched", changed.matchedCount, "modified", changed.modifiedCount);

  const cursor = books.find({ category: "database" }).sort({ _id: 1 });
  try {
    for await (const row of cursor) {
      console.log(row._id, row.title);
    }
  } finally {
    await cursor.close();
  }

  const deleted = await books.deleteOne({ _id: "crud-demo" });
  console.log("deleted", deleted.deletedCount);
} finally {
  await client.close();
}
```

执行方式仍是 `node main.mjs` . 第一条删除只清理本篇独占的 `crud-demo` , 不能把这种写法直接用于任意业务记录 . 不要同时运行多个本篇实例 .

## 调用结果

`insertOne`、`findOne`、`updateOne` 和 `deleteOne` 都需要等待结果 . 其中 `findOne` 返回 document 或 null , 其他几个方法返回写入结果对象 .

`find` 先构造 cursor . `for await...of` 从它逐步取得 document ; 等待下一批数据的工作由异步迭代完成 . 循环中打印的 `row` 是一条记录 , 不是一个等待中的 Promise .

cursor 在读完时通常会完成服务端资源清理 . 这里仍在 `finally` 中关闭它 , 以覆盖循环中途抛出异常或提前退出的情况 .

## 不要把客户端对象当成记录

`books` 是 collection 操作对象 . 查询返回的 `book` 才是记录 . 修改 `book.available` 只修改本地 JS object , 不会自动更新数据库 ; 保存变化仍需要调用更新方法 .

返回 [本目录](./README.md) .
