# 借阅事务

先完成 [第七章初始化](../00-example-data.md) , 并确认连接的是支持事务的副本集 .

本例把第六章的借阅规则写成 `borrow` 函数 . `main.mjs` 的完整内容如下 :

```javascript
import { MongoClient } from "mongodb";

async function borrow(client, requestId, bookId, readerId) {
  const db = client.db("mongodb_tutorial_app");
  const books = db.collection("books");
  const readers = db.collection("readers");
  const loans = db.collection("loans");
  const borrowedAt = new Date();
  const session = client.startSession();

  try {
    return await session.withTransaction(async () => {
      const existing = await loans.findOne({ _id: requestId }, { session });
      if (existing !== null) {
        if (existing.bookId !== bookId || existing.readerId !== readerId) {
          throw new Error("request id reused with different parameters");
        }
        return existing;
      }

      const reader = await readers.findOne({ _id: readerId }, { session });
      const book = await books.findOne({ _id: bookId }, { session });
      if (reader === null || book === null) {
        throw new Error("reader or book not found");
      }

      const changed = await books.updateOne(
        { _id: bookId, available: { $gt: 0 } },
        { $inc: { available: -1 } },
        { session }
      );
      if (changed.matchedCount !== 1) {
        throw new Error("not available");
      }

      const loan = {
        _id: requestId,
        bookId,
        readerId,
        titleAtBorrow: book.title,
        borrowedAt,
        returnedAt: null
      };
      await loans.insertOne(loan, { session });
      return loan;
    }, {
      readConcern: { level: "snapshot" },
      writeConcern: { w: "majority" },
      readPreference: "primary"
    });
  } finally {
    await session.endSession();
  }
}

const uri = process.env.MONGODB_URI;
if (!uri) throw new Error("MONGODB_URI is required");
const client = new MongoClient(uri, {
  serverSelectionTimeoutMS: 5000,
  readPreference: "primary"
});

try {
  await client.connect();
  const loan = await borrow(client, "borrow-js-001", "b1", "r1");
  console.log("confirmed", loan._id);
} finally {
  await client.close();
}
```

执行方式仍是 `node main.mjs` .

## 谁调用 callback

传给 `withTransaction` 的 `async () => { ... }` 是 callback . 驱动启动事务后调用它 , 等待其 Promise , 再尝试提交 . 对可重试事务错误 , 驱动可能再次调用它 .

`borrowedAt` 在 callback 外创建 , 同一次函数调用的内部重试不会不断变更时间 . 所有数据库操作都显式传入 `{ session }` , 并且顺序 `await` , 不使用 `Promise.all` .

callback 返回 `loan` 不代表当时已经提交 . 外层 `await session.withTransaction(...)` 正常返回后 , 才打印 `confirmed` .

## 重复请求

再次运行同一程序 , 如果之前已经成功 , 会读到相同请求记录 , 直接返回而不扣库存 .

并发运行相同 ID 时 , 仍可能出现唯一键冲突或重试后的错误 . 这些错误不会被本例转换成成功 ; 库存扣减与插入同属事务 , 不会因为插入冲突而单独保留本次扣减 .

遇到未知提交结果时保留 `"borrow-js-001"` 查询或重试 , 不换新 ID . 请求参数改变时也不能沿用旧 ID .

返回 [本目录](./README.md) .
