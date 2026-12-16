# 按末尾位置继续查询

先执行 [本章初始化](./00-example-data.md) .

本例按不可变的字符串 `_id` 升序读取 , 每页两条 :

```javascript
var firstPage = books.find().sort({ _id: 1 }).limit(2).toArray()
firstPage
```

第一页得到 `b1`、`b2` . 下一页不再跳过两条 , 而是从上一页末尾继续 :

```javascript
var lastId = firstPage[firstPage.length - 1]._id
var secondPage = books.find({ _id: { $gt: lastId } })
  .sort({ _id: 1 }).limit(2).toArray()
```

本例得到 `b3` . `_id` 默认索引可以支持这个范围和顺序 . 实际代码应先处理第一页为空的情况 , 避免读取不存在的末尾元素 .

## 排序字段不唯一

如果按 `title` 排序 , 仅记住最后一个书名不够 . 多本书可能同名 , 使用 `title > lastTitle` 会跳过同名的后续记录 .

需要同时记录 `title` 与 `_id` , 并保持两个字段的类型一致 :

```javascript
var lastTitle = "Database Basics"
var lastId = "b1"

books.find({
  $or: [
    { title: { $gt: lastTitle } },
    { title: lastTitle, _id: { $gt: lastId } }
  ]
}).sort({ title: 1, _id: 1 }).limit(2)
```

这是一组具体示例末尾值 . 索引应与实际筛选及排序组合一起设计 .

## 稳定顺序不等于固定快照

这种方式避免了每页重新按偏移量跳过记录 , 但分页期间的新记录仍可能出现在后续页面 . 修改排序字段也可能造成重复或漏读 .

如果需求是导出某一时刻的完整数据 , 应另外设计一致性和快照范围 , 不把普通翻页接口当成快照导出 .

返回 [本章目录](./README.md) .
