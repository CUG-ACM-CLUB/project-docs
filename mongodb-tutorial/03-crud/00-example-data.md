# 本章示例数据

本章使用独立的 `crud_books` collection . 每篇开始前执行下面的初始化 , 就能得到文中使用的三条记录 . 本章中的书目都属于练习数据 .

以下代码在 `mongosh` 中执行 :

```javascript
db = db.getSiblingDB("mongodb_tutorial")
var books = db.crud_books

var samples = [
  {
    _id: "b1",
    title: "Database Basics",
    category: "database",
    available: 2,
    authors: ["Lin", "Chen"],
    publisher: { name: "Example Press", city: "Wuhan" },
    copies: [
      { branch: "east", available: 0 },
      { branch: "west", available: 2 }
    ]
  },
  {
    _id: "b2",
    title: "Go Basics",
    category: "programming",
    available: 0,
    authors: ["Lin"],
    publisher: { name: "Example Press", city: "Wuhan" }
  },
  {
    _id: "b3",
    title: "Query Practice",
    category: "database",
    available: 1,
    authors: ["Wu"],
    publisher: { name: "Other Press", city: "Shanghai" }
  }
]

for (var sample of samples) {
  books.replaceOne({ _id: sample._id }, sample, { upsert: true })
}
books.deleteOne({ _id: "b4" })
books.deleteOne({ _id: "b5" })
```

循环把 `b1` 到 `b3` 恢复成上面的内容 . 最后两行删除插入与 upsert 示例使用的 `b4` 和 `b5` . 它们不会清空 collection , 但会覆盖这些练习 ID , 因此不要在这里保存自己的记录 .

后面各篇默认 collection 中只有这些教程记录 . 如果自行加入了其他记录 , 查询结果可能多出相应内容 .

`books` 是 shell 变量 . 后续代码块在同一会话中使用它 ; 新开 shell 时需要重新执行初始化 .

返回 [本章目录](./README.md) .
