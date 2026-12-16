# 更新字段与替换记录

先执行 [本章初始化](./00-example-data.md) .

```javascript
var result = books.updateOne(
  { _id: "b1" },
  { $set: { title: "Database Introduction" }, $inc: { available: -1 } }
)
result
books.findOne({ _id: "b1" })
```

第一个参数选择记录 , 第二个参数描述更新 . `$set` 设置字段值 , `$inc` 在原数值上增加给定的量 .

本例把书名改为 `Database Introduction` , 可借数量从 `2` 减到 `1` . 未列出的字段保持原样 .

## 匹配数与修改数

返回值中的 `matchedCount` 表示匹配数量 , `modifiedCount` 表示实际修改数量 .

把书名再次设成相同值时 , 可能匹配一条但没有实际变化 . 没匹配到记录则两者都是零 , 不会仅因为没有匹配就抛出错误 .

```javascript
books.updateOne({ _id: "b1" }, { $unset: { publisher: "" } })
```

`$unset` 删除指定字段 . 这里的空字符串只是该操作符参数的占位值 , 不是把 `publisher` 设置成空字符串 .

## 替换整条记录

```javascript
books.replaceOne(
  { _id: "b1" },
  { _id: "b1", title: "Database Introduction", available: 1 }
)
```

这次保存的是完整替代 document . 原来的 `category`、`authors` 等字段不在替代内容中 , 因而不再保留 .

`replaceOne` 不是 `$set` 的简写 . 替换时还必须遵守 `_id` 不可变的规则 .

`updateMany` 可以修改所有匹配记录 , 但一次调用更新多条 document 不等于这些 document 作为一个整体原子提交 .

返回 [本章目录](./README.md) .
