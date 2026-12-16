# 缺失字段与 null

下面两条记录含义不同 :

```javascript
{ _id: "b1", title: "Database Basics", note: null }
{ _id: "b2", title: "Go Basics" }
```

第一条有 `note` 字段 , 值是 null . 第二条没有 `note` 字段 . 如果应用要区分 "明确没有备注" 与 "尚未收集备注" , 就需要给这两种情况规定含义 .

## 查询时怎样区分

在独立练习 collection 中准备数据 . `replaceOne` 加上 `upsert` 会替换同名练习记录 , 不存在时创建 ; 完整用法见第三章 .

```javascript
db = db.getSiblingDB("mongodb_tutorial")
var c = db.missing_demo
c.replaceOne({ _id: "b1" }, { _id: "b1", note: null }, { upsert: true })
c.replaceOne({ _id: "b2" }, { _id: "b2" }, { upsert: true })
c.replaceOne({ _id: "b3" }, { _id: "b3", note: "new" }, { upsert: true })

c.find({ note: null })
```

在这三条数据中 , 最后一行同时匹配 `b1` 和 `b2` . 查询 null 时 , MongoDB 也会匹配缺失该字段的记录 .

```javascript
c.find({ note: { $exists: false } })
c.find({ note: { $type: "null" } })
c.find({ note: { $ne: null } })
```

三行分别匹配 `b2`、`b1` 和 `b3` . 这些结果以本例字段不是数组为前提 .

## 灵活结构仍需要约定

同一个 collection 默认可以保存不同形状的 document , 但应用仍需要知道哪些字段必有、哪些字段允许缺失、数量使用什么类型 .

例如把 `available` 有时写成数字、有时写成字符串 , 会让查询、更新和解码都变复杂 . 第四章会给这些约定增加数据库侧的校验 .

返回 [本章目录](./README.md) .
