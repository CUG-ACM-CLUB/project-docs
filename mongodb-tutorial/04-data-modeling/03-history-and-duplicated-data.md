# 历史快照与重复数据

借阅记录同时保存 `bookId` 和 `titleAtBorrow` :

```javascript
{
  _id: "request-001",
  bookId: "b1",
  readerId: "r1",
  titleAtBorrow: "Database Basics",
  borrowedAt: ISODate("2026-01-01T00:00:00Z"),
  returnedAt: null
}
```

两者用途不同 . `bookId` 指向当前书目 , `titleAtBorrow` 记录借出时看到的书名 .

## 书名修改以后

假设当前书名改成 `Database Introduction` .

如果历史页面要展示当前书名 , 应按 `bookId` 查询 `books` . 如果需要保留借阅当时的记录 , 应展示 `titleAtBorrow` , 不随着当前书名修改 .

这种重复字段是历史快照 . 不同步是设计决定 , 不是漏掉更新 .

## 另一类重复字段

假设为了加速页面展示 , 在借阅记录中复制当前书名 `currentTitle` . 它就不是历史快照 , 而是希望随主数据变化的副本 .

这时需要回答 :

1. 哪个 collection 是书名的来源 ?
2. 修改后由哪个程序更新副本 ?
3. 更新失败后怎样发现并补齐 ?
4. 暂时不一致时 , 页面允许显示旧值吗 ?

如果无法回答 , 先不要增加这个副本 . 分开查询可能更容易保持含义清楚 .

本教程只保留 `titleAtBorrow` 快照 . 第七章在事务中读取书目并写入这个字段 , 不在每次显示历史时重新推算当年的书名 .

返回 [本章目录](./README.md) .
