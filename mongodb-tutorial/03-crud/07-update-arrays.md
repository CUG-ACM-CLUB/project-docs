# 修改数组

先执行 [本章初始化](./00-example-data.md) .

```javascript
books.updateOne({ _id: "b1" }, { $push: { authors: "Zhao" } })
books.findOne({ _id: "b1" }, { authors: 1 })
```

`$push` 把值追加到数组末尾 . 再执行一次就会再加一个 `"Zhao"` .

不希望追加已存在的同一个字符串时 , 使用 `$addToSet` :

```javascript
books.updateOne({ _id: "b1" }, { $addToSet: { authors: "Lin" } })
```

本例数组原本已有 `"Lin"` , 不会再添加 . `$addToSet` 不负责清理已有重复值 , 也不保证数组排序 .

```javascript
books.updateOne({ _id: "b1" }, { $pull: { authors: "Zhao" } })
```

`$pull` 移除所有匹配的数组元素 .

## 修改 document 数组里的元素

`b1` 的西馆可借数量是 `2` . 要只增加西馆数量 :

```javascript
books.updateOne(
  { _id: "b1" },
  { $inc: { "copies.$[copy].available": 1 } },
  { arrayFilters: [{ "copy.branch": "west" }] }
)
```

`copy` 是这条更新中自定的元素标识符 . `arrayFilters` 规定哪些元素对应它 , 更新路径再指向这些元素的 `available` 字段 .

如果多个数组元素都满足过滤条件 , 它们都会被修改 . 如果业务要求一个分馆只有一项 , 还需要通过数据设计保证这一点 .

本例中的总量 `available` 与分馆数量是为演示不同操作保留的字段 . 上面的更新只修改分馆数量 , 不会自动重新计算总量 . 真实系统不应维护两份数量而没有同步规则 .

返回 [本章目录](./README.md) .
