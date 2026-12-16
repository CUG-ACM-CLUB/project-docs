# 展开数组与关联记录

先执行 [本章初始化](./00-example-data.md) .

## 按作者统计

```javascript
books.aggregate([
  { $unwind: "$authors" },
  { $group: { _id: "$authors", titles: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])
```

`$unwind` 为数组中的每个元素产生一条输出 . `b1` 会变成两条中间记录 , 一条的 `authors` 为 `"Lin"` , 另一条为 `"Chen"` .

按作者分组后 , Chen、Lin、Wu 的条数分别为 `1`、`2`、`1` .

这里数的是作者在数组中出现的次数 . 如果同一本书的作者数组有重复值 , 就会重复计数 . 默认情况下 , 缺失、null 或空数组不会像普通非空数组那样产生对应输出 ; 保留这些记录需要另行设置 `preserveNullAndEmptyArrays` .

## 补充借阅记录的当前书名

```javascript
loans.aggregate([
  { $match: { readerId: "r1", returnedAt: null } },
  { $lookup: {
      from: "query_books",
      localField: "bookId",
      foreignField: "_id",
      as: "book"
  } },
  { $project: { _id: 1, bookId: 1, "book.title": 1 } },
  { $sort: { _id: 1 } }
])
```

`from` 是同一数据库中要关联的 collection 名称 . `localField` 从当前借阅记录取 `bookId` , `foreignField` 在书目里匹配 `_id` .

结果的 `book` 字段是数组 . 即使只匹配一本书 , 也仍是数组 ; 没有对应书目时为空数组 , 借阅记录本身仍被保留 .

```javascript
{ _id: "l1", bookId: "b1", book: [{ title: "Database Basics" }] }
```

如果继续 `$unwind: "$book"` , 就能把数组元素展开成一个嵌套 document . 但默认会丢掉空数组对应的借阅记录 , 不能在需要发现失效引用时悄悄这样处理 .

`$lookup` 负责查询时组合数据 , 不会创建外键约束或修复失效引用 . 查询出来的是当前书名 , 不是借阅时的历史快照 .

返回 [本章目录](./README.md) .
