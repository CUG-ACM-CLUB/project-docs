# _id 与 ObjectId

书名可能重复 , 也可能修改 . 如果只按书名判断是否为同一本书 , 后面的更新和关联就不稳定 .

MongoDB 的普通 collection 使用 `_id` 标识 document , 并通过唯一索引阻止同一 collection 中出现重复 `_id` .

本教程多数例子使用字符串 :

```javascript
{ _id: "b1", title: "Database Basics" }
{ _id: "b2", title: "Database Basics" }
```

两条记录书名相同 , `_id` 不同 . `"b1"` 可以在 `books` 中标识一本书 , 也可以作为借阅记录的 `bookId` .

## 自动生成的标识符

插入时不提供 `_id` , shell 或驱动通常会生成 ObjectId :

```javascript
var result = db.id_demo.insertOne({ title: "Database Basics" })
result.insertedId
```

`insertedId` 是生成的值 . 它通常显示为 `ObjectId("...")` , 不是普通字符串 .

已知 ObjectId 文本时 , 查询需要构造相应类型 :

```javascript
db.id_demo.findOne({
  _id: ObjectId("507f1f77bcf86cd799439011")
})
```

这条查询只有在该值确实存在时才返回记录 . 把条件写成 `_id: "507f1f77bcf86cd799439011"` 会查询字符串标识符 , 不会自动等同于 ObjectId .

## 标识符的边界

`_id` 创建后不能通过普通更新修改 . 它也不会自动验证别的 collection 中是否有对应记录 : `loans.bookId` 即使保存 `"b1"` , 数据库也不会仅凭这个字段自动建立外键约束 .

ObjectId 包含时间信息 , 但不能把它当成严格的业务时间顺序或权限凭证 . 需要按业务时间排序时 , 应保存明确的日期字段和稳定的排序依据 .

返回 [本章目录](./README.md) .
