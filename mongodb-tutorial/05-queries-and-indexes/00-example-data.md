# 本章示例数据

在 `mongosh` 中执行以下初始化 . 本章使用 `query_books` 和 `query_loans` , 不修改前面章节的 collection .

```javascript
db = db.getSiblingDB("mongodb_tutorial")
var books = db.query_books
var loans = db.query_loans

var samples = [
  { _id: "b1", title: "Database Basics", category: "database",
    available: 2, authors: ["Lin", "Chen"] },
  { _id: "b2", title: "Go Basics", category: "programming",
    available: 0, authors: ["Lin"] },
  { _id: "b3", title: "Query Practice", category: "database",
    available: 1, authors: ["Wu"] }
]
for (var sample of samples) {
  books.replaceOne({ _id: sample._id }, sample, { upsert: true })
}

loans.replaceOne(
  { _id: "l1" },
  { _id: "l1", bookId: "b1", readerId: "r1",
    borrowedAt: ISODate("2026-01-01T00:00:00Z"), returnedAt: null },
  { upsert: true }
)
loans.replaceOne(
  { _id: "l2" },
  { _id: "l2", bookId: "b3", readerId: "r1",
    borrowedAt: ISODate("2026-01-02T00:00:00Z"), returnedAt: null },
  { upsert: true }
)
```

本章默认这两个 collection 没有其他自行添加的记录 . 初始化会恢复上述练习 ID , 不会清空 collection 或删除索引 .

`available` 是用于查询示例的数值 , 这里不根据两条示例借阅倒推库存 . 事务章节会单独初始化数量和借阅记录 .

返回 [本章目录](./README.md) .
