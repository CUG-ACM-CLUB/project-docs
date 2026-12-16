# Go

本目录使用 MongoDB 官方 Go v2 驱动 . 连接篇给出公共文件 `database.go` , 后面各篇替换同一练习项目的 `main.go` .

## 阅读顺序

1. [连接数据库](./01-connect.md) : 依赖、配置、client 与 context .
2. [BSON 与 struct](./02-documents.md) : 编码、解码和字段 tag .
3. [增删改查](./03-read-and-write.md) : cursor 遍历与返回结果 .
4. [无记录、解码失败与超时](./04-errors.md)
5. [借阅事务](./05-borrowing.md) : 条件更新和重复请求处理 .

驱动返回的结果会注明类型 . 查询失败、没有记录和解码失败分别说明 .

返回 [第七章](../README.md) .
