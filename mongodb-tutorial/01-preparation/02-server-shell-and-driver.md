# 数据库服务、shell 和驱动

使用 MongoDB 时 , 经常会同时遇到三个程序 :

1. `mongod` : 保存数据、接受查询和写入的数据库服务程序 .
2. `mongosh` : 让人输入数据库操作并查看结果的交互工具 .
3. 应用程序 : 根据业务需求读取或修改数据的程序 .

`mongosh` 本身不是存放业务数据的数据库 . 退出它通常只是断开客户端连接 , 不会删除服务端的数据 .

## 在 shell 中操作

```text
人输入命令 → mongosh → MongoDB 服务 → 返回结果 → mongosh 显示结果
```

例如 , 在 `mongosh` 中输入 :

```javascript
db.books.findOne({ title: "Database Basics" })
```

`mongosh` 解析这段写法 , 向已连接的 MongoDB 服务发送查询 , 再显示返回的记录 . `db` 表示当前选择的数据库 , `books` 表示其中的一个 collection .

## 在程序中操作

```text
应用代码 → MongoDB 驱动 → MongoDB 服务 → 驱动 → 应用代码
```

驱动是供某门语言使用的库 . 它处理与服务端的通信 , 并把语言里的值与数据库数据相互编码、解码 .

Node.js、Go 和 Java 各有自己的驱动 . 查询的含义可以相同 , 但调用方式和返回类型不同 . 因此 , `mongosh` 中能输入的命令不能原样粘贴进任意语言程序 .

前六章使用 `mongosh` . 第七章再分别介绍三种语言的驱动 .

返回 [本章目录](./README.md) .
