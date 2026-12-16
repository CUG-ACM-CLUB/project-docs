# 嵌套字段与数组查询

先执行 [本章初始化](./00-example-data.md) .

```javascript
books.find({ "publisher.city": "Wuhan" })
books.find({ authors: "Lin" })
```

第一行匹配 `b1`、`b2` 的出版城市 . 第二行查询数组中含有 `"Lin"` 的记录 , 同样匹配 `b1`、`b2` .

如果写 `authors: ["Lin", "Chen"]` , 则是比较整个数组 , 包括元素顺序 , 不是 "包含任意一位作者" .

## 同一个元素满足多个条件

`b1` 中有这样的数据 :

```javascript
copies: [
  { branch: "east", available: 0 },
  { branch: "west", available: 2 }
]
```

下面的查询仍然会匹配 `b1` :

```javascript
books.find({
  "copies.branch": "east",
  "copies.available": { $gt: 0 }
})
```

因为数组中有东馆记录 , 也有数量大于零的记录 . 两个条件可以由不同元素分别满足 . 它没有表达 "东馆还有可借数量" .

要要求同一个元素满足两个条件 , 使用 `$elemMatch` :

```javascript
books.find({
  copies: {
    $elemMatch: {
      branch: "east",
      available: { $gt: 0 }
    }
  }
})
```

这次不匹配 `b1` . 把 `"east"` 改成 `"west"` 才会匹配 .

`$elemMatch` 在这里决定整条 document 是否入选 . 即使条件只匹配西馆 , 返回的 document 默认仍包含完整的 `copies` 数组 , 不会自动删掉东馆元素 .

返回 [本章目录](./README.md) .
