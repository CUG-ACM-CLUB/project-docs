# document、collection 和 database

一本书可以保存为一条 document :

```javascript
{
  _id: "b1",
  title: "Database Basics",
  category: "database",
  available: 2
}
```

document 由字段组成 . `title` 的值是字符串 , `available` 的值是数字 . `_id` 用来标识这条记录 .

相关 document 放进同一个 collection . 例如 `books` 保存书目 , `readers` 保存读者 . database 再把这些 collection 组织在一起 .

```text
mongodb_tutorial
  books
    { _id: "b1", ... }
    { _id: "b2", ... }
  readers
    { _id: "r1", ... }
```

这不是文件目录 . 它表示数据库对象之间的组织关系 .

## 指向数据与保存数据

在 `mongosh` 中执行 :

```javascript
db = db.getSiblingDB("mongodb_tutorial")
var books = db.getCollection("books")
```

`books` 变量保存的是操作 collection 的对象 , 不是所有书目的数组 . 以上两行没有插入任何书目 .

```javascript
books.insertOne({
  _id: "b1",
  title: "Database Basics",
  category: "database",
  available: 2
})
```

这一行才要求服务端保存 document . 如果 `_id: "b1"` 已经存在 , 再次插入会冲突 ; 后面会分别介绍插入与更新 .

与关系数据库作粗略对照时 , collection 类似表 , document 类似一行 . 但 document 可以包含嵌套字段和数组 , 不能把它理解为只是换了名字的表行 .

返回 [本章目录](./README.md) .
