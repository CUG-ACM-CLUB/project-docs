# 查询条件

先执行 [本章初始化](./00-example-data.md) . 本篇查询均不修改数据 .

```javascript
books.find({ category: "database" })
```

这条条件要求 `category` 等于 `"database"` , 匹配 `b1` 和 `b3` .

## 多个条件

```javascript
books.find({
  category: "database",
  available: { $gt: 1 }
})
```

同一个条件 object 中的不同字段通常同时满足 , 即 AND . `b3` 的可借数量是 `1` , 不满足大于 `1` , 因而只剩 `b1` .

```javascript
books.find({ available: { $gte: 1, $lte: 2 } })
```

这里要求数量大于等于 `1` 且小于等于 `2` , 匹配 `b1` 和 `b3` . `$gt`、`$gte`、`$lt`、`$lte` 分别表示大于、大于等于、小于、小于等于 .

字段里保存的数字和字符串不要混用 . 数值比较不是把所有字段值先转成数字再比较 .

## 任选一个条件

```javascript
books.find({
  $or: [
    { category: "programming" },
    { available: { $gt: 1 } }
  ]
})
```

`$or` 接收条件数组 , 任意一个满足即可 . 本例匹配 `b1` 和 `b2` .

判断一个字段是否等于多个候选值之一时 , 可以用 `$in` :

```javascript
books.find({ _id: { $in: ["b1", "b3"] } })
```

## 条件不是程序表达式

不要写 `available: available > 1` . 右边会先被 JS 当作表达式执行 , 并不是让数据库检查每条记录 .

查询条件是描述数据的 object . 数据库收到它以后 , 才按操作符筛选记录 .

返回 [本章目录](./README.md) .
