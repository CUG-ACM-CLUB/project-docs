# 资料与检查记录

本教程编写于 2026-11-16 . 示例版本固定 , 不追踪最新发行版 .

## 数据库规则

以下资料用于继续核对命令和行为 :

1. [MongoDB 8.0 Manual](https://www.mongodb.com/docs/v8.0/)
2. [查询 null 与缺失字段](https://www.mongodb.com/docs/v8.0/tutorial/query-for-null-fields/)
3. [数组内 document 的查询](https://www.mongodb.com/docs/v8.0/tutorial/query-array-of-documents/)
4. [数据建模](https://www.mongodb.com/docs/v8.0/data-modeling/)
5. [结构校验](https://www.mongodb.com/docs/v8.0/core/schema-validation/)
6. [聚合](https://www.mongodb.com/docs/v8.0/aggregation/)
7. [索引](https://www.mongodb.com/docs/v8.0/indexes/)
8. [事务](https://www.mongodb.com/docs/v8.0/core/transactions/)
9. [读写一致性](https://www.mongodb.com/docs/v8.0/core/read-isolation-consistency-recency/)

本次部分文档页面无法稳定取回 . 另读取官方文档仓库中的以下正文核对相关规则 :

- [null 与缺失字段](https://github.com/mongodb/docs/blob/master/source/tutorial/query-for-null-fields.txt)
- [document 数组查询](https://github.com/mongodb/docs/blob/master/source/tutorial/query-array-of-documents.txt)
- [单文档原子性](https://github.com/mongodb/docs/blob/master/source/core/write-operations-atomicity.txt)
- [JSON Schema 校验](https://github.com/mongodb/docs/blob/master/source/core/schema-validation/specify-json-schema.txt)
- [唯一索引](https://github.com/mongodb/docs/blob/master/source/core/index-unique.txt)
- [事务 API 与重试](https://github.com/mongodb/docs/blob/master/source/core/transactions-in-applications.txt)

这些链接指向官方仓库的主线文档 , 可能随维护更新 , 不等于固定的 8.0 文档快照 . 本次没有逐页核对整套 Manual .

## 驱动接口

固定版本官方源码中核对的位置 :

1. [Node.js 6.12.0 的依赖声明](https://github.com/mongodb/node-mongodb-native/blob/v6.12.0/package.json)
2. [Node.js 6.12.0 的 session 与 withTransaction](https://github.com/mongodb/node-mongodb-native/blob/v6.12.0/src/sessions.ts)
3. [Go v2.3.0 的 Connect 与 client](https://github.com/mongodb/mongo-go-driver/blob/v2.3.0/mongo/client.go)
4. [Go v2.3.0 的 WithTransaction](https://github.com/mongodb/mongo-go-driver/blob/v2.3.0/mongo/session.go)
5. [Go v2.3.0 的事务选项](https://github.com/mongodb/mongo-go-driver/blob/v2.3.0/mongo/options/transactionoptions.go)
6. [Go v2.3.0 的 BSON 类型](https://github.com/mongodb/mongo-go-driver/blob/v2.3.0/bson/primitive.go)
7. [Go v2.3.0 的 module 声明](https://github.com/mongodb/mongo-go-driver/blob/v2.3.0/go.mod)
8. [Java 5.2.1 的 ClientSession](https://github.com/mongodb/mongo-java-driver/blob/r5.2.1/driver-sync/src/main/com/mongodb/client/ClientSession.java)
9. [Java 5.2.1 的客户端配置](https://github.com/mongodb/mongo-java-driver/blob/r5.2.1/driver-core/src/main/com/mongodb/MongoClientSettings.java)

源码用于确认方法签名、版本和事务 callback 的调用方式 . 教程示例是独立编写的 , 不是从官方程序裁剪后声称已经测试 .

## 检查范围

本次检查目录与文章对应关系、数据字段、程序入口、结果含义和事务边界 . 没有安装依赖、执行格式化程序、编译、数据库测试或性能测试 .

本地 HEAD、`origin/slop` 与远端 `slop` 的已提交版本均为 `5c060ea` . 本次文档修改尚未提交或同步 , 服务器 checkout 未核对 , 不声称三端已包含本次内容 .

后续若执行练习 , 应另外记录所用环境、命令和实际结果 .

返回 [教程索引](./README.md) .
