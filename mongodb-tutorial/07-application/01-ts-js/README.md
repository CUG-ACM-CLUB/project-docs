# TypeScript / JavaScript

本目录在 Node.js 中使用 MongoDB 官方驱动 . 先给出 JS 示例 , 再介绍对应的 TS 类型写法 .

## 阅读顺序

1. [连接数据库](./01-connect.md)
2. [增删改查](./02-read-and-write.md) : 使用 `await` 处理结果并遍历 cursor .
3. [TypeScript 类型](./03-typescript.md) : document 类型、`_id` 和可选字段 .
4. [无结果与异常](./04-errors.md)
5. [借阅事务](./05-borrowing.md) : 条件更新和重复请求处理 .

JS 与 TS 使用同一组操作 . TS 部分补充类型说明 , 不再重写一遍数据库基础 .

返回 [第七章](../README.md) .
