# 查询与 cursor

先执行 [本章初始化](./00-example-data.md) .

```javascript
var book = books.findOne({ _id: "b1" })
book.title
```

`findOne` 返回一条 document , 没有匹配记录时返回 null . 如果查询条件可能没有结果 , 应先检查 :

```javascript
var book = books.findOne({ _id: "not-exist" })
if (book === null) {
  print("not found")
}
```

## 多条结果不是数组

```javascript
var cursor = books.find({ category: "database" }).sort({ _id: 1 })
```

`find` 返回 cursor . 它负责逐步取得查询结果 , 不等于已经把全部匹配 document 放进一个数组 .

可以逐条读取 :

```javascript
while (cursor.hasNext()) {
  var book = cursor.next()
  print(book.title)
}
```

本例依次显示 `Database Basics` 与 `Query Practice` . `hasNext` 判断后面是否还有结果 , `next` 取走下一条 .

cursor 被读完后 , 不会自动回到开头 . 需要再次读取时 , 重新调用 `find` .

## 小结果可以转成数组

```javascript
var result = books.find({ category: "database" }).sort({ _id: 1 }).toArray()
result.length
```

`toArray` 收集剩余结果 , 返回普通数组 . 本例只有两条 , 可以这样查看 ; 很大的结果集不应不加限制地全部装进客户端内存 .

直接在 shell 最后一行输入 `books.find(...)` 时 , shell 会代为显示一批记录 . 这只是交互工具的显示行为 , 不改变 `find` 返回 cursor 的事实 .

返回 [本章目录](./README.md) .
