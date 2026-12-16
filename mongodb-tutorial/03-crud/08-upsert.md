# 未匹配时创建记录

先执行 [本章初始化](./00-example-data.md) .

普通更新没有匹配记录时 , 不会创建数据 . 需要这种行为时 , 明确设置 `upsert: true` :

```javascript
var result = books.updateOne(
  { _id: "b5" },
  {
    $set: { title: "Index Practice" },
    $setOnInsert: { category: "database", available: 1 }
  },
  { upsert: true }
)
result
books.findOne({ _id: "b5" })
```

第一次执行时没有 `b5` , 操作创建记录 . `_id` 来自条件中的相等值 , `$set` 和 `$setOnInsert` 都参与创建 .

再次执行时已存在 `b5` , 只应用 `$set` . `$setOnInsert` 不会再次把数量重置成 `1` .

## 返回结果怎样读

创建时关注 `upsertedId` 和 `upsertedCount` ; 修改已有记录时关注 `matchedCount` 和 `modifiedCount` . 不要把没有修改理解为一定创建了数据 .

## 条件也决定身份

本例使用唯一 `_id` 查找 . 如果按没有唯一约束的书名执行 upsert , 并发请求可能造成重复业务记录 .

upsert 也不适合随意加在数量扣减上 . 例如条件是 "ID 相同且库存大于零" , 不匹配可能意味着库存不足 , 并不意味着应该创建一本新书 .

返回 [本章目录](./README.md) .
