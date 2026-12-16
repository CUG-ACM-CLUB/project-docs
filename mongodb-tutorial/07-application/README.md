# 在程序中使用 MongoDB

本章分别使用 TS/JS、Go 和 Java 介绍 MongoDB 官方驱动 . 读者选择熟悉的语言阅读即可 .

## 目录

先看 [示例数据与环境](./00-example-data.md) .

1. [TypeScript / JavaScript](./01-ts-js/README.md)
2. [Go](./02-go/README.md)
3. [Java](./03-java/README.md)

三个目录沿用相同的 `books`、`readers` 和 `loans` 数据 , 按连接、读写、错误处理、借阅流程的顺序安排 .

每种语言都从完整的小程序开始 , 说明依赖、入口和配置方式 . 数据库概念引用前面的章节 , 这里主要解释驱动的调用、返回类型和结果处理 .

示例直接使用驱动 , 暂不引入 Mongoose、Spring Data 等封装或 Web 框架 . 仓库只保存文章 , 程序文件和执行命令用于说明独立练习项目的组织方式 .

返回 [教程索引](../README.md) .
