# 并发与一致性

本章用并发借阅的例子介绍条件更新和事务 , 再讨论写入确认与失败重试 .

## 阅读顺序

1. [带条件的原子更新](./01-conditional-atomic-updates.md)
2. [多文档事务](./02-multi-document-transactions.md) : 同时修改库存和借阅记录 .
3. [写入确认与读取可见性](./03-acknowledgment-and-visibility.md)
4. [重试与幂等](./04-retries-and-idempotency.md) : 避免同一个请求造成重复借阅 .

并发示例会列出两个请求各自执行的操作及先后顺序 . 事务示例另行说明所需的部署条件 .

返回 [教程索引](../README.md) .
