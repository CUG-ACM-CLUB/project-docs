# 带条件的原子更新

假设一本书只剩一份可借 . 两个请求分别先查询 , 再根据结果扣减 :

```text
A 查询 : available = 1
B 查询 : available = 1
A 判断可以借阅
B 判断可以借阅
A 扣减 1
B 扣减 1
```

如果扣减只按书目 ID 执行 , 最终可能得到 `-1` . 每次扣减本身没有被拆开 , 但 "先检查再扣减" 这一组操作不是一个不可分割的步骤 .

## 把条件交给更新

在独立练习 collection 中初始化 :

```javascript
db = db.getSiblingDB("mongodb_tutorial")
db.atomic_books.replaceOne(
  { _id: "b1" },
  { _id: "b1", title: "Database Basics", available: 1 },
  { upsert: true }
)
```

然后执行两次相同更新 :

```javascript
db.atomic_books.updateOne(
  { _id: "b1", available: { $gt: 0 } },
  { $inc: { available: -1 } }
)
```

第一次满足条件 , 数量减到零 . 第二次不再满足 `available > 0` , 匹配数量为零 .

MongoDB 对单条 document 的这次条件更新提供原子性 . 并发请求不会都在旧数量上成功完成该更新 .

## 判断业务结果

程序需要检查 `matchedCount` . 为 `1` 才表示本次成功取得一份数量 . 为 `0` 可能是库存不足 , 也可能书目不存在 , 要根据接口需要区分 .

不要给这个更新加 upsert . 条件不满足并不表示应该创建书目 .

这次操作只保护库存 document . 如果接下来写入借阅记录失败 , 已扣减的库存不会自动恢复 . 需要两者一起完成时 , 继续阅读 [多文档事务](./02-multi-document-transactions.md) .

返回 [本章目录](./README.md) .
