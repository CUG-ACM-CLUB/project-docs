# 无结果与异常

本篇使用 JS . 沿用连接篇的环境 , 将练习项目的 `main.mjs` 替换为 :

```javascript
import { MongoClient, MongoServerError } from "mongodb";

const uri = process.env.MONGODB_URI;
if (!uri) throw new Error("MONGODB_URI is required");
const client = new MongoClient(uri, {
  serverSelectionTimeoutMS: 5000,
  readPreference: "primary"
});

try {
  await client.connect();
  const books = client.db("mongodb_tutorial_app").collection("books");

  const missing = await books.findOne({ _id: "not-exist" });
  if (missing === null) console.log("not found");

  const result = await books.updateOne(
    { _id: "not-exist" },
    { $set: { title: "No Match" } }
  );
  console.log("matched", result.matchedCount);

  try {
    await books.insertOne({ _id: "b1", title: "Duplicate" });
  } catch (error) {
    if (error instanceof MongoServerError && error.code === 11000) {
      console.log("duplicate key");
    } else {
      throw error;
    }
  }
} finally {
  await client.close();
}
```

先完成第七章初始化 , 才能保证 `b1` 已存在 . 本例只把预期的重复键冲突处理为提示 ; 其他错误继续抛出 .

## 三种不同结果

1. `findOne` 返回 null : 命令成功 , 没有匹配记录 .
2. 更新的 `matchedCount` 为零 : 更新命令完成 , 没有目标 .
3. 调用抛出异常 : 数据库拒绝操作、通信失败或其他执行问题 .

不能把这三种情况全部写成 "数据库连接失败" .

错误码 `11000` 表示重复键 , 不保证冲突的一定是 `_id` . 本例 collection 没有额外业务唯一索引 ; 真实程序应结合索引与请求含义判断 .

## 超时以后

连接或写入异常可能让结果未知 . 不要在通用 catch 中直接重新插入新 ID 或再次扣减数量 .

借阅流程会保留固定请求 ID . 驱动最后仍然报错时 , 程序把错误交给调用者 , 由调用者用同 ID 查询或重试 , 不打印未经确认的成功信息 .

返回 [本目录](./README.md) .
