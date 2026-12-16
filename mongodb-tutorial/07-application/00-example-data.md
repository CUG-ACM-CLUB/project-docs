# 第七章的示例数据

三种语言连接同一个独立练习数据库 `mongodb_tutorial_app` . 所有示例都需要先完成本篇初始化 .

## 准备条件

本文按 MongoDB 8.0 的行为讲解 . 普通读写可以连接 standalone 或副本集 ; 借阅事务需要副本集或支持事务的分片集群 , 本教程按副本集编写 .

示例固定使用以下驱动版本 , 不是对最新版本的声明 :

| 语言 | 驱动 |
| --- | --- |
| Node.js 中的 TS/JS | `mongodb` 6.12.0 |
| Go | `go.mongodb.org/mongo-driver/v2` v2.3.0 |
| Java 同步调用 | `mongodb-driver-sync` 5.2.1 |

运行环境需已有 Node.js 22、Go 1.23 或 JDK 17 与 Maven . 版本是教程的阅读基线 , 不代表已经完成这些组合的运行测试 , 也不作为生产环境的版本选择建议 .

## 初始化

确认练习数据库可独占使用后 , 在 `mongosh` 中执行 :

```javascript
db = db.getSiblingDB("mongodb_tutorial_app")
for (var name of ["books", "readers", "loans"]) {
  if (!db.getCollectionNames().includes(name)) {
    db.createCollection(name)
  }
}
db.books.updateOne(
  { _id: "b1" },
  { $setOnInsert: {
      title: "Database Basics",
      category: "database",
      available: Int32(2)
  } },
  { upsert: true }
)
db.readers.updateOne(
  { _id: "r1" },
  { $setOnInsert: { name: "Lin" } },
  { upsert: true }
)
```

初始化只补充不存在的记录 . 不会把已经借出的数量重置 , 也不会清空借阅历史 . 基本读写示例另用 `_id: "crud-demo"` , 不修改 `b1` .

所有程序从环境变量 `MONGODB_URI` 读取连接字符串 , 数据库名则固定为 `mongodb_tutorial_app` . 运行前由授权的服务器环境提供这个变量 , 不把凭据写进源文件或运行命令记录 .

## 三种语言的借阅约定

`requestId`、`bookId` 和 `readerId` 都使用字符串 . 借阅记录如下 :

```javascript
{
  _id: "borrow-js-001",
  bookId: "b1",
  readerId: "r1",
  titleAtBorrow: "Database Basics",
  borrowedAt: ISODate("2026-01-01T00:00:00Z"),
  returnedAt: null
}
```

日期只是结构示例 , 程序实际使用调用时的时间 . 同一个请求 ID 和相同参数重复调用 , 返回已有借阅 ; 同 ID 换参数则拒绝 .

三种语言示例使用不同请求 ID . 依次运行三个新请求时 , 库存只有两份 , 第三个请求应报告库存不足 . 比较三种写法不要求把它们全部执行一遍 .

## 文件与执行位置

仓库中只保存 Markdown . 文中 `.mjs`、`.ts`、`.go` 和 `.java` 文件名表示练习项目里的文件 , 不表示本仓库已经生成了程序 .

安装依赖、编译和执行命令都面向获准的服务器 Docker 练习环境 . 工作站只编辑文档 . 本次没有创建环境或执行程序 .

返回 [本章目录](./README.md) .
