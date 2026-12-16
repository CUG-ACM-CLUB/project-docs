# 删除记录

先执行 [本章初始化](./00-example-data.md) .

```javascript
books.find({ _id: "b2" })
var result = books.deleteOne({ _id: "b2" })
result.deletedCount
```

先检查目标 , 再按唯一 ID 删除 . 第一次删除时 `deletedCount` 为 `1` ; 再次执行删除时为 `0` .

这个顺序方便人工检查 , 但查询和删除是两个操作 . 有并发写入时 , 两次操作之间的数据仍可能改变 .

## 删除多条

```javascript
books.deleteMany({
  _id: { $in: ["b1", "b3"] },
  category: "database"
})
```

删除范围由完整条件决定 . 返回结果只提供数量等写入信息 , 不会把所有已删除 document 返回给调用者 .

不要把空条件当成省略号 . `deleteMany({})` 的含义是删除 collection 中所有匹配记录 , 而空条件会匹配所有记录 .

删除书目也不会自动删除 `loans` 中引用它的借阅记录 . 是否允许删除、是否保留历史信息 , 是应用需要明确的规则 .

返回 [本章目录](./README.md) .
