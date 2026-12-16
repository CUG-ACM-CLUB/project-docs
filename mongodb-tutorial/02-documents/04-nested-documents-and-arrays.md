# 嵌套 document 与数组

一本书可以有出版信息和多个作者 :

```javascript
var book = {
  _id: "b1",
  title: "Database Basics",
  publisher: {
    name: "Example Press",
    city: "Wuhan"
  },
  authors: ["Lin", "Chen"],
  copies: [
    { branch: "east", available: 0 },
    { branch: "west", available: 2 }
  ]
}
```

`publisher` 是嵌套 document , 用字段名区分属性 . `authors` 是字符串数组 , 用位置区分成员 . `copies` 是 document 数组 , 每个成员表示一个分馆的数量 .

## 读取内存中的值

以下代码在 `mongosh` 中读取刚刚创建的变量 :

```javascript
book.publisher.name
book.authors[0]
book.copies[1].available
```

结果依次是 `"Example Press"`、`"Lin"` 和 `2` . 这里只访问 shell 内存 , 没有查询数据库 .

## 描述数据库中的路径

查询 document 的嵌套字段时 , 把路径写进条件 :

```javascript
db.books.find({ "publisher.city": "Wuhan" })
```

这里的 `"publisher.city"` 指向数据库 document 的字段 . 它不要求 shell 中存在 `publisher` 变量 .

数组查询还要区分 "某个元素满足条件" 和 "同一个元素同时满足多个条件" . 上面的 `copies` 正好能说明这个差别 , 在第三章继续讨论 .

嵌套层数不是越多越好 . 一个 document 应包含哪些信息 , 要结合读取、修改和数据增长方式决定 .

返回 [本章目录](./README.md) .
