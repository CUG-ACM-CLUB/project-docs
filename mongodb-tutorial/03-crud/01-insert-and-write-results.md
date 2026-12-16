# 插入与写入结果

先执行 [本章初始化](./00-example-data.md) . 以下代码都在同一个 `mongosh` 会话中执行 .

```javascript
var result = books.insertOne({
  _id: "b4",
  title: "Java Basics",
  category: "programming",
  available: 3
})

result
books.findOne({ _id: "b4" })
```

`insertOne` 接收一条 document . 默认使用需要确认的写入方式时 , 返回值包含 `acknowledged` 和 `insertedId` . 本例主动提供字符串 `_id` , 因此 `insertedId` 是 `"b4"` .

返回值不是保存后的整条记录 . 最后一行另外发起查询 , 才取回记录内容 .

## 插入多条记录

```javascript
books.insertMany([
  { _id: "b6", title: "Networks", available: 1 },
  { _id: "b7", title: "Operating Systems", available: 2 }
])
```

默认按给定顺序尝试插入 . 遇到写入错误时 , 前面已经完成的记录不会因此自动撤销 . 改为无序插入也不等于事务 .

这段代码使用额外的练习 ID . 阅读完后可在当前练习 collection 中删除 :

```javascript
books.deleteMany({ _id: { $in: ["b6", "b7"] } })
```

## 重复执行

再次插入相同的 `_id` 会产生重复键错误 , 不会自动改成更新 .

因此 , 看到错误时应先判断是初始化没有重做 , 还是业务确实重复提交 . 不要为了避开错误而随意换一个 ID : 在真实业务中 , 这样可能创建两份重复记录 .

返回 [本章目录](./README.md) .
