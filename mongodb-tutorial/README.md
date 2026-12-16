# MongoDB 教程

本教程介绍 MongoDB 的基本操作和使用方法 . 读者需要有基本编程能力 , 不需要先学 SQL .

## 阅读顺序

1. [阅读准备](./01-preparation/README.md) : 数据库、`mongosh` 和驱动的区别 , 以及示例需要的 JS 写法 .
2. [文档与数据类型](./02-documents/README.md) : document、collection、字段类型和 `_id` .
3. [读写数据](./03-crud/README.md) : 插入、查询、更新和删除 .
4. [数据建模](./04-data-modeling/README.md) : 嵌入、引用、重复数据和结构校验 .
5. [统计与索引](./05-queries-and-indexes/README.md) : 聚合查询、索引和查询计划 .
6. [并发与一致性](./06-consistency/README.md) : 条件更新、事务和失败重试 .
7. [在程序中使用 MongoDB](./07-application/README.md) : 分别使用 TS/JS、Go 和 Java 编写示例 .

前六章用 `mongosh` 讲解数据库操作 . 必要的 JS 语法放在第一章 , 不要求读者先学完整的 JS .

第七章按语言分目录 , 选择自己熟悉的一种阅读即可 . TS/JS 放在一起 , Go 和 Java 分别介绍 . 各目录使用相同的数据和操作 , 便于对照写法 .

## 示例

示例使用图书借阅数据 , 不依赖具体项目 .

先用 `books` 保存书目 , 讲解基本读写 . 第四章加入读者 `readers` 和借阅记录 `loans` , 讨论这些数据应该怎样保存 . 后面继续用它们讲统计、并发借阅和程序接入 .

每篇会给出所需的初始数据 . 同一篇内连续执行的操作会注明顺序 , 不要求读者执行完前面所有章节 .

本教程暂不涉及生产部署、分片管理和备份恢复 .

## 版本与检查范围

数据库部分按 MongoDB 8.0 与 `mongosh` 2.x 讲解 . 第七章使用固定驱动版本 , 见 [示例准备](./07-application/00-example-data.md) .

本文只做文档与代码阅读检查 , 没有执行示例命令、编译程序或运行数据库测试 . 文中的结果是示例预期 , 不是实际运行记录 .

## 参考资料

1. [MongoDB 8.0 Manual](https://www.mongodb.com/docs/v8.0/)
2. [MongoDB Shell](https://www.mongodb.com/docs/mongodb-shell/)
3. [Node.js 驱动](https://www.mongodb.com/docs/drivers/node/v6.x/)
4. [Go v2 驱动](https://www.mongodb.com/docs/drivers/go/v2.3/)
5. [Java 同步驱动](https://www.mongodb.com/docs/drivers/java/sync/v5.2/)

文档站部分页面访问不稳定 , 本次另通过官方仓库的固定版本源码核对驱动接口 . 核对位置与限制见 [资料与检查记录](./REFERENCES.md) .
