# 读懂 mongosh 示例

`mongosh` 可以执行 JavaScript . 本教程只需要其中一小部分写法 .

## object 与数组

下面的代码可以直接在 `mongosh` 中输入 , 暂时不访问数据库 :

```javascript
var book = {
  title: "Database Basics",
  available: 2,
  active: true,
  authors: ["Lin", "Chen"],
  publisher: { name: "Example Press" }
}

book.title
book.authors[0]
book.publisher.name
```

`var book` 声明变量 . `{ ... }` 创建 object , 每个字段由名字和值组成 , 多个字段用逗号分开 . `[...]` 创建数组 , 数组下标从 `0` 开始 .

点号读取字段 , 因而上面三次取值分别得到 `"Database Basics"`、`"Lin"` 和 `"Example Press"` .

这里的 `book` 只是 shell 进程中的一个值 . 创建它不会自动把它保存到数据库 .

## 调用 method

object 的字段也可以保存函数 . 通过 object 调用这样的函数时 , 通常称为调用 method .

```javascript
db.books.findOne({ title: "Database Basics" })
```

这次调用的 method 是 `findOne` , 括号里的 object 是查询条件 . 条件中的 `title` 是字段名 , 不是变量名 .

后面会出现这样的条件 :

```javascript
db.books.find({ available: { $gt: 0 } })
```

`$gt` 是 MongoDB 的查询操作符 , 在这里表示 "大于" . 它不是 JavaScript 的 `>` 运算 . 这段 object 用来描述查询 , 实际筛选由数据库执行 .

## 字符串与字段路径

普通字段名可以不加引号 . 名字里包含点号时 , 需要把整个名字写成字符串 :

```javascript
db.books.find({ "publisher.name": "Example Press" })
```

这里的点号描述 document 内部的字段路径 .

示例代码块不带 shell 提示符 . 单独标为 "结果" 的代码块只用于展示 , 不需要再次输入 . 后续代码使用 `var` 声明 shell 变量 , 便于在同一个交互会话中重复阅读示例 .

返回 [本章目录](./README.md) .
