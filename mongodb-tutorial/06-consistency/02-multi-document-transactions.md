# 多文档事务

一次借阅需要减少库存并创建借阅记录 . 只完成前一项会让库存与记录不一致 . 事务把这些写入组织成一个整体 : 提交成功才一起生效 , 中止则不保留这组写入 .

## 运行条件

本篇以 MongoDB 8.0 的副本集为例 . standalone 服务不能直接执行这里的多文档事务 . 分片集群也支持事务 , 但本教程不介绍相应部署 .

session 是客户端与服务端关联一组操作的上下文 . 事务中的操作必须使用同一个 session , 并按顺序执行 .

`snapshot` 表示事务使用一致的数据快照 , `majority` 指定提交的写入确认条件 . 这两个设置的区别见 [下一篇](./03-acknowledgment-and-visibility.md) .

## 先准备 collection

以下代码在独立练习数据库的 `mongosh` 中执行 , 初始化发生在事务之外 :

```javascript
db = db.getSiblingDB("mongodb_tutorial")
for (var name of ["txn_books", "txn_readers", "txn_loans"]) {
  if (!db.getCollectionNames().includes(name)) {
    db.createCollection(name)
  }
}
db.txn_books.updateOne(
  { _id: "b1" },
  { $setOnInsert: { title: "Database Basics", available: 2 } },
  { upsert: true }
)
db.txn_readers.updateOne(
  { _id: "r1" },
  { $setOnInsert: { name: "Lin" } },
  { upsert: true }
)
```

使用 `$setOnInsert` 是为了不在重复阅读时重置已经扣减的库存 .

## 执行一次借阅

下面是手动管理事务的完整 shell 操作 . 请求 ID 固定为 `"txn-001"` , 重复执行会发生冲突 , 不会再次扣减库存后保留第二条借阅 .

```javascript
var session = db.getMongo().startSession()
var txdb = session.getDatabase("mongodb_tutorial")
var commitStarted = false

try {
  session.startTransaction({
    readConcern: { level: "snapshot" },
    writeConcern: { w: "majority" }
  })

  var reader = txdb.txn_readers.findOne({ _id: "r1" })
  var book = txdb.txn_books.findOne({ _id: "b1" })
  if (reader === null || book === null) {
    throw new Error("reader or book not found")
  }

  var updated = txdb.txn_books.updateOne(
    { _id: "b1", available: { $gt: 0 } },
    { $inc: { available: -1 } }
  )
  if (updated.matchedCount !== 1) {
    throw new Error("not available")
  }

  txdb.txn_loans.insertOne({
    _id: "txn-001",
    bookId: "b1",
    readerId: "r1",
    titleAtBorrow: book.title,
    borrowedAt: new Date(),
    returnedAt: null
  })

  commitStarted = true
  session.commitTransaction()
  print("committed")
} catch (error) {
  if (!commitStarted) {
    try {
      session.abortTransaction()
    } catch (abortError) {
      print("abort confirmation unavailable")
    }
  }
  throw error
} finally {
  session.endSession()
}
```

`txdb` 来自 session . 如果在事务中误用外面的 `db.txn_books` , 对应操作就不属于这次事务 .

`new Date()` 创建当前时间的 JS 日期值 , 写入时编码成 BSON 日期 . 它来自客户端时钟 , 不是数据库自动分配的提交时间 .

普通业务失败会抛出错误 , 随后中止事务 . 在提交已经开始后 , 连接错误可能让提交结果未知 , 不能再凭异常就宣布库存一定没改 . 本例不自动重试 , 第七章使用驱动的事务辅助方法并说明重试边界 .

## 检查结果

```javascript
db.txn_books.findOne({ _id: "b1" })
db.txn_loans.findOne({ _id: "txn-001" })
```

首次成功借阅后 , 数量应从 `2` 变成 `1` , 并出现一条借阅记录 . 这是预期行为说明 , 不是本次已经运行得到的输出 .

事务不替代业务规则 . 本例没有实现读者停用、借阅额度、归还和授权 , 不能直接作为完整借阅服务 .

返回 [本章目录](./README.md) .
